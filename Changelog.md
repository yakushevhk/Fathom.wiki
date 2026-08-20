# Changelog

All notable changes to the Fathom project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.2.0] — 2026-08-19

### Changed

- **Renamed project from `parallel-research` to Fathom** — updated binary name, workspace root (`Cargo.toml`), all crate names (`pr-core`, `pr-llm`, `pr-agent`, `pr-tools`, `pr-mcp`, `pr-persistence`, `pr-memory`, `pr-server`, `pr-tui`, `pr-lsp`, `pr-governance`, `pr-supervisor`), internal references, documentation, and configuration paths.
- **README overhaul** — added metrics dashboard (LOC, test count, tool count, crate count), performance benchmarks table, expanded feature descriptions with emoji icons, quick-start examples, and a repository structure diagram.
- **Documentation enrichment** — all docs files expanded with detailed explanations, code examples, edge cases, architectural diagrams, and cross-references. Every crate now has a dedicated `docs/crates/` page.

### Removed

- **Website** (`website/` directory) — Astro-based landing page removed from the main repository. The project is now documented entirely through the GitHub Wiki.
- **`pr-core-api`** — standalone core API crate removed. Its functionality is subsumed by `pr-server` and `pr-core`.

---

## [0.1.0] — 2026-08-19

**Initial Release** — Fathom (formerly `parallel-research`) is a production-grade AI research agent with hierarchical sub-agents, semantic memory, OSINT capabilities, and 63 tools (57 built-in + 6 computer).

### Added

#### Core Architecture

- **12-crate Rust workspace** — modular architecture with shared workspace versioning, dependency resolution, and consistent linting/formatting configuration:
  - `pr-core` — configuration, types, and shared data structures.
  - `pr-llm` — unified LLM provider abstraction.
  - `pr-agent` — agent runtime, lifecycle, and sub-agent orchestration.
  - `pr-tools` — 57 built-in tools and 6 computer-use tools.
  - `pr-mcp` — Model Context Protocol client and server.
  - `pr-persistence` — SQLite and PostgreSQL storage backends.
  - `pr-memory` — semantic memory with hybrid search.
  - `pr-server` — Axum-based HTTP API and embedded dashboard.
  - `pr-tui` — Ratatui-based terminal user interface.
  - `pr-lsp` — Language Server Protocol integration.
  - `pr-governance` — Policy engine, audit trail, credentials vault.
  - `pr-supervisor` — Docker-based computer provisioning, health checks.
- **CLI entry point** (`src/main.rs`) with command routing via `clap` — subcommands: `run`, `tui`, `serve`, `mcp-serve`, `memory`, `contacts`, `jobs`.
- **TOML-based configuration system** covering LLM providers, agent parameters, search backends, memory, contacts, CRM, export, notifications, MCP, context management, and lifecycle hooks.
- **Dotted-key config value access** (`set_config_value` / `lookup_value`) for runtime overrides without restart.
- **Multi-stage Dockerfile** for production builds with LTO, link-time optimization, and stripped binaries (~15 MB final image).

#### Agent System

- **Hierarchical sub-agents** — coordinator agent decomposes queries into sub-tasks and spawns researcher/analyst/verifier/writer agents via `spawn_agent` tool, forming a live tree of parallel agents.
- **JoinSet-based runtime** — every spawned agent runs as a tokio task; the coordinator awaits results concurrently without blocking.
- **Broadcast message bus** — agents emit typed events (`plans`, `findings`, `errors`, `completions`) that parents and siblings subscribe to in real time.
- **5 agent roles** with distinct capabilities:
  | Role | Purpose | Spawning Depth |
  |---|---|---|
  | `coordinator` | Plans research strategy, delegates, synthesizes output | Can spawn children, fan-out |
  | `researcher` | Executes searches, scrapes pages, runs browser automation | Depth-limited spawning |
  | `analyst` | Cross-references findings, identifies contradictions, enriches entities | Depth-limited spawning |
  | `verifier` | Fact-checks claims against live sources and memory, assigns confidence scores | No spawning |
  | `writer` | Produces final deliverable (PDF, HTML, JSON, DOCX, Markdown) | No spawning |
