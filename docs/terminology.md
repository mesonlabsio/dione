---
title: Terminology
nav_order: 1
---

# Terminology
{: .no_toc }

Canonical domain model and vocabulary across the Dione Protocol specification, **Dione Orchestrator** (`dione-provider`), and **Dione Worker** (`dione`).
{: .fs-6 .fw-300 }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Core Protocol Entities

These core terms originate in the Dione Protocol specification and define the boundary between orchestration and execution:

| Term | Protocol Definition | Codebase Representation |
| --- | --- | --- |
| **Agent** | An executable template that runs inside a Dione Worker—typically a container image paired with compute resource limits and runtime parameters for the target infrastructure (Kubernetes, ECS, GKE, or local host). | Worker container image built under `dione-worker/agents/<name>/Dockerfile` (for example, `agents/opencode/Dockerfile`) paired with a **Preset** (`config.Preset`) in `dione-orchestrator`. |
| **Dione Worker (DW)** | A temporary, single-session execution instance (such as a Kubernetes Pod or local child process) spawned from an Agent template to perform tasks. Enforces `1 Worker = 1 Session = 1 Agent Runtime`. | Binary `dione` (`github.com/mesonlabsio/dione/cmd/dione`). Tracked by the orchestrator as `store.Worker` (`dione-worker-<16hex>` or runner-assigned ID). |
| **Dione Orchestrator (DO)** | The central stateful control plane ("brain") that owns sessions and agent presets, spawns and terminates workers, supplies session context, dispatches executions, and monitors worker liveness. | Binary `dione-provider` (`github.com/mesonlabsio/dione-provider/cmd/dione-provider`), backed by `orchestrator.Orchestrator`, `store.Store`, and `runner.Runner`. |
| **Session** | An ordered multi-turn conversation (sequence of messages) between a human/client and an agent. | `store.Session` in `dione-orchestrator`. Server-generated IDs have format `dione-sess-<24hex>`; clients may also supply custom URL-safe IDs via `X-Dione-Session-Id`. |
| **Execution** (or **Turn**) | One discrete unit of work executed by an agent within a session—for example, *"Summarize this PR"*. Triggered by a human message and processed strictly sequentially per session. | `protocol.ExecutionRequest` (`executionSpec.type = "USER_MESSAGE"`), tracked as `store.Execution` (`dione-exec-<24hex>`). |
| **Message** | An individual prompt sent to an agent (`HUMAN`), reply returned by an agent (`AGENT`), or system entry (`SYSTEM`) within a session, formatted as `NO_FORMAT` or `MARKDOWN`. | `protocol.PromptMessage`, `protocol.CallbackMessage`, and `protocol.SessionMessage` (`pkg/protocol/types.go`). |
| **Session Context** | Session-scoped metadata fetched by the worker during bootstrap: feature flags, MCP server definitions, orchestrator capabilities, environment variables, and skills. | `protocol.SessionContext` (`dione-orchestrator`) / `model.SessionContext` (`dione-worker`), persisted inside the worker at `{DIONE_WS}/.dione/context.json`. |
| **Workspace** | The filesystem directory (`DIONE_WS`) inside the worker where both the optional prepare hook and the agent runtime subprocess execute. | Defaults to `/ws/dione/{sessionId}` in containers and `<workspaceRoot>/<sessionId>` in `local` runner mode. |
| **Agent Runtime** | The underlying LLM-facing child process spawned inside the Dione Worker that performs model inference and tool execution (for example, `opencode acp` or `pi acp`). | Spawned by `internal/core/process` from `DIONE_AGENT_RUNTIME_CMD` with sanitized environment variables (all `DIONE_*` tokens stripped). |

---

## Orchestrator & Infrastructure Terms

