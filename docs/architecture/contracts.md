---
title: Protocol Contracts
parent: Architecture
nav_order: 1
---

# Protocol Contracts (Dione Protocol v2)
{: .no_toc }

Complete wire specification for Worker boot-up, Worker REST APIs, Orchestrator Worker-Facing APIs (`/v1/dione/*`), Client & Admin APIs, and protocol error codes.
{: .fs-6 .fw-300 }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Wire Conventions

- **Transport**: HTTP/1.1 or HTTP/2 (TLS recommended in production; cluster-internal HTTP supported in Kubernetes).
- **Content-Type**: `application/json; charset=utf-8` on all JSON requests and responses (`text/plain; charset=utf-8` on log streaming, `text/event-stream` on SSE chat completions).
- **Body Limits & Strict Parsing**:
  - Worker `/v1/execution` and Orchestrator `/v1/dione/*`: capped at **1 MiB** (`1,048,576` bytes); Worker rejects unknown JSON fields and trailing tokens (`4004`).
  - Control API `POST /api/sessions`: capped at **64 KiB**.
  - OpenAI Gateway `POST /openai/v1/chat/completions`: capped at **4 MiB**.
- **Authentication**:
  - **Orchestrator -> Worker**: `Authorization: Bearer <DIONE_BRIDGE_TOKEN>` on `/v1/*` (`GET /health` is unauthenticated). Verified in constant time via `sha256` + `subtle.ConstantTimeCompare`.
  - **Worker -> Orchestrator**: `Authorization: Bearer <DIONE_AUTH_TOKEN>` on `/v1/dione/*`. Verified in constant time and bound to the exact `(workerId, sessionId)` registered for that worker.
  - **Client -> Orchestrator**: `Authorization: Basic <base64(user:pass)>` or `Authorization: Bearer <user>:<pass>` on `/api/*`, `/admin/*`, and `/openai/v1/*` (`GET /healthz` is unauthenticated).
- **Execution Correlation**: `executionToken` issued in `POST /v1/execution` **must** be echoed verbatim in `/event` and `/callback` requests for that execution.
- **Timestamps**: All `*AtMs` and `timestampMs` fields are UTC Unix epoch milliseconds (`int64`).
- **Worker States**: `STARTING` -> `IDLE` <-> `RUNNING` -> `SHUTTING_DOWN`.

---

## Dione Worker Boot-up Specification

### Environment Variables

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `DIONE_ORCHESTRATOR_URL` | **Yes** | - | Base URL of the Dione Orchestrator (e.g., `http://dione-provider.dione.svc.cluster.local:8080`). |
| `DIONE_SESSION_ID` | **Yes** | - | Path-safe session identifier assigned to this worker (`<= 128` chars). |
| `DIONE_WORKER_ID` | **Yes** | - | Unique identifier for this worker instance. |
| `DIONE_AGENT_RUNTIME_CMD` | **Yes** | - | Command used to spawn the agent runtime subprocess (e.g., `opencode acp`). Parsed as argv via `go-shellwords` without a shell. |
| `DIONE_AGENT_PREPARE_CMD` | No | `""` | Optional setup command run in `DIONE_WS` after writing `context.json` (must exit `0` to proceed). Parsed via `go-shellwords`; use `sh -c '...'` if shell syntax is needed. |
| `DIONE_TRANSPORT_PROTOCOL` | No | `REST` | Orchestrator <-> Worker network protocol. Currently only `REST` is supported. |
| `DIONE_AGENT_RUNTIME_PROTOCOL` | No | `acp` | Worker <-> Agent Runtime local protocol. Currently only `acp` is supported. |
| `DIONE_AUTH_TOKEN` | No | `""` | Outbound Bearer token used by the worker on `/v1/dione/*` requests. |
| `DIONE_BRIDGE_TOKEN` | No | `""` | Inbound Bearer token required on worker `/v1/*` endpoints. Empty disables inbound auth (logs warning). |
| `DIONE_WS` | No | `/ws/dione/{sessionId}` | Workspace directory in which the prepare hook and agent runtime execute (`{sessionId}` is interpolated). |
| `DIONE_LISTEN_ADDR` | No | `0.0.0.0:8080` | `host:port` bound by the worker HTTP server (`port` in `1..65535`). |
| `DIONE_HEARTBEAT_INTERVAL_MS` | No | `10000` | Interval in milliseconds (`> 0`) between `POST /v1/dione/heartbeat` calls. |
| `DIONE_MESSAGE_HISTORY_SIZE` | No | `50` | Number of historical messages to fetch at boot (`1..200`). Validated at startup; reserved for message hydration. |
| `DIONE_DEFAULT_TIMEOUT` | No | `300s` | Go duration fallback when `executionSpec.timeoutInMs` is `0`. |
| `DIONE_IDLE_TTL` | No | `15m` | Go duration after which an `IDLE` worker self-terminates cleanly. |
| `DIONE_SHUTDOWN_DRAIN` | No | `30s` | Maximum drain window for in-flight callbacks and state changes during shutdown. |
| `DIONE_LOG_LEVEL` | No | `info` | Structured `slog` level written to `stdout` (`debug`, `info`, `warn`, `error`). |

