---
title: Worker & ACP Internals
parent: Architecture
nav_order: 3
---

# Worker & ACP Internals (`dione`)
{: .no_toc }

Internal package architecture, concurrency & race-prevention invariants, ACP JSON-RPC 2.0 stdio transport, auto-permission policy, and local persistence in `github.com/mesonlabsio/dione`.
{: .fs-6 .fw-300 }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Protocol-Neutral Core vs. Protocol Plugins

`dione-worker` enforces a strict compile-time architectural rule: **`internal/core/` contains zero references to ACP**. All ACP wire types, handshake methods, and event normalization live under `internal/protocol/acp/` behind `core/protocol.Protocol` and `core/protocol.Session`:

```mermaid
flowchart LR
    Main["cmd/dione<br/>(Cobra CLI & Signal Handling)"]
    Cfg["internal/config<br/>(DIONE_* Env Parser)"]
    HTTP["internal/transport/httpserver<br/>(/health, /v1/*)"]
    SC["internal/serverclient<br/>(/v1/dione/* Client w/ Backoff)"]
    HB["internal/heartbeat<br/>(Interval Ticker)"]
    StateQ["internal/statechange<br/>(Monotonic Queue)"]
    EvtQ["internal/eventreporter<br/>(Thought Coalescer & Tool Dedup)"]

    subgraph Core["Protocol-Neutral Core (internal/core/)"]
        Boot["bootstrap"]
        RT["runtime<br/>(State Machine & Turn Token)"]
        Proto["protocol<br/>(Protocol, Session, Registry)"]
        Model["model"]
        Event["event<br/>(Listener & FanOut)"]
        Store["store<br/>(JSONL FileStore)"]
        RPC["jsonrpc<br/>(NDJSON Stdio Codec)"]
        Proc["process<br/>(PGID Subprocess Mgmt)"]
    end

    ACP["internal/protocol/acp<br/>(ACP v1 Plugin)"]

    Main --> Cfg
    Main --> Boot
    Main --> HTTP
    Main --> SC
    Main --> HB
    Main --> StateQ
    Main --> ACP

    Boot --> RT
    Boot --> EvtQ
    HTTP --> RT
    RT --> Proto
    RT --> Event
    ACP --> Proto
    ACP --> RPC
    ACP --> Proc
    ACP --> Store
    ACP --> Event
```

---

## Bootstrap & Environment Sanitization (`internal/core/bootstrap`, `process`)

`bootstrap.Boot(ctx, opts)` runs synchronously before the HTTP server binds:

1. **Fetch & Persist Raw Context**: Calls `GET /v1/dione/session/{sessionId}/context`. Preserves raw `data` bytes on `model.SessionContext.RawJSON` (so custom/agent-specific fields survive untouched) and writes `{DIONE_WS}/.dione/context.json` with mode `0600`.
2. **Prepare Hook (`DIONE_AGENT_PREPARE_CMD`)**:
   - Parsed at startup via `mattn/go-shellwords` (no implicit shell expansion).
   - Executed in `DIONE_WS` with host env + `SessionContext.variables` + `DIONE_CONTEXT_FILE={DIONE_WS}/.dione/context.json`.
   - Non-zero exit aborts boot immediately with combined stdout/stderr before any agent runtime is spawned.
3. **Subprocess Spawn & Secret Stripping (`process.Spawn`)**:
   - Parses `DIONE_AGENT_RUNTIME_CMD` via `shellwords.Parse` and spawns the child process in `DIONE_WS` with its own process group (`Setpgid: true`).
   - **Strips every `DIONE_*` variable** from the inherited environment (`filteredEnv`) before overlaying `SessionContext.variables`, ensuring `DIONE_AUTH_TOKEN` and `DIONE_BRIDGE_TOKEN` cannot be read by prompt-injected shell commands or MCP tools inside the agent runtime.
   - Drains child `stderr` line-by-line (up to 1 MiB/line) into `slog.Debug("agent stderr", ...)` so diagnostic logs never corrupt `stdout` JSON-RPC framing.

---

## Runtime Concurrency & Race Prevention (`internal/core/runtime`)

`Runtime` guarantees at most one active execution turn while supporting concurrent `/health` and `/v1/status` reads, idempotent `/v1/execution` retries, idle TTL reaping, graceful shutdown, and non-blocking force shutdown:

| Synchronization Primitive | Role |
| --- | --- |
| `r.mu` (`sync.RWMutex`) | Guards `state`, `session`, `activeExecutionID`, `activeStartedAt`, `lastActive`, `closing`, `forceCancelled`, `turnCancel`, and `cancelSent`. Never held across network calls or `session.Prompt`. |
| `r.turn` (`chan struct{}`, cap `1`) | Binary turn-admission token acquired non-blockingly under `r.mu` in `Start()`, released under `r.mu` in `finishRun()`, and acquired in `close()` so `session.Close()` never overlaps an active `session.Prompt()`. |
| `r.execWG` (`sync.WaitGroup`) | Tracks active `execute()` goroutines until `OnExecutionComplete` (the `/callback` POST) finishes, allowing `close()` to wait up to `DIONE_SHUTDOWN_DRAIN` for `CANCELLED` callbacks before process exit. |

### Critical Ordering Guarantees

