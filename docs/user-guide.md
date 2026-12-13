---
title: User Guide
nav_order: 3
---

# User Guide
{: .no_toc }

Practical guide to running multi-turn sessions, streaming reasoning & tool events, configuring MCPs and skills, and operating live Dione sessions.
{: .fs-6 .fw-300 }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Choosing How You Connect

Clients interact with `dione-provider` through two complementary surfaces:

1. **Interactive OpenCode TUI (`opencode --agent dione`)**: Uses the Dione OpenCode plugin to automatically create, reuse, and clean up remote Dione sessions as you open and delete conversations in your terminal.
2. **Direct HTTP / OpenAI SDKs (`/openai/v1/*` + `/api/sessions`)**: Any OpenAI-compatible SDK (Python, TypeScript, Go, Vercel AI SDK) or `curl` script can point its `baseURL` at `http://<host>:<port>/openai/v1`.

### Authentication Formats

All client endpoints (except `GET /healthz`) accept static credentials in either format:

- **HTTP Basic**: `Authorization: Basic <base64(username:password)>` (e.g., `curl -u dione:devpass ...`)
- **OpenAI SDK Bearer**: `Authorization: Bearer <username>:<password>` (allows passing `"dione:devpass"` directly as `apiKey` in OpenAI client libraries)

---

## Using Dione with OpenCode

Once your local or cluster stack is running (see [Setup Guide](setup-guide.md)):

```bash
export DIONE_PROVIDER_CRED="dione:devpass"
opencode --agent dione
```

Or inside an existing OpenCode session, press **`Tab`** to switch to the `dione` primary agent.

### What Happens Behind the Scenes

1. **First Prompt**: `dione-plugin.ts` intercepts `"chat.headers"`, calls `POST /api/sessions` for your selected model preset (e.g., `dione-opencode-small`), saves the `openCodeSessionID -> dioneSessionID` mapping in `~/.config/opencode/dione-sessions.json` (`0600`), and injects `X-Dione-Session-Id`.
2. **Cold Boot Keepalives**: While `dione-provider` boots the worker Pod or process, the SSE stream emits `: booting worker...` comments every `5s` so the TUI connection stays open.
3. **Remote Tool Execution**: Because the client `dione` agent sets `"permission": { "*": "deny" }`, OpenCode never runs tools on your laptop—every bash command, file edit, and MCP tool runs inside the remote Dione Worker workspace (`DIONE_WS`) and streams back in real time as reasoning/tool updates.
4. **Session Deletion**: Deleting the session in OpenCode triggers `DELETE /admin/sessions/{sessionId}`, gracefully draining and removing the remote worker.

{: .important }
Set `"small_model"` in your local OpenCode config to a fast non-Dione model (for example, `"anthropic/claude-haiku-4-5"`). Although `dione-plugin.ts` automatically skips session binding for internal background agents (`title`, `summary`, `compaction`), routing `small_model` directly avoids spinning up ephemeral stateless workers just to generate chat titles.

---

## Using the OpenAI-Compatible HTTP API

### 1. Discover Available Presets (Models)

Every preset configured under `presets:` in `config.yaml` is exposed as an OpenAI model ID:

```bash
curl -sS -u "dione:devpass" \
  http://127.0.0.1:18080/openai/v1/models | jq .
```

```json
{
  "object": "list",
  "data": [
    {
      "id": "dione-opencode-small",
      "object": "model",
      "created": 1735689600,
      "owned_by": "dione"
    }
  ]
}
```

---

### 2. Create & Bind a Multi-Turn Session

You have three ways to manage session state on `POST /openai/v1/chat/completions`:

| Pattern | `X-Dione-Session-Id` Header | Behavior |
| --- | --- | --- |
| **Explicit Session (Recommended)** | Returned by `POST /api/sessions` | Validates the preset upfront (`201 Created`); worker boots lazily on Turn 1 and stays warm across turns until deleted or `idleTTL` expires. |
| **Client-Chosen Session ID** | Any path-safe string (`1..128` chars: `[A-Za-z0-9._-]`) | Auto-creates the session on Turn 1 if it does not exist yet and reuses the same worker on subsequent turns with the same header. |
| **One-Shot / Ephemeral Turn** | *(Omitted)* | Allocates a fresh `dione-sess-<24hex>` session per request. Note: the worker remains alive until `idleTTL` unless deleted via `/admin/sessions`. |

