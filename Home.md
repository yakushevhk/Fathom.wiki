# Fathom 🧭

**Fathom — universal autonomous AI worker. Research, outreach, code, computer use — any task, autonomously.**

**Fathom** is a universal autonomous AI worker written in Rust. It accepts a natural-language task, decomposes it into sub-tasks with hierarchical sub-agents, and executes them autonomously — **research, outreach, code development, computer use, data processing, scheduled operations, lead generation, or anything you can describe in plain language**.

> Sub-agents spawn sub-agents. Coordinators plan, researchers gather, analysts cross-reference, verifiers fact-check, writers produce output. All in one binary.

Fathom is your **virtual remote AI assistant and employee**: deploy it on a server, give it tasks via CLI, HTTP API, TUI, background jobs, or cron schedules — and it works autonomously, with a governed policy engine, an encrypted credentials vault, scheduled runs, notification channels, and a **real browser-based computer it can operate just like a human**. Everything is memory-backed, so knowledge accumulates between runs.

---

## ✨ Capabilities

| Area | What Fathom can do |
|------|--------------------|
| **Research** | 7 search backends, web scraping, browser automation, PDF extraction, OSINT, lead generation, company/person enrichment |
| **Outreach** | Email/phone verification, contact extraction, CRM push (amoCRM, Bitrix24, HubSpot), Telegram notifications, scheduled campaigns |
| **Code** | Git operations, AST code analysis, file editing, shell execution, Python/Node REPL, codebase mapping |
| **Computer use** | Playwright browser automation, screen snapshots, click/type/navigate, file workspace, human takeover, screen sharing |
| **Scheduling** | Cron-like autonomous runs, scheduled harvesting, atomic claim, retries with exponential backoff |
| **Governance** | Allow/deny policy engine, audit trail, AES-256-GCM credentials vault, operator-only secret entry |
| **Memory** | Long-term semantic memory, hybrid search (vectors + BM25), entity graph, knowledge accumulation across sessions |

---

## 📊 Project at a glance

| Metric | Value |
|---|---|
| **Total Rust LOC** | **115,149** (82,218 workspace + 32,931 desktop) |
| **Rust files** | 189 |
| **Crates** | **12** (Cargo workspace, strict DAG, no circular deps) |
| **Tools** | **63** (57 built-in + 6 computer) |
| **Search backends** | **7** — Linkup, Exa, Tavily, Serper, Brave, Parallel.ai, DuckDuckGo |
| **Test annotations** | **1,499** (`#[test]` / `#[tokio::test]` / `#[proptest]`) |
| **Test files** | **23** |
| **Assertions** | **4,202** |
| **Agent roles** | 5 (coordinator, researcher, analyst, verifier, writer) |
| **CRM integrations** | 3 (amoCRM, Bitrix24, HubSpot) |
| **Export formats** | PDF, HTML, JSON, DOCX, Markdown |
| **LLM providers** | OpenAI-compatible (DeepSeek, any OpenAI API) |
| **License** | Elastic License 2.0 |

---

## 🚀 Quick start

```bash
# Build from source (Rust 2021 toolchain required)
cargo build --release

# Run a research query — full pipeline: plan, gather, verify, persist, deliver
./target/release/fathom run "Your query" --output ./results/

# Interactive TUI — live agent tree, token sparklines, session replay
./target/release/fathom tui

# HTTP API server — REST, SSE streaming, Prometheus metrics, dashboard
./target/release/fathom serve --port 8080

# MCP server — expose all 63 tools to external MCP clients (IDE agents, other AI)
./target/release/fathom mcp-serve

# Semantic memory — search, inspect, and manage the knowledge base
./target/release/fathom memory search "CEO email at Acme"
./target/release/fathom memory stats

# Contacts — list, deduplicate, or push to CRM
./target/release/fathom contacts list
./target/release/fathom contacts push-crm

# Durable background jobs — submit, monitor, cancel, rerun async research
./target/release/fathom jobs submit "Analyze market X"

# Manage profiles
./target/release/fathom profiles list
```

