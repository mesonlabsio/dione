---
title: Architecture
nav_order: 2
has_children: true
---

# Architecture
{: .no_toc }

High-level system architecture, plane boundaries, state machines, end-to-end runtime sequences, and failure recovery across Dione Protocol v2.
{: .fs-6 .fw-300 }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Design Principles

Dione splits agent execution into a **stateful control plane** and an **ephemeral data plane**:

1. **Stateful Orchestration (`dione-provider`)**: Owns session lifecycle, preset definitions, session context (MCPs, skills, variables, capabilities), per-session turn serialization, worker scheduling, liveness monitoring, and client-facing LLM gateways (`/openai/v1/*`, `/api/sessions`, `/admin/*`).
2. **Ephemeral Execution (`dione` worker)**: Each worker instance is spawned from an Agent template (a Kubernetes Pod or isolated local process group) and enforces a strict **`1 Worker = 1 Session = 1 Agent Runtime`** cardinality. At most one execution turn runs at any time.
3. **Zero-Leak Credential Isolation**:
   - Client API passwords (`DIONE_PROVIDER_PASSWORD`) stay inside `dione-provider` and are stripped before spawning local workers.
   - Worker-to-Orchestrator (`DIONE_AUTH_TOKEN`) and Orchestrator-to-Worker (`DIONE_BRIDGE_TOKEN`) Bearer tokens are generated uniquely per worker (`64-hex` random bytes), verified in constant time via SHA-256 digests, and **stripped from the environment** before `dione` spawns the LLM Agent Runtime child process.
4. **Protocol-Neutral Seams**:
   - On the orchestrator, `orchestrator.Service` decouples client gateways (`gateway/openai`, `controlapi`) from infrastructure runners (`kubernetes`, `local`, `mock`) and state stores (`store.Store`).
   - On the worker, `internal/core/` contains zero ACP-specific imports; `internal/protocol/acp/` plugs in via `core/protocol.Registry`.

---

## System Block Diagram

```mermaid
flowchart TB
    Client["Human / Client SDK / OpenCode Plugin"]

    subgraph ControlPlane["Control Plane — Dione Orchestrator (dione-provider)"]
        Gateways["Client Gateways<br/>(/openai/v1/*, /api/sessions, /admin/*, /healthz)"]
        OrchSvc["Orchestrator Service<br/>(Per-Session Turn Lock & Lazy Worker Spawn)"]
        DioneAPI["Worker Mailbox API<br/>(/v1/dione/session/*/context, /callback, /event,<br/>/v1/dione/state_change, /v1/dione/heartbeat)"]
        Store["Session, Worker & Execution Store<br/>(Presets, Tokens, Event Pub/Sub)"]
        Reaper["Heartbeat Reaper<br/>(3x Missed SLA & Orphan Pod GC)"]
    end

    Infra["Runner Backend<br/>(Kubernetes Pods / Local Process Group / Mock)"]

    subgraph DataPlane["Data Plane — Dione Worker (dione) [1 Worker = 1 Session]"]
        WorkerHTTP["Worker HTTP Server<br/>(/v1/execution, /v1/status, /v1/shutdown, /v1/shutdown/force, /health)"]
        Controller["Bootstrap & Runtime State Machine<br/>(STARTING / IDLE / RUNNING / SHUTTING_DOWN)"]
        Pipelines["Heartbeat, StateChange &<br/>Coalescing Event Reporter"]
        Adapter["Runtime Protocol Adapter<br/>(ACP JSON-RPC 2.0 over NDJSON stdio)"]
        subgraph Sandbox["Workspace (DIONE_WS = /ws/dione/{sessionId})"]
            Prepare["Prepare Hook (Optional)<br/>(DIONE_AGENT_PREPARE_CMD)"]
            Runtime["Agent Runtime Subprocess<br/>(e.g., opencode acp)"]
            Artifacts[".dione/context.json<br/>{executionId}/transcript.jsonl & result.md"]
        end
    end

    LLM["LLM Providers<br/>(Anthropic, OpenAI, Gemini, etc.)"]
    MCP["MCP Servers<br/>(STDIO / HTTP / SSE)"]

    Client -->|"Chat Turn + X-Dione-Session-Id"| Gateways
    Gateways --> OrchSvc
    OrchSvc <--> Store
    DioneAPI <--> Store
    Reaper <--> Store
    OrchSvc -->|"Spawn / Delete / Logs"| Infra
    Reaper -->|"Delete Stale / Orphan Workers"| Infra
    Infra -.->|"Boots with DIONE_* Env Vars"| DataPlane

    OrchSvc -->|"POST /v1/execution<br/>GET /v1/status, /health<br/>POST /v1/shutdown*"| WorkerHTTP
    WorkerHTTP --> Controller
    Controller -->|"GET /context<br/>POST /callback"| DioneAPI
    Pipelines -->|"POST /heartbeat, /state_change, /event"| DioneAPI
    Controller --> Pipelines
    Controller -->|"1. Write context.json & Run Hook"| Prepare
    Controller -->|"2. Spawn Sanitized Child"| Adapter
    Adapter <-->|"NDJSON JSON-RPC 2.0"| Runtime
    Adapter -->|"Persist"| Artifacts
    Runtime -->|"Inference"| LLM
    Runtime -->|"Tool Calls"| MCP
```