**Explicit multi-turn workflow with `curl`:**

```bash
# 1. Allocate a session (does not spawn a Pod yet)
SESSION_ID=$(curl -sS -u "dione:devpass" \
  -X POST http://127.0.0.1:18080/api/sessions \
  -H "Content-Type: application/json" \
  -d '{"preset": "dione-opencode-small"}' | jq -r '.sessionId')

# 2. Turn 1 (spawns worker, executes inside DIONE_WS)
curl -N -sS -u "dione:devpass" \
  -X POST http://127.0.0.1:18080/openai/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "X-Dione-Session-Id: ${SESSION_ID}" \
  -d '{
    "model": "dione-opencode-small",
    "stream": true,
    "messages": [
      {"role": "user", "content": "Create hello.txt containing Hello Dione and verify it exists."}
    ]
  }'

# 3. Turn 2 (reuses the same warm worker and workspace)
curl -sS -u "dione:devpass" \
  -X POST http://127.0.0.1:18080/openai/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "X-Dione-Session-Id: ${SESSION_ID}" \
  -d '{
    "model": "dione-opencode-small",
    "stream": false,
    "messages": [
      {"role": "user", "content": "Read hello.txt and tell me its byte length."}
    ]
  }' | jq .
```

{: .note }
`dione-provider` extracts the **latest `role: "user"` message** from `messages[]` (supporting either a plain string `"content"` or a text content-part array `[{"type": "text", "text": "..."}]`) and dispatches it to the warm stateful Agent Runtime subprocess.

---

### 3. Understanding Streaming (`stream: true`) vs. JSON (`stream: false`)

#### SSE Stream Format (`stream: true`)

```text
data: {"id":"chatcmpl-...","object":"chat.completion.chunk","created":1735689600,"model":"dione-opencode-small","choices":[{"index":0,"delta":{"role":"assistant"}}]}

: booting worker...

data: {"id":"chatcmpl-...","object":"chat.completion.chunk","created":1735689603,"model":"dione-opencode-small","choices":[{"index":0,"delta":{"reasoning_content":"Creating hello.txt in the workspace.\n"}}]}

data: {"id":"chatcmpl-...","object":"chat.completion.chunk","created":1735689604,"model":"dione-opencode-small","choices":[{"index":0,"delta":{"reasoning_content":"[tool: write]\n"}}]}

data: {"id":"chatcmpl-...","object":"chat.completion.chunk","created":1735689605,"model":"dione-opencode-small","choices":[{"index":0,"delta":{"content":"Created `hello.txt` (12 bytes) and verified it on disk."}}]}

data: {"id":"chatcmpl-...","object":"chat.completion.chunk","created":1735689605,"model":"dione-opencode-small","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

#### Non-Streaming JSON Format (`stream: false`)

Intermediate `THOUGHT` blocks and `[tool: <name>]` notifications are joined with `\n` under `choices[0].message.reasoning_content`, while the final answer is returned in `choices[0].message.content`:

```json
{
  "id": "chatcmpl-dione-sess-...",
  "object": "chat.completion",
  "created": 1735689605,
  "model": "dione-opencode-small",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "hello.txt is 12 bytes long.",
        "reasoning_content": "Reading hello.txt to check its size.\n[tool: read]"
      },
      "finish_reason": "stop"
    }
  ]
}
```

---

### 4. Using Official OpenAI SDKs

**TypeScript / Node.js (`openai`):**

```ts
import OpenAI from "openai"

const client = new OpenAI({
  baseURL: "http://127.0.0.1:18080/openai/v1",
  apiKey: "dione:devpass", // Bearer <username>:<password>
})