| Term | Definition |
| --- | --- |
| **Preset** | A named configuration block under `presets.<name>` in `dione-provider`'s `config.yaml`. Defines the worker container `image`, `runtimeCmd`, `prepareCmd`, CPU/memory `resources`, `workerConfig` (heartbeat, timeout, idle TTL, shutdown drain), `env` variables, and `sessionContext`. Exposed to clients as an OpenAI model ID on `GET /openai/v1/models`. |
| **Runner** | The infrastructure backend interface (`runner.Runner` in `dione-orchestrator/internal/runner/`) responsible for spawning workers, deleting workers, streaming worker logs, and listing managed worker instances. Built-in modes: `kubernetes` (Pods via `client-go`), `local` (host subprocesses), and `mock` (synthetic in-memory echo/events). |
| **Bridge** | Another name for the `dione` worker binary itself, emphasizing its role as a protocol translator between Dione Protocol v2 (HTTP REST) on the north side and an Agent Runtime protocol (ACP over stdio) on the south side. |
| **Heartbeat Reaper** | Background control-plane loop (`orchestrator/reaper.go`, ticking every `5s`) that evicts workers after 3 missed heartbeats (`3 * heartbeatIntervalMs`), fails any stranded execution with error code `5001`, deletes the underlying Pod/process, and garbage-collects orphaned Kubernetes Pods across orchestrator restarts. |
| **Gateway** | An inbound client-facing API adapter layered on top of `orchestrator.Service`. Currently implemented by the OpenAI-compatible gateway (`internal/gateway/openai`) alongside the session control/admin API (`internal/controlapi`). |
| **Lazy Worker Spawning** | Creating a `Session` via `POST /api/sessions` allocates metadata immediately (`WorkerID: ""`) without booting a Pod or subprocess. The worker is spawned on demand when the first execution arrives (or transparently respawned on a later turn if the prior worker exited after `DIONE_IDLE_TTL` or crashed). |

---

## Worker, Runtime & Protocol Terms

| Term | Definition |
| --- | --- |
| **ACP (Agent Client Protocol)** | Bidirectional JSON-RPC 2.0 protocol (`protocolVersion: 1`) framed as newline-delimited JSON (NDJSON, 1 MiB max frame) over `stdin`/`stdout` between `dione` and the Agent Runtime subprocess. Implemented in `dione-worker/internal/protocol/acp/`. |
| **Prepare Hook** | Optional setup command (`DIONE_AGENT_PREPARE_CMD`, parsed into argv without a shell unless invoked as `sh -c '...'`) executed in `DIONE_WS` *after* session context is written to `DIONE_CONTEXT_FILE` and *before* the Agent Runtime starts. Used to stage auth files, clone repos, or materialize skills. Non-zero exit aborts worker startup. |
| **Capabilities** | Boolean flags in `SessionContext.capabilities` (`permissions`, `canHandleToolCallNotifications`, `canHandleThoughtNotifications`) advertised by the orchestrator so the worker only emits intermediate `/event` requests the orchestrator wants to consume. |
| **Skills** | Reusable Markdown instructions attached to `SessionContext.skills` either inline (`type: "IN_PLACE"`, `data: "..."`) or by reference (`type: "URL"`, `url: "https://..."`) with `format: "MD"`. |
| **MCP Server Definition** | Model Context Protocol tool server configured in `SessionContext.mcps` using `STDIO` (`command`, `args`, `env`), `HTTP` (`url`, `headers`), or `SSE` (`url`, `headers`) transport and forwarded into ACP `session/new`. |

---

## Security & Correlation Tokens

Dione uses distinct credentials for each trust boundary so secrets never cross into untrusted processes:

| Credential / Token | Direction | Purpose |
| --- | --- | --- |
| **Client Credentials** (`auth.username` / `auth.password`) | `Client -> Orchestrator` | Authenticates `/api/*`, `/admin/*`, and `/openai/v1/*` via `Authorization: Basic <base64>` or `Authorization: Bearer <username>:<password>`. Never passed to workers. |
| **`DIONE_BRIDGE_TOKEN`** | `Orchestrator -> Worker` | Per-worker 64-hex secret generated at worker registration. Sent as `Authorization: Bearer <DIONE_BRIDGE_TOKEN>` on `/v1/execution`, `/v1/status`, and `/v1/shutdown*`. Stripped before spawning the Agent Runtime. |
| **`DIONE_AUTH_TOKEN`** | `Worker -> Orchestrator` | Per-worker 64-hex secret generated at worker registration. Sent as `Authorization: Bearer <DIONE_AUTH_TOKEN>` on all `/v1/dione/*` endpoints and bound to that exact `(workerId, sessionId)` pair. Stripped before spawning the Agent Runtime. |
| **`executionToken`** | `Orchestrator <-> Worker` | Per-execution 64-hex secret issued in `POST /v1/execution` and echoed in `/event` and `/callback` payloads to prevent stale or replayed callbacks across executions. |

