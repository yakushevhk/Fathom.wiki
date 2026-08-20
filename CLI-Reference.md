# CLI Reference

The `fathom` binary is a single, self-contained Rust executable. All commands, subcommands, flags, and environment variables are documented here.

```
fathom <COMMAND> [OPTIONS] [ARGUMENTS]
```

## Global Behaviour

- **Logging** goes to stderr, never stdout. This keeps `mcp-serve` JSON-RPC and structured output clean.
- **Log level** is controlled by the `RUST_LOG` environment variable (default: `info`).
- **Config** is loaded from `~/.fathom/config.toml` by default. Override with `PR_CONFIG`.
- **Exit codes**: `0` on success, non-zero on error.

---

## Top-Level Commands

| Command | Description |
|---------|-------------|
| `run` | Headless research investigation (full pipeline: plan, gather, verify, persist, deliver) |
| `tui` | Interactive terminal UI with live agent tree, streaming output, and session replay |
| `serve` | HTTP API server (Axum) with REST endpoints, SSE streaming, and dashboard |
| `mcp-serve` | Expose all 63 tools (57 built-in + 6 computer) over stdio MCP (Model Context Protocol) |
| `memory` | Long-term semantic memory operations (search, list, stats, distill, GC) |
| `sessions` | Browse past session history stored in `.research.db` databases |
| `resume` | Resume an interrupted session by re-running its unfinished sub-tasks |
| `contacts` | Contact database operations (list, export, dedup, push to CRM) |
| `jobs` | Durable background jobs with self-healing retries |
| `profiles` | Manage personas/profiles (list, show, create) |
| `config` | View and set configuration values |
| `bench` | Benchmark the tool-execution layer (no LLM, no network) |
| `stats` | Show tool-call statistics for a recorded session |
| `worker` | Internal worker mode (spawned by coordinator for multi-process isolation) |
| `job-run` | Internal runner for a background job (spawned detached by `jobs submit`) |

---

## `run` — Headless Investigation

The primary mode. Launches a coordinator agent that decomposes the query into sub-tasks, fans out parallel sub-agents, runs Goal Mode, and produces a structured report.

```bash
fathom run [<QUERY>] [OPTIONS]
```

### Arguments

| Argument | Description |
|----------|-------------|
| `<QUERY>` | Research query (positional). Optional when `--task-file` is given. |

### Options

| Option | Description |
|--------|-------------|
| `-o, --output <DIR>` | Directory for results. Overrides `[output] dir` in config. |
| `--profile <NAME>` | Persona/profile to apply. Built-in: `hunter`, `analyst`, `validator`. Also accepts a filename in `~/.fathom/profiles/` or a path to a `.toml` file. |
| `--repeat <SECS>` | Watch mode: re-run the query every N seconds until interrupted. Compares contacts across runs, prints diffs, and sends alerts via notifications. |
| `--task-file <PATH>` | Read the task from a file instead of the positional argument. Useful for long instructions with quotes/newlines. The file content wins over `query` when both are given. |

### Examples

```bash
# Simple investigation
fathom run "What are quantum computers?"

# With output directory
fathom run "Compare Rust and Go" --output ./research/

# OSINT / Lead generation
fathom run \
  "Find contacts of CEOs of IT companies in Moscow. Extract emails and phone numbers." \
  --output ./leads/

# Long task from a file
fathom run --task-file ./tasks/competitor-analysis.txt

# With a persona profile
fathom run --profile analyst "Analyze Q3 market trends for electric vehicles"

# Watch mode — re-run every 6 hours
fathom run "Acme team" --repeat 21600
```

### What Happens

1. **Plan** — coordinator decomposes the request into 2–5 subtasks.
2. **Persist** — planned subtasks saved to the session database.
3. **Gather** — sub-agents run in parallel, using 63 tools across 7 search backends.
4. **Goal Mode** — LLM judge reviews findings against the goal; gap-filling rounds run if needed (up to `replan_rounds`).
5. **Synthesize** — coordinator writes the final report.
6. **Export** — PDF/HTML/JSON/DOCX via configured `[export] format`.
7. **Notify** — completion/failure notifications via webhook, email, or Telegram.
8. **CRM Sync** — new contacts pushed to amoCRM, Bitrix24, or HubSpot if configured.

