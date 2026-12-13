---
title: Issues
nav_order: 6
---

# Issues & Future Work
{: .no_toc }

Planned Dione Protocol v2 enhancements, scalability milestones, and known architectural limitations across `dione-orchestrator` and `dione-worker`.
{: .fs-6 .fw-300 }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Protocol & Transport Roadmap

These items track planned capabilities defined in the Dione Protocol v2 design and **Contracts-V2** specification:

### 1.1 Async Kafka Transport (`Worker -> Orchestrator`)
- **Current State**: `DIONE_TRANSPORT_PROTOCOL` only accepts `"REST"`. Every heartbeat, state transition, intermediate thought/tool event, and terminal callback is delivered over synchronous HTTP POST requests to `/v1/dione/*`.
- **Future Work**: Add a Kafka producer/consumer transport (`DIONE_TRANSPORT_PROTOCOL="KAFKA"`) for high-throughput, decoupled ingestion of worker telemetry, streaming execution events, heartbeats, and callbacks at large fleet scale.

### 1.2 Conversation Message History Hydration on Cold Worker Respawn
- **Current State**:
  - `GET /v1/dione/session/{sessionId}/messages?size={size}&before={messageNumber}` is specified in **Contracts-V2** and `DIONE_MESSAGE_HISTORY_SIZE` (`1..200`, default `50`) is validated by `dione-worker` config, but the endpoint is not yet implemented in `dione-provider` or called during `bootstrap.Boot`.
  - Meanwhile, `gateway/openai` extracts only the latest `role: "user"` prompt (`extractLatestUserPrompt`) per turn because multi-turn memory is held live inside the warm `opencode acp` subprocess.
  - **Impact**: If an idle worker exits after `DIONE_IDLE_TTL` (or crashes and is respawned on a subsequent turn), the newly spawned worker starts with a clean conversation context even though the `sessionId` was preserved.
- **Future Work**: Persist ordered `HUMAN` / `AGENT` / `SYSTEM` session messages in `dione-provider`, implement `GET /v1/dione/session/{sessionId}/messages`, and hydrate prior turns into the agent runtime (via ACP `session/load` or context replay) during cold worker bootstrap.

### 1.3 Multimodal & Binary Attachment Support
- **Current State**: Both `gateway/openai` and `acp.Session.Prompt` accept and return text-only messages (`ContentBlock{Type: "text"}` and `CallbackMessage{Format: "MARKDOWN"}`). Images, PDFs, audio, and file artifacts generated inside `DIONE_WS` cannot be attached to execution requests or callbacks.
- **Future Work**: Extend `ExecutionSpec` and `CallbackRequest` with typed content blocks / presigned object-store attachment references, and forward multimodal `ContentBlock` payloads through ACP.

### 1.4 Persistent Session Filesystems & Durable Artifacts
- **Current State**:
  - In `kubernetes` mode, `k8s.Runner` creates Pods without persistent volume claims (PVCs) or workspace snapshot hooks. When a worker Pod is reaped (`DIONE_IDLE_TTL`) or deleted, `DIONE_WS` is lost.
  - Although `dione-worker` writes rich per-turn audit logs to `{DIONE_WS}/{executionId}/transcript.jsonl` and `{DIONE_WS}/{executionId}/result.md`, those files remain local to the ephemeral worker filesystem and are not uploaded or exposed via an orchestrator API.
- **Future Work**: Support reattachable workspace volumes / snapshot-and-restore across ephemeral worker lifecycles, and ship or archive `transcript.jsonl` + workspace artifacts to durable storage before worker teardown.

### 1.5 Pre-Warmed Worker Pools & Smarter Scheduling
- **Current State**: Lazy worker spawning is implemented (`POST /api/sessions` is instant and worker Pods boot only on Turn 1), but Turn 1 still pays cold Pod scheduling + container startup + `opencode` boot latency (`~2–10s`).
- **Future Work**: Maintain configurable pre-warmed worker pools per preset for sub-second first-turn assignment while keeping idle compute bounded.

---

## 2. Control-Plane Scalability & Runners (`dione-orchestrator`)

### 2.1 Persistent Store Backend for Multi-Replica HA
- **Current State**: `internal/store` implements `MemoryStore` only (`store.Store` interfaces are cleanly abstracted, but no Postgres, SQLite, or Redis adapter ships yet). Consequently, `deploy/k8s/deployment.yaml` is pinned to `replicas: 1` with `strategy.type: Recreate`, and an orchestrator restart clears active in-memory session mappings (orphaned worker Pods are cleaned up by the Reaper via `ListManagedWorkers`).
- **Future Work**: Implement a durable distributed `store.Store` + cross-replica execution event pub/sub (Postgres + Redis / Kafka) so `dione-provider` can scale horizontally with rolling zero-downtime deployments.

