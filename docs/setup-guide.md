---
title: Setup Guide
nav_order: 4
---

# Setup Guide
{: .no_toc }

Step-by-step installation, local development modes (`mock`, `local`, `kubernetes`), container builds, production Kubernetes deployment, and configuration reference.
{: .fs-6 .fw-300 }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Clone the Super-Repository

Clone `mesonlabsio/dione` with both submodules (`dione-orchestrator` and `dione-worker`):

```bash
git clone --recurse-submodules git@github.com:mesonlabsio/dione.git
cd dione
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

To pull the latest `develop` commits for both submodules later:

```bash
git submodule update --remote --merge
```

---

## 2. Prerequisites by Mode

| Requirement | `mock` Mode | `local` Mode | `kubernetes` Mode (Dev) | `kubernetes` Mode (Prod) |
| --- | --- | --- | --- | --- |
| **Go** (`1.26+` worker / `1.27` orchestrator) | Yes | Yes | Yes (for local scripts) | Build-time only |
| **`curl`** | Optional | Yes | Yes | Optional |
| **Agent CLI** (`opencode` or `pi`) | No | Yes (on host `PATH`) | Baked into image | Baked into image |
| **Docker** | No | No | Yes | Build/Registry |
| **`kubectl` + `minikube` or `kind`** | No | No | Yes | Cluster access |

---

## 3. Quickstart A: Zero-Dependency Mock Mode

Test client integrations, plugins, and session lifecycle in seconds without Docker, Kubernetes, or LLM API keys:

```bash
cd dione-orchestrator
DIONE_PROVIDER_PASSWORD=devpass go run ./cmd/dione-provider --config config.example.yaml
```

Verify in another terminal:

```bash
curl -sS http://127.0.0.1:8080/healthz
curl -sS -u "dione:devpass" http://127.0.0.1:8080/openai/v1/models
```

---

## 4. Quickstart B: Local Subprocess Mode (`runner.mode: local`)

Runs real `dione` worker bridges and real `opencode acp` subprocesses in isolated local directories (`$TMPDIR/dione-provider-ws/<sessionId>`) without containers:

```bash
# 1. Build the dione worker binary
cd dione-worker
go build -o ../dione-orchestrator/bin/dione ./cmd/dione

# 2. Configure and start via the orchestration scripts in local mode
cd ../dione-orchestrator
cp scripts/.env.example .env
```

Set in `dione-orchestrator/.env`:

```bash
DIONE_RUNNER_MODE="local"
DIONE_REPO_PATH="../dione-worker"
DIONE_AGENT="opencode"
OPENCODE_AUTH_MODE="api_key"
ANTHROPIC_API_KEY="sk-ant-..."
```

Then run:

```bash
./scripts/doctor.sh
./scripts/up.sh
./scripts/smoke-test.sh
./scripts/configure-client.sh --run
```

---

## 5. Quickstart C: Automated Local Kubernetes (`minikube` / `kind`)

`dione-orchestrator/scripts/` automates cluster bring-up, worker image builds, secret staging, manifest deployment, and port-forwarding (`127.0.0.1:18080 -> svc/dione-provider:8080`):

```bash
cd dione-orchestrator
cp scripts/.env.example .env
```

Configure `.env` to build directly from the sibling `../dione-worker` submodule:

```bash
DIONE_RUNNER_MODE="kubernetes"
DIONE_REPO_PATH="../dione-worker"
DIONE_WORKER_BUILD="auto"
K8S_PROVIDER="auto"                # auto | minikube | kind | existing
DIONE_AGENT="opencode"             # opencode | pi

# Option 1: Provider API Key
OPENCODE_AUTH_MODE="api_key"
OPENCODE_MODEL="anthropic/claude-sonnet-4-5"
ANTHROPIC_API_KEY="sk-ant-..."