### Output Structure

```
output/
├── index.md              # Table of contents + metadata
├── summary.md            # Final synthesis
├── sources.md            # List of sources
├── findings/             # Findings per subtask
│   ├── finding-1.md
│   ├── finding-2.md
│   └── finding-3.md
├── report.html           # Export (if configured)
├── contacts.csv          # Contacts exported from this run (if any)
└── .research.db          # Session SQLite database
```

### Watch Mode (`--repeat`)

When `--repeat` is set, the run loops forever:

1. Execute the research query.
2. Diff the contact store against the previous iteration's known keys.
3. Print any new contacts (emails, phones, personas) and send alerts via `[notifications]` channels (event: `watch.new_contacts`).
4. Sleep for `SECS - elapsed` seconds (minimum 5s sleep).
5. Repeat.

The loop maintains a set of known contact identity keys between runs, so only genuinely new contacts trigger alerts.

---

## `tui` — Interactive Terminal UI

A ratatui-based terminal interface showing live agent progress, streaming LLM output, tool calls, and an event log.

```bash
fathom tui [<QUERY>] [OPTIONS]
```

### Arguments

| Argument | Description |
|----------|-------------|
| `[QUERY]` | Optional initial query. If omitted, type one after the TUI starts. |

### Options

| Option | Description |
|--------|-------------|
| `--profile <NAME>` | Persona/profile for sessions started from the TUI. |
| `--replay <SESSION-ID>` | View a saved session (without a live run). Session ID prefix match is accepted. |

### TUI Layout

```
┌───────────────────────────────────────────────────┐
│ Fathom | Session: xxx | 2:34 │ ███░ 67% │
├────────────────┬──────────────────────────────────┤
│ Agents         │ Output / Thinking                 │
│ ○ coordinator  │ # Research Summary                │
│   ◐ researcher │ Text streams here...              │
│   ◐ researcher │                                   │
│   ✓ analyst    │ [thinking] dim cyan panel         │
├────────────────┼──────────────────────────────────┤
│ Tools          │ Event Log                        │
│ → web_search   │ • Agent spawned                  │
│ ✓ web_fetch    │ → web_search (2.1s)              │
├────────────────┴──────────────────────────────────┤
│ > Enter a query...                                │
└───────────────────────────────────────────────────┘
```

### Keybindings

| Key | Action |
|-----|--------|
| `i` | Enter input mode |
| `Enter` | Send the request |
| `Shift+Enter` | New line in input |
| `Esc` | Exit input mode |
| `Tab` | Switch panels |
| `↑` / `↓` | Input history / scroll (Agents panel — tree cursor) |
| `←` / `→` | Collapse / expand agent sub-tree (Agents panel) |
| `t` | Toggle thinking panel |
| `y` / `n` | Approve / reject a pending side-effect tool |
| `c` | Clear output |
| `?` | Key help |
| `q` | Quit |

### Features

- **Token sparkline** — real-time chart in the header showing token consumption per agent.
- **Streaming mode** — LLM responses stream in real time via `AgentEvent::LlmStreamChunk`. Falls back to non-streaming if the provider doesn't support SSE.
- **Approval flow** — side-effect tools (configured in `[agent] approval_tools`) pause the TUI and prompt `y/n`. Falls back to `approval_fallback` after `approval_timeout_seconds`.
- **Question tool** — agents can ask the operator questions. The TUI surfaces a `PendingQuestion` with a reply channel.
- **Memory panel** — shows recent facts, scope, and status (refreshes every 2s).
- **Jobs panel** — lists background jobs with status, attempt count, and age (refreshes every 2s).
- **Replay mode** — `--replay <SESSION-ID>` loads a saved session; the agent tree with final statuses and findings appears in the log. Title is marked `[REPLAY]`.

