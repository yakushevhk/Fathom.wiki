# Search Backends

Fathom integrates **seven web-search backends** to provide redundancy, breadth, and cost flexibility across research tasks. The `SearchEngine` (in `crates/tools/src/search.rs`) dispatches queries through any of these backends, either individually, as a fallback chain (hybrid mode), or as a parallel ensemble with fusion ranking (smart mode).

---

## Quick Reference

| Backend | API Key Required | Auth Method | Protocol | Free Tier | Best For |
|---------|:----------------:|-------------|----------|:---------:|----------|
| **Linkup** | Yes | `Bearer` token | REST (POST) | Limited | General web search, quality results |
| **Exa** | Yes | `x-api-key` header | REST (POST) | Yes (1K queries) | Neural/embedding-based search, full-page text |
| **Tavily** | Yes | `Bearer` token | REST (POST) | Yes (1K queries/mo) | AI-focused search with synthesized answers |
| **Serper** | Yes | `X-API-KEY` header | REST (POST) | Yes (2.5K queries) | Google organic results, answer box |
| **Brave Search** | Yes | `X-Subscription-Token` header | REST (GET) | Yes (2K queries/mo) | Independent index, generous free tier |
| **Parallel.ai** | Yes | `x-api-key` header | REST (GET) | Yes | Research-grade, LLM-optimised results |
| **DuckDuckGo** | No | None | HTML scraping (GET) | Unlimited | Universal fallback, no API key needed |

---

## Configuration

All search backends are configured in `~/.fathom/config.toml` under the `[search]` section.

```toml
[search]
backend = "hybrid"  # linkup | exa | tavily | serper | brave | parallel | duckduckgo | hybrid | smart

[search.linkup]
api_key = "lu_..."

[search.exa]
api_key = "..."

[search.tavily]
api_key = "tvly-..."

[search.serper]
api_key = "..."

[search.brave]
api_key = "..."

[search.parallel]
api_key = "..."
```

### Environment Variables

You can also set any config key via environment at runtime:

```bash
PR_CONFIG=./my-config.toml fathom run "research topic"
```

### Switching Backends at Runtime

```bash
fathom config set search.backend smart
fathom config set search.backend exa
```

---

## Search Modes

### Single Backend Mode

Set `backend` to any of the seven backend names. All searches go exclusively to that provider.

```toml
[search]
backend = "exa"
```

### Hybrid Mode (default)

`backend = "hybrid"` tries backends **sequentially** in priority order, returning the first non-empty result set:

```
Linkup → Exa → Tavily → Serper → Brave → Parallel.ai → DuckDuckGo
```

Only backends that have an API key configured are attempted. DuckDuckGo (no key required) is always the final fallback. This mode provides graceful degradation: if your primary provider is rate-limited or down, the system automatically falls through to the next configured provider.

### Smart Mode

`backend = "smart"` runs **all** configured backends **in parallel** via `tokio::join!`, then:

1. Collects results from each backend with its source label.
2. Deduplicates by normalised URL (lowercased, `http://` → `https://`, stripped trailing slash, no fragment).
3. Ranks with **Reciprocal Rank Fusion (RRF)**: each result at rank `r` in a backend's list contributes `1 / (60 + r)` to that URL's total score.
4. Results returned by multiple backends — or ranked highly by a single backend — bubble to the top.
5. If no configured backend returned anything, falls back to DuckDuckGo.

Smart mode yields the broadest and most robust result set, but consumes quota from every configured provider on every query. Recommended for high-value research tasks where completeness matters more than cost.

---

## 1. Linkup

**Endpoint:** `POST https://api.linkup.so/v1/search`

**Auth:** `Authorization: Bearer {api_key}`

**Request Body:**
```json
{
  "q": "search query",
  "depth": "standard",
  "outputType": "searchResults",
  "includeImages": false
}
```

**Response Structure:**
```json
{
  "results": [
    {
      "type": "web",
      "title": "Page Title",
      "url": "https://example.com",
      "content": "Full text snippet up to 1000 chars..."
    }
  ]
}
```

**Key Details:**
- `depth` can be `"standard"` or `"deep"` (currently always `"standard"`).
- `outputType` is always `"searchResults"`.
- `includeImages` is always `false` — images are not fetched.
- Content is truncated to 1,000 characters in Fathom.
- Results with empty URLs are filtered out.

