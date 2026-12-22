# AGENTS.md

This file provides guidance to Claude Code when working with the homelab repository.

## Project Overview

IaC-driven homelab running Proxmox VE across 3 nodes, provisioning Kubernetes (k3s), PostgreSQL, and on-demand sandbox VMs with Terraform, Packer, and Ansible. Kubernetes workloads are deployed via ArgoCD GitOps.

## Repository Structure

```
homelab/
├── packer/ubuntu-2404/           # VM template (Packer + cloud-init autoinstall)
├── terraform/
│   ├── modules/proxmox-vm/       # Reusable VM module
│   └── stacks/
│       ├── k3s-cluster/          # k3s control plane + workers
│       ├── database/             # PostgreSQL VM
│       ├── ollama/               # Ollama inference server (GPU passthrough)
│       └── sandbox/              # On-demand test VMs
├── ansible/                      # Post-provisioning playbooks + roles
├── cloud-init/                   # Cloud-init configs (base, k8s, postgres)
├── scripts/                      # Proxmox host setup, API token generation, lab-status.sh
├── kubernetes/
│   ├── root-app.yml              # ArgoCD bootstrap (app-of-apps)
│   ├── projects/                 # ArgoCD AppProjects (NOT auto-synced)
│   │   ├── infrastructure.yml    # For infra services (traefik, cert-manager, etc.)
│   │   └── applications.yml      # For application workloads (external app repos)
│   ├── apps/                     # ArgoCD Applications (auto-synced by root-app)
│   │   ├── cert-manager/
│   │   ├── coredns/
│   │   ├── metallb/
│   │   ├── monitoring/
│   │   ├── speedtest-tracker/
│   │   ├── traefik/
│   │   ├── workout-tracker/
│   │   ├── arc/                  # GitHub Actions Runner Controller (ARC)
│   │   ├── system-upgrade/      # system-upgrade-controller: k3s upgrades from git
│   │   ├── bifrost/             # Bifrost API gateway
│   │   ├── searxng/             # SearXNG metasearch (web search for Open WebUI)
│   │   ├── fileshare/           # Password-protected download page for a friend (public, charknox.duckdns.org)
│   │   ├── traefik-public/      # Second Traefik, internet-facing: the file share only (10.0.20.83)
│   │   └── wireguard/           # WireGuard VPN (wg-easy)
│   └── manifests/
│       ├── ingress/              # Traefik Ingress resources for infra services
│       ├── arc/                  # ARC runner CA certificate
│       ├── cert-manager-ca/     # Internal CA issuers + Let's Encrypt issuers (letsencrypt-issuers.yml)
│       ├── bifrost/             # Bifrost gateway (ConfigMap, Deployment, Service, Ingress, PVC)
│       ├── searxng/             # SearXNG (settings.yml ConfigMap, Deployment, Service, Ingress)
│       └── wireguard/           # wg-easy + DuckDNS CronJob
└── docs/                         # Network design, Unifi setup, AD migration
```

## Cluster Topology

| Node | IP | Role |
|------|-----|------|
| k3s-server-01 | 10.0.20.10 | Control plane |
| k3s-agent-01 | 10.0.20.21 | Worker |
| k3s-agent-02 | 10.0.20.22 | Worker |
| k3s-agent-03 | 10.0.20.23 | Worker |
| postgres-01 | 10.0.30.10 | External PostgreSQL (VLAN 30) |
| ollama-01 | 10.0.20.30 | Ollama inference server (GPU passthrough, VLAN 20) |
| workstation | 10.0.10.40 | Workstation Ollama (RTX 5090, VLAN 10) |

### Key IPs

| Service | IP | DNS |
|---------|-----|-----|
| Traefik LB | 10.0.20.80 | `*.home.lab` ingress (internal only; never port-forward this) |
| Traefik public LB | 10.0.20.83 | `charknox.duckdns.org` (internet-facing: the file share only) |
| CoreDNS LB | 10.0.20.53 | Internal DNS |
| PostgreSQL | 10.0.30.10 | `postgres.home.lab` |
| Ollama (VM) | 10.0.20.30 | `ollama.home.lab` |
| Ollama (Workstation) | 10.0.10.40 | `desktop.home.lab` |
| Bifrost | 10.0.20.80 | `llm.home.lab` and `bifrost.home.lab` (via Traefik) |
| SearXNG | 10.0.20.80 | `searxng.home.lab` (via Traefik, internal only) |
| WireGuard | 10.0.20.21 (hostNetwork) | `vpn.home.lab` (web UI) |

### Kubeconfig

```bash
# From the k3s server
ssh ubuntu@10.0.20.10 sudo cat /etc/rancher/k3s/k3s.yaml
# Replace 127.0.0.1 with 10.0.20.10, save to ~/.kube/config
```

Or use the Ansible-generated kubeconfig:
```bash
export KUBECONFIG=ansible/kubeconfig
```

## ArgoCD GitOps Architecture

### App-of-Apps Pattern

ArgoCD is bootstrapped via Ansible which applies `kubernetes/root-app.yml`. This root Application watches `kubernetes/apps/` recursively and auto-discovers all Application YAMLs:

```
root-app.yml (applied by Ansible)
  └── watches kubernetes/apps/** (directory, recurse: true)
        ├── cert-manager/cert-manager.yml     → deploys cert-manager Helm chart
        ├── coredns/coredns.yml               → deploys CoreDNS Helm chart
        ├── traefik/traefik.yml               → deploys Traefik Helm chart
        ├── workout-tracker/workout-tracker.yml → syncs external repo k8s/ dir
        └── ...
```

### AppProjects

Two projects control permissions:

- **`infrastructure`** — For infra services deployed from Helm charts or this repo. Has `clusterResourceWhitelist: */*` and scoped namespace destinations.
- **`applications`** — For application workloads, potentially from external repos. Has `clusterResourceWhitelist` for Namespaces and `namespaceResourceWhitelist: */*` with wildcard namespace destinations.

**Important:** AppProjects live in `kubernetes/projects/` which is NOT watched by the root app. Changes to AppProjects must be applied manually:

```bash
kubectl apply -f kubernetes/projects/applications.yml
kubectl apply -f kubernetes/projects/infrastructure.yml
```

### Adding a New Application

1. **Create the Application YAML:**
   ```bash
   mkdir kubernetes/apps/<app-name>/
   ```
   Create `kubernetes/apps/<app-name>/<app-name>.yml`:
   ```yaml
   ---
   apiVersion: argoproj.io/v1alpha1
   kind: Application
   metadata:
     name: <app-name>
     namespace: argocd
     finalizers:
       - resources-finalizer.argocd.argoproj.io
   spec:
     project: applications  # or infrastructure
     source:
       repoURL: https://github.com/azskylab/<repo>.git
       targetRevision: main  # or master
       path: k8s/            # path to manifests in the source repo
     destination:
       server: https://kubernetes.default.svc
       namespace: <app-namespace>
     syncPolicy:
       automated:
         prune: true
         selfHeal: true
       syncOptions:
         - CreateNamespace=true
   ```

2. **If using an external repo,** add it to the AppProject's `sourceRepos`:
   Edit `kubernetes/projects/applications.yml`:
   ```yaml
   sourceRepos:
     - https://github.com/azskylab/<new-repo>.git
   ```
   Then apply manually: `kubectl apply -f kubernetes/projects/applications.yml`
   A **private** repo also needs an ArgoCD repository Secret (a read-only deploy key over SSH, a Secret labelled
   `argocd.argoproj.io/secret-type=repository` in `argocd`),
   and the AppProject must list the SSH URL.

3. **Add DNS entry** in `kubernetes/apps/coredns/coredns.yml` under `zoneFiles[0].contents`:
   ```
   <subdomain>           IN  A    10.0.20.80
   ```
   All web apps route through Traefik at `10.0.20.80`.

4. **Commit and push.** The root app will auto-discover the new Application YAML.

5. **Run any post-deploy steps** (migrations, seeding, etc.) via `kubectl exec`.

### Ingress Pattern (Traefik + TLS)

All HTTPS ingresses follow this pattern using Traefik and cert-manager:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: <app-name>
  namespace: <app-namespace>
  annotations:
    cert-manager.io/cluster-issuer: home-lab-ca
    traefik.ingress.kubernetes.io/router.entrypoints: websecure
spec:
  ingressClassName: traefik
  tls:
    - secretName: <app-name>-tls
      hosts:
        - <app-name>.home.lab
  rules:
    - host: <app-name>.home.lab
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: <service-name>
                port:
                  number: <port>
```

- `home-lab-ca` is a cert-manager ClusterIssuer (internal CA)
- `websecure` is the Traefik HTTPS entrypoint
- TLS certificates are auto-provisioned by cert-manager

### Infrastructure Services

| Service | Namespace | Type | Access |
|---------|-----------|------|--------|
| ArgoCD | argocd | Helm (argo-helm) | https://argocd.home.lab |
| Traefik | traefik | Helm | LB at 10.0.20.80 |
| Traefik (public) | traefik-public | Helm (same chart as `traefik`) | LB at 10.0.20.83; serves only Ingresses of class `traefik-public` |
| CoreDNS | coredns | Helm | LB at 10.0.20.53 |
| cert-manager | cert-manager | Helm | Internal CA (`home-lab-ca`); Let's Encrypt (`letsencrypt-staging`, `letsencrypt-prod`) for public hosts |
| MetalLB | metallb-system | Helm | IP pool: `k8s-vlan-pool` |
| Prometheus + Grafana | monitoring | Helm | https://grafana.home.lab |
| ARC Controller | arc-systems | Helm (gha-runner-scale-set-controller) | N/A (internal) |
| ARC Runner Set | arc-runners | Helm (gha-runner-scale-set) | GitHub Actions `homelab-runners` |
| system-upgrade-controller | system-upgrade | Upstream manifests v0.20.2 + `plans.yml` | k3s upgrades (see Common Tasks) |

### Application Workloads

| App | Namespace | Source Repo | Access |
|-----|-----------|-------------|--------|
| Workout Tracker | workout-tracker | GitHub azskylab/workouttracker (k8s/) | https://workout.home.lab |
| CorpoCache | corpocache | GitHub azskylab/CorpoCache (helm/) | https://cache.home.lab |
| Speedtest Tracker | speedtest-tracker | homelab (kubernetes/manifests/speedtest-tracker/) | https://speedtest.home.lab |
| Bifrost | bifrost | homelab (kubernetes/manifests/bifrost/) | https://llm.home.lab |
| Open WebUI | open-webui | homelab (kubernetes/manifests/open-webui/) | https://chat.home.lab |
| SearXNG | searxng | homelab (kubernetes/manifests/searxng/) | https://searxng.home.lab |
| WireGuard | wireguard | homelab (kubernetes/manifests/wireguard/) | https://vpn.home.lab |
| File share | fileshare | homelab (kubernetes/manifests/fileshare/) | `https://charknox.duckdns.org` (public, password) |

