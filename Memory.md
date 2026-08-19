# Memory & Knowledge Base

Fathom has a **two-tier memory architecture** inspired by mem0, Memora, Hermes, and OpenClaude:

| Tier | Location | Size | Always in prompt? | Purpose |
|------|----------|------|-------------------|---------|
| **File memory** | `~/.fathom/memory/MEMORY.md` + `USER.md` | ~2 KB total | ✅ Yes — hot cache | Stable identity, environment facts, user preferences |
| **Semantic memory** | `~/.fathom/memory.db` (SQLite) | Unbounded | ❌ No — queried on demand | Unlimited knowledge archive with hybrid search, fact versioning, entity graph |

The two tiers solve different problems. The file-backed store is a compact, human-editable identity/profile that is *always* in the prompt — cheap to read, bounded by a character budget. The semantic store is the opposite: it is **unbounded** (an archive that grows with every session), never read in full, and queried on demand through hybrid search. A research agent that runs many sessions accumulates far more facts than could ever fit a prompt, and most of them are only relevant in a specific context — that is exactly the regime where a searchable SQLite archive beats a fixed profile file.

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                   Fathom Memory System                            │
├──────────────────────────┬───────────────────────────────────────┤
│   File Memory (Hot)      │   Semantic Memory (Cold/Archive)      │
│   ─────────────────      │   ──────────────────────────────      │
│                          │                                        │
│   MEMORY.md              │   SQLite Database                      │
│   ├─ agent facts         │   ├─ Facts (append-only rows)          │
│   ├─ conventions         │   ├─ FTS5 keyword index (BM25)         │
│   └─ tool lessons        │   ├─ Embeddings (dense vectors)        │
│                          │   ├─ memory_edges (typed links)        │
│   USER.md                │   ├─ Entity graph (nodes + edges)      │
│   ├─ user preferences    │   └─ Audit history (journal)           │
│   └─ user habits         │                                        │
│                          │   Embedding Backends                   │
│   ~2 KB always in prompt │   ├─ OpenAI-compatible (/embeddings)   │
│   Frozen snapshot        │   └─ TF-IDF hashing (offline fallback) │
│                          │                                        │
│   Skills                 │   Agent Tools                          │
│   ~/.fathom/skills/      │   ├─ memory_absorb                     │
│   ├─ SKILL.md files      │   ├─ memory_search                     │
│   └─ Lazy-loaded         │   ├─ memory_digest                     │
│                          │   ├─ memory_boost                      │
│                          │   ├─ memory_link                       │
│                          │   └─ memory_graph                      │
└──────────────────────────┴───────────────────────────────────────┘
```

---

## File Memory (MEMORY.md / USER.md)

File memory lives in `~/.fathom/memory/` and serves as a **hot cache** — the few most important facts that must influence every session.

### Files

| File | Purpose | Default limit |
|------|---------|---------------|
| `MEMORY.md` | Agent's personal notes: environment facts, conventions, tool quirks, lessons | 2200 characters |
| `USER.md` | What the agent knows about the user: preferences, style, habits | 1375 characters |

### How it works

1. **Frozen snapshot** — At session start, the memory files are read and injected into the system prompt. During the session, records are saved to files immediately, but **do not change the prompt** — this preserves the LLM prefix cache. The snapshot is updated in the next session.

2. **§ delimiter** — Records are separated by the `§` (U+00A7, section sign) character. Each record is free-form text (may be multi-line). The `§` delimiter is never used in content text and cleanly splits entries on load.

3. **Budget enforcement** — When a limit is exceeded, old records are removed (dropping the **oldest** entries first, preserving the most recently added records).

4. **Atomic writes** — The `atomic_write` method writes to a `.md.tmp` temporary file, then renames it atomically over the target file (`std::fs::rename`). This prevents partial writes: if the process crashes mid-write, the original file remains intact.

### The `memory` tool

The agent manages file memory through the `memory` tool:

```
memory(action="add", target="memory", content="DeepSeek works better with temperature 0.5")
memory(action="add", target="user", content="The user prefers concise answers")
memory(action="replace", target="memory", old_text="old text", content="new text")
memory(action="remove", target="memory", old_text="text to remove")
memory(action="batch", operations=[...])  # atomic operations
```

**Parameters:**

| Parameter | Description |
|-----------|-------------|
| `action` | `add` \| `replace` \| `remove` \| `batch` |
| `target` | `memory` \| `user` |
| `content` | Content (for add/replace) |
| `old_text` | Substring to search for (for replace/remove) |
| `operations` | Array of operations (for batch) |

**Notes:**
- `replace`/`remove` match on a **unique substring** of a record
- `batch` applies **atomically** against the final budget
- Drift protection: a record is rejected if the file changed externally
- Atomic write (temp file + rename)

### Typed Memories

Memory supports typing (YAML frontmatter):

| Type | Description |
|------|-------------|
| `user` | User's role, goals, preferences |
| `feedback` | Corrections and confirmed approaches |
| `project` | Current work, goals, incidents |
| `reference` | Pointers to external resources |

Typed memories are stored as YAML frontmatter blocks delimited by `---`:

```markdown
---
name: user-preferences
description: "The user prefers B2B SaaS leads"
type: user
---
The user works in B2B SaaS and is interested in the EU market.
```

Typed entries are stored alongside regular entries in the same `MEMORY.md`/`USER.md` files, delimited by `§` like any other entry.

---

## Semantic Memory (Long-term Knowledge Base)

The semantic memory store is an **unlimited agent knowledge base in SQLite**, built after the **mem0 / Memora** model. It complements the small file-based memory: file-based memory is a stable "profile" of ~2 KB in the prompt, semantic memory is a searchable knowledge archive.

### Database Location

- Default: `~/.fathom/memory.db`
- Override: `PR_MEMORY_DB` environment variable
- Master switch: `[memory] enabled = true` in `config.toml`

### What is stored

Each record is a **self-contained fact** (50–500 characters recommended; hard bounds are 3–5000 enforced at write time, and facts shorter than 20 characters are flagged as "too generic"):

| Field | Purpose |
|-------|---------|
| `content` | Fact text |
| `scope` / `scope_key` | Isolation: `agent` (general knowledge), `user` (about the user/client), `run` (session episode) |
| `source` | Origin: `session:<id>`, URL, `user` |
| `confidence` | 0.0–1.0, tie-breaker on conflicts |
| `importance` | Weight, grows via `memory_boost` |
| `tags` / `metadata` | Typing (`contact`, `session-summary`, `todo`, ...) |
| `status` | `active` / `superseded` / `archived` |

### Storage Layers

The storage layer is deliberately layered so that each access pattern has a dedicated structure:

- **Rows** — the append-only facts themselves, each with a UUIDv7 id (the timestamp prefix means ids are roughly time-ordered; tools display the last 8 characters as a short id and the store resolves them back via suffix matching).
- **FTS5 keyword index** — drives the BM25 half of hybrid search; the free-form query is tokenized, each term quoted and OR-joined (any term may hit).
- **Embeddings** — one dense vector per fact, tagged with the producing model so vectors from different models are never compared.
- **`memory_edges`** — typed links between memories (supersession chains, contradictions, generic relatedness).
- **Audit history** — every change is journaled, so at any moment you can answer *how* a fact evolved, not just what it currently says.

---

## Key Principles

### 1. Append-only

Facts are never overwritten. A new version = a new record + a `supersedes` edge to the outdated one; contradictions stay visible from both sides via the `contradicts` edge. Read modes by id:

| Mode | Behavior |
|------|----------|
| `active` | Returns the row itself if it is still active, else None |
| `latest` | Walks `supersedes` edges forward to the newest version |
| `full_history` | Resolves the requested id back to the chain root and returns the entire evolution oldest → newest |

This is the core design decision behind the whole store: an archive must never lose information, because a research agent cannot know in advance which detail of a superseded fact will turn out to matter.

### 2. Absorb instead of Create

The absorb pipeline is the write path for all facts entering the semantic store:

```
facts → validate → secret scan → consolidate (N→1) → embed
       → dedup by hash → find candidates (cosine) → classify
       → apply verdict: duplicate | supersede | contradict | coexist | related | new
