# Architecture

Fathom is a modular, 12-crate Rust workspace powering a hierarchical sub-agent research engine. The core is built around an async agent loop on `tokio` with a broadcast-channel event bus, a pluggable tool execution pipeline, and a coordinator that decomposes work across sub-agents. Every component is designed for observability, crash recovery, and graceful degradation.

---

## Table of Contents

- [Workspace Overview](#workspace-overview)
- [Crate Dependency Graph](#crate-dependency-graph)
- [Agent Loop Lifecycle](#agent-loop-lifecycle)
- [Coordinator-Subagent Interaction](#coordinator-subagent-interaction)
- [Message Bus (Broadcast Channels)](#message-bus-broadcast-channels)
- [Tool Execution Pipeline](#tool-execution-pipeline)
- [Streaming Paths](#streaming-paths)
- [Persistence Layer](#persistence-layer)
- [Context Management](#context-management)
- [Stall Detection](#stall-detection)
- [Approval Flow](#approval-flow)
- [IPC (Multi-Process Mode)](#ipc-multi-process-mode)
- [MCP Integration](#mcp-integration)
- [How Components Connect](#how-components-connect)

---

## Workspace Overview

```
fathom/
├── crates/
│   ├── core/          # Fundamental types and domain logic (zero dependencies)
│   ├── llm/           # LLM provider abstraction trait
│   ├── agent/         # Agent runtime, coordinator, control plane
│   ├── tools/         # 57 built-in tools + 6 computer tools
│   ├── memory/        # Long-term semantic memory + entity graph
│   ├── mcp/           # Model Context Protocol (client + server)
│   ├── persistence/   # Data storage (SQLite, PostgreSQL, jobs)
│   ├── server/        # Axum HTTP API server
│   ├── tui/           # Ratatui terminal interface
│   ├── lsp/           # Language Server Protocol (editor integration)
│   ├── governance/    # Policy engine, audit trail, credentials vault
│   └── supervisor/    # Computer provisioning, Docker, health checks
└── src/main.rs        # CLI entry point (clap-based routing)
```

### Crate Responsibilities

| Crate | Purpose |
|-------|---------|
| **core** | Shared types, configuration, error types, domain models (`SessionId`, `AgentId`, `Message`, `ToolCall`, `AgentEvent`, `Finding`, `AppConfig`). Every other crate imports from `core`. |
| **llm** | `LlmProvider` trait — single abstraction for all LLM providers. `complete()` and `stream()` methods. Built-in `DeepSeekProvider` with retry, streaming fallback, and response size limits. |
| **agent** | Heart of the system. Contains `AgentRuntime` (main loop), `Coordinator` (session orchestration), `CompactionEngine` (context compression), `PromptBuilder` (3-tier caching), `ToolExecutor` (parallel dispatch), `DoomLoopDetector`, `ProcessManager` (multi-process), `SessionResumer`, and lifecycle hooks. 14 modules total. |
| **tools** | 57 tools implementing the `Tool` trait. Categories: web search (7 backends), files, shell, computer (CDP-based browser), vision, git, PDF, REPL (Python/Node), OSINT/extraction, verification, enrichment, memory, git, code analysis, control plane. |
| **memory** | Long-term semantic memory (mem0/Memora model). SQLite-backed with FTS5, embeddings (384d vectors), typed entity graph, append-only versioning, hybrid search, and digest generation. |
| **mcp** | Model Context Protocol client (stdio + HTTP transports, OAuth, dynamic tool discovery) and server (`fathom mcp-serve`). Bridge layer wraps remote MCP tools as `Tool` trait implementations. |
| **persistence** | SQLite (WAL mode, 4-connection pool) for sessions/agents/messages/findings. PostgreSQL backend for contacts. `JobsDb` for durable background jobs. `SessionHistory` for browsing past runs. |
| **server** | Axum HTTP API — 20+ endpoints for session lifecycle, SSE streaming, control plane (steer, answer, approve), jobs, contacts, memory, Prometheus metrics, and embedded dashboard. |
| **tui** | Ratatui terminal interface — agent tree, streaming output, event log, thinking panel, memory/jobs panels, operator input for questions and approvals. |
| **lsp** | Language Server Protocol integration — auto-detection and installation of language servers, LLM-facing tool adapter for IDE-based agent interaction. |
| **governance** | Policy engine, allow/deny rules, immutable audit trail, AES-256-GCM encrypted credentials vault |
| **supervisor** | Docker-based computer provisioning, isolated containers per agent, health checks, port management |

---

## Crate Dependency Graph

```
core  ←──  llm  ←──  agent  ←──  server
  ↑          ↑          ↑           ↑
  └── tools ─┴── mcp ───┴── tui ────┘
       ↑          └── persistence ──┘
       └── memory ──┘ (depends on core + llm)
       └── governance ──┘ (depends on core)
       └── supervisor ──┘ (depends on core + agent)
```

```
                    ┌──────────────────────────────┐
                    │          core                 │
                    │  (ids, message, event,        │
                    │   config, error, token,       │
                    │   finding, memory, skill,     │
                    │   export, notify, crm)        │
                    └──────┬───────┬───────┬───────┘
                           │       │       │
              ┌────────────┘       │       └────────────┐
              ▼                    ▼                     ▼
        ┌──────────┐       ┌──────────────┐      ┌──────────┐
        │   llm    │       │    tools     │      │  memory  │
        │(provider │       │(63 tools —  │      │(semantic │
        │  trait)  │       │ 57 built-in │      │  store)  │
        │          │       │ +6 computer)│      │          │
        └────┬─────┘       └──────┬───────┘      └────┬─────┘
             │                    │                    │
             └──────────┬─────────┴────────────────────┘
                        ▼
                 ┌──────────────┐
                 │    agent     │
                 │(runtime,     │
                 │ coordinator, │
                 │ compaction,  │
                 │ tool_exec,   │
                 │ ipc, hooks)  │
                 └──┬───────┬───┘
                    │       │
          ┌─────────┘       └──────────┐
          ▼                            ▼
   ┌──────────┐                 ┌──────────────┐
   │  server  │                 │     tui      │
   │(HTTP API)│                 │ (terminal UI)│
   └────┬─────┘                 └──────┬───────┘
        │                             │
        └──────────┬──────────────────┘
                   ▼
            ┌──────────────┐
            │ persistence  │
            │(SQLite/      │
            │ PostgreSQL)  │
            └──────────────┘

     ┌──────────┐
     │   mcp    │
     │(client + │
     │ server)  │──────► bridges tools to/from external MCP servers
     └──────────┘

     ┌──────────┐
     │   lsp    │
     │(editor   │──────► IDE integration via LSP protocol
     │  plugin) │
     └──────────┘
```

`core` depends on nothing — it is the foundation. `agent` combines `llm`, `tools`, `memory`, and `persistence`. The dependency graph is a strict **DAG** with no circular dependencies, keeping compilation fast and making each crate independently testable.

---

## Agent Loop Lifecycle

The agent loop is the core of the system, implemented in `crates/agent/src/runtime.rs`. Each `AgentRuntime` instance represents one LLM agent operating in its own "think → call tool → get result → loop" cycle.

```
┌─────────────────────────────────────────────────────┐
│ 1. Build system prompt (3 cache tiers: stable →     │
│    context → volatile; inject memory digest for     │
│    depth-0)                                         │
│ 2. Check doom loop (3 consecutive identical calls)  │
│ 3. Estimate tokens (tiktoken BPE) → compact if      │
│    exceeds context_window × compact_threshold       │
│ 4. Call LLM (stream → deltas into events; tool      │
│    calls assembled from fragments; fallback to      │
│    complete() on stream failure)                    │
│ 5. Gates: role deny → approval (approval_tools)     │
│    → PreToolUse hooks                               │
│ 6. If tool_calls → execute (parallel-safe reads     │
│    concurrently, writes serialize)                  │
│    ├─ question → operator response (oneshot)        │
│    ├─ spawn_agent → child agents (JoinSet)          │
│    ├─ autosave contacts + absorb findings           │
│    └─ truncate results, append to messages          │
│ 7. Loop until no tool_calls or max_iterations       │
│ 8. Return AgentOutput (summary, tokens, findings)   │
└─────────────────────────────────────────────────────┘
```

### Step-by-Step Detail

**Step 1 — Prompt Construction (`PromptBuilder`)**

The `PromptBuilder` assembles three tiers, inspired by the Hermes cache-stable architecture:

- **Tier 1 — Stable**: Identity, role description, general instructions, output format rules. These change rarely and are likely already cached by the LLM provider.
- **Tier 2 — Context**: Environment info (cwd, platform, model name, date, timezone). Stable within a session but changes across sessions.
- **Tier 3 — Volatile**: Tools list (with schemas), loaded skills, memory digest, conversation history. Changes every turn.

For depth-0 agents, a memory digest is injected from the long-term memory store — a deterministic aggregator of relevant facts, open TODOs, and recent records with real IDs the agent can verify via `memory_search`.

**Step 2 — Doom Loop Check**

The `DoomLoopDetector` compares the incoming tool call signature (name + hash of args) against the last N calls. Three consecutive identical calls trigger a "nudge" (first offense) or full agent stop (second offense). The `hash_args` function uses `serde_json::Value`'s sorted-key serialization so semantically identical arguments produce the same hash regardless of insertion order.

**Step 3 — Token Estimation**

Uses `tiktoken` cl100k_base BPE encoding for accurate counting. Falls back to a CJK-aware heuristic when the model is not in the tiktoken registry. If `estimated_tokens >= context_window × compact_threshold` (default 50%), the compaction engine kicks in.

**Step 4 — LLM Call**

The runtime calls `stream()` on the active provider. Every text delta is forwarded to the event bus as `LlmStreamChunk` events (consumed by TUI and HTTP SSE endpoints). Tool-call fragments are assembled incrementally — if the model emits a partial tool call (function name first, then arguments), the runtime collects fragments until the call is complete. If streaming fails mid-response, the runtime falls back to `complete()`.

**Step 5 — Gates**

Before any tool call is executed, it passes through three gates in order:

1. **Role deny** — per-role deny lists from `[agent] deny_tools` config (e.g., a `researcher` may not run `shell`)
2. **Approval** — tools listed in `[agent] approval_tools` require operator approval before execution
3. **PreToolUse hooks** — subprocess hooks that can deny the call with a reason

**Step 6 — Tool Execution**

The `ToolExecutor` partitions calls into parallel-safe and sequential groups:

- **Parallel-safe** (read-only): web searches, fetches, file reads, glob, grep, OSINT lookups, memory reads — executed concurrently via `futures::future::join_all` or `tokio::spawn`
- **Sequential** (write/state): file writes, edits, shell commands, browser automation, git operations, `spawn_agent`, `question` — executed one at a time, in order

Path-overlap detection serializes file tools operating on the same path. Cascading cancellation: when a shell tool fails, all sibling tool calls in the same batch are cancelled with a clear error message.

**Step 7 — Loop**

The runtime repeats until the model produces no tool calls, or `max_iterations` (configurable, default 50) is reached. Each iteration appends the tool results to the message list and rebuilds the volatile prompt tier.

**Step 8 — Return**

The final text response is returned as `AgentOutput`, along with total token usage, descendant token usage, structured findings, and an `aborted` flag.

---

## Coordinator-Subagent Interaction

The `Coordinator` (in `crates/agent/src/coordinator.rs`) orchestrates the full multi-agent research session. It manages the lifecycle from query decomposition to final report synthesis.

```
Query
  │
  ▼
Plan (LLM decomposes into 2-5 sub-tasks; subtasks in DB)
  │
  ▼
Fan-out (spawn sub-agents: JoinSet or ProcessManager)
  │  ├── AgentRuntime (researcher) ── tools ──► web_search, extract_contacts
  │  ├── AgentRuntime (researcher) ── tools ──► parse_corporate_site, enrich_person
  │  └── AgentRuntime (analyst)    ── tools ──► file_read, python_exec
  │
  ▼
Collect results (budget-capped summaries; spill-to-disk)
  │
  ▼
Reflection (LeadGen: gap-round when contacts < target)
  │
  ▼
Goal Mode (up to replan_rounds rounds):
  LLM judge compares result against goal →
  new gap-filling sub-tasks for specific gaps
  │
  ▼
Synthesize (LLM merges findings into coherent report)
  │
  ▼
Write output (index.md, summary.md, findings/) +
  absorb results into long-term memory
  │
  ▼
Export (PDF/HTML/JSON/DOCX) + Notify (webhook/email/Telegram) + CRM sync
```

### Coordinator Lifecycle in Detail

**1. Planning** — The coordinator agent (role `AgentRole::Coordinator`) receives the user query and decomposes it into 2–5 self-contained sub-tasks using the LLM. Each sub-task is persisted to the database with metadata (role, parent, status, depth). The planner outputs JSON; if JSON parsing fails, it falls back to a single monolithic task.

**2. Fan-out** — Sub-agents are spawned either as in-process tokio tasks (default) or as separate OS processes (when `use_multiprocess = true`). Each sub-agent gets its own `AgentRuntime` with a fresh prompt, the sub-task description, and a cancellation token shared with the parent. The fan-out uses `tokio::task::JoinSet` for concurrent collection with bounded concurrency.

**3. Collection** — As sub-agents complete, their results are budget-capped by `ResultBudget`: each result is truncated to a fair share of the parent's available context window, and the full text is spilled to disk. The parent receives a summary + a spill path for retrieval.

**4. Reflection** — For lead-generation tasks, the coordinator runs a gap analysis: if the collected contacts fall short of the target, it spawns additional gap-filling sub-agents with refined queries.

**5. Goal Mode** — The coordinator compares the accumulated results against the original goal using an LLM judge. If gaps remain, it spawns new sub-tasks targeting specific missing information. This repeats up to `replan_rounds` (default 3, configurable).

**6. Synthesis** — All findings are merged into a structured report. The coordinator writes markdown files to the output directory, absorbs contacts and findings into long-term memory, and triggers the export/notification pipeline.

**7. Stall monitoring** — A background task monitors sub-agent progress via timestamps. If a sub-agent hasn't sent an event within `warn_secs` (configurable, default 450s), a warning is logged. If it exceeds `kill_secs` (default 1200s), the sub-agent is cancelled.

### Sub-Agent Lifecycle

```
┌─────────────────────────────────────────────────┐
│  Coordinator                                    │
│  ┌───────────────────────────────────────────┐  │
│  │ 1. plan() → sub_tasks (LLM decomposition) │  │
│  │ 2. spawn_researchers(sub_tasks)           │  │
│  │    ├─ build_researcher() → AgentRuntime    │  │
│  │    ├─ tokio::select! {                     │  │
│  │    │   run() || token.cancelled()          │  │
│  │    │ }                                     │  │
│  │    └─ collect via JoinSet                  │  │
│  │ 3. synthesize(findings) → report           │  │
│  │ 4. write_output() + finalize()             │  │
│  └───────────────────────────────────────────┘  │
│                                                  │
│  ┌─ AgentRuntime (researcher) ─────────────────┐ │
│  │  build_system_prompt()                      │ │
│  │  loop {                                      │ │
│  │    LLM call → parse tool_calls              │ │
│  │    for each tool_call:                      │ │
│  │      check doom_loop                        │ │
│  │      check role permission                  │ │
│  │      check pre-tool hooks                   │ │
│  │      execute tool (parallel batch)          │ │
│  │      check post-tool hooks                  │ │
│  │      autosave contacts                      │ │
│  │      harvest findings                       │ │
│  │      truncate + append to messages          │ │
│  │    if spawn_agent: collect, run batch       │ │
│  │  }                                          │ │
│  │  return AgentOutput                         │ │
│  └────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘
```

### Agent Roles

| Role | Purpose | Can Spawn? | Denied Tools Example |
|------|---------|------------|---------------------|
| `coordinator` | Planning, delegation, synthesis | Yes (depth-limited) | `shell`, `git_push` |
| `researcher` | Web search, scraping, extraction | Limited | `save_contacts` |
| `analyst` | Cross-reference, patterns, contradictions | Limited | `shell` |
| `verifier` | Fact-checking against live sources | No | `shell`, `git_push` |
| `writer` | Report generation | No | `shell`, `spawn_agent` |

---

## Message Bus (Broadcast Channels)

The event bus is the central nervous system of Fathom. Every component publishes and subscribes to `AgentEvent` via a `tokio::sync::broadcast` channel.

```
                    ┌──────────────────────┐
                    │   broadcast::Sender   │
                    │   (capacity: 1024)    │
                    └──────────┬───────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
          ▼                    ▼                    ▼
   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
   │ AgentRuntime │   │  Coordinator │   │  Persistence │
   │ (publishes)  │   │ (publishes)  │   │ (subscribes) │
   │              │   │              │   │              │
   │ • ToolCall   │   │ • AgentSpawn │   │ writes to DB │
   │ • LlmStream  │   │ • AgentDone  │   │              │
   │ • Question   │   │ • Session*   │   │              │
   │ • Approval   │   │              │   │              │
   └──────────────┘   └──────────────┘   └──────────────┘
          │                    │                    │
          └────────────────────┼────────────────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
          ▼                    ▼                    ▼
   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
   │    Server    │   │     TUI      │   │   Stall      │
   │(SSE clients) │   │ (live view)  │   │   Monitor    │
   └──────────────┘   └──────────────┘   └──────────────┘
```

### Event Types (`AgentEvent`)

| Event | Emitted By | Purpose |
|-------|-----------|---------|
| `SessionStarted` / `SessionCompleted` / `SessionFailed` | Coordinator | Session lifecycle |
| `AgentSpawned` / `AgentCompleted` / `AgentFailed` | Coordinator | Agent lifecycle |
| `AgentStateChanged { state }` | AgentRuntime | State transitions (Planning, Researching, Analyzing, Synthesizing, Writing, Complete) |
| `ToolCallStarted` / `ToolCallCompleted` | AgentRuntime | Tool execution tracking |
| `LlmStreamChunk { content }` | AgentRuntime | Real-time LLM output streaming |
| `QuestionAsked { request_id, question }` | AgentRuntime | Operator question via `question` tool |
| `ApprovalRequested { request_id, tool, args }` | AgentRuntime | Operator approval for side-effect tools |
| `FindingDiscovered` | AgentRuntime | Structured finding |

### Error Handling for Slow Subscribers

The broadcast channel is bounded (capacity 1024). If a slow subscriber (e.g., a lagging TUI render or HTTP SSE client) can't keep up, the oldest event is dropped. This ensures a slow subscriber **never blocks the agent loop** — the system degrades gracefully by losing old events rather than stalling.

---

## Tool Execution Pipeline

The tool execution pipeline is implemented in `crates/agent/src/tool_executor.rs` and `crates/tools/src/registry.rs`.

```
Tool Call from LLM
        │
        ▼
┌─────────────────────────────────────────────────┐
│ 1. Doom Loop Detection                           │
│    3 consecutive identical calls → nudge/stop    │
├─────────────────────────────────────────────────┤
│ 2. Role Permission Gate                          │
│    denied_tools.contains(name) → deny            │
├─────────────────────────────────────────────────┤
│ 3. PreToolUse Hooks                              │
│    subprocess JSON verdict → allow/deny          │
├─────────────────────────────────────────────────┤
│ 4. Tool Execution (parallel or sequential)       │
│    ┌─────────────────────────────────────────┐   │
│    │ Parallel-safe (read-only):              │   │
│    │ web_search, web_fetch, file_read, glob, │   │
│    │ grep, OSINT, memory_search, ...         │   │
│    │ → join_all or tokio::spawn              │   │
│    ├─────────────────────────────────────────┤   │
│    │ Sequential (write/state):               │   │
│    │ file_write, file_edit, shell, git_*,    │   │
│    │ spawn_agent, question, memory_absorb    │   │
│    │ → one at a time, in order               │   │
│    └─────────────────────────────────────────┘   │
├─────────────────────────────────────────────────┤
│ 5. PostToolUse Hooks                             │
│    subprocess returns extra context → append     │
├─────────────────────────────────────────────────┤
│ 6. Autosave Contacts                             │
│    extract_contacts / find_leads → ContactDb     │
├─────────────────────────────────────────────────┤
│ 7. Harvest Findings (structured)                 │
│    → Finding records with source attribution     │
├─────────────────────────────────────────────────┤
│ 8. Truncation + Turn Budget                      │
│    per-tool 50KB/2000 lines, per-turn 200KB      │
│    spill-to-disk for oversized results           │
├─────────────────────────────────────────────────┤
│ 9. Append to Message History                     │
│    + save to DB                                  │
└─────────────────────────────────────────────────┘
```

### Tool Registry

```
ToolRegistry
├── HashMap<String, Arc<dyn Tool>>
│
├── with_builtins() → registers all 63 tools (57 built-in + 6 computer)
│
├── register(name, Arc<dyn Tool>)
│   └── MCP bridge: namespaced as mcp__{server}__{tool}
│
├── get(name) → Option<&Arc<dyn Tool>>
│
├── list_schemas() → Vec<ToolSchema>
│   └── Used by PromptBuilder and MCP server
│
└── execute(name, args, ctx) → ToolOutput
    └── Unknown tool → ToolOutput::err("Unknown tool: ...")
```

### Tool Schema

```rust
pub struct ToolSchema {
    pub name: String,              // Unique tool name
    pub description: String,       // LLM-facing description
    pub parameters: serde_json::Value, // JSON Schema (auto-generated via schemars)
}
```

### ToolContext

Every tool execution receives a shared `ToolContext` providing access to all subsystems:

| Field | Type | Purpose |
|-------|------|---------|
| `working_dir` | `PathBuf` | Working directory for file ops |
| `http_client` | `reqwest::Client` | HTTP client with timeouts |
| `search_config` | `SearchConfig` | Search backend configuration |
| `file_history` | `FileHistory` | Checkpoint history for undo |
| `file_locks` | `FileLockManager` | Per-path locking |
| `read_tracker` | `ReadTracker` | Read-before-write validation |
| `llm` / `fast_llm` | `Option<Arc<dyn LlmProvider>>` | LLM for auxiliary calls |
| `contact_db` | `Option<Arc<dyn ContactStore>>` | Contact persistence |
| `crm` | `Option<Arc<CrmSync>>` | CRM sync |
| `fetch_cache` | `FetchCache` | HTTP response cache (64 entries, 10min TTL) |
| `mx_cache` | `MxCache` | DNS MX lookup cache (256 entries, 10min TTL) |
| `memory` | `Option<Arc<Memory>>` | Long-term semantic memory |
| `receipt_ledger` | `Option<ReceiptLedger>` | Verification receipts |

### Parallel Execution Strategy

The `ToolExecutor` provides two strategies:

- **`execute_batch`** — polls all parallel-safe futures on the calling task via `join_all`. Overlaps network I/O but not CPU-bound work.
- **`execute_batch_spawn`** (default) — spawns each parallel-safe call as its own tokio task. The multi-threaded runtime spreads them across worker threads, so CPU-heavy tools genuinely overlap.

**Benchmark results:**
- Tool dispatch overhead: ~0.75 µs/call
- ToolCall args serde round-trip: ~752 ns
- I/O batch speedup (tokio tasks): 3.06× vs sequential
- CPU batch speedup (tokio tasks): 3.78× vs sequential

### Caching

Two session-scoped caches avoid redundant network calls:

- **FetchCache**: Memoizes `web_fetch` responses keyed by URL. 64 entries, 10-minute TTL. Oldest-by-insertion eviction.
- **MxCache**: Memoizes DNS-over-HTTPS MX lookups per domain. 256 entries, 10-minute TTL.

Both are purely transparent optimizations — they never change what a tool returns.

---

## Streaming Paths

Streaming is first-class throughout the architecture. LLM output flows through four parallel paths:

```
┌─────────────────────────────────────────────────────────────────┐
│                        LLM Provider                              │
│                     stream() → Stream<Item=LlmDelta>              │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                     AgentRuntime                                 │
│  Forwards each delta as LlmStreamChunk on broadcast bus          │
│  Assembles tool-call fragments from stream                       │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
              ┌──────────────────────┐
              │  broadcast::Sender   │
              │  (AgentEvent)        │
              └──────────┬───────────┘
                         │
         ┌───────────────┼───────────────┐
         │               │               │
         ▼               ▼               ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│  SSE Server  │ │    TUI       │ │  IPC Worker  │
│              │ │              │ │              │
│ GET /events  │ │ Ratatui      │ │ Unix Socket  │
│ GET /sessions│ │ StreamingBuf │ │ → re-publish │
│ /:id/events  │ │ line-buffered│ │ on parent    │
│              │ │ char-by-char │ │ event bus    │
└──────────────┘ └──────────────┘ └──────────────┘
```

### 1. LLM Streaming

`LlmProvider::stream()` returns a `Stream<Item = LlmDelta>`. The `AgentRuntime` forwards each delta as an `LlmStreamChunk` event. Tool-call fragments are assembled incrementally from the stream — if the model emits partial tool calls, the runtime collects fragments until complete.

### 2. SSE Streaming

The HTTP server exposes two SSE endpoints:

- `GET /api/v1/events` — streams all events on the server
- `GET /api/v1/sessions/:id/events` — filters to one session using a two-level cache (positive cache for known agents, negative cache for proven-foreign agents)

### 3. TUI Streaming

The Ratatui interface renders LLM deltas character by character via a `StreamingBuffer`:

- **Line-buffered**: Only completed lines (ending with `\n`) are published to the display. A trailing partial line is hidden until it completes.
- **Reduces re-renders**: No flickering on every token.
- **Flush on completion**: When an agent completes, `flush()` publishes the final partial line.

### 4. IPC Streaming

In multi-process mode, `LlmChunk` IPC messages stream deltas from the worker to the coordinator. The coordinator deserializes and re-publishes them as `AgentEvent` on its own broadcast bus, so the TUI and HTTP server see them identically to in-process agents.

---

## Persistence Layer

The persistence layer (`crates/persistence`) provides three storage backends:

### SQLite (WAL Mode)

```
┌─────────────────────────────────────────────────────┐
│  SQLite (WAL mode)                                   │
│  Database: ~/.fathom/research.db                     │
│                                                        │
│  Connection Pool: 4 connections (round-robin)          │
│                                                        │
│  Tables:                                               │
│  ├── sessions (id, query, status, tokens, timestamps)  │
│  ├── agents (id, session_id, role, task, status,       │
│  │          depth, tokens, parent_id)                  │
│  ├── messages (agent_id, role, content, tokens)        │
│  ├── tool_results (agent_id, tool, args, result,       │
│  │               duration_ms)                          │
│  ├── findings (agent_id, title, content, sources)       │
│  └── subtasks (session_id, task, status, summary)       │
└─────────────────────────────────────────────────────┘
```

WAL mode allows concurrent readers without blocking the writer. The 4-connection pool distributes load so streaming writes from multiple agents don't serialize on a single mutex. In-memory databases use a single connection (each `:memory:` connection is a different database).

### PostgreSQL

```
┌─────────────────────────────────────────────────────┐
│  PostgreSQL (optional, behind `postgres` feature)    │
│                                                        │
│  Used for:                                             │
│  ├── Contacts (shared across multiple instances)       │
│  └── Session history (production deployments)          │
│                                                        │
│  Connection: deadpool-postgres pool                    │
└─────────────────────────────────────────────────────┘
```

### JobsDb

```
┌─────────────────────────────────────────────────────┐
│  JobsDb                                              │
│  Database: ~/.fathom/jobs.db                         │
│                                                        │
│  Durable background jobs with self-healing retries     │
│                                                        │
│  Lifecycle:                                            │
│  queued → running → completed / failed / cancelled     │
│                                                        │
│  Features:                                             │
│  ├── Survives process restarts                         │
│  ├── Retry with augmented task (carries prev error)    │
│  ├── Job log captures all agent events + tool calls    │
│  └── Detached runner (setsid) outlives terminal        │
└─────────────────────────────────────────────────────┘
```

### Session History

The `SessionHistory` module indexes all past sessions with full-text search on queries and summaries. Accessible via `fathom sessions` CLI commands.

### Schema Migrations

All migrations are **idempotent**: `add_column_if_missing()` checks for column existence before adding. Databases created by older versions upgrade gracefully.

### Contact Database

```
┌─────────────────────────────────────────────────────┐
│  ContactDb (SQLite or PostgreSQL)                    │
│                                                        │
│  Tables:                                               │
│  ├── contacts (id, email, phone, name, title,          │
│  │            company, source, timestamps)              │
│  ├── social_profiles (contact_id, platform, url,        │
│  │                  username)                           │
│  ├── companies (name, website, industry, size,          │
│  │             location)                                │
│  ├── tags (contact_id, tag)                             │
│  └── notes (contact_id, note)                           │
│                                                        │
│  Dedup: by normalized email/phone                       │
│  Merge: blank fields filled, socials appended           │
└─────────────────────────────────────────────────────┘
```

---

## Context Management

Context management is the system's primary defense against context window overflow. It operates at multiple levels.

### Token Counting

- Uses `tiktoken` cl100k_base BPE encoding for accurate counting
- Falls back to CJK-aware heuristic when the model isn't in the tiktoken registry
- Messages are tracked incrementally (`track_message_tokens`) with full O(n) recalculation after compaction

### Compaction Engine

The `CompactionEngine` operates in two phases, designed to be **idempotent and non-fatal**:

```
┌─────────────────────────────────────────────────────────┐
│  Compaction Trigger                                      │
│  estimated_tokens >= context_window × compact_threshold  │
│  (default: 128000 × 0.50 = 64000 tokens)                 │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│  Cooldown Check                                          │
│  2 consecutive ineffective passes → 300s cooldown        │
│  (prevents wasting tokens on fruitless compaction)       │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│  Phase 1: Micro-Compaction (no LLM)                     │
│  ├── Dedup tool results by content hash                  │
│  └── Prune old tool outputs (>40K tokens threshold)      │
│                                                          │
│  If after_micro < threshold → done (LLM not used)        │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│  Phase 2: Split Head / Middle / Tail                     │
│  ├── head = first 4 messages (system + first 3)          │
│  ├── tail = last 4 messages                              │
│  ├── middle = everything in between                      │
│  └── Tool-group safety: pull tool results into head      │
│      or push tail start past orphaned tool results       │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│  Phase 3: LLM Summarization of Middle                    │
│  ├── Summarize middle section with structured format:    │
│  │   Goal / Done / Blocked / Next                        │
│  ├── On failure → "[Compaction failed] Middle removed"   │
│  └── Insert system message with summary                  │
└─────────────────────────┬───────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│  Recombination: head + summary + tail                    │
│  Update effectiveness tracking                           │
│  < 5% reduction → ineffective pass counter +1            │
│  ≥ 5% reduction → reset counter                          │
└─────────────────────────────────────────────────────────┘
```

### Anti-Thrashing

After an ineffective compaction (< 5% reduction), further compactions are suppressed for 300 seconds (`COOLDOWN_DURATION`). This prevents losing the provider's prompt cache by re-sending a compressed version every turn.

### Tool Output Truncation

| Limit | Value | Scope |
|-------|-------|-------|
| `tool_output_max_bytes` | 50,000 | Per tool call |
| `tool_output_max_lines` | 2,000 | Per tool call |
| `turn_budget_bytes` | 200,000 | Per agent turn |
| `PINNED_TOOLS` | `file_read` | Never truncated |
| `PREVIEW_BYTES` | 2,048 | Preview when spilled to disk |
| `MAX_SPILL_BYTES` | 5 MB | Max spill-to-disk size |

### Per-Session Token Budget

The `session_token_limit` is split equally among tasks in each fan-out round. Each agent stops at a turn boundary when its cap is exhausted or the next turn would exceed the cap. Children inherit the remaining parent cap. When the cap is exhausted, `spawn_agent` refuses.

---

## Stall Detection

The system has two independent stall-detection mechanisms.

### Stall Monitor (Coordinator-Level)

The coordinator runs a background task that tracks per-agent "last progress" timestamps:

```
┌─────────────────────────────────────────────────────────┐
│  Stall Monitor Background Task                           │
│                                                          │
│  Ticks every 30 seconds                                  │
│                                                          │
│  For each agent in session:                              │
│  ├── idle_time = now - last_event                        │
│  │                                                       │
│  ├── if idle_time >= warn_secs (default 450s):           │
│  │   └── log warning (first time only)                   │
│  │                                                       │
│  └── if idle_time >= kill_secs (default 1200s):          │
│      └── cancel agent's CancellationToken                │
│                                                          │
│  Auto-terminates when session completes/fails            │
└─────────────────────────────────────────────────────────┘
```

Default thresholds: **warn at 450s** (7.5 minutes), **kill at 1200s** (20 minutes). Both configurable via `[agent] stall_warn_seconds` and `[agent] stall_kill_seconds`; setting either to 0 disables that stage.

### Doom Loop Detector (Agent-Level)

The `DoomLoopDetector` catches agents stuck retrying the same failing operation:

```
┌─────────────────────────────────────────────────────────┐
│  DoomLoopDetector                                        │
│                                                          │
│  Tracks bounded history of (tool_name, args_hash)        │
│                                                          │
│  On each tool call:                                      │
│  ├── Record signature (name + hash of args)              │
│  │                                                       │
│  ├── if 3 consecutive identical calls:                   │
│  │   ├── First offense: "nudge" — tell model to         │
│  │   │   change strategy, DO NOT repeat                  │
│  │   └── Second offense: "stop" — terminate agent        │
│  │                                                       │
│  └── Resets when agent recovers                          │
│                                                          │
│  hash_args: serde_json sorted-key serialization          │
│  → semantically identical args = same hash               │
└─────────────────────────────────────────────────────────┘
```

---

## Approval Flow

The control plane provides two interaction channels between agents and the human operator:

### Question Tool

```
Agent blocks on question tool
        │
        ▼
Emits QuestionAsked { request_id, question }
        │
        ▼
Operator responds via:
├── TUI: type answer in input field, press Enter
├── HTTP: POST /api/v1/sessions/:id/answer
└── Timeout (default 5 min): "operator unavailable"
        │
        ▼
Response sent via oneshot channel
Agent resumes with answer
```

### Approval Gating

```
Agent calls approval-required tool
        │
        ▼
Emits ApprovalRequested { request_id, tool, args }
        │
        ▼
Operator decides via:
├── TUI: press 'y' (allow) or 'n' (deny)
├── HTTP: POST /api/v1/sessions/:id/approve
└── Timeout: approval_fallback (allow|deny, default 300s)
        │
        ▼
Decision sent via oneshot channel
├── allow → tool executes normally
└── deny → tool returns "Permission denied"
```

Both channels use `tokio::sync::oneshot` channels for reply, with the host (TUI/HTTP) holding the sender half. Dropping the receiver is treated as "operator went away."

### Lifecycle Hooks

Hooks are subprocesses invoked with JSON payloads on stdin. They enable external policy enforcement without modifying agent code:

| Hook Point | Input | Output | Use Case |
|------------|-------|--------|----------|
| `PreToolUse` | `{tool, args}` | `{decision: "allow"|"deny", reason?}` | Security gate |
| `PostToolUse` | `{tool, args, output, success}` | `{extra_info?}` | Audit log |
| `Stop` | `{output_preview, char_count}` | `{verdict: "continue"|"stop", reason?}` | Quality gate |

Hooks are best-effort: a timeout (30s), spawn failure, or unparseable verdict is treated as "allow / no-op" and only logged.

---

## IPC (Multi-Process Mode)

By default, all agents run in a single process (tokio tasks). When `use_multiprocess = true`, each researcher runs as a separate OS process.

```
┌─────────────────────────────────────────────────────────┐
│  Coordinator (process 1)                                 │
│  ┌───────────────────────────────────────────────────┐  │
│  │  ProcessManager:                                   │  │
│  │  ├── spawn_worker() → `fathom worker` process     │  │
│  │  ├── Unix Domain Socket: socket_dir/{agent_id}.sock│  │
│  │  └── wait_for_completion_with_events()             │  │
│  └───────────────────────────────────────────────────┘  │
│                                                          │
│  Unix Socket IPC (JSON-line protocol)                    │
│                                                          │
│  ├── Worker → Coordinator: Ready                        │
│  ├── Coordinator → Worker: Task {agent_id, task, role}  │
│  ├── Worker → Coordinator: Event {AgentEvent}           │
│  │   (streamed live, re-published on coordinator's bus)  │
│  ├── Coordinator → Worker: Cancel {agent_id}            │
│  └── Worker → Coordinator: Result {status, summary,     │
│       tokens_used, error}                                │
│                                                          │
│  ┌── Worker (process 2) ──────────────────────────────┐ │
│  │  fathom worker --socket <path> --agent-id <id>     │ │
│  │  └── AgentRuntime::run()                           │ │
│  └────────────────────────────────────────────────────┘ │
│  ┌── Worker (process 3) ──────────────────────────────┐ │
│  │  fathom worker --socket <path> --agent-id <id>     │ │
│  │  └── AgentRuntime::run()                           │ │
│  └────────────────────────────────────────────────────┘ │
│  ┌── Worker (process 4) ──────────────────────────────┐ │
│  │  fathom worker --socket <path> --agent-id <id>     │ │
│  │  └── AgentRuntime::run()                           │ │
│  └────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### IPC Protocol

Simple JSON-line protocol over Unix Domain Socket. Each message is a single line of JSON terminated by `\n`.

| Message | Direction | Purpose |
|---------|-----------|---------|
| `Task { agent_id, session_id, task, role }` | Coordinator → Worker | Assign work |
| `Cancel { agent_id }` | Coordinator → Worker | Early termination |
| `Ack { agent_id, message }` | Coordinator → Worker | Acknowledgment |
| `Ready` | Worker → Coordinator | Initialization complete |
| `Result { agent_id, status, summary, tokens_used, error }` | Worker → Coordinator | Final output |
| `Event { event }` | Worker → Coordinator | Live agent event |

### Process Lifecycle Guarantees

- **Socket naming**: Agent UUIDs are hashed into short 16-hex-char filenames to stay within the ~104-byte Unix domain socket path limit.
- **Connection timeout**: 30-second wait for worker to connect after spawn.
- **Line size cap**: 16 MB per IPC line (`read_line_capped`) — protects against runaway workers.
- **Shutdown sequence**: Cancel → 5s grace → SIGKILL → reap. `children` is drained to avoid zombie processes.
- **Kill-on-drop**: `kill_on_drop(true)` on the `Child` handle ensures no orphaned workers.

### Benefits

- **Fault isolation**: one agent crash doesn't bring down others
- **Per-process resource limits**: cgroups, ulimits
- **Future distribution**: workers can run on different machines

---

## MCP Integration

Fathom implements both sides of the Model Context Protocol:

```
                    ┌───────────────┐
                    │  Fathom Agent │
                    │  (ToolRegistry)│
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

The `McpClient` connects to external MCP servers and makes their tools available to agents:

```
McpClient
├── HashMap<String, McpConnection>  (one per configured server)
│
├── Transports:
│   ├── Stdio: spawn child process, JSON-RPC over stdin/stdout
│   └── Http: POST requests, optional OAuth 2.0 Client Credentials
│
├── Tool Discovery:
│   ├── tools/list on connect, cache per server
│   └── Dynamic invalidation on notifications/tools/list_changed
│
├── Auto-Reconnection:
│   └── Single retry on connection drop
│
└── Tool Namespacing: mcp__{server}__{tool}
    → Prevents collisions with built-in tools
```

### MCP Server

The `McpServer` (`fathom mcp-serve`) exposes all built-in tools to external MCP clients:

```
MCP Protocol Initialization Handshake

Client                         Server
  │                              │
  ├─ initialize ────────────────►│
  │                              ├─ {protocolVersion, capabilities, serverInfo}
  │◄─────────────────────────────┤
  ├─ notifications/initialized ─►│  (fire-and-forget)
  │                              │
  ├─ tools/list ────────────────►│
  │◄──── {tools: [...]} ─────────┤
  │                              │
  ├─ tools/call {name,args} ────►│
  │◄──── {content, isError} ─────┤
```

Key features:
- **Executor mode**: `tools/call` actually invokes tools through the shared `ToolRegistry`
- **All logging goes to stderr**: stdout is owned by the JSON-RPC protocol
- **External MCP servers are NOT re-exported**: prevents infinite loops
- **Supports**: `initialize`, `ping`, `tools/list`, `tools/call`

### MCP Bridge

The `McpBridgeTool` wraps remote MCP tools as `Tool` trait implementations:

```rust
// Tool name in agent's registry:
mcp__{server_name}__{tool_name}

// Example:
mcp__web-search__search
mcp__filesystem__glob
```

When an agent calls an MCP-bridged tool:
1. `McpBridgeTool::execute()` locks the shared `McpClient`
2. Sends a `tools/call` JSON-RPC request to the appropriate server
3. Converts the result into `ToolOutput`

---

## How Components Connect

The system is wired together through three shared primitives:

### 1. `tokio::sync::broadcast` — The Event Bus

```
┌─────────────────────────────────────────────────────────┐
│  broadcast::Sender<AgentEvent>                           │
│  Capacity: 1024                                          │
│  Drop behavior: oldest event dropped on overflow         │
│                                                          │
│  Publishers:                                             │
│  ├── AgentRuntime (tool calls, LLM streams, state)       │
│  ├── Coordinator (session/agent lifecycle)               │
│  └── ProcessManager (IPC event forwarding)               │
│                                                          │
│  Subscribers:                                            │
│  ├── Persistence (writes events to DB)                   │
│  ├── Server (forwards to SSE clients)                    │
│  ├── TUI (updates live display)                          │
│  └── Stall Monitor (tracks agent progress)               │
└─────────────────────────────────────────────────────────┘
```

### 2. `Arc<Persistence>` — Shared State

```
┌─────────────────────────────────────────────────────────┐
│  Arc<Persistence>                                        │
│  ├── SQLite connection pool (4 connections)              │
│  ├── Sessions, agents, messages, findings                │
│  ├── Contact database                                    │
│  └── Jobs database                                       │
│                                                          │
│  Shared by:                                              │
│  ├── Server (HTTP API handlers)                          │
│  ├── Coordinator (session persistence)                   │
│  ├── AgentRuntime (message + tool persistence)           │
│  └── TUI (session history, replay)                       │
└─────────────────────────────────────────────────────────┘
```

### 3. `CancellationToken` — Cooperative Cancellation

```
┌─────────────────────────────────────────────────────────┐
│  CancellationToken (tokio_util)                          │
│                                                          │
│  Hierarchy:                                              │
│  ├── session_cancel (root)                               │
│  │   ├── coordinator agent's token                       │
│  │   ├── researcher 1's token (child_token)              │
│  │   ├── researcher 2's token (child_token)              │
│  │   └── analyst's token (child_token)                   │
│  │                                                       │
│  Cancellation triggers:                                  │
│  ├── User: Ctrl+C, DELETE /api/v1/sessions/:id           │
│  ├── Stall monitor: agent idle > kill_secs               │
│  └── Doom loop: 2nd consecutive identical calls          │
│                                                          │
│  Effect: All in-flight operations cancelled at           │
│  next await point (LLM calls, tool exec, agent loops)    │
└─────────────────────────────────────────────────────────┘
```

### AppState (Server)

The `AppState` struct in the server crate holds Arc references to all three shared primitives, allowing both the HTTP server and TUI to operate on the same running sessions interchangeably:

```rust
pub struct AppState {
    pub db: Arc<Persistence>,
    pub event_tx: broadcast::Sender<AgentEvent>,
    pub control: ControlPlane,  // oneshot channels for question/approval
    pub active_sessions: Arc<Mutex<HashMap<SessionId, SessionHandle>>>,
}
```

### Data Flow Summary

```
User Query
    │
    ▼
fathom run / tui / HTTP POST /api/v1/sessions
    │
    ▼
Coordinator (owns session lifecycle)
    │
    ├── plan() → sub_tasks
    │
    ├── spawn_researchers() → JoinSet<AgentOutput>
    │   │
    │   ├── AgentRuntime (researcher)
    │   │   └── loop: LLM → tools → LLM → tools → ...
    │   │       ├── web_search, web_fetch, extract_contacts
    │   │       ├── spawn_agent → child AgentRuntime
    │   │       └── question → operator answer
    │   │
    │   └── broadcast events → bus
    │       ├── Persistence: writes to SQLite
    │       ├── Server: forwards to SSE clients
    │       └── TUI: updates live display
    │
    ├── goal_mode() → gap-filling rounds
    │
    ├── synthesize() → final report
    │
    ├── write_output() → index.md, summary.md, findings/
    │
    └── finalize() → export + notify + CRM sync
```

---

## Error Handling Philosophy

| Failure Mode | Strategy |
|-------------|----------|
| LLM request failure | Retry with exponential backoff (3 attempts, 1s base delay, jitter) |
| LLM stream failure | Fallback to `complete()` |
| Tool execution error | Return as `ToolOutput::err` — model can retry, adjust, or give up |
| Shell command failure | Cascading cancellation of sibling calls |
| Destructive command (`rm -rf /`, `mkfs`) | Explicit deny in `shell` tool |
| Compaction LLM failure | Return original messages unchanged — next turn retries |
| Hook failure (timeout/spawn) | Treated as "allow / no-op" — agent continues |
| Memory store failure | Best-effort — agent starts without memory digest |
| IPC line overflow | `bail!` — worker disconnected, treated as failed |
| MCP server disconnect | Single reconnection attempt, then recoverable error |
| Broadcast overflow | Oldest event dropped — slow subscriber doesn't block agent |
| Session crash | `SessionResumer` reconstructs from DB, re-runs pending tasks |

---

## Performance Benchmarks

| Measurement | Result |
|---|---|
| Tool dispatch overhead (batched) | ~0.75 µs/call |
| ToolCall args serde round-trip | ~752 ns |
| I/O batch speedup (tokio tasks) | 3.06× vs sequential |
| CPU batch speedup (tokio tasks) | 3.78× vs sequential |
| Feed parsing throughput | 1,077,586 items/s |
| HTML selector throughput | 245–531k rows/s |
| `code_symbols` (240 files) | 7.2 ms |
| `repo_map` (240 files) | 34.2 ms |
| Memory absorb | 94–1020 µs/fact |
| Memory hybrid search @ 1K facts | 1.6–2.3 ms |
| Memory digest | ~4.8 ms |