**Strengths:**
- High-quality, curated search index.
- Structured JSON response with clear title/URL/content fields.
- Good coverage of general web content.

**Weaknesses:**
- Requires a paid API key beyond the free tier.
- No built-in answer synthesis or featured snippets.

---

## 2. Exa

**Endpoint:** `POST https://api.exa.ai/search`

**Auth:** `x-api-key: {api_key}`

**Request Body:**
```json
{
  "query": "search query",
  "numResults": 10,
  "type": "auto"
}
```

**Response Structure:**
```json
{
  "results": [
    {
      "title": "Page Title",
      "url": "https://example.com",
      "text": "Full page text content...",
      "snippet": "Short excerpt...",
      "highlights": ["key sentence 1", "key sentence 2"],
      "score": 0.98
    }
  ]
}
```

**Key Details:**
- `type: "auto"` lets Exa choose the search mode (neural or keyword).
- Exa uses **neural search** (embedding-based) for high-quality semantic matching.
- Returns full page text in the `text` field in addition to snippets.
- `highlights` provide the most relevant sentences from the page.
- Snippet priority: `snippet` → first `highlights` entry → `text`.
- Results without a URL are filtered out.

**Strengths:**
- Semantic understanding — finds relevant results even without exact keyword matches.
- Full page text available for deep analysis.
- Highlights provide targeted excerpts.
- Good for research requiring deep content understanding.

**Weaknesses:**
- Higher cost per query than keyword-based backends.
- Can be slower due to embedding computation.
- Generated highlights may miss context.

---

## 3. Tavily

**Endpoint:** `POST https://api.tavily.com/search`

**Auth:** `Authorization: Bearer {api_key}`

**Request Body:**
```json
{
  "query": "search query",
  "max_results": 10,
  "include_answer": true
}
```

**Response Structure:**
```json
{
  "answer": "The synthesized answer to the query...",
  "results": [
    {
      "title": "Page Title",
      "url": "https://example.com",
      "content": "Page content excerpt...",
      "score": 0.9
    }
  ]
}
```

**Key Details:**
- `include_answer: true` requests a synthesised answer from Tavily's AI.
- When an answer is present, it is **prepended** as the first result with the title `"Tavily answer"` and borrows the top organic result's URL.
- Results without a URL are filtered out.
- Content is truncated to 1,000 characters.

**Strengths:**
- AI-synthesised answer provides a direct response to the query.
- Purpose-built for LLM research agents.
- Good balance of speed and quality.

**Weaknesses:**
- The synthesised answer may miss nuance or include inaccuracies.
- Free tier limited to 1,000 queries per month.
- Answer URL is borrowed from the top result, not independently sourced.

---

## 4. Serper

**Endpoint:** `POST https://google.serper.dev/search`

**Auth:** `X-API-KEY: {api_key}`

**Request Body:**
```json
{
  "q": "search query",
  "num": 10
}
```

**Response Structure:**
```json
{
  "organic": [
    {
      "title": "Page Title",
      "link": "https://example.com",
      "snippet": "Search result snippet...",
      "position": 1
    }
  ],
  "answerBox": {
    "answer": "42",
    "title": "The answer",
    "link": "https://ref.com",
    "snippet": "Featured snippet..."
  }
}
```

