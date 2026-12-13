---
title: Dione Protocol
nav_exclude: true
permalink: /
---

# Dione Protocol
{: .fs-9 }

Standardized control-plane and execution-plane protocol between **Dione Orchestrator** (`dione-provider`) and ephemeral **Dione Workers** (`dione`).
{: .fs-6 .fw-300 }

[Get Started](setup-guide.md){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[Protocol Contracts](architecture/contracts.md){: .btn .fs-5 .mb-4 .mb-md-0 }

---

## Overview

**Dione** separates **stateful session orchestration** from **isolated, ephemeral agent execution**. Rather than running untrusted shell commands, file edits, and MCP tools inside an API gateway or developer laptop, Dione isolates every active session inside a dedicated worker sandbox:

- **Strict 1:1:1 Invariant**: One **Dione Worker** process serves **one Session** and owns **one Agent Runtime** subprocess (for example, `opencode acp` or `pi acp`).
- **Protocol-Driven Lifecycle**: Workers boot from declarative `DIONE_*` environment variables, pull session context (MCP servers, variables, skills, capabilities), run an optional prepare hook, complete an ACP handshake, emit heartbeats and intermediate progress events, and deliver idempotent terminal callbacks.
- **Drop-In Client Compatibility**: Clients talk to `dione-provider` over an OpenAI-compatible `/openai/v1/chat/completions` gateway (with optional client plugins for automatic session binding), while tools execute exclusively inside the remote worker.

```mermaid
flowchart LR
    Client["Client / TUI / SDK<br/>(OpenCode, OpenAI SDK, curl)"]
    DO["Dione Orchestrator<br/>(dione-provider)"]
    Infra["Runner Backend<br/>(Kubernetes / Local / Mock)"]
    DW["Dione Worker<br/>(dione bridge)"]
    AR["Agent Runtime<br/>(opencode acp / pi acp)"]
    Ext["LLM Providers &<br/>MCP Servers"]

    Client <-->|"/openai/v1/*, /api/sessions,<br/>/admin/sessions"| DO
    DO -->|"Spawn / Delete / Logs"| Infra
    Infra -.->|"Boots w/ DIONE_* env"| DW
    DO <-->|"Dione Protocol v2 (REST)<br/>/v1/execution <-> /v1/dione/*"| DW
    DW <-->|"ACP (JSON-RPC 2.0 / stdio)"| AR
    AR <-->|"Inference & Tool Calls"| Ext
```

---

## Repository Structure

This super-repository (`mesonlabsio/dione`) tracks the two core components of the Dione stack as Git submodules:

| Submodule | Go Module & Binary | Responsibility |
| --- | --- | --- |
| `dione-orchestrator/` | `github.com/mesonlabsio/dione-provider` (`dione-provider`) | Stateful control plane, OpenAI-compatible gateway, session/worker/execution stores, runner backends (`kubernetes`, `local`, `mock`), heartbeat reaper, K8s manifests, local setup scripts, and client plugins. |
| `dione-worker/` | `github.com/mesonlabsio/dione` (`dione`) | Per-session worker bridge, workspace & prepare-hook bootstrapper, protocol-neutral runtime state machine, ACP JSON-RPC 2.0 stdio adapter, local JSONL transcript store, and deployable agent Dockerfiles (`agents/opencode/`). |

---

## Documentation Sections

| Section | What You Will Find |
| --- | --- |
| **[Terminology](terminology.md)** | Canonical definitions from the Dione Protocol specification and codebase: Agents, Presets, Workers, Orchestrator, Runners, Sessions, Executions, Session Context, ACP, Tokens, Events, Callbacks, and Transcripts. |
| **[Architecture](architecture/index.md)** | System design, lifecycle state machines, sequence diagrams, failure recovery, full **[Protocol Contracts](architecture/contracts.md)**, **[Orchestrator Internals](architecture/orchestrator.md)**, and **[Worker & ACP Internals](architecture/worker.md)**. |
| **[User Guide](user-guide.md)** | Day-to-day usage via OpenCode, `curl`, and OpenAI SDKs; multi-turn session headers; SSE streaming reasoning/tool events; configuring MCPs, skills, and variables; and inspecting logs and active workers. |
| **[Setup Guide](setup-guide.md)** | End-to-end setup for Mock mode, Local subprocess mode, Minikube/Kind (`scripts/up.sh`), Docker image builds, production Kubernetes manifests (`deploy/k8s/`), and complete configuration references. |
| **[Plugins](plugins.md)** | OpenCode client plugin (`dione-plugin.ts`), custom client integration flow, shell agent adapters (`opencode.sh`, `pi.sh`), custom worker Dockerfiles, and Go extension interfaces (`Runner`, `Store`, `Protocol`, `Authenticator`, Gateways). |
| **[Issues](issues.md)** | Future work, planned protocol v2 enhancements (Kafka transport, message history hydration, attachments, persistent workspaces), scalability roadmap, and known codebase limitations. |