# Option 2: Existing local OpenCode OAuth/Copilot auth.json
# OPENCODE_AUTH_MODE="auth_file"
# OPENCODE_AUTH_FILE="$HOME/.local/share/opencode/auth.json"
```

Bring up and verify the full stack:

```bash
./scripts/doctor.sh                # Validate CLI tools, K8s context, and credentials
./scripts/up.sh                    # Build images, load into cluster, deploy & port-forward
./scripts/smoke-test.sh            # End-to-end session + SSE turn + worker log check
./scripts/status.sh                # Inspect /healthz, /admin/sessions, and worker Pods
./scripts/configure-client.sh --run # Launch OpenCode bound to your local cluster
```

Tear down when done:

```bash
./scripts/down.sh                  # Drain sessions, stop port-forward, delete K8s namespaces
./scripts/down.sh --stop-cluster   # Also stop the minikube/kind cluster
```

{: .warning }
**Cloud Cluster Guardrail**: `scripts/doctor.sh` and `scripts/up.sh` automatically reject `kubectl` contexts matching `eks`, `gke`, `aks`, or `prod` unless `ALLOW_REMOTE_K8S="true"` is explicitly exported. Secrets are staged through `0600` temporary files (`kubectl create secret --from-file`) so API keys never appear in process arguments or tracked YAML files.

---

## 6. Building Container Images

### Orchestrator Image (`dione-provider`)

Builds a static Go binary onto `gcr.io/distroless/static-debian12:nonroot` (`UID 65532`):

```bash
cd dione-orchestrator
docker build -t ghcr.io/mesonlabsio/dione-provider:latest .
```

### Worker Images (`dione-worker`)

`dione-worker` separates the minimal Go bridge image from deployable agent images:

```bash
cd dione-worker

# 1. Bridge-only image (distroless, /usr/local/bin/dione)
docker build -t ghcr.io/mesonlabsio/dione:latest .

# 2. Deployable OpenCode ACP worker image (node:22.17.1-bookworm-slim + dione + opencode-ai)
# MUST be built with dione-worker repo root as build context:
docker build -f agents/opencode/Dockerfile \
  --build-arg OPENCODE_VERSION=1.18.30 \
  -t ghcr.io/mesonlabsio/dione-opencode:latest .
```

{: .note }
`agents/opencode/Dockerfile` pre-installs `@opencode-ai/plugin` inside `/home/node/.config/opencode` at image build time so worker Pods avoid runtime `npm`/`bun` package installation latency and memory spikes at cold boot.

---

## 7. Production Kubernetes Deployment

Manifests live in `dione-orchestrator/deploy/k8s/` and enforce namespace and RBAC separation between the control plane (`dione` namespace) and untrusted worker Pods (`dione-workers` namespace):

```bash
cd dione-orchestrator

# 1. Create dione and dione-workers namespaces
kubectl apply -f deploy/k8s/namespace.yaml

# 2. Apply least-privilege RBAC:
#    - ServiceAccount dione-provider (in dione) granted Role dione-worker-manager
#      (pods + pods/log ONLY inside dione-workers)
#    - ServiceAccount dione-worker (in dione-workers, automountServiceAccountToken: false)
kubectl apply -f deploy/k8s/rbac.yaml

# 3. Create secrets from template (never commit real secret.yaml)
cp deploy/k8s/secret.example.yaml secret.yaml
# Edit secret.yaml with strong DIONE_PROVIDER_PASSWORD and LLM API keys
kubectl apply -f secret.yaml

# 4. Apply ConfigMap and hardened Deployment + ClusterIP Service
kubectl apply -f deploy/k8s/configmap.yaml
kubectl apply -f deploy/k8s/deployment.yaml
```

### Production Security & Topology Notes

- **Single-Replica `Recreate` Strategy**: `deploy/k8s/deployment.yaml` sets `replicas: 1` and `strategy.type: Recreate` because session state currently lives in `MemoryStore`.
- **Pod Hardening**: `dione-provider` runs as `65532:65532`, `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, and `RuntimeDefault` seccomp.
- **Worker Memory Sizing**: OpenCode's Bun runtime requires at least `1.5Gi–2Gi` memory limits (`limits.memory: "2Gi"` in `configmap.yaml`) to prevent OOMKills during large tool outputs.

---

## 8. Configuration Reference

### Orchestrator `config.yaml` (`dione-provider --config <path>`)

`dione-provider` parses YAML strictly (`KnownFields(true)`) and performs AST-level variable interpolation on string values **after** YAML parsing so secret characters cannot inject YAML structure:

