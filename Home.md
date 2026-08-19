# Fathom 🧭

**Fathom is an autonomous research agent written in Rust** — built for OSINT, lead generation, and deep-dive analysis. You give it a natural-language query; it decomposes that query into sub-tasks, spawns a **tree of hierarchical sub-agents** (coordinators, researchers, analysts, verifiers, writers), fans them out across **7 search backends** and browser automation, cross-references and fact-checks the results, stores verified knowledge in **long-term semantic memory**, and finally writes a structured report in PDF, HTML, JSON, DOCX, or Markdown.

> Sub-agents spawn sub-agents. Coordinators plan, researchers gather, analysts cross-reference, verifiers fact-check, writers produce output. All in one binary.

Unlike a single-shot LLM prompt, Fathom treats research as an **ongoing, parallel process**: it plans, branches out across search backends and browser sessions, cross-references findings, fact-checks them against memory and live sources, and delivers — all while streaming progress to a TUI, an HTTP dashboard, or a background job log. Everything is memory-backed, so knowledge accumulates between runs.

---

## ✨ Project at a glance

| Metric | Value |
|---|---|
| **Total Rust LOC** | **72,031** (67,588 source + 4,443 tests) |
| **Rust files** | 141 |
| **Crates** | **10** (Cargo workspace, strict DAG, no circular deps) |
| **Tools** | **46** built-in + 5 browser (CDP) |
| **Search backends** | **7** — Linkup, Exa, Tavily, Serper, Brave, Parallel.ai, DuckDuckGo |
| **Test annotations** | **204** (`#[test]` / `#[tokio::test]` / `#[proptest]`) |
| **Test files** | **22** |
| **Assertions** | **3,735** |
| **Agent roles** | 5 (coordinator, researcher, analyst, verifier, writer) |
| **CRM integrations** | 3 (amoCRM, Bitrix24, HubSpot) |
| **Export formats** | PDF, HTML, JSON, DOCX, Markdown |
| **LLM providers** | OpenAI-compatible (DeepSeek, any OpenAI API) |
| **License** | MIT |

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

# MCP server — expose all 46 tools to external MCP clients (IDE agents, other AI)
./target/release/fathom mcp-serve

# Semantic memory — search, inspect, and manage the knowledge base
./target/release/fathom memory search "CEO email at Acme"
./target/release/fathom memory stats

# Contacts — list, deduplicate, or push to CRM
./target/release/fathom contacts list
./target/release/fathom contacts push-crm

# Durable background jobs — submit, monitor, cancel, rerun async research
./target/release/fathom jobs submit "Analyze market X"
```

Before the first run you need a config file (`~/.fathom/config.toml`) with at least one LLM API key and the search-backend keys you want to use. See **[Getting Started](Getting-Started)** and **[Configuration](Configuration)**.

### One-command OSINT example

```bash
./target/release/fathom run \
  "Find contacts of executives (CEO, CTO) at IT companies in Moscow. \
   Extract emails, phones, LinkedIn profiles." \
  --output ./leads/
```

That single command triggers the whole pipeline: the coordinator decomposes the request into per-company research tasks, researchers query multiple search backends for each company's executive listings, OSINT tools extract emails/phones/LinkedIn URLs from discovered pages, verification tools validate the results, and validated contacts are saved to the deduplicated contact database under `./leads/`. Run `contacts push-crm` afterwards to push everything to amoCRM, Bitrix24, or HubSpot — or enable **Goal Mode** so Fathom iterates until every requested field is filled in.

---

## 🏗️ How it works

1. **Submit** a natural-language query via CLI, TUI, HTTP API, or background job.
2. **Plan** — a coordinator agent decomposes the query into sub-tasks and spawns hierarchical sub-agents (`spawn_agent` tool).
3. **Gather** — researchers fan out across 7 search backends, browser automation (headless Chromium via CDP), and OSINT extraction tools in parallel.
4. **Verify** — analyst and verifier agents cross-reference findings, check contradictions, and confirm facts against live sources.
5. **Persist** — verified facts are absorbed into long-term semantic memory and the deduplicated contact database.
6. **Deliver** — the writer produces the final report in PDF, HTML, JSON, DOCX, or Markdown, optionally pushed to your CRM.

Each agent runs as an async tokio task in a `JoinSet`-based runtime; agents communicate over a **broadcast message bus** of typed events (plans, findings, errors, completions) that the TUI and HTTP SSE endpoints subscribe to in real time.

---

## 🧩 Architecture (10 crates)

Fathom is a modular Cargo workspace. `core` is the foundation (depends on nothing); the dependency graph is a strict **DAG without circular dependencies**, which keeps compilation fast and makes each crate independently testable.

```
┌──────────────────────────────────────────────────────────────────────┐
│                           fathom / CLI                               │
│                        (src/main.rs, clap)                           │
└───────────────┬──────────────────────────────────────────────────────┘
                │  run | tui | serve | mcp-serve | memory | contacts | jobs
┌───────────────▼──────────────────────────────────────────────────────┐
│                             pr-agent                                 │
│   AgentRuntime loop • Coordinator (plan/fan-out/Goal Mode)           │
│   ToolExecutor (parallelism) • PromptBuilder (3 cache tiers)         │
│   Compaction • Budget • Control plane • Hooks • Resume • DoomLoop    │
└───┬───────────────┬────────────────┬───────────────┬─────────────────┘
    │               │                │               │