### Boot-up Readiness Sequence

1. Worker starts in state `STARTING` and parses/validates all `DIONE_*` variables (exits `1` on invalid config).
2. Worker calls `GET /v1/dione/session/{sessionId}/context` using `DIONE_AUTH_TOKEN`.
3. Worker creates `DIONE_WS` (`0755`) and writes the raw `data` JSON object to `{DIONE_WS}/.dione/context.json` (`0600`).
4. If `DIONE_AGENT_PREPARE_CMD` is set, the worker runs it inside `DIONE_WS` with `SessionContext.variables` overlaid onto the environment and `DIONE_CONTEXT_FILE={DIONE_WS}/.dione/context.json`. Non-zero exit aborts startup (`exit 1`).
5. Worker strips all `DIONE_*` variables from the child environment, overlays `SessionContext.variables`, spawns `DIONE_AGENT_RUNTIME_CMD` in `DIONE_WS`, and completes `initialize` + `session/new` over ACP stdio.
6. Worker transitions `STARTING -> IDLE`, enqueues `POST /v1/dione/state_change`, starts the heartbeat ticker, and serves HTTP (`GET /health` returns `200 OK`).

---

## APIs Exposed by Dione Worker

All `/v1/*` endpoints require `Authorization: Bearer <DIONE_BRIDGE_TOKEN>` when `DIONE_BRIDGE_TOKEN` is configured.

### 1. Submit Execution — `POST /v1/execution`

Admits a single prompt turn asynchronously on an `IDLE` worker.

```mermaid
flowchart TD
    Req["POST /v1/execution"] --> Auth{"Valid DIONE_BRIDGE_TOKEN?"}
    Auth -- No --> R401["401 Unauthorized (4005)"]
    Auth -- Yes --> Valid{"Valid JSON, <= 1 MiB,<br/>type == USER_MESSAGE?"}
    Valid -- No --> R400["400 / 413 (4003 or 4004)"]
    Valid -- Yes --> State{"Worker State?"}
    State -- "STARTING" --> R503S["503 Service Unavailable (5001)"]
    State -- "SHUTTING_DOWN" --> R503D["503 Service Unavailable (4006)"]
    State -- "RUNNING" --> Dup{"Same executionId?"}
    Dup -- Yes --> R202I["202 Accepted (Idempotent)"]
    Dup -- No --> R409["409 Conflict (4001)"]
    State -- "IDLE" --> Run["IDLE -> RUNNING<br/>Return 202 Accepted"]
```

**Request**

```json
{
  "executionId": "dione-exec-7a8b9c0d1e2f3a4b5c6d7e8f",
  "executionToken": "9f8e7d6c...",
  "executionSpec": {
    "type": "USER_MESSAGE",
    "message": {
      "messageNumber": 1,
      "format": "NO_FORMAT",
      "value": "Summarize the latest changes in this repository."
    },
    "timeoutInMs": 300000
  }
}
```