---

## Events, Callbacks & Local Artifacts

### Two-Level Worker Event Pipeline

Inside `dione-worker`, runtime notifications pass through two internal representations before crossing the network:

1. **Level-1 Wire Updates (`acp.SessionUpdate`)**: Raw ACP `session/update` notifications emitted by the Agent Runtime over stdio (`agent_message_chunk`, `agent_thought_chunk`, `tool_call`, `tool_call_update`, `plan`, `usage_update`).
2. **Level-2 Canonical Events (`model.SessionEvent`)**: Protocol-neutral structs (`agent_message`, `agent_thought`, `tool_call`, `tool_call_update`, `plan`, `usage`, `permission_request`, `permission_decision`, `error`, `turn_complete`) persisted verbatim to disk and fanned out to observers.
3. **Dione Protocol Wire Events (`POST /v1/dione/.../event`)**: Capability-gated HTTP notifications sent to the orchestrator:
   - `THOUGHT`: Coalesced per `messageId` block so token-by-token thought deltas do not flood HTTP.
   - `TOOL_CALLED`: Deduplicated per `toolCallId` when a tool invocation begins.
4. **Gateway SSE Chunks (`/openai/v1/chat/completions`)**: Streamed to OpenAI clients as `delta.reasoning_content` (thoughts and `[tool: <name>]` markers), `: booting worker...` SSE comment keepalives during cold start, and `delta.content` for the final reply.

### Terminal Callbacks

Every admitted execution ends with an idempotent `POST /v1/dione/session/{sessionId}/execution/{executionId}/callback` carrying one of four terminal statuses:

- `SUCCEEDED` — Agent runtime completed the turn (`end_turn`, `max_tokens`, `max_turn_requests`, or `refusal`) and produced a `MARKDOWN` reply.
- `TIMED_OUT` — Turn exceeded `timeoutInMs` (error code `5002`, `retryable: true`); worker cancelled the turn and returned to `IDLE`.
- `FAILED` — Agent runtime errored or exited unexpectedly (`5001`).
- `CANCELLED` — Execution was aborted by `POST /v1/shutdown/force` (`4006`) or session deletion.

### Workspace Files & Transcripts

Each Dione Worker maintains a structured local layout inside `DIONE_WS`:

```text
{DIONE_WS}/
├── .dione/
│   └── context.json                 # Raw SessionContext JSON (chmod 0600), pointed to by DIONE_CONTEXT_FILE
└── {executionId}/
    ├── transcript.jsonl             # Complete Level-2 model.SessionEvent stream (chmod 0644)
    └── result.md                    # Aggregated final assistant reply for the turn (chmod 0644)
```

---

## Identifier Conventions

| Identifier | Format / Constraints | Source |
| --- | --- | --- |
| `sessionId` | Server-generated `dione-sess-<24hex>`, or client-supplied path-safe string (`1..128` ASCII letters, digits, `.`, `_`, `-`; cannot be `.` or `..` or contain `/` or `\`). | `POST /api/sessions` or `X-Dione-Session-Id` header |
| `workerId` | `dione-worker-<16hex>` (registered in `Store`); Kubernetes Pod names sanitize `<workerId>` into RFC-1123 DNS labels (`<= 63` chars, appending a SHA-256 suffix when needed). | `Store.RegisterWorker` / `k8s.Runner` |
| `executionId` | `dione-exec-<24hex>` (validated path-safe component, `<= 128` chars). | `Store.StartExecution` |
| `eventId` | `{executionId}-{sequenceNumber}` (1-based monotonic sequence per execution). | `eventreporter.Reporter` |
| `X-Request-Id` | `req-<16hex>` (generated by orchestrator middleware if not supplied by caller). | `httpx.RequestID` |
