# Configuration Reference

Fathom is configured via a single TOML file, by default `~/.fathom/config.toml`. All sections are optional — every field has a sensible default and missing sections load without error. Old configs from earlier versions continue to work as new fields are added with `#[serde(default)]`.

## Config File Location

| Source | Path |
|--------|------|
| Default | `~/.fathom/config.toml` |
| Override | `PR_CONFIG=/path/to/config.toml` (env var) |
| Memory DB | `PR_MEMORY_DB=/path/to/memory.db` (env var) |

The config is loaded at startup by `AppConfig::load()`. Use `PR_CONFIG` for one-off runs, testing, or budget configurations without touching your main config file.

---

## Full Example

```toml
# ~/.fathom/config.toml

# ─────────────────────────────────────────────
# LLM Provider
# ─────────────────────────────────────────────
[llm]
provider = "deepseek"
base_url = "https://api.deepseek.com"
api_key = "sk-your-key"
model = "deepseek-v4-flash"
fast_model = "deepseek-v4-flash"
max_tokens = 8192
temperature = 0.7

# ─────────────────────────────────────────────
# Agent Orchestration
# ─────────────────────────────────────────────
[agent]
max_depth = 2
max_agents = 20
max_iterations = 50
timeout_seconds = 600
use_multiprocess = false
max_concurrent_children = 4
stall_warn_seconds = 450
stall_kill_seconds = 1200
session_token_limit = 0
replan_rounds = 1
approval_tools = ["save_contacts", "git_push"]
approval_fallback = "allow"
approval_timeout_seconds = 300

# Per-role tool deny-lists
[agent.deny_tools]
analyst = ["shell", "save_contacts"]
verifier = ["spawn_agent"]

# Per-role model overrides (same endpoint, different model id)
[agent.role_models]
analyst = "deepseek-reasoner"
researcher = "deepseek-v4-flash"

# ─────────────────────────────────────────────
# Search Backends
# ─────────────────────────────────────────────
[search]
backend = "hybrid"  # linkup|exa|tavily|serper|brave|parallel|duckduckgo|hybrid|smart

[search.linkup]
api_key = "lnk_..."
[search.exa]
api_key = "exa_..."
[search.tavily]
api_key = "tvly-..."
[search.serper]
api_key = "serper-..."
[search.brave]
api_key = "BSA-..."
[search.parallel]
api_key = "para_..."

# ─────────────────────────────────────────────
# Context Management
# ─────────────────────────────────────────────
[context]
context_window = 128000
context_window_profile = "low"  # low|max
compact_threshold = 0.50
tool_output_max_bytes = 50000
tool_output_max_lines = 2000
turn_budget_bytes = 200000

# ─────────────────────────────────────────────
# Output Directory
# ─────────────────────────────────────────────
[output]
dir = "./research-output"

# ─────────────────────────────────────────────
# Export Format
# ─────────────────────────────────────────────
[export]
format = "html"  # pdf|html|json|docx

# ─────────────────────────────────────────────
# Notifications
# ─────────────────────────────────────────────
[notifications]
webhook_url = "https://hooks.example.com/fathom"
email_to = "user@example.com"
email_from = "fathom@example.com"
smtp_host = "smtp.example.com"
smtp_port = 587
smtp_username = "fathom"
smtp_password = "smtp-password"
telegram_bot_token = "123456:ABC-DEF..."
telegram_chat_id = "-1001234567890"

# ─────────────────────────────────────────────
# Contact Database
# ─────────────────────────────────────────────
[contacts]
db_path = "./contacts.db"
pg_url = "postgresql://user:pass@localhost:5432/fathom_contacts"

# ─────────────────────────────────────────────
# CRM Sync
# ─────────────────────────────────────────────
[crm]
provider = "amocrm"  # amocrm|bitrix24|hubspot
domain = "mycompany"
api_key = "crm-integration-token"

# ─────────────────────────────────────────────
# Long-term Semantic Memory
# ─────────────────────────────────────────────
[memory]
enabled = true
db_path = ""
embeddings = "auto"
embedding_base_url = ""
embedding_api_key = ""
embedding_model = "text-embedding-3-small"
semantic_weight = 0.7
top_k = 5
min_score = 0.25
temporal_decay = 0.01
auto_digest = true
llm_classify = true
rerank = false
gc_ttl_days = 30
gc_compact_above = 200
gc_confidence_decay_rate = 0.02
gc_confidence_threshold = 0.15
gc_auto = true

# ─────────────────────────────────────────────
# MCP Tool Servers
# ─────────────────────────────────────────────
[[mcp.servers]]
name = "web-search"
transport = "stdio"
command = "npx"
args = ["-y", "@modelcontextprotocol/server-web-search"]

[[mcp.servers]]
name = "remote-tools"
transport = "http"
url = "https://mcp.example.com"

# ─────────────────────────────────────────────
# Lifecycle Hooks
# ─────────────────────────────────────────────
[[hooks]]
event = "PreToolUse"
command = "/usr/local/bin/audit-tool"
tool = "shell"
timeout_ms = 3000

[[hooks]]
event = "Stop"
command = "/usr/local/bin/log-metrics"
args = ["--session-end"]
```

