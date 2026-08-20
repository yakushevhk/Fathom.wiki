# HTTP API Reference

Fathom provides a REST API built on **Axum** for programmatic control of its autonomous AI workers. The API exposes session lifecycle management, agent inspection, live event streaming, operator-in-the-loop controls (steering, question/answer, tool-call approval), a long-term semantic memory store, a durable background jobs subsystem, computer use (screen streaming, human takeover, file operations), a credentials vault, coworker profiles, channels, schedules, session replay, a governance/policy engine, observability metrics, notification testing, and an AG-UI event stream. All endpoints under `/api/v1` are protected by authentication and rate limiting when configured.

---

## Quick Start

```bash
# Start the server
fathom serve --port 8080

# Health check
curl http://localhost:8080/health

# Create a session
curl -X POST http://localhost:8080/api/v1/sessions \
  -H "Content-Type: application/json" \
  -d '{"query":"Research the AI agent market"}'

# List sessions
curl http://localhost:8080/api/v1/sessions
```

**Base URL:** `http://localhost:8080`

---

## Starting the Server

```bash
fathom serve [OPTIONS]
```

| Option | Environment | Default | Description |
|--------|-------------|---------|-------------|
| `--port <PORT>` | — | `8080` | TCP port to listen on |
| `--host <HOST>` | — | `127.0.0.1` | Address to bind (loopback-only when no API keys are set) |

The server refuses to bind a non-loopback address without API keys. This is a security measure: exposing the agent fleet to the network requires `FATHOM_API_KEYS` — otherwise any browser tab or LAN host could create, steer, or cancel sessions.

---

## Authentication

If `FATHOM_API_KEYS` (comma-separated list of keys) is set, all `/api/v1/*` requests require an API key. When multiple keys are configured, each key is registered with a human-readable name derived from a hash — the auth middleware validates the key, extracts the principal name, and attaches it to the request for rate-limiting and logging.

**Two supported header formats:**

```bash
# Authorization: Bearer
curl -H "Authorization: Bearer your-key" http://localhost:8080/api/v1/sessions

# X-Api-Key
curl -H "X-Api-Key: your-key" http://localhost:8080/api/v1/sessions
```

The `Authorization: Bearer` header is checked first; if absent, the `X-Api-Key` header is used. If neither is present or the key is invalid, the server returns `401 Unauthorized`. If `FATHOM_API_KEYS` is not set, access is open (development only).

**Public endpoints** (`/health`, `/metrics`, `/dashboard`) are not protected, but the dashboard's data fetches all go through the protected `/api/v1` endpoints.

---

## Rate Limiting

Sliding-window request limit per client identity (the authenticated principal name, or the client IP when auth is disabled).

| Setting | Default | Override |
|---------|---------|----------|
| Requests per minute | **120** | `FATHOM_RATE_LIMIT` environment variable |

Each client's window is tracked independently — a burst of requests from one client does not affect another client's budget. On exceeding the limit, the server returns `429 Too Many Requests`. Public endpoints (`/health`, `/metrics`, `/dashboard`) are exempt from rate limiting.

---

## CORS

When API keys are enabled (`FATHOM_API_KEYS` is set), CORS is permissive (all origins allowed). When auth is disabled (local dev), CORS is restrictive — a malicious web page must not be able to drive the agent fleet. For production with custom origins, configure allowed origins in code (`crates/server/src/lib.rs`).

---

## Endpoints

### `GET /health`

Health check — returns `200 OK` with the current server status and a count of active sessions.

**Response 200:**
```json
{
  "status": "ok",
  "active_sessions": 2
}
```

---

### `GET /metrics`

Prometheus metrics in text exposition format. Exposes counters and histograms for session lifecycle, agent spawning, token usage, tool calls, and HTTP request timing. This endpoint is outside the `/api/v1` namespace and is not rate-limited, making it suitable for Prometheus scrapers.

**Response 200** (text/plain, Prometheus format):
```
pr_sessions_total 42
pr_sessions_active 2
pr_agents_spawned_total 128
pr_tokens_used_total 15234567
pr_tool_calls_total 890
pr_http_requests_total 234
pr_request_duration_seconds_bucket{le="0.1"} 100
pr_request_duration_seconds_bucket{le="1"} 200
pr_request_duration_seconds_bucket{le="+Inf"} 234
pr_request_duration_seconds_sum 45.67
pr_request_duration_seconds_count 234
```

**Available metrics:**

| Metric | Type | Description |
|--------|------|-------------|
| `pr_sessions_total` | Counter | Total sessions created |
| `pr_sessions_active` | Gauge | Currently active sessions |
| `pr_agents_spawned_total` | Counter | Total agents spawned |
| `pr_tokens_used_total` | Counter | Total tokens used |
| `pr_tool_calls_total` | Counter | Total tool calls |
| `pr_http_requests_total` | Counter | HTTP requests to the API |
| `pr_request_duration_seconds` | Histogram | Request duration in buckets (0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0, +Inf) |

