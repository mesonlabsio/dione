---
title: Plugins
nav_order: 5
---

# Plugins & Extensibility
{: .no_toc }

Client plugins (`dione-plugin.ts`), custom client integration, local setup agent adapters (`opencode.sh`, `pi.sh`), custom worker images, and Go extension interfaces across `dione-orchestrator` and `dione-worker`.
{: .fs-6 .fw-300 }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. OpenCode Client Plugin (`dione-plugin.ts`)

Located at `dione-orchestrator/plugins/opencode/dione-plugin.ts`, this plugin connects the local OpenCode CLI/TUI to `dione-provider` while leaving all non-Dione providers and local agents untouched.

### Lifecycle Hooks

| OpenCode Hook | Plugin Behavior |
| --- | --- |
| `config` | Reads `provider.dione.options.baseURL` and `apiKey` (resolving `{env:VAR}` placeholders) and normalizes the root control URL by stripping `/openai/v1`. |
| `"chat.headers"` | Fires only when `input.model.providerID === "dione"`. Skips internal background agents (`title`, `summary`, `compaction`). Lazily calls `POST /api/sessions` (deduplicating concurrent in-flight calls per `sessionID`), atomically writes `clientSessionID -> dioneSessionID` to disk (`0600` temp file + rename), and sets `X-Dione-Session-Id`. |
| `event` (`session.deleted`) | Removes the mapping from `~/.config/opencode/dione-sessions.json` (or `DIONE_SESSION_MAP_PATH`) and sends a best-effort `DELETE /admin/sessions/{dioneSessionID}` to drain and delete the remote worker. |

### Global OpenCode Configuration (`~/.config/opencode/opencode.jsonc`)

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "small_model": "anthropic/claude-haiku-4-5",
  "plugin": [
    "file:///abs/path/to/dione/dione-orchestrator/plugins/opencode/dione-plugin.ts"
  ],
  "provider": {
    "dione": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Dione K8s",
      "options": {
        "baseURL": "http://127.0.0.1:18080/openai/v1",
        "apiKey": "{env:DIONE_PROVIDER_CRED}"
      },
      "models": {
        "dione-opencode-small": {
          "name": "Dione OpenCode (Small)",
          "reasoning": true
        }
      }
    }
  },
  "agent": {
    "dione": {
      "description": "Remote Dione worker",
      "mode": "primary",
      "model": "dione/dione-opencode-small",
      "permission": {
        "*": "deny"
      }
    }
  }
}
```

### Configuration & Authoring Notes

- **Disable Local Client Tools**: Always set `"permission": { "*": "deny" }` on the client-side `dione` agent so OpenCode delegates tool execution to the remote Dione Worker rather than running tools locally.
- **Session Map Location**: Override `~/.config/opencode/dione-sessions.json` with `DIONE_SESSION_MAP_PATH=/custom/path.json` when running multiple isolated OpenCode profiles.
- **Export Rules for OpenCode Plugins**: OpenCode's plugin loader invokes every runtime export where `typeof exp === "function"`. Keep helper classes (`FileSessionMappingStore`, `DioneControlClient`) non-exported at runtime and export only `export default dionePlugin` (plus TypeScript `interface` types, which erase at compile time).

---

## 2. Building Custom Client Plugins

Any IDE extension, web chat UI, Slack bot, or CLI tool can integrate with Dione by implementing a 3-step lifecycle around any OpenAI-compatible client:

```mermaid
sequenceDiagram
    participant UI as Custom Client / Plugin
    participant DO as dione-provider

    UI->>DO: 1. POST /api/sessions {"preset": "dione-opencode-small"}
    DO-->>UI: 201 Created {"sessionId": "dione-sess-..."}

    loop Each user turn in conversation
        UI->>DO: 2. POST /openai/v1/chat/completions<br/>Header: X-Dione-Session-Id: dione-sess-...
        DO-->>UI: SSE chunks (reasoning_content + content)
    end

    UI->>DO: 3. DELETE /admin/sessions/dione-sess-...
    DO-->>UI: 200 OK {"deleted": true}
```

1. **Allocate Session**: Call `POST /api/sessions` when a user opens a thread (or generate a deterministic URL-safe ID such as `slack-thread-1735689600` and pass it directly via `X-Dione-Session-Id`).
2. **Forward Turn**: Send `POST /openai/v1/chat/completions` with `X-Dione-Session-Id` and disable client-side tool execution. Render `delta.reasoning_content` as collapsible reasoning/tool steps and `delta.content` as the assistant message.
3. **Teardown**: Call `DELETE /admin/sessions/{sessionId}` when the thread closes (relying on `workerConfig.idleTTL` as a fallback safety net).

---

## 3. Adding New ACP Agent Images & Setup Adapters

Dione's worker binary (`dione`) is completely agent-agnostic—any CLI agent that speaks **ACP v1 over stdio** can run inside a Dione Worker without changing a single line of Go code.

### Step 1: Create an Agent Image (`dione-worker/agents/<name>/Dockerfile`)

Package `/usr/local/bin/dione` alongside your agent CLI and set `ENV DIONE_AGENT_RUNTIME_CMD`:

```dockerfile
FROM golang:1.26 AS bridge
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /out/dione ./cmd/dione