---

## `[llm]` — LLM Provider

Controls which provider and model drive the agent fleet. All agents in a session share the same LLM endpoint unless `role_models` (see `[agent]`) overrides per role.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `provider` | string | `"deepseek"` | Provider name |
| `base_url` | string | `"https://api.deepseek.com"` | API endpoint |
| `api_key` | string | `""` | **Required** for operation |
| `model` | string | `"deepseek-chat"` | Primary model for planning, reports, complex tasks |
| `fast_model` | string | `""` | Cheap model for auxiliary calls (extract, classify, rerank). Empty → uses `model` |
| `max_tokens` | u32 | `8192` | Max response tokens |
| `temperature` | f32 | `0.7` | Generation randomness (0.0–1.0) |

### Multi-model Routing

The `fast_model` field enables a two-tier architecture:

- **`model`** — used for high-value reasoning: planning, report writing, complex multi-step tool chains.
- **`fast_model`** — used for high-volume auxiliary calls: entity extraction from search results, memory fact classification during `absorb`, LLM-based reranking of search results, and other side-tasks that don't require deep reasoning.

When `fast_model` is empty, the main `model` is used for everything.

### Temperature Guidance

| Range | Use Case |
|-------|----------|
| 0.1–0.3 | Extraction, classification, structured output |
| 0.7–0.9 | Creative synthesis, report writing, exploration |

Both `model` and `fast_model` can be overridden per-role via `role_models` in the `[agent]` section.

### Example: Two-tier setup

```toml
[llm]
provider = "deepseek"
base_url = "https://api.deepseek.com"
api_key = "sk-..."
model = "deepseek-reasoner"      # strong model for reasoning
fast_model = "deepseek-v4-flash" # cheap model for side-tasks
max_tokens = 16384
temperature = 0.7
```

---

## `[agent]` — Agent Orchestration

Governs the agent topology: how many agents can be spawned, how deeply they nest, how long they run, and what safety gates are in place.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `max_depth` | u32 | `2` | Max agent nesting depth (root = 0, child = 1, …) |
| `max_agents` | u32 | `20` | Max agents per session |
| `max_iterations` | u32 | `50` | Max LLM turns per agent |
| `timeout_seconds` | u64 | `600` | Per-agent wall-clock timeout |
| `use_multiprocess` | bool | `false` | Isolate agents in separate OS processes |
| `max_concurrent_children` | u32 | `4` | Max children a single parent can spawn simultaneously |
| `stall_warn_seconds` | u64 | `450` | Seconds of no progress before warning (0 = off) |
| `stall_kill_seconds` | u64 | `1200` | Seconds of no progress before hard cancel (0 = off) |
| `session_token_limit` | u64 | `0` | Session-wide token budget (0 = unlimited) |
| `replan_rounds` | u32 | `1` | Goal Mode gap-filling rounds (0 = off) |
| `approval_tools` | string[] | `["save_contacts", "git_push"]` | Tools requiring operator approval |
| `approval_fallback` | string | `"allow"` | Verdict without operator: `allow` or `deny` |
| `approval_timeout_seconds` | u64 | `300` | Wait for operator before fallback (0 = immediate) |
| `deny_tools` | map | `{}` | Per-role tool deny-lists |
| `role_models` | map | `{}` | Per-role model overrides |

### Nesting and Concurrency

`max_depth` controls how many levels of sub-agent spawning are allowed. A root agent is depth 0, its children are depth 1, grandchildren depth 2, etc. `max_concurrent_children` limits how many children a single parent can spawn simultaneously — this prevents runaway parallelism from overwhelming the LLM backend or search providers.

`use_multiprocess` runs each agent in a separate OS process via `std::process::Command`, providing stronger isolation and separate memory-space garbage collection at the cost of higher startup latency and IPC overhead.

### Stall Detection

The runtime tracks whether an agent is making observable progress (new tool calls, new messages, state changes). After `stall_warn_seconds` of no progress, a warning is emitted via the notifier. After `stall_kill_seconds`, the agent is hard-cancelled. Setting either to `0` disables the corresponding gate.