---

## Lifecycle State Machines

### 1. Worker Lifecycle State Machine

Every Dione Worker moves through four externally observable states (`STARTING`, `IDLE`, `RUNNING`, `SHUTTING_DOWN`). Internally, `Runtime` also tracks a terminal `CLOSED` state that is masked to `SHUTTING_DOWN` on external HTTP responses.

```mermaid
stateDiagram-v2
    [*] --> STARTING : Process booted with DIONE_* env vars

    STARTING --> IDLE : Context fetched, prepare hook exit 0,<br/>ACP initialize + session/new succeeded<br/>(emit STATE_CHANGE, /health = 200)
    STARTING --> TERMINATED : Missing env, context error, prepare hook != 0,<br/>or runtime handshake failed (exit 1)

    IDLE --> RUNNING : POST /v1/execution accepted (202)<br/>(emit STATE_CHANGE)
    RUNNING --> IDLE : Turn completed / failed / timed out<br/>while runtime alive<br/>(clear active turn -> emit STATE_CHANGE -> POST /callback)

    IDLE --> SHUTTING_DOWN : POST /v1/shutdown (200),<br/>POST /v1/shutdown/force (200),<br/>or DIONE_IDLE_TTL expired
    RUNNING --> SHUTTING_DOWN : POST /v1/shutdown/force (200)<br/>(cancel turn, best-effort CANCELLED 4006 callback)
    RUNNING --> SHUTTING_DOWN : Agent runtime subprocess crashed<br/>(POST FAILED 5001 callback, /health = 503)

    SHUTTING_DOWN --> TERMINATED : Drain complete (DIONE_SHUTDOWN_DRAIN) & exit
    TERMINATED --> [*]
```

#### Worker HTTP Endpoint Matrix by State

| Worker State | `GET /health` | `POST /v1/execution` | `POST /v1/shutdown` | `POST /v1/shutdown/force` |
| --- | --- | --- | --- | --- |
| `STARTING` | `503` (`agent runtime not ready`) | `503` (`5001`) | `200` (`success: true`) | `200` (`success: true`) |
| `IDLE` | `200` (`status: ok`) | `202` (`accepted: true`) | `200` (`success: true`) | `200` (`success: true`) |
| `RUNNING` | `200` (`status: ok`) | `202` if same `executionId` (idempotent); else `409` (`4001`) | `409` (`4002`) | `200` (`success: true`) |
| `SHUTTING_DOWN` | `503` (`worker is shutting down`) | `503` (`4006`) | `200` (`success: true`) | `200` (`success: true`) |

{: .note }
If the Agent Runtime subprocess exits unexpectedly while the worker is `IDLE` or `RUNNING`, `GET /health` immediately returns `503` (`reason: "agent runtime exited"`).

---

### 2. Session Lifecycle (Orchestrator)

Sessions in `dione-provider` outlive individual worker instances:

```mermaid
stateDiagram-v2
    [*] --> Workerless : POST /api/sessions or first turn w/ X-Dione-Session-Id
    Workerless --> BootingWorker : Turn arrives (acquire session turnLock)
    BootingWorker --> WarmIdle : Runner.Spawn + /health = 200 -> Turn completes
    BootingWorker --> Workerless : Spawn failed (release worker, return 502)

    WarmIdle --> ExecutingTurn : Next turn arrives (/health = 200)
    ExecutingTurn --> WarmIdle : Callback received (SUCCEEDED / FAILED / TIMED_OUT)

    WarmIdle --> Workerless : Worker IdleTTL exit or Reaper eviction (3 missed heartbeats)
    ExecutingTurn --> Workerless : Worker crash / Reaper eviction (active execution fails w/ 5001)

    Workerless --> Deleted : DELETE /admin/sessions/{id}
    WarmIdle --> Deleted : DELETE /admin/sessions/{id} (/v1/shutdown -> Runner.Delete)
    ExecutingTurn --> Deleted : DELETE /admin/sessions/{id} (/v1/shutdown/force -> Runner.Delete)
    Deleted --> [*]
```

---

### 3. Execution Lifecycle

Each turn creates an `Execution` (`dione-exec-<24hex>`) paired with a one-time `executionToken`:

1. **Created (`StartExecution`)**: Orchestrator enforces at most one in-flight execution per session in `Store`.
2. **Accepted (`202 Accepted`)**: Worker validates `DIONE_BRIDGE_TOKEN`, payload schema, and `IDLE` state, then starts the ACP prompt turn asynchronously.
3. **Streaming (`0..N` Events)**: Worker posts coalesced `THOUGHT` and deduplicated `TOOL_CALLED` events to `/v1/dione/session/{sessionId}/execution/{executionId}/event` (when enabled in `SessionContext.capabilities`).
4. **Finalized (Exactly Once)**: Completed via `/callback` (or orchestrator cancellation/eviction) into one of:
   - `SUCCEEDED` — `message` populated (`MARKDOWN`), `error: null`.
   - `TIMED_OUT` — `error.code = "5002"`, `retryable = true`.
   - `FAILED` — `error.code = "5001"` (runtime failure or worker eviction).
   - `CANCELLED` — `error.code = "4006"` on force shutdown, or orchestrator session teardown.

---

## End-to-End Sequence Diagrams

### 1. Cold Boot & Readiness Flow

```mermaid
sequenceDiagram
    participant Client as Client (SSE)
    participant DO as Dione Orchestrator
    participant Infra as Runner (K8s / Local)
    participant DW as Dione Worker
    participant Prep as Prepare Hook
    participant AR as Agent Runtime

    Client->>DO: POST /openai/v1/chat/completions (stream: true)
    DO-->>Client: SSE role chunk + ": booting worker..." (every 5s)
    DO->>Infra: RegisterWorker + Spawn with DIONE_* env vars
    Infra->>DW: Start process (state = STARTING, /health = 503)

    DW->>DO: GET /v1/dione/session/{sessionId}/context (Bearer DIONE_AUTH_TOKEN)
    DO-->>DW: 200 OK (features, mcps, capabilities, variables, skills)

    DW->>DW: Create DIONE_WS & write .dione/context.json (0600)

    opt DIONE_AGENT_PREPARE_CMD is set
        DW->>Prep: Exec argv in DIONE_WS (env + variables + DIONE_CONTEXT_FILE)
        alt Exit code == 0
            Prep-->>DW: Workspace & agent config staged
        else Exit code != 0
            Prep-->>DW: Combined stdout/stderr error
            DW->>DW: Exit 1 (Orchestrator fails turn w/ 502)
        end
    end

    DW->>AR: Spawn DIONE_AGENT_RUNTIME_CMD (DIONE_* stripped from env)
    DW->>AR: JSON-RPC initialize (protocolVersion: 1)
    AR-->>DW: InitializeResponse (capabilities)
    DW->>AR: JSON-RPC session/new (cwd: DIONE_WS, mcpServers)
    AR-->>DW: NewSessionResponse (acpSessionId)

    DW->>DW: Transition STARTING -> IDLE, start heartbeat loop, bind HTTP
    DW->>DO: POST /v1/dione/state_change (STARTING -> IDLE)
    DO-->>DW: 200 OK (accepted: true)

    Infra->>DW: Poll GET /health
    DW-->>Infra: 200 OK (status: ok, workerState: IDLE)
    Infra-->>DO: WorkerHandle ready
```

---

### 2. Execution Dispatch, Event Streaming & Callback Flow

```mermaid
sequenceDiagram
    participant Client as Client (SSE)
    participant DO as Dione Orchestrator
    participant DW as Dione Worker
    participant AR as Agent Runtime

    DO->>DW: POST /v1/execution (Bearer DIONE_BRIDGE_TOKEN, executionId, executionToken, timeoutInMs)
    DW->>DW: Acquire turn token, IDLE -> RUNNING
    DW-->>DO: 202 Accepted (accepted: true)
    DW->>DO: POST /v1/dione/state_change (IDLE -> RUNNING)

    DW->>AR: JSON-RPC session/prompt (text prompt)
    loop During active ACP turn
        AR-->>DW: session/update (agent_thought_chunk / tool_call / agent_message_chunk)
        opt Reverse permission request
            AR->>DW: session/request_permission
            DW-->>AR: Auto-select allow_once (fallback allow_always)
        end
        opt Enabled in SessionContext.capabilities
            DW->>DO: POST /v1/dione/session/{sessionId}/execution/{executionId}/event
            DO-->>DW: 200 OK (deduplicated by eventId)
            DO-->>Client: SSE delta.reasoning_content
        end
    end

    AR-->>DW: PromptResponse (stopReason: end_turn)
    DW->>DW: Persist transcript.jsonl & result.md; flush event queue (5s cap)
    DW->>DW: Atomically clear active turn & transition RUNNING -> IDLE
    DW->>DO: POST /v1/dione/state_change (RUNNING -> IDLE)
    DW->>DO: POST /v1/dione/session/{sessionId}/execution/{executionId}/callback (SUCCEEDED)
    DO-->>DW: 200 OK (idempotent on (executionId, executionToken))
    DO-->>Client: SSE delta.content + finish_reason: "stop" + [DONE]
```