Metrics are implemented with lock-free `AtomicU64` counters and gauges. The `sessions_active` gauge is decremented exactly once per session regardless of cancellation path using an `AtomicBool` guard in the session's Drop handler.

---

### `GET /dashboard`

Built-in live dashboard (single HTML file, no build step): session and job tables, agent tree, memory panel, and a live event feed via `EventSource` (`GET /api/v1/events`). Data is polled every 5 seconds. If authorization is enabled (`FATHOM_API_KEYS`), enter the key in the header field — it is saved in `localStorage` and injected into `X-Api-Key`. The route lies outside `/api/v1`; the page itself is not authorized, but all data is fetched only through protected endpoints.

The dashboard provides a one-stop visual overview of the entire research cluster:
- **Sessions table** — which sessions are running/completed/failed
- **Agent tree** — per-session agent hierarchy (depth, role, status, tokens consumed)
- **Live event log** — real-time streaming via `EventSource`
- **Memory store** — semantic memory contents
- **Jobs queue** — durable background jobs with status and logs

---

### `POST /api/v1/sessions`

Create a new research session. The server spawns a coordinator that manages the agent tree, persists progress to SQLite, and streams events to subscribers. The session runs asynchronously — the response returns immediately with the session ID and status.

**Request:**
```json
{
  "query": "Research the AI agent market",
  "api_key": "sk-optional-key",
  "output_dir": "my-research"
}
```

**Request fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `query` | string | ✅ | Research query (non-empty) |
| `api_key` | string | ❌ | Override LLM key for this session |
| `output_dir` | string | ❌ | Single relative directory name override (sanitized: no path separators, no `..`, no absolute paths) |

The `output_dir` field is validated to prevent directory traversal: it must be a single relative directory name with no slashes, backslashes, or `..` components. The server creates `<output_dir>/<session_id>` as the working directory. If omitted, the configured default output directory is used.

**Response 201:**
```json
{
  "id": "019fd38a-9a7c-7322-a671-64427832f0eb",
  "status": "running",
  "query": "Research the AI agent market",
  "output_dir": "./research-output/019fd38a-..."
}
```

**Errors:**
| Status | Condition |
|--------|-----------|
| `400` | Empty query or invalid `output_dir` |
| `500` | LLM API key not configured (or filesystem error) |

**curl example:**
```bash
curl -X POST http://localhost:8080/api/v1/sessions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-key" \
  -d '{"query": "Find contacts of fintech startup CEOs in Dubai"}'
```

---

### `GET /api/v1/sessions`

List all sessions. Results are read from the persistent SQLite database and include both active and completed sessions.

**Response 200:**
```json
{
  "sessions": [
    {
      "id": "019fd38a-9a7c-7322-a671-64427832f0eb",
      "query": "Research the AI agent market",
      "status": "completed",
      "output_dir": "./research-output",
      "total_tokens": 890042,
      "total_agents": 3,
      "created_at": "2026-08-05T14:55:00Z",
      "updated_at": "2026-08-05T14:58:00Z",
      "active": false
    }
  ],
  "count": 1
}
```

**Session statuses:** `running`, `completed`, `failed`, `cancelled`