### Approval Flow

Tools listed in `approval_tools` are gated — they do not execute until an operator explicitly approves. In the TUI the operator is prompted with `y/n`; in the HTTP API the operator calls `POST /sessions/:id/approve`. If the operator does not respond within `approval_timeout_seconds`, the `approval_fallback` verdict applies.

```toml
[agent]
approval_tools = ["save_contacts", "git_push", "shell"]
approval_fallback = "deny"          # fail-safe: deny if no operator
approval_timeout_seconds = 120      # 2 minutes to decide
```

### Role-based Tool Deny-lists

`deny_tools` is a map from role name to a list of tool names that are blocked for that role. Supported roles: `coordinator`, `researcher`, `analyst`, `verifier`, `writer`.

```toml
[agent.deny_tools]
analyst = ["save_contacts", "git_push", "shell"]
verifier = ["spawn_agent"]
researcher = ["git_push"]
```

### Role-based Model Overrides

`role_models` maps role names to model identifiers. Agents assigned to that role use the specified model instead of the main `[llm] model`.

```toml
[agent.role_models]
analyst = "deepseek-reasoner"      # strong model for analysis
researcher = "deepseek-v4-flash"   # cheap model for search
```

### Session Token Budget

The `session_token_limit` is split equally among tasks in each fan-out round. Children inherit the remaining parent cap. When the cap is exhausted, `spawn_agent` refuses. New tasks and replanning do not start when the total budget is exhausted. With no limit (`0`) behavior is unchanged.

```toml
# Cap the entire session at ~1M tokens
session_token_limit = 1000000
```

---

## `[search]` — Web Search Backends

Configures which web-search backends are available and how they are combined.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `backend` | string | `"hybrid"` | Backend selection strategy |

### Backend Values

| Value | Behavior |
|-------|----------|
| `linkup` | Pin all searches to LinkUp |
| `exa` | Pin to Exa |
| `tavily` | Pin to Tavily |
| `serper` | Pin to Serper |
| `brave` | Pin to Brave Search |
| `parallel` | Pin to Parallel AI |
| `duckduckgo` | Pin to DuckDuckGo (no API key needed) |
| `hybrid` | Fallback chain: first configured backend with results |
| `smart` | All configured backends in parallel, RRF fusion |

### Backend Credentials

Each search provider gets its own sub-section with an `api_key`. Only providers with keys configured are available.

```toml
[search]
backend = "smart"

[search.linkup]
api_key = "lnk_your_key"

[search.exa]
api_key = "exa_your_key"

[search.tavily]
api_key = "tvly_your_key"

[search.serper]
api_key = "serper_your_key"

[search.brave]
api_key = "BSA_your_key"

[search.parallel]
api_key = "para_your_key"
```

DuckDuckGo does not require a key and is always available.

### Hybrid Mode

Iterates through configured backends in order (linkup → exa → tavily → serper → brave → parallel → duckduckgo) and returns results from the first one that returns non-empty results. This provides a simple fallback chain — if your primary provider is rate-limited or down, the system falls through to the next configured provider.

### Smart Mode

Runs all configured backends simultaneously for every query, then merges results via **Reciprocal Rank Fusion (RRF)**. Duplicate URLs are collapsed, and the combined ranking reflects consensus across all providers. This yields the broadest result set but consumes quota from every configured provider on every query.

---

## `[context]` — Context Management

Controls how the system budgets tokens, truncates tool output, and triggers compaction to stay within the LLM's context window.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `context_window` | u32 | `128000` | Context window in tokens |
| `context_window_profile` | string | `"low"` | Window profile: `low` (128K) or `max` (256K) |
| `compact_threshold` | f32 | `0.50` | Window fraction that triggers compaction |
| `tool_output_max_bytes` | u32 | `50000` | Per-tool output cap in bytes |
| `tool_output_max_lines` | u32 | `2000` | Per-tool output cap in lines |
| `turn_budget_bytes` | u32 | `200000` | Per-turn aggregate budget in bytes |

### Window Resolution

The effective context window is resolved by a two-step process:

1. **`resolve_window()`** — if `context_window` is explicitly set to a positive value, it is used as `Confirmed` evidence. If `context_window` is `0` or left at default, the `context_window_profile` determines the floor:
   - `low` → 128,000 tokens
   - `max` → 256,000 tokens
2. **`effective_window()`** — applies an absolute safety floor of 32,000 tokens, so even a very small confirmed window is never below this minimum.

```toml
[context]
context_window = 0           # defer to profile
context_window_profile = "max"  # → 256K floor
```

### Compaction

