---
title: Orchestrator Internals
parent: Architecture
nav_order: 2
---

# Orchestrator Internals (`dione-provider`)
{: .no_toc }

Internal architecture, concurrency model, runner backends, in-memory store semantics, and reaper mechanics of `github.com/mesonlabsio/dione-provider`.
{: .fs-6 .fw-300 }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Package Boundaries

`dione-orchestrator` separates wire adapters (`controlapi`, `gateway/openai`, `dioneapi`) from the protocol-agnostic `orchestrator.Service`, pluggable `runner.Registry`, and `store.Store`:

```mermaid
flowchart LR
    Main["cmd/dione-provider"]
    Cfg["internal/config<br/>(YAML + AST ${VAR} expansion)"]
    HTTPX["internal/httpx<br/>(RequestID, AccessLog, Recover)"]
    Auth["internal/auth<br/>(Basic & Bearer SHA-256)"]

    subgraph Gateways["Inbound HTTP Surfaces"]
        OpenAI["internal/gateway/openai<br/>(/openai/v1/*)"]
        Ctrl["internal/controlapi<br/>(/healthz, /api/sessions, /admin/*)"]
        DioneAPI["internal/dioneapi<br/>(/v1/dione/*)"]
    end

    Svc["internal/orchestrator<br/>(Service, Orchestrator, MockService, Reaper)"]
    Store["internal/store<br/>(SessionStore, WorkerStore, ExecutionStore)"]
    WC["internal/workerclient<br/>(Worker HTTP Client & Dialer)"]

    subgraph Runners["internal/runner"]
        Reg["Registry"]
        Local["local.Runner"]
        K8s["k8s.Runner"]
    end

    Proto["pkg/protocol<br/>(Public Wire Contracts)"]

    Main --> Cfg
    Main --> HTTPX
    Main --> Auth
    Main --> Gateways
    Main --> Svc
    OpenAI --> Svc
    Ctrl --> Svc
    DioneAPI --> Store
    Svc --> Store
    Svc --> WC
    Svc --> Reg
    Reg --> Local
    Reg --> K8s
    DioneAPI --> Proto
    WC --> Proto
```

---

## Session Concurrency & Lazy Worker Provisioning

`orchestrator.Orchestrator` (`internal/orchestrator/orchestrator.go`) coordinates concurrent client calls safely without holding a global mutex across slow network or container operations:

1. **Two-Tier Locking**:
   - A short-lived map mutex guards lookup/creation of per-session `sessionState` structs.
   - Each `sessionState` owns a 1-buffered channel `turnLock` (`chan struct{}`), a session-scoped cancellation context (`ctx`/`cancel`), an active worker pointer, and an integer `turns` counter (`messageNumber`).
   - While `turnLock` is held, `GET /admin/sessions` reports `turnCount: -1` to signal an in-flight turn.
2. **Lazy Worker Allocation (`ensureWorker`)**:
   - Creating a session via `POST /api/sessions` only writes `store.Session` (`WorkerID: ""`).
   - When `ExecuteTurn` acquires `turnLock`, it checks whether an attached worker exists and passes a 5-second `GET /health` check.
   - If no healthy worker is attached, `ensureWorker` calls `Store.RegisterWorker` (minting fresh 64-hex `DIONE_AUTH_TOKEN` and `DIONE_BRIDGE_TOKEN` secrets), starts a 5-second ticker emitting `StreamEvent{Kind: "keepalive", Text: "booting worker..."}`, and invokes `Runner.Spawn`.
3. **Graceful Session Teardown (`DeleteSession` & `Close`)**:
   - Cancels `sessionState.ctx` immediately so any waiting/streaming turn unblocks.
   - Calls `POST /v1/shutdown` (10s timeout); if the worker rejects with `409 / 4002` (or errors), escalates to `POST /v1/shutdown/force`, then calls `Runner.Delete` (20s timeout) and revokes worker credentials in `Store`.

---

## Runner Backends

`dione-provider` ships three execution modes configured via `runner.mode`:

### 1. `mock` (`orchestrator.MockService`)

- Short-circuits `Store` and `Runner` entirely for zero-dependency client and plugin testing.
- Validates presets and sessions, emits a synthetic `thought` event, a synthetic `tool` event (`mock_workspace_read`), and a formatted echo reply.

### 2. `local` (`internal/runner/local`)

Spawns real `dione` worker child processes directly on the host machine:

- **Loopback Isolation**: Reserves an ephemeral `127.0.0.1:<port>` per worker.
- **Workspace Confinement**: Resolves `<workspaceRoot>/<sessionId>` (default `$TMPDIR/dione-provider-ws/<sessionId>`) and verifies via `filepath.Rel` that the path cannot escape `workspaceRoot`.
- **Environment Allowlisting**: Rather than inheriting `os.Environ()` wholesale, `local.Runner` copies only safe host keys (`PATH`, `HOME`, `USER`, `LOGNAME`, `SHELL`, `LANG`, `LC_ALL`, `TMPDIR`, `SSL_CERT_FILE`, `SSL_CERT_DIR`, `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_CACHE_HOME`, `XDG_STATE_HOME`), overlays `preset.env`, and sets `DIONE_*` last so `DIONE_PROVIDER_PASSWORD` never leaks into local workers.
- **Process Group Lifecycle & Ring-Buffer Logs**: Launches `dione` with `Setpgid: true` (`WaitDelay: 3s`), captures up to **256 KiB** of combined stdout/stderr in a thread-safe ring buffer for `/admin/sessions/{id}/logs`, polls `/health` every `50ms` (2-minute ready timeout), and kills `-pgid` (`SIGTERM` -> `5s` -> `SIGKILL`) on `Delete` or orchestrator shutdown (`runner.Closer`).