- **Goal Mode** — LLM judge evaluates completeness against a goal specification; runs gap-filling rounds (search → assess → re-focus) until the goal is satisfied or the round limit is reached.
- **Stall detection** — agents that produce no output for a configurable period (default 60s warn, 120s kill) are warned, then killed if unresponsive.
- **Mid-run steering** — inject instructions into a running session at the next turn boundary without restarting.
- **Agent IPC** — inter-process communication primitives for agent coordination across threads.
- **Task tree** — hierarchical tracking of sub-tasks, parent-child relationships, and completion status, exposed via API and TUI.

#### Search Backends

- **7 search backends** behind a unified `web_search` tool interface:
  | Backend | Strengths | API Key Required |
  |---|---|---|
  | **Linkup** | Production-grade search, deep research with citations, SOC 2/GDPR | Yes |
  | **Exa** | Neural semantic search, content extraction, `findSimilar` | Yes |
  | **Tavily** | AI-optimized search, extraction, crawling, site maps | Yes |
  | **Serper** | Google Search API, images, news, places, shopping, scholar, Google Lens | Yes |
  | **Brave** | Privacy-first search engine, independent index | Yes |
  | **Parallel.ai** | Web search, content extraction, deep research (`Tasks`), entity discovery (`FindAll`), monitoring | Yes |
  | **DuckDuckGo** | Lightweight fallback, no API key required | No |
- **Hybrid mode** — queries all configured backends simultaneously, merges and deduplicates results by URL.
- **Smart mode** — analyzes query type (news, company, academic, technical) and selects the optimal backend automatically.
- **Normalized result schema** — all backends return structured results with titles, snippets, URLs, and metadata (source, date, language).

#### Tool System

- **57 built-in tools** + **6 computer-use tools**, managed through a central `ToolRegistry` with typed schemas (JSON Schema), validation, and automatic documentation generation.
- **Tool categories:**

  | Category | Tools | Description |
  |---|---|---|
  | **Web search** | `web_search`, `web_crawl`, `feed_parse`, `extract_links` | Multi-backend search, crawling, RSS/Atom parsing, link extraction |
  | **Browser** | `browser_navigate`, `browser_click`, `browser_extract`, `browser_screenshot`, `browser_pdf` | Chrome DevTools Protocol automation |
  | **File system** | `read_file`, `write_file`, `edit_file`, `list_dir`, `grep` | File I/O with read-before-edit validation, glob support |
  | **Shell** | `run_command`, `run_script` | Sandboxed command execution with timeout and output capture |
  | **Code analysis** | `code_symbols`, `repo_map` | AST-based symbol extraction and repository mapping |
  | **OSINT** | `email_verify`, `phone_verify`, `social_search`, `enrich_entity` | Contact verification, social profile discovery, entity enrichment |
  | **Memory** | `memory_absorb`, `memory_search`, `memory_digest`, `memory_boost`, `memory_link`, `memory_graph`, `memory_stats` | Semantic memory operations, entity graph, statistics |
  | **Data** | `read_csv`, `read_json`, `sql_query`, `kv_get`, `kv_set` | Structured data parsing, SQL queries, key-value store |
  | **Vision** | `vision_analyze` | Image understanding via LLM (caption, OCR, object detection) |
  | **Git** | `git_log`, `git_diff`, `git_clone` | Repository history, diffs, cloning |
  | **PDF** | `pdf_extract`, `pdf_search` | Text extraction and search within PDF documents |
  | **REPL** | `python_repl`, `node_repl` | Interactive Python and JavaScript runtimes with persistent state |
  | **Contacts** | `save_contacts`, `get_contacts`, `push_crm` | Contact storage, retrieval, CRM integration |
  | **Agent control** | `spawn_agent`, `send_message`, `set_goal` | Sub-agent lifecycle, inter-agent messaging, goal management |

- **Tool dispatch overhead** ~0.75 µs per call (batched).
- **ToolCall args serde round-trip** ~752 ns.
- **Fetch cache and MxCache** — transparent deduplication of external API calls with configurable TTL.
- **File history and lock manager** — safe concurrent file access with advisory locks.
- **ReadTracker** — validates files are read before editing, detects stale reads, prevents data loss.