- `executionSpec.type`: Must be `"USER_MESSAGE"` (unknown types return `400` with `errorCode: "4003"`).
- `executionSpec.message.format`: `"NO_FORMAT"` or `"MARKDOWN"`.
- `executionSpec.timeoutInMs`: Non-negative integer (`0` falls back to `DIONE_DEFAULT_TIMEOUT`).

**Response (`202 Accepted` — including idempotent retry of active `executionId`)**

```json
{
  "accepted": true
}
```

**Error Response (`400`, `401`, `409`, `413`, `503`)**

```json
{
  "accepted": false,
  "errorCode": "4001",
  "message": "An execution is already in progress"
}
```

---

### 2. Graceful Shutdown — `POST /v1/shutdown`

Requests clean worker termination when no execution is active.

- **`200 OK`** (when `IDLE`, `STARTING`, or already `SHUTTING_DOWN`):
  ```json
  { "success": true }
  ```
- **`409 Conflict`** (when `RUNNING`):
  ```json
  {
    "success": false,
    "errorCode": "4002",
    "message": "Active execution exists"
  }
  ```

---

### 3. Force Shutdown — `POST /v1/shutdown/force`

Immediately cancels any active execution, dispatches an async `session/cancel` to the runtime, attempts a best-effort `CANCELLED` (`4006`) callback within `DIONE_SHUTDOWN_DRAIN`, and exits. Cannot be rejected.

- **`200 OK`**:
  ```json
  { "success": true }
  ```

---

### 4. Get Worker Status — `GET /v1/status`

Returns live worker state and active execution timing.

**Response (`200 OK` when `RUNNING`)**

```json
{
  "workerId": "dione-worker-0123456789abcdef",
  "sessionId": "dione-sess-fedcba9876543210fedcba98",
  "status": "RUNNING",
  "executionId": "dione-exec-7a8b9c0d1e2f3a4b5c6d7e8f",
  "executionStartedAtMs": 1735689600000,
  "runningForMs": 1240
}
```

When `status` is `IDLE`, `STARTING`, or `SHUTTING_DOWN`, `executionId` and `executionStartedAtMs` are `null` and `runningForMs` is `0`.

---

### 5. Health Check — `GET /health`

Unauthenticated probe used by Kubernetes readiness checks and `dione-provider`.

- **`200 OK`** (`IDLE` or `RUNNING` with live runtime subprocess):
  ```json
  {
    "status": "ok",
    "workerState": "IDLE"
  }
  ```
- **`503 Service Unavailable`** (`STARTING`, `SHUTTING_DOWN`, or crashed subprocess):
  ```json
  {
    "status": "unhealthy",
    "workerState": "STARTING",
    "reason": "agent runtime not ready"
  }
  ```

---

## Worker-Facing APIs Exposed by Dione Orchestrator

Mounted under `/v1/dione/*` (`internal/dioneapi/server.go`). All routes require `Authorization: Bearer <DIONE_AUTH_TOKEN>` and enforce that the token belongs to the referenced `sessionId` and `workerId`.

### 1. Get Session Context — `GET /v1/dione/session/{sessionId}/context`

Returns MCP servers, capabilities, environment variables, feature flags, and skills for the session's preset.

```json
{
  "success": true,
  "data": {
    "features": {
      "enableStreamingEvents": true
    },
    "mcps": [
      {
        "mcpServerId": "mcp_github",
        "name": "github",
        "transport": "HTTP",
        "url": "https://mcp.internal/github",
        "headers": {
          "Authorization": "Bearer ..."
        }
      },
      {
        "mcpServerId": "mcp_local_fs",
        "name": "filesystem",
        "transport": "STDIO",
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", "/ws"],
        "env": {}
      }
    ],
    "capabilities": {
      "permissions": false,
      "canHandleToolCallNotifications": true,
      "canHandleThoughtNotifications": true
    },
    "variables": [
      {
        "name": "MODEL",
        "value": "anthropic/claude-sonnet-4-5"
      }
    ],
    "skills": [
      {
        "skillId": "skill_1",
        "name": "pr-review",
        "type": "URL",
        "format": "MD",
        "url": "https://skills.internal/pr-review.md"
      },
      {
        "skillId": "skill_2",
        "name": "coding-guidelines",
        "type": "IN_PLACE",
        "format": "MD",
        "data": "# Guidelines\n..."
      }
    ]
  }
}
```