### 3. `kubernetes` (`internal/runner/k8s`)

Schedules one Kubernetes Pod per session using `k8s.io/client-go`:

- **Auth Modes**: `incluster` (`rest.InClusterConfig`), `kubeconfig` (`clientcmd`), or `manual` (`endpoint`, `token`, `caCertPath`, `insecureSkipVerify`).
- **Pod Specification**:
  - Namespace: `kubernetes.namespace` (`dione-workers` by default), isolating untrusted worker workloads from the `dione` control-plane namespace.
  - Naming & Labels: RFC-1123 DNS-safe Pod name (truncating + appending an 8-char SHA-256 suffix when needed), labeled with `app.kubernetes.io/managed-by=dione-provider`, `dione.mesonlabs.io/worker-id`, and `dione.mesonlabs.io/preset`, with full raw IDs stored in annotations.
  - Container: Single container `dione` on TCP `8080`, `RestartPolicy: Never`, `AutomountServiceAccountToken: false` (unless explicitly enabled), configured CPU/memory requests & limits, HTTP readiness probe on `GET /health:8080`, and deterministically sorted `env` variables.
- **Fast-Fail Readiness Loop**: Combines the Kubernetes `Watch` API with a `500ms` fallback `Get` poll (5-minute cap). Immediately aborts startup instead of timing out if the Pod enters `PodFailed`, the container terminates, or kubelet reports fatal waiting states (`CrashLoopBackOff`, `ImagePullBackOff`, `ErrImagePull`, `InvalidImageName`, `CreateContainerConfigError`, `CreateContainerError`, `RunContainerError`), then confirms HTTP `200` on `http://<PodIP>:8080/health`.
- **Log Streaming**: Streams Pod logs via `Pods.GetLogs` capped at **4 MiB**.

---

## Store Semantics & Event Pub/Sub (`internal/store`)

`MemoryStore` implements the `SessionStore`, `WorkerStore`, and `ExecutionStore` interfaces with `sync.RWMutex`:

- **Constant-Time Token Indexing**: `DIONE_AUTH_TOKEN` values are indexed by `sha256.Sum256(token)` and verified with `subtle.ConstantTimeCompare` so authentication neither iterates workers linearly nor leaks timing side channels.
- **Monotonic State Changes**: `RecordStateChange` ignores delayed/reordered HTTP deliveries whose `timestampMs < worker.LastStateTimestampMs`.
- **Execution Event Backlog & Fan-Out**: Each in-flight `memoryExecution` deduplicates `/event` deliveries by `eventId`, retains up to **1,024** ordered events for late subscribers, and pushes live events to per-subscriber channels buffered at **256** items.
- **Single-Finalization Guarantee**: `CompleteExecution`, `CancelExecution`, and `EvictWorker` share an atomic `finish` path: the first terminal outcome closes all subscriber channels and wakes blocked `Wait()` callers; subsequent duplicate callbacks return `duplicate = true` cleanly.

---

## Heartbeat Reaper & Orphan Pod Garbage Collection

`orchestrator/reaper.go` runs immediately on startup and every **5 seconds**:

1. **Tracked Worker Eviction**:
   - For workers in `IDLE`, `RUNNING`, or `SHUTTING_DOWN`, the staleness deadline is `3 * preset.workerConfig.heartbeatIntervalMs` (default `30s`) past `max(LastHeartbeatAt, LastStateChange, CreatedAt)`.
   - For workers still in `STARTING` with zero heartbeats, the Reaper grants `ReadyTimeout + 3 * heartbeatIntervalMs` so legitimate cold image pulls are not prematurely killed.
   - Stale workers are evicted via `Store.EvictWorker` (completing any stranded execution with `FAILED` / `5001`), detached from `sessionState`, and deleted via `Runner.Delete`.
2. **Untracked Kubernetes Pod Cleanup**:
   - Because `MemoryStore` is volatile across `dione-provider` restarts, the Reaper also checks whether the active `Runner` implements `runner.ManagedWorkerLister`.
   - In `kubernetes` mode, `ListManagedWorkers` queries Pods matching `app.kubernetes.io/managed-by=dione-provider` in `dione-workers`; any Pod unknown to `Store` is deleted automatically so orphaned Pods never leak cluster resources.

---

## Client Error Sanitization (`gateway/openai`)

When `ExecuteTurn` returns an error on `/openai/v1/chat/completions`, `classifyExecutionError` maps internal failures into clean client messages (`worker timed out`, `worker failed to start`, `worker execution failed`, or `request cancelled`) while logging full diagnostics server-side—ensuring internal Kubernetes Pod names, Pod IPs, and container stderr traces never leak to external API consumers.
