# OSINT & Lead Generation

Fathom is an **OSINT engine for contact harvesting**: agents search for companies and people in open sources, extract emails, phones, and social networks, verify and enrich the data, store it in a database, and optionally sync with a CRM. The system is designed as a **multi-stage pipeline** where each stage is a narrow, composable tool — search, extract, verify, enrich, store, sync — so the coordinator can weave stages together flexibly depending on the query.

---

## Table of Contents

- [Pipeline Overview](#pipeline-overview)
- [OSINT Capabilities](#osint-capabilities)
- [Query Formulation](#query-formulation)
- [Social Search](#social-search)
- [Company Enrichment](#company-enrichment)
- [Person Enrichment](#person-enrichment)
- [Business Directory Search](#business-directory-search)
- [Corporate Website Parsing](#corporate-website-parsing)
- [News & Mentions](#news--mentions)
- [Email Extraction & Suggestion](#email-extraction--suggestion)
- [Email Verification](#email-verification)
- [Phone Verification](#phone-verification)
- [Social Profile Verification](#social-profile-verification)
- [Contact Storage & Deduplication](#contact-storage--deduplication)
- [Contact Export](#contact-export)
- [CRM Push](#crm-push)
- [Goal Mode](#goal-mode)
- [Watch Mode for Recurring Collection](#watch-mode-for-recurring-collection)
- [Data Sources](#data-sources)
- [Best Practices](#best-practices)
- [Ethics & Limitations](#ethics--limitations)
- [Tool Reference](#tool-reference)

---

## Pipeline Overview

```
Query → 1. Query Formulation → 2. Social Search → 3. Company Enrichment
                                              ↘ 4. Email/Phone Verification
                                                      ↘ 5. Contact DB
                                                           ↘ 6. CRM Push
```

The full end-to-end pipeline:

```
Query: "Find contacts of CEOs at IT companies in Moscow"
    │
    ▼
1. Plan: coordinator decomposes into subtasks
    │
    ├─► Agent 1: Company list (USRLE aggregators)
    │     └─► search_business_directory, web_search, web_fetch
    │
    ├─► Agent 2: LinkedIn profiles of CEO/CTO
    │     └─► search_social, enrich_person
    │
    ├─► Agent 3: Contacts from official websites
    │     └─► parse_corporate_site, extract_contacts
    │
    └─► Agent 4: Government/commercial databases
          └─► web_search, web_fetch, python_exec
    │
    ▼
2. Extraction: extract_contacts (email, phone, social)
    │
    ▼
3. Verification: verify_email, verify_phone, verify_social_profile
    │
    ▼
4. Enrichment: enrich_company, enrich_person
    │
    ▼
5. Storage: ContactDb (SQLite/PG) + deduplication
    │
    ▼
6. Sync: CRM (amoCRM/Bitrix24/HubSpot)
    │
    ▼
7. Report: summary.md + contact table + export (CSV/vCard/JSON/Excel)
```

The **coordinator** decomposes a natural-language query into per-data-source subtasks. Each researcher agent runs **in parallel** — all OSINT tools are read-only and concurrency-safe. Tool calls peak at ~10–13 concurrent executions, saving minutes of wall-clock time per run.

Each agent's raw output funnels through the shared middle stages: extraction → verification → enrichment → storage → sync → report.

---

## OSINT Capabilities

| Feature | Tools |
|---------|-------|
| Contact extraction | `extract_contacts` |
| Lead search | `find_leads` |
| Business directories | `search_business_directory` (2GIS, Google Maps, Yandex Maps, Yellow Pages) |
| Social networks | `search_social` |
| Corporate websites | `parse_corporate_site` |
| News/mentions | `search_news` |
| Email verification | `verify_email` |
| Phone verification | `verify_phone` |
| Social profile verification | `verify_social_profile` |
| Company enrichment | `enrich_company` |
| Person enrichment | `enrich_person` |
| Email pattern suggestion | `suggest_emails` (inferred from name + domain) |
| Contact storage | `ContactDb` (SQLite / PostgreSQL) |
| CRM sync | amoCRM, Bitrix24, HubSpot |

The capability set breaks down into four layers:

1. **Collection** — `extract_contacts`, `find_leads`, `search_business_directory`, `search_social`, `parse_corporate_site`, `search_news` gather raw material from the open web.
2. **Verification** — `verify_email`, `verify_phone`, `verify_social_profile` check that harvested contacts are real before they enter the database.
3. **Enrichment** — `enrich_company`, `enrich_person` widen each record with firmographics, technologies, job titles, and social links.
4. **Persistence & Distribution** — `ContactDb` stores deduplicated records; `save_contacts` optionally pushes them into a configured CRM.

---

## Query Formulation

Good queries are the cheapest optimisation in the entire pipeline. The planner decomposes your natural-language query into parallel subtasks; vague queries produce broad sweeps that waste time on irrelevant results.

### Anatomy of an Effective Lead-Gen Query

| Component | Example | Why It Matters |
|-----------|---------|----------------|
| **Industry** | `IT companies`, `fintech startups`, `SaaS` | Filters the company-first pass to relevant directories |
| **Location** | `in Berlin`, `Moscow`, `Dubai` | Scopes business directory searches (2GIS, Google Maps, Yandex) |
| **Company size** | `10-50 employees`, `Series A-B` | Avoids one-person shops and enterprise giants |
| **Roles** | `CEO, CTO, Head of Engineering` | Converts a company list into person-level leads |
| **Output format** | `--output ./leads/` | Writes summary, contact table, and exports to disk |

### Examples

```bash
# Basic: broad industry + location
fathom run \
  "Find contacts of executives at IT companies in Moscow. \
   Extract emails, phones, LinkedIn profiles." \
  --output ./leads/

# Targeted: specific size band + named roles
fathom run \
  "Find 20 SaaS companies in Berlin (Series A-B). \
   Collect emails of founders and CTOs." \
  --output ./berlin-saas/

# Industry + geography + decision-maker roles
fathom run \
  "Research the fintech startup market in Dubai. \
   For the top 10 companies, find contacts of decision-makers." \
  --output ./dubai-fintech/

# Precise firmographics (best results)
fathom run \
  "IT companies 10-50 employees in Moscow, OKVED 62.01. \
   Find CEO, CTO, Head of Engineering contacts with emails." \
  --output ./moscow-it/
```

### What the Planner Does

1. **Decomposes** the query into parallel sub-tasks (company list, social search, website scraping, news/mentions).
2. **Allocates** each sub-task to an independent researcher agent with its own tool set.
3. **Runs agents concurrently** — tool calls peak at 10–13 concurrent executions.
4. **Funnels** all raw output into the shared pipeline stages (extraction → verification → enrichment → storage).

### Pro Tips

- **Be specific** — `"IT companies 10-50 employees in Moscow, OKVED 62.01"` outperforms `"companies in Moscow"`.
- **Name roles** — `"CEO, CTO, Head of Engineering"` tells the planner to do a person-first pass, not just a company list.
- **Use `smart` search** — the default backend mode runs all configured search engines in parallel and fuses results with Reciprocal Rank Fusion.
- **Set up CRM** — `save_contacts` pushes to the CRM automatically when configured.
- **Check confidence scores** — every record has a `confidence` field in `[0, 1]`; filter by it for high-ROI outreach.

---

## Social Search

The `search_social` tool searches for people and companies across Twitter/X, Telegram, and LinkedIn. It is the **person-first** entry point: given a name, role, or company name, it finds social profiles.

### Tool Reference

**Tool name:** `search_social`

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | `string` (required) | Person name, company name, or keywords like `"CTO Acme Corp"` |
| `platforms` | `string[]` | `twitter` (or `x`), `telegram`, `linkedin`. Defaults to all. |
| `limit` | `integer` | Max results (default 10, max 50) |

### CLI Usage

```bash
# Search all platforms for a person
fathom run \
  "Search social media for Jane Doe, CTO at Acme Corp" \
  --output ./social/

# Target a specific platform
fathom run \
  "Search LinkedIn for CTOs at fintech companies in London" \
  --output ./linkedin/

# Search by role + company
fathom run \
  "Search Telegram and Twitter for marketing directors at SaaS companies" \
  --output ./social/
```

### Example Output

```json
{
  "platform": "linkedin",
  "profile_url": "https://linkedin.com/in/jane-doe",
  "display_name": "Jane Doe",
  "handle": "jane-doe"
}
```

### What Gets Searched

- **Twitter/X** — Twitter API v2 when `PARALLEL_TWITTER_BEARER_TOKEN` is set; otherwise falls back to web search restricted to `x.com`/`twitter.com`.
- **Telegram** — web search restricted to `t.me`, enriched by fetching the public channel preview page (name, bio, subscriber count).
- **LinkedIn** — web search restricted to `linkedin.com` (LinkedIn blocks unauthenticated scraping, so results carry no follower counts).

All failures degrade gracefully to empty results — one blocked platform never blocks the pipeline.

### Telegram Enrichment

When Telegram results are found, the tool fetches up to 5 `t.me` preview pages to extract:

- Channel/user name (from `og:title`)
- Bio (from `og:description`)
- Subscriber count (from `"N subscribers"` / `"N members"` text)

### Social Search as a Lead Source

The `find_leads` tool internally calls `search_social` with role titles from the query. Social results are cross-referenced against company names found in the directory pass: if a profile bio mentions one of the discovered companies, it is attached as a corroborated lead.

---

## Company Enrichment

The `enrich_company` tool gathers firmographics — website, industry, size, revenue, founding year, headquarters, description, and detected technologies — for a company.

### Tool Reference

**Tool name:** `enrich_company`

| Parameter | Type | Description |
|-----------|------|-------------|
| `company` | `string` (required) | Company name to enrich |
| `website` | `string` (optional) | Known website; discovered via search when omitted |

### CLI Usage

```bash
# Enrich a company by name (website discovered automatically)
fathom run \
  "Enrich company: Acme Corp" \
  --output ./enrich/

# Enrich with a known website
fathom run \
  "Enrich company: Acme Corp (acme.com)" \
  --output ./enrich/
```

### Example Output

```json
{
  "website": "https://acme.com",
  "industry": "Software Development",
  "company_size": "51-200",
  "employees": 120,
  "founded": 2015,
  "headquarters": "San Francisco, CA",
  "revenue": "$10 million",
  "description": "Acme Corp builds developer tools for teams.",
  "technologies": ["Next.js", "React", "Stripe", "HubSpot"]
}
```

### How It Works

1. **Website discovery** — searches the web for the company's official website, filtering out aggregator/crunchbase/yellowpages URLs.
2. **Homepage fetch** — downloads the homepage with a browser-like User-Agent, parses meta tags, title, and HTML.
3. **Fact extraction** — scans search snippets and homepage text for:
   - **Employee count** — patterns like `"10,000+ employees"`, `"employs 250 people"`, `"1.2k employees"` → size bucket (`11-50`, `51-200`, `201-1000`, `1001-5000`, `5000+`).
   - **Founding year** — `"founded in 1994"`, `"Founded: 2010"`.
   - **Headquarters** — `"headquartered in Dublin, Ireland"`, `"based in Berlin"`.
   - **Revenue** — `"$5.2 billion in revenue"`, `"revenue of $340 million"`.
4. **Technology detection** — scans homepage HTML against 40+ signature markers (WordPress, Shopify, Next.js, React, Vue, Angular, HubSpot, Salesforce, Stripe, Magento, Cloudflare, AWS, Google Analytics, Intercom, Zendesk, etc.).
5. **Industry classification** — keyword rules in priority order: `"software"|"saas"|"cloud"` → `"Software & SaaS"`, `"fintech"|"payment"|"banking"` → `"Fintech"`, etc.

### When to Use

- Before outreach to understand a target company's tech stack and size.
- After `find_leads` to add context to company records.
- As a standalone research step for competitor analysis.

---

## Person Enrichment

The `enrich_person` tool deepens a person record with additional attributes: full name, title, company, social links, and other public signals.

### Tool Reference

**Tool name:** `enrich_person`

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `string` (required) | Person's name |
| `company` | `string` (optional) | Company name to scope the search |

### CLI Usage

```bash
fathom run \
  "Enrich person: Jane Doe from Acme Corp" \
  --output ./enrich/
```

### Example Output

```json
{
  "name": "Jane Doe",
  "title": "CEO",
  "company": "Acme Corp",
  "email": "jane.doe@acme.com",
  "phone": "+74957107580",
  "socials": [
    {"platform": "linkedin", "url": "https://linkedin.com/in/jane-doe"},
    {"platform": "twitter", "url": "https://twitter.com/janedoe"}
  ]
}
```

---

## Business Directory Search

The `search_business_directory` tool queries business directories in parallel to find companies matching a query.

### Tool Reference

**Tool name:** `search_business_directory`

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | `string` (required) | Search query (industry, location, keywords) |
| `limit` | `integer` | Max results per directory (default 10) |

### Supported Directories

| Directory | Region | API Key Required |
|-----------|--------|-----------------|
| **2GIS** | CIS countries | `PARALLEL_2GIS_API_KEY` |
| **Google Maps / Places** | Global | `PARALLEL_GOOGLE_PLACES_API_KEY` |
| **Yandex Maps** | Russia/CIS | `PARALLEL_YANDEX_MAPS_API_KEY` |
| **Yellow Pages** | US / International | No key required |

### CLI Usage

```bash
fathom run \
  "Search business directories for IT companies in Moscow" \
  --output ./dirs/
```

### How It Works

- Queries up to four directories **in parallel** and merges the results.
- Merged listings are deduplicated by (name, address) — the first occurrence is kept, but phone/website/email fields are **backfilled** from duplicates.
- When a directory is missing its API key, it is simply not queried (graceful degradation).

---

## Corporate Website Parsing

The `parse_corporate_site` tool targets the highest-yield pages of a corporate domain to extract contacts, team data, and structured markup.

### Tool Reference

**Tool name:** `parse_corporate_site`

| Parameter | Type | Description |
|-----------|------|-------------|
| `url` | `string` (required) | Company website URL |

### How It Works

- Targets Team/About pages, contact pages, and press releases.
- Discovers pages via common URL conventions (`/team`, `/about`, `/contacts`, `/press`) and team-card CSS selectors.
- Parses Schema.org and JSON-LD markup for machine-readable name/contact blocks.
- The site is fetched once and reused across extractors — a full company pass needs only one download.
- Handles sites that return errors gracefully.

### CLI Usage

```bash
fathom run \
  "Parse corporate site acme.com for contacts" \
  --output ./corp/
```

---

## News & Mentions

The `search_news` tool scans news sources for entity discovery and person intel.

### Tool Reference

**Tool name:** `search_news`

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | `string` (required) | Search keywords |

### News Backends

- **Serper News API**
- **Google News RSS**

### How It's Used

News/mentions serve two purposes:

1. **Entity discovery** — a round-up article naming the top fintech companies in Dubai is often the fastest route to a company list.
2. **Person intel** — CEO announcements, funding news with executive quotes.

News results rarely contain direct contacts but reliably identify who matters where. Entity extraction deduplicates repeated mentions of the same person/company across articles.

### CLI Usage

```bash
fathom run \
  "Search news for fintech startups in Dubai" \
  --output ./news/
```

---

## Email Extraction & Suggestion

### Email Extraction

Extraction is **deterministic and layered**:

1. **Plain-text regex** — scans the corpus for standard email patterns.
2. **Deobfuscation** — handles `name [at] domain [dot] com`, `name (at) domain (dot) com`.
3. **Structured data** — reads `mailto:` anchors and JSON-LD blocks.

Results are deduplicated **keyed by normalized email** (case-insensitive, whitespace trimmed). When the same address appears in both plain and obfuscated form, the higher-confidence plain match wins.

**Confidence scoring:**

| Source | Confidence |
|--------|-----------|
| Plain text / `mailto:` | 0.95 |
| Obfuscated (`[at]` / `(at)`) | 0.70 |

### Email Pattern Suggestion (`suggest_emails`)

When you have a person's name and a company domain, the system generates candidate addresses using common corporate patterns:

```bash
fathom run \
  "Suggest email for Jane Doe at acme.com" \
  --output ./suggest/
```

Patterns tried (in order):

| # | Pattern | Example |
|---|---------|---------|
| 1 | `first.last@domain` | `jane.doe@acme.com` |
| 2 | `firstinitial.last@domain` | `j.doe@acme.com` |
| 3 | `first@domain` | `jane@acme.com` |
| 4 | `firstlast@domain` | `janedoe@acme.com` |
| 5 | `first_initial_last@domain` | `jdoe@acme.com` |
| 6 | `first.lastinitial@domain` | `jane.d@acme.com` |

When colleagues' emails are already known on the same domain, the tool **detects the structural pattern** (e.g., `first.last@` vs `firstinitiallast@`) and generates only matching candidates. These candidates can then be verified with `verify_email` + `smtp_check`.

---

## Email Verification

The `verify_email` tool performs a **multi-signal check** to determine if an email address is deliverable.

### Tool Reference

**Tool name:** `verify_email`

| Parameter | Type | Description |
|-----------|------|-------------|
| `email` | `string` (required) | Email address to verify |
| `smtp_check` | `boolean` (optional) | Run SMTP probe (default: `false`) |

### Verification Stages

| Stage | What It Checks | Cost |
|-------|---------------|------|
| **Syntax** | RFC 5322 subset: one `@`, valid local part, dotted domain, non-numeric TLD | Free, instant |
| **Domain/MX** | DNS-over-HTTPS MX lookup (Google → Cloudflare fallback); A-record fallback if no MX exists | Fast, cached per session |
| **Disposable** | Known throwaway domains (mailinator.com, yopmail.com, 10minutemail.com, …) | Free, instant |
| **Role-based** | Local parts like `info@`, `support@`, `admin@`, `sales@`, `noreply@` | Free, instant |
| **SMTP probe** | Connects to best MX host on port 25, runs `HELO`/`MAIL FROM`/`RCPT TO` (never sends data) | Slow, 10s timeout |

The SMTP probe **never sends message content** and bails before `DATA` — it is safe and non-spamming. MX lookups are cached per session (256 entries, 10-minute TTL) so repeated verifications never re-hit the network.

### CLI Usage

```bash
# Basic verification
fathom run \
  "Verify email: info@acme.com" \
  --output ./verify/

# With SMTP probe (checks if mailbox actually accepts mail)
fathom run \
  "Verify email with SMTP check: jane.doe@acme.com" \
  --output ./verify/
```

### Example Output

```json
{
  "email": "jane.doe@acme.com",
  "is_valid_syntax": true,
  "domain_exists": true,
  "mx_records": ["mx1.acme.com", "mx2.acme.com"],
  "is_disposable": false,
  "is_role_based": false,
  "smtp_check": {
    "accepted": true,
    "mx_host": "mx1.acme.com",
    "response": "250 OK"
  },
  "confidence": 0.95
}
```

### Confidence Scoring

```
confidence = syntax(0.25) + domain_exists(0.25) + !disposable(0.25) + smtp_accepted(0.25)
```

| Confidence | Meaning | Action |
|-----------|---------|--------|
| 0.90–1.00 | Verified, non-role, SMTP-accepted | Highest-ROI outreach |
| 0.75–0.89 | Syntax valid, domain exists, not disposable | Good for bulk sequences |
| 0.50–0.74 | Valid but role-based or disposable | Use with caution |
| < 0.50 | Unverified or syntax failure | Discard or re-verify |

---

## Phone Verification

The `verify_phone` tool validates and normalizes phone numbers to **E.164** format.

### Tool Reference

**Tool name:** `verify_phone`

| Parameter | Type | Description |
|-----------|------|-------------|
| `phone` | `string` (required) | Phone number in any format |
| `default_country` | `string` (optional) | ISO 3166-1 alpha-2 for local format numbers |

### CLI Usage

```bash
# With international prefix
fathom run \
  "Verify phone: +7 (495) 710-75-80" \
  --output ./verify/

# Local format with default country
fathom run \
  "Verify phone: (415) 555-2671 with default country US" \
  --output ./verify/
```

### Example Output

```json
{
  "input": "+7 (495) 710-75-80",
  "normalized": "+74957107580",
  "country_code": "RU",
  "is_valid": true,
  "is_mobile": false,
  "line_type": "Fixed-line"
}
```

Phone verification uses Google's libphonenumber metadata in-process — no external API call, so it is fast enough to run on every harvested number in a batch.

---

## Social Profile Verification

The `verify_social_profile` tool confirms that a social profile URL actually resolves.

### Tool Reference

**Tool name:** `verify_social_profile`

| Parameter | Type | Description |
|-----------|------|-------------|
| `url` | `string` (required) | Social profile URL |

### Supported Platforms

X/Twitter, Instagram, LinkedIn, Facebook, GitHub, TikTok, YouTube, Telegram, VK, Medium, Threads, Reddit, Pinterest, Twitch.

### CLI Usage

```bash
fathom run \
  "Verify social profile: https://linkedin.com/in/jane-doe" \
  --output ./verify/

fathom run \
  "Verify social profile: https://github.com/torvalds" \
  --output ./verify/
```

### Example Output

```json
{
  "url": "https://github.com/torvalds",
  "platform": "github",
  "username": "torvalds",
  "display_name": "Linus Torvalds",
  "followers": 245000,
  "exists": true
}
```

**Note:** LinkedIn, Instagram, and X may return HTTP 403 (bot protection). In that case `exists` is `false` with an explanatory note — treat as "unconfirmed", not "deleted".

---

## Contact Storage & Deduplication

The `save_contacts` tool persists harvested contacts into the contact database (SQLite or PostgreSQL), deduplicates against existing records, and optionally pushes to the CRM.

### Tool Reference

**Tool name:** `save_contacts`

| Parameter | Type | Description |
|-----------|------|-------------|
| `contacts` | `object[]` (required) | Array of contacts — each needs at least one of `email`/`phone`/`name` |
| `push_crm` | `boolean` (optional) | Also push to CRM (default: `true`) |

### Contact Input Fields

| Field | Type | Description |
|-------|------|-------------|
| `email` | `string` | Email address |
| `phone` | `string` | Phone number |
| `name` | `string` | Full name |
| `title` | `string` | Job title |
| `company` | `string` | Company name |
| `socials` | `object[]` | `{platform, url?, username?}` |
| `tags` | `string[]` | Free-form tags |
| `notes` | `string` | Free-text notes |
| `source` | `string` | URL or tool the contact came from |

### Deduplication

Deduplication is **keyed by normalized email or phone**:

- **Email normalization** — `trim().toLowercase()`
- **Phone normalization** — keep only ASCII digits

When a new record matches an existing one, the data is **merged** rather than duplicated:
- Blank fields are filled from the new record.
- Social profiles, tags, and notes are *appended* (no duplicates within each field).
- The merge is atomic inside the store (TOCTOU-safe).

### Configuration

**SQLite** (default, zero setup):

```toml
[contacts]
db_path = "./contacts.db"
```

**PostgreSQL** (production / shared):

```toml
[contacts]
pg_url = "postgres://user:pass@localhost/contacts"
```

### Database Schema

```
contacts
  ├── id, email, phone, name, title, company, source, timestamps
  ├── social_profiles  → contact_id, platform, url, username
  ├── companies        → name, website, industry, size, location
  ├── tags             → contact_id, tag
  └── notes            → contact_id, note
```

### Autosave

The runtime automatically persists contacts after `extract_contacts` and `find_leads` via autosave helpers. This ensures harvested data reaches the database regardless of whether the LLM remembers to call `save_contacts` explicitly.

---

## Contact Export

Contacts can be exported from the database in several formats.

### Export Configuration

```toml
[export]
format = "html"    # pdf | html | json | docx (pdf/docx require pandoc)
```

### Supported Formats

| Format | File Extension | Use Case |
|--------|---------------|----------|
| **CSV** | `.csv` | Excel / Google Sheets / mail merge |
| **vCard** | `.vcf` | Outlook / Contacts address books |
| **JSON** | `.json` | Programmatic handoff |
| **Excel** | `.xlsx` | Polished client deliverables |
| **HTML** | `.html` | Self-contained report with embedded CSS |
| **PDF** | `.pdf` | Requires pandoc on system path |
| **DOCX** | `.docx` | Requires pandoc on system path |

Because the database already holds deduplicated, verified data, exports inherit that quality — no post-export cleaning required.

---

## CRM Push

Contacts are automatically pushed to the configured CRM when `save_contacts` runs with `push_crm: true` (the default).

### Supported CRMs

| Provider | Configuration |
|----------|---------------|
| **amoCRM** | `provider = "amocrm"`, `domain`, `api_key` |
| **Bitrix24** | `provider = "bitrix24"`, `domain`, `api_key` |
| **HubSpot** | `provider = "hubspot"`, `api_key` |

### Configuration Examples

```toml
[crm]
provider = "amocrm"
domain = "yourcompany"    # yourcompany.amocrm.ru
api_key = "your-api-key"
```

```toml
[crm]
provider = "bitrix24"
domain = "yourcompany"    # yourcompany.bitrix24.ru
api_key = "your-api-key"
```

```toml
[crm]
provider = "hubspot"
api_key = "your-private-app-token"
```

### Safety

`save_contacts` sits in the **default approval tools** list — a human operator must explicitly approve CRM pushes in production. This is the gate where data leaves the research environment and enters the sales system.

### Resilience

Each contact push gets **one retry** for transient network errors. The tool's JSON summary separates `crm_pushed` from push errors so failures are visible rather than silent.

---

## Goal Mode

Beyond the basic fan-out, the coordinator runs **Goal Mode** — a quality loop specifically valuable for lead-gen queries, where partial results are the norm.

### How It Works

1. After the initial agents finish, an **LLM judge** reviews everything collected against the *original goal*.
2. If concrete gaps remain (e.g., "no LinkedIn profiles found for 12 of 20 targets", "CTO contacts missing for 5 companies"), the judge proposes up to 3 gap-filling subtasks.
3. A **replan round** launches to close exactly those gaps — not a blind re-run.
4. Up to `replan_rounds` such rounds run (configurable, default 1).
5. The loop stops early as soon as the judge deems the goal met.

### Configuration

```toml
[agent]
replan_rounds = 1   # default; 0 disables Goal Mode entirely
```

### Benefits for Lead Generation

- Partial results are the norm — Goal Mode turns "we found 18 of 20 CTOs" into "let me find the last 2".
- Each replan round is capped by the remaining agent/session token budget.
- The judge never re-runs what already succeeded.

---

## Watch Mode for Recurring Collection

Watch mode turns a one-shot research query into a **repeating harvest loop** that detects new contacts across runs and alerts you via configured notification channels.

### How `--repeat` Works

The `--repeat <SECS>` flag on `fathom run` puts the process into a loop:

```bash
fathom run "<QUERY>" --repeat <SECONDS> [--output <DIR>] [--profile <NAME>]
```

```bash
fathom run "Find CTOs at European fintech startups" --repeat 21600
```

### Loop Flow

```
Run research & harvest contacts
    │
    ▼
Diff: compare against previous known contacts
    │
    ├── New contacts found → send alerts (webhook/email/Telegram)
    │
    └── No new contacts → silent loop
    │
    ▼
Sleep(repeat_seconds - run_duration)
    │
    ▼
Run again
```

### Key Properties

1. **Iteration 1 establishes a baseline.** The full research runs, contacts are harvested and saved to the contact database. The set of all known identity keys is captured.
2. **Subsequent iterations diff** — the current database state is compared against the known identity key set from the previous iteration. Only genuinely new contacts trigger alerts.
3. **Sleep is adaptive.** The loop waits `repeat_seconds` minus the time the research run took, with a minimum of 5 seconds.
4. **Identity keys** are normalised tokens: normalized email, normalized phone (digits only), and normalized social profile URL (lowercased). A contact is considered *new* when **none** of its identity keys exist in the previous set.

### Notifications in Watch Mode

Watch mode uses the same `[notifications]` configuration as session completion alerts — but alerts are sent **only for new contacts**.

| Event | Description | Channels |
|-------|-------------|----------|
| `watch.new_contacts` | New contacts found in a watch iteration | All configured channels |
| `session.completed` | Each research run finishes successfully | Via `finalize_session` |

**Example webhook payload:**

```json
{
  "event": "watch.new_contacts",
  "subject": "Watch: 3 new contact(s) for \"CTOs at European fintech\"",
  "text": "Watch diff for \"CTOs at European fintech\": 3 new contact(s)\n  + Maria Ivanova (CEO) @ Acme <ceo@acme.ru>\n  + John Smith (CTO) @ Beacon AI <john@beacon.ai>\n  + Alice Wang (Head of Engineering) @ CloudSync <alice@cloudsync.io>"
}
```

**Example email notification:**

```
Subject: Watch: 3 new contact(s) for "CTOs at European fintech"

Watch diff for "CTOs at European fintech": 3 new contact(s)
  + Maria Ivanova (CEO) @ Acme <ceo@acme.ru>
  + John Smith (CTO) @ Beacon AI <john@beacon.ai>
  + Alice Wang (Head of Engineering) @ CloudSync <alice@cloudsync.io>
```

### Systemd Service for Watch Mode

```ini
[Unit]
Description=Fathom — scheduled harvesting (watch mode)
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/fathom run \
  "Find CTOs at European fintech startups" \
  --output /data/watch/fintech-ctos \
  --repeat 21600
Restart=on-failure
RestartSec=30

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable fathom-watch
sudo systemctl start fathom-watch
sudo systemctl status fathom-watch
journalctl -u fathom-watch -f
```

### Cron Alternative

For shorter intervals, cron can run one-shot research sessions. Note that **without `--repeat`**, each cron invocation is a fresh run with no diff tracking against the previous run — the contact database persists, so `save_contacts` deduplication works, but watch-mode alerts are not triggered.

```cron
0 */6 * * * /usr/local/bin/fathom run "Find CTOs at European fintech startups" --output /data/watch/fintech-ctos >> /var/log/fathom-watch.log 2>&1
```

---

## Data Sources

### Business Directories

| Directory | Region | API Key |
|-----------|--------|---------|
| 2GIS | CIS countries | `PARALLEL_2GIS_API_KEY` |
| Google Maps / Places | Global | `PARALLEL_GOOGLE_PLACES_API_KEY` |
| Yandex Maps | Russia/CIS | `PARALLEL_YANDEX_MAPS_API_KEY` |
| Yellow Pages | US / International | None (keyless) |

`search_business_directory` queries up to four directories in parallel, deduplicates by (name, address), and backfills fields from duplicates.

### USRLE Aggregators (Russia)

- rusprofile.ru
- list-org.com
- sbis.ru
- companies.rbc.ru

These expose the Unified State Register of Legal Entities — filings that give legal identifiers (**TIN/PSRN**), legal address, registration date, and founder lists. They are the *company-first* entry point for RU-focused lead generation, guaranteeing that outreach targets are legal entities rather than hobby projects.

### Corporate Websites

- Team pages, About pages, Contacts pages, Press releases
- Schema.org markup, JSON-LD

`parse_corporate_site` targets the highest-yield pages via common URL conventions (`/team`, `/about`, `/contacts`, `/press`) and team-card CSS selectors.

### Social Networks

- Twitter/X — API v2 or web search fallback
- Telegram — web search + `t.me` preview enrichment
- LinkedIn — web search (anti-bot bypass may be needed)

### News

- Serper News API
- Google News RSS

For entity discovery and person intel.

---

## End-to-End Pipeline Examples

### Full Pipeline (Single Command)

```bash
fathom run \
  "Find contacts of CEOs of IT companies in Moscow. \
   Extract emails and phone numbers." \
  --output ./leads/
```

This single command triggers the entire pipeline:

```
1. Plan: coordinator decomposes into 4 parallel agents
   ├─ Agent 1: Company list (USRLE aggregators, directories)
   ├─ Agent 2: LinkedIn profiles of CEOs
   ├─ Agent 3: Contacts from official websites
   └─ Agent 4: Government/commercial databases
       │
       ▼
2. Extract → extract_contacts (email, phone, social)
       │
       ▼
3. Verify → verify_email, verify_phone, verify_social
       │
       ▼
4. Enrich → enrich_company, enrich_person
       │
       ▼
5. Store → ContactDb (SQLite/PG) + dedup
       │
       ▼
6. Sync → CRM (amoCRM/Bitrix24/HubSpot)
       │
       ▼
7. Report → summary.md + contact table + export (CSV/vCard)
```

### Manual Step-by-Step (MCP / Tool Invocation)

If you prefer to drive each tool manually:

```json
// Step 1: Find leads
{
  "tool": "find_leads",
  "args": {
    "industry": "IT",
    "location": "Moscow",
    "company_size": "10-50 employees",
    "role_titles": ["CEO", "CTO"],
    "limit": 10
  }
}

// Step 2: Enrich companies found
{
  "tool": "enrich_company",
  "args": {
    "company": "Acme Corp"
  }
}

// Step 3: Enrich people found
{
  "tool": "enrich_person",
  "args": {
    "name": "Jane Doe",
    "company": "Acme Corp"
  }
}

// Step 4: Search social profiles
{
  "tool": "search_social",
  "args": {
    "query": "Jane Doe Acme Corp",
    "platforms": ["linkedin", "twitter"],
    "limit": 5
  }
}

// Step 5: Verify emails
{
  "tool": "verify_email",
  "args": {
    "email": "jane.doe@acme.com",
    "smtp_check": true
  }
}

// Step 6: Verify phones
{
  "tool": "verify_phone",
  "args": {
    "phone": "+7 (495) 710-75-80",
    "default_country": "RU"
  }
}

// Step 7: Verify social profiles
{
  "tool": "verify_social_profile",
  "args": {
    "url": "https://linkedin.com/in/jane-doe"
  }
}

// Step 8: Save to database (and push to CRM)
{
  "tool": "save_contacts",
  "args": {
    "contacts": [
      {
        "email": "jane.doe@acme.com",
        "phone": "+74957107580",
        "name": "Jane Doe",
        "title": "CEO",
        "company": "Acme Corp",
        "socials": [
          {
            "platform": "linkedin",
            "url": "https://linkedin.com/in/jane-doe",
            "username": "jane-doe"
          }
        ],
        "tags": ["CEO", "IT", "Moscow"],
        "source": "find_leads"
      }
    ],
    "push_crm": true
  }
}
```

### Example Queries

#### Finding Company Executives

```bash
fathom run \
  "Find contacts of executives (CEO, CTO) at small IT companies in Moscow. \
   Extract emails, phones, LinkedIn profiles." \
  --output ./leads/
```

**Result:** a table of companies with TIN/PSRN, CEO, email, phones, LinkedIn candidates.

#### Finding SaaS Founders

```bash
fathom run \
  "Find 20 Series A-B SaaS companies in Berlin. \
   Collect emails and LinkedIn profiles of founders and CTOs." \
  --output ./berlin-saas/
```

#### Industry Analysis + Contacts

```bash
fathom run \
  "Research the fintech startup market in Dubai. \
   For the top 10 companies, find contacts of decision-makers." \
  --output ./dubai-fintech/
```

---

## What Gets Extracted

### Email Addresses

- Regex patterns for standard emails
- Deobfuscation: `name [at] domain [dot] com`, `name (at) domain (dot) com`
- From `mailto:` links, JSON-LD blocks
- **Confidence scoring**: plain (0.95), obfuscated (0.70)
- Deduplicated keyed by normalized email

### Phone Numbers

- International formats (`+1`, `+7`, `+44`, `+86`, …)
- Local formats with area codes
- Normalization to **E.164** via libphonenumber
- Country detection, mobile/landline classification

### Social Networks

| Platform | URL Patterns | Handle Patterns |
|----------|-------------|-----------------|
| LinkedIn | `linkedin.com/in/`, `linkedin.com/company/` | — |
| Twitter/X | `twitter.com/`, `x.com/` | `@username` |
| Instagram | `instagram.com/` | `@username` |
| Telegram | `t.me/` | `@username` |
| Facebook | `facebook.com/` | — |

Social profiles are extracted as (platform, handle/username, profile URL) triples. Keyed deduplication collapses duplicates per platform: when the same identity appears as both a bare handle (e.g., `@durov`) and a full URL (e.g., `t.me/durov`), the URL-bearing entry wins.

### Persons

- Name, title, company
- Email, phone, social networks
- Deduplicated by normalized name

### Companies

- Name, website, industry, size, location
- Employee list (from team pages)
- Technologies (from homepage HTML analysis)

---

## Best Practices

### Query Design

1. **Stack filters** — industry + location + size + role together.
2. **Use OKVED codes** for Russian companies — the USRLE aggregators search by them.
3. **Name role titles explicitly** — the planner uses them to set `role_titles` in `find_leads`.
4. **Set `--output`** — results are written to disk; without it they are only displayed in the terminal.

### Performance

- **Parallelise by default** — the planner runs agents concurrently; you don't need to manage this.
- **SMTP probes are slow** — only enable `smtp_check` for short lists of high-priority leads.
- **MX lookups are cached** per session — repeated verifications of the same domain hit cache, not the network.
- **Set `limit`** — `find_leads` defaults to 10; increase to 50–100 for broad sweeps, decrease for quick checks.
- **Use `smart` search mode** — parallel backends yield more results.

### Data Quality

- **Enrich before verifying** — `enrich_person` often finds contact details that the initial extraction missed.
- **Verify in batches** — verification tools are read-only and parallel-safe.
- **Corroborate across platforms** — an email found on both a company site and a LinkedIn profile is more reliable.
- **Use `enrich_entities: true`** in `extract_contacts` to get LLM-assisted person/company extraction from team pages.
- **Filter by confidence** — prioritize records with `confidence >= 0.75`.

### Responsible Use

- Use only **open public data**.
- Comply with **GDPR** (EU) and **152-FZ** (Russia) when handling personal data.
- **Do not spam** extracted contacts.
- Respect `robots.txt` and rate limits.
- `save_contacts` requires operator approval for CRM pushes — use this gate intentionally.

---

## Ethics & Limitations

### Technical Limitations

| Source | Limitation | Fallback |
|--------|-----------|----------|
| LinkedIn | Returns HTTP 999 (anti-bot) | Falls back to general web search |
| 2GIS / Google Maps | Require API keys | Skipped gracefully when key is missing |
| Bot-blocking sites | 403 Forbidden | Reported and skipped |
| Instagram / X | May return 403 (bot protection) | Treat as "unconfirmed" |

These are accepted constraints rather than bugs: each blocked source degrades to a fallback, and everything else continues.

### Result Honesty

Agents explicitly mark uncertainty:

| Annotation | Meaning |
|-----------|---------|
| `"requires verification"` | Data not confirmed |
| `"not found"` | Contact not discovered |
| `"HTTP 999"` | Source blocked access |
| `"match unlikely"` | Low confidence |

Low-confidence results remain in the export but carry their flags, letting users filter by confidence.

---

## Tool Reference Summary

| Tool | Purpose | Key Inputs |
|------|---------|------------|
| `find_leads` | Full lead-generation pipeline | `industry`, `location`, `company_size`, `role_titles`, `limit` |
| `search_social` | Social media people/company search | `query`, `platforms`, `limit` |
| `enrich_company` | Company firmographics | `company`, `website` (optional) |
| `enrich_person` | Person profile enrichment | `name`, `company` (optional) |
| `extract_contacts` | Email/phone/social extraction from text/HTML/URL | `text`, `html`, `url`, `enrich_entities` |
| `verify_email` | Email deliverability check | `email`, `smtp_check` |
| `verify_phone` | Phone number validation + normalization | `phone`, `default_country` |
| `verify_social_profile` | Social profile existence check | `url` |
| `suggest_emails` | Email pattern generation | name + domain (inferred) |
| `search_business_directory` | Business directory lookup | `query`, `limit` |
| `search_news` | News/mentions search | `query` |
| `parse_corporate_site` | Corporate website parsing | `url` |
| `save_contacts` | Persist to DB + CRM push | `contacts`, `push_crm` |

---

## Configuration Reference

### Contact Database

```toml
[contacts]
db_path = "./contacts.db"              # SQLite (default)
pg_url = "postgres://user:pass@localhost/contacts"  # PostgreSQL
```

### Export

```toml
[export]
format = "html"    # pdf | html | json | docx
```

### CRM

```toml
[crm]
provider = "amocrm"    # amocrm | bitrix24 | hubspot
domain = "yourcompany" # yourcompany.amocrm.ru (amoCRM/Bitrix24)
api_key = "your-api-key"
```

### Goal Mode

```toml
[agent]
replan_rounds = 1   # 0 disables Goal Mode
```

### Search Backend

```toml
[search]
backend = "smart"    # linkup|exa|tavily|serper|brave|parallel|duckduckgo|hybrid|smart
```

`smart` mode runs all configured backends in parallel, deduplicates by URL, and ranks with Reciprocal Rank Fusion. Recommended for lead generation.

### Notifications

```toml
[notifications]
webhook_url = "https://hooks.example.com/webhook"
email_to = "team@company.com"
email_from = "fathom@company.com"
smtp_host = "smtp.company.com"
smtp_port = 587
smtp_username = "user"
smtp_password = "pass"
telegram_bot_token = "123456:ABC-DEF1234"
telegram_chat_id = "-1001234567890"
```

### Environment Variables (API Keys)

| Variable | Purpose |
|----------|---------|
| `PARALLEL_2GIS_API_KEY` | 2GIS directory access |
| `PARALLEL_GOOGLE_PLACES_API_KEY` | Google Maps/Places access |
| `PARALLEL_YANDEX_MAPS_API_KEY` | Yandex Maps access |
| `PARALLEL_TWITTER_BEARER_TOKEN` | Twitter API v2 access |

---

## Summary

Fathom's OSINT and lead generation pipeline is a **multi-stage, parallel-safe** system that:

1. **Decomposes** queries into parallel research tracks (companies, social, websites, news).
2. **Extracts** contacts via deterministic layered heuristics (email, phone, social).
3. **Verifies** every contact with syntax, DNS, disposable, and optional SMTP checks.
4. **Enriches** records with firmographics, technologies, and social links.
5. **Stores** deduplicated data in SQLite or PostgreSQL.
6. **Syncs** to CRM (amoCRM, Bitrix24, HubSpot) with operator approval.
7. **Exports** to CSV, JSON, vCard, Excel, HTML, PDF, or DOCX.
8. **Repeats** via watch mode with diff-based alerting for ongoing collection.
9. **Self-improves** via Goal Mode — an LLM judge fills gaps with targeted replanning rounds.

The key principle: specificity is the cheapest optimization, confidence scoring is the thread that ties every stage together, and graceful degradation ensures partial results are always better than no results.