The `active` field indicates whether the session is currently executing in-process (tracked in the server's active sessions map).

**curl example:**
```bash
curl http://localhost:8080/api/v1/sessions \
  -H "Authorization: Bearer your-key"
```

---

### `GET /api/v1/sessions/:id`

Status of a specific session.

**Response 200:**
```json
{
  "id": "019fd38a-9a7c-7322-a671-64427832f0eb",
  "query": "Research the AI agent market",
  "status": "running",
  "output_dir": null,
  "total_tokens": 450000,
  "total_agents": 3,
  "created_at": "2026-08-05T14:55:00Z",
  "updated_at": "2026-08-05T14:56:00Z",
  "active": true
}
```

**Errors:**
| Status | Condition |
|--------|-----------|
| `404` | Session not found |

**curl example:**
```bash
curl http://localhost:8080/api/v1/sessions/019fd38a-9a7c-7322-a671-64427832f0eb \
  -H "Authorization: Bearer your-key"
```

---

### `GET /api/v1/sessions/:id/results`

Results of a completed session. Reads the output directory on disk: the `summary.md` file and all individual finding markdown files from the `findings/` subdirectory. Findings are returned in alphabetical order by filename.

**Response 200:**
```json
{
  "session_id": "019fd38a-9a7c-7322-a671-64427832f0eb",
  "status": "completed",
  "output_dir": "./research-output",
  "total_tokens": 890042,
  "total_agents": 3,
  "summary": "## TL;DR\n\nFull summary.md text...",
  "findings": [
    {
      "file": "finding-1.md",
      "content": "Finding content..."
    },
    {
      "file": "finding-2.md",
      "content": "..."
    }
  ]
}
```

**Errors:**
| Status | Condition |
|--------|-----------|
| `404` | Session not found |
| `409` | Session not yet completed (status is `running`, `failed`, or `cancelled`) |

**curl example:**
```bash
curl http://localhost:8080/api/v1/sessions/019fd38a-9a7c-7322-a671-64427832f0eb/results \
  -H "Authorization: Bearer your-key" | jq .
```

---

### `DELETE /api/v1/sessions/:id`

Cancel a running session. Cancels the entire agent tree via a cancellation token (fan-out to all child agents and background spawns), aborts the coordinator background task, decrements the active sessions gauge, and marks the session as `cancelled` in the database.

The cancellation is applied layer by layer:
1. The cancellation token cancels in-flight agent operations
2. The outer task handle is aborted
3. The session is marked `cancelled` in the database

This ensures clean shutdown without orphaned child processes.

**Response 200:**
```json
{
  "id": "019fd38a-9a7c-7322-a671-64427832f0eb",
  "status": "cancelled"
}
```

**Idempotent:** re-cancelling a completed session is not an error.

**Errors:**
| Status | Condition |
|--------|-----------|
| `404` | Session not found |
| `409` | Session exists but is not currently running (e.g., already completed) |

**curl example:**
```bash
curl -X DELETE http://localhost:8080/api/v1/sessions/019fd38a-9a7c-7322-a671-64427832f0eb \
  -H "Authorization: Bearer your-key"
```

---

### `POST /api/v1/sessions/:id/steer`

Inject an instruction into a running session (mid-run steering). The instruction is sent through an unbounded mpsc channel to the coordinator, which delivers it to the active agent tree at the next turn boundary. Agents pick up the steering message on their next iteration — the session does not need to be restarted. This is useful for changing research direction, narrowing scope, or correcting course mid-execution.

**Request:**
```json
{
  "message": "Focus only on companies from Kazan"
}
```

**Response 202:**
```json
{
  "id": "019fd38a-9a7c-7322-a671-64427832f0eb",
  "steered": true,
  "message": "Focus only on companies from Kazan"
}
```

**Errors:**
| Status | Condition |
|--------|-----------|
| `400` | Empty message |
| `404` | Session not found |
| `409` | Session exists but is not running, or the steering channel is closed (session is shutting down) |

**curl example:**
```bash
curl -X POST http://localhost:8080/api/v1/sessions/019fd38a-9a7c-7322-a671-64427832f0eb/steer \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-key" \
  -d '{"message": "Focus only on companies from Kazan"}'
```

---

### `POST /api/v1/sessions/:id/answer`

Answer an agent's question (`question` tool) waiting for an operator. When an agent invokes the `question` tool, it emits a `question_asked` event with a `request_id`. The agent pauses and waits for the operator's response. The HTTP client extracts the `request_id` from the SSE event stream and sends the answer through this endpoint. The answer is forwarded through a oneshot channel to the waiting agent, which resumes execution with the operator's input.

**Request:**
```json
{
  "request_id": "019fe7ad-...",
  "text": "Work on the EU region"
}
```

**Response 200:**
```json
{
  "answered": true,
  "request_id": "019fe7ad-..."
}
```

**Errors:**
| Status | Condition |
|--------|-----------|
| `400` | This `request_id` belongs to an approval request — use `/approve` instead |
| `404` | No pending question with this `request_id` (may have already been answered or timed out) |
| `410` | The agent is no longer waiting for this answer (stale or cancelled) |

**Workflow:**
1. Connect to SSE stream (`GET /api/v1/sessions/:id/events`)
2. Listen for `question_asked` events, extract `request_id`
3. POST the answer to `/api/v1/sessions/:id/answer`
4. Agent resumes with the provided text

**curl example:**
```bash
curl -X POST http://localhost:8080/api/v1/sessions/019fd38a-9a7c-7322-a671-64427832f0eb/answer \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-key" \
  -d '{"request_id": "019fe7ad-...", "text": "Work on the EU region"}'
```

---

### `POST /api/v1/sessions/:id/approve`

Approve/deny a side-effect tool call (`approval_tools`). When an agent wants to execute a tool that has side effects (e.g., writing files, sending emails, making API calls), it emits an `approval_requested` event with a `request_id`. The agent pauses and waits for the operator's decision. The HTTP client extracts the `request_id` from the SSE event stream and sends the approval decision through this endpoint.

**Request:**
```json
{
  "request_id": "019fe7ad-...",
  "approved": true
}
```

**Response 200:**
```json
{
  "approved": true,
  "request_id": "019fe7ad-..."
}
```

**Errors:**
| Status | Condition |
|--------|-----------|
| `400` | This `request_id` belongs to a question — use `/answer` instead |
| `404` | No pending approval with this `request_id` |
| `410` | The agent is no longer waiting for this approval |

**curl example:**
```bash
curl -X POST http://localhost:8080/api/v1/sessions/019fd38a-9a7c-7322-a671-64427832f0eb/approve \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-key" \
  -d '{"request_id": "019fe7ad-...", "approved": true}'
```

---

### `GET /api/v1/agents`

List all agents across all sessions, including historical agents from already-completed sessions. Each agent record includes its role (e.g., `researcher`), depth in the agent tree, and token usage.

**Response 200:**
```json
{
  "agents": [
    {
      "id": "019fd38a-...",
      "session_id": "019fd38a-...",
      "role": "researcher",
      "task": "Research performance...",
      "status": "completed",
      "depth": 1,
      "tokens_used": 218567,
      "created_at": "2026-08-05T14:55:00Z",
      "completed_at": "2026-08-05T14:57:00Z"
    }
  ],
  "count": 3
}
```

**curl example:**
```bash
curl http://localhost:8080/api/v1/agents \
  -H "Authorization: Bearer your-key"
```

---

### `GET /api/v1/agents/:id`

Status of a specific agent.

**Response 200:**
```json
{
  "id": "019fd38a-...",
  "session_id": "019fd38a-...",
  "role": "researcher",
  "task": "Research performance...",
  "status": "completed",
  "depth": 1,
  "tokens_used": 218567,
  "created_at": "2026-08-05T14:55:00Z",
  "completed_at": "2026-08-05T14:57:00Z"
}
```

**Errors:**
| Status | Condition |
|--------|-----------|
| `404` | Agent not found |

**curl example:**
```bash
curl http://localhost:8080/api/v1/agents/019fd38a-... \
  -H "Authorization: Bearer your-key"
```

---

## SSE Event Streams

### `GET /api/v1/events` (global) / `GET /api/v1/sessions/:id/events` (per-session)

Server-Sent Events (SSE) stream of agent events. The first endpoint filters by session ID; the second is global (all sessions on the server). Both use a `broadcast::Receiver` subscribed to the server-wide event bus (channel capacity: 1024 events).

**SSE format (each event is a JSON line):**
```
event: message
data: {"type":"agent_spawned","id":"...","role":"researcher","depth":1}
```

The session-filtered variant snapshots the agent set from the database at connect time. Agents spawned after connection are discovered via a DB lookup on first sight, with a negative cache to avoid re-querying agents proven to belong to other sessions. The stream includes a keep-alive heartbeat to prevent proxy timeouts.

**Event types:**

| `type` field | Description |
|--------------|-------------|
| `session_started` | A new session began execution |
| `session_completed` | Session finished successfully |
| `session_failed` | Session terminated with an error |
| `session_forked` | A session spawned a child session |
| `agent_spawned` | A new agent was created (includes `parent`, `role`, `depth`) |
| `agent_state_changed` | Agent transitioned to a new state |
| `agent_completed` | Agent finished its work |
| `agent_failed` | Agent encountered an error |
| `tool_call_started` | Agent began executing a tool |
| `tool_call_completed` | Tool returned a result |
| `llm_stream_chunk` | Streaming text delta from the LLM |
| `question_asked` | Agent invoked the `question` tool — includes `request_id` |
| `approval_requested` | Agent wants to run a side-effect tool — includes `request_id` |
| `finding` | Agent discovered a finding |
| `file_change_undone` | A file operation was rolled back |
| `title_generated` | Session title was auto-generated |

**curl example (listening to events):**
```bash
curl -N http://localhost:8080/api/v1/sessions/019fd38a-.../events \
  -H "Authorization: Bearer your-key"
```

```bash
# Global event stream (all sessions)
curl -N http://localhost:8080/api/v1/events \
  -H "Authorization: Bearer your-key"
```

**JavaScript (EventSource) example:**
```javascript
const source = new EventSource('/api/v1/sessions/' + sessionId + '/events');
source.addEventListener('message', (e) => {
  const event = JSON.parse(e.data);
  console.log('Event type:', event.type, event);
});
```

---

## Memory API

Long-term semantic memory store. All memory endpoints are available only when `[memory] enabled = true` in the server configuration. When memory is disabled, all endpoints return a 503 status.

The memory system uses embeddings for semantic search, supports fact absorption through a pipeline, and provides GC for lifecycle management. Memories are versioned — soft deletes preserve history.

### `GET /api/v1/memories`

List or search memories. Without the `q` query parameter, returns a paginated list with optional filters. With `q`, performs a hybrid search (semantic + keyword) returning the top `top_k` results ranked by relevance score.

**Query parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `q` | string | — | Search query (optional; when absent, returns a list instead of search results) |
| `scope` | string | — | Filter by scope (e.g., `agent`, `session`, `global`) |
| `scope_key` | string | — | Filter by scope-specific key |
| `status` | string | `active` | Filter by status (`active` or `all` to include archived) |
| `limit` | integer | `20` | Max results when listing |
| `top_k` | integer | `10` | Max results when searching |

**Response 200:**
```json
{
  "memories": [
    {
      "id": "019fe796-...",
      "content": "Company X raised $50M Series B led by...",
      "scope": "agent",
      "status": "active",
      "confidence": 0.9,
      "importance": 1.0,
      "tags": ["contact"],
      "created_at": "2026-08-05T14:55:00Z",
      "score": 0.83
    }
  ],
  "count": 1
}
```

**curl examples:**
```bash
# List all active memories
curl http://localhost:8080/api/v1/memories -H "Authorization: Bearer your-key"

# Search memories
curl "http://localhost:8080/api/v1/memories?q=fintech+CEOs+Dubai&top_k=5" \
  -H "Authorization: Bearer your-key"

# List archived memories
curl "http://localhost:8080/api/v1/memories?status=all&scope=agent&limit=50" \
  -H "Authorization: Bearer your-key"
```

---

### `POST /api/v1/memories/absorb`

Save facts via the absorb pipeline. The body is an `AbsorbRequest` containing facts, source, scope, and an optional `dry_run` flag. When `dry_run` is true, the pipeline simulates absorption and returns what would be stored without actually writing to the database.

**Request:**
```json
{
  "facts": [
    {
      "content": "Company X raised $50M Series B led by Sequoia",
      "confidence": 0.9,
      "importance": 1.0,
      "tags": ["funding", "fintech"]
    }
  ],
  "source": "research-session-1",
  "scope": "agent",
  "scope_key": "researcher-1",
  "dry_run": false
}
```

**Request fields:**
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `facts[]` | array | ✅ | Array of fact objects |
| `facts[].content` | string | ✅ | The fact text |
| `facts[].confidence` | number | ❌ | Confidence score (0.0–1.0) |
| `facts[].importance` | number | ❌ | Importance score (0.0–1.0) |
| `facts[].tags` | string[] | ❌ | Tags for categorization |
| `source` | string | ✅ | Origin identifier |
| `scope` | string | ✅ | Scope (`agent`, `session`, `global`) |
| `scope_key` | string | ✅ | Scope-specific key |
| `dry_run` | boolean | ❌ | Simulate without writing |

**Response 200:**
```json
{
  "absorbed": 3,
  "skipped": 1,
  "dry_run": false
}
```

**curl example:**
```bash
curl -X POST http://localhost:8080/api/v1/memories/absorb \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-key" \
  -d '{
    "facts": [{"content": "Company X raised $50M Series B"}],
    "source": "web-search",
    "scope": "agent",
    "scope_key": "researcher-1"
  }'
```

---

### `GET /api/v1/memories/stats`

Returns store-wide statistics: counters by scope and status (active vs. archived), the embedding model name used for vector search, and the entity graph size (number of deduplicated entities across all memories).

**Response 200:**
```json
{
  "total_memories": 152,
  "active": 140,
  "archived": 12,
  "by_scope": {
    "agent": 85,
    "session": 45,
    "global": 22
  },
  "embedding_model": "text-embedding-3-small",
  "entity_graph_size": 67
}
```

**curl example:**
```bash
curl http://localhost:8080/api/v1/memories/stats \
  -H "Authorization: Bearer your-key"
```

---

### `POST /api/v1/memories/distill`

Distill run facts into persistent agent knowledge. Accepts query parameters. The distillation process promotes high-value, cross-session facts from a specific research run into the long-term memory store, making them available for future sessions.

**Query parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `session` | string | ✅ | The session ID whose facts to distill |
| `dry_run` | boolean | ❌ | Simulate without writing |

**Response 200:**
```json
{
  "distilled": 5,
  "dry_run": false
}
```

**curl example:**
```bash
curl -X POST "http://localhost:8080/api/v1/memories/distill?session=019fd38a-..." \
  -H "Authorization: Bearer your-key"

# Dry run first
curl -X POST "http://localhost:8080/api/v1/memories/distill?session=019fd38a-...&dry_run=true" \
  -H "Authorization: Bearer your-key"
```

---

### `POST /api/v1/memories/gc`

Storage garbage collection. Archives expired facts, stale facts, and compacts overgrown scope groups.

**Query parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `ttl_days` | integer | `30` | Age threshold for stale facts |
| `dry_run` | boolean | `false` | Simulate without writing |

**What GC archives:**
- **Expired facts**: memories whose `expires_at` timestamp is in the past
- **Stale facts**: untouched run facts that have not been accessed or modified beyond the TTL threshold
- **Overgrown scope groups**: compacts groups with too many facts into a single consolidated entry (N→1)

**Nothing is deleted** — archived memories remain accessible via `?follow=full_history`.

**Response 200:**
```json
{
  "expired_archived": 5,
  "stale_archived": 12,
  "groups_compacted": 2,
  "facts_compacted": 24,
  "errors": [],
  "dry_run": true
}
```

**curl example:**
```bash
# Dry run
curl -X POST "http://localhost:8080/api/v1/memories/gc?ttl_days=30&dry_run=true" \
  -H "Authorization: Bearer your-key"

# Execute
curl -X POST "http://localhost:8080/api/v1/memories/gc?ttl_days=60" \
  -H "Authorization: Bearer your-key"
```

---

### `GET /api/v1/memories/:id`

Single memory record.

**Query parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `follow` | string | `latest` | `latest` returns current active version; `full_history` traverses the version chain and returns all past versions |

**Response 200 (latest):**
```json
{
  "id": "019fe796-...",
  "content": "Company X raised $50M Series B...",
  "scope": "agent",
  "status": "active",
  "confidence": 0.9,
  "importance": 1.0,
  "tags": ["funding"],
  "created_at": "2026-08-05T14:55:00Z",
  "updated_at": "2026-08-05T14:55:00Z"
}
```

**Response 200 (full_history):**
```json
{
  "id": "019fe796-...",
  "versions": [
    { "content": "...", "created_at": "...", "status": "archived" },
    { "content": "...", "created_at": "...", "status": "active" }
  ]
}
```

**Errors:**
| Status | Condition |
|--------|-----------|
| `404` | Memory not found |

**curl examples:**
```bash
# Latest version
curl http://localhost:8080/api/v1/memories/019fe796-... \
  -H "Authorization: Bearer your-key"

# Full history
curl "http://localhost:8080/api/v1/memories/019fe796-...?follow=full_history" \
  -H "Authorization: Bearer your-key"
```

---

### `DELETE /api/v1/memories/:id`

Archive (soft delete). The memory is marked as archived and excluded from default queries, but its full history is preserved and accessible via `?follow=full_history`.

**Response 200:**
```json
{
  "archived": true,
  "id": "019fe796-..."
}
```

**Errors:**
| Status | Condition |
|--------|-----------|
| `404` | Memory not found |

**curl example:**
```bash
curl -X DELETE http://localhost:8080/api/v1/memories/019fe796-... \
  -H "Authorization: Bearer your-key"
```

---

## Jobs API

Background durable jobs — long-running research tasks executed by a fully detached runner process (`fathom job-run`). Jobs survive server restarts because the registry lives in a shared SQLite database. Jobs submitted via HTTP are visible to `fathom jobs list` in the CLI and vice versa. Each job can be retried automatically on failure (configurable attempts, default: 3).

### `POST /api/v1/jobs`

Submit a durable background job.

**Request:**
```json
{
  "task": "Research the AI agent market",
  "attempts": 3
}
```

**Request fields:**
| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `task` | string | ✅ | — | The job task/command |
| `attempts` | integer | ❌ | `3` | Number of retry attempts on failure |

**Response 201:**
```json
{
  "id": "019fd38a-...",
  "task": "Research the AI agent market",
  "status": "pending",
  "attempts": 3,
  "attempts_made": 0,
  "created_at": "2026-08-05T14:55:00Z"
}
```

**curl example:**
```bash
curl -X POST http://localhost:8080/api/v1/jobs \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-key" \
  -d '{"task": "Research the AI agent market", "attempts": 3}'
```

---

### `GET /api/v1/jobs`

List all jobs.

**Response 200:**
```json
{
  "jobs": [
    {
      "id": "019fd38a-...",
      "task": "Research the AI agent market",
      "status": "running",
      "attempts": 3,
      "attempts_made": 1,
      "created_at": "2026-08-05T14:55:00Z",
      "updated_at": "2026-08-05T14:55:00Z"
    }
  ],
  "count": 1
}
```

**Job statuses:** `pending`, `running`, `completed`, `failed`, `cancelled`

**curl example:**
```bash
curl http://localhost:8080/api/v1/jobs \
  -H "Authorization: Bearer your-key"
```

---

### `GET /api/v1/jobs/:id`

Get job status (full ID or unique prefix).

**Response 200:**
```json
{
  "id": "019fd38a-...",
  "task": "Research the AI agent market",
  "status": "running",
  "attempts": 3,
  "attempts_made": 1,
  "created_at": "2026-08-05T14:55:00Z",
  "updated_at": "2026-08-05T14:55:00Z"
}
```

**Errors:**
| Status | Condition |
|--------|-----------|
| `404` | Job not found |

**curl example:**
```bash
curl http://localhost:8080/api/v1/jobs/019fd38a-... \
  -H "Authorization: Bearer your-key"
```

---

### `GET /api/v1/jobs/:id/log`

Tail the job log (combined stdout+stderr of all attempts).

**Query parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `lines` | integer | `100` | Number of tail lines to return |

**Response 200:**
```json
{
  "id": "019fd38a-...",
  "log": "2026-08-05T14:55:01Z [INFO] Starting research...\n2026-08-05T14:55:02Z [INFO] Searching web...\n",
  "lines": 42
}
```

**Errors:**
| Status | Condition |
|--------|-----------|
| `404` | Job not found |

**curl example:**
```bash
curl http://localhost:8080/api/v1/jobs/019fd38a-.../log \
  -H "Authorization: Bearer your-key"

# Last 50 lines
curl "http://localhost:8080/api/v1/jobs/019fd38a-.../log?lines=50" \
  -H "Authorization: Bearer your-key"
```

---

### `DELETE /api/v1/jobs/:id`

Cancel an active job.

**Response 200:**
```json
{
  "id": "019fd38a-...",
  "status": "cancelled"
}
```

**Errors:**
| Status | Condition |
|--------|-----------|
| `404` | Job not found |

**curl example:**
```bash
curl -X DELETE http://localhost:8080/api/v1/jobs/019fd38a-... \
  -H "Authorization: Bearer your-key"
```

---

### `POST /api/v1/jobs/:id/rerun`

Restart a completed or stuck job. Resets the job status and spawns a new runner process. Useful for recovering from transient failures or re-executing a completed job with updated parameters.

**Response 200:**
```json
{
  "id": "019fd38a-...",
  "status": "pending",
  "rerun": true
}
```

**Errors:**
| Status | Condition |
|--------|-----------|
| `404` | Job not found |

**curl example:**
```bash
curl -X POST http://localhost:8080/api/v1/jobs/019fd38a-.../rerun \
  -H "Authorization: Bearer your-key"
```

---

## Endpoint Summary

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Health check |
| `GET` | `/metrics` | Prometheus metrics |
| `GET` | `/dashboard` | Live dashboard (HTML) |
| `POST` | `/api/v1/sessions` | Create a research session |
| `GET` | `/api/v1/sessions` | List all sessions |
| `GET` | `/api/v1/sessions/:id` | Get session status |
| `GET` | `/api/v1/sessions/:id/results` | Get session results |
| `DELETE` | `/api/v1/sessions/:id` | Cancel a running session |
| `POST` | `/api/v1/sessions/:id/steer` | Inject mid-run instruction |
| `POST` | `/api/v1/sessions/:id/answer` | Answer agent's question |
| `POST` | `/api/v1/sessions/:id/approve` | Approve/deny tool call |
| `GET` | `/api/v1/events` | SSE stream (all sessions) |
| `GET` | `/api/v1/sessions/:id/events` | SSE stream (per session) |
| `GET` | `/api/v1/agents` | List all agents |
| `GET` | `/api/v1/agents/:id` | Get agent status |
| `POST` | `/api/v1/jobs` | Submit a durable job |
| `GET` | `/api/v1/jobs` | List all jobs |
| `GET` | `/api/v1/jobs/:id` | Get job status |
| `GET` | `/api/v1/jobs/:id/log` | Tail job log |
| `DELETE` | `/api/v1/jobs/:id` | Cancel a job |
| `POST` | `/api/v1/jobs/:id/rerun` | Re-run a job |
| `GET` | `/api/v1/memories` | List/search memories |
| `POST` | `/api/v1/memories/absorb` | Absorb facts |
| `GET` | `/api/v1/memories/stats` | Memory store statistics |
| `POST` | `/api/v1/memories/distill` | Distill session facts |
| `POST` | `/api/v1/memories/gc` | Garbage collection |
| `GET` | `/api/v1/memories/:id` | Get single memory |
| `DELETE` | `/api/v1/memories/:id` | Archive a memory |
| `POST` | `/api/v1/computers/:agent_id/command` | Execute a computer command (snapshot, click, type, key) |
| `GET` | `/api/v1/computers/:agent_id/screen` | WebSocket for screen streaming |
| `GET` | `/api/v1/computers/:agent_id/control` | WebSocket for human takeover |
| `GET` | `/api/v1/computers/:agent_id/files/*` | Read/write files in the computer workspace |
| `POST` | `/api/v1/credentials` | Add a credential to the vault |
| `GET` | `/api/v1/credentials` | List credential names (no plaintext) |
| `DELETE` | `/api/v1/credentials/:id` | Delete a credential |
| `POST` | `/api/v1/coworkers` | Create a coworker profile |
| `GET` | `/api/v1/coworkers` | List all coworkers |
| `GET` | `/api/v1/coworkers/:id` | Get coworker details |
| `DELETE` | `/api/v1/coworkers/:id` | Delete a coworker |
| `POST` | `/api/v1/channels` | Create a channel |
| `GET` | `/api/v1/channels` | List channels |
| `DELETE` | `/api/v1/channels/:id` | Delete a channel |
| `POST` | `/api/v1/schedules` | Create a schedule |
| `GET` | `/api/v1/schedules` | List schedules |
| `DELETE` | `/api/v1/schedules/:id` | Delete a schedule |
| `POST` | `/api/v1/replay` | Create a replay of a session |
| `GET` | `/api/v1/replay/:id` | Get replay state |
| `POST` | `/api/v1/governance/decide` | Authorize a tool call against policy |
| `GET` | `/api/v1/governance/audit` | List audit trail entries |
| `GET` | `/api/v1/observability/summary` | Get observability summary |
| `POST` | `/api/v1/notifications/test` | Send a test notification |
| `GET` | `/ag-ui/events` | AG-UI versioned event stream with bounded reconnect replay |
| `GET` | `/ag-ui/health` | AG-UI health check |

---

## Full End-to-End Examples

### Basic Research Session

```bash
#!/bin/bash
API="http://localhost:8080"
AUTH="Authorization: Bearer your-key"

# 1. Start the server
fathom serve --port 8080 &

# 2. Create a session
SESSION=$(curl -s -X POST "$API/api/v1/sessions" \
  -H "Content-Type: application/json" \
  -H "$AUTH" \
  -d '{"query": "Find contacts of fintech startup CEOs in Dubai"}' \
  | jq -r '.id')

echo "Session: $SESSION"

# 3. Poll until done
while true; do
  STATUS=$(curl -s "$API/api/v1/sessions/$SESSION" \
    -H "$AUTH" | jq -r '.status')
  echo "Status: $STATUS"
  [ "$STATUS" != "running" ] && break
  sleep 5
done

# 4. Get results
curl -s "$API/api/v1/sessions/$SESSION/results" -H "$AUTH" | jq .

# 5. Check metrics
curl -s "$API/metrics" | grep pr_tokens
```

### Mid-Run Steering with SSE

```bash
#!/bin/bash
API="http://localhost:8080"
AUTH="Authorization: Bearer your-key"

# Create session
SESSION=$(curl -s -X POST "$API/api/v1/sessions" \
  -H "Content-Type: application/json" \
  -H "$AUTH" \
  -d '{"query": "Research AI startups in Europe"}' | jq -r '.id')

# In another terminal, steer the session
curl -X POST "$API/api/v1/sessions/$SESSION/steer" \
  -H "Content-Type: application/json" \
  -H "$AUTH" \
  -d '{"message": "Focus only on companies from Berlin"}'

# In another terminal, listen to events
curl -N "$API/api/v1/sessions/$SESSION/events" -H "$AUTH"
```

### Operator-in-the-Loop (Answer + Approve)

```bash
#!/bin/bash
API="http://localhost:8080"
AUTH="Authorization: Bearer your-key"

# Listen for events and handle questions + approvals
curl -N "$API/api/v1/sessions/$SESSION/events" -H "$AUTH" | while read line; do
  EVENT=$(echo "$line" | jq -c . 2>/dev/null)
  TYPE=$(echo "$EVENT" | jq -r '.type // empty')
  REQ_ID=$(echo "$EVENT" | jq -r '.request_id // empty')

  if [ "$TYPE" = "question_asked" ] && [ -n "$REQ_ID" ]; then
    echo "Agent asks: $(echo $EVENT | jq -r '.text')"
    # Answer the question
    curl -X POST "$API/api/v1/sessions/$SESSION/answer" \
      -H "Content-Type: application/json" -H "$AUTH" \
      -d "{\"request_id\": \"$REQ_ID\", \"text\": \"Focus on the EU region\"}"
  fi

  if [ "$TYPE" = "approval_requested" ] && [ -n "$REQ_ID" ]; then
    echo "Tool approval needed: $(echo $EVENT | jq -r '.tool')"
    # Approve the tool call
    curl -X POST "$API/api/v1/sessions/$SESSION/approve" \
      -H "Content-Type: application/json" -H "$AUTH" \
      -d "{\"request_id\": \"$REQ_ID\", \"approved\": true}"
  fi
done
```

---

## Prometheus Integration

Add to `prometheus.yml`:

```yaml
scrape_configs:
  - job_name: 'fathom'
    static_configs:
      - targets: ['localhost:8080']
    metrics_path: '/metrics'
```

---

## Error Handling

### Error Response Format

All API errors return a JSON body with a descriptive message:

```json
{
  "error": "Session not found"
}
```

### HTTP Status Codes

| Code | Meaning |
|------|---------|
| `200` | Success |
| `201` | Created (session created, job submitted) |
| `202` | Accepted (steering instruction queued) |
| `400` | Bad request (invalid input, empty query, wrong `request_id` type) |
| `401` | Unauthorized (missing or invalid API key) |
| `404` | Not found (session, agent, job, or memory) |
| `409` | Conflict (session not in expected state) |
| `410` | Gone (control request stale/cancelled) |
| `429` | Too many requests (rate limit exceeded) |
| `500` | Internal server error |
| `503` | Service unavailable (memory disabled, no LLM key) |

---

## Security Considerations

- **Loopback by default**: the server binds to `127.0.0.1` unless `--host` specifies otherwise
- **API keys required for non-loopback**: `FATHOM_API_KEYS` must be set when binding to `0.0.0.0` or a public interface
- **CORS**: permissive only when API keys are enabled; restrictive when auth is off
- **Output directory validation**: directory traversal is prevented — `output_dir` must be a single relative name with no path separators, no `..`, and no absolute paths
- **Cancellation safety**: clean shutdown with no orphaned child processes via cancellation token fan-out