```

**Stage by stage:**

1. **Validation** — enforces the hard size bounds (3–5000 chars) and warns on too-generic facts (< 20 chars).

2. **Secret detection** — scans for API keys, tokens, PEM blocks and similar patterns with a regex table; any hit rejects the record at write time. Research agents routinely see credentials in fetched pages, config files and shell output — if such text were absorbed it would persist and later leak into prompts, digests and exports.

3. **Batch consolidation (N→1)** — facts closer than cosine 0.85 to each other within one batch are merged into a single record before anything else.

4. **Dedup by hash** — a stable, dependency-free content hash gives a cheap pre-LLM exact-duplicate check.

5. **Candidate search** — the embedded fact is compared by cosine against stored rows; the top candidates (up to 5, threshold 0.55) are presented to classification.

6. **Classification** — the LLM (when `llm_classify` is on and an LLM is available) returns a JSON verdict per candidate; without an LLM, a heuristic applies at the 0.97 similarity threshold.

7. **Apply verdict** — each outcome maps to a specific write (or no-write):

| Verdict | Action |
|---------|--------|
| `duplicate` | Skip (no write) |
| `supersede` | New row + `supersedes` edge to old version |
| `contradict` | Keep both versions with a `contradicts` edge |
| `coexist` | Keep both when they apply to different contexts |
| `related` | Add a `related_to` edge |
| `new` | Store the fact standalone |

`dry_run` runs the whole pipeline and returns the plan (which verdict each fact would get) without touching the database.

### 3. Hybrid Search

```
score = w · cosine + (1 − w) · BM25          (default w = 0.7)
score × max(0, 1 − temporal_decay · days)    (default decay = 0.01/day)
score × (0.8 + 0.1 · reinforcement + 0.1 · confidence)
```

- **Cosine similarity** (dense) — semantic paraphrase matching via embeddings.
- **BM25 keyword score** (sparse) — exact term hits from the FTS5 index, good for names, ids, URLs.
- **Temporal decay** — linearly discounts older facts so stale knowledge loses ground to recent discoveries.
- **Reinforcement boost** — `min(access_count / 10, 1.0)` — facts that are frequently retrieved get a gentle boost.
- **Confidence** — the stored fact confidence (0.0–1.0) is baked in.

All three post-factors are gentle by construction, so they refine, never dominate, the relevance ordering.

### 4. Digest Before Start

The top agent (depth 0) receives a deterministic digest in the system prompt: relevant memories + open TODOs + recent records — with real ids for verification via `memory_search`.

The digest is a **deterministic aggregator**, not generated prose: one call returns buckets of *real* memories (with real short ids the agent can verify via `memory_search`), open TODOs and recent records, rendered under a `## Long-term memory digest (topic: …)` header.