## External PostgreSQL

PostgreSQL runs on a dedicated VM at `10.0.30.10` (VLAN 30, Database network), provisioned via Terraform and configured via Ansible.

### Creating a Database for a New App

```bash
# Connect as admin
PGPASSWORD='<admin-password>' psql -h 10.0.30.10 -U postgres

# Create database and user
CREATE DATABASE <appname>;
CREATE USER <appname> WITH ENCRYPTED PASSWORD '<password>';
GRANT ALL PRIVILEGES ON DATABASE <appname> TO <appname>;
\c <appname>
GRANT ALL ON SCHEMA public TO <appname>;
```

### Database Connection String Format

```
postgresql://<user>:<password>@10.0.30.10:5432/<database>
```

Store in a Kubernetes Secret in the app's namespace, referenced by the backend pods.

## Common Tasks

### Lab Status Snapshot

`bash scripts/lab-status.sh` prints the whole lab in about 7 seconds and changes nothing: git, workstation, k3s nodes,
Argo apps that aren't Synced+Healthy, problem pods, k3s upgrade plans, then Proxmox hosts and VMs over SSH (versions,
pending updates, reboots needed, disk, Ollama/GPU). Run it first in any maintenance sweep.

### Upgrading k3s (system-upgrade-controller)

k3s upgrades come from git (since 2026-11-06). The system-upgrade-controller (`system-upgrade` namespace, app
`kubernetes/apps/system-upgrade/`) runs the `server-plan` and `agent-plan` in `kubernetes/manifests/system-upgrade/plans.yml`.

1. Bump `version` in both plans (one minor at a time), and `k3s_version` in the Ansible `k3s_server`/`k3s_agent` role
   defaults so fresh installs match. Push.
2. The server upgrades first; the agents wait for it, then go one at a time. Nodes are cordoned, not drained:
   restarting k3s leaves running containers alone.
3. Watch: `kubectl -n system-upgrade get plans,jobs` and `kubectl get nodes` (both plans show `COMPLETE True`).

The datastore is single-server SQLite and the plans don't back it up. For a minor bump, take an online copy first
(the server has no `sqlite3` CLI, so through Python):
`ssh ubuntu@10.0.20.10 'sudo python3 -c "import sqlite3; d=\"/var/lib/rancher/k3s/server/\"; sqlite3.connect(d+\"db/state.db\").backup(sqlite3.connect(d+\"db.bak-pre-<ver>.db\"))"'`

### Version Updates (Renovate)