┌───▼────┐    ┌─────▼─────┐   ┌──────▼─────┐   ┌─────▼──────┐
│ pr-llm │    │ pr-tools  │   │ pr-memory  │   │ pr-mcp     │
│ LlmProv│    │ 46+5 tools│   │ hybrid     │   │ MCP client │
│ er     │    │ 7 search  │   │ search +   │   │ + server   │
│ trait  │    │ backends  │   │ entity     │   │ (stdio/    │
│ retry  │    │ + guards  │   │ graph      │   │ HTTP/OAuth)│
└────────┘    └───────────┘   └────────────┘   └────────────┘
┌──────────────────────────────────────────────────────────────────────┐
│ pr-persistence : SQLite + PostgreSQL • jobs • sessions • contacts    │
│ pr-server      : Axum REST API • SSE • auth • Prometheus • dashboard │
│ pr-tui         : ratatui tree view • sparklines • replay            │
│ pr-lsp         : Language Server Protocol (editor integration)       │
└──────────────────────────────────────────────────────────────────────┘
```

| Crate | Responsibility |
|---|---|
| `core` | Shared types: IDs (UUID v7), messages, events, findings, config, skills, export, notify, CRM, token counting |
| `llm` | `LlmProvider` trait (`complete()` / `stream()`), OpenAI-compatible DeepSeek provider, retry/backoff |
| `agent` | Agent runtime, coordinator, tool executor, compaction, budget, control plane, hooks, session resume |
| `tools` | 46 built-in tools + 5 browser tools, registry, SSRF guard, injection defense, file history/lock |
| `memory` | Long-term semantic memory: absorb pipeline, hybrid search (vectors + BM25), entity graph, secrets detection |
| `mcp` | Model Context Protocol — client (consume external MCP servers) and server (expose tools via `mcp-serve`) |
| `persistence` | SQLite + PostgreSQL storage, connection pools, durable job scheduler, sessions, contacts |
| `server` | Axum HTTP API: auth, rate limiting, SSE streaming, approvals, metrics, Astro dashboard |
| `tui` | ratatui terminal interface: agent tree, token sparklines, live streaming, session replay |
| `lsp` | Language Server Protocol integration — inspect sessions/memory and submit queries from an IDE |

**Highlights:**

- **Tool dispatch overhead** ~0.75 µs/call — negligible even in complex tool chains.
- **Read-only tools run concurrently**, write tools serialize; path-overlap detection prevents file collisions.
- **SSRF protection** validates every URL before fetch and re-validates every redirect hop (DNS-rebinding safe).
- **Prompt-injection detection** strips known injection patterns from fetched web content before it reaches the model.
- **Crash recovery**: interrupted sessions are reconstructed from the database and resumed.

See **[Architecture](Architecture)** for the full crate-by-crate deep dive and the agent-loop diagram.

---

## 🛠️ Key features

1. **Hierarchical sub-agents** — a tree of agents runs in parallel over a `JoinSet` runtime, coordinated by a broadcast event bus. Depth-limited spawning prevents runaway recursion.
2. **7 search backends, one interface** — Linkup, Exa, Tavily, Serper, Brave, Parallel.ai, DuckDuckGo behind a single `web_search` tool. *Hybrid mode* queries all backends and dedupes/ranks; *Smart mode* picks the optimal backend per query type (news, company, academic, technical).
3. **OSINT / lead generation** — extract emails, phones, social profiles, company info, and roles; deduplicated contact DB (SQLite/PostgreSQL); CRM push to amoCRM, Bitrix24, HubSpot; **Goal Mode** gap-filling rounds with an LLM judge.
4. **46 tools (+5 browser)** — web, filesystem, shell, code analysis (AST), OSINT, memory, data, vision, git, PDF, REPL (Python/Node), contacts, and agent control — all with typed JSON schemas.
5. **Long-term semantic memory** — hybrid search (vector similarity + BM25 + reciprocal rank fusion), absorb pipeline (dedup, supersedes/contradicts chains, secret detection, entity extraction), entity graph with typed relationships.
6. **Durable background jobs** — SQLite-backed, survive restarts, retried with exponential backoff; full lifecycle tracking + HTTP API.
7. **MCP client & server** — consume external MCP tools over stdio/HTTP/OAuth2, or expose Fathom's whole toolbox to any MCP host.
8. **HTTP API + dashboard** — Axum REST API with API-key/JWT auth, rate limiting, SSE streaming, mid-run steering, approval and Q&A endpoints, Prometheus metrics, built-in Astro dashboard at `localhost:8080/dashboard`.
9. **TUI (ratatui)** — interactive agent tree, token sparklines, live streaming, session replay, color-coded roles.
10. **Context management** — CJK-aware token counting (tiktoken cl100k_base), tool-output truncation, Hermes-style compaction, per-session token budgets with "economy mode", stall detection and kill.

See **[Features](Features)** for the full write-up of all ten.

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
| **[Features](Features)** | The ten major subsystems in detail |
| **[Configuration](Configuration)** | Full config reference — LLM, memory, tools, server, TTLs |
| **[Tools](Search-Backends)** ⚠️ | Search backends deep dive — 7 providers, hybrid vs smart mode |
| **[TUI Guide](TUI-Guide)** | Keyboard shortcuts, agent tree, replay, detach/reattach |
| **[HTTP API](HTTP-API)** | REST endpoints, auth, SSE streaming, steering, approvals, metrics |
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

*Fathom — autonomous research, in one binary. ✨*