**Key properties:**
- Only top-level agents (depth 0) get a digest block — child agents receive an explicit context handoff from their parent.
- Injected as a **volatile tier** of the system prompt.
- **Best-effort**: any failure yields an empty string, and the agent starts regardless.
- Budget is bounded (`max_chars`): when the digest exceeds budget, entries are trimmed entry-by-entry.

### 5. LLM Rerank (Optional)

When `[memory] rerank = true`, a second LLM pass reorders the expanded results (top_k×3) by relevance. One extra LLM call asks for a JSON verdict (`{"order": [2, 0, 1]}` — candidate indexes most → least relevant). Any failure returns the original order unchanged — search must never break because a rerank call failed.

---

## Memory Durability Classes

When absorbing, a fact can be marked with a durability class via the `memory_class` field:

| Class | Behavior |
|-------|----------|
| `durable` | (default) Stored forever, not archived by TTL |
| `ephemeral` | Automatically in scope `run` — archived after distill |
| `expiring` | Default TTL 90 days (or `metadata.expires_at`) |

Durability classes let the caller express *how long a fact should matter* at write time, which GC then respects: durable facts are the permanent knowledge base, ephemeral facts are session noise that distillation promotes or archives, and expiring facts carry an explicit shelf life.

---

## Embeddings

### Backends

