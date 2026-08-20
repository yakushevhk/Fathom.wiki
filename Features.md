# Features

A comprehensive overview of every feature area in Fathom — from hierarchical sub-agents and search backends to OSINT pipelines, semantic memory, background jobs, HTTP API, MCP integration, TUI, and more.

---

## Table of Contents

1. [Hierarchical Sub-Agents](#1-hierarchical-sub-agents)
2. [Seven Search Backends](#2-seven-search-backends)
3. [OSINT & Lead Generation Pipeline](#3-osint--lead-generation-pipeline)
4. [63-Tool Catalog](#4-63-tool-catalog)
5. [Semantic Memory (Absorb, Hybrid Search, Entity Graph)](#5-semantic-memory-absorb-hybrid-search-entity-graph)
6. [Durable Background Jobs](#6-durable-background-jobs)
7. [HTTP API & Dashboard](#7-http-api--dashboard)
8. [MCP Client & Server](#8-mcp-client--server)
9. [TUI (Terminal UI)](#9-tui-terminal-ui)
10. [Context Management](#10-context-management)
11. [Computer Use (Playwright)](#11-computer-use-playwright)
12. [Governance & Safety](#12-governance--safety)
13. [Coworkers & Schedules](#13-coworkers--schedules)
14. [Credentials Vault](#14-credentials-vault)
15. [Notifications & Observability](#15-notifications--observability)
16. [Goal Mode](#16-goal-mode)
17. [Watch Mode](#17-watch-mode)
18. [Approval Flow](#18-approval-flow)
19. [Question Tool](#19-question-tool)
20. [Export Formats](#20-export-formats)
21. [CRM Sync](#21-crm-sync)
22. [Hooks System](#22-hooks-system)
23. [Profiles (Personas)](#23-profiles-personas)
24. [Multi-Model Routing](#24-multi-model-routing)
25. [File Memory & Skills](#25-file-memory--skills)

---

## 1. Hierarchical Sub-Agents

Fathom implements a **tree of agents** architecture where a coordinator agent decomposes a query into sub-tasks and spawns researcher agents, which can themselves spawn child agents (depth-limited). This forms a live, parallel execution tree.

### Architecture

```
User Query
    │
    ▼
┌──────────────┐
│  Coordinator │  (depth 0 — plans, delegates, synthesizes)
│  (planner)   │
└──────┬───────┘
       │ spawn_agent (fan-out)
       │
       ├────────────────┬────────────────┐
       ▼                ▼                ▼
  ┌──────────┐    ┌──────────┐    ┌──────────┐
  │Researcher│    │Researcher│    │ Analyst  │  (depth 1)
  │ (web)    │    │ (browser)│    │ (verify) │
  └────┬─────┘    └────┬─────┘    └──────────┘
       │               │
       ▼               ▼
  ┌──────────┐    ┌──────────┐
  │Researcher│    │Researcher│  (depth 2 — depth-limited)
  │ (subtask)│    │ (subtask)│
  └──────────┘    └──────────┘
```

### Agent Roles

| Role | Description | Can Spawn Children? |
|------|-------------|-------------------|
| `coordinator` | Plans the research strategy, decomposes the query, delegates to researchers, synthesizes final output | Yes (fan-out) |
| `researcher` | Executes searches across backends, scrapes pages, runs browser automation, gathers raw data | Yes (depth-limited) |
| `analyst` | Cross-references findings, identifies contradictions, enriches entities, produces structured observations | Yes (depth-limited) |
| `verifier` | Fact-checks claims against live sources and memory, assigns confidence scores | No |
| `writer` | Produces the final deliverable (PDF, HTML, JSON, DOCX, or Markdown) with citations | No |

### Runtime Engine

Under the hood, the agent system is powered by a **`JoinSet`-based runtime**:

- Every spawned agent runs as a tokio task.
- The coordinator awaits their results concurrently.
- Communication happens over a **broadcast message bus** — agents emit typed events (plans, findings, errors, completions) that any parent or sibling can subscribe to.
- Background agents deliver results as structured notifications rather than blocking the parent.

### Configuration

```toml
[agent]
max_depth = 2              # Maximum nesting depth (root = 0)
max_agents = 20            # Maximum agents per session
max_iterations = 50        # Maximum LLM iterations per agent
timeout_seconds = 600      # Session timeout
max_concurrent_children = 4 # Concurrent children of one parent
use_multiprocess = false   # Isolate agents in separate OS processes
```

### Example

```bash
fathom run "Research the AI agent market, find top 10 companies, extract CEO contacts"
```

The coordinator decomposes this into:
1. **Researcher A** — search for "top AI agent companies 2025" (web search)
2. **Researcher B** — for each company found, scrape team pages (browser + extract)
3. **Analyst** — cross-reference findings, verify email formats
4. **Writer** — produce a structured markdown report

All run in parallel, with the coordinator merging results and detecting gaps via Goal Mode.

---

## 2. Seven Search Backends

Fathom integrates **7 search backends** behind a single `web_search` tool with a consistent interface:

| Backend | Type | API Key Required | Strengths |
|---------|------|-----------------|-----------|
| **Linkup** | Production-grade AI search | Yes | SOC 2, GDPR, deep research with citations |
| **Exa** | Neural semantic search | Yes | Best for conceptual/"find similar" queries |
| **Tavily** | AI-native search | Yes | Real-time news, structured results |
| **Serper** | Google Search API | Yes | Fast, familiar Google results |
| **Brave** | Independent search index | Yes | Privacy-focused, alternative index |
| **Parallel.ai** | Web search + content extraction | Yes | Entity detection, deep research |
| **DuckDuckGo** | Anonymous search | No | Lightweight fallback, no API key needed |

### Operation Modes

Configured via `[search] backend` in config:

```toml
[search]
backend = "smart"  # hybrid|smart|linkup|exa|tavily|serper|brave|parallel|duckduckgo
```

**Hybrid mode** — iterates through configured backends in priority order, returns results from the first one that responds. Provides a fallback chain.

**Smart mode** — runs **all configured backends simultaneously** for every query, then merges results via **Reciprocal Rank Fusion (RRF)**. Duplicate URLs are collapsed. This yields the broadest coverage but consumes quota from every provider.

### Programmatic Example

```bash
# Use a specific backend
fathom run "Latest AI news" --config 'search.backend = "tavily"'

# Or in config:
[search]
backend = "smart"
```

### Backend Selection Strategy

| Query Type | Recommended Mode | Reason |
|-----------|-----------------|--------|
| Broad market research | `smart` | Maximum coverage, RRF ranking |
| Specific fact lookup | `linkup` or `exa` | Deep, citation-rich results |
| News monitoring | `tavily` | Optimized for real-time news |
| Cost-sensitive | `duckduckgo` | No API key, lightweight |
| Internal/corporate | Single backend | Cost control, predictable quota |

---

## 3. OSINT & Lead Generation Pipeline

Fathom is designed as an **OSINT engine for contact harvesting**. The pipeline has four layers:

```
Query → Collection → Verification → Enrichment → Persistence & Distribution
```

### Collection Layer

| Tool | Purpose |
|------|---------|
| `extract_contacts` | Extract emails, phones, social profiles from page content |
| `find_leads` | End-to-end lead search (company + person) |
| `search_business_directory` | Query 2GIS, Google Maps, Yandex Maps, Yellow Pages |
| `search_social` | Search Twitter/X, Telegram, LinkedIn |
| `parse_corporate_site` | Parse team pages, about pages, press releases |
| `search_news` | Serper News API, Google News RSS |

### What Gets Extracted

**Email Addresses:**
- Regex patterns for standard emails
- Deobfuscation: `name [at] domain [dot] com`
- From `mailto:` links, JSON-LD blocks
- **Confidence scoring**: plain (0.95), obfuscated (0.7)
- Corporate email pattern inference (detect `first.last@domain` pattern from known addresses)

**Phone Numbers:**
- International formats (+1, +7, +44, +86...)
- Local formats with area codes
- Normalization to **E.164** via libphonenumber
- Country detection, mobile/landline classification

**Social Profiles:**
- LinkedIn (`linkedin.com/in/`, `/company/`)
- Twitter/X (`twitter.com/`, `x.com/`, `@username`)
- Telegram (`t.me/`, `@username`)
- Instagram, Facebook

**Company Data:**
- Name, website, industry, size, location
- Employee list, technologies used (CMS, frameworks)
- TIN/PSRN (Russian legal identifiers)

### Verification Layer

**Email Verification** (`verify_email`):
- Multi-signal check: syntax → domain/MX → disposable detection → role detection → optional SMTP probe
- SMTP probe connects to MX host on port 25, runs `HELO`/`MAIL FROM`/`RCPT TO` (never sends data)
- Confidence score: `syntax(0.25) + domain(0.25) + !disposable(0.25) + smtp(0.25)`

```json
{
  "email": "jane.doe@acme.com",
  "is_valid_syntax": true,
  "domain_exists": true,
  "mx_records": ["mx1.acme.com"],
  "is_disposable": false,
  "is_role_based": false,
  "smtp_check": { "accepted": true, "mx_host": "mx1.acme.com", "response": "250 OK" },
  "confidence": 0.95
}
```

**Phone Verification** (`verify_phone`):
- Validates and normalizes to E.164 via libphonenumber
- Returns country code, mobile/landline classification

**Social Profile Verification** (`verify_social_profile`):
- Confirms profile actually resolves (lightweight existence check)

### Enrichment Layer

| Tool | Purpose |
|------|---------|
| `enrich_company` | Firmographics: website, industry, size, revenue, founding year, HQ, technologies |
| `enrich_person` | Job title, company affiliation, role, social links |

### Persistence & Distribution

**Contact Database:**
- SQLite (default) or PostgreSQL
- Schema: contacts, social_profiles, companies, tags, notes
- **Deduplication** by normalized email/phone with fuzzy merge
- Tags and notes for organization

**CRM Sync** (see [CRM Sync](#16-crm-sync)): amoCRM, Bitrix24, HubSpot

### Example OSINT Query

```bash
fathom run \
  "Find contacts of executives (CEO, CTO) at IT companies in Moscow. \
   Extract emails, phones, LinkedIn profiles." \
  --output ./leads/
```

**What happens:**
1. Coordinator decomposes: per-company research tasks
2. Researchers search USRLE aggregators (rusprofile, list-org, sbis, RBC)
3. Parse official websites (`parse_corporate_site`)
4. Extract contacts (`extract_contacts`)
5. Enrich persons (`enrich_person`)
6. Search for LinkedIn profiles (`search_social`)
7. Verify emails (`verify_email`)
8. Save to database (`save_contacts`)

---

## 4. 63-Tool Catalog

Fathom ships with **57 built-in tools** plus **6 computer-use tools** (Playwright-based), all managed through a central **ToolRegistry** with typed schemas, validation, and automatic documentation generation.

### Tool Categories

| Category | Tools |
|----------|-------|
| **Web Search** | `web_search` (7 backends), `web_crawl`, `web_feed`, `extract_links` |
| **Browser (CDP)** | `browser_navigate`, `browser_click`, `browser_extract`, `browser_screenshot`, `browser_pdf` (CDP) |
| **Computer Use** | `computer_snapshot`, `computer_navigate`, `computer_click`, `computer_type`, `computer_key`, `computer_screenshot` |
| **File System** | `read_file`, `write_file`, `edit_file`, `list_dir`, `grep`, `glob` |
| **Shell** | `run_command`, `run_script` (sandboxed) |
| **Code Analysis** | `code_symbols`, `repo_map` (AST-based codebase understanding) |
| **OSINT** | `extract_contacts`, `find_leads`, `search_business_directory`, `search_social`, `parse_corporate_site`, `search_news`, `verify_email`, `verify_phone`, `verify_social_profile`, `enrich_company`, `enrich_person` |
| **Memory** | `memory_absorb`, `memory_search`, `memory_digest`, `memory_boost`, `memory_link`, `memory_graph`, `memory_stats` |
| **Data** | `read_csv`, `read_json`, `sql_query`, `kv_get`, `kv_set` |
| **Vision** | `vision_analyze` (image understanding via LLM) |
| **Git** | `git_log`, `git_diff`, `git_clone`, `git_add`, `git_commit`, `git_push` |
| **PDF** | `pdf_extract`, `pdf_search` |
| **REPL** | `python_repl`, `node_repl` (interactive runtimes) |
| **Contacts** | `save_contacts`, `get_contacts`, `push_crm` |
| **Agent Control** | `spawn_agent`, `send_message`, `set_goal`, `question` |
| **Parsing** | `parse_html`, `extract_json` |
| **Coordination** | `load_skill`, `scratchpad`, `undo`, `memory` (file-based) |

### Tool Registration System

Every tool implements the `Tool` trait:

```rust
#[async_trait]
pub trait Tool: Send + Sync {
    fn name(&self) -> &str;
    fn description(&self) -> &str;
    fn schema(&self) -> ToolSchema;
    async fn execute(&self, args: serde_json::Value, ctx: &ToolContext) -> anyhow::Result<ToolOutput>;
}
```

The `ToolRegistry` is a `HashMap<String, Arc<dyn Tool>>` constructed via `ToolRegistry::with_builtins()`. Schemas are auto-generated from `schemars::JsonSchema` derive — always in sync with the actual Rust types.

### Parallel Execution

Tools are classified for smart parallelism:

| Class | Behavior | Examples |
|-------|----------|---------|
| **Parallel-safe** (read-only) | Executed concurrently via `join_all` or `tokio::spawn` | `web_search`, `web_fetch`, `file_read`, `grep`, `verify_email`, `enrich_company` |
| **Sequential** (write/state) | Executed one at a time, in order | `file_write`, `file_edit`, `shell`, `browser_*`, `save_contacts`, `memory_absorb` |

Path-overlap detection prevents two parallel-safe file tools from targeting the same path simultaneously.

### Performance

| Metric | Value |
|--------|-------|
| Tool dispatch overhead (batched) | ~0.75 µs/call |
| ToolCall args serde round-trip | ~752 ns |
| I/O batch speedup (tokio tasks) | 3.06× vs sequential |
| CPU batch speedup (tokio tasks) | 3.78× vs sequential |

### MCP Bridge

External MCP servers contribute tools to the registry through the MCP bridge. Tool names are namespaced as `mcp__{server}__{tool}` to avoid collisions. See [MCP Client & Server](#8-mcp-client--server).

---

## 5. Semantic Memory (Absorb, Hybrid Search, Entity Graph)

Fathom's memory system persists knowledge across sessions, building a growing knowledge base from every research run. It is SQLite-backed (default `~/.fathom/memory.db`) and built on the **mem0 / Memora** model.

### Architecture

```
                ┌─────────────────────────────────────┐
                │           Memory (Arc)               │
                │  ┌──────────┐  ┌──────────────────┐  │
                │  │ MemoryDb │  │ Embedder (dyn)   │  │
                │  │ (SQLite) │  │ TF-IDF | OpenAI  │  │
                │  └──────────┘  └──────────────────┘  │
                └─────────────────────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
   ┌─────────┐      ┌───────────┐      ┌──────────┐
   │  Facts  │      │  FTS5     │      │  Entity  │
   │  (rows) │      │  (BM25)   │      │  Graph   │
   └─────────┘      └───────────┘      └──────────┘
```

### Fact Storage

Each record is a **self-contained fact** (50–500 characters recommended):

| Field | Purpose |
|-------|---------|
| `content` | Fact text |
| `scope` / `scope_key` | Isolation: `agent` (general), `user` (about user), `run` (session episode) |
| `source` | Origin: `session:<id>`, URL, `user` |
| `confidence` | 0.0–1.0, tie-breaker on conflicts |
| `importance` | Weight, grows via `memory_boost` |
| `tags` / `metadata` | Typing (`contact`, `session-summary`, `todo`, ...) |
| `status` | `active` / `superseded` / `archived` |

### The Absorb Pipeline (Write Path)

When a fact is absorbed, it goes through a multi-stage pipeline:

```
Raw fact → Validation → Secret Detection → Batch Consolidation (N→1)
    → Dedup by Hash → Candidate Search (cosine) → Classification
    → Apply Verdict
```

**Six possible outcomes:**

| Outcome | Action |
|---------|--------|
| `duplicate` | Skip — fact already exists |
| `supersede` | New row + `supersedes` edge to old fact |
| `contradict` | Keep both versions with a `contradicts` edge |
| `coexist` | Keep both when they apply to different contexts |
| `related` | Add a `related_to` edge |
| `new` | Store the fact standalone |

**Durability classes:**

| Class | Behavior |
|-------|----------|
| `durable` | (default) Stored forever, not archived by TTL |
| `ephemeral` | Automatically in scope `run` — archived after distill |
| `expiring` | Default TTL 90 days (or `metadata.expires_at`) |

### Hybrid Search (Read Path)

```
score = w × cosine + (1−w) × BM25    (default w = 0.7)
       × max(0, 1 − decay × days)     (default decay = 0.01/day)
       × (0.8 + 0.1 × reinforcement + 0.1 × confidence)
```

Two independent signals are fused:
- **Dense cosine similarity** — semantic paraphrase matching via embeddings
- **Sparse BM25** — exact term hits from FTS5 index (good for names, IDs, URLs)

The freshness term linearly discounts older facts. The final multiplier bakes in reinforcement (access count) and confidence.

### Entity Graph

In parallel with facts, a graph of real-world entities is maintained:

- **Node types**: `person`, `company`, `project`, `technology`, `role`, `location`, `event`, `product`, `other`
- **Node dedup**: by `(name, type)` with normalization
- **Edge types**: `works_at`, `leads`, `owns`, `member_of`, `located_in`, `founded`, `uses`, `related_to`, etc.
- **Traversal**: BFS up to 4 hops — answers "who works at X", "who leads companies in sector Y"
- **Auto-fill**: if an absorbed fact carries `entities` and `relations` in metadata, nodes and edges are created together

### Memory Tools

| Tool | Purpose |
|------|---------|
| `memory_absorb` | Save facts through the full absorb pipeline |
| `memory_search` | Hybrid search or read by ID with follow mode (active/latest/full_history) |
| `memory_digest` | Context digest by topic — injects relevant memories into the prompt |
| `memory_boost` | Raise/lower importance of a record |
| `memory_link` | Typed edge between two records |
| `memory_graph` | Entity graph operations (add/query/list) |
| `memory_stats` | Memory store statistics |

### Digest in Agent Prompt

Before each session, the top-level agent (depth 0) receives a **deterministic digest** of relevant memories in the system prompt:

```
## Long-term memory digest (topic: ...)
- [abc12345] ACME Corp raised $50M Series B in 2025
- [def67890] CEO: Jane Doe, previously at Google
- [ghi11111] TODO: Verify email domain for ACME
```

The digest is:
- Only for depth-0 agents (child agents get context handoff from parent)
- Best-effort (failure yields empty string — never blocks startup)
- Budget-bounded: entries trimmed when exceeding `max_chars`

### Performance

| Operation | Latency |
|-----------|---------|
| Memory absorb | 94–1020 µs/fact |
| Hybrid search @ 1K facts | 1.6–2.3 ms |
| Memory digest | ~4.8 ms |

### Embedding Backends

- **`auto`** (default): OpenAI-compatible `/embeddings` when key present, else TF-IDF
- **`openai`**: Forced OpenAI embedder
- **`tfidf`**: Offline hashing trick (512 dims, no network, no models)

Vectors from different models are never mixed. After a model change, run `fathom memory rebuild` to re-embed.

---

## 6. Durable Background Jobs

Long-running research tasks don't need to block the terminal. Fathom's durable job system lets you submit, monitor, and manage asynchronous research operations.

### Architecture

```
fathom jobs submit "task"
    │
    ▼
SQLite jobs.db ──► Spawn detached runner (fathom job-run <id>)
    │                     │
    │               ┌─────┴──────┐
    │               │ Attempt 1  │ → success → completed
    │               │ Attempt 2* │ → success → completed
    │               │ Attempt N  │ → fail → marked failed
    │               └────────────┘
    │              * augmented task with previous error
    ▼
fathom jobs list | status | logs | cancel | rerun
```

### CLI Commands

```bash
# Submit a research task (default: 3 attempts)
fathom jobs submit "Market analysis of AI coding assistants"

# Submit with specific retry attempts
fathom jobs submit "Find 5 emails of CTOs at Berlin fintechs" --attempts 1

# List all jobs
fathom jobs list

# Detailed status
fathom jobs status 550e8400

# Watch live (refresh every 5 seconds)
fathom jobs status 550e8400 --watch 5

# Read logs
fathom jobs logs 550e8400

# Cancel a job
fathom jobs cancel 550e8400

# Re-run a failed/cancelled job
fathom jobs rerun 550e8400
```

### Job Lifecycle

```
queued → running → completed
                  → failed
                  → cancelled
```

### Self-Healing Retries

The most distinctive feature: **task augmentation on retry**.

On the second and subsequent attempts, the task is augmented with the previous error:

```
Original task: "Find CTO emails at Berlin fintechs"

---

The previous attempt to complete this task FAILED with the following error:
API rate limit exceeded — 429 Too Many Requests

The output directory contains partial artifacts from that attempt.
Inspect them, diagnose the root cause of the failure, fix the problem,
and finish the original task.
```

The agent can:
- Read partial output from the workspace directory
- Diagnose the root cause (rate limit, missing data, tool failure)
- Fix the problem (retry with backoff, use a different source)
- Finish the work without starting from scratch

### Backoff

Between attempts, the runner sleeps for `5 × attempt` seconds (5s, 10s, 15s...). During backoff, it polls for cancellation signals every second.

### Persistence

Jobs are **SQLite-backed** (`~/.fathom/jobs.db`). They survive process restarts, server reboots, and crashes. The job log captures every agent event, tool call, and output chunk.

### Detached Runner

The runner is a fully independent OS process:
- `stdin` is closed (no terminal input)
- `stdout` and `stderr` are appended to `<job_dir>/job.log`
- On Unix, the child gets its own session (`setsid`) — survives parent terminal closure

### Stale Job Detection

Jobs marked `running` whose recorded PID is no longer alive are displayed as `stale` in the list. Use `fathom jobs rerun` to reset and restart.

---

## 7. HTTP API & Dashboard

Fathom provides a REST API built on **Axum** for programmatic control of autonomous AI workers. The API exposes session lifecycle management, agent inspection, live event streaming, operator-in-the-loop controls (steering, question/answer, tool-call approval), a long-term semantic memory store, durable background jobs, **computer relay**, **credentials vault**, **coworker/channel/schedule management**, **governance endpoints**, **observability**, **replay**, and **AG-UI event streaming**. Start with:

```bash
fathom serve --port 8080
```

### Authentication

```bash
# Bearer token
curl -H "Authorization: Bearer your-key" http://localhost:8080/api/v1/sessions

# Or X-Api-Key header
curl -H "X-Api-Key: your-key" http://localhost:8080/api/v1/sessions
```

- Configured via `FATHOM_API_KEYS` environment variable (comma-separated)
- Without it, access is open (development mode)
- Rate limiting: 120 requests/minute per client (configurable via `FATHOM_RATE_LIMIT`)

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Health check (200 OK with active session count) |
| `GET` | `/metrics` | Prometheus metrics (text format) |
| `GET` | `/dashboard` | Built-in live dashboard (Astro-based) |
| `POST` | `/api/v1/sessions` | Create a new research session |
| `GET` | `/api/v1/sessions` | List all sessions |
| `GET` | `/api/v1/sessions/:id` | Session status |
| `GET` | `/api/v1/sessions/:id/results` | Session results (summary + findings) |
| `DELETE` | `/api/v1/sessions/:id` | Cancel a running session |
| `GET` | `/api/v1/sessions/:id/stream` | SSE event stream (real-time agent events) |
| `POST` | `/api/v1/sessions/:id/steer` | Mid-run steering (inject instruction) |
| `POST` | `/api/v1/sessions/:id/answer` | Answer an agent's question |
| `POST` | `/api/v1/sessions/:id/approve` | Approve a pending tool call |
| `POST` | `/api/v1/sessions/:id/reject` | Reject a pending tool call |
| `GET` | `/api/v1/sessions/:id/questions` | List pending questions |
| `GET` | `/api/v1/agents` | List all agents across sessions |
| `GET` | `/api/v1/agents/:id` | Agent status |
| `GET` | `/api/v1/memories` | List/search memories |
| `POST` | `/api/v1/memories/absorb` | Absorb facts through the pipeline |
| `GET` | `/api/v1/memories/stats` | Memory store statistics |
| `POST` | `/api/v1/memories/distill` | Promote run facts into agent knowledge |
| `POST` | `/api/v1/memories/gc` | Garbage-collect expired facts |
| `GET` | `/api/v1/memories/:id` | Retrieve a single memory |
| `DELETE` | `/api/v1/memories/:id` | Soft-delete (archive) a memory |
| `POST` | `/api/v1/jobs` | Create a background job |
| `GET` | `/api/v1/jobs` | List jobs |
| `GET` | `/api/v1/jobs/:id` | Job status |
| `DELETE` | `/api/v1/jobs/:id` | Cancel a job |
| `POST` | `/api/v1/computers/:agent_id/command` | Execute a computer command (snapshot, click, type, key) |
| `GET` | `/api/v1/computers/:agent_id/screen` | WebSocket for screen streaming |
| `GET` | `/api/v1/computers/:agent_id/control` | WebSocket for human takeover |
| `GET` | `/api/v1/computers/:agent_id/files/*` | Read/write files in the computer workspace |
| `POST` | `/api/v1/credentials` | Add a credential to the vault |
| `GET` | `/api/v1/credentials` | List credential names (no plaintext) |
| `DELETE` | `/api/v1/credentials/:id` | Delete a credential |
| `POST` | `/api/v1/coworkers` | Create a coworker profile |
| `GET` | `/api/v1/coworkers` | List all coworkers |
| `GET` | `/api/v1/coworkers/:id` | Get coworker details |
| `DELETE` | `/api/v1/coworkers/:id` | Delete a coworker |
| `POST` | `/api/v1/channels` | Create a channel |
| `GET` | `/api/v1/channels` | List channels |
| `DELETE` | `/api/v1/channels/:id` | Delete a channel |
| `POST` | `/api/v1/schedules` | Create a schedule |
| `GET` | `/api/v1/schedules` | List schedules |
| `DELETE` | `/api/v1/schedules/:id` | Delete a schedule |
| `POST` | `/api/v1/replay` | Create a replay of a session |
| `GET` | `/api/v1/replay/:id` | Get replay state |
| `POST` | `/api/v1/governance/decide` | Authorize a tool call against policy |
| `GET` | `/api/v1/governance/audit` | List audit trail entries |
| `GET` | `/api/v1/observability/summary` | Get observability summary |
| `POST` | `/api/v1/notifications/test` | Send a test notification |
| `GET` | `/ag-ui/events` | AG-UI versioned event stream with bounded reconnect replay |
| `GET` | `/ag-ui/health` | AG-UI health check |

### SSE Streaming

`GET /api/v1/sessions/:id/stream` pushes agent events to connected clients in real-time via Server-Sent Events:

```
event: agent_state_changed
data: {"agent_id":"...","state":"researching","role":"researcher","task":"..."}

event: tool_call_started
data: {"agent_id":"...","tool":"web_search","args":{"query":"..."}}

event: tool_call_completed
data: {"agent_id":"...","tool":"web_search","duration_ms":2100}

event: session_completed
data: {"session_id":"...","total_tokens":890042}
```

### Mid-Run Steering

```bash
curl -X POST http://localhost:8080/api/v1/sessions/019fd38a-.../steer \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-key" \
  -d '{"message": "Focus only on companies from Kazan"}'
```

The steering instruction is delivered to the active agent tree at the next turn boundary — no restart needed.

### Dashboard

Built-in web dashboard at `http://localhost:8080/dashboard`:

- Session and job tables with live status
- Agent tree visualization (depth, role, status, tokens)
- Live event log (streams via `EventSource`)
- Memory store contents
- Durable jobs queue with status and logs

### Prometheus Metrics

Available at `GET /metrics`:

```
pr_sessions_total 42
pr_sessions_active 2
pr_agents_spawned_total 128
pr_tokens_used_total 15234567
pr_tool_calls_total 890
pr_http_requests_total 234
pr_request_duration_seconds_bucket{le="0.1"} 100
```

### Computer Relay

The HTTP API proxies the computer service through `/api/v1/computers/:agent_id/*`:

- **Command** — `POST /api/v1/computers/:agent_id/command` with body `{"action":"snapshot"|"click"|"type"|"key", ...}`
- **Screen streaming** — `GET /api/v1/computers/:agent_id/screen` WebSocket for live screen sharing
- **Human takeover** — `GET /api/v1/computers/:agent_id/control` WebSocket allows a human to grab control at any time
- **File workspace** — `GET /api/v1/computers/:agent_id/files/*` for bounded, path-confined reads/writes

The relay routes to the correct Docker container per agent via `crates/supervisor`.

### Coworkers, Channels & Schedules

Full CRUD for autonomous worker management:

- **Coworkers** — persistent profiles with identity, goals, and optional linked sessions/channels
- **Channels** — link coworkers to surfaces (CLI, HTTP, messaging)
- **Schedules** — cron-like timers that trigger coworker runs, atomically claimed to prevent double execution

### Credentials Vault

Secrets are stored AES-256-GCM encrypted. The API never returns plaintext in list responses. There is no secret-input tool in the agent registry — operators enter secrets through the UI, and the relay adds an `x-fathom-operator` claim.

### Governance & Audit

- `POST /api/v1/governance/decide` — authorize a tool call against the policy engine (allow/deny rules)
- `GET /api/v1/governance/audit` — immutable audit trail with redacted authorization events

### AG-UI Event Stream

`GET /ag-ui/events` provides versioned event envelopes with bounded reconnect replay via `Last-Event-ID`. The AG-UI powers the Tauri v2 desktop app and Next.js 16 web dashboard.

---

## 8. MCP Client & Server

Fathom implements the **Model Context Protocol** (MCP), making it both a consumer and provider of MCP-compatible tools.

### Architecture

```
                    ┌───────────────┐
                    │  Fathom Agent │
                    │ (ToolRegistry)│
                    └───┬───┬───┬───┘
                        │   │   │
          ┌─────────────┘   │   └──────────────┐
          ▼                 ▼                  ▼
   ┌────────────┐   ┌────────────┐   ┌──────────────────┐
   │ stdio MCP  │   │ http MCP  │   │ External MCP     │
   │ server     │   │ server    │   │ client (Claude,  │
   │ (subproc)  │   │ (remote)  │   │ ZCode, Cursor)   │
   └────────────┘   └────────────┘   └────────┬─────────┘
                                              │
                                       ┌──────┴──────┐
                                       │ fathom mcp- │
                                       │ serve       │
                                       └─────────────┘
```

### MCP Client

Fathom agents can connect to external MCP servers over **stdio**, **HTTP**, or **OAuth2** transports. Configured in `~/.fathom/config.toml`:

```toml
[[mcp.servers]]
name = "web-search"
transport = "stdio"
command = "npx"
args = ["-y", "@modelcontextprotocol/server-web-search"]

[[mcp.servers]]
name = "remote-tools"
transport = "http"
url = "https://mcp.example.com"
```

**How it works:**

1. `McpClient::connect_all()` iterates over configured servers, creates connections, runs MCP initialization handshake
2. `discover_tools()` sends `tools/list` JSON-RPC request, caches schemas per server
3. Each tool is wrapped in an `McpBridgeTool` and registered in the global `ToolRegistry` under a namespaced name: `mcp__{server}__{tool}`
4. Tool execution: `McpBridgeTool::execute()` locks the shared `McpClient`, sends `tools/call` JSON-RPC request, converts result to `ToolOutput`

**Auto-reconnection:** When a tool call fails because the MCP server closed the connection, a single reconnection attempt is made.

**Dynamic tool discovery:** If the server sends `notifications/tools/list_changed`, the tool cache is marked dirty and refreshed on next discovery.

### MCP Server (`fathom mcp-serve`)

```bash
fathom mcp-serve
```

Exposes all built-in tools to external MCP clients over stdio.

**Supported methods:** `initialize`, `ping`, `tools/list`, `tools/call`

**What tools are exposed:** All 63 tools (57 built-in + 6 computer). External MCP servers configured in `[[mcp.servers]]` are NOT re-exported (to avoid loops).

**Important:** All logging goes to stderr. The stdio protocol owns stdout.

**Client configuration examples:**

Claude Desktop (`claude_desktop_config.json`):
```json
{
  "mcpServers": {
    "fathom": {
      "command": "fathom",
      "args": ["mcp-serve"]
    }
  }
}
```

ZCode / Cursor:
```json
{
  "command": "fathom",
  "args": ["mcp-serve"]
}
```

### OAuth 2.0 Authentication

HTTP MCP servers can authenticate via OAuth 2.0 Client Credentials Grant. The token is cached and refreshed 30 seconds before expiry.

---

## 9. TUI (Terminal UI)

Interactive terminal UI built with **ratatui** and **crossterm**.

### Launching

```bash
# Interactive mode
fathom tui

# With initial query
fathom tui "research the latest developments in Rust"

# With a persona/profile
fathom tui --profile researcher

# Replay a stored session
fathom tui --replay <session-id>
```

### Layout

```
┌─────────────────────────────────────────────────────────────┐
│  Status bar │ Token gauge │ Token sparkline                │
├──────────────────────────────┬──────────────────────────────┤
│  Agents (60%)                │  Output / Thinking (60%)    │
│  ── agent tree               │  ── streaming output        │
│                              │  ── thinking/reasoning      │
│  ────────────────────────    │  ────────────────────────    │
│  Tools / Jobs / Memory (40%) │  Event Log (40%)            │
├──────────────────────────────┴──────────────────────────────┤
│  Query Input / Status bar / Help text                       │
└─────────────────────────────────────────────────────────────┘
```

### Header

- **Status bar**: "Fathom" label, active session ID, elapsed time, `[REPLAY]` indicator
- **Token gauge**: progress bar of `total_tokens / context_window` (green/yellow/red)
- **Token sparkline**: time-series chart of token consumption (cyan, 120 samples)

### Agents Panel

Displays the agent spawn tree in DFS order. Each row shows:

| Element | Description |
|---------|-------------|
| Indentation | `"  "` per depth level |
| Branch icon | `▸` (collapsed) / `▾` (expanded) / `  ` (leaf) |
| State icon | `○` idle, `◑` planning, `◐` researching, `✓` complete, `✗` error |
| Role | `coordinator`, `researcher`, `writer`, etc. (bold magenta) |
| Token count | `[555tk]` (gray) |
| Elapsed time | `1.2s`, `3m 15s` |
| Task preview | Truncated to 40 chars |
| Active tool | `→ web_search` (blue italic) |

**Navigation:** `Up`/`Down` to move cursor, `Left`/`Right` to collapse/expand subtree.

### Tools / Jobs / Memory Panels

Bottom-left pane switches between:
- **Tools**: active tools + last 10 completed calls with duration
- **Jobs**: durable background jobs list (status, attempts, task preview)
- **Memory**: semantic memory stats and recent memories

### Output & Thinking Panels

- **Output**: streaming LLM output from the writer/coordinator agent
- **Thinking**: LLM reasoning tokens (dark background, auto-hides after 30s inactivity, toggle with `t`)

### Event Log

Scrollable list of timestamped events (capped at 1000 entries):
- `•` Info (white), `✓` Success (green), `✗` Error (red), `→` Tool (blue)

### Keybindings

| Key | Action |
|-----|--------|
| `i` | Enter insert mode (type a query) |
| `Enter` | Submit query / send answer to pending question |
| `Tab` | Cycle panels forward |
| `t` | Toggle thinking panel |
| `y` / `n` | Approve / reject pending tool call |
| `c` | Clear output |
| `b` | Session browser |
| `?` | Help overlay |
| `q` / `Ctrl+C` | Quit |
| `@` | File reference autocomplete |
| `Ctrl+Z` | Undo last file change |

### Replay Mode

Load a saved session from the history database and step through the timeline:
- Shows `[REPLAY]` in the header
- Populates all agents with their final state
- Loads findings into the event log

---

## 10. Context Management

LLM context windows are the bottleneck of any agent system. Fathom's context management subsystem ensures maximum efficiency.

### CJK-Aware Token Counting

Uses `tiktoken-rs` with configured encoding (`cl100k_base`). Chinese, Japanese, and Korean characters are counted correctly — mixed-language queries don't silently overflow.

### Tool Output Truncation

When a tool returns a large result:

- Truncated at `tool_output_max_bytes` **or** `tool_output_max_lines`, whichever is reached first
- Keeps the beginning and end (where important content lives)
- Removes redundant whitespace, strips HTML tags
- CJK-aware and respects word boundaries

```toml
[context]
tool_output_max_bytes = 50000
tool_output_max_lines = 2000
```

### Per-Turn Budget

`turn_budget_bytes` limits the aggregate size of a single LLM call. If exceeded, compaction is attempted first; if still too large, the turn is refused with an actionable error.

### Hermes-Style Compaction

Inspired by the Hermes project, Fathom can compact conversation history by summarizing older turns into a condensed representation. The LLM generates a compact summary of the conversation so far, which replaces the full history in the context window.

```toml
[context]
context_window = 128000        # Context window (tokens)
compact_threshold = 0.50       # Compression trigger (fraction of window)
```

When the active context exceeds `compact_threshold × context_window` tokens, compaction triggers automatically.

### Per-Session Token Budgets

Each session has a configurable token budget:

```toml
[agent]
session_token_limit = 500000   # 0 = unlimited
```

When the budget is near exhaustion:
- **Economy mode**: fewer parallel branches, shorter tool outputs, aggressive compaction
- **Budget exhausted**: coordinator forced to wrap up, `spawn_agent` refuses new tasks

### Stall Detection

Agents that produce no output or tool calls for a configurable period are flagged:

```toml
[agent]
stall_warn_seconds = 450   # Warn after 7.5 minutes of no progress
stall_kill_seconds = 1200  # Kill after 20 minutes (0 = off)
```

1. Background task ticks every 30 seconds, checks per-agent "last progress" timestamp
2. On warn: `tracing::warn!` log emitted
3. On kill: agent's `CancellationToken` is cancelled, agent stops with `AgentFailed`

### Doom Loop Detection

Catches agents stuck retrying the same failing operation:

- Tracks bounded history of `(tool_name, args_hash)` signatures
- After 3 consecutive identical calls: agent is nudged to change strategy
- Second offense: agent is stopped entirely
- Detector resets when the agent recovers

---

## 11. Goal Mode

Goal Mode is the **quality assurance loop** that runs after the initial agent fan-out completes. An LLM judge evaluates completeness against the original goal and runs gap-filling rounds.

### How It Works

```
Initial plan → agents execute → Goal Mode judge reviews findings
    ├── goal satisfied → proceed to synthesis
    └── gaps remain → propose up to 3 gap-filling subtasks
                        → spawn new agents → re-evaluate
                                └── repeat up to replan_rounds times
```

### Configuration

```toml
[agent]
replan_rounds = 2   # default: 1, set to 0 to disable
max_agents = 10     # cap on total agents (including gap-fillers)
```

### Judge Verdict

The judge is an LLM call that receives the original query and all collected findings, then produces a JSON verdict:

```json
{"complete": false, "new_subtasks": ["Find pricing details for Acme", "Verify CTO email for 3 companies"]}
```

or:

```json
{"complete": true, "new_subtasks": []}
```

### When to Use Goal Mode

| Scenario | `replan_rounds` | Why |
|----------|----------------|-----|
| Quick fact lookup | 0 | One pass is enough |
| Standard research | 1 (default) | Catches obvious gaps |
| Lead generation | 2–3 | Partial results are the norm |
| Competitive analysis | 2 | Multiple dimensions to cover |
| Deep investigation | 3 | Maximum coverage |

### TUI Monitoring

In the TUI, Goal Mode rounds appear as new agent spawns after the initial batch:

```
• Goal Mode judge: evaluating 4 findings
• Goal Mode: 2 gaps found — spawning 2 gap-filling agents
• Goal Mode round 1: agents running
• Goal Mode judge: re-evaluating...
• Goal Mode: goal satisfied after 1 round
```

### Budget Gates

Goal Mode respects two hard limits:
1. **Token budget** — once exhausted, replanning stops
2. **Agent budget** (`max_agents`) — includes gap-fillers

```
INFO  coordinator: replan skipped: max_agents reached
INFO  coordinator: replan skipped: session token budget exhausted
```

---

## 12. Watch Mode

Watch mode turns a one-shot research query into a **repeating harvest loop** that detects new contacts across runs and alerts you via configured notification channels.

### How It Works

```
fathom run "<QUERY>" --repeat <SECONDS> [--output <DIR>] [--profile <NAME>]
```

```
fathom run "Find CTOs at European fintech startups" --repeat 21600
```

### Loop Lifecycle

```
Iteration 1: full research run → contacts saved to DB
    → known_keys = contact_key_set(all contacts) → sleep(repeat_seconds)

Iteration 2: research run again → current = list_all(DB)
    → diff = current ─ known_keys
    → if diff not empty: print + alert
    → known_keys = contact_key_set(current) → sleep(repeat_seconds)

Iteration N: ... (until Ctrl+C)
```

### Diff Detection

Each contact produces identity keys:

| Key Prefix | Source | Normalization |
|-----------|--------|---------------|
| `email:` | `Contact.email` | Trimmed, lower-cased |
| `phone:` | `Contact.phone` | Digits-only |
| `person:` | `name@company` fallback | Lower-cased, `"?"` for missing fields |

A contact is **new** when none of its identity keys exist in the previous set.

### Alert Channels

Uses the same `[notifications]` configuration as session completion:

```toml
[notifications]
webhook_url = "https://hooks.slack.com/services/..."
email_to = "me@example.com"
telegram_bot_token = "123456:ABC-DEF..."
telegram_chat_id = "-1001234567890"
```

**Webhook payload:**
```json
{
  "event": "watch.new_contacts",
  "subject": "Watch: 3 new contact(s) for \"CTOs at European fintech\"",
  "text": "Watch diff for \"CTOs at European fintech\": 3 new contact(s)\n  + Maria Ivanova (CEO) @ Acme <ceo@acme.ru>\n  + John Smith (CTO) @ Beacon AI <john@beacon.ai>"
}
```

### Notification Events

| Event | Trigger | Delivery |
|-------|---------|----------|
| `watch.new_contacts` | New contacts found | Every configured channel |
| `session.completed` | Each research run finishes | Via `finalize_session` |
| `session.failed` | Research run crashes | Via `notify_failure` |

### Use Cases

| Use Case | Interval | Rationale |
|----------|----------|-----------|
| Competitor team tracking | 86400 (24h) | Daily check for new hires |
| Job board surveillance | 3600 (1h) | Hourly scanning for new postings |
| Lead gen drip campaign | 604800 (7d) | Weekly pass for new prospects |
| CRM enrichment | 604800 (7d) | Weekly missing-contact fill |

---

## 13. Approval Flow

Side-effect tools can be configured to require operator approval before execution.

### Configuration

```toml
[agent]
approval_tools = ["save_contacts", "git_push"]
approval_fallback = "allow"       # verdict without operator: allow|deny
approval_timeout_seconds = 300    # wait for decision before fallback
```

### How It Works

When an agent wants to run a gated tool:

1. The agent emits an `ApprovalRequested` event
2. The runtime pauses and waits for operator response
3. In the **TUI**: footer hint shows `🔐 APPROVAL NEEDED — y: allow | n: deny`
4. In the **HTTP API**: `POST /sessions/:id/approve` or `POST /sessions/:id/reject`
5. If no response within `approval_timeout_seconds`, the `approval_fallback` verdict applies
6. The decision is recorded in the event log

### TUI Interaction

```
🔐 APPROVAL NEEDED — y: allow | n: deny
```

- Press `y` → tool executes
- Press `n` → tool returns `denied` result to agent
- Event log records: `Agent <id> wants to run '<tool>' [<args_preview>] — press y to allow, n to deny`

### HTTP API

```bash
# Get pending approvals
GET /api/v1/sessions/:id/approvals

# Approve
POST /api/v1/sessions/:id/approve
{"request_id": "..."}

# Reject
POST /api/v1/sessions/:id/reject
{"request_id": "..."}
```

---

## 14. Question Tool

Agents can ask the operator a question directly via the built-in `question` tool.

### How It Works

When an agent is genuinely blocked — ambiguous goals, missing credentials, a choice between materially different directions:

1. Agent invokes `question` tool with a query string
2. The runtime emits a `question_asked` event with a `request_id`
3. Agent pauses and waits for operator response
4. In the **TUI**: footer hint changes to `❓ AGENT QUESTION — type the answer and press Enter`
5. In the **HTTP API**: `GET /sessions/:id/questions` then `POST /sessions/:id/answer`
6. Agent resumes execution with the operator's input

### TUI Interaction

```
❓ AGENT QUESTION — type the answer and press Enter
```

The user types their answer in insert mode and presses `Enter`. If the input is empty/whitespace-only, `"(no answer)"` is sent instead.

### HTTP API

```bash
# List pending questions
GET /api/v1/sessions/:id/questions

# Answer a question
POST /api/v1/sessions/:id/answer
{"request_id": "019fe7ad-...", "text": "Work on the EU region"}
```

---

## 15. Export Formats

Fathom supports multiple export formats for the final research deliverable.

### Configuration

```toml
[export]
format = "html"  # pdf|html|json|docx (pdf/docx require pandoc)
```

### Formats

| Format | Description | Requirements |
|--------|-------------|-------------|
| **HTML** | Self-contained report with embedded CSS and inline images | None (default) |
| **JSON** | Structured research data (contacts, findings, sources) | None |
| **PDF** | PDF document via pandoc LaTeX template | `pandoc` installed |
| **DOCX** | Word document via pandoc | `pandoc` installed |
| **Markdown** | Raw markdown files (always written to output directory) | None |

### Output Structure

```
output/
├── index.md           # Table of contents + metadata
├── summary.md         # Final synthesis
├── sources.md         # List of sources
├── findings/          # Findings per subtask
│   ├── finding-1.md
│   ├── finding-2.md
│   └── finding-3.md
├── report.html        # Export (if configured)
├── contacts.csv       # Contacts exported from this run (if any)
└── .research.db       # Session SQLite database
```

### Fallback Behavior

When `pandoc` is not available and `pdf` or `docx` is requested, the system falls back to `html` and emits a warning.

---

## 16. CRM Sync

Contacts extracted during research can be automatically pushed to a CRM.

### Configuration

```toml
[crm]
provider = "amocrm"      # amocrm|bitrix24|hubspot (empty = disabled)
domain = "yourcompany"    # yourcompany.amocrm.ru (amoCRM/Bitrix24)
api_key = "your-api-key"  # or private app token for HubSpot
```

### Supported CRMs

| CRM | Config | Notes |
|-----|--------|-------|
| **amoCRM** | `provider = "amocrm"`, `domain`, `api_key` | Contacts mapped to leads |
| **Bitrix24** | `provider = "bitrix24"`, `domain`, `api_key` | Contacts mapped to contacts/leads |
| **HubSpot** | `provider = "hubspot"`, `api_key` | Private app token required |

### How It Works

1. `save_contacts` tool pushes each saved/merged contact to the CRM **in the same call** that stores it locally
2. Extraction → database → CRM is one step, not a manual export
3. Each contact gets one retry for transient network errors
4. Tool output separates `crm_pushed` from push errors

### Approval Gate

`save_contacts` sits in the default approval tools list, so a human operator must explicitly approve production pushes into the sales system.

### CLI

```bash
# Push all contacts to CRM
fathom contacts push-crm

# List contacts before pushing
fathom contacts list
```

---

## 17. Hooks System

Fathom supports lifecycle hooks that fire at various points during agent execution.

### Hook Types

| Hook | Trigger Point | Purpose |
|------|--------------|---------|
| **PreToolUse** | Before a tool executes | Validate, approve, deny, modify tool calls |
| **PostToolUse** | After a tool executes | Enrich results, trigger side effects |
| **Stop** | When agent wants to stop (no tool calls) | Prevent premature stop, request continuation |

### Configuration

```toml
[[hooks]]
name = "validate-output"
on = "PreToolUse"          # PreToolUse | PostToolUse | Stop
tool = "file_write"        # Tool name filter (empty = all tools)
action = "eval"            # eval | approve | deny
eval = "args.content.len() < 100000"  # Expression for eval action
```

### Hook Actions

| Action | Behavior |
|--------|----------|
| `eval` | Evaluate a Rust expression; if false, tool is denied |
| `approve` | Always allow (for logging/audit) |
| `deny` | Always deny |

### Stop Hooks

When an agent produces no tool calls (model wants to stop), the Stop hook fires:

1. If `stop_continuations < MAX_STOP_CONTINUATIONS` (3):
   - Calls `run_stop_hooks()` with the work summary so far
   - If hook returns `Continue(reason)`: agent continues working
   - If hook returns `Stop`: agent stops
2. After 3 stop continuations, the agent is allowed to stop regardless

---

## 18. Profiles (Personas)

A **profile** (also called a persona) is a TOML preset that injects a system prompt and can override model parameters.

### Built-in Profiles

| Profile | Best For |
|---------|----------|
| `hunter` | OSINT, lead generation, contact harvesting — aggressive search, broad tool access |
| `analyst` | Market research, competitive analysis, structured reports — balanced, analytical |
| `validator` | Fact-checking, verification, quality assurance — conservative, high-rigour |

### Creating Custom Profiles

```bash
# Generate a template in ~/.fathom/profiles/
fathom profiles new my-profile
```

```toml
# ~/.fathom/profiles/deep-research.toml
system_prompt = """
You are a thorough research analyst. Always verify claims across multiple sources.
Cite sources explicitly. Flag uncertainty. Produce structured markdown reports.
"""
model = "gpt-4o"
temperature = 0.3
max_depth = 3
max_agents = 8
replan_rounds = 2
timeout_seconds = 300
deny_tools = ["save_contacts"]
```

### CLI Commands

```bash
# List available profiles
fathom profiles list

# Inspect a profile
fathom profiles show hunter

# Run with a profile
fathom run --profile hunter "Find DM at Acme Corp"

# Use a profile in TUI
fathom tui --profile analyst
```

### Profile Selection Strategy

| Query Type | Recommended Profile |
|------------|-------------------|
| Contact harvesting / OSINT | `hunter` |
| Market analysis / reports | `analyst` |
| Fact-checking / verification | `validator` |
| Deep multi-topic research | Custom (high `max_agents`, `replan_rounds: 2–3`) |
| Quick single-fact lookup | `analyst` or default |

### Overridable Fields

| Field | Description |
|-------|-------------|
| `system_prompt` | Custom system prompt text |
| `model` | LLM model override |
| `temperature` | Generation temperature |
| `max_depth` | Max agent nesting depth |
| `max_agents` | Max agents per session |
| `replan_rounds` | Goal Mode gap-filling rounds |
| `timeout_seconds` | Session timeout |
| `deny_tools` | Tool deny-lists by role |

---

## 19. Multi-Model Routing

Fathom supports a two-tier LLM architecture with per-role model overrides.

### Fast Model vs. Main Model

```toml
[llm]
model = "deepseek-reasoner"       # Main model: planning, writing, complex tasks
fast_model = "deepseek-v4-flash"  # Fast model: extraction, classification, rerank
temperature = 0.7
```

The `fast_model` handles high-volume auxiliary calls:
- Entity extraction from search results
- Memory fact classification during `absorb`
- LLM-based reranking of search results
- Other side-tasks that don't require deep reasoning

When `fast_model` is empty, the main `model` is used for everything.

### Role-Based Model Overrides

```toml
[agent]
role_models = {
  "analyst" = "deepseek-reasoner",
  "researcher" = "deepseek-v4-flash",
  "verifier" = "gpt-4o-mini"
}
```

When set, agents assigned to that role use the specified model instead of the main `[llm] model`. This allows routing:
- `analyst` → powerful reasoning model
- `researcher` → cheap flash model
- `verifier` → balanced model

All from the same LLM provider endpoint.

### Provider Support

Fathom supports any OpenAI-compatible API provider:
- DeepSeek
- OpenAI (GPT-4, GPT-4o, o1, etc.)
- Any custom endpoint with standard chat-completions API

---

## 20. File Memory & Skills

Fathom has three systems for preserving knowledge between sessions:

1. **File memory** (MEMORY.md/USER.md) — stable "profile" of ~2 KB, always in the prompt
2. **Long-term semantic memory** (SQLite) — unlimited knowledge archive (see [Semantic Memory](#5-semantic-memory-absorb-hybrid-search-entity-graph))
3. **Skills** (SKILL.md) — reusable instructions, loaded on demand

### File Memory

**Location:** `~/.fathom/memory/`

| File | Purpose | Default Limit |
|------|---------|---------------|
| `MEMORY.md` | Agent's personal notes (environment facts, conventions, tool quirks, lessons) | 2200 characters |
| `USER.md` | What the agent knows about the user (preferences, style, habits) | 1375 characters |

Records are separated by `§` (U+00A7). Each record is free-form text.

**Design rationale:** File memory is a **hot cache** — the few most important facts that must influence every session. Unlike the semantic store (millions of facts, retrieved on demand), file memory is kept deliberately small so it can be injected into every system prompt without wasting token budget.

**Frozen snapshot:** A frozen snapshot of memory is injected into the system prompt at session start. During the session, records are saved to files immediately, but **do not change the prompt** — this preserves the LLM prefix cache. The snapshot is updated in the next session.

**Memory tool usage:**

```
memory(action="add", target="memory", content="LinkedIn returns HTTP 999 without a proxy")
memory(action="add", target="user", content="The user prefers concise answers")
memory(action="replace", target="memory", old_text="old text", content="new text")
memory(action="remove", target="memory", old_text="text to remove")
memory(action="batch", operations=[...])  # atomic operations
```

**Typed memories** (YAML frontmatter):

```markdown
---
name: user-preferences
description: "The user prefers B2B SaaS leads"
type: user
---
The user works in B2B SaaS and is interested in the EU market.
```

### Skills

**Location:** `~/.fathom/skills/`

Skills are reusable instructions in `SKILL.md` format. Each skill is a directory containing a `SKILL.md` file — the directory name becomes the slug.

```
~/.fathom/skills/
├── research/
│   ├── web-scraping/
│   │   └── SKILL.md
│   └── data-extraction/
│       └── SKILL.md
└── osint/
    └── lead-generation/
        └── SKILL.md
```

**SKILL.md format:**

```markdown
---
name: ocr-and-documents
description: "Extract text from PDFs and scans."
version: 0.1.0
---

# OCR and Documents

## When to Use
When you need to extract text from a PDF or scanned documents...

## How to Run
1. Use pdf_extract for extraction
2. ...

## Pitfalls
- Some PDFs use custom fonts
```

**Lazy-loading pattern:** The `SkillRegistry::to_system_prompt_block()` generates a compact index (name + description) that the agent sees in its prompt. When the agent decides to use a skill, it calls the `skill` tool, which loads the full `SKILL.md` content on demand. This prevents prompt bloat.

**Creating skills from experience:** The agent can save successful workflows as reusable skills via `create_from_experience(task, approach)`, which generates a `SKILL.md` and registers it for future sessions.

### Integration

```
Session Start
    │
    ▼
MemoryStore.load_memory() → frozen snapshot
    │
    ▼
SkillRegistry.discover() → list of skills
    │
    ▼
PromptBuilder: memory + skills in the volatile tier
    │
    ▼
Agent works, using memory tool to write records
    │
    ▼
Records saved to files (prompt unchanged — frozen snapshot)
    │
    ▼
Next session: updated snapshot
```