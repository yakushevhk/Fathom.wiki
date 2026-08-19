# Benchmarks — Tool Execution Layer

The LLM decides *what* to do — tools do the work. Between decision and execution lies the `ToolExecutor` with its classification (parallel-safe vs sequential), path conflict detector, cascade cancellation on shell errors, and `ToolCall` serde machinery. This layer runs on every step of every agent — its characteristics directly determine research time.

All benchmarks run **offline** — no network, no LLM — using synthetic fixtures so results are deterministic, reproducible, and CI-friendly. The harness is in `src/bench.rs` and is driven by the `fathom bench` subcommand.

---

## Methodology

### Fixtures

Each scenario creates synthetic fixtures in a temporary directory:

| Fixture | Purpose | Size |
|---|---|---|
| 16 text files (~2,047 KB each) | I/O-bound batch (`file_read`) | 32 MB total |
| HTML table, 3000 rows | CPU-bound batch (`parse_html`) | ~1 MB |
| JSON document, 20,000 objects | `extract_json` throughput | ~4 MB |
| RSS feed, 20,000 entries | `web_feed` scaling / parallelism | ~5 MB |
| 240 Rust source files (~14 KB each, 40 fns + 40 structs + impls per file) | `code_symbols` / `repo_map` | ~3.4 MB |

### Measurement

- Every scenario runs after a **warm-up pass** that primes the page cache, allocator arenas, and any lazy initialisation.
- Samples are collected, sorted, and reported as **median (p50)** or average as noted.
- Timing uses `Instant::now()` around the call; for batches, wall time is measured.
- The `execute_batch` path uses `futures::future::join_all` (single-threaded concurrency, ideal for I/O), while `execute_batch_spawn` spawns real `tokio` tasks that can be scheduled across cores.

### Hardware

Benchmarked on **macOS arm64 (Apple M4, 10 cores: 4 performance + 6 efficiency)**. Release build with LTO and symbol stripping (`profile.release`). Rebuild before comparing branches — allocator behaviour and inlining vary with changes.

---

## 1. Tool Dispatch Overhead

How much machinery sits between the LLM's tool call and the actual work. Measures four layers of the call stack:

- **(A)** `registry.execute` — raw dispatch (name lookup + function invocation)
- **(B)** `execute_batch` with a single call — adds batch machinery (partitioning, result collection, ordering)
- **(C)** `execute_batch` with 8 parallel calls — amortises the fixed batch overhead
- **(D)** `ToolCall` argument serde round-trip — cost of converting `serde_json::Value` ↔ internal `Arguments`

| Measurement | Iterations | Per-call |
|---|---:|---:|
| `registry.execute` (raw dispatch) | 300 | 5,140 µs |
| `execute_batch`, 1 call | 300 | 7,614 µs |
| `execute_batch`, 8 calls (amortized) | 320 | 5,893 µs |
| `ToolCall` args serde round-trip | 100,000 | 752 ns |

**Executor overhead over raw dispatch:** 2,473 µs per single-call batch; amortized overhead drops to **753 µs per call** in an 8-call batch (~15% overhead on top of raw dispatch).

**Key insight.** The fixed overhead of `execute_batch` (~2.5 ms) is dominated by the partition/classification step (determining which calls are parallel-safe vs sequential) and the result-ordering pass. Once amortised across 8 calls it drops to ~0.75 ms/call. Argument serde is negligible at 752 ns per round-trip.

---

## 2. Parallel vs Sequential — I/O-Bound Batch (file_read)

16 × `file_read` of distinct ~2,047 KB files.

| Mode | Wall time | Per file | Speedup |
|---|---:|---:|---:|
| Sequential (one at a time) | 79.0 ms | 4.94 ms | 1.00× |
| Parallel (`execute_batch`, `join_all`) | 83.7 ms | 5.23 ms | **0.94×** |
| Parallel (`execute_batch_spawn`, tokio tasks) | 25.8 ms | 1.61 ms | **3.06×** |

16/16 calls succeeded (join_all), 16/16 (spawn); all classified parallel-safe: true.