#### OSINT and Lead Generation

- **Email extraction** — from web pages, social profiles, and public directories with RFC 5322 format validation and disposable email detection.
- **Phone number extraction** — international format parsing (E.164) and verification via configurable provider.
- **Social profile discovery** — LinkedIn, GitHub, Twitter/X, Facebook, Telegram, and 20+ platforms.
- **Company info extraction** — name, domain, industry, HQ location, funding rounds, technology stack.
- **Role/position extraction** — job titles, department, seniority level, reporting structure.
- **Deduplicated contact database** — SQLite locally, PostgreSQL for production; fuzzy matching on name + domain (Levenshtein distance).
- **CRM push** (`contacts push-crm`) — supports **amoCRM**, **Bitrix24**, and **HubSpot** with automatic schema mapping.
- **Contact enrichment** — `enrich_entity` tool augments extracted data with additional sources.
- **Email and phone verification** tools with disposable/temporary address detection.

#### Semantic Memory

- **Hybrid search engine** combining three ranking signals:
  - **Vector similarity** (embeddings via configured LLM) — semantic search across fact embeddings.
  - **BM25 text ranking** — keyword precision for exact term matching.
  - **Reciprocal rank fusion** — merged result set with weighted position averaging.
- **Absorb pipeline** (Memora-inspired, 7 stages):
  1. **Validation** — min/max fact size enforcement (configurable, default 20–4000 chars).
  2. **Secret detection** — regex scanning for API keys, passwords, tokens, JWT, SSH keys.
  3. **Consolidation** — N→1 merge of near-identical facts within a batch (cosine similarity > 0.92).
  4. **Embedding** — metadata-influenced vector generation using the configured LLM provider.
  5. **Dedup** — by content hash (SHA-256) to prevent duplicate storage.
  6. **Candidate search** — cosine similarity against existing facts, threshold 0.55.
  7. **LLM-based classification** — `duplicate`, `supersede`, `contradict`, `coexist`, `related`, `new`.
- **Append-only supersession chains** — nothing is ever overwritten; old facts are marked superseded with provenance edges linking to the superseding fact.
- **Entity graph** — typed relationships (`works_at`, `leads`, `reports_to`, `invests_in`, `competes_with`, custom) between entities, queryable via `memory_graph` tool.
- **Memory classes** — durability classes for fact retention (`ephemeral`, `session`, `persistent`, `critical`).
- **Digest** — pre-session summary of relevant facts into agent context, filtered by relevance score.
- **Garbage collection** — periodic pruning of stale facts (configurable TTL, default 90 days), merging of duplicate entity records, confidence decay over time.
- **Memory operations performance:**
  | Operation | Latency |
  |---|---|
  | Absorb (single fact) | 94–1020 µs |
  | Hybrid search @ 1K facts | 1.6–2.3 ms |
  | Digest | ~4.8 ms |
  | Batch absorb (100 facts) | ~50 ms |

#### Context Management

- **CJK-aware token counting** via `tiktoken-rs` (cl100k_base encoding) — correctly handles Chinese, Japanese, and Korean text.
- **Tool output truncation** — intelligently keeps beginning and end, removes redundant whitespace, strips HTML tags; CJK-aware and word-boundary respecting.
- **Hermes-style compaction** — summarizes older conversation turns into a condensed representation, replacing full history in the context window when approaching limits.
- **Per-session token budgets** — configurable (default 128K tokens); "economy mode" activates when near exhaustion, reducing tool output verbosity.
- **Stall detection** — configurable warn/kill thresholds (default 60s warn, 120s kill).

#### HTTP API and Server

