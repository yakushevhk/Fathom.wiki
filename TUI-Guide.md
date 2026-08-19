# TUI Guide

The Fathom TUI is an interactive terminal UI built with [ratatui](https://ratatui.rs/) and [crossterm](https://github.com/crossterm-rs/crossterm). It gives you a live, real-time view of a research session: the agent spawn tree, streaming LLM output, reasoning tokens, tool activity, durable background jobs, semantic memory stats, and a timestamped event log — plus full operator control for approving side-effect tool calls and answering agent questions without leaving the terminal.

This page is a complete reference for launching, navigating, and steering the TUI.

---

## Launching

```bash
# Start the TUI interactively (no query; you type one after launch)
fathom tui

# Start with an initial query pre-filled and submitted
fathom tui "research the latest developments in Rust"

# Use a persona/profile
fathom tui --profile researcher

# Replay a stored session from the history database (prefix match accepted)
fathom tui --replay <session-id>
```

On startup the TUI:

1. Switches the terminal to an **alternate screen** (the previous terminal content is restored on exit).
2. Enables **raw mode** (no echo, no line buffering — keypresses are delivered straight to the app).
3. Enables **mouse capture** (scrolling and clicking work in the UI).
4. Restores everything on exit via `q` or `Ctrl+C`.

If you launch without a query, press `i` to enter insert mode and type one. If a research session is already running, submitting another query **steers** it mid-run (see [Session Steering](#session-steering-mid-run-input)).

---

## Layout

The screen is split into three vertical regions: **Header**, **Body**, and **Footer**.

```
┌─────────────────────────────────────────────────────────────┐
│  Status bar │ Token gauge │ Token sparkline                │  ← Header
├──────────────────────────────┬──────────────────────────────┤
│  Agents (top, 60%)           │  Output / Thinking (60%)    │
│  ── agent tree (DFS)         │  ── streaming output        │  ← Body
│                              │  ── thinking/reasoning      │
│  ────────────────────────    │  ────────────────────────    │
│  Tools / Jobs / Memory (40%) │  Event Log (40%)            │
├──────────────────────────────┴──────────────────────────────┤
│  Query Input / Status bar / Help text                       │  ← Footer
└─────────────────────────────────────────────────────────────┘
```

The body is a 30/70 horizontal split: the left **sidebar** (30%) holds the agent tree plus a switchable bottom pane; the right **content** area (70%) holds output/thinking plus the event log. Panels are switched with `Tab` / `BackTab`.

---

## Header

Three regions, left to right:

| Region       | Content                                                                                                  |
|--------------|-----------------------------------------------------------------------------------------------------------|
| **Status**   | `Fathom` label, active session ID (first 8 hex chars), elapsed time as `MM:SS`. Shows `[REPLAY]` in replay mode. |
| **Tokens**   | Gauge of `total_tokens / context_window` with percentage label (e.g. `12.5k/128k (10%)`).                 |
| **Usage**    | Cyan sparkline of token consumption over time, sampled on each agent/session completion. Capped at 120 samples. |

### Token gauge colors

| Ratio      | Color  | Meaning                          |
|------------|--------|-----------------------------------|
| `< 75%`    | Green  | Comfortable margin                |
| `75–90%`   | Yellow | Approaching the context window    |
| `> 90%`    | Red    | Near/over the context window      |

The default `context_window` is **128,000** tokens unless configured otherwise.

---

## Body — Left Panel

The left sidebar has a vertical 60/40 split. The **top pane is always the Agents tree**; the bottom pane swaps between **Tools**, **Jobs**, or **Memory** depending on which panel is selected via `Tab`.

### Agents panel

Displays the agent spawn tree in **DFS order** (depth-first traversal, respecting collapsed nodes). Each row shows:

- **Indentation** — two spaces per depth level
- **Branch icon** — `▸` (collapsed, has children) / `▾` (expanded, has children) / blank (leaf)
- **State icon** — colored glyph (table below)
- **Role** — bold magenta (e.g. `coordinator`, `researcher`, `writer`)
- **Token count** — `[555tk]`, gray (shown when non-zero)
- **Elapsed time** — e.g. `0.5s`, `1.2s`, `3m 15s`, gray
- A second line under each agent shows the **task preview** (truncated to 40 chars, gray), the **active tool** (`→ web_search`, blue italic), and the **last 2 tool calls** (gray, reversed order).

A summary line at the top shows `Active: N` (yellow) and `Done: N` (green).

#### Agent state icons

| Icon | State         | Color     |
|------|---------------|-----------|
| `○`  | Idle          | DarkGray  |
| `◑`  | Planning      | Yellow    |
| `◐`  | Researching   | Cyan      |
| `◑`  | Analyzing     | Blue      |
| `◕`  | Synthesizing  | Magenta   |
| `✎`  | Writing       | White     |
| `✓`  | Complete      | Green     |
| `✗`  | Error         | Red       |

#### Navigation

The Agents panel has its own cursor (a highlighted row: `bg: DarkGray, bold`):

| Key        | Action                                              |
|------------|-----------------------------------------------------|
| `Up` / `Down` | Move the cursor through the visible agent list    |
| `Left`     | Collapse the subtree under the agent under the cursor |
| `Right`    | Expand the subtree under the agent under the cursor |

Collapsed nodes hide their descendants from the DFS traversal, keeping large trees compact.

### Tools panel (bottom, default)

Shows tool call activity:

1. **Active tools** — agents currently running a tool, listed as `→ tool_name (role)`.
2. **Recent tool calls** — the last 10 completed calls with duration, e.g. `✓ web_search (1.2s)` / `✓ web_search (850ms)`.

The panel title shows the total tool-call count, e.g. `Tools (14)`.

### Jobs panel (bottom, via `Tab`)

Lists durable background jobs from the `fathom jobs` subsystem. Each row:

- **Status glyph** — see table below
- **Short job ID** — first 8 characters
- **Status text** — padded 9-wide
- **Attempt counter** — `attempt/max_attempts`
- **Task preview** — truncated to 30 chars

The panel **detects stale jobs**: a job whose status is `running` but whose PID is no longer alive is displayed as `stale`. When no jobs exist, the panel shows `no jobs — submit via CLI or server API`.

| Glyph | Status     | Color    |
|-------|------------|----------|
| `·`   | queued     | DarkGray |
| `▶`   | running    | Yellow   |
| `✓`   | completed  | Green    |
| `✗`   | failed     | Red      |
| `⊘`   | cancelled  | DarkGray |
| `?`   | unknown    | Magenta  |
| `stale` | running but PID dead | — (status text) |

### Memory panel (bottom, via `Tab`)

Shows long-term semantic memory statistics — visible when `[memory] enabled = true` is configured in `fathom.toml`:

- **Stats line** — `agent:N user:N run:N graph:Nn/Ne` (active memories per scope + knowledge-graph entity node/edge counts).
- **Recent memories** — up to 15 newest active memories from persistent scopes. Each row shows a scope prefix (`a` agent, `u` user, `r` run), a short memory ID (last 8 chars of the reversed UUID), and a content preview.

If memory is disabled, the panel shows: `memory disabled — set [memory] enabled = true`.

---

## Body — Right Panel

Vertical 60/40 split. Top: **Output** panel (with optional **Thinking** sub-panel). Bottom: **Event Log**.

### Output panel

Shows the assembled output text — the published content from the `writer` or `coordinator` agent's streaming buffer. When no output exists yet, placeholder text is shown:

```
Output will appear here when agents produce results.

Press 'i' to enter a query and start a research session.
```

The display auto-scrolls to show the last `visible_height` lines and re-wraps content.

### Thinking sub-panel

When the LLM emits reasoning/thinking tokens, the output panel splits into a **Thinking** section (top 8 rows) and an **Output** section (the remaining space). Details:

- The thinking panel has a dark background (`Rgb(20, 25, 35)`) and italic gray text.
- Each agent's thinking content is prefixed with its role, e.g. `[researcher] ...`.
- **Auto-hide** — the panel hides after **30 seconds** of inactivity (new thinking tokens reset the timer).
- **Toggle** — press `t` to collapse/expand manually.
- The thinking panel is never rendered while collapsed.
- Thinking lines are auto-scrolled to the newest content; chunk arrival also collapses the panel if it had been manually collapsed.

### Event Log panel

A scrollable list of timestamped events. Each entry has:

- **Level prefix** — `•` Info (white) / `✓` Success (green) / `✗` Error (red) / `→` Tool (blue)
- **Timestamp** — `HH:MM:SS`, gray
- **Message** — truncated to 80 chars

The log is capped at **1000 entries**; when exceeded, the oldest 100 are dropped.

Events logged include:

- Session started / completed / failed / forked
- Agent spawned / state changed / completed / failed
- Tool call started / completed
- Findings discovered (`Agent <id> finding: <title> (confidence 0.92)`)
- File changes undone
- Titles generated (`📌 Title: ...`)
- Question asked (`❓ Agent <id> asks: ...`)
- Approval requested (`🔐 Agent <id> wants to run '<tool>' [args]`)
- Steering instructions sent

> Note: LLM stream chunks are **not** logged (too noisy) — they go only to the streaming buffers.

---

## Footer / Query Input

The bottom bar shows the Query Input widget with three modes:

| Mode    | Prompt     | Behavior                                                         |
|---------|------------|------------------------------------------------------------------|
| Normal  | *(none)*   | Shows keybinding hints. No text input.                           |
| Insert  | `> `       | Type a query. `Enter` submits, `Shift+Enter` inserts a newline.  |
| Paste   | `Paste> `  | Buffered text paste (`Ctrl+V`). `Esc` inserts the buffered text and returns to insert mode. |

The panel title reflects the mode: `Query Input`, `Query Input [INSERT]`, or `Query Input [PASTE]`.

When operator action is pending, the hint area is overridden:

- Pending **question** → `❓ AGENT QUESTION — type the answer and press Enter`
- Pending **approval** → `🔐 APPROVAL NEEDED — y: allow | n: deny`

---

## Keybindings

### Full reference

| Key               | Context      | Action                                                           |
|-------------------|--------------|------------------------------------------------------------------|
| `q`               | Normal       | Quit the TUI                                                     |
| `Ctrl+C`          | Normal       | Quit the TUI                                                     |
| `i`               | Normal       | Enter insert mode (type a query)                                 |
| `Enter`           | Insert       | Submit query / send the answer to a pending question             |
| `Shift+Enter`     | Insert       | Insert newline in input (multi-line input)                       |
| `Esc`             | Insert       | Return to normal mode                                            |
| `Esc`             | Normal       | Switch focus to the Input panel                                  |
| `Tab`             | Any          | Cycle panels forward: Input → Agents → Output → Log → Jobs → Memory → Input |
| `BackTab`         | Any          | Cycle panels backward                                            |
| `Up` / `Down`     | Agents panel | Move the agent cursor up/down                                    |
| `Up` / `Down`     | Other panels | Scroll output / event log by one offset unit                     |
| `Left`            | Agents panel | Collapse the agent subtree under the cursor                      |
| `Right`           | Agents panel | Expand the agent subtree under the cursor                        |
| `t`               | Normal       | Toggle thinking panel visibility                                 |
| `c`               | Normal       | Clear output text and all streaming buffers                      |
| `b`               | Normal       | Open the session browser dialog                                  |
| `y`               | Normal       | Approve a pending side-effect tool call                          |
| `n`               | Normal       | Deny a pending side-effect tool call                             |
| `?`               | Normal       | Toggle the help overlay                                          |
| `@`               | Insert       | Enter file-reference autocomplete mode                           |
| `Ctrl+V`          | Insert       | Enter paste mode (bracketed paste)                               |
| `Ctrl+Z`          | Normal       | Request undo of the last file change (logged to the event log)   |
| `Backspace`       | Insert/Paste | Delete character before the cursor                               |
| `Delete`          | Insert       | Delete character at the cursor                                   |
| `Left` / `Right`  | Insert       | Move the cursor left/right in the input                          |
| `Home` / `End`    | Insert       | Jump to the start/end of the input                               |
| `Up` / `Down`     | Insert       | Navigate input history (previous/next submitted query)           |
| Scroll up         | Any          | Scroll up (offset +3)                                            |
| Scroll down       | Any          | Scroll down (offset −3)                                          |
| Left click        | Normal       | Clicking the bottom area enters insert mode and focuses the Input panel |

### Help overlay (`?`)

A centered 56×22 modal listing the complete keymap. **Any key** (including `?` again) closes it.

---

## Approval Flow

Some tools are **side-effect tools** — they modify files, send emails, or otherwise act outside the read-only research envelope. Before one runs, the agent emits an `ApprovalRequested` event and the TUI pauses that tool call:

1. **Footer hint** changes to: `🔐 APPROVAL NEEDED — y: allow | n: deny`
2. **Event log entry** is created: `Agent <id> wants to run '<tool>' [<args_preview>] — press y to allow, n to deny`
3. Internally, the pending request is stored with the request ID, agent ID, tool name, an args preview, and a one-shot channel for the reply.

Your choices:

| Key | Action                                                        |
|-----|---------------------------------------------------------------|
| `y` | Approve — sends `true` to the agent; the tool call proceeds.  |
| `n` | Deny — sends `false` to the agent; the tool call is blocked.  |

The decision is recorded in the event log. While an approval is pending, the hint bar always shows the approval prompt (it takes precedence over the normal keybinding hints).

---

## Question Tool Input

When an agent uses the `question` tool to ask you something interactively (clarification, a preference, or missing input):

1. **Footer hint** changes to: `❓ AGENT QUESTION — type the answer and press Enter`
2. **Event log entry** is created: `Agent <id> asks: <question> — type the answer and press Enter`
3. The pending question is stored with the request ID, agent ID, question text, and a one-shot channel for the reply.

To answer:

1. Press `i` (or just start typing — the TUI switches to insert mode).
2. Type your answer.
3. Press `Enter`.

The answer is sent to the agent. **If the input is empty or whitespace-only, `"(no answer)"` is sent instead.** The event log records `answer sent to the agent`. A pending question **takes priority over** starting/steering a session: pressing `Enter` answers the question rather than submitting a new query.

---

## Dialog Types

The TUI has four modal dialog types, rendered centered as overlays on top of the main layout.

### Help overlay (`?`)

- 56×22 centered modal listing all keybindings.
- Any key, or `?` again, closes it.

### Session browser (`b`)

- Centered modal (70×20) listing past sessions from the history database.
- Each row shows the status icon (`✓` completed / `▶` running / `✗` failed / `·` other), the short session ID (first 8 chars), and a query preview (40 chars).
- Navigate with `Up` / `Down`, select with `Enter`, close with `Esc` or `q`.
- If no sessions exist, shows `No sessions found`.
- Up to 15 sessions are listed.

### Confirm dialog

- A small centered modal (50×7) with a message and `Press any key to continue`.
- Used for general confirmations; any key dismisses it.

### File picker (`@` in insert mode)

`@` triggers **file reference autocomplete**: the picker scans the working directory for filenames containing the text typed after `@` (up to 20 matches).

- Continue typing **alphanumeric characters, `.`, `/`, `_`, `-`** to refine the search.
- `Tab` accepts the first suggestion.
- `Enter` selects the highlighted file and inserts it into the input (replacing the `@query`).
- `Esc` cancels (the `@` stays as typed text).
- **Single match auto-completes immediately** without opening the dialog.
- The dialog lists matching files with `📁` (directory) or `📄` (file) icons; directories render with a trailing `/`.
- Any key that doesn't match the allowed character set exits file-ref mode and passes through to normal input handling.

---

## Streaming Mode

LLM output is rendered via a per-agent `StreamingBuffer` that smooths token delivery:

- **Line-buffered** — incoming tokens (chunks) are accumulated. Only **completed lines** (ending with `\n`) are published to the display. A trailing partial line stays hidden until it receives a newline.
- **Reduces re-renders** — by not publishing partial lines, the TUI avoids flickering on every token.
- **Flush on completion** — when an agent completes, `flush()` publishes the final partial line.
- **Output assembly** — the assembled `output_text` is built from the `writer` or `coordinator` agent's streams, joined with blank lines.

The `StreamingBuffer` tracks:

- `buffer` — raw accumulated text
- `published_lines` — fully completed lines joined for display
- `partial_line` — the current incomplete line (hidden)
- `has_new` — a flag indicating new content since the last check, consumed by `ack_new_content()`

---

## Replay Mode

Launch with `fathom tui --replay <session-id>` (**prefix match accepted**). The TUI:

1. Connects to the history database and finds the matching session.
2. Loads the session details (`SessionDetails`), sets `replay_mode = true`, and shows **`[REPLAY]`** in the header.
3. Populates every agent with its **final recorded state** — `completed`, `failed`, `cancelled`, or `running` (displayed as `Researching`).
4. Loads session findings into the event log with confidence scores.
5. Displays the agent tree and stats as a **static snapshot**; a `replay of session <id> — "<query>"` entry is added to the log.

Key properties:

- **No live research session** is started — the tree shows the stored end state.
- Token totals and agent counts come from the stored session record.
- The footer shows normal keybinding hints, but there is **no insert/steer functionality** — you cannot steer a replayed session.

---

## Agent Tree Navigation

The agent tree is rendered in **DFS (depth-first) order**, respecting collapsed nodes:

1. **Roots** are agents without a parent (or whose parent is unknown — e.g. after a replay of partial data). Sorted by spawn time, then by ID.
2. **Traversal** pushes children onto a stack in reverse spawn order, so earlier siblings appear first.
3. **Collapsed nodes** (`collapsed` set) — when a node is collapsed, its children are skipped during traversal. The collapsed node itself still shows with a `▸` icon.
4. **Expanded nodes** show `▾` and their full subtree.

The visible agent list is indexed by `agents_cursor`; `Up`/`Down` move the cursor through it (highlighted when the Agents panel is selected). A summary header shows `Active: N` / `Done: N` counts.

**Collapse/expand via keyboard:**

- `Left` — inserts the agent ID into `collapsed`, hiding its subtree.
- `Right` — removes the agent ID from `collapsed`, revealing its subtree.

---

## Input History

The TUI keeps an in-session input history buffer (`input_history: Vec<String>`). In insert mode:

- `Up` — cycles **backward** through previously submitted queries. The current in-progress input is saved as a snapshot and restored when you cycle back down.
- `Down` — cycles **forward**, eventually returning to your saved snapshot.

History is preserved for the lifetime of the TUI session (not persisted across restarts).

---

## Session Steering (Mid-Run Input)

When a research session is already running and you submit another query (in insert mode, `Enter`), the new input is sent through the **steering channel** instead of starting a new session. This lets you:

- Ask follow-up questions mid-run
- Redirect the agent's focus
- Provide additional context without waiting for the current task to finish

The event log records `steering instruction sent to the running session`.

When the research task finishes, the steering channel is closed and **the next query starts a fresh session**.

> Tip: combine steering with the `question` tool and approval flow for full interactive control — you can keep a session moving in the right direction without cancelling and restarting.

---

## Mouse Support

Mouse capture is enabled at startup. Supported interactions:

| Interaction                | Result                                            |
|----------------------------|---------------------------------------------------|
| **Scroll up**              | Scrolls the event log/output up (offset +3)       |
| **Scroll down**            | Scrolls the event log/output down (offset −3)     |
| **Left click** bottom area | Enters insert mode and focuses the Input panel    |

Mouse position is tracked internally (`mouse_pos`) for potential hover interactions.

---

## Architecture Overview

### Crate structure (`crates/tui/src/`)

| File           | Responsibility                                                     |
|----------------|--------------------------------------------------------------------|
| `lib.rs`       | Re-exports `app`, `ui`, `event`, `streaming` modules               |
| `app.rs`       | `App` struct, state management, key/mouse/event handling           |
| `ui.rs`        | ratatui rendering: layout, panels, dialogs, helpers                |
| `event.rs`     | `EventHandler`, `AppEvent` enum, terminal/agent event readers      |
| `streaming.rs` | `StreamingBuffer` — line-buffered LLM token display                |

### Event flow

```
Terminal (crossterm)
  └─ spawn_terminal_reader() ──→ mpsc channel ──→ EventHandler
                                                      │
AgentEvent (broadcast from pr_core)                    │
  └─ spawn_agent_reader() ────────────────────────────→┘
                                                      │
                                              AppEvent loop
                                                      │
                                              app.handle_key()
                                              app.handle_agent_event()
                                              app.handle_mouse()
                                                      │
                                              terminal.draw(ui::draw)
```

### Key data structures

| Struct              | Purpose                                                                 |
|---------------------|-------------------------------------------------------------------------|
| `App`               | Holds all UI state: agents, event log, streams, thinking, tool calls, jobs, memory, dialogs, input |
| `PendingQuestion`   | One-shot channel + metadata for the `question` tool round-trip           |
| `PendingApproval`   | One-shot channel + metadata for side-effect approval gates               |
| `MemorySnapshot`    | Periodic refresh of memory-store counts and recent entries               |
| `StreamingBuffer`   | Per-agent line-buffered text accumulator                                 |
| `AgentInfo`         | Per-agent metadata: id, parent, role, task, state, tokens, depth, tool calls, start time |
| `ToolCallEntry`     | Tool call record with agent ID, tool name, start time, duration, result preview |
| `EventLogEntry`     | Timestamped log entry with level (Info / Success / Error / Tool)         |
| `ThinkingState`     | Per-agent thinking content + last-update timestamp                       |

### Input modes

- `Normal` — no text input; keybinding hints shown.
- `Insert` — typing a query/answering a question.
- `Paste` — bracketed paste buffering (`Ctrl+V`, finish with `Esc`).

### Panels

- `Input`, `Agents`, `Output`, `Log`, `Jobs`, `Memory` — cycle via `Tab` / `BackTab`. `Esc` in normal mode returns focus to Input.

### Dialog variants

- `Help` — keymap reference
- `SessionBrowser` — past sessions
- `Confirm(String)` — generic confirmation
- `FilePicker` — `@` file reference autocomplete