- `mcps[].transport`: `"STDIO"` (requires `name`, `command`), `"HTTP"` (requires `name`, `url`), or `"SSE"` (requires `name`, `url`).
- `skills[].type`: `"URL"` (`url`) or `"IN_PLACE"` (`data`), with `format: "MD"`.

---

### 2. Get Session Messages — `GET /v1/dione/session/{sessionId}/messages`

{: .reserved }
Defined in **Contracts-V2** for cold-start conversation history hydration (`?size=50&before={messageNumber}`), returning `{ "success": true, "data": { "hasMore": false, "messages": [...] } }` with `senderType` in `HUMAN | AGENT | SYSTEM`. Currently **reserved** and not yet mounted in `dione-provider` or called by `dione-worker` (see [Issues](../issues.md)).

---

### 3. Submit Execution Callback — `POST /v1/dione/session/{sessionId}/execution/{executionId}/callback`

Delivers the terminal outcome (`SUCCEEDED`, `FAILED`, `TIMED_OUT`, `CANCELLED`) for an execution. Retried by the worker with exponential backoff (`100ms` -> `2s`, 3 attempts) on `5xx` or network errors; handled idempotently by the orchestrator.

**Success Request**

```json
{
  "workerId": "dione-worker-0123456789abcdef",
  "executionToken": "9f8e7d6c...",
  "status": "SUCCEEDED",
  "startedAtMs": 1735689600000,
  "completedAtMs": 1735689604500,
  "message": {
    "format": "MARKDOWN",
    "value": "Here is the summary..."
  },
  "error": null
}
```

**Failure / Timeout / Cancellation Request**

```json
{
  "workerId": "dione-worker-0123456789abcdef",
  "executionToken": "9f8e7d6c...",
  "status": "TIMED_OUT",
  "startedAtMs": 1735689600000,
  "completedAtMs": 1735689900000,
  "message": null,
  "error": {
    "code": "5002",
    "message": "execution timed out after 300s",
    "retryable": true
  }
}
```

**Response (`200 OK`)**: `{"accepted": true}`

---

### 4. Send Execution Event — `POST /v1/dione/session/{sessionId}/execution/{executionId}/event`

Streams intermediate `TOOL_CALLED` and `THOUGHT` notifications when enabled by `SessionContext.capabilities`. Deduplicated on the orchestrator by `eventId`.

```json
{
  "eventId": "dione-exec-7a8b9c-1",
  "sequenceNumber": 1,
  "workerId": "dione-worker-0123456789abcdef",
  "executionToken": "9f8e7d6c...",
  "timestampMs": 1735689601200,
  "type": "TOOL_CALLED",
  "mcpServerId": null,
  "toolId": "call_01",
  "toolName": "bash",
  "thoughtText": null
}
```

For `"type": "THOUGHT"`, `thoughtText` carries the coalesced reasoning block while `mcpServerId`, `toolId`, and `toolName` are `null`.

**Response (`200 OK`)**: `{"accepted": true}`

---

### 5. Report Worker State Change — `POST /v1/dione/state_change`

Reports worker lifecycle transitions (`STARTING -> IDLE`, `IDLE -> RUNNING`, `RUNNING -> IDLE`, `* -> SHUTTING_DOWN`). Out-of-order transitions with `timestampMs < lastStateTimestampMs` are ignored by the orchestrator store.

```json
{
  "type": "STATE_CHANGE",
  "workerId": "dione-worker-0123456789abcdef",
  "sessionId": "dione-sess-fedcba9876543210fedcba98",
  "executionId": "dione-exec-7a8b9c0d1e2f3a4b5c6d7e8f",
  "fromState": "RUNNING",
  "toState": "IDLE",
  "timestampMs": 1735689604510,
  "reason": "execution completed"
}
```