### Examples

```bash
# Start TUI without a query
fathom tui

# Start TUI with an initial query
fathom tui "Research the AI agent market"

# Start TUI with a profile
fathom tui --profile hunter

# Replay a past session
fathom tui --replay abc123
```

---

## `serve` — HTTP API Server

Launches an Axum HTTP server for programmatic control of research sessions.

```bash
fathom serve [OPTIONS]
```

### Options

| Option | Default | Description |
|--------|---------|-------------|
| `--port <PORT>` | `8080` | Port to bind. |
| `--host <HOST>` | `127.0.0.1` | Bind address. A non-loopback address requires `FATHOM_API_KEYS` to be set; otherwise startup is rejected. |

### API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/sessions` | Create a research session |
| `GET` | `/api/v1/sessions` | List all sessions |
| `GET` | `/api/v1/sessions/:id` | Get session status |
| `GET` | `/api/v1/sessions/:id/results` | Get session results |
| `DELETE` | `/api/v1/sessions/:id` | Cancel a running session |
| `POST` | `/api/v1/sessions/:id/steer` | Inject a mid-run instruction |
| `POST` | `/api/v1/sessions/:id/answer` | Answer a pending `question` tool |
| `POST` | `/api/v1/sessions/:id/approve` | Allow/deny a pending side-effect tool |
| `GET` | `/api/v1/sessions/:id/events` | SSE stream filtered to a session |
| `GET` | `/api/v1/agents` | List all agents |
| `GET` | `/api/v1/agents/:id` | Get agent status |
| `GET` | `/api/v1/events` | SSE stream of all agent events globally |
| `POST` | `/api/v1/jobs` | Submit a durable background job |
| `GET` | `/api/v1/jobs` | List all jobs |
| `GET` | `/api/v1/jobs/:id` | Get job status |
| `GET` | `/api/v1/jobs/:id/log` | Tail the job log |
| `DELETE` | `/api/v1/jobs/:id` | Cancel an active job |
| `POST` | `/api/v1/jobs/:id/rerun` | Re-run a finished/stale job |
| `GET` | `/health` | Health check |
| `GET` | `/metrics` | Prometheus metrics |
| `GET` | `/dashboard` | Embedded live dashboard (single HTML file) |

### Authentication

- When `FATHOM_API_KEYS` is set (comma-separated list), all `/api/v1/*` requests require an `X-API-Key` header.
- Public endpoints (`/health`, `/metrics`, `/dashboard`) are not protected.
- Binding to a non-loopback address **requires** `FATHOM_API_KEYS`.

### Rate Limiting

- Default: 120 requests per minute per client.
- Override with `FATHOM_RATE_LIMIT` environment variable.
- Sliding-window per client identity (authenticated principal or IP).
- Public endpoints are exempt.

### Example

```bash
fathom serve --port 8080 &

# Create a session
curl -X POST http://localhost:8080/api/v1/sessions \
  -H "Content-Type: application/json" \
  -d '{"query": "Research the AI agent market"}'

# Check status
curl http://localhost:8080/api/v1/sessions/<SESSION_ID>

# Fetch results
curl http://localhost:8080/api/v1/sessions/<SESSION_ID>/results
```

---

## `mcp-serve` — MCP Server

Exposes all 63 agent tools (57 built-in + 6 computer) over stdio using the Model Context Protocol (MCP).

```bash
fathom mcp-serve
```

### Configuration

Add to the MCP client's config (e.g. Claude Desktop, ZCode, Cursor):

```json
{
  "command": "fathom",
  "args": ["mcp-serve"]
}
```

### Behaviour

- Uses the shared `ToolRegistry` with all built-in tools registered.
- External MCP servers configured in `[mcp.servers]` are **not** re-exported (to avoid loops).
- All logging goes to stderr; stdout is owned by the JSON-RPC protocol.
- No arguments or flags — the server starts immediately.

---

## `memory` — Long-Term Semantic Memory