Before the first run you need a config file (`~/.fathom/config.toml`) with at least one LLM API key and the search-backend keys you want to use. See **[Getting Started](Getting-Started)** and **[Configuration](Configuration)**.

---

## 🏗️ How it works

1. **Submit** a natural-language task via CLI, TUI, HTTP API, background job, or scheduled cron.
2. **Plan** — a coordinator agent decomposes the task into sub-tasks and spawns hierarchical sub-agents (`spawn_agent` tool).
3. **Execute** — researchers, coders, and outreach agents fan out across search backends, browser automation (CDP), computer use (Playwright), shell execution, code analysis, and OSINT extraction tools — all in parallel.
4. **Verify** — analyst and verifier agents cross-reference findings, check contradictions, and confirm facts against live sources.
5. **Persist** — verified facts, contacts, and notes are absorbed into long-term semantic memory and databases.
6. **Deliver** — the writer produces a report, code, an exported contact list, or a notification — in PDF, HTML, JSON, DOCX, Markdown, or pushed straight to your CRM.

Unlike a single-shot LLM prompt, Fathom treats work as an **ongoing, parallel process**: it plans, branches out across search backends, browser sessions, computer use, and shell commands, cross-references results, and delivers — all while streaming progress to a TUI, an HTTP dashboard, or a background job log.

---

## 🧩 Architecture (12 crates)

Fathom is a modular Cargo workspace. `core` is the foundation (depends on nothing); the dependency graph is a strict **DAG without circular dependencies**, which keeps compilation fast and makes each crate independently testable.

```
┌──────────────────────────────────────────────────────────────────────┐
│                           fathom / CLI                               │
│                        (src/main.rs, clap)                           │
└───────────────┬──────────────────────────────────────────────────────┘
                │  run | tui | serve | mcp-serve | memory | contacts | jobs | profiles
┌───────────────▼──────────────────────────────────────────────────────┐
│                             pr-agent                                 │
│   AgentRuntime loop • Coordinator (plan/fan-out/Goal Mode)           │
│   ToolExecutor (parallelism) • PromptBuilder (3 cache tiers)         │
│   Compaction • Budget • Control plane • Hooks • Resume • DoomLoop    │
└───┬───────────────┬────────────────┬───────────────┬─────────────────┘
    │               │                │               │
┌───▼────┐    ┌─────▼─────┐   ┌──────▼─────┐   ┌─────▼──────┐
│ pr-llm │    │ pr-tools  │   │ pr-memory  │   │ pr-mcp     │
│ LlmProv│    │ 57+6 tools│   │ hybrid     │   │ MCP client │
│ er     │    │ 7 search  │   │ search +   │   │ + server   │
│ trait  │    │ backends  │   │ entity     │   │ (stdio/    │
│ retry  │    │ + guards  │   │ graph      │   │ HTTP/OAuth)│
└────────┘    └───────────┘   └────────────┘   └────────────┘
┌──────────────────────────────────────────────────────────────────────┐
│ pr-persistence : SQLite + PostgreSQL • jobs • sessions • contacts    │
│ pr-server      : Axum REST API • SSE • auth • Prometheus • dashboard │
│ pr-tui         : ratatui tree view • sparklines • replay            │
│ pr-lsp         : Language Server Protocol (editor integration)       │
│ pr-governance  : Policy engine • audit trail • credentials vault    │
│ pr-supervisor  : Computer provisioning • Docker • health checks     │
└──────────────────────────────────────────────────────────────────────┘
```