**Response (`200 OK`)**: `{"accepted": true}`

---

### 6. Submit Worker Heartbeat — `POST /v1/dione/heartbeat`

Periodic liveness ping sent immediately on boot completion and every `DIONE_HEARTBEAT_INTERVAL_MS` thereafter. Missing **3 consecutive heartbeats** marks the worker stale for eviction by the Reaper.

```json
{
  "heartbeatAtMs": 1735689610000,
  "workerId": "dione-worker-0123456789abcdef",
  "sessionId": "dione-sess-fedcba9876543210fedcba98",
  "workerState": "IDLE",
  "executionId": null
}
```

**Response (`200 OK`)**: `{"accepted": true}`

---

## Client & Admin APIs Exposed by Dione Orchestrator

All routes except `GET /healthz` require `Authorization: Basic <base64(user:pass)>` or `Authorization: Bearer <user>:<pass>`.

| Method & Path | Purpose | Success Response |
| --- | --- | --- |
| `GET /healthz` | Unauthenticated orchestrator liveness/readiness check | `200 OK` `{"status": "ok"}` |
| `POST /api/sessions` | Allocate a session for `{"preset": "<name>"}` without booting a worker yet | `201 Created` `{"sessionId": "dione-sess-...", "preset": "..."}` |
| `GET /admin/sessions` | List all sessions with turn count (`-1` while busy), worker ID/state, active execution ID, heartbeat age, and health | `200 OK` `{"sessions": [...]}` |
| `GET /admin/sessions/{sessionId}/logs` | Stream up to 4 MiB of worker stdout/stderr logs | `200 OK` (`text/plain; charset=utf-8`) |
| `DELETE /admin/sessions/{sessionId}` | Drain (`/v1/shutdown` -> `/v1/shutdown/force`), delete Pod/process, and remove session | `200 OK` `{"deleted": true}` |
| `GET /openai/v1/models` | List configured presets as OpenAI model objects | `200 OK` `{"object": "list", "data": [...]}` |
| `POST /openai/v1/chat/completions` | Execute a turn (JSON or `stream: true` SSE). Optional `X-Dione-Session-Id` binds/creates a multi-turn session | `200 OK` (`chat.completion` or `text/event-stream`) |

---

## Canonical Protocol Error Codes

Defined identically in `dione-orchestrator/pkg/protocol/errors.go` and `dione-worker/internal/core/model/errors.go`:

| Error Code | HTTP Status | Retryable (Default) | Description & Trigger |
| --- | --- | --- | --- |
| `4001` | `409 Conflict` | `true` | **Execution already in progress** — `POST /v1/execution` received with a different `executionId` while worker is `RUNNING`. |
| `4002` | `409 Conflict` | `true` | **Active execution exists** — Graceful `POST /v1/shutdown` called while worker is `RUNNING`. |
| `4003` | `400 Bad Request` | `false` | **Unsupported execution request** — Unknown `executionSpec.type` or unsupported protocol capability. |
| `4004` | `400 Bad Request` / `413` | `false` | **Invalid request payload** — Missing required fields, unknown JSON keys, trailing tokens, or body `> 1 MiB`. |
| `4005` | `401 Unauthorized` | `false` | **Unauthorized** — Missing/invalid Bearer token, worker/session ownership mismatch, or invalid `executionToken`. |
| `4006` | `503 Service Unavailable` | `true` | **Worker is shutting down** — Execution submitted during `SHUTTING_DOWN` (also emitted as non-retryable callback code when force-cancelled). |
| `4007` | `404 Not Found` | `false` | **Resource not found** — Unknown `sessionId` or `executionId` on `/v1/dione/*`. |
| `5001` | `503 Service Unavailable` | `true` | **Agent runtime unavailable** — Runtime not started, subprocess crashed, or worker evicted by Reaper. |
| `5002` | `504 Gateway Timeout` | `true` | **Execution timed out** — Turn exceeded `timeoutInMs` (reported in `/callback` `error.code`). |
