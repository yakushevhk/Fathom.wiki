# Getting Started with Fathom

> **Fathom** — universal autonomous AI worker. Research, outreach, code, computer use — any task, autonomously.  
> Written in Rust. One binary, 63 tools (57 built-in + 6 computer), 7 search backends, hierarchical sub-agents.

---

## Table of Contents

- [System Requirements](#system-requirements)
- [Building from Source](#building-from-source)
- [Configuration](#configuration)
  - [Minimum config (LLM provider)](#minimum-config-llm-provider)
  - [Full config example](#full-config-example)
  - [Config path override](#config-path-override)
  - [CLI config management](#cli-config-management)
- [Setting Up Search Backend API Keys](#setting-up-search-backend-api-keys)
- [Computer Service and Governance](#computer-service-and-governance)
- [LLM Provider Configuration](#llm-provider-configuration)
  - [Multi-model routing](#multi-model-routing)
  - [Environment variables](#environment-variables)
- [Contacts Database Initialization](#contacts-database-initialization)
- [First Research Query](#first-research-query)
  - [Output structure](#output-structure)
  - [Logging](#logging)
- [Launching the TUI](#launching-the-tui)
  - [TUI layout](#tui-layout)
  - [Keyboard shortcuts](#keyboard-shortcuts)
- [HTTP API Server](#http-api-server)
  - [API authentication](#api-authentication)
  - [Example API workflow](#example-api-workflow)
- [Docker Deployment](#docker-deployment)
  - [Building the image](#building-the-image)
  - [Running the container](#running-the-container)
  - [Docker Compose](#docker-compose)
- [Next Steps](#next-steps)

---

## System Requirements

| Requirement | Details |
|---|---|
| **Rust toolchain** | 1.75+ (edition 2021). Built and tested on 1.97+. |
| **Operating system** | macOS (ARM/Intel) or Linux (x86_64, aarch64). Windows via WSL. |
| **Disk space** | ~2 GB for the Rust toolchain + build artifacts. Release binary is ~25 MB. |
| **Memory** | 4 GB minimum, 8 GB+ recommended for multi-agent sessions. |
| **Optional dependencies** | `pandoc` — PDF/DOCX export. `ripgrep` — `grep` tool. `python3` / `node` — REPL tools. `Chrome` — browser automation (CDP). |

---

## Building from Source

```bash
# Clone the repository
git clone <repo-url> fathom
cd fathom

# Debug build (fast compilation, unoptimized binary)
cargo build

# Release build (LTO + symbol stripping, ~25 MB binary)
cargo build --release

# Verify the binary
./target/release/fathom --help
```

The workspace consists of 12 crates plus the root binary:

| Crate | Purpose |
|---|---|
| `pr-core` | Types, config, memory, skills, export, CRM — foundational shared infrastructure |
| `pr-llm` | LLM provider abstraction — chat completions, streaming, embeddings |
| `pr-agent` | Hierarchical agent runtime — coordinator, researcher, analyst, verifier, writer |
| `pr-tools` | 57 built-in tool registry with typed schemas |
| `pr-mcp` | Model Context Protocol — client and server |
| `pr-persistence` | SQLite/PostgreSQL databases — contacts, sessions, jobs |
| `pr-memory` | Long-term semantic memory — hybrid search, entity graph, absorb pipeline |
| `pr-server` | Axum HTTP API — REST, SSE streaming, approval, dashboard |
| `pr-tui` | Ratatui terminal interface — tree view, live streaming, replay |
| `pr-lsp` | LSP server (extended tool access) |
| `pr-governance` | Policy engine, allow/deny rules, immutable audit trail, AES-256-GCM credentials vault |
| `pr-supervisor` | Docker-based computer provisioning, isolated containers per agent, health checks |

The release profile uses `lto = true` and `strip = true` for minimal binary size.

---

## Configuration

Fathom uses a TOML config file at `~/.fathom/config.toml`. The first run auto-generates it with defaults:

```bash
# Create the default config and print it
./target/release/fathom config show
```

### Minimum config (LLM provider)

At minimum, you need a working LLM provider. Edit `~/.fathom/config.toml`:

```toml
[llm]
provider = "deepseek"
base_url = "https://api.deepseek.com"
api_key = "sk-your-key"          # REQUIRED
model = "deepseek-v4-flash"
```

With this config you can run research immediately — Fathom will use DuckDuckGo (free, no key needed) as the search backend.

### Full config example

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
fast_model = "deepseek-v4-flash"  # cheaper model for auxiliary calls
max_tokens = 8192
temperature = 0.7

# ─────────────────────────────────────────────
# Agent Orchestration
# ─────────────────────────────────────────────
[agent]
max_depth = 2                    # Sub-agent nesting depth
max_agents = 20                  # Max agents per session
max_iterations = 50              # Max LLM iterations per agent
timeout_seconds = 600            # Session timeout
max_concurrent_children = 4      # Concurrent children of one parent
stall_warn_seconds = 450         # Warn when no progress
stall_kill_seconds = 1200        # Kill stalled agent (0 = off)
session_token_limit = 0          # Token budget (0 = unlimited)
replan_rounds = 1                # Goal Mode: gap-filling rounds (0 = off)
approval_tools = ["save_contacts", "git_push"]
approval_fallback = "allow"      # allow | deny
approval_timeout_seconds = 300

# ─────────────────────────────────────────────
# Search Backends
# ─────────────────────────────────────────────
[search]
backend = "hybrid"               # hybrid|smart|linkup|exa|tavily|serper|brave|parallel|duckduckgo

[search.linkup]
api_key = "sk-linkup-key"
[search.exa]
api_key = "sk-exa-key"
[search.tavily]
api_key = "sk-tavily-key"
[search.serper]
api_key = "sk-serper-key"
[search.brave]
api_key = "sk-brave-key"
[search.parallel]
api_key = "sk-parallel-key"

# ─────────────────────────────────────────────
# Context Management
# ─────────────────────────────────────────────
[context]
context_window = 128000
compact_threshold = 0.50
tool_output_max_bytes = 50000
tool_output_max_lines = 2000
turn_budget_bytes = 200000

# ─────────────────────────────────────────────
# Output & Export
# ─────────────────────────────────────────────
[output]
dir = "./research-output"

[export]
format = "html"                  # pdf|html|json|docx (pdf/docx require pandoc)

# ─────────────────────────────────────────────
# Notifications
# ─────────────────────────────────────────────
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

# ─────────────────────────────────────────────
# Contacts Database
# ─────────────────────────────────────────────
[contacts]
db_path = "./contacts.db"
pg_url = ""                      # PostgreSQL URL (optional)

# ─────────────────────────────────────────────
# CRM Sync
# ─────────────────────────────────────────────
[crm]
provider = ""                    # amocrm|bitrix24|hubspot (empty = disabled)
domain = ""
api_key = ""

# ─────────────────────────────────────────────
# Long-term Semantic Memory
# ─────────────────────────────────────────────
[memory]
enabled = true
db_path = ""                     # empty = ~/.fathom/memory.db
embeddings = "auto"              # auto|openai|tfidf
embedding_model = "text-embedding-3-small"
semantic_weight = 0.7
top_k = 5
min_score = 0.25
temporal_decay = 0.01
auto_digest = true
llm_classify = true
rerank = false

# ─────────────────────────────────────────────
# MCP Servers (external tool integrations)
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
```

All sections are optional — missing fields take sensible defaults. Configs from older versions (missing new sections) load without errors.

### Config path override

Override the config file location via the `PR_CONFIG` environment variable:

```bash
PR_CONFIG=/path/to/config.toml fathom run "query" --output ./test/
```

This is useful for one-off runs with different settings, CI/CD pipelines, or testing without touching your main config file.

### CLI config management

Set individual config values from the command line:

```bash
fathom config set llm.api_key "sk-new-key"
fathom config set agent.max_depth 3
fathom config set search.backend hybrid
```

Values are parsed as bool → integer → float → string (in order). Unknown keys or type mismatches are rejected.

---

## Setting Up Search Backend API Keys

Fathom supports **7 search backends** behind a unified `web_search` tool. DuckDuckGo works without an API key; all others require one.

| Backend | API Key Location | Free Tier | How to Get |
|---|---|---|---|
| **DuckDuckGo** | None needed | Unlimited | Built-in, no registration |
| **LinkUp** | `[search.linkup] api_key` | Paid | [linkup.so](https://linkup.so) |
| **Exa** | `[search.exa] api_key` | 1000 queries/month | [exa.ai](https://exa.ai) |
| **Tavily** | `[search.tavily] api_key` | 1000 queries/month | [tavily.com](https://tavily.com) |
| **Serper** | `[search.serper] api_key` | 2500 queries/month | [serper.dev](https://serper.dev) |
| **Brave** | `[search.brave] api_key` | 2000 queries/month | [brave.com/search/api](https://brave.com/search/api) |
| **Parallel.ai** | `[search.parallel] api_key` | Paid | [parallel.ai](https://parallel.ai) |

The `backend` field controls how backends are used:

| Mode | Behavior |
|---|---|
| `duckduckgo` | Single backend (no key needed) |
| `linkup`, `exa`, `tavily`, `serper`, `brave`, `parallel` | Single backend |
| `hybrid` | **Default.** Iterates through configured backends in order, returns results from the first one that responds. Provides automatic fallback. |
| `smart` | Runs **all** configured backends simultaneously, merges results via Reciprocal Rank Fusion (RRF), deduplicates by URL. Broadest coverage but consumes quota from every provider. |

**Quick start with no API keys:** Fathom works out of the box with `backend = "duckduckgo"` — no registration needed. Add a `[search.*]` section for each paid backend as you go.

---

## Computer Service and Governance

Fathom can provision isolated Docker containers for computer-use tasks — browser automation, software testing, and any task requiring a full desktop environment. The **Supervisor** crate manages the lifecycle of these containers, while the **Governance** crate enforces security policies.

### Computer Use

| Feature | Description |
|---|---|
| **Isolated containers** | Each agent gets its own ephemeral Docker container with a VNC-accessible desktop |
| **Browser automation** | Built-in Playwright-based automation inside the container |
| **File system access** | Controlled mount points for input/output data |
| **Health checks** | Supervisor monitors container health and restarts on failure |

Configuration in `~/.fathom/config.toml`:

```toml
[computer]
enabled = true
image = "fathom/computer:latest"        # Docker image for the computer sandbox
memory_limit = "4gb"                     # Per-container memory limit
cpu_limit = 2                            # Per-container CPU limit
timeout_seconds = 1800                   # Max container runtime
vnc_password = "fathom-vnc"              # VNC access password

[supervisor]
pool_size = 3                            # Pre-warmed container pool
max_containers = 10                      # Global container limit
health_check_interval = 30               # Seconds between health checks
```

### Governance & Policy Engine

The Governance crate provides a policy engine that controls which actions agents can perform:

```toml
[governance]
enabled = true
policy_file = "~/.fathom/policies.toml"  # Policy rules file

[governance.audit]
log_file = "~/.fathom/audit.log"         # Immutable audit trail
encryption_key = ""                       # AES-256-GCM key (auto-generated if empty)
```

**Policy rules** (`policies.toml`):

```toml
# Allow/deny rules for specific tools
[[rules]]
action = "allow"
tool = "web_search"
reason = "Safe search operations"

[[rules]]
action = "deny"
tool = "shell_execute"
reason = "Shell access blocked for security"

[[rules]]
action = "allow"
tool = "shell_execute"
args = { command = "git*" }
reason = "Only git commands allowed"

# Credential access rules
[[rules]]
action = "deny"
tool = "read_credential"
vault = "production"
reason = "Production credentials restricted"

# Rate limiting
[[rules]]
action = "rate_limit"
tool = "web_search"
max_per_minute = 60
reason = "Rate limit search queries"
```

The governance engine enforces rules in order — first match wins. Every action is logged to the immutable audit trail with a timestamp, agent ID, tool, arguments, and decision.

### CLI Commands

```bash
# Start the computer service
fathom computer start --pool 3

# List running containers
fathom computer ps

# Execute a command inside a container
fathom computer exec <container-id> -- command

# View governance audit log
fathom governance audit --tail 50

# Reload policy rules without restart
fathom governance reload
```

---

## LLM Provider Configuration

Fathom uses OpenAI-compatible chat completions APIs. Any provider that exposes a standard `/v1/chat/completions` endpoint works.

| Provider | `base_url` | Common Models |
|---|---|---|
| **DeepSeek** | `https://api.deepseek.com` | `deepseek-v4-flash`, `deepseek-chat` |
| **OpenAI** | `https://api.openai.com/v1` | `gpt-4o`, `gpt-4o-mini` |
| **Helium Router** | `https://router.y7.hk/v1` | 40+ models via single endpoint |
| **Any OpenAI-compatible** | Your provider's URL | Provider-specific |

### Multi-model routing

The `fast_model` field enables a two-tier architecture:

```toml
[llm]
provider = "deepseek"
base_url = "https://api.deepseek.com"
api_key = "sk-your-key"
model = "deepseek-chat"          # Main model: planning, report writing, complex reasoning
fast_model = "deepseek-v4-flash" # Cheap model: entity extraction, memory classification, reranking
```

When `fast_model` is empty, the main `model` is used for everything. The `fast_model` handles high-volume auxiliary tasks — entity extraction from search results, memory fact classification, LLM-based reranking — dramatically reducing costs without sacrificing quality on the critical path.

### Environment variables

| Variable | Description | Default |
|---|---|---|
| `PARALLEL_LLM_API_KEY` | Overrides `[llm] api_key`. Use in containerized environments. | — |
| `PARALLEL_CDP_ENDPOINT` | Chrome DevTools Protocol endpoint | `http://localhost:9222` |
| `PARALLEL_VISION_API_BASE` | Vision model API base | `https://router.y7.hk/v1` |
| `PARALLEL_VISION_API_KEY` | Vision API key | — |
| `PARALLEL_VISION_MODEL` | Vision model | `qwen-vl-max` |
| `FATHOM_API_KEYS` | HTTP API keys (comma-separated) | — |
| `RUST_LOG` | Logging level (`info`, `debug`, `error`, etc.) | `info` |
| `PR_CONFIG` | Config file path override | `~/.fathom/config.toml` |
| `PR_MEMORY_DB` | Memory database path | `~/.fathom/memory.db` |
| `PR_OUTPUT_DIR` | Research output directory | `./research-output` |

---

## Contacts Database Initialization

The contacts database is a **SQLite** file created automatically at `./contacts.db` (or the path in `[contacts] db_path`). It stores people and companies collected during OSINT and lead generation research.

### Schema

The database contains these tables:

| Table | Columns |
|---|---|
| `contacts` | `id`, `email`, `phone`, `name`, `title`, `company`, `created_at`, `updated_at`, `source` |
| `social_profiles` | `id`, `contact_id`, `platform`, `url`, `username` |
| `companies` | `id`, `name`, `website`, `industry`, `size`, `location`, `description` |
| `tags` | `id`, `contact_id`, `tag` |
| `notes` | `id`, `contact_id`, `note`, `created_at` |

### Initialization

The database is created automatically on first contact save — no manual setup needed. To verify it works:

```bash
# Run a research query that will save contacts
./target/release/fathom run \
  "Find the CEO of Acme Corp and extract their email" \
  --output ./test/

# List contacts
./target/release/fathom contacts list

# Search contacts
./target/release/fathom contacts search "Acme"

# Export contacts
./target/release/fathom contacts export --format csv
```

### PostgreSQL backend

When `[contacts] pg_url` is set to a PostgreSQL connection string, the PostgreSQL backend is used instead of SQLite:

```toml
[contacts]
pg_url = "postgres://user:password@host:5432/fathom_contacts"
```

This enables multi-process access and shared contact databases across deployments.

### CRM sync

Configure CRM synchronization in `[crm]`:

```toml
[crm]
provider = "amocrm"       # amocrm | bitrix24 | hubspot
domain = "mycompany"      # Domain/subdomain (amoCRM, Bitrix24)
api_key = "..."           # API key/token
```

When configured, contacts saved during research are automatically pushed to the CRM as a best-effort post-processing step.

### Memory database

The long-term semantic memory store (`~/.fathom/memory.db`) is also created automatically on first use. It stores:

- Self-contained facts with versioning via `supersedes` edges
- FTS5 keyword index for BM25 full-text search
- Binary embeddings for vector similarity search
- Typed entity relationships (works_at, leads, reports_to, invests_in, etc.)
- Audit history of all changes

```bash
# Check memory stats
./target/release/fathom memory stats

# Search memory
./target/release/fathom memory search "CEO email Acme"

# List recent facts
./target/release/fathom memory list --scope agent
```

---

## First Research Query

Once you have an LLM API key configured, run your first research query:

```bash
./target/release/fathom run "What is Fathom and how does hierarchical sub-agent research work?" --output ./my-first-run/
```

This single command triggers the full pipeline:

1. **Plan** — a coordinator agent decomposes the query into sub-tasks (2-5 subtasks)
2. **Gather** — researcher agents fan out across search backends in parallel, scraping pages
3. **Verify** — analyst and verifier agents cross-reference findings, check contradictions
4. **Persist** — verified facts are absorbed into long-term semantic memory
5. **Deliver** — the writer produces the final report with structured sections

### Output structure

```
my-first-run/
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

### Real-world examples

```bash
# Simple investigation
fathom run "Compare Rust and Go for web services" --output ./compare/

# OSINT / Lead generation
fathom run \
  "Find contacts of CTOs at AI startups in Berlin. Extract emails, LinkedIn profiles." \
  --output ./leads/

# With a persona profile
fathom run --profile analyst "Analyze Q3 market trends for electric vehicles"

# Long task from a file
fathom run --task-file ./tasks/competitor-analysis.txt

# Watch mode — repeat every 6 hours, alert on new contacts
fathom run "Acme Corp team changes" --repeat 21600
```

### Logging

```bash
# Verbose logs
RUST_LOG=debug fathom run "..."

# Errors only
RUST_LOG=error fathom run "..."

# Quite mode (warnings and errors)
RUST_LOG=warn fathom run "..."
```

All logging goes to stderr, so stdout is clean for pipe-friendly output.

---

## Launching the TUI

The interactive terminal interface (built with ratatui) provides a live view of the agent hierarchy, streaming output, and real-time metrics.

```bash
# Launch TUI with an optional initial query
./target/release/fathom tui "Research the AI agent market"

# Launch TUI without a query (enter one interactively)
./target/release/fathom tui

# Launch TUI with a persona profile
./target/release/fathom tui --profile hunter

# Replay a saved session (no live run)
./target/release/fathom tui --replay <SESSION-ID>
```

### TUI layout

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

### Keyboard shortcuts

| Key | Action |
|---|---|
| `i` | Enter input mode |
| `Enter` | Send the request |
| `Shift+Enter` | New line in input |
| `Esc` | Exit input mode |
| `Tab` | Switch panels |
| `↑` / `↓` | Input history / scroll tree cursor |
| `←` / `→` | Collapse / expand agent sub-tree |
| `t` | Toggle thinking panel |
| `y` / `n` | Approve / reject pending side-effect tool |
| `c` | Clear output |
| `?` | Key help |
| `q` | Quit |

The header shows a **sparkline** of token usage over the session. When a side-effect tool requires approval (e.g. `save_contacts`, `git_push`), the TUI pauses and prompts `y/n`. The **Memory panel** shows recent facts when `[memory] enabled = true`. The **Jobs panel** lists background jobs with their status, attempt count, and age.

---

## HTTP API Server

Fathom ships with a built-in Axum HTTP server for programmatic control.

```bash
# Start the server on the default port
./target/release/fathom serve

# Custom port and host
./target/release/fathom serve --port 8080 --host 127.0.0.1
```

The server exposes:

| Endpoint | Description |
|---|---|
| `POST /api/v1/sessions` | Create a new research session |
| `GET /api/v1/sessions/:id` | Get session status |
| `GET /api/v1/sessions/:id/results` | Fetch session results |
| `GET /api/v1/sessions/:id/stream` | SSE event stream (real-time agent events) |
| `POST /api/v1/sessions/:id/steer` | Inject mid-run steering instructions |
| `POST /api/v1/approve/:id` | Approve a pending side-effect tool |
| `POST /api/v1/reject/:id` | Reject a pending side-effect tool |
| `GET /api/v1/jobs` | List background jobs |
| `POST /api/v1/jobs` | Submit a background job |
| `GET /api/v1/jobs/:id` | Get job status |
| `DELETE /api/v1/jobs/:id` | Cancel a job |
| `GET /metrics` | Prometheus metrics |
| `GET /dashboard` | Web UI dashboard (Astro-based) |

### API authentication

By default the server listens only on `127.0.0.1` (loopback). To bind to an external address (`--host 0.0.0.0`), you **must** set `FATHOM_API_KEYS`:

```bash
export FATHOM_API_KEYS="sk-super-secret-key,sk-another-key"
./target/release/fathom serve --host 0.0.0.0 --port 8080
```

API keys are sent via the `Authorization: Bearer <key>` header.

### Example API workflow

```bash
# Start the server
./target/release/fathom serve --port 8080 &

# Create a research session
SESSION_ID=$(curl -s -X POST http://localhost:8080/api/v1/sessions \
  -H "Content-Type: application/json" \
  -d '{"query": "Research the AI agent market landscape"}' | jq -r '.id')

# Poll for completion
curl -s http://localhost:8080/api/v1/sessions/$SESSION_ID | jq

# Fetch results
curl -s http://localhost:8080/api/v1/sessions/$SESSION_ID/results | jq

# Stream events in real time
curl -s -N http://localhost:8080/api/v1/sessions/$SESSION_ID/stream
```

---

## Docker Deployment

### Building the image

```bash
docker build -t fathom .
```

The `Dockerfile` uses a multi-stage build:

- **Stage 1**: `rust:1.97-bookworm` — compiles the release binary from source
- **Stage 2**: `debian:bookworm-slim` — minimal runtime with `ca-certificates` and a non-root `researcher` user (uid 1000)

The runtime image contains only the binary, CA certificates, and the researcher home directory — no compiler toolchain, no package manager.

### Running the container

```bash
# Basic run — research query
docker run -it --rm \
  -e PARALLEL_LLM_API_KEY="sk-your-key" \
  -v research-data:/data \
  fathom \
  run "Your research query" --output /data/results/

# HTTP API server
docker run -d --rm \
  --name fathom-server \
  -e PARALLEL_LLM_API_KEY="sk-your-key" \
  -e FATHOM_API_KEYS="sk-api-key" \
  -v research-data:/data \
  -p 8080:8080 \
  fathom \
  serve --port 8080 --host 0.0.0.0

# With custom config file mounted
docker run -it --rm \
  -e PARALLEL_LLM_API_KEY="sk-your-key" \
  -v ./my-config.toml:/home/researcher/.fathom/config.toml \
  -v research-data:/data \
  fathom \
  run "Your query" --output /data/results/
```

The container's working directory is `/data` — research output, contacts.db, memory.db, and the jobs database all live here.

### Docker Compose

```yaml
# docker-compose.yml
services:
  fathom:
    image: fathom
    build: .
    ports:
      - "8080:8080"
    environment:
      - PARALLEL_LLM_API_KEY=${PARALLEL_LLM_API_KEY}
      - FATHOM_API_KEYS=${FATHOM_API_KEYS}
      - RUST_LOG=info
    volumes:
      - research-data:/data
      - research-config:/home/researcher/.fathom
    restart: unless-stopped

volumes:
  research-data:
  research-config:
```

```bash
# Start the service
docker compose up -d

# View logs
docker compose logs -f

# Stop
docker compose down
```

### Exposed ports and volumes

| Item | Details |
|---|---|
| **Port** | `8080` (HTTP API) |
| **Volume `/data`** | Research output, contacts.db, memory.db, jobs database |
| **Volume `~/.fathom/`** | Config file persistence |
| **Entrypoint** | `fathom` |
| **Default command** | `serve --port 8080` |

---

## Next Steps

| Topic | Description |
|---|---|
| **[CLI Reference](CLI-Reference)** | Full command reference — `run`, `tui`, `serve`, `mcp-serve`, `memory`, `contacts`, `jobs`, `profiles`, `sessions` |
| **[Configuration](Configuration)** | Complete config reference — all sections, fields, and defaults |
| **[Architecture](Architecture)** | Crate design, data flow, message bus — how the pieces fit together |
| **[Search Backends](Search-Backends)** | Deep dive into the 7 search backends, hybrid/smart modes, and cost optimization |
| **[TUI Guide](TUI-Guide)** | Full TUI walkthrough — panels, keyboard shortcuts, replay, approval flow |
| **[HTTP API](HTTP-API)** | HTTP API reference — auth, sessions, streaming, approvals, Prometheus metrics |
| **[Memory](Memory)** | Long-term semantic memory — absorb pipeline, hybrid search, entity graph, GC |
| **[OSINT & Lead Generation](OSINT-Lead-Generation)** | OSINT workflows — extraction, verification, Goal Mode, CRM push |
| **[Background Jobs](Background-Jobs)** | Durable background jobs — submit, monitor, cancel, retry with exponential backoff |
| **[MCP Integration](MCP-Integration)** | MCP client and server — connect external tools, expose Fathom tools to other AI |
| **[Troubleshooting](Troubleshooting)** | Common issues, debugging, stall detection, and workarounds |
| **[Benchmarks](Benchmarks)** | Performance benchmarks — tool dispatch, search, memory, browser automation |
| **[Changelog](Changelog)** | Version history and release notes |
| **[Roadmap](Roadmap)** | Planned features and development priorities |