| Crate | Responsibility |
|---|---|
| `core` | Shared types: IDs (UUID v7), messages, events, findings, config, skills, export, notify, CRM, token counting |
| `llm` | `LlmProvider` trait (`complete()` / `stream()`), OpenAI-compatible DeepSeek provider, retry/backoff |
| `agent` | Agent runtime, coordinator, tool executor, compaction, budget, control plane, hooks, session resume |
| `tools` | 57 built-in tools + 6 computer tools, registry, SSRF guard, injection defense, file history/lock |
| `memory` | Long-term semantic memory: absorb pipeline, hybrid search (vectors + BM25), entity graph, secrets detection |
| `mcp` | Model Context Protocol — client (consume external MCP servers) and server (expose tools via `mcp-serve`) |
| `persistence` | SQLite + PostgreSQL storage, connection pools, durable job scheduler, sessions, contacts |
| `server` | Axum HTTP API: auth, rate limiting, SSE streaming, approvals, metrics, AG-UI, coworker/channel/schedule routes |
| `tui` | ratatui terminal interface: agent tree, token sparklines, live streaming, session replay |
| `lsp` | Language Server Protocol integration — inspect sessions/memory and submit queries from an IDE |
| `governance` | Policy engine, allow/deny rules, immutable audit trail, AES-256-GCM credentials vault |
| `supervisor` | Docker-based computer provisioning, isolated containers per agent, health checks, port management |

**Highlights:**

- **Tool dispatch overhead** ~0.75 µs/call — negligible even in complex tool chains.
- **Read-only tools run concurrently**, write tools serialize; path-overlap detection prevents file collisions.
- **SSRF protection** validates every URL before fetch and re-validates every redirect hop (DNS-rebinding safe).
- **Prompt-injection detection** strips known injection patterns from fetched web content before it reaches the model.
- **Crash recovery**: interrupted sessions are reconstructed from the database and resumed.
- **Governance**: every tool call is authorized against policy; redacted events persisted to immutable audit trail.
- **Credentials vault**: AES-256-GCM encrypted, operator-only secret entry, no secret-input tool in agent registry.

See **[Architecture](Architecture)** for the full crate-by-crate deep dive and the agent-loop diagram.

---

## 🛠️ Key features

1. **Hierarchical sub-agents** — a tree of agents runs in parallel over a `JoinSet` runtime, coordinated by a broadcast event bus. Depth-limited spawning prevents runaway recursion.
2. **7 search backends, one interface** — Linkup, Exa, Tavily, Serper, Brave, Parallel.ai, DuckDuckGo behind a single `web_search` tool. *Hybrid mode* queries all backends and dedupes/ranks; *Smart mode* picks the optimal backend per query type.
3. **OSINT / lead generation** — extract emails, phones, social profiles, company info, and roles; deduplicated contact DB (SQLite/PostgreSQL); CRM push to amoCRM, Bitrix24, HubSpot; **Goal Mode** gap-filling rounds with an LLM judge.
4. **63 tools (57 built-in + 6 computer)** — web, filesystem, shell, code analysis (AST), OSINT, memory, data, vision, git, PDF, REPL (Python/Node), contacts, agent control, computer use — all with typed JSON schemas.
5. **Computer use (Playwright)** — operate a real browser via accessibility-tree snapshots, click/type/navigate, screen streaming, human takeover, isolated Docker containers per agent.
6. **Governance & safety** — policy engine (allow/deny rules), immutable audit trail, AES-256-GCM encrypted credentials vault, operator-only secret entry.
7. **Coworkers & schedules** — persistent autonomous worker profiles, cron-like schedules, atomic claim, notification channels.
8. **Long-term semantic memory** — hybrid search (vector similarity + BM25 + reciprocal rank fusion), absorb pipeline (dedup, supersedes/contradicts chains, secret detection, entity extraction), entity graph with typed relationships.
9. **Durable background jobs** — SQLite-backed, survive restarts, retried with exponential backoff; full lifecycle tracking + HTTP API.
10. **MCP client & server** — consume external MCP tools over stdio/HTTP/OAuth2, or expose Fathom's whole toolbox to any MCP host.
11. **HTTP API + dashboard** — Axum REST API with API-key/JWT auth, rate limiting, SSE streaming, AG-UI events, mid-run steering, approval and Q&A endpoints, Prometheus metrics, coworker/channel/schedule/credentials routes, computer relay, built-in Astro dashboard.
12. **TUI (ratatui)** — interactive agent tree, token sparklines, live streaming, session replay, color-coded roles.
13. **Context management** — CJK-aware token counting (tiktoken cl100k_base), tool-output truncation, Hermes-style compaction, per-session token budgets with "economy mode", stall detection and kill.
14. **Notifications & observability** — configurable notification channels (webhook, email, Telegram), replay endpoints, observability summary, session metrics.