- **Axum-based HTTP server** with full REST API:
  | Endpoint | Method | Description |
  |---|---|---|
  | `/api/v1/sessions` | POST | Create research session |
  | `/api/v1/sessions` | GET | List sessions |
  | `/api/v1/sessions/:id` | GET | Session status and metadata |
  | `/api/v1/sessions/:id/results` | GET | Session results (structured output) |
  | `/api/v1/sessions/:id` | DELETE | Cancel session |
  | `/api/v1/sessions/:id/steer` | POST | Mid-run instruction injection |
  | `/api/v1/sessions/:id/answer` | POST | Answer pending `question` tool |
  | `/api/v1/sessions/:id/approve` | POST | Allow/deny pending side-effect tool |
  | `/api/v1/agents` | GET | List all agents |
  | `/api/v1/agents/:id` | GET | Agent status |
  | `/api/v1/events` | GET | SSE stream of all agent events |
  | `/api/v1/sessions/:id/events` | GET | SSE stream filtered to a session |
  | `/api/v1/jobs` | POST | Submit durable background job |
  | `/api/v1/jobs` | GET | List jobs |
  | `/api/v1/jobs/:id` | GET | Job status |
  | `/api/v1/jobs/:id/log` | GET | Tail job log |
  | `/api/v1/jobs/:id` | DELETE | Cancel job |
  | `/api/v1/jobs/:id/rerun` | POST | Re-run finished/stale job |
  | `/health` | GET | Health check |
  | `/metrics` | GET | Prometheus metrics |
- **Authentication** — API key or JWT-based auth with role-based access control (admin, user, read-only).
- **Rate limiting** — per-key and per-IP rate limiting with configurable windows (default 120 req/min).
- **Prometheus metrics** — tool call counts, latency histograms, agent spawn rates, memory hit rates, error counters.
- **SSE streaming** — real-time agent events with typed JSON payloads and automatic reconnection.
- **Mid-run steering** — agents receive injected instructions at next turn boundary via API.
- **Approval endpoints** — tools configurable as "approval-required"; server pauses, sends SSE `approval_request` event, waits for approve/reject.
- **Question/answer** — agents emit questions mid-run via `question` tool; REST endpoints for polling and answering.
- **Embedded dashboard** — Astro-based web UI at `/dashboard` with live session trees, agent status, token usage charts, search results, and memory stats.

#### Durable Background Jobs

- **SQLite-backed job persistence** — survives process restarts, server reboots, and crashes.
- **Full lifecycle**: `queued → running → completed / failed / cancelled`.
- **Attack-count retries** — configurable retry count (default 3) with exponential backoff (1s, 2s, 4s, ...).
- **Job log** — captures every agent event, tool call, and output chunk; streamable via `jobs logs` subcommand and API.
- **CLI commands**: `jobs submit`, `jobs list`, `jobs status`, `jobs logs`, `jobs cancel`, `jobs rerun`.

#### TUI (Terminal User Interface)

- **Ratatui-based interactive TUI** with:
  - **Tree view** — full agent hierarchy with role, status, token count, elapsed time. Arrow key navigation, `+`/`-` expand/collapse.
  - **Token sparkline** — real-time ASCII chart of token consumption per agent.
  - **Live streaming** — select any agent node to see output stream, tool calls, and LLM reasoning in real time.
  - **Session replay** — saved sessions replayed in TUI, stepping through timeline with play/pause/seek.
  - **Color-coded roles** — coordinators (blue), researchers (green), analysts (yellow), verifiers (red), writers (cyan).
- **Detachable/reattachable** — suitable for long-running SSH sessions; TUI can be detached and reattached without losing state.
- **Pending question and approval dialogs** — interactive modal dialogs for operator round-trips.
- **Memory snapshot** — periodically refreshed view of long-term memory store (top entities, recent facts).

#### MCP (Model Context Protocol)

- **MCP Client** — connect to external MCP servers over **stdio**, **HTTP**, or **OAuth2** transports:
  - Transport negotiation and lifecycle management.
  - Tool discovery and schema caching with automatic refresh.
  - Automatic reconnection on transport failure with exponential backoff.
  - OAuth token refresh for authenticated servers.
- **MCP Server** (`mcp-serve`) — exposes all 63 tools (57 built-in + 6 computer) to external MCP clients (IDE agents, automation platforms, other AI systems) via stdio transport.

#### LLM Abstraction