**Key Details:**
- Provides access to **Google's organic search results**.
- The `answerBox` field (Google's featured snippet / answer box) is extracted and **prepended** as the first result when present.
- Answer box priority: `answer` → `snippet`.
- Results without a link are filtered out.

**Strengths:**
- Google-quality results with rich snippets.
- Answer box provides direct, referenced answers.
- Generous free tier (2,500 queries).
- Fast — typically returns in under 500ms.

**Weaknesses:**
- Google's SERP layout can change, affecting parsing.
- Premium tier required for high-volume usage.
- Does not return full page content.

---

## 5. Brave Search

**Endpoint:** `GET https://api.search.brave.com/res/v1/web/search?q={query}&count={limit}`

**Auth:** `X-Subscription-Token: {api_key}`

**Headers:**
- `Accept: application/json`

**Response Structure:**
```json
{
  "web": {
    "results": [
      {
        "title": "Page Title",
        "url": "https://example.com",
        "description": "Page description...",
        "age": "2 days ago"
      }
    ]
  }
}
```

**Key Details:**
- Brave Search operates its **own independent search index** — not a wrapper around Google/Bing.
- Query URL-encoded, `count` parameter controls result limit.
- `description` is mapped to the `snippet` field.
- Results without a URL are filtered out.

**Strengths:**
- Independent index — provides different results than Google, useful for diverse perspectives.
- Generous free tier (2,000 queries per month).
- Privacy-respecting (no tracking).
- Simple GET-based API.

**Weaknesses:**
- Smaller index than Google — may miss niche content.
- Descriptions can be shorter than Google snippets.
- No answer box or AI synthesis.

---

## 6. Parallel.ai

**Endpoint:** `GET https://api.parallel.ai/v1/web/search?q={query}&limit={limit}`

**Auth:** `x-api-key: {api_key}`

**Response Structure:**
```json
{
  "results": [
    {
      "title": "Page Title",
      "url": "https://example.com",
      "snippet": "Search result snippet..."
    }
  ]
}
```

**Key Details:**
- Parallel.ai is a research-grade search API optimised for LLM agents.
- Query and limit are URL-encoded GET parameters.
- Results are mapped directly to the common `SearchResult` format.
- All fields are optional — missing fields default to empty strings.

**Strengths:**
- Built for AI research workflows.
- Clean, minimal JSON response.
- Good for integration with agent pipelines.

**Weaknesses:**
- Less well-known, smaller ecosystem.
- API stability and documentation may vary.
- Smaller index coverage than established providers.

---

## 7. DuckDuckGo

**Endpoint:** `GET https://html.duckduckgo.com/html/?q={query}`

**Auth:** None (no API key required)

**Headers:**
- `User-Agent: Mozilla/5.0 (compatible; ParallelResearch/0.1)`

**Response:** HTML page (scraped, not parsed from JSON)

**HTML Parsing (CSS Selectors):**
- Result container: `.result`
- Title + URL: `.result__a` (anchor tag, `href` attribute)
- Snippet: `.result__snippet`

**URL Decoding:**
- DuckDuckGo uses redirect links: `//duckduckgo.com/l/?uddg={url-encoded-url}`
- These are decoded to the real target URL.
- Relative URLs (`//...`) are prefixed with `https:`.

**Key Details:**
- **No API key required** — always available as a fallback.
- Slower and less reliable than API-based backends due to HTML scraping.
- Snippet text is extracted from the `.result__snippet` element.
- Results without a title or URL are skipped.
- Uses a custom `User-Agent` header (not the default browser one).

**Strengths:**
- **Universal fallback** — works even when all other backends are unconfigured.
- Completely free, no rate limits enforced by Fathom.
- Familiar, widely-used search engine.
- Privacy-respecting (no tracking).

**Weaknesses:**
- **HTML scraping** — fragile, depends on DuckDuckGo's HTML structure.
- Slower than API-based backends (full HTML page download).
- No structured data, no answer boxes, no AI synthesis.
- DuckDuckGo may change their HTML layout, breaking parsing.
- Higher latency and bandwidth usage.

---

## Unified Result Format

All backends normalise results into the common `SearchResult` struct:

```rust
pub struct SearchResult {
    pub title: String,
    pub url: String,
    pub snippet: String,
}
```

- **Snippet** is truncated to **1,000 characters** (`MAX_SNIPPET_CHARS`).
- Results with empty URLs are filtered out during parsing.
- All fields are `String` — missing data defaults to empty strings.

---

## Search Parameters

### `query`
- **Type:** String (required)
- **Description:** The search query, passed verbatim to the backend.
- **Tips:**
  - Use quotes for exact phrase matching: `"quantum computing applications"`
  - Include a year for time-sensitive queries: `"AI regulation 2026"`
  - Be specific — prefer `"Rust async runtime tokio performance benchmarks"` over `"Rust performance"`
  - Try 2–3 different query phrasings if initial results are poor

### `limit`
- **Default:** `10`
- **Description:** Maximum number of results to return.
- **Note:** Each backend's `limit` parameter is mapped to its native equivalent (`numResults`, `max_results`, `num`, `count`, etc.). The backend may return fewer results than requested.

### Recency, Region, Language

Fathom's current `SearchEngine` does **not** expose recency (time range), region, or language parameters to the caller. These are not yet part of the `SearchConfig` or `WebSearchParams` structs. If you need time-sensitive results, include the date or year directly in the query string (e.g., `"AI regulation 2026"`). Region and language filtering can be applied at the backend level via configuration if the backend supports it, but not through Fathom's `web_search` tool parameters.

---

## Hybrid Mode Priority Chain

```
1. Linkup     (if configured)
2. Exa        (if configured)
3. Tavily     (if configured)
4. Serper     (if configured)
5. Brave      (if configured)
6. Parallel   (if configured)
7. DuckDuckGo (always available, no key needed)
```

Each backend is tried only if its API key is configured. The first backend to return non-empty results wins. If all configured backends return empty, DuckDuckGo is the final fallback.

---

## Smart Mode: Reciprocal Rank Fusion

When `backend = "smart"`, all configured backends run simultaneously. Results are merged with RRF:

```
score(url) = Σ  1 / (60 + rank_i(url))
```

- **RRF_K = 60**: The standard RRF constant, dampening the impact of high ranks.
- A URL appearing in 3 backends at rank 1 scores higher than a URL appearing in 1 backend at rank 1.
- Ties are broken by occurrence count, then alphabetically by URL for deterministic output.
- URLs without a normalisable value (empty, whitespace-only) are dropped.
- Title and snippet are backfilled from later sources if earlier ones were empty.
- If no configured backend produced results, falls back to DuckDuckGo.

**Example:** A query returns:
- Linkup: `[A, B, C]`
- Exa: `[A, D, B]`
- Serper: `[E, A]`

RRF scores:
- A: `1/(60+1) + 1/(60+1) + 1/(60+2)` = 0.049 + 0.049 + 0.048 = **0.146**
- B: `1/(60+2) + 1/(60+3)` = 0.016 + 0.016 = **0.032**
- C: `1/(60+3)` = 0.016
- D: `1/(60+2)` = 0.016
- E: `1/(60+1)` = 0.016

Final order: **A, B, C, D, E** (B beats C/D/E due to appearing in two backends).

---

## Backend Selection Guidance

### When to Use Each Backend

| Use Case | Recommended Backend | Rationale |
|----------|-------------------|-----------|
| General web research | **Hybrid** (default) | Graceful fallback chain, no single point of failure |
| High-value, thorough research | **Smart** | All sources in parallel, RRF fusion for best coverage |
| Cost-sensitive, high volume | **DuckDuckGo** | Free, unlimited — but slower and less reliable |
| Semantic search / deep content | **Exa** | Neural search, full page text, highlights |
| Quick answers with synthesis | **Tavily** | AI-synthesised answer prepended to results |
| Google-quality results | **Serper** | Direct Google organic results + answer box |
| Independent index, diversity | **Brave** | Different index than Google, privacy-first |
| LLM-optimised research | **Parallel.ai** | Built for AI agent pipelines |

### Pricing Considerations

| Backend | Free Tier | Paid Tier |
|---------|:---------:|:----------:|
| Linkup | Limited | Pay-as-you-go |
| Exa | 1,000 queries | Pay-as-you-go |
| Tavily | 1,000 queries/month | Subscription |
| Serper | 2,500 queries | $0.00035/query |
| Brave | 2,000 queries/month | Subscription |
| Parallel.ai | Yes | Pay-as-you-go |
| DuckDuckGo | Unlimited | Free |

---

## Error Handling & Rate Limiting

All backends follow the same error-handling pattern:

1. **HTTP failure** (non-2xx status): Logged as a warning via `tracing::warn!`; returns empty results.
2. **Network error** (connection timeout, DNS failure): Logged as a warning; returns empty results.
3. **Parse error** (malformed JSON): Logged as a warning; returns empty results.

In **hybrid mode**, a failed backend is silently skipped — the next in the priority chain is tried. This ensures graceful degradation.

In **smart mode**, a failed backend simply contributes zero results; the remaining backends' results are fused normally.

The HTTP client uses a 30-second connect timeout and a 10-second read timeout (configured globally in `pr_core::http_client()`).

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     web_search tool                          │
│                    (WebSearchTool)                            │
│  crates/tools/src/web.rs                                     │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                    SearchEngine                               │
│                  crates/tools/src/search.rs                   │
│                                                               │
│  search(query, limit) → match config.backend                  │
│    ├── "linkup"     ──► search_linkup()                       │
│    ├── "exa"        ──► search_exa()                          │
│    ├── "tavily"     ──► search_tavily()                       │
│    ├── "serper"     ──► search_serper()                       │
│    ├── "brave"      ──► search_brave()                        │
│    ├── "parallel"   ──► search_parallel()                     │
│    ├── "smart"      ──► smart_search()                        │
│    │                   (tokio::join! all backends, RRF merge) │
│    ├── "hybrid"     ──► search_hybrid()                       │
│    │                   (sequential fallback chain)            │
│    └── default      ──► search_duckduckgo()                   │
│                                                               │
│  All backends return Vec<SearchResult>                        │
│    { title, url, snippet }                                    │
└─────────────────────────────────────────────────────────────┘
```

### SearchConfig (from `pr_core::config`)

```rust
pub struct SearchConfig {
    pub backend: String,          // "hybrid" (default)
    pub linkup: Option<LinkupConfig>,
    pub parallel: Option<ParallelConfig>,
    pub exa: Option<ExaConfig>,
    pub tavily: Option<TavilyConfig>,
    pub serper: Option<SerperConfig>,
    pub brave: Option<BraveConfig>,
}
```

Each provider config is a simple struct:
```rust
pub struct LinkupConfig { pub api_key: String }
pub struct ExaConfig { pub api_key: String }
pub struct TavilyConfig { pub api_key: String }
pub struct SerperConfig { pub api_key: String }
pub struct BraveConfig { pub api_key: String }
pub struct ParallelConfig { pub api_key: String }
```

The `SearchEngine` is constructed once per search call in `web_search`'s `execute()`:

```rust
let engine = SearchEngine::new(ctx.search_config.clone());
let results = engine.search(&params.query, params.limit).await;
```

---

## Integration with Other Tools

### `web_search` Tool
The `web_search` tool (in `web.rs`) is the primary user-facing interface. It accepts `query` (required) and `limit` (optional, default 10), creates a `SearchEngine` from the session's `SearchConfig`, and formats results as:

```
Search results for 'query':

1. **Title**
   URL: https://...
   Text snippet
```

The tool also attaches structured metadata (`query`, `count`, `sources`) for the findings harvester.

### `search_news` Tool
The news search tool (`news.rs`) uses `SearchConfig` to access web search backends when searching for news articles. It has its own `NewsSearch` struct that holds a `search_config` reference.

### `search_social` Tool
The social search tool (`social_search.rs`) uses the `SearchEngine` to find social media profiles by searching for people on platforms like LinkedIn, Twitter, etc.

### `find_leads` Tool
The lead finder (`lead_finder.rs`) creates a `SocialSearch` with the session's `SearchConfig` to run social media searches as part of the lead generation pipeline.

### `search_business_directory` Tool
The business directory search (`directories.rs`) is a separate system using dedicated APIs (2GIS, Google Places, Yandex Maps, Yellow Pages) — it does **not** use the web search backends.

---

## Caching

The HTTP response cache (`FetchCache` in `cache.rs`) caches successful responses by URL:
- **Size:** 64 entries
- **TTL:** 10 minutes
- **Eviction:** Oldest entry when full

This reduces redundant network calls when the same query is issued multiple times within a short window. Only successful responses are cached.

---

## Injection Protection

All search results (as untrusted web content) are wrapped in `<untrusted_web_content>` markers by the injection protection layer (`injection.rs`). The content is scanned for 12 known prompt injection patterns (e.g., "ignore previous instructions", "reveal your system prompt"). Detected patterns are logged in the tool output metadata as `injection_hits`.

---

## Testing

The search engine has comprehensive unit tests covering:

- **Engine creation:** Default config creates a valid engine.
- **Unconfigured backends:** All backends return empty without API keys.
- **DuckDuckGo parsing:** Empty HTML, multiple results, redirect URL decoding, limit enforcement.
- **Exa parsing:** Multiple results, snippet vs highlights vs text priority, limit enforcement, empty/malformed responses, filtering empty URLs.
- **Tavily parsing:** With and without synthesised answer, malformed responses.
- **Serper parsing:** Organic results, answer box prepending, malformed responses.
- **Brave parsing:** Multiple results, empty/invalid responses.
- **URL normalization:** Lowercasing, `http://` → `https://`, fragment stripping, whitespace trimming, empty input.
- **RRF merging:** Deduplication, backfilling, ranking by intersource agreement, limit enforcement, empty URL filtering, empty input.
- **Snippet truncation:** Under limit, at limit, over limit, multibyte character safety.

Run tests with:

```bash
cargo test -p pr-tools -- search
```