Manage the semantic knowledge base without running the agent. The memory subsystem stores facts with scopes (`agent`, `user`, `run`), versioning (active/superseded/archived), hybrid search (vector + BM25), and automatic embedding.

```bash
fathom memory <SUBCOMMAND> [OPTIONS]
```

### Subcommands

| Subcommand | Description |
|------------|-------------|
| `search` | Hybrid (semantic + keyword) search over stored facts |
| `list` | List stored memories (newest first) |
| `get` | Show one memory by ID, optionally resolving its version chain |
| `stats` | Store statistics: counts by scope/status, entities, database size |
| `rebuild` | Re-embed all memories with the current embedding model |
| `distill` | Distill run-scoped session facts into durable agent knowledge |
| `gc` | Garbage-collect: archive expired & stale run facts, compact oversized scope groups |
| `nuke` | Permanently delete memories (requires `--yes`) |

### `memory search`

```bash
fathom memory search <QUERY> [OPTIONS]

Arguments:
  <QUERY>  Search query

Options:
  --top-k <N>     Number of results (default: 10)
  --scope <S>     Scope filter: agent | user | run | all | persistent (default: persistent)
```

Scope `persistent` = `agent` + `user` (excludes `run`). Scope `all` = no filter.

### `memory list`

```bash
fathom memory list [OPTIONS]

Options:
  --scope <S>      Scope filter: agent | user | run | all | persistent (default: persistent)
  --status <S>     Status filter: active | superseded | archived | all (default: active)
  -n, --limit <N>  Maximum records (default: 20)
```

### `memory get`

```bash
fathom memory get <ID> [OPTIONS]

Arguments:
  <ID>  Memory record ID

Options:
  --follow <M>  Version chain: active | latest | full_history (default: latest)
```

### `memory stats`

```bash
fathom memory stats
```

Outputs: total facts, facts by scope, facts by status, entity graph size, database file size, embedding model info.

### `memory rebuild`

```bash
fathom memory rebuild
```

Re-embeds all stored facts using the current `[memory] embedding_model`. Useful after changing the embedding model or backend.

### `memory distill`

```bash
fathom memory distill [OPTIONS]

Options:
  --session <KEY>  Only this session's run facts (scope_key); default: all
  --dry-run        Show the plan without writing anything
```

Takes run-scoped facts from session databases and distills them into durable agent/user knowledge in the memory store.

### `memory gc`

```bash
fathom memory gc [OPTIONS]

Options:
  --ttl-days <N>  Override [memory].gc_ttl_days for this pass
  --dry-run       Show the plan without writing anything
```

Archives expired facts (past TTL), compacts oversized scope groups, and merges duplicate entity records. Nothing is deleted — only archived.

### `memory nuke`

```bash
fathom memory nuke [OPTIONS]

Options:
  --scope <S>  Restrict to scope: agent | user | run | all (default: run)
  --yes        Actually perform the deletion (required)
```

Permanently deletes memories. The `--yes` flag is required for safety.

### Examples

```bash
# Hybrid search
fathom memory search "Acme CEO email" --top-k 10

# List active memories
fathom memory list --scope user --status active -n 20

# Show a single memory with full version history
fathom memory get abc123 --follow full_history

# Show statistics
fathom memory stats

# Rebuild embeddings after changing the model
fathom memory rebuild

# Distill session facts
fathom memory distill --dry-run

# Garbage-collect with custom TTL
fathom memory gc --ttl-days 60 --dry-run

# Nuke all run-scoped memories
fathom memory nuke --scope run --yes
```

---

## `sessions` — Browse Session History

Browse past sessions stored in the session database (`.research.db`).

```bash
fathom sessions [OPTIONS] <SUBCOMMAND>
```

### Options

| Option | Description |
|--------|-------------|
| `-o, --output <DIR>` | Session database directory (contains `.research.db`). Defaults to the configured output dir. |

### Subcommands

| Subcommand | Description |
|------------|-------------|
| `list` | List recent sessions (newest first) |
| `show` | Show one session in detail (agents + findings) |

### `sessions list`