| Backend | Model Name | Description |
|---------|------------|-------------|
| `auto` (default) | Varies | OpenAI-compatible `/embeddings` when a key is present, otherwise offline TF-IDF |
| `openai` | Configurable (default `text-embedding-3-small`) | Any endpoint implementing `/v1/embeddings` (OpenAI, OpenRouter, Ollama, vLLM, LM Studio) |
| `tfidf` | `tfidf-hash-512` | Offline TF-IDF hashing trick, 512 dims, no network, no model files |

### Auto-fallback

On HTTP endpoint failure (e.g., a chat gateway without `/embeddings` that returns 404), a `FallbackEmbedder` permanently degrades to TF-IDF for the rest of the process. Every vector is stored with its producing model name, and search only ever loads same-model rows — vectors from different models are never compared (doing so would silently corrupt cosine ranking).

### Rebuilding

After a model change, run `memory rebuild` to re-embed the existing rows under the current model.

---

## Entity Graph

In parallel with facts, a graph of real-world entities is maintained (mem0 GRAPH-MEMORY, in a SQLite implementation):

### Node Types

`person`, `company`, `project`, `technology`, `role`, `location`, `event`, `product`, `other`

### Edge Types

Free vocabulary: `works_at`, `leads`, `owns`, `member_of`, `located_in`, `founded`, `uses`, `related_to`...

### Key Features

- **Node dedup** by `(name, type)` — case-insensitive, whitespace-normalized.
- **Multi-hop BFS traversal** up to 4 hops — answers questions like "who leads X", "who works at Kazan companies".
- **Auto-filling from absorb**: if `metadata.facts` contains `entities: [{name, type}]` and `relations: [{from, to, relation}]`, nodes and edges are created together with the fact in one transaction.
- **Tool**: `memory_graph` — `add` (entities/relations), `query` (name, depth), `list` (entity_type).

The entity graph complements the memory-to-memory edges: while `memory_edges` relate statements to each other, the graph relates *things in the world* — people, companies, technologies — and is tuned for multi-hop OSINT questions.

---

## Agent Tools

Six memory tools are available to agents. They all operate on the shared `Memory` handle attached to `ToolContext` and fail with a clear error if `[memory]` is disabled.

| Tool | Purpose |
|------|---------|
| `memory_absorb` | Save facts through the full absorb pipeline. Parameters: `facts[]`, `source`, `scope`, `dry_run`. Returns per-fact verdicts. |
| `memory_search` | Hybrid search (cosine + BM25) or read by id with follow mode (`active`/`latest`/`full_history`). |
| `memory_digest` | Context digest by topic — same deterministic aggregator used at session start, callable mid-session. |
| `memory_boost` | Raise/lower the importance of a useful record (+0.5 by default). Importance influences ranking and future digests. |
| `memory_link` | Add a typed edge between two records (default `related_to`). Edges: `related_to`, `references`, `implements`, `extends`, `supersedes`, `contradicts`. |
| `memory_graph` | Entity graph operations — `add` (entities/relations), `query` (name, depth), `list` (entity_type). |

All tools are registered for every agent role (no role deny-list entry). The default scope filter for tools is persistent memories (agent + user) plus the current run's facts.

---

## CLI Commands

The `fathom memory` command manages the semantic knowledge base without running the agent.

```bash
# Hybrid search (semantic + keyword)
fathom memory search "Acme CEO email" --top-k 10 --scope agent

# List records
fathom memory list --scope agent --status active -n 20

# Single record with version chain
fathom memory get <id> --follow latest

# Store statistics (scopes, entity graph, DB size)
fathom memory stats

# Re-embedding after changing the model
fathom memory rebuild

# Distill session run-facts into durable knowledge
fathom memory distill --session <key> --dry-run

# Garbage collection
fathom memory gc --ttl-days 90 --dry-run

# Nuke all run-scoped facts
fathom memory nuke --scope run --yes
```

---

## HTTP API Endpoints

The memory store is accessible via the HTTP server at `/api/v1/memories`:

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/memories` | List (scope/status/limit) or search (`?q=`) |
| `POST` | `/memories/absorb` | Absorb facts through the full pipeline |
| `GET` | `/memories/stats` | Store statistics |
| `POST` | `/memories/distill` | Promote run facts into agent knowledge |
| `POST` | `/memories/gc` | Archive expired/stale facts, compact groups |
| `GET` | `/memories/:id` | One memory, `?follow=active\|latest\|full_history` |
| `DELETE` | `/memories/:id` | Archive (soft delete) |

**Example:**
```bash
# Search
curl http://localhost:8080/api/v1/memories?q=Acme+CEO