- **Zero-Window `Start()` vs. `ForceShutdown()`**: `runCtx, runCancel` is allocated and stored on `r.turnCancel` **under `r.mu` inside `Start()`** before `go r.execute(...)` is launched. A concurrent `POST /v1/shutdown/force` arriving microseconds later is guaranteed to cancel the turn before `session.Prompt` runs.
- **Atomic `RUNNING -> IDLE` Before Callback Delivery**: In `finishRun()`, the worker clears `activeExecutionID`, drains `<-r.turn`, and sets `r.state = StateIdle` **before** emitting the `RUNNING -> IDLE` state change and terminal `/callback`. When `dione-provider` receives the callback and immediately dispatches the next queued user turn, the worker is guaranteed to already be `IDLE` (eliminating spurious `409 / 4001` races).
- **Non-Blocking Force Shutdown**: `ForceShutdown()` invokes `turnCancel()` synchronously, dispatches `session.Cancel` in a background goroutine bounded by a 2-second timeout, and returns `200 OK` immediately—even if the child runtime process is wedged.

---

## ACP Adapter & NDJSON JSON-RPC 2.0 (`internal/protocol/acp`, `jsonrpc`)

### Framing & Reverse-Request Multiplexing

- **NDJSON Codec (`internal/core/jsonrpc`)**: Implements `sourcegraph/jsonrpc2` stream framing as strict 1-JSON-object-per-`\n`-line over `stdin`/`stdout`. Both incoming and outgoing frames are capped at **1 MiB** (`1 << 20` bytes), with mutex-serialized writes.
- **Split Handler Ordering**:
  - **Inbound Notifications (`session/update`)** execute **synchronously inline** on the reader loop so every message/thought/tool chunk is guaranteed to be processed *before* the `session/prompt` RPC response on the following line resolves.
  - **Inbound Reverse Requests (`session/request_permission`)** execute **asynchronously** in goroutines bounded by a concurrency semaphore of **8** (`DefaultMaxConcurrentRequests = 8`; excess requests receive JSON-RPC `-32603`) so permission handling never deadlocks the stdio reader.

### ACP Session Lifecycle

1. **`initialize`**: Sends `protocolVersion: 1`, `clientInfo: {name: "dione", version}`, `clientCapabilities: {terminal: false}` (`fs` omitted). Verifies `resp.ProtocolVersion == 1`.
2. **`session/new`**: Passes `cwd: DIONE_WS` and `mcpServers` (always serialized as `[]` rather than `null`, translating `STDIO`, `HTTP`, and `SSE` server definitions).
3. **`session/prompt`**: Sends `prompt: [{"type": "text", "text": "..."}]`. Maps ACP `stopReason` values `end_turn`, `max_tokens`, `max_turn_requests`, and `refusal` to `SUCCEEDED`.
4. **`session/cancel`**: Sent at most once per turn on timeout or force shutdown.
5. **`session/close` & PGID Teardown**: On clean shutdown, calls `session/close` (if advertised in `agentCapabilities.sessionCapabilities.close`, 3s cap), closes `stdin`, and sends `SIGTERM` -> `3s` -> `SIGKILL` to `-pgid`.

---

## Hardcoded Permission Auto-Approval Policy

Dione Workers run headlessly inside isolated sandboxes. When the Agent Runtime sends a `session/request_permission` reverse RPC:

1. `autoAllowOutcome` selects the **first** option with `kind == "allow_once"`.
2. If no `allow_once` option is offered, it selects the **first** option with `kind == "allow_always"`.
3. If the turn context is already cancelled or the runtime offers only reject options (`reject_once` / `reject_always`), the worker returns JSON-RPC error `-32800` (`"permission request cancelled"`).
4. Both `permission_request` and `permission_decision` are recorded in `{DIONE_WS}/{executionId}/transcript.jsonl`.

---

## Event Coalescing, Async Delivery & Local Transcripts

During each `session/prompt` turn, normalized `model.SessionEvent` items fan out to three consumers:

1. **`replyAggregator`**: Concatenates `agent_message` text chunks keyed by `MessageID` in insertion order to form the final Markdown callback payload.
2. **`store.FileStore` (`{DIONE_WS}/{executionId}/`)**:
   - Appends every Level-2 event (`agent_message`, `agent_thought`, `tool_call`, `tool_call_update`, `plan`, `usage`, `permission_request`, `permission_decision`, `error`, `turn_complete`) to `transcript.jsonl` (`0644`).
   - Writes the aggregated final reply to `result.md` (`0644`).
3. **`eventreporter.Reporter` (Capability-Gated)**:
   - Created only if `canHandleThoughtNotifications` or `canHandleToolCallNotifications` is `true`.
   - **Thought Coalescing**: Buffers consecutive `agent_thought` delta chunks sharing the same `MessageID` and flushes a single `THOUGHT` HTTP event when `MessageID` changes or when a tool call, assistant message, plan, error, or turn completion arrives—preventing token-by-token HTTP amplification.
   - **Tool Deduplication**: Tracks seen `ToolCallID`s per turn so subsequent `tool_call_update` progress notifications do not emit duplicate `TOOL_CALLED` events.
   - **Pre-Callback Flush**: Flushes its 64-item async queue (up to 5s timeout) *before* the terminal `/callback` is posted so clients always receive reasoning/tool events prior to the final answer.

### Outbound Delivery Guarantees Summary

| Pipeline | Package | Queue / Retry Mechanics |
| --- | --- | --- |
| **Terminal Callbacks** | `internal/serverclient` | Synchronous delivery at turn end; exponential backoff (`100ms` -> `2s`, 3 attempts) on network errors and `5xx` (`4xx` not retried). |
| **State Changes** | `internal/statechange` | Single-worker FIFO queue (cap `16`), monotonic `TimeSequencer` (`max(nowMs, last+1)`), consecutive duplicate suppression, 3-attempt backoff. |
| **Execution Events** | `internal/eventreporter` | Per-turn FIFO queue (cap `64`), 1-based `sequenceNumber`, deterministic `{executionId}-{seq}` `eventId`, 5s flush before callback. |
| **Heartbeats** | `internal/heartbeat` | Immediate tick on transition to `IDLE`, then every `DIONE_HEARTBEAT_INTERVAL_MS`. |