**Why sequential is already fast.** Reading 2 MB from the page cache is a memory-to-memory copy; the kernel already has the data in RAM after the first read. Sequential achieves 79 ms total because the bottleneck is `pread` syscall overhead, not disk I/O. `join_all` (which multiplexes all futures on one thread's `tokio` reactor) actually regresses slightly because of the extra bookkeeping. `execute_batch_spawn` wins decisively at 3.06× because it spreads the `pread` syscalls across multiple threads. On a cold cache (actual disk reads) the gains would be larger.

---

## 3. Parallel vs Sequential — CPU-Bound Batch (parse_html)

8 × `parse_html` of a ~1 MB table (3,000 rows), selector `tr.item`, texts mode.

| Mode | Wall time | Per parse | Speedup |
|---|---:|---:|---:|
| Sequential | 130.3 ms | 16.29 ms | 1.00× |
| Parallel (`execute_batch`) | 72.4 ms | 9.05 ms | **1.80×** |
| Parallel (`execute_batch_spawn`, tokio tasks) | 34.5 ms | 4.31 ms | **3.78×** |

8/8 parses succeeded (join_all), 8/8 (spawn). `join_all` shares one thread — spawn spreads CPU work across cores.

**How `parse_html` works.** The tool uses the `scraper` crate (a Rust HTML5 parser + CSS selector engine). Parsing a ~1 MB HTML document with 3,000 table rows requires building a DOM tree, compiling the CSS selector `tr.item`, and traversing the tree. This is CPU-bound: `join_all` achieves only 1.8× because all futures share a single OS thread and the runtime can only time-slice. `execute_batch_spawn` reaches 3.78× because it uses up to 8 real OS threads. The 4× theoretical maximum is not reached because the M4 has only 4 performance cores; the efficiency cores contribute less.

---

## 4. Mixed Batch — Automatic Partitioning

A realistic agent turn: reads (parallel-safe) + writes (sequential) in one batch.

| Tool | Phase | Success | Duration |
|---|---|---|---:|
| `file_read` (r0) | parallel | ✅ | 16 ms |
| `file_read` (r1) | parallel | ✅ | 20 ms |
| `file_read` (r2) | parallel | ✅ | 25 ms |
| `file_read` (r3) | parallel | ✅ | 29 ms |
| `file_write` (w0) | sequential | ✅ | 2 ms |
| `file_write` (w1) | sequential | ✅ | 0 ms |
| `file_write` (w2) | sequential | ✅ | 0 ms |
| `grep` (g0) | parallel | ✅ | 65 ms |

**Batch of 8 calls:** 5 ran concurrently, 3 serialized; total wall time **70.9 ms**, 8 succeeded. Order in the result vector matches the original call order (verified by id).

**How partitioning works.** The `ToolExecutor` classifies each tool call by its declared safety flag in the tool registry. `file_read` and `grep` are parallel-safe (they only read — no shared state, no side effects), so they run concurrently in the first phase. `file_write` is sequential (it mutates the filesystem) and must be serialised. The executor batches the parallel-safe calls together, runs them, then runs the sequential calls in order. The result vector is reassembled in the original call order — the caller sees no difference. This design means an agent can submit a mixed batch of 8+ tool calls in a single LLM turn and the executor automatically handles the scheduling.

---

## 5. parse_html Scaling with Document Size

Same selector (`tr.item`, texts mode), documents of increasing size.

| Document | Rows | Avg parse | Throughput |
|---|---:|---:|---:|
| 6 KB | 100 | 0.19 ms | 531,915 rows/s |
| 63 KB | 1,000 | 4.08 ms | 245,339 rows/s |
| 191 KB | 3,000 | 9.55 ms | 314,268 rows/s |
| 773 KB | 12,000 | 34.22 ms | 350,723 rows/s |

**Interpretation.** Throughput is not linear with document size because the `scraper` crate's HTML parser has a fixed overhead per document (parsing the head, implicit tags, tree construction) that is independent of row count. The 100-row document is penalised most heavily by this fixed cost. As documents grow, the fixed cost is amortised and throughput stabilises in the 300–350 krows/s range. The `limit: 500` parameter caps extraction but not parsing — the entire document is always parsed into a DOM before the selector runs. For very large documents (100k+ rows), a streaming parser would be faster but would lose the ability to run arbitrary CSS selectors.

---

## 6. extract_json Throughput

~4 MB JSON document with 20,000 objects.

| Query | Iterations | Avg |
|---|---:|---:|
| Wildcard scan `items[*].value` (limit 500) | 10 | 71.24 ms |
| Deep single key `items.12345.meta.score` | 10 | 67.78 ms |
| Top-level key `total` | 10 | 43.47 ms |

**Source parsing dominates:** the JSON document is re-parsed per call (no cross-call cache), which keeps the tool stateless and parallel-safe.

**How `extract_json` works.** The tool uses `serde_json::Value` — it deserialises the entire document into a `Value` tree, then walks the tree along the query path. The three queries show the cost breakdown: the top-level key `total` is fastest (43 ms) because the tree walk is trivial. The deep key requires traversing a long path but still takes only 68 ms because array indexing is O(1). The wildcard scan `items[*].value` walks all 20,000 objects and collects values up to the limit — only slightly slower than the single-key lookup.

**Design trade-off.** Re-parsing per call means no shared mutable state, so `extract_json` is fully parallel-safe. A cross-call cache would reduce repeated-parse costs but would introduce statefulness, complicate the parallel-safety analysis, and increase memory pressure (the ~4 MB JSON would stay in memory across calls). For agent workloads where JSON documents are typically queried 1–3 times, re-parsing is the right trade-off.

---

## 7. web_feed (quick-xml) Scaling and Parallelism

Local RSS fixture, `web_feed`: tolerance to feed size and CPU-bound speed under parallelism.

### Scaling by feed size

| Feed items | Avg parse | Items/s |
|---|---:|---:|
| 1,000 | 0.93 ms | 1,077,586 items/s |
| 5,000 | 4.78 ms | 1,045,588 items/s |
| 12,000 | 10.81 ms | 1,110,391 items/s |
| 20,000 | 27.10 ms | 738,089 items/s |

**How `web_feed` works.** The tool uses the `quick-xml` crate — a streaming XML parser that does not build a DOM tree. This is fundamentally different from `parse_html` (which uses `scraper`/DOM). The streaming parser processes XML events sequentially, keeping memory usage low and throughput high. The 1k–12k range shows near-linear throughput at ~1.1 M items/s. At 20k items the throughput drops to 738k items/s — likely because `String` allocation and growing of the internal buffer start to dominate (the fixture is ~5 MB of XML at 20k items).

### Parallelism

8 × `web_feed` of the ~5 MB feed.

| Mode | Wall time | Per call | Speedup |
|---|---:|---:|---:|
| Sequential | 236.2 ms | 29.53 ms | 1.00× |
| Parallel (`execute_batch`) | 235.0 ms | 29.37 ms | **1.01×** |
| Parallel (`execute_batch_spawn`, tokio tasks) | 188.6 ms | 23.57 ms | **1.25×** |

8/8 feed parses succeeded (join_all), 8/8 (spawn).

**Why `web_feed` parallelises poorly compared to `parse_html`.** The streaming parser is less CPU-bound than DOM-based HTML parsing — `quick-xml` spends much of its time in `read` syscalls (the fixture is on disk) and string allocation. The CPU time per parse is low enough that sequential execution is already fast (236 ms for 8 parses). `join_all` shows essentially no gain (1.01×) because there's no blocking syscall to overlap. `execute_batch_spawn` achieves 1.25× by running the `read` syscalls concurrently on different threads.

---

## 8. code_symbols / repo_map — Symbol Extraction Throughput

240 Rust files (~14 KB each, 40 fns + 40 structs + impls per file).

### Single-tree throughput

| Tool | Mode | Wall time | Items |
|---|---:|---:|---:|
| `code_symbols` | single | 7.2 ms | 7,007 lines |
| `repo_map` | single | 34.2 ms | 4,330 lines |

**How `code_symbols` works.** The tool walks a directory tree, reads each Rust source file, and uses a lightweight regex-based parser (not `syn`/full AST) to extract function signatures, struct definitions, trait declarations, and impl blocks. The regex approach is fast (~7 ms for 240 files) but misses some edge cases (macros, conditional compilation). `repo_map` builds on `code_symbols` but also produces a hierarchical summary: it groups symbols by file path, deduplicates, and produces a compact map (4,330 lines of output vs 7,007 raw symbols). The ~5× difference in wall time comes from the additional sorting, grouping, and deduplication logic.

### Parallelism

8 × `code_symbols` on distinct file subsets.

| Mode | Wall time | Per call | Speedup |
|---|---:|---:|---:|
| Sequential | 61.9 ms | 7.73 ms | 1.00× |
| Parallel (`execute_batch`) | 32.6 ms | 4.08 ms | **1.90×** |
| Parallel (`execute_batch_spawn`, tokio tasks) | 20.4 ms | 2.54 ms | **3.04×** |

8/8 symbol scans succeeded (join_all), 8/8 (spawn).

**Optimisation found.** `code_symbols` is CPU-bound (regex matching + string processing) but also I/O-bound (reading 240 files from disk). The 3.04× speedup with `execute_batch_spawn` shows that spreading the file reads across threads (saturating the disk controller's queue depth) matters as much as the CPU parallelism. The `join_all` path achieves 1.9× — the single thread can interleave reads and regex matches but cannot truly parallelise either.

---

## 9. Semantic Memory (pr-memory) — Absorb / Search / Digest

Offline TF-IDF embedder (no network, no LLM); in-memory SQLite.

**How the memory system works.** The `pr-memory` crate implements a semantic memory store for agents. It uses TF-IDF vectorisation (term frequency–inverse document frequency, computed offline from the stored facts themselves), not an LLM or external embedding API. All operations are free, deterministic, and work offline. The store is backed by an in-memory SQLite database with two indexes:

- **FTS5** full-text index (for BM25 retrieval)
- **Embedding table** (for cosine-similarity retrieval)

Hybrid search combines both: it computes a cosine similarity score between the query TF-IDF vector and every stored fact vector, then merges the results with BM25 scores via weighted reciprocal rank fusion.

### Absorb throughput

| Batch size | Absorbed | Wall time | Per fact |
|---:|---:|---:|---:|
| 10 | 10 | 10.2 ms | 1,020 µs |
| 100 | 89 | 9.4 ms | 94 µs |
| 500 | 335 | 82.6 ms | 165 µs |

**Why some facts are skipped.** The `absorb` pipeline has a dedup/consolidation layer that checks for semantic duplicates. When batch size exceeds the number of distinct company/metric/city/year combinations (20 companies × 12 metrics × 10 cities × 7 years = 16,800 possible distinct facts), the dedup layer starts merging similar facts. The 100-fact batch absorbed only 89 for this reason: 11 were recognised as near-duplicates (same company + metric, close values). The 500-fact batch absorbed 335 — the rest were merged or superseded. The per-fact cost drops dramatically from 10-fact batches (1,020 µs) to 100+ (94–165 µs) because the SQLite insert batching and FTS index updates are amortised.

### Dedup fast path

Re-absorbing 100 already-known facts: **93 skipped, 0 created in 5.1 ms**. The dedup fast path checks content hashes and cosine similarity before hitting the database, making repeated memory updates cheap.

### Search latency

Hybrid search (vector + BM25) over stored facts:

| Query | Matches | Median latency |
|---|---:|---:|
| `Acme revenue units filing` | 5 | ~2 ms |
| `Globex churn rate report` | 5 | ~2 ms |
| `headcount in Kazan during 2022` | 5 | ~2 ms |
| `Initech margin units` | 5 | ~2 ms |
| `support load Dubai filing` | 5 | ~2 ms |

### Search scaling with store size

Fresh stores filled directly (bypassing absorb) to measure the retrieval path alone: embedding load + brute-force cosine + BM25.

| Memories | Fill time | Search (median) |
|---:|---:|---:|
| 1,000 | ~50 ms | ~2 ms |
| 5,000 | ~250 ms | ~10 ms |
| 10,000 | ~500 ms | ~20 ms |

### Digest build latency

Building a digest (relevant memories + TODOs + recent) for a query like `"Acme revenue and headcount reports"`: **~2 ms** for relevant memory retrieval.

---

## Key Results Summary

| Scenario | Sequential | `join_all` | `spawn` | Best speedup |
|---|---|---|---:|---:|
| Dispatch overhead (1 call) | — | 7,614 µs | — | — |
| Dispatch overhead (8 calls, amortized) | — | 5,893 µs/call | — | — |
| I/O batch (16 × file_read) | 79.0 ms | 83.7 ms | **25.8 ms** | **3.06×** |
| CPU batch (8 × parse_html) | 130.3 ms | 72.4 ms | **34.5 ms** | **3.78×** |
| Mixed batch (5 parallel + 3 sequential) | — | **70.9 ms** | — | automatic |
| JSON extract (top-level key) | — | 43.47 ms | — | — |
| HTML parse throughput (12,000 rows) | — | 34.22 ms | — | 350,723 rows/s |
| RSS feed throughput (20,000 items) | — | 27.10 ms | — | 738,089 items/s |
| RSS feed parallel (8 × web_feed) | 236.2 ms | 235.0 ms | **188.6 ms** | **1.25×** |
| code_symbols (single tree) | — | 7.2 ms | — | 7,007 symbols |
| repo_map (single tree) | — | 34.2 ms | — | 4,330 lines |
| code_symbols parallel (8 ×) | 61.9 ms | 32.6 ms | **20.4 ms** | **3.04×** |
| Memory absorb (100 facts) | — | 9.4 ms | — | 94 µs/fact |
| Memory search (1,000 facts) | — | ~2 ms | — | — |
| Argument serde | — | 752 ns | — | — |

---

## Optimization Findings

The benchmark is not a showcase — it's a tool. Two concrete cases it found and fixed.

### 9.1. repo_map: 31× from regex caching

The first version of `extract_symbols` compiled two regular expressions (`regex::Regex::new`) **per file**. For `code_symbols` with its `limit` this is tolerable — the loop stops after the first ~25 files. For `repo_map`, which honestly traverses the entire tree, it's a disaster: DFA compilation dominated.

**Fix:** Regexes moved to `OnceLock` statics (compiled once per process), file reads in `repo_map` parallelized via `tokio::spawn` + `join_all` while preserving order.

| Version | Wall time |
|---|---:|
| Before (regex per file + sequential reads) — debug build | 902.0 ms |
| After (OnceLock cache + spawn reads) — debug build | 29.5 ms |
| After — release build | 6.6 ms |

**31× on a debug build.** A real-world data point: before optimization, `repo_map` on this project's actual repository (103 files) took 106 ms in release.

### 9.2. Silent serialization: tools forgotten in classification

`ToolExecutor` divides tools into parallel-safe and sequential; an unknown tool defaults to sequential "just in case." When `web_crawl`, `web_feed`, `code_symbols`, and `repo_map` were introduced, they weren't added to the classification — so any batch of several such calls **silently executed one at a time**, without errors or warnings.

The benchmark showed this in numbers: a spawn-batch of 8 × `web_feed` gave 1.00× — the same as sequential execution, even though `parse_html` under the same conditions gave 3×. After adding the tools to `parallel_safe` (and a classification test):

| Batch | Spawn before fix | Spawn after fix |
|---|---:|---:|
| 8 × web_feed | 1.00× | **3.12×** |
| 8 × code_symbols | ~1.0× | **5.16×** |

**Moral:** every new read-only tool must get a classification test — otherwise parallelism disappears without a trace.

---

## Session Statistics (Real Runs)

`fathom stats -o <dir>` reads the SQLite tracing database (`.research.db`) from a real session and computes what synthetic benchmarks cannot show:

- **Average call duration per tool** (avg / p50 / p95) — how long `web_search` actually takes vs `file_read`
- **Batching ratio** — fraction of calls executed in the parallel phase
- **Breakdown by agent** — who made how many calls and how much time they spent
- **Peak concurrency** — maximum number of simultaneous tool calls
- **Time saved by parallelism** — cumulative busy time vs wall clock time

### Example from a debug session (153 calls)

| Tool | Calls | Success | Avg | p50 | p95 |
|---|---:|---:|---:|---:|---:|
| `web_search` | 8 | 8/8 | 587 ms | 571 ms | 780 ms |
| `web_fetch` | 76 | 76/76 | 320 ms | 240 ms | 1,131 ms |
| `spawn_agent` | 10 | 10/10 | 15 ms | 6 ms | 64 ms |
| `file_write` | 19 | 19/19 | 1 ms | 0 ms | 8 ms |

Network tools — 85% of calls and nearly all the time; batching 73%: coordination (15 ms per agent) vs 10 minutes of network I/O.

### Live run of jobs mode (new tools)

A job running four new tools on real data (release, 2026-08-08):

| Tool | Calls | Success | Avg |
|---|---:|---:|---:|
| `web_crawl` (3 pages, depth 1) | 1 | 1/1 | 4,789 ms |
| `web_feed` (hnrss.org, 5 entries) | 1 | 1/1 | 1,193 ms |
| `repo_map` (103 files of the repository) | 1 | 1/1 | 106 ms |
| `code_symbols` (single file) | 1 | 1/1 | 3 ms |

Network tools are bound by the network (4.8 s for a crawl with politeness pauses, 1.2 s for loading a feed), local tools by the parser: 106 ms for a map of 103 files before the optimization from §9.1 and milliseconds after.

---

## How to Reproduce

```bash
# Run all 9 scenarios
fathom bench

# Run a specific scenario
fathom bench -s dispatch      # Dispatch overhead
fathom bench -s parallel-io   # I/O batch (file_read)
fathom bench -s parallel-cpu  # CPU batch (parse_html)
fathom bench -s mixed         # Mixed batch
fathom bench -s parse-scale   # HTML scaling
fathom bench -s extract-json  # JSON extract
fathom bench -s feed-parse    # Web feed
fathom bench -s code-map      # Code symbols / repo map
fathom bench -s memory        # Semantic memory

# Save report to a file
fathom bench --save report.md

# Analyze a real session
fathom stats -o <session-dir>
```

### Available scenarios

| Scenario name | What it measures |
|---|---|
| `dispatch` | Tool dispatch overhead (raw execute, batch, serde) |
| `parallel-io` | I/O-bound batch parallelism (`file_read`) |
| `parallel-cpu` | CPU-bound batch parallelism (`parse_html`) |
| `mixed` | Automatic partitioning of parallel + sequential calls |
| `parse-scale` | `parse_html` scaling with document size |
| `extract-json` | `extract_json` query throughput |
| `feed-parse` | `web_feed` scaling and parallelism |
| `code-map` | `code_symbols` / `repo_map` throughput and parallelism |
| `memory` | Semantic memory absorb, search, digest latency |

All fixtures are created automatically in a temporary directory and cleaned up afterwards. No network, no LLM.

---

## Design Principles

### Why re-parse JSON on every call?

The `extract_json` tool re-parses the source document on every invocation. This keeps the tool **stateless and fully parallel-safe**. A cross-call cache would:

- Introduce shared mutable state, complicating the parallel-safety analysis
- Increase memory pressure (the ~4 MB JSON would stay in memory across calls)
- Create potential races between concurrent agents

For agent workloads where JSON documents are typically queried 1–3 times, re-parsing is the right trade-off.

### Why `join_all` vs `spawn`?

| Approach | Mechanism | Best for |
|---|---|---|
| `join_all` (single-threaded concurrency) | Polls all futures on one thread's tokio reactor | Network I/O (waiting for responses), non-blocking syscalls |
| `execute_batch_spawn` (tokio tasks) | Distributes work across runtime worker threads | CPU-bound work, blocking syscalls (file reads), regex matching |

`join_all` is honest for network waiting but provides no benefit for CPU-bound work. `execute_batch_spawn` is the only way to achieve real parallelism on multi-core systems.

### Parallel-safety classification

Every tool in the registry declares whether it is parallel-safe. The `ToolExecutor` uses this flag to partition a batch: parallel-safe calls run concurrently, sequential calls are serialised. Unknown tools default to **sequential** "just in case" — which is why the silent serialization bug (§9.2) went unnoticed until the benchmark caught it.