# Absorb
curl -X POST http://localhost:8080/api/v1/memories/absorb \
  -H "Content-Type: application/json" \
  -d '{"facts": [{"content": "Acme CTO is Ivan Petrov, email ivan@acme.com", "confidence": 0.9}], "scope": "agent"}'

# Statistics
curl http://localhost:8080/api/v1/memories/stats

# Distillation
curl -X POST "http://localhost:8080/api/v1/memories/distill?dry_run=true"

# Garbage collection
curl -X POST "http://localhost:8080/api/v1/memories/gc?ttl_days=90"
```

---

## Distillation

Distillation promotes run-scoped episode facts into persistent agent knowledge (openclaude `/dream` pattern). Run-scoped facts accumulate during sessions; most of them are noise next week. Distillation re-runs the full absorb pipeline, so dedup and supersession apply, and archives the run-scoped originals.

```bash
# Distill a specific session
fathom memory distill --session session-key

# Preview what would be promoted
fathom memory distill --session session-key --dry-run
```

**What happens:**
1. Run facts from `scope=run` are loaded
2. Each is re-absorbed through the full pipeline (dedup, classification, supersession)
3. Promoted facts move to `scope=agent` (or `user` depending on metadata)
4. Original run-scoped facts are archived
5. Nothing is deleted — archived rows stay queryable by id/follow=full_history

---

## Garbage Collection

GC is a conservative offline pass that only *archives* — nothing is deleted, so every row stays queryable via `follow=full_history`.

### Three Stages

1. **Expired** — active rows whose `expires_at` is in the past are archived.
2. **Stale** — `run`-scoped active rows older than the TTL that were never accessed and never boosted are archived.
3. **Compaction** — a `(scope, scope_key)` group with more than `compact_above` active rows has its oldest/least-important surplus merged into one consolidated memory (bulleted summary), and the originals are archived.

```bash
# Run GC with defaults (90-day TTL)
fathom memory gc

# Preview without making changes
fathom memory gc --dry-run

# Custom TTL
fathom memory gc --ttl-days 30
```

---

## Cross-call Consolidation

If LLM classification is disabled, the absorb heuristic merges similar facts from different calls: cosine ≥ 0.85 + common subject → merge into the existing row (update content/tags/confidence, no new record).

This is the no-LLM analogue of the in-batch consolidation, applied *across* calls instead of within one. The store thus stays deduplicated even in fully offline/heuristic mode.

---

## Configuration

The `[memory]` section in `~/.fathom/config.toml` controls the semantic memory subsystem:

```toml
[memory]
enabled = true             # master switch
db_path = ""               # empty = ~/.fathom/memory.db
embeddings = "auto"        # auto|openai|tfidf
embedding_base_url = ""    # empty = llm.base_url
embedding_api_key = ""     # empty = llm.api_key
embedding_model = "text-embedding-3-small"
semantic_weight = 0.7      # w in hybrid score (0=BM25, 1=vectors)
top_k = 5                  # search/digest results count
min_score = 0.25           # relevance threshold for results
temporal_decay = 0.01      # freshness decay per day
auto_digest = true         # inject digest into top-agent prompts
llm_classify = true        # LLM classification of facts in absorb
rerank = false             # LLM-reranking of search results as second pass
```

---

## Skills

Skills are reusable instructions in `SKILL.md` format, stored in `~/.fathom/skills/`. They are discovered by recursive scanning. Each skill is a directory containing a `SKILL.md` file — the directory name becomes the slug for the skill.

### SKILL.md Format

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
...

## Pitfalls
- Some PDFs use custom fonts
```

### Directory Structure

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

### Design Rationale