When the active context exceeds `compact_threshold × context_window` tokens, the runtime compresses the conversation history: older messages are summarized, redundant tool outputs are pruned, and the compacted representation is injected back into the context. This prevents hitting the model's hard window limit while preserving essential information.

### Tool Output Truncation

Tool outputs are truncated at `tool_output_max_bytes` **or** `tool_output_max_lines`, whichever is reached first. This prevents runaway tool outputs (e.g. a full HTML page from a scraper) from consuming the entire context budget. The truncation is applied per tool call, not per tool — each invocation gets its own slice of the budget.

### Per-turn Budget

`turn_budget_bytes` limits the aggregate size of a single LLM call (system prompt + history + tool outputs + user message). If the next turn would exceed this budget, the system attempts compaction first; if compaction still doesn't fit, the turn is refused with an actionable error.

---

## `[output]` — Output Directory

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `dir` | string | `"./research-output"` | Output directory for session results |

The directory is created automatically if it does not exist. Each session creates a timestamped subdirectory within this path containing the final report, intermediate artifacts, exported contact files, and logs.

---

## `[export]` — Export Format

Controls how the final research deliverables are exported.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `format` | string | `"html"` | `pdf`, `html`, `json`, or `docx` |

### Format Details

| Format | Description | Dependencies |
|--------|-------------|-------------|
| `html` | Self-contained HTML report with embedded CSS and inline images | None |
| `json` | Structured JSON document (contacts, findings, sources) | None |
| `pdf` | PDF via pandoc conversion from HTML | `pandoc` + LaTeX |
| `docx` | Word document via pandoc conversion from HTML | `pandoc` |

When pandoc is not available and `pdf` or `docx` is requested, the system falls back to `html` and emits a warning. Unknown format values are treated as `html`.

---

## `[notifications]` — Multi-channel Notifications