```bash
fathom sessions list [OPTIONS]

Options:
  -n, --limit <N>    Maximum sessions (default: 20)
  -s, --search <S>   Filter sessions whose query contains this substring
```

### `sessions show`

```bash
fathom sessions show <ID>

Arguments:
  <ID>  Session ID (or unique prefix)
```

### Examples

```bash
# List recent sessions
fathom sessions list -n 10

# Search sessions by query text
fathom sessions list --search "quantum"

# Show a specific session
fathom sessions show abc123
```

---

## `resume` — Resume Interrupted Session

Resume an interrupted session by re-running its unfinished sub-tasks. The session's `.research.db` is examined for tasks that were planned but not completed.

```bash
fathom resume [OPTIONS]
```

### Options

| Option | Description |
|--------|-------------|
| `-o, --output <DIR>` | Output directory of the session (contains `.research.db`). Defaults to the configured output dir. |
| `-s, --session-id <ID>` | Session ID to resume. Defaults to the most recent interrupted one. |

### Example

```bash
fathom resume --session-id abc123
```

---

## `contacts` — Contact Database Operations

Manage the contact database (OSINT / lead generation). Supports SQLite locally and PostgreSQL in production.

```bash
fathom contacts <SUBCOMMAND> [OPTIONS]
```

### Subcommands

| Subcommand | Description |
|------------|-------------|
| `list` | List stored contacts |
| `export` | Export contacts to a file |
| `dedup` | Find duplicate contacts (same normalized email or phone) |
| `push-crm` | Push all stored contacts to the configured CRM |

### `contacts list`

```bash
fathom contacts list [OPTIONS]

Options:
  --limit <N>  Maximum contacts (default: 50)
```

### `contacts export`

```bash
fathom contacts export [OPTIONS]

Options:
  --format <F>     Export format: csv | vcf | json | xlsx (default: csv)
  -o, --output <D> Output directory (default: configured output dir)
```

### `contacts dedup`

```bash
fathom contacts dedup [OPTIONS]

Options:
  --merge  Actually merge duplicates (default: dry run, list groups only)
```

Without `--merge`, this is a dry run that lists duplicate groups. With `--merge`, each group is folded into its most complete row.

### `contacts push-crm`

```bash
fathom contacts push-crm
```

Pushes all stored contacts to the configured CRM (`[crm] provider`: `amocrm`, `bitrix24`, or `hubspot`). Contacts are mapped to the target CRM's schema and created as leads or contacts.

### Examples

```bash
# List contacts
fathom contacts list --limit 100

# Export to CSV
fathom contacts export --format csv --output ./exports/

# Dry-run dedup
fathom contacts dedup

# Merge duplicates
fathom contacts dedup --merge

# Push to CRM
fathom contacts push-crm
```

---

## `jobs` — Durable Background Jobs

Submit, monitor, and manage asynchronous research operations. Jobs are SQLite-backed, survive restarts, and retry with exponential backoff.

```bash
fathom jobs <SUBCOMMAND> [OPTIONS]
```

### Subcommands

| Subcommand | Description |
|------------|-------------|
| `submit` | Submit a task to run in the background |
| `list` | List all jobs |
| `status` | Show detailed status of one job |
| `logs` | Show the job's log (stdout+stderr of all attempts) |
| `cancel` | Cancel a queued or running job |
| `rerun` | Re-run a failed/cancelled/completed (or stale) job from scratch |

### `jobs submit`

```bash
fathom jobs submit <TASK> [OPTIONS]

Arguments:
  <TASK>  The task to run

Options:
  --attempts <N>  Max attempts before giving up (default: 3)
```

On failure, the job retries with a **self-healing task** augmented with the previous error. From the second attempt onward, the agent receives the original task plus the previous failure message, allowing it to diagnose and fix its own mistake.

### `jobs list`

```bash
fathom jobs list
```

Outputs a table of all jobs with ID, status, attempts, and age.

### `jobs status`