### 2.2 Containerized Local Docker Runner (`DockerRunner`)
- **Current State**: Non-Kubernetes local development offers `mock` (synthetic responses) or `local` (host subprocesses sharing the host OS/filesystem user, isolated by directory and env allowlist). There is no standalone `docker` runner mode between `local` and `kubernetes`.
- **Future Work**: Register a `docker` runner in `internal/runner/Registry` that spawns per-session containers on a local Docker / OrbStack / Podman socket without requiring Minikube or Kind.

### 2.3 Additional Client Gateways & Usage Telemetry
- **Current State**: Only the OpenAI Chat Completions gateway (`/openai/v1/*`) is mounted, and token `usage` updates normalized by `dione-worker` are written to `transcript.jsonl` rather than returned in `/callback` or OpenAI `usage` fields.
- **Future Work**: Add native Anthropic Messages (`/v1/messages`) and native ACP gateways over `orchestrator.Service`, and propagate token/cost usage metrics end-to-end.

---

## 3. Worker Runtime & ACP Capabilities (`dione-worker`)

### 3.1 Interactive Permission Forwarding (`capabilities.permissions`)
- **Current State**: `SessionContext.capabilities.permissions` is parsed from `/context`, and `internal/core/variable` defines `InMemoryStore` / `InMemorySecretStore`, but neither is wired into runtime execution yet. `acp/session.go` unconditionally auto-approves reverse `session/request_permission` calls (`allow_once` preferred over `allow_always`).
- **Future Work**: When `capabilities.permissions == true`, forward permission requests to the orchestrator so human-in-the-loop clients or policy engines can approve/deny sensitive tool invocations interactively, and wire or remove the unused `internal/core/variable` store.

### 3.2 Extended ACP Client Capabilities (`fs/*`, `terminal/*`, `session/load`)
- **Current State**: During ACP `initialize`, `dione` advertises `clientCapabilities: { terminal: false }` and omits `fs`; reverse RPCs other than `session/request_permission` return JSON-RPC `-32601` (`Method not found`).
- **Future Work**: Support ACP `session/load` for native session resumption and evaluate sandboxed `terminal/*` / `fs/*` delegation where required by non-autonomous ACP agents.

### 3.3 `mcpServerId` Attribution on `TOOL_CALLED` Events
- **Current State**: `MCPConfig.mcpServerId` is received in `GET /v1/dione/session/{sessionId}/context`, but `model.MCPServer` and ACP `tool_call` notifications do not map tool invocations back to `mcpServerId`, so `POST /event` payloads for `TOOL_CALLED` currently emit `"mcpServerId": null`.
- **Future Work**: Track MCP server name/ID mappings across `bootstrap` and `eventreporter` so `TOOL_CALLED` events populate `mcpServerId` when a tool originates from a configured MCP server.

---

## 4. Packaging, Ecosystem & Documentation Hygiene

### 4.1 Official `agents/pi/Dockerfile` in `dione-worker`
- **Current State**: `dione-orchestrator/scripts/agents/pi.sh` supports `DIONE_AGENT=pi` and references `PI_DOCKERFILE_RELPATH="agents/pi/Dockerfile"`, whereas `dione-worker/agents/` currently ships only `agents/opencode/Dockerfile`.
- **Future Work**: Add and CI-verify `agents/pi/Dockerfile` in `dione-worker`.

### 4.2 Legacy Protocol v1 Drift in Auxiliary Docs & Debugger
- **Current State**:
  - `dione-worker/agents/opencode/README.md` and parts of `dione-worker/test/integration/opencode/README.md` still reference retired Protocol v1 environment variables (`DIONE_BASE_URL`, `DIONE_AGENT_ID`, `DIONE_AGENT_CMD`, `DIONE_SIDECAR_PORT=5678`) even though the Dockerfiles and `run.sh` use Protocol v2 (`DIONE_ORCHESTRATOR_URL`, `DIONE_WORKER_ID`, `DIONE_AGENT_RUNTIME_CMD`, port `8080`).
  - `dione-orchestrator/README.md` and `scripts/doctor.sh` note `Go 1.25+` while `go.mod` and `Dockerfile` target `Go 1.27`.
  - Standalone `dione-debugger` ("Dione Playground") still targets the legacy v1 `Betelgeuse` API surface (`5678`, `/v1/health`) rather than Dione Protocol v2 (`dione-provider` `/admin/sessions` + `/openai/v1/*`).
- **Future Work**: Update remaining READMEs in `dione-worker`, align Go version prerequisites, and migrate `dione-debugger` to Dione Protocol v2.

### 4.3 Automated Submodule Sync in Super-Repository
- **Current State**: Updating `dione-orchestrator` or `dione-worker` requires running `git submodule update --remote --merge` in `mesonlabsio/dione` to advance pinned commit SHAs.
- **Future Work**: Add a scheduled or `repository_dispatch` GitHub Actions workflow to automatically bump submodule pointers on `main` when `develop` advances in either child repository.