FROM node:22.17.1-bookworm-slim
COPY --from=bridge /out/dione /usr/local/bin/dione
RUN npm install -g <your-acp-agent-cli>

USER node
WORKDIR /ws/dione
ENV DIONE_AGENT_RUNTIME_CMD="<your-agent> acp"
EXPOSE 8080
ENTRYPOINT ["/usr/local/bin/dione"]
```

### Step 2: Add a Local Setup Script Adapter (`dione-orchestrator/scripts/agents/<name>.sh`)

`scripts/up.sh` and `scripts/doctor.sh` load modular bash adapters (`opencode.sh` and `pi.sh` ship out of the box, or point `DIONE_AGENT_ADAPTER_FILE` to an external script). Implement these 13 functions:

```bash
agent_id()                        # Short ID, e.g. "pi"
agent_display_name()              # Human-readable label for logs
agent_default_preset()            # Default preset name, e.g. "dione-pi-small"
agent_default_image()             # Default registry image when not building locally
agent_local_image()               # Local Docker tag built from DIONE_REPO_PATH
agent_dockerfile_relpath()        # Path under dione-worker, e.g. "agents/pi/Dockerfile"
agent_runtime_cmd()               # Command for runtimeCmd, e.g. "pi acp"
agent_doctor_check()              # Verify required local binaries/auth; return 0 or 1
agent_ensure_auth()               # Validate env vars or prompt silently with `read -r -s`
agent_stage_secrets <staging_dir> # Stage secrets via stage_secret_value / stage_secret_file
agent_prepare_cmd()               # Optional shell setup run inside worker before runtimeCmd
agent_render_preset_env_yaml <sp> # Print indented `${VAR:-}` mappings under preset `env:`
agent_export_local_env()          # Export credentials in-process when DIONE_RUNNER_MODE=local
```

{: .important }
Single-quote container runtime variables like `'$HOME'` inside `agent_prepare_cmd()` (and escape `$${VAR}` in YAML templates) so they expand inside the worker container rather than on the host running `up.sh`.

---

## 4. Orchestrator Go Extension Seams (`dione-orchestrator`)

`dione-orchestrator` exposes clean Go interfaces for embedding or extending the control plane:

| Extension Point | Package & Interface | Purpose |
| --- | --- | --- |
| **Wire Contracts** | `pkg/protocol` | Public, zero-internal-dependency Go structs, state enums, and error codes (`4001`–`5002`) for external runners, SDKs, or custom workers. |
| **Infrastructure Runners** | `internal/runner` (`Runner`, `Provider`, `Registry`, `Closer`, `ManagedWorkerLister`) | Add container backends (such as Docker Engine, AWS ECS, Fly Machines, or Firecracker VMs) and register them via `registry.Register("ecs", provider)`. |
| **Persistent State Stores** | `internal/store` (`SessionStore`, `WorkerStore`, `ExecutionStore`, `Store`) | Replace `MemoryStore` with Postgres, Redis, or etcd for multi-replica HA orchestration. |
| **Client Gateways** | `internal/orchestrator` (`Service`) | Mount additional client protocols (Anthropic `/v1/messages`, native ACP WebSocket, gRPC) alongside `internal/gateway/openai` without duplicating session/runner logic. |
| **Authentication** | `internal/auth` (`Authenticator`, `Principal`, `ErrorResponder`) | Plug in OIDC/JWT, API key tables, or mTLS verification in place of `StaticCredentialsAuthenticator`. |
| **Worker Transport** | `internal/workerclient` (`Dialer`, `Client`) | Customize how the orchestrator dials workers (e.g., mTLS, Unix domain sockets, or service-mesh routing). |

---

## 5. Worker Go Protocol Plugins (`dione-worker`)

To support an agent runtime that uses a local protocol other than ACP (`DIONE_AGENT_RUNTIME_PROTOCOL`):

1. Create `internal/protocol/<name>/` in `dione-worker`.
2. Implement `core/protocol.Protocol` (`Name() string`, `Start(ctx, LaunchSpec) (Session, error)`) and `core/protocol.Session` (`Prompt(ctx, PromptRequest, event.Listener) (PromptResult, error)`, `Cancel(ctx) error`, `Alive() bool`, `Close() error`).
3. Normalize runtime-specific streaming updates into `core/model.SessionEvent` structs so `store.FileStore` (`transcript.jsonl`), `replyAggregator`, and `eventreporter.Reporter` work automatically without modifying `internal/core/`.
4. Register the adapter in `cmd/dione/main.go` via `protocol.Registry.Register(...)`.