```bash
fathom jobs status <ID> [OPTIONS]

Arguments:
  <ID>  Job ID (or unique prefix)

Options:
  --watch <SECS>  Keep refreshing every N seconds until the job reaches a terminal state
```

### `jobs logs`

```bash
fathom jobs logs <ID> [OPTIONS]

Arguments:
  <ID>  Job ID (or unique prefix)

Options:
  -n, --lines <N>  Number of trailing lines (default: 50)
```

### `jobs cancel`

```bash
fathom jobs cancel <ID>

Arguments:
  <ID>  Job ID (or unique prefix)
```

### `jobs rerun`

```bash
fathom jobs rerun <ID>

Arguments:
  <ID>  Job ID (or unique prefix)
```

Resets attempt counters and error, then spawns a fresh detached runner. Works on failed, cancelled, completed, or stale (marked running but process is gone) jobs.

### Examples

```bash
# Submit a background job
fathom jobs submit "Analyze the AI agent market" --attempts 5

# List all jobs
fathom jobs list

# Check status with live refresh
fathom jobs status abc123 --watch 5

# Read the last 200 lines of the job log
fathom jobs logs abc123 -n 200

# Cancel a running job
fathom jobs cancel abc123

# Re-run a failed job
fathom jobs rerun abc123
```

### Job Lifecycle

```
queued → running → completed / failed / cancelled
```

Each job tracks:
- Full lifecycle with timestamps
- Attempt count and max attempts
- Per-attempt error messages
- Full stdout+stderr log per job directory
- Retry-task augmentation (carries previous error into next attempt)

---

## `profiles` — Manage Personas/Profiles

Personas are TOML presets that tune the agent fleet for different task categories. They live in `~/.fathom/profiles/<name>.toml`.

```bash
fathom profiles <SUBCOMMAND> [OPTIONS]
```

### Subcommands

| Subcommand | Description |
|------------|-------------|
| `list` | List available profiles (user files + built-ins) |
| `show` | Show one profile's definition |
| `new` | Create a template profile file in `~/.fathom/profiles/` |

### Built-in Profiles

| Profile | Purpose |
|---------|---------|
| `hunter` | OSINT / lead generation — aggressive tool usage, broad search |
| `analyst` | Deep analysis — higher depth, slower but more thorough |
| `validator` | Fact-checking — conservative, verifies claims |

### Profile Schema (TOML)

Each profile is a `.toml` file that can define:

```toml
system_prompt = """
You are a lead generation expert. Focus on extracting emails, phones, and social profiles.
"""

# Model overrides
model = "deepseek-reasoner"
fast_model = "deepseek-v4-flash"

# Agent parameters
temperature = 0.3
max_depth = 3
max_agents = 15
replan_rounds = 2
timeout_seconds = 900

# Tool deny-lists by role
[deny_tools]
analyst = ["save_contacts", "git_push"]
```

### Examples

```bash
# List available profiles
fathom profiles list

# Show the hunter profile definition
fathom profiles show hunter

# Create a new profile template
fathom profiles new security-audit
```

---

## `config` — Configuration Management

View and set configuration values.

```bash
fathom config <SUBCOMMAND>
```

### Subcommands

| Subcommand | Description |
|------------|-------------|
| `show` | Print the current effective configuration |
| `set` | Set a configuration value by dotted key path |

### `config show`

```bash
fathom config show
```

Outputs the full merged configuration (defaults + file overrides) as TOML.

### `config set`

```bash
fathom config set <KEY> <VALUE>

Arguments:
  <KEY>    Dotted key path, e.g. llm.api_key, agent.max_depth, search.backend
  <VALUE>  Value to set (parsed as bool / integer / float / string)
```

The value is parsed as bool → integer → float → string (in that order). The updated document is validated against the config schema before being written — unknown keys or wrong types are rejected.

### Examples

```bash
# View current config
fathom config show

# Set the LLM API key
fathom config set llm.api_key "sk-your-key"

# Set agent max depth
fathom config set agent.max_depth 3

# Set search backend
fathom config set search.backend smart
```

---

## `bench` — Benchmark Tool-Execution Layer