---

### 3. Heartbeat, Idle Reaping & Shutdown Flows

```mermaid
sequenceDiagram
    participant DO as Dione Orchestrator
    participant DW as Dione Worker
    participant AR as Agent Runtime

    loop Every DIONE_HEARTBEAT_INTERVAL_MS (default 10s)
        DW->>DO: POST /v1/dione/heartbeat (workerId, sessionId, workerState, executionId)
        DO-->>DW: 200 OK (accepted: true)
    end

    alt Graceful Shutdown (when IDLE or IdleTTL expires)
        DO->>DW: POST /v1/shutdown
        DW->>DW: Transition IDLE -> SHUTTING_DOWN
        DW-->>DO: 200 OK (success: true)
        DW->>DO: POST /v1/dione/state_change (IDLE -> SHUTTING_DOWN)
        DW->>AR: session/close (if supported, 3s cap) + SIGTERM process group
        DW->>DW: Exit 0
    else Force Shutdown (when RUNNING)
        DO->>DW: POST /v1/shutdown/force
        DW->>DW: Cancel turn context, RUNNING -> SHUTTING_DOWN
        DW-->>DO: 200 OK (success: true, non-blocking)
        DW->>AR: Async session/cancel (2s cap)
        DW->>DO: POST /callback (status: CANCELLED, code: 4006, best-effort within drain)
        DW->>AR: Close & SIGTERM/SIGKILL process group
        DW->>DW: Exit 0
    end
```

---

## Failure Modes & Recovery

| Failure Scenario | Detection | Worker Behavior | Orchestrator Behavior |
| --- | --- | --- | --- |
| **Bootstrap failure** (missing `DIONE_*` env, orchestrator unreachable, non-zero `DIONE_AGENT_PREPARE_CMD`, ACP handshake error, `ImagePullBackOff`) | Process exits `1`; K8s Pod enters `Failed`/waiting error; `/health` never reaches `200` | Logs structured error and exits `1` before binding HTTP | Aborts `ensureWorker`, cleans up Pod/process via `Runner.Delete`, revokes worker tokens, returns `502 Bad Gateway` |
| **Execution timeout** | Turn timer exceeds `timeoutInMs` (or `DIONE_DEFAULT_TIMEOUT`) | Sends `session/cancel`, transitions `RUNNING -> IDLE`, sends `TIMED_OUT` (`5002`, `retryable: true`) callback | Completes execution with `TIMED_OUT`; worker remains warm and reusable for the next turn |
| **Agent runtime crash mid-turn** | `session.Alive()` becomes `false` or stdio EOF during `session/prompt` | Marks `/health` `503`, transitions `RUNNING -> SHUTTING_DOWN`, sends `FAILED` (`5001`) callback, exits | Fails current turn; next turn detects unhealthy/missing worker and transparently spawns a replacement |
| **Callback network/5xx failure** | HTTP `5xx` or transport error on `POST /callback` | Retries up to 3 attempts with exponential backoff (`100ms` -> `2s`) echoing same `(executionId, executionToken)` | Deduplicates callbacks idempotently by `(executionId, executionToken)` |
| **Worker hang or network partition** | Reaper observes `> 3 * heartbeatIntervalMs` since last heartbeat/state change | Unreachable | `EvictWorker` fails in-flight execution (`5001`), detaches worker from session, and calls `Runner.Delete` |
| **Orchestrator restart with live K8s worker Pods** | `Reaper` invokes `k8s.Runner.ListManagedWorkers` (`app.kubernetes.io/managed-by=dione-provider`) | Worker continues until terminated | Unknown Pods not present in `Store` are garbage-collected automatically |

---

## Deep-Dive Architecture Pages

- **[Protocol Contracts](contracts.md)** — Complete `DIONE_*` environment specification, Worker HTTP endpoints, Orchestrator `/v1/dione/*` endpoints, Client/Admin/OpenAI endpoints, and error codes.
- **[Orchestrator Internals](orchestrator.md)** — `dione-provider` package boundaries, per-session locking, `mock`/`local`/`kubernetes` runners, in-memory store, and heartbeat reaper.
- **[Worker & ACP Internals](worker.md)** — `dione` package boundaries, `Runtime` synchronization invariants, NDJSON JSON-RPC 2.0 ACP adapter, permission auto-approval, event coalescing, and local JSONL transcripts.