Renovate (Mend's hosted GitHub App, since 2026-11-06) reads `renovate.json` and opens PRs on Monday mornings for every
pinned version: Helm charts in `kubernetes/apps/`, image tags in `kubernetes/manifests/`, Terraform providers, and the
pins marked with a `# renovate:` comment (Ansible role defaults, `plans.yml`). Its Dependency Dashboard issue lists
everything pending.

- Patch updates share one PR. Majors wait until ticked on the dashboard. ArgoCD releases wait 14 days. wg-easy is off.
- Merging deploys through Argo, except ArgoCD and Ollama (the PR says which playbook to run). The ARC and
  system-upgrade-controller PRs only bump the image; their notes say what to re-render or replace first.
- A new pin needs a `# renovate: datasource=... depName=...` comment on the line above it. Check the config with
  `npx --package renovate -- renovate-config-validator --strict renovate.json`.

### Deploying Code Changes to an App

For apps using `imagePullPolicy: Always` with `latest` tag:

```bash
# 1. Push code to git (ArgoCD syncs k8s manifests automatically)
# 2. Build and push Docker images
docker build -t <registry>/<image>:latest -f <Dockerfile> .
docker push <registry>/<image>:latest
# 3. Restart deployments to pull new images
kubectl rollout restart deployment/<name> -n <namespace>
```

For proper GitOps, apps should have a GitHub Actions CI workflow that builds images on push and pushes to GHCR. See the GitHub Actions CI/CD section below.

### Checking ArgoCD Status

```bash
kubectl get applications -n argocd
kubectl get application <name> -n argocd -o jsonpath='{.status.sync.status} {.status.health.status}'
# Force refresh
kubectl annotate application <name> -n argocd argocd.argoproj.io/refresh=hard --overwrite
```

### Debugging a Failed Sync

```bash
kubectl get application <name> -n argocd -o jsonpath='{.status.operationState.syncResult.resources}' | python3 -m json.tool
```

Common issues:
- **"resource not permitted in project"** — Update the AppProject's `sourceRepos`, `destinations`, or resource whitelists, then `kubectl apply` the project file
- **Stuck retrying old revision** — Clear the operation: `kubectl patch application <name> -n argocd --type merge -p '{"operation": null}'`

## Secrets Management

All secrets are stored in `pass` (GPG-backed password store) under the `homelab/` prefix.

```bash
# List all secrets
pass homelab/

# Retrieve a secret
pass homelab/<app>/<key-name>

# Store a new secret
echo 'value' | pass insert -e homelab/<app>/<key-name>
```

### Secret Inventory

| pass path | K8s Secret | Namespace | Description |
|-----------|-----------|-----------|-------------|
| `homelab/glance/github-token` | glance-secrets | glance | GitHub API token for repo widget |
| `homelab/glance/jellyfin-api-key` | glance-secrets | glance | Jellyfin API key for media widgets |
| `homelab/glance/unifi-api-key` | glance-secrets | glance | Unifi controller API key |
| `homelab/glance/speedtest-tracker-api-token` | glance-secrets | glance | Speedtest Tracker API token |
| `homelab/proxmox/monitoring-*` | pve-exporter-credentials | monitoring | PVE API token (`prometheus@pve!monitoring`) |
| `homelab/unifi/unpoller-*` | unpoller-credentials | monitoring | UnPoller read-only user credentials |
| `homelab/speedtest-tracker/app-key` | speedtest-tracker-secrets | speedtest-tracker | Laravel APP_KEY |
| `homelab/pgadmin/*` | pgadmin-credentials | pgadmin | Default admin email and password |
| `homelab/corpocache/*` | corpocache-secret | corpocache | PostgreSQL connection details |
| `homelab/workout-tracker/*` | workout-tracker-secrets | workout-tracker | PostgreSQL URL, JWT secrets |
| `homelab/arc/github-app-id` | arc-github-app | arc-runners | GitHub App ID for ARC runner registration |
| `homelab/arc/github-app-installation-id` | arc-github-app | arc-runners | GitHub App Installation ID |
| `homelab/arc/github-app-private-key` | arc-github-app | arc-runners | GitHub App private key (PEM) |
| `homelab/bifrost/encryption-key` | bifrost-secrets | bifrost | Encrypts Bifrost credentials at rest |
| `homelab/bifrost/setup-token` | bifrost-secrets | bifrost | Initial setup token |
| `homelab/bifrost/admin-password` | bifrost-secrets | bifrost | Admin UI password (user `admin`) |
| `homelab/bifrost/virtual-key` | bifrost-secrets | bifrost | Bearer key for OpenAI-compatible API |
| `homelab/clickhouse/bifrost-password` | clickhouse-secrets (`CLICKHOUSE_PASSWORD`) | clickhouse and bifrost | ClickHouse log-store account password |
| `homelab/bifrost/virtual-key` | bifrost-api-key | open-webui | Same key, used by Open WebUI to call Bifrost |
| `homelab/searxng/secret-key` | searxng-secrets (`secret-key`) | searxng | SearXNG `server.secret_key` (env `SEARXNG_SECRET`) |
| `homelab/wireguard/password-hash` | wireguard-secrets | wireguard | Bcrypt hash for wg-easy web UI login |
| `homelab/wireguard/wg-host` | wireguard-secrets | wireguard | DuckDNS hostname (`malliefivpn.duckdns.org`) |
| `homelab/wireguard/duckdns-token` | duckdns-secrets | wireguard | DuckDNS API token |
| `homelab/wireguard/duckdns-subdomain` | duckdns-secrets | wireguard | DuckDNS subdomains kept on the home IP (`malliefivpn,charknox`) |
| `homelab/fileshare/password` | fileshare-auth (`htpasswd`, user `fucksony`, SHA-512 hash) | fileshare | Download page password |

### Recreating a K8s Secret from pass

```bash
# Example: recreate pgadmin-credentials
kubectl create secret generic pgadmin-credentials -n pgadmin \
  --from-literal=default-email="$(pass homelab/pgadmin/default-email)" \
  --from-literal=default-password="$(pass homelab/pgadmin/default-password)"
```

## Bifrost (Multi-GPU API Gateway)

Bifrost runs as an OpenAI-compatible gateway in k8s, aggregating both Ollama backends behind `https://llm.home.lab` (also `https://bifrost.home.lab`).

### ClickHouse log store

ClickHouse runs as a single StatefulSet in the `clickhouse` namespace. Bifrost sends request logs to it using the native
protocol; configuration and provider settings remain in Bifrost's SQLite config store. Log rows expire after 30 days.
Its data PVC uses `local-path` storage (20 GiB), so it is tied to the node where the volume is provisioned.

Before ArgoCD deploys the ClickHouse StatefulSet, create the shared password and Kubernetes Secrets:

```bash
pass insert -e homelab/clickhouse/bifrost-password
kubectl create namespace clickhouse
kubectl -n clickhouse create secret generic clickhouse-secrets \
  --from-literal=CLICKHOUSE_PASSWORD="$(pass homelab/clickhouse/bifrost-password)"
kubectl -n bifrost patch secret bifrost-secrets --type merge \
  -p "{\"data\":{\"CLICKHOUSE_PASSWORD\":\"$(pass homelab/clickhouse/bifrost-password | base64 -w0)\"}}"
```

Create `bifrost-secrets` with all required `BIFROST_*` keys as well as `CLICKHOUSE_PASSWORD` if it does not exist yet.
The patch preserves its other keys. Restart Bifrost after changing the ClickHouse password so its config can reconnect.

### Backends

| Backend | GPU | IP | Prefix |
|---------|-----|-----|--------|
| Proxmox VM (ollama-01) | RTX 3090 (24GB) | 10.0.20.30:11434 | `vm/` |
| Workstation | RTX 5090 (32GB) | 10.0.10.40:11434 | `ws/` |

### Model Routing

- **`vm/<model>`** — routes to the Proxmox VM (RTX 3090)
- **`ws/<model>`** — routes to the workstation (RTX 5090)
- **`ollama/<model>`** — load-balanced across whichever backend has the model

Models are listed explicitly per backend in `kubernetes/manifests/bifrost/configmap.yml`. When pulling a new model, add it to the matching provider key's `models` list, then restart Bifrost (`kubectl rollout restart deployment bifrost -n bifrost`); the ConfigMap is read at startup. `vm/` and `ws/` use Ollama's OpenAI-compatible chat endpoint; `ollama/` load-balances models present on both backends.

Current headliners (2026-11): `qwen3.8:27b` on both (dense, vision, 18GB; also load-balanced as `ollama/qwen3.8:27b`)
and `ws/flint:40b` (since 2026-11-06; Recursive's Flint, NVFP4, 22GB, needs Ollama >= 0.40.9, text only), which fits
the 5090 at 64k context (28.4 of 32.6 GB). `ws/qwen3.6:35b-a3b` was removed on 2026-11-06.

`qwen3.6-abliterated:27b` (both backends, since 2026-10-23) is huihui-ai's abliterated (refusals removed) Qwen3.6 27B,
not from the Ollama library, so `ollama pull` and the Ansible role can't fetch it. To rebuild it on a backend:
- Download `Huihui-Qwen3.6-27B-abliterated-ggml-model-Q4_K.gguf` (16.8 GB) and `mmproj-model-f16.gguf` from
  `huihui-ai/Huihui-Qwen3.6-27B-abliterated-MTP-GGUF` and check them against the repo's LFS sha256. `ollama pull
  hf.co/...:Q4_K` doesn't work: Hugging Face only accepts standard quant names like `Q4_K_M` as tags.
- `ollama create qwen3.6-abliterated:27b -f Modelfile`. The Modelfile is `ollama show --modelfile qwen3.6-abliterated:27b`
  from the other backend (originally taken from the since-removed `qwen3.6:35b-a3b`) with its `FROM` lines pointed at
  the model GGUF, then the mmproj, so it keeps the same renderer, parser, sampling and MTP drafting.
- MTP (the `nextn` layer, `draft_num_predict 2`) roughly doubles speed: 66 → 115 tok/s on the 5090.

### Ollama context length (important)

Ollama defaults to a 4096 context, which silently truncates agentic prompts. Fixed via
systemd drop-in `zz-context.conf` on both backends (the `zz-` prefix matters — the stock
`override.conf` also sets `OLLAMA_CONTEXT_LENGTH` and drop-ins are applied in filename
order, last wins):

- Workstation: `OLLAMA_CONTEXT_LENGTH=65536` (since 2026-10-22; every model still fits on the 5090, 25-27.4 of 32.6 GB), `OLLAMA_NUM_PARALLEL=1` (parallel slots multiply KV memory)
- ollama-01 VM: `OLLAMA_CONTEXT_LENGTH=16384`, `OLLAMA_NUM_PARALLEL=1` (24GB card, tighter)

### OpenCode — local coding agent on the workstation

[OpenCode](https://github.com/anomalyco/opencode) 2.x (MIT) is installed from the Arch repo (`pacman -S opencode`, so
`-Syu` updates it) and wired to Bifrost, so it codes against the local GPUs. It replaced oh-my-pi (omp) on 2026-10-22:
same bug-fix task on `ws/qwen3.8:27b`, both passed, but OpenCode's own prompt is about 8k tokens against omp's 18k,
so it also runs on the 3090's 16k context (omp could not).

- Config: `~/.config/opencode/opencode.jsonc`. Provider `homelab`, package `@opencode/ai/providers/openai-compatible`,
  `settings.baseURL: https://bifrost.home.lab/v1`, `settings.apiKey: {file:~/.config/opencode/bifrost.key}` (the Bifrost
  virtual key, mode 600). Model keys match Bifrost model names; default `homelab/ws/qwen3.8:27b`.
- Each model's `limit.context` is its backend's `OLLAMA_CONTEXT_LENGTH` (ws 65536, vm 16384); `limit.output` 16384 / 4096.
  `capabilities.tools: true` must be set on custom models.
- `disabled_providers: [ollama, lmstudio, vllm, opencode]`: the first three would list the same models again with their
  native 262k context; `opencode` is OpenCode's hosted free-model service, which would send code off the LAN.
  `share: disabled`, `update: disable` (pacman updates it).
- A background server (127.0.0.1 only) runs the sessions; after editing the config run `opencode service restart`.
  `opencode models` should list the four configured `homelab/...` models.
- Usage: `opencode` (TUI) in a project folder, or `opencode run --auto "prompt"` (one-shot, auto-approves tools);
  `-m homelab/ws/flint:40b` for Flint, `-m homelab/vm/qwen3.8:27b` for the 3090.

### Authentication

All inference requests require `Authorization: Bearer <virtual-key>`. The virtual key is stored in:
- `pass homelab/bifrost/virtual-key`
- K8s Secret `bifrost-secrets` in namespace `bifrost` (env var `BIFROST_VIRTUAL_KEY`)

The Bifrost admin UI is at `https://llm.home.lab` (login with user `admin` and `pass homelab/bifrost/admin-password`).

### Open WebUI Integration

Open WebUI connects to Bifrost via env vars in `kubernetes/manifests/open-webui/deployment.yml`:
- `OPENAI_API_BASE_URLS` → `http://bifrost.bifrost.svc.cluster.local:8080/v1`
- `OPENAI_API_KEYS` → from Secret `bifrost-api-key` in `open-webui` namespace
- `ENABLE_OLLAMA_API=False`: every model comes through Bifrost (since 2026-10-23)

These env vars only seed a fresh install. After that the saved settings in `webui.db` (table `config`, keys
`openai.*`/`ollama.*`) win, so change connections in Admin ▸ Settings ▸ Connections. The `ollama/` load-balanced
routes are switched off in Admin ▸ Models (`is_active` 0), so the picker shows only `vm/` and `ws/`. A new
`ollama/` route shows up until it is switched off the same way.

### Web Search (SearXNG)

Open WebUI searches through SearXNG (`searxng` namespace, internal only:
`http://searxng.searxng.svc.cluster.local:8080`, browser at `https://searxng.home.lab`).

- The `WEB_SEARCH_*` env vars in the deployment have the same seed-only catch: the `web.search.*` rows in `webui.db` win,
  so change them in Admin ▸ Settings ▸ Web Search.
- Settings: `kubernetes/manifests/searxng/configmap.yml`. Limiter off, so no Valkey. `preferences.lock: [safesearch]`
  because Open WebUI sends `safesearch=1` on every query, which would otherwise beat `safe_search: 0`.
- Google, Bing and Startpage are off by default in SearXNG (Startpage `inactive`, it has a proof-of-work captcha), so the
  ConfigMap turns them on. Google and Startpage refused the home IP on 2026-10-30 (DuckDuckGo only sometimes); Brave
  and Bing carry the results. An engine that refuses is suspended for a while and shows in `unresponsive_engines`.
- Open WebUI embeds fetched pages inside its own pod, so its memory limit went from 1 to 2 GiB (it already peaked at
  1 GB without web search).

```bash
# Recreate the secret
kubectl create namespace searxng
kubectl -n searxng create secret generic searxng-secrets --from-literal=secret-key="$(pass homelab/searxng/secret-key)"
```

### Network Requirements

- **USG firewall rule**: VLAN 20 (10.0.20.0/24) → 10.0.10.40:11434 (TCP) — allows k8s pods to reach workstation Ollama
- **Workstation UFW rule**: `ufw allow from 10.0.20.0/24 to any port 11434 proto tcp`
- Workstation Ollama binds `0.0.0.0` via systemd override at `/etc/systemd/system/ollama.service.d/override.conf`

## Public Door (traefik-public)

A second Traefik on its own MetalLB address (`10.0.20.83`, namespace `traefik-public`, serves only Ingresses of class
`traefik-public`) is the lab's only internet-facing TCP entry, used by the file share (next section); the router never
forwards to the lab-wide Traefik. Certificates come from the ClusterIssuer `letsencrypt-prod` (HTTP-01; `letsencrypt-staging` for tests).

**History:** it was built for the MMO game server (azskylab/videogame, `wss://jankmmo.duckdns.org`). The game was taken
down on 2026-10-24 (namespace `mmo`, Argo app, database `mmo`, Grafana board, GHCR image all removed) and retired on
2026-11-06 (local copy, backups and secrets deleted; the code lives on only in the private GitHub repo).

### USG Port Forwards

| Name | Protocol | WAN port | Forward IP | Forward port |
|------|----------|----------|------------|--------------|
| WireGuard VPN | UDP | 443 | `10.0.20.21` | 443 |
| Public https | TCP | 443 | `10.0.20.83` | 443 |
| Public http (Let's Encrypt) | TCP | 80 | `10.0.20.83` | 80 |

Never forward to `10.0.20.80` (lab-wide Traefik) or to a node address over TCP. TCP and UDP 443 go to different hosts.

### Important Design Decisions and Gotchas

- **Separate public Traefik.** It only serves Ingresses of class `traefik-public`, so `*.home.lab` hosts return 404 on
  the public door. Check after any change:
  `curl -sk -o /dev/null -w "%{http_code}\n" --resolve grafana.home.lab:443:10.0.20.83 https://grafana.home.lab/` → `404`.
  The lab-wide Traefik serves only class `traefik` (since 2026-10-22; before that both doors claimed the game's
  Ingresses and kept overwriting their status). Both doors strip aliasing headers (`aliasHeadersStrategy: delete`,
  CVE-2026-88879) and set `core.strictTLSOptions`; the public door also refuses encoded characters in paths.
- **HTTP-01 behind an https redirect.** The public Traefik redirects port 80 to https for everything, so the Let's
  Encrypt issuers give the solver Ingress `router.entrypoints: web,websecure` and `router.tls: "true"`
  (`letsencrypt-issuers.yml`, `ingressTemplate`). Let's Encrypt follows the redirect and does not check the
  certificate behind it.
- **Split DNS inside the cluster (manual, not in git).** From inside the LAN the public IP answers with the USG's own
  login page (no hairpin for that path), so cert-manager's self-check failed. The k3s CoreDNS override resolves a public
  name to the public Traefik inside the cluster. It lives in the `coredns-custom` ConfigMap in `kube-system`, one key
  per name (the game used `jankmmo.server`, removed 2026-10-24):
  ```
  <name>.duckdns.org:53 {
    errors
    hosts {
      10.0.20.83 <name>.duckdns.org
    }
  }
  ```
  Add with `kubectl -n kube-system patch configmap coredns-custom --type merge -p '{"data":{"<name>.server":"..."}}'`
  then `kubectl -n kube-system rollout restart deploy/coredns`.
- **Split DNS for LAN clients (in git, since 2026-10-18).** The lab CoreDNS (`coredns-external`, 10.0.20.53) has a
  zone answering `10.0.20.83` for each public name (`kubernetes/apps/coredns/coredns.yml`), so home computers that use
  10.0.20.53 reach them. A device on a network whose DHCP hands out another DNS server still gets the public IP and the
  USG login page (`nslookup <name>.duckdns.org` tells which).
- **Testing from the LAN is misleading.** `curl https://<public IP>/` from inside answers with the USG login page for any
  host name (HTTP 200). Test the doors by address (`--resolve host:443:10.0.20.83`) or from a phone on mobile data.

## File Share (Public Downloads)

A password-protected download page for handing big files (tens of GB) to a friend: `https://charknox.duckdns.org`,
user `fucksony`, password `pass homelab/fileshare/password`. Pull only: the friend downloads in a browser, nothing uploads.

```
Browser → USG TCP 443 → traefik-public 10.0.20.83 → Ingress fileshare (class traefik-public) → nginx :8080
nginx → NFS 10.0.10.11:/mnt/media/fileshare (read-only: the k8s VLAN's export of /mnt/media is ro)
```

- **Files:** copy them from the workstation (the management VLAN has the rw export), then they show up in the listing:
  `rsync -ah --progress --partial <files> root@10.0.10.11:/mnt/media/fileshare/`. Make sure they're world-readable
  (nginx runs as uid 101). Dot files (rsync's partial uploads) are never listed or served.
- **Not on local disks:** the agents have about 50 GB free each, so a 50 GB file would put a node under disk pressure.
  The NFS share had 502 GB free (2026-10-24), shared with Jellyfin's media.
- **Downloads resume** (nginx answers Range requests); every file downloads as `application/octet-stream`.
- **Limits:** 4 connections and 5 requests/s (burst 20) per client address, so password guessing gets 429. No bandwidth
  cap; add `limit_rate` in the ConfigMap if downloads crowd out other traffic.
- **DNS:** DuckDNS updater in `wireguard` keeps `charknox` on the home IP (subdomain list in `duckdns-secrets`).
  Split DNS (see the Public Door section): `charknox.duckdns.org` zone in `kubernetes/apps/coredns/coredns.yml`, and key
  `charknox.server` in `coredns-custom` in `kube-system` (manual, not in git; needed for cert-manager's self-check).
- **Certificate:** `fileshare-tls`, ClusterIssuer `letsencrypt-prod` (HTTP-01).
- **Switch it off** when not in use: `kubectl -n fileshare scale deploy/fileshare --replicas=0` is reverted by
  self-heal, so set `replicas: 0` in the manifest (or delete `kubernetes/apps/fileshare/`) and push.

```bash
# Recreate the secret
kubectl create namespace fileshare
kubectl -n fileshare create secret generic fileshare-auth --from-literal=htpasswd="fucksony:$(openssl passwd -6 "$(pass homelab/fileshare/password)")"
# Test from the LAN (by address: the public IP answers with the USG login page from inside)
curl -s -o /dev/null -w "%{http_code}\n" -u "fucksony:$(pass homelab/fileshare/password)" --resolve charknox.duckdns.org:443:10.0.20.83 https://charknox.duckdns.org/
```

## GitHub Actions CI/CD (ARC)

### Architecture

GitHub (`github.com/azskylab`) is the primary git remote. CI runs on self-hosted runners via Actions Runner Controller (ARC) on k3s.

```
Developer pushes to GitHub (git@github.com:azskylab/<repo>)
  → GitHub Actions triggers CI workflow
    → Builds Docker image
    → Pushes to GHCR (ghcr.io/azskylab/<image>)
  → ArgoCD watches GitHub repo for k8s manifest changes → deploys
```

**Components:**
- **ARC Controller** — Rendered manifests in `kubernetes/manifests/arc-controller/`, manages runner lifecycle
- **ARC Runner Scale Set** — Rendered manifests in `kubernetes/manifests/arc-runners/`, org-level runners for `azskylab` org
- **GHCR** — GitHub Container Registry at `ghcr.io`, free for public repos, auth via `GITHUB_TOKEN`

### Runner Configuration

ARC runners use Docker-in-Docker (DinD) mode for Docker builds:

- **Runner scale set name**: `homelab-runners` (use in `runs-on:`)
- **GitHub config URL**: `https://github.com/azskylab` (org-level)
- **Authentication**: GitHub App (`arc-github-app` secret in `arc-runners` namespace)
- **Scaling**: 0-3 runners (scales to zero when idle)
- **DNS**: `10.0.20.53` (CoreDNS)

Config files:
- `kubernetes/apps/arc/arc-controller.yml` — ArgoCD Application for ARC controller
- `kubernetes/apps/arc/arc-runner-set.yml` — ArgoCD Application for runner scale set
- `kubernetes/manifests/arc-controller/controller.yml` — ARC controller rendered manifests
- `kubernetes/manifests/arc-runners/runner-set.yml` — Runner scale set rendered manifests
- `kubernetes/manifests/arc-runners/ca-configmap.yml` — Home Lab root CA cert

### CI Workflow Pattern

Each app repo has `.github/workflows/docker.yml`:

```yaml
name: Build and Push
on:
  push:
    branches: [main]
    paths:
      - "src/**"
      - "Dockerfile"
      - ".github/workflows/docker.yml"

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ghcr.io/${{ github.repository_owner }}/<image>:latest
            ghcr.io/${{ github.repository_owner }}/<image>:sha-${{ github.sha }}
```

### Adding CI to a New Repo

1. **Create workflow** at `.github/workflows/docker.yml` following the pattern above
2. **Ensure GitHub App** has access to the new repo (Settings → Developer settings → GitHub Apps → azskylab-arc-runner → Install App → Repository access)
3. **Push to GitHub** — CI triggers automatically, images pushed to `ghcr.io/azskylab/<image>`

### Recreating ARC K8s Secret

```bash
kubectl create secret generic arc-github-app -n arc-runners \
  --from-literal=github_app_id="$(pass homelab/arc/github-app-id)" \
  --from-literal=github_app_installation_id="$(pass homelab/arc/github-app-installation-id)" \
  --from-literal=github_app_private_key="$(pass homelab/arc/github-app-private-key)"
```

## WireGuard VPN (Remote Access)

WireGuard provides remote access to all homelab VLANs via `wg-easy` (WireGuard + web UI) running on k3s.

### Architecture

```
Internet → USG port forward (UDP 443) → k3s-agent-01:443 (hostNetwork) → wg-easy pod
VPN client → wg0 tunnel → pod masquerade → k3s node → USG → all VLANs
Web UI: https://vpn.home.lab (Traefik ingress, internal only)
```

### Key Details

| Setting | Value |
|---------|-------|
| External endpoint | `malliefivpn.duckdns.org:443` (UDP) |
| VPN subnet | `10.8.0.0/24` |
| Allowed IPs | `10.0.0.0/16` (all homelab traffic) |
| Client DNS | `10.0.20.53` (CoreDNS) |
| Pod runs on | k3s-agent-01 (`10.0.20.21`) via hostNetwork |
| Web UI | `https://vpn.home.lab` |
| DDNS | DuckDNS CronJob (every 5 min) |

### Important Design Decisions

- **`hostNetwork: true`** — Required so masqueraded VPN traffic uses the node's real IP (`10.0.20.21`). Without this, masquerade uses the pod IP (`10.42.x.x`) which isn't routable outside the cluster.
- **UDP port 443** — Standard WireGuard port 51820 is blocked by many mobile carriers and corporate firewalls. UDP 443 (used by QUIC/HTTP3) is never blocked.
- **Privileged init container** — k3s forbids unsafe sysctls in pod spec. An init container with `privileged: true` runs `sysctl -w net.ipv4.ip_forward=1` instead.
- **Secrets NOT in git** — `wireguard-secrets` and `duckdns-secrets` are created manually via `kubectl`, not managed by ArgoCD (to avoid self-heal overwriting with placeholder values).

### USG Port Forward

- Name: `WireGuard VPN`
- From: Anywhere
- Port: 443 (UDP)
- Forward IP: `10.0.20.21`
- Forward Port: 443
- Protocol: UDP

### Managing Clients

1. Access `https://vpn.home.lab` and log in
2. Click **+ New** to create a client
3. Scan QR code (mobile) or download `.conf` file (desktop)
4. Install WireGuard app and import the config

### Recreating K8s Secrets

```bash
kubectl create secret generic wireguard-secrets -n wireguard \
  --from-literal=PASSWORD_HASH="$(pass homelab/wireguard/password-hash)" \
  --from-literal=WG_HOST="$(pass homelab/wireguard/wg-host)"

kubectl create secret generic duckdns-secrets -n wireguard \
  --from-literal=token="$(pass homelab/wireguard/duckdns-token)" \
  --from-literal=subdomain="$(pass homelab/wireguard/duckdns-subdomain)"
```

### Manifest Files

- `kubernetes/manifests/wireguard/deployment.yml` — wg-easy pod (hostNetwork, init container, capabilities)
- `kubernetes/manifests/wireguard/service.yml` — LoadBalancer UDP 443 at 10.0.20.82
- `kubernetes/manifests/wireguard/service-ui.yml` — ClusterIP for web UI (port 51821)
- `kubernetes/manifests/wireguard/ingress.yml` — Traefik ingress at `vpn.home.lab`
- `kubernetes/manifests/wireguard/pvc.yml` — 100Mi for WireGuard config persistence
- `kubernetes/manifests/wireguard/cronjob.yml` — DuckDNS IP updater (every 5 min)
- `kubernetes/apps/wireguard/wireguard.yml` — ArgoCD Application

## Documentation

- [docs/network.md](docs/network.md) — VLANs, firewall rules, IP assignments
- [docs/unifi-setup.md](docs/unifi-setup.md) — USG Pro + AP configuration
- [docs/ad-migration.md](docs/ad-migration.md) — Domain migration runbook