const completion = await client.chat.completions.create(
  {
    model: "dione-opencode-small",
    messages: [{ role: "user", content: "Inspect the workspace directory." }],
  },
  {
    headers: { "X-Dione-Session-Id": "my-feature-branch-session" },
  },
)

console.log(completion.choices[0]?.message.content)
```

---

## Configuring MCPs, Variables, Capabilities & Skills

Preset authors customize what gets injected into every worker session via `presets.<name>.sessionContext` and `prepareCmd` in `dione-provider`'s `config.yaml`:

```yaml
presets:
  dione-opencode-eng:
    description: "OpenCode ACP worker with GitHub MCP & repo prepare hook"
    image: "ghcr.io/mesonlabsio/dione-opencode:latest"
    runtimeCmd: "opencode acp"
    prepareCmd: >
      sh -c 'mkdir -p "$HOME/.config/opencode" &&
      printf "%s" "$OPENCODE_CONFIG_CONTENT" > "$HOME/.config/opencode/opencode.json"'
    env:
      ANTHROPIC_API_KEY: "${ANTHROPIC_API_KEY}"
      OPENCODE_CONFIG_CONTENT: '{"model":"anthropic/claude-sonnet-4-5","permission":{"*":"allow","question":"deny"}}'
    sessionContext:
      capabilities:
        permissions: false
        canHandleThoughtNotifications: true
        canHandleToolCallNotifications: true
      variables:
        - name: "GIT_AUTHOR_NAME"
          value: "Dione Agent"
      mcps:
        - mcpServerId: "mcp_fs"
          name: "filesystem"
          transport: "STDIO"
          command: "npx"
          args: ["-y", "@modelcontextprotocol/server-filesystem", "/ws/dione"]
          env: {}
        - mcpServerId: "mcp_docs"
          name: "internal-docs"
          transport: "HTTP"
          url: "https://mcp.internal.example/mcp"
          headers:
            Authorization: "Bearer ${MCP_DOCS_TOKEN}"
      skills:
        - skillId: "skill_style"
          name: "repo-conventions"
          type: "IN_PLACE"
          format: "MD"
          data: "# Conventions\nAlways run unit tests before finishing."
```

### Accessing Skills & Custom Context Inside `prepareCmd`

Before `prepareCmd` runs, `dione` writes the entire `sessionContext` payload to `{DIONE_WS}/.dione/context.json` (`0600`) and sets `DIONE_CONTEXT_FILE`. A prepare script can materialize `IN_PLACE` or `URL` skills directly into `.agents/skills/` or `.opencode/` before `opencode acp` launches.

---

## Inspecting Logs & Managing Live Sessions

### List Active Sessions & Worker Liveness

```bash
curl -sS -u "dione:devpass" \
  http://127.0.0.1:18080/admin/sessions | jq .
```

```json
{
  "sessions": [
    {
      "sessionId": "dione-sess-7e4a...",
      "preset": "dione-opencode-small",
      "turnCount": 2,
      "createdAt": "2026-12-13T10:00:00Z",
      "workerId": "dione-worker-91bc...",
      "workerState": "IDLE",
      "lastHeartbeatAt": "2026-12-13T10:02:10Z",
      "heartbeatAgeMs": 3120,
      "healthy": true
    }
  ]
}
```

- `turnCount: -1` indicates a turn is actively holding the session lock.
- `healthy: false` indicates the worker has missed more than 3 heartbeat intervals and is eligible for eviction.

### Fetch Worker Container / Process Logs

```bash
curl -sS -u "dione:devpass" \
  "http://127.0.0.1:18080/admin/sessions/${SESSION_ID}/logs"
```

### Delete a Session & Terminate Its Worker

```bash
curl -sS -u "dione:devpass" \
  -X DELETE "http://127.0.0.1:18080/admin/sessions/${SESSION_ID}"
```

If you do not explicitly delete an idle session, the worker self-terminates once `workerConfig.idleTTL` (default `15m`) elapses. Sending another message with the same `X-Dione-Session-Id` later will transparently boot a fresh worker for that session.