Multi-channel notification system for session completion events. Notifications are sent only when the corresponding field is non-empty — enable any subset of channels independently.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `webhook_url` | string | `""` | URL for JSON POST on completion |
| `email_to` | string | `""` | Email recipient |
| `email_from` | string | `""` | Sender (default: `fathom@localhost`) |
| `smtp_host` | string | `""` | SMTP server (default: `localhost`) |
| `smtp_port` | u16 | `587` | SMTP port |
| `smtp_username` | string | `""` | SMTP username |
| `smtp_password` | string | `""` | SMTP password |
| `telegram_bot_token` | string | `""` | Telegram bot token from [@BotFather](https://t.me/BotFather) |
| `telegram_chat_id` | string | `""` | Chat ID (negative for groups) |

### Webhook

When `webhook_url` is set, the system sends an HTTP POST with a JSON body containing the session ID, status (`completed` / `failed` / `timeout`), summary text, and a link to the output directory. Ideal for integration with CI/CD pipelines, Slack bots via Zapier/n8n, or custom dashboards.

### Email

When `email_to` and `smtp_host` are set, the system sends an HTML email notification. The `email_from` field defaults to `fathom@localhost` if left empty. SMTP authentication is used when `smtp_username` is non-empty.

### Telegram

When both `telegram_bot_token` and `telegram_chat_id` are set, the system sends a Telegram message via the Bot API. The message includes the session status and a brief summary.

### Example: Slack via webhook

```toml
[notifications]
webhook_url = "https://hooks.slack.com/services/T00/B00/xxxx"
```

### Example: Full email + Telegram

```toml
[notifications]
email_to = "team@example.com"
email_from = "fathom@example.com"
smtp_host = "smtp.example.com"
smtp_port = 587
smtp_username = "fathom"
smtp_password = "app-password"
telegram_bot_token = "123456:ABC-DEF1234"
telegram_chat_id = "-1001234567890"
```

---

## `[contacts]` — Contact Database

The contacts database stores all harvested or imported contact records. Supports two backends: SQLite (default) and PostgreSQL.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `db_path` | string | `"./contacts.db"` | Path to SQLite contacts database |
| `pg_url` | string | `""` | PostgreSQL URL (non-empty → uses PG) |

### Backend Selection

When `pg_url` is non-empty, the system uses PostgreSQL. Otherwise it uses SQLite at `db_path`. The SQLite database is created automatically on first use. The PostgreSQL connection string follows the standard format:

```
postgresql://user:password@host:port/database
```

### Contact Schema

Each contact record stores:

| Field | Description |
|-------|-------------|
| `name` | Full name |
| `title` | Job title / role |
| `company` | Company name |
| `email` | Email address |
| `phone` | Phone number (E.164) |
| `social_profiles` | LinkedIn, Twitter, GitHub, Telegram, etc. |
| `tags` | Free-form tags |
| `notes` | Free-form notes |
| `source` | Which research session produced it |
| `timestamps` | Created and updated timestamps |

Deduplication is keyed by normalized email or phone: when a new record matches an existing one, data is merged rather than duplicated — blank fields are filled, social profiles, tags, and notes are appended.

### Example: SQLite

```toml
[contacts]
db_path = "./contacts.db"
```

### Example: PostgreSQL

```toml
[contacts]
pg_url = "postgresql://fathom:p4ss@pg.example.com:5432/fathom_contacts"
```

---

## `[crm]` — CRM Sync

Pushes collected contacts to external CRM platforms. Optional and disabled by default.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `provider` | string | `""` | `amocrm`, `bitrix24`, `hubspot`, or empty (disabled) |
| `domain` | string | `""` | Domain/subdomain (amoCRM, Bitrix24) |
| `api_key` | string | `""` | API key or token |

### Provider Notes

| Provider | `domain` | `api_key` |
|----------|----------|-----------|
| **amoCRM** | Subdomain (e.g. `mycompany` → `mycompany.amocrm.ru`) | Integration token from Settings → API Access |
| **Bitrix24** | Portal URL (e.g. `mycompany.bitrix24.com`) | Webhook secret or OAuth token |
| **HubSpot** | Unused | Private app access token |

Contacts are pushed asynchronously — the CRM sync runs in the background after the session completes, and failures are logged but do not block the session.

### Example: amoCRM

```toml
[crm]
provider = "amocrm"
domain = "mycompany"
api_key = "2a3b4c5d6e7f..."
```

### Example: HubSpot

```toml
[crm]
provider = "hubspot"
api_key = "pat-eu1-1234-5678-..."
```

---

## `[memory]` — Long-term Semantic Memory

The memory subsystem stores self-contained facts in a SQLite database with hybrid (vector + BM25) search, append-only supersession chains, and an `absorb` pipeline that deduplicates and links new facts against existing ones. Inspired by the mem0/Memora approach to persistent agent memory.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `true` | Master switch for the subsystem |
| `db_path` | string | `""` | Path to SQLite; empty = `~/.fathom/memory.db` |
| `embeddings` | string | `"auto"` | `auto`, `openai`, or `tfidf` |
| `embedding_base_url` | string | `""` | Embedding endpoint; empty = `llm.base_url` |
| `embedding_api_key` | string | `""` | Embedding key; empty = `llm.api_key` |
| `embedding_model` | string | `"text-embedding-3-small"` | Embedding model (OpenAI backend) |
| `semantic_weight` | f32 | `0.7` | Vector weight in hybrid score (0–1) |
| `top_k` | u32 | `5` | Number of search/digest results |
| `min_score` | f32 | `0.25` | Minimum score for result inclusion |
| `temporal_decay` | f32 | `0.01` | Linear freshness decay per day (0 = off) |
| `auto_digest` | bool | `true` | Inject digest into top-agent prompts |
| `llm_classify` | bool | `true` | LLM classification of facts in absorb |
| `rerank` | bool | `false` | LLM-reranking of search results as second pass |
| `gc_ttl_days` | u32 | `30` | GC: age after which untouched run facts are archived |
| `gc_compact_above` | u32 | `200` | GC: active-row threshold for N→1 compaction |
| `gc_confidence_decay_rate` | f64 | `0.02` | GC: daily confidence decay for unused facts |
| `gc_confidence_threshold` | f64 | `0.15` | GC: minimum confidence; below = archived |
| `gc_auto` | bool | `false` | Auto-run GC + distill on a background timer (hourly) |

### Embedding Backend Selection

| Value | Behavior |
|-------|----------|
| `auto` | Attempts to use the LLM provider's embedding endpoint (OpenAI-compatible); falls back to TF-IDF if unavailable |
| `openai` | Explicitly uses the OpenAI-compatible embedding API at `embedding_base_url` with `embedding_model` |
| `tfidf` | Pure TF-IDF vectorization (no external API call, works offline, suitable for small-to-medium stores) |

### Hybrid Search Formula

```
score = w × vector_sim  +  (1 − w) × bm25_score
```

Where `w = semantic_weight`:

| `semantic_weight` | Behavior |
|-------------------|----------|
| `1.0` | Pure vector (semantic) search |
| `0.7` | 70% semantic + 30% keyword (default) |
| `0.0` | Pure BM25 keyword search |

### Temporal Decay

Each day a fact ages, its score is reduced by `decay × days_since_creation`. This ensures newer, more relevant facts are preferred over older ones. Set to `0` to disable.

### Absorb Pipeline

When new facts are ingested, the `absorb` pipeline performs:

1. **Secrets detection** — API keys, tokens, PEM data are rejected on write
2. **Deduplication** — checks if a semantically similar fact already exists
3. **Linking** — connects the new fact to related existing facts via supersession chains
4. **LLM classification** — if `llm_classify` is true, the fast LLM assigns categories and confidence scores (outcomes: `new_fact`, `update`, `contradiction`, `duplicate`, `irrelevant`)
5. **Storage** — the fact is written to the SQLite store with its embedding vector and metadata

### Auto-digest

When `auto_digest` is true, the memory subsystem injects a digest of the most relevant facts into the top-level agent's system prompt at the start of each session. This provides persistent context across sessions without manual retrieval.

### Garbage Collection

| Field | Purpose |
|-------|---------|
| `gc_ttl_days` | Age (days) after which untouched run-scoped facts are archived |
| `gc_compact_above` | When a scope group has more than this many active rows, older/lower-confidence facts are merged into a single summary row |
| `gc_confidence_decay_rate` | Each unused day reduces confidence by this rate |
| `gc_confidence_threshold` | Facts below this confidence are archived |
| `gc_auto` | When true, GC + distill runs on a background timer (hourly) |

### Example: Minimal (offline, TF-IDF)

```toml
[memory]
enabled = true
embeddings = "tfidf"
gc_auto = true
```

### Example: Full OpenAI embeddings

```toml
[memory]
enabled = true
embeddings = "openai"
embedding_base_url = "https://api.openai.com/v1"
embedding_api_key = "sk-..."
embedding_model = "text-embedding-3-small"
semantic_weight = 0.7
top_k = 10
min_score = 0.2
temporal_decay = 0.005
auto_digest = true
llm_classify = true
rerank = true
gc_ttl_days = 60
gc_compact_above = 300
gc_auto = true
```

---

## `[[mcp.servers]]` — MCP Tool Servers

Array of MCP (Model Context Protocol) servers. Each server extends the agent's toolset with external capabilities — databases, APIs, file systems, or custom logic. Servers are connected at startup and their tools are registered into the global tool registry alongside the built-in tools.

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Server name (for logging and debugging) |
| `transport` | string | `stdio` or `http` |
| `command` | string? | Command to run (for stdio transport) |
| `args` | string[] | Command arguments (for stdio transport) |
| `url` | string? | Server URL (for http transport) |

### Transport Types

| Transport | Description |
|-----------|-------------|
| `stdio` | Spawns the server as a subprocess; communicates via stdin/stdout using JSON-RPC. Ideal for local npm tools. |
| `http` | Reaches the server over HTTP POST at the specified `url`. Suitable for remote or shared tool servers. |

Both transport types are connected concurrently at startup. A failed connection logs a warning but does not prevent the session from starting.

### Example: Local web search server

```toml
[[mcp.servers]]
name = "web-search"
transport = "stdio"
command = "npx"
args = ["-y", "@modelcontextprotocol/server-web-search"]
```

### Example: Remote tool server

```toml
[[mcp.servers]]
name = "remote-tools"
transport = "http"
url = "https://mcp.example.com"
```

### Example: Filesystem server

```toml
[[mcp.servers]]
name = "filesystem"
transport = "stdio"
command = "npx"
args = ["-y", "@modelcontextprotocol/server-filesystem", "/workspace"]
```

---

## `[[hooks]]` — Lifecycle Hooks

Lifecycle hooks extend the system with custom subprocess callbacks at specific points in the agent execution lifecycle. A hook is a short-lived command that receives a JSON payload on stdin and returns a JSON verdict on stdout.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `event` | string | — | `PreToolUse`, `PostToolUse`, or `Stop` |
| `command` | string | — | Command to run |
| `args` | string[] | `[]` | Command arguments |
| `tool` | string | `""` | Optional: only fire for this tool name |
| `timeout_ms` | u64 | `5000` | Hook timeout in milliseconds |

### Events

| Event | Fires | Hook Receives | Hook Returns |
|-------|-------|---------------|--------------|
| `PreToolUse` | Before a tool is invoked | `event`, `session_id`, `agent_id`, `role`, `tool`, `args` | `{ "verdict": "allow" | "deny" }` |
| `PostToolUse` | After a tool completes | `event`, `session_id`, `agent_id`, `role`, `tool`, `args`, `output` | Any JSON (accepted but ignored) |
| `Stop` | When an agent is being stopped (completion, cancellation, error) | `event`, `session_id`, `agent_id`, `role`, `output` | Any JSON (accepted but ignored) |

### Tool Filtering

When `tool` is non-empty, the hook only fires for invocations of that specific tool. When empty, the hook fires for every tool. This allows fine-grained control: a `PreToolUse` hook can deny `shell` for the `researcher` role while allowing it for `coordinator`.

### Timeout

Every hook has a `timeout_ms` (default 5 seconds). If the hook does not respond within this window, it is killed and its verdict is treated as `allow` (for `PreToolUse`) or ignored (for `PostToolUse`/`Stop`). This prevents a misbehaving hook from blocking the agent indefinitely.

### Example: Audit shell commands

```toml
[[hooks]]
event = "PreToolUse"
command = "/usr/local/bin/audit-tool"
tool = "shell"
timeout_ms = 3000
```

### Example: Log metrics at session end

```toml
[[hooks]]
event = "Stop"
command = "/usr/local/bin/log-metrics"
args = ["--session-end"]
```

### Example: Custom webhook on every tool use

```toml
[[hooks]]
event = "PostToolUse"
command = "/usr/local/bin/webhook-notify"
args = ["https://hooks.example.com/fathom-tools"]
tool = "save_contacts"
```

---

## Profiles — Persona Presets

Profiles (personas) are named TOML presets that tune the fleet for a class of tasks. A profile is a small declarative overlay applied on top of `~/.fathom/config.toml`:

- An extra system-prompt block injected into every agent
- Optional overrides for the main/fast model, temperature, and depth
- Extra tools denied for every role

Profiles live in `~/.fathom/profiles/<name>.toml`. Three built-in presets are available without any files on disk.

### Profile Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Profile name |
| `description` | string | Human-readable description |
| `prompt` | string | Extra system-prompt block injected into every agent |
| `model` | string? | Override `[llm] model` |
| `fast_model` | string? | Override `[llm] fast_model` |
| `temperature` | f32? | Override `[llm] temperature` |
| `max_depth` | u32? | Override `[agent] max_depth` |
| `max_agents` | u32? | Override `[agent] max_agents` |
| `max_iterations` | u32? | Override `[agent] max_iterations` |
| `timeout_seconds` | u64? | Override `[agent] timeout_seconds` |
| `replan_rounds` | u32? | Override `[agent] replan_rounds` (0 = disable replanning) |
| `deny_tools` | string[] | Tools denied for every role (merged into `[agent] deny_tools`) |

### Built-in Presets

| Profile | Purpose | Key Settings |
|---------|---------|--------------|
| `hunter` | Aggressive lead harvesting | `max_agents = 6`, prioritizes people pages, always runs `extract_contacts` + `save_contacts` |
| `analyst` | Deep research, no side effects | Denies `save_contacts` and `git_push`, requires source URLs for every claim |
| `validator` | Verify and enrich existing contacts | Denies `spawn_agent`, works through contacts one by one |

### Using Profiles

```bash
# List available profiles (built-in + user-defined)
fathom profiles list

# Show a profile's definition
fathom profiles show hunter

# Run with a profile
fathom run --profile hunter "Find decision makers at Acme Corp"

# Create a new profile template
fathom profiles new security-audit

# Use an explicit path to a profile file
fathom run --profile ./my-custom-profile.toml "Research topic"
```

### Example: User-defined profile

```toml
# ~/.fathom/profiles/security-audit.toml
name = "security-audit"
description = "Security audit: deep analysis, code review, dependency scanning"

prompt = """
## Persona: security auditor
You are a security researcher. Priority: find vulnerabilities and misconfigurations.
- For every finding: describe the issue, impact, and remediation.
- Use code analysis tools extensively.
- Cross-reference with CVE databases and OWASP guidelines.
- Never push changes or modify production systems.
"""

model = "deepseek-reasoner"
fast_model = "deepseek-v4-flash"
temperature = 0.3
max_depth = 3
max_agents = 8
replan_rounds = 2

deny_tools = ["save_contacts", "git_push", "shell"]
```

### Profile Application

Profiles are applied via `Profile::apply()` which overlays the profile's fields onto the loaded `AppConfig` in-place. The system prompt from the profile is injected into every agent's context at the start of each turn. User-defined files override built-in presets with the same name.

---

## CLI Config Management

Fathom provides a `config` subcommand for inspecting and modifying the configuration file from the command line.

```bash
# Show the current configuration (dumps full TOML)
fathom config show

# Set a single value by dotted key path
fathom config set llm.api_key "sk-new-key"
fathom config set agent.max_depth 3
fathom config set search.backend smart
fathom config set memory.enabled false
fathom config set context.context_window_profile max
```

The `config set` command parses the value as bool, integer, float, or string (in that order). The updated document is validated against the full `AppConfig` struct before being written, so unknown keys or values with the wrong type are rejected without touching the file.

### Environment Variable Overrides

```bash
# Override the config path for a one-off run
PR_CONFIG=./scratch.toml fathom run "analyze competitor landscape"

# Override the memory database path
PR_MEMORY_DB=./scratch-memory.db fathom run "find contacts at Acme"

# Both together
PR_CONFIG=./test-config.toml PR_MEMORY_DB=./test-memory.db fathom run "test query"
```

---

## Backward Compatibility

All new sections use `#[serde(default)]` on every field. Configs from older versions (containing only `[llm]`, `[agent]`, `[search]`) load correctly — new fields get the Rust-level default values. This means you can safely upgrade Fathom without touching your config file.

---

## Quick Reference: Minimal Viable Config

The absolute minimum config to get running:

```toml
[llm]
api_key = "sk-your-key"
```

Everything else takes defaults. For production use, you'll typically want to configure search backends, output directory, and possibly contacts and memory:

```toml
[llm]
api_key = "sk-your-key"

[search]
backend = "hybrid"

[search.linkup]
api_key = "lnk_..."

[output]
dir = "./research-output"

[contacts]
db_path = "./contacts.db"
```

---

## Quick Reference: All Defaults

```toml
[llm]
provider = "deepseek"
base_url = "https://api.deepseek.com"
api_key = ""
model = "deepseek-chat"
fast_model = ""
max_tokens = 8192
temperature = 0.7

[agent]
max_depth = 2
max_agents = 20
max_iterations = 50
timeout_seconds = 600
use_multiprocess = false
max_concurrent_children = 4
stall_warn_seconds = 450
stall_kill_seconds = 1200
session_token_limit = 0
replan_rounds = 1
approval_tools = ["save_contacts", "git_push"]
approval_fallback = "allow"
approval_timeout_seconds = 300
deny_tools = {}
role_models = {}

[search]
backend = "hybrid"
linkup = null
exa = null
tavily = null
serper = null
brave = null
parallel = null

[context]
context_window = 128000
context_window_profile = "low"
compact_threshold = 0.50
tool_output_max_bytes = 50000
tool_output_max_lines = 2000
turn_budget_bytes = 200000

[output]
dir = "./research-output"

[export]
format = "html"

[notifications]
webhook_url = ""
email_to = ""
email_from = ""
smtp_host = ""
smtp_port = 587
smtp_username = ""
smtp_password = ""
telegram_bot_token = ""
telegram_chat_id = ""

[contacts]
db_path = "./contacts.db"
pg_url = ""

[crm]
provider = ""
domain = ""
api_key = ""

[memory]
enabled = true
db_path = ""
embeddings = "auto"
embedding_base_url = ""
embedding_api_key = ""
embedding_model = "text-embedding-3-small"
semantic_weight = 0.7
top_k = 5
min_score = 0.25
temporal_decay = 0.01
auto_digest = true
llm_classify = true
rerank = false
gc_ttl_days = 30
gc_compact_above = 200
gc_confidence_decay_rate = 0.02
gc_confidence_threshold = 0.15
gc_auto = false

[[mcp.servers]]
# (none by default)

[[hooks]]
# (none by default)
```

---

## `Environment Variables`

Fathom recognizes the following environment variables:

|Variable|Default|Description|
|---|---|---|
|`FATHOM_GOVERNANCE_ENABLED`|`false`|Enable the policy engine|
|`FATHOM_GOVERNANCE_POLICY`|`""`|Path to policy file (allow/deny rules)|
|`FATHOM_CREDENTIAL_KEY`|`""`|AES-256-GCM encryption key for the credentials vault (32 bytes, hex-encoded)|
|`FATHOM_COMPUTER_SERVICE_URL`|`"http://localhost:3000"`|URL of the Playwright computer service|
|`COMPUTER_SERVICE_URL`|`"http://localhost:3000"`|Alias for FATHOM_COMPUTER_SERVICE_URL|
|`COMPUTER_TOKEN`|`""`|Authentication token for the computer service|
|`COMPUTER_IMAGE`|`""`|Docker image for computer containers|
|`COMPUTER_NETWORK`|`""`|Docker network for computer containers|
|`COMPUTER_BASE_PORT`|`"3000"`|Base port for computer service port mapping|
|`COMPUTER_ALLOW_PRIVATE_HOSTS`|`"false"`|Allow the computer service to access private hosts (development only)|
|`FATHOM_RATE_LIMIT`|`"120"`|Requests per minute per client for HTTP API|
|`FATHOM_API_KEYS`|`""`|Comma-separated list of API keys for HTTP API authentication|
```