See **[Features](Features)** for the full write-up of all features.

---

## 📊 Performance highlights

| Measurement | Result |
|---|---|
| Tool dispatch overhead (batched) | ~0.75 µs/call |
| ToolCall args serde round-trip | ~752 ns |
| I/O batch speedup (tokio tasks) | **3.06×** vs sequential |
| CPU batch speedup (tokio tasks) | **3.78×** vs sequential |
| Feed parsing throughput | **1,077,586 items/s** |
| HTML selector throughput | 245–531k rows/s |
| `code_symbols` (240 files) | 7.2 ms |
| `repo_map` (240 files) | 34.2 ms |
| Memory absorb | 94–1020 µs/fact |
| Memory hybrid search @ 1K | 1.6–2.3 ms |
| Memory digest | ~4.8 ms |

Full benchmark methodology and results: **[Benchmarks](Benchmarks)**.

---

## 🤖 Agent roles

| Role | Description | Can spawn children? |
|------|-------------|-------------------|
| `coordinator` | Plans the research strategy, decomposes the query into sub-tasks, delegates to researchers, synthesizes the final output. The brain of the operation. | Yes (fan-out) |
| `researcher` | Executes searches across backends, scrapes pages, runs browser automation, gathers raw data. Owns a focused sub-task. | Yes (depth-limited) |
| `analyst` | Cross-references findings from multiple researchers, identifies contradictions, enriches entities, produces structured observations. | Yes (depth-limited) |
| `verifier` | Fact-checks claims against live sources and memory, flags unverifiable statements, assigns confidence scores. | No |
| `writer` | Produces the final deliverable — PDF, HTML, JSON, DOCX, or Markdown — with citations and an executive summary. | No |

---

## 📚 Wiki contents

The official documentation, all self-contained in these pages:

| Page | What you'll find |
|---|---|
| **[Getting Started](Getting-Started)** | Installation, prerequisites, first run, minimal config |
| **[CLI Reference](CLI-Reference)** | Every `fathom` command and flag |
| **[Architecture](Architecture)** | Crates, agent loop, coordinator flow, data flow, message bus |
| **[Features](Features)** | All major subsystems in detail |
| **[Configuration](Configuration)** | Full config reference — LLM, memory, tools, server, governance, computer |
| **[Tools](Search-Backends)** ⚠️ | Search backends deep dive — 7 providers, hybrid vs smart mode |
| **[TUI Guide](TUI-Guide)** | Keyboard shortcuts, agent tree, replay, detach/reattach |
| **[HTTP API](HTTP-API)** | REST endpoints, auth, SSE streaming, steering, approvals, metrics, computers, credentials, coworkers |
| **[Memory](Memory)** | Absorb pipeline, hybrid search, entity graph, GC |
| **[OSINT & Lead Generation](OSINT-Lead-Generation)** | Extraction, verification, Goal Mode, CRM push |
| **[Background Jobs](Background-Jobs)** | Durable job scheduler, retries, HTTP job API |
| **[MCP Integration](MCP-Integration)** | MCP client & server, transports, exposing tools |
| **[Benchmarks](Benchmarks)** | Performance results and methodology |
| **[Changelog](Changelog)** | Version history and release notes |
| **[Troubleshooting](Troubleshooting)** | Common problems and fixes |
| **[Roadmap](Roadmap)** | What's planned next |

---

## 📖 Where to go next

- **New to Fathom?** Start with **[Getting Started](Getting-Started)**, then run the OSINT example above.
- **Want the big picture?** Read **[Architecture](Architecture)**.
- **Building a toolchain or integration?** See **[HTTP API](HTTP-API)** and **[MCP Integration](MCP-Integration)**.
- **Automating lead capture?** Go straight to **[OSINT & Lead Generation](OSINT-Lead-Generation)** and **[Background Jobs](Background-Jobs)**.
- **Deploying an autonomous worker?** See **[Computer Use](Features#12-computer-use-playwright)** and **[Governance & Safety](Features#13-governance--safety)**.

*Fathom — universal autonomous AI worker, in one binary. ✨*