- `${VAR}` — Expands to `os.Getenv("VAR")` (empty string if unset).
- `${VAR:-fallback}` — Expands to `fallback` when `VAR` is unset or empty.
- `$${VAR}` — Escapes to literal `${VAR}` (useful for passing container variables through to `prepareCmd`).
- Bare `$HOME` or `$PATH` — Left untouched so worker container shells can expand them at runtime.

| Key Path | Default | Required | Description |
| --- | --- | --- | --- |
| `server.listenAddr` | `"0.0.0.0:8080"` | No | TCP bind address for all orchestrator HTTP routes. |
| `server.orchestratorURL` | - | Yes (non-`mock`) | Base URL injected into workers as `DIONE_ORCHESTRATOR_URL` (e.g., `http://dione-provider.dione.svc.cluster.local:8080`). |
| `log.level` | `"info"` | No | `debug`, `info`, `warn`, or `error`. |
| `log.format` | `"text"` | No | `text` or `json`. |
| `auth.username` | - | **Yes** | Client HTTP Basic / Bearer username. |
| `auth.password` | - | **Yes** | Client HTTP Basic / Bearer password (typically `"${DIONE_PROVIDER_PASSWORD}"`). |
| `runner.mode` | `"mock"` | No | `mock`, `local`, or `kubernetes`. |
| `runner.local.dioneBinary` | `"dione"` | `local` mode | Path or `PATH` binary name for `dione` worker. |
| `runner.local.workspaceRoot` | `$TMPDIR/dione-provider-ws` | No | Parent directory for `<workspaceRoot>/<sessionId>`. |
| `kubernetes.mode` | `"incluster"` | `kubernetes` | `incluster`, `kubeconfig`, or `manual`. |
| `kubernetes.namespace` | `"dione-workers"` | No | Target namespace for spawned worker Pods. |
| `kubernetes.serviceAccount` | `""` | No | ServiceAccount assigned to worker Pods. |
| `kubernetes.automountServiceAccountToken` | `false` | No | Whether worker Pods mount a Kubernetes API token. |
| `kubernetes.imagePullSecrets` | `[]` | No | Registry pull secret names in `kubernetes.namespace`. |
| `kubernetes.kubeconfigPath` | `~/.kube/config` | `kubeconfig` | Path to kubeconfig file when `kubernetes.mode: kubeconfig`. |
| `kubernetes.endpoint` / `token` / `caCertPath` / `insecureSkipVerify` | - | `manual` | Explicit API server credentials when `kubernetes.mode: manual`. |
| `presets.<name>.image` | - | `kubernetes` | Worker container image. |
| `presets.<name>.imagePullPolicy` | K8s default | No | `IfNotPresent`, `Always`, or `Never`. |
| `presets.<name>.runtimeCmd` | - | `local` | Overrides `DIONE_AGENT_RUNTIME_CMD` (optional in K8s if baked into image). |
| `presets.<name>.prepareCmd` | `""` | No | Sets `DIONE_AGENT_PREPARE_CMD`. |
| `presets.<name>.resources` | `{}` | No | K8s `requests` and `limits` (`cpu`, `memory` quantities). |
| `presets.<name>.workerConfig.heartbeatIntervalMs` | `10000` | No | Sets `DIONE_HEARTBEAT_INTERVAL_MS`. |
| `presets.<name>.workerConfig.defaultTimeout` | `"300s"` | No | Sets `DIONE_DEFAULT_TIMEOUT` (also used as `timeoutInMs`). |
| `presets.<name>.workerConfig.idleTTL` | `"15m"` | No | Sets `DIONE_IDLE_TTL`. |
| `presets.<name>.workerConfig.shutdownDrain` | `"30s"` | No | Sets `DIONE_SHUTDOWN_DRAIN`. |
| `presets.<name>.env` | `{}` | No | Extra environment variables injected into the worker container/process. |
| `presets.<name>.sessionContext` | `{}` | No | `features`, `capabilities`, `variables`, `mcps`, and `skills` served on `GET /context`. |

---

## 9. Verification & CI Commands

Both repositories use standard Go toolchains with zero code generation:

```bash
# Verify dione-orchestrator
cd dione-orchestrator
test -z "$(gofmt -l .)"
go vet ./...
golangci-lint run
go test -race ./...
go build ./...

# Verify dione-worker
cd ../dione-worker
test -z "$(gofmt -l .)"
go vet ./...
golangci-lint run
go test ./...
go build ./...
```