- **Unified LLM interface** (`pr-llm`) — pluggable provider abstraction with a single `chat()` and `embed()` interface.
- **OpenAI-compatible API** — works with DeepSeek, OpenAI, Anthropic, and any OpenAI-compatible endpoint.
- **Retry logic** — configurable backoff (default: 3 retries, 500ms base, 2× multiplier).
- **Streaming support** — token-by-token streaming for real-time output via `tokio::sync::mpsc`.
- **Provider factory** — auto-selects provider based on configuration (model name → provider mapping).

#### Persistence

- **SQLite** — local storage for sessions, jobs, contacts, memory, and configuration. Zero configuration, file-based.
- **PostgreSQL** — production-grade backend for contacts and session history (via `deadpool-postgres` connection pool with TLS support).
- **Contact database** — deduplicated contact storage with fuzzy matching (Levenshtein, trigram) and merge-on-import.
- **Session history** — full session recording with agent events, tool calls, outputs, and metadata.

#### LSP Integration

- **LSP client** (`pr-lsp`) — Language Server Protocol integration for IDE-based agent interaction.
- **Auto-detection and auto-installation** of language servers (TypeScript, Rust, Python, Go, etc.).
- **LLM-facing tool adapter** — wraps LSP tools (hover, go-to-definition, references, completion) for use by agents during code analysis.

#### Export and Notifications

- **Export formats**: PDF (via `printpdf`), HTML, JSON, DOCX (via `rust_xlsxwriter`), Markdown (via `pulldown-cmark`).
- **SMTP notifications** — configurable email alerts for session completion/failure with custom templates.
- **Lifecycle hooks** — configurable pre/post hooks with timeout (default 5000ms), supporting shell commands and HTTP callbacks.
- **Session output** — structured output with metadata, citations, executive summary, and appendices.

#### Testing

- **1,499 test annotations** across 23 test files (4,202 total assertions).
- **E2E tests**: `e2e_basic_research`, `e2e_multi_agent`, `e2e_real_tools` — full pipeline tests against live APIs.
- **Integration tests**: `integration_export_notify`, `integration_history` — cross-crate integration tests.
- **Property-based testing** with `proptest` for memory operations, tool dispatch, and configuration parsing.
- **LLM live agent tests** — full integration tests against real LLM providers (DeepSeek, OpenAI) with configurable model selection.

#### Documentation

- **Comprehensive docs directory**: `ARCHITECTURE.md`, `INSTALLATION.md`, `CONFIGURATION.md`, `USAGE.md`, `TOOLS.md`, `HTTP-API.md`, `OSINT-LEADGEN.md`, `MEMORY-KB.md`, `BENCHMARKS.md`, `DEVELOPMENT.md`.
- **Crate-level documentation**: `crates/agent/ARCHITECTURE.md`, `crates/llm/docs.md`, `crates/mcp/docs.md`, `crates/tools/TOOLS_DOCUMENTATION.md`.
- **Article series**: `docs/article/` — architecture, tool calling, benchmarks, parsing, case studies.

### Performance Benchmarks

| Measurement | Result | Conditions |
|---|---|---|
| Tool dispatch overhead (batched) | ~0.75 µs/call | 10,000 iterations, warmed cache |
| ToolCall args serde round-trip | ~752 ns | JSON → struct → JSON |
| I/O batch speedup (tokio tasks) | 3.06× vs sequential | 100 concurrent HTTP requests |
| CPU batch speedup (tokio tasks) | 3.78× vs sequential | 8-core M4, 100 parallel embeddings |
| Feed parsing throughput | 1,077,586 items/s | RSS 2.0, 10 MB feed |
| HTML selector throughput | 245–531k rows/s | CSS selectors, varying complexity |
| `code_symbols` (240 files) | 7.2 ms | Rust workspace, AST parsing |
| `repo_map` (240 files) | 34.2 ms | Full dependency graph, 240 files |
| Memory absorb (single fact) | 94–1020 µs | Varies by fact length and embedding model |
| Memory hybrid search @ 1K facts | 1.6–2.3 ms | Vector + BM25 + RRF fusion |
| Memory digest | ~4.8 ms | Top 20 facts, relevance scoring |

---

[0.2.0]: https://github.com/yakushevhk/Fathom/releases/tag/v0.2.0
[0.1.0]: https://github.com/yakushevhk/Fathom/releases/tag/v0.1.0