Skills solve the problem of **prompt bloat** — if every possible instruction were injected into the system prompt, the token budget would be exhausted before any real work began. Instead, the `SkillRegistry::to_system_prompt_block()` method generates a compact index (name + one-line description) that the agent sees in its prompt. When the agent decides to use a skill, it calls the `skill` tool with the skill name, which loads the full `SKILL.md` content on demand. This is a **lazy-loading** pattern.

### The `skill` Tool

The agent loads full instructions on demand:

```
skill(name="ocr-and-documents")
```

Returns the full `SKILL.md` content as tool output. If not found, returns an error listing all available skill names.

### Creating Skills from Experience

The agent can save successful workflows as reusable skills:

```rust
SkillRegistry::create_from_experience(task, approach)
```

This generates a directory slug from the task description, creates the directory, writes a `SKILL.md` with the task as the heading and the approach as the body, and registers the skill in memory.

---

## How It All Works Together

```
Session Start
    │
    ▼
1. MemoryStore.load_memory() → frozen snapshot (MEMORY.md + USER.md)
    │
    ▼
2. SkillRegistry.discover() → list of available skills
    │
    ▼
3. PromptBuilder: memory + skills + semantic digest in volatile tier
    │
    ▼
4. The agent works, using tools:
   ├─ memory tool → writes to MEMORY.md/USER.md (files saved immediately,
   │                 prompt unchanged — frozen snapshot)
   ├─ memory_absorb → saves facts to semantic store (full absorb pipeline)
   ├─ memory_search → queries the semantic store
   ├─ memory_digest → pulls relevant context mid-session
   └─ skill tool → loads full SKILL.md on demand
    │
    ▼
5. Session ends → coordinator absorbs findings into memory
    │
    ▼
6. (Optional) Distillation → promotes run facts to durable knowledge
    │
    ▼
7. Next session: updated snapshot from file memory + richer semantic store
```

### Role Separation

| System | What goes in | Retrieval | Cost |
|--------|-------------|-----------|------|
| `MEMORY.md` | Environment facts, tool lessons, conventions | Always in prompt (~2 KB) | Zero token overhead |
| `USER.md` | User preferences, style, habits | Always in prompt (~1.3 KB) | Zero token overhead |
| Semantic store | Contacts, research findings, company profiles | On-demand via search/digest | Embedding + LLM calls |
| Skills | Reusable workflows, methodology | Lazy-loaded via `skill` tool | Only when used |

---

## Examples

### Saving a lesson to file memory

```
Agent: memory(
  action="add",
  target="memory",
  content="LinkedIn returns HTTP 999 without a proxy. Use search_social with a fallback to web_search."
)
```

This appends the fact to `MEMORY.md`. In the next session, the agent will see this bullet point in its system prompt.

### Remembering a user preference

```
Agent: memory(
  action="add",
  target="user",
  content="The user works in B2B SaaS and is interested in the EU market."
)
```

This appends to `USER.md`. The preference is available in every subsequent session.

### Absorbing a durable finding

```
Agent: memory_absorb(
  facts=[{
    content: "Acme Corp CTO is Ivan Petrov, email ivan@acme.com (verified 2026-08)",
    confidence: 0.9,
    tags: ["contact", "verified"],
    metadata: {
      entities: [{name: "Ivan Petrov", type: "person"}, {name: "Acme Corp", type: "company"}],
      relations: [{from: "Ivan Petrov", to: "Acme Corp", relation: "works_at"}]
    }
  }],
  scope="agent",
  source="session:abc123"
)
```

This runs the full absorb pipeline: the fact is validated, scanned for secrets, consolidated with similar facts, embedded, deduplicated, classified, and stored. The entity graph automatically gets nodes for Ivan Petrov and Acme Corp with a `works_at` edge.

### Searching for known information

```
Agent: memory_search(query="Acme Corp CEO", top_k=5, scope="agent")
```

Returns the top 5 hybrid-matching facts with their short ids, scores, and content.

### Getting a mid-session digest

```
Agent: memory_digest(topic="competitor analysis", max_chars=2000)
```

Returns a deterministic digest of relevant memories with real ids, helping the agent check what is already known before re-researching.

### Boosting a useful fact

```
Agent: memory_boost(id="a1b2c3d4", delta=+0.5)
```

Raises the importance of a fact that proved useful, so it ranks higher in future searches and digests.