Measures the tool-execution layer without any LLM or network involvement: dispatch overhead, parallel vs sequential batches, CPU-bound parsing throughput, and argument serde cost.

```bash
fathom bench [OPTIONS]
```

### Options

| Option | Default | Description |
|--------|---------|-------------|
| `-s, --scenario <S>` | `all` | Benchmark scenario: `all` \| `dispatch` \| `parallel-io` \| `parallel-cpu` \| `mixed` \| `parse-scale` \| `extract-json` \| `feed-parse` \| `code-map` |
| `-n, --n <N>` | `16` | Number of parallel-safe calls / data files in batch scenarios |
| `--save <PATH>` | — | Also write the markdown report to this file |

### Scenarios

| Scenario | Measures |
|----------|----------|
| `dispatch` | Tool dispatch overhead (~0.75 µs per call) |
| `parallel-io` | I/O batch speedup via tokio tasks |
| `parallel-cpu` | CPU-bound batch speedup via tokio tasks |
| `mixed` | Combined I/O + CPU batch |
| `parse-scale` | Feed parsing throughput |
| `extract-json` | JSON extraction throughput |
| `feed-parse` | RSS/Atom feed parsing |
| `code-map` | AST-based code analysis (`code_symbols`, `repo_map`) |
| `all` | Run all scenarios (default) |

### Example

```bash
# Run all benchmarks
fathom bench

# Run a specific scenario with custom batch size
fathom bench --scenario dispatch --n 100

# Run and save the report
fathom bench --scenario all --save ./bench-results.md
```

---

## `stats` — Session Statistics

Analyze a recorded session database (`.research.db`) from real runs: per-tool durations, success rates, peak concurrency, and batching profile.

```bash
fathom stats [OPTIONS]
```

### Options

| Option | Description |
|--------|-------------|
| `-o, --output <DIR>` | Session output directory (contains `.research.db`). Defaults to the configured output dir. |

### Example

```bash
fathom stats
fathom stats --output ./my-research/
```

---

## `worker` — Internal Worker Mode

Spawned by the coordinator when `use_multiprocess = true` in config. Runs an isolated agent process with IPC over a Unix socket.

```bash
fathom worker [OPTIONS]
```

### Options

| Option | Default | Description |
|--------|---------|-------------|
| `--session-id <ID>` | (required) | Session ID |
| `--agent-id <ID>` | (required) | Agent ID |
| `--task <TASK>` | (required) | Task description |
| `--socket <PATH>` | (required) | Socket path for IPC |
| `--role <ROLE>` | `researcher` | Agent role |

This command is **internal** — it is not intended for direct user invocation. It is used when `[agent] use_multiprocess = true` to isolate agents in separate OS processes.

---

## `job-run` — Internal Job Runner

Spawned detached by `fathom jobs submit`. Loops over attempts until the task succeeds, attempts are exhausted, or the job is cancelled.

```bash
fathom job-run <ID>

Arguments:
  <ID>  Job ID
```

This command is **hidden** (`#[command(hide = true)]`) — it is invoked internally by the job system and not listed in the top-level help.

---

## `--profile` — Shared Profile Flag

The `--profile` flag is available on both `run` and `tui` commands. It loads a persona/profile that can override:

| Setting | Description |
|---------|-------------|
| `system_prompt` | System prompt block injected into every agent |
| `model` | Override `[llm] model` |
| `fast_model` | Override `[llm] fast_model` |
| `temperature` | Override `[llm] temperature` |
| `max_depth` | Override `[agent] max_depth` |
| `max_agents` | Override `[agent] max_agents` |
| `replan_rounds` | Override `[agent] replan_rounds` |
| `timeout_seconds` | Override `[agent] timeout_seconds` |
| `deny_tools` | Tool deny-lists by role |

Profiles are loaded from (in priority order):
1. A path to a `.toml` file (if `--profile` value contains `/` or ends with `.toml`)
2. `~/.fathom/profiles/<NAME>.toml` (user-created files)
3. Built-in presets (`hunter`, `analyst`, `validator`)

---

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PARALLEL_LLM_API_KEY` | LLM API key (overrides `[llm] api_key`) | — |
| `PARALLEL_CDP_ENDPOINT` | Chrome DevTools Protocol endpoint | `http://localhost:9222` |
| `PARALLEL_VISION_API_BASE` | Vision model API base URL | `https://router.y7.hk/v1` |
| `PARALLEL_VISION_API_KEY` | Vision API key | — |
| `PARALLEL_VISION_MODEL` | Vision model name | `qwen-vl-max` |
| `FATHOM_API_KEYS` | API keys for HTTP API (comma-separated) | — (open access) |
| `FATHOM_RATE_LIMIT` | Per-client rate limit (requests per minute) | `120` |
| `RUST_LOG` | Logging level (`trace`, `debug`, `info`, `warn`, `error`) | `info` |
| `PR_CONFIG` | Config file path | `~/.fathom/config.toml` |
| `PR_MEMORY_DB` | Memory database path | `~/.fathom/memory.db` |
| `PR_OUTPUT_DIR` | Research output directory | `./research-output` |
| `PR_JOBS_DB` | Jobs database path | `~/.fathom/jobs.db` |
| `PR_JOBS_DIR` | Root directory for per-job workspaces | `~/.fathom/jobs` |

### Usage Notes

- **`PARALLEL_LLM_API_KEY`** — overrides the `api_key` in `[llm]` config section. Useful in containerized environments.
- **`FATHOM_API_KEYS`** — required when binding the HTTP server to a non-loopback address. Multiple keys can be comma-separated.
- **`FATHOM_RATE_LIMIT`** — sliding-window request limit per client. Affects HTTP API only.
- **`PR_CONFIG`** — absolute or relative path. When set, the default `~/.fathom/config.toml` is ignored entirely.
- **`PR_MEMORY_DB`** — when set, the `[memory] db_path` config field is ignored.
- **`PR_OUTPUT_DIR`** — overrides `[output] dir` at runtime.
- **`PR_JOBS_DB` / `PR_JOBS_DIR`** — control where the jobs system stores its database and per-job workspaces.

### Example Usage

```bash
# Override config and memory for a one-off run
PR_CONFIG=./scratch.toml PR_MEMORY_DB=./scratch-memory.db fathom run "climate tech startups"

# Secure HTTP API server
FATHOM_API_KEYS=key1,key2 fathom serve --host 0.0.0.0 --port 8080

# Debug logging
RUST_LOG=debug fathom run "analyze market"

# Override output directory
PR_OUTPUT_DIR=/tmp/research fathom run "quantum computing"

# Custom jobs storage
PR_JOBS_DB=/data/jobs.db PR_JOBS_DIR=/data/jobs fathom jobs submit "long analysis"
```

---

## Logging

All logging goes to stderr. This is critical for `mcp-serve` (which owns stdout for the JSON-RPC protocol) and for keeping structured output clean.

```bash
# Default level (info)
fathom run "query"

# Debug level
RUST_LOG=debug fathom run "query"

# Errors only
RUST_LOG=error fathom run "query"

# Module-specific
RUST_LOG=pr_agent=debug,pr_tools=warn fathom run "query"
```

The log format includes target module names but not timestamps (compact for terminal use). The `EnvFilter` is resolved from the `RUST_LOG` environment variable, falling back to `info`.

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | General error (invalid args, config error, runtime failure) |
| `2` | CLI parsing error (invalid flag, missing argument) |

---

## Global Config Paths

| Path | Purpose |
|------|---------|
| `~/.fathom/config.toml` | Main configuration file |
| `~/.fathom/profiles/` | User-defined persona profiles |
| `~/.fathom/memory.db` | Long-term semantic memory database |
| `~/.fathom/jobs.db` | Background jobs database |
| `~/.fathom/jobs/` | Per-job workspace directories |
| `./research-output/` | Default output directory (configurable) |

All paths are overridable via environment variables or config file sections.