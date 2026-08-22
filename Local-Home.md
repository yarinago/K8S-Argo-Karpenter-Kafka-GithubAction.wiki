# Local Environment (k3d) — Documentation Home

> **Scope note:** every page under the `Local-*` prefix documents **`Environment/local/`** — the k3d + Argo CD GitOps stack that runs entirely on your machine. It does **not** cover `Environment/aws/` (the Terraform/EKS/Karpenter work), which will get its own separate set of wiki pages once that's built out. If you're looking for cloud infrastructure docs, this isn't it yet.

## What this environment is

A local, disposable Kubernetes platform built with [k3d](https://k3d.io/) (k3s-in-Docker) that bootstraps Argo CD and then lets Argo CD manage everything else via the app-of-apps GitOps pattern. One command (`./Environment/local/cluster_creation.sh`) takes you from nothing to a fully synced platform: ingress, Kafka, monitoring, and the Splitwise demo application.

Nothing in this environment is applied by hand except the very first bootstrap step. After that, all changes flow through Git — you edit a YAML file, commit, push, and Argo CD reconciles the cluster to match.

## Prerequisites / system requirements

This is bigger than it looks: 3 k3d nodes, Argo CD, a 3-broker Kafka cluster, the full Prometheus/Alertmanager/Grafana/Loki stack, and the Splitwise workloads, all running at once. These numbers are measured, not estimated — see [[Local-Bootstrap-And-Cluster]]'s Gotchas for the incident that pinned them down:

- **Memory**: the 3 k3d containers alone were observed using **~10.7GB combined** at steady state under light load (Kafka brokers + full monitoring stack + Splitwise dev/prod). Budget for **at least 12GB** allocated to Docker's VM, and **16GB total host RAM as a hard practical minimum** — at 15.64GB total with 12GB given to the VM, the host OS itself was left with so little headroom that raising the VM allocation further risked host-level instability, not just cluster instability. 32GB+ host RAM removes this concern entirely.
- **CPU**: 4+ cores recommended. Kafka broker startup and Argo CD/Prometheus reconciliation bursts have both been observed pushing 60–130% CPU per node simultaneously across multiple k3d containers.
- **Disk**: 20GB+ free. The Strimzi Kafka image alone is ~406MB, and k3s's SQLite-backed datastore (`kine`) grows unbounded with cluster age — a 35-day-old cluster in this project reached a 447MB `state.db` with 300,000+ revisions before needing a full recreate (see [[Local-Bootstrap-And-Cluster]]).
- **On Windows**: Docker Desktop with the **WSL2 backend** is required, and `.wslconfig` needs an explicit memory allocation (`memory=13GB` or similar) — Docker Desktop's default WSL2 allocation is not enough for this stack. Critically, **`cluster_creation.sh` itself must be run from inside a real WSL2 distro** (e.g. `wsl -d Ubuntu -- bash -lc "..."`), never from Git Bash/MSYS — see the dedicated Gotcha on [[Local-Bootstrap-And-Cluster]] for what happens if you don't (it silently corrupts your Windows-side `helm` binary).

## How to read these pages

Each page documents one logical unit (an Argo CD Application + its Helm values file, or a Kustomize overlay, or a small group of tightly related manifests) rather than one page per YAML file. Pages describe:
- **Purpose** — what problem this piece solves and why it's shaped the way it is
- **Key fields** — the non-obvious settings worth understanding, not a line-by-line transcript
- **Gotchas** — anything that bit us in practice (this project has a real incident history — see below)

## Page index

### Getting started
- [[Local-Bootstrap-And-Cluster]] — the k3d cluster itself and the one-command bootstrap script
- [[Local-ArgoCD-Install]] — how Argo CD is installed and exposed locally

### GitOps structure
- [[Local-App-Of-Apps-Structure]] — how the root Application discovers every child Application
- [[Local-Infra-Bootstrap-Project]] — the `argocd-bootstrap` AppProject and the Argo CD self-access app

### Platform components
- [[Local-Traefik-Ingress]] — the ingress controller everything routes through
- [[Local-Strimzi-Operator]] — the Kafka operator
- [[Local-Argo-Rollouts]] — blue-green deployment controller + dashboard

### Monitoring (the `monitoring` AppProject)
- [[Local-Monitoring-Project]] — why monitoring is split into 5 separate Applications, and the project that scopes them
- [[Local-Prometheus-Operator]] — CRDs + operator only
- [[Local-Prometheus]] — metrics, scrape config, alert rules
- [[Local-Alertmanager]] — alert routing
- [[Local-Grafana]] — dashboards + datasources
- [[Local-Loki]] — log aggregation

### Splitwise (the demo application)
- [[Local-Splitwise-Project]] — the `splitwise-household-expenses` AppProject and ApplicationSet
- [[Local-Splitwise-Runtime-Kafka]] — the Kafka cluster, node pool, and topic this app runs on
- [[Local-Splitwise-Runtime-App]] — producer/loadgen Rollouts, services, PodMonitors, Kafka UI
- [[Local-Splitwise-Environments]] — how dev and prod differ, and how that's expressed in Kustomize

## The short version of "why is it built this way"

A few decisions show up repeatedly across these pages, so it's worth stating them once:

1. **Everything is app-of-apps.** One root Argo CD Application points at `Environment/local/argocd/apps`, and Kustomize's directory nesting fans out into every other Application. Adding a new component means adding a manifest and one line to a `kustomization.yaml` — never touching Argo CD by hand.
2. **k3s's own bundled Traefik is disabled** (`--k3s-arg "--disable=traefik@server:*"` at cluster-creation time), and this repo installs its own Traefik through Argo CD instead (see [[Local-Traefik-Ingress]]). This keeps ingress GitOps-managed like everything else, rather than having one piece of the stack (ingress) exist outside the app-of-apps tree and be invisible to Argo CD.
3. **Monitoring is 5 separate Applications**, not 1 — originally 5 releases of the same chart, now 3 (`prometheus-operator`, `prometheus`, `alertmanager`, all `kube-prometheus-stack`) plus 2 independent charts (`grafana` standalone, `loki-stack`). This was a deliberate split (see [[Local-Monitoring-Project]]) so each piece can be reasoned about, synced, and scaled independently. It wasn't free — see "The cost of splitting monitoring" below.
4. **Dev and prod share one base** (`runtime/base/`) and differ only through Kustomize overlays (`runtime/dev/`, `runtime/prod/`) — image tag, namespace, and (deliberately, after a real incident) nothing about the Kafka cluster topology itself. See [[Local-Splitwise-Environments]] for why that last part matters.
5. **Secrets are encrypted in Git with SOPS + age (via KSOPS), not a hosted secrets manager or a self-hosted Vault.** See "Why SOPS/KSOPS instead of a secrets manager" below.

## The cost of splitting monitoring into 5 Applications

The split (see [[Local-Monitoring-Project]]) bought real independence — each of Prometheus, Alertmanager, Grafana, etc. syncs, scales, and fails on its own instead of one shared blast radius. That benefit had actual, measured costs:

- **`argocd-repo-server` renders the full `kube-prometheus-stack` chart once per release using it**, every time any of those Applications syncs — even though most of those releases have almost everything in that chart disabled via `*.enabled: false`, the repo-server still has to template the whole chart to produce that "mostly nothing" output. This is exactly what pushed repo-server's memory usage past its original limit and caused repeat `OOMKilled` crashes — its memory limit had to be raised specifically because of this (`128Mi` → `1536Mi` over the course of this project). This was originally paid 5 times (Grafana was a 4th toggle-only `kube-prometheus-stack` release too); moving Grafana to the standalone `grafana/grafana` chart (see [[Local-Grafana]]) cut that to 3 — confirmed via `helm template`, Grafana's own render dropped from thousands of lines to 483.
- **Cross-release wiring has to be done by hand, and the chart doesn't make that obvious.** A single-release install gets Grafana → Prometheus → Alertmanager wiring, and CRD/control-plane-resource toggles, for free from the chart's own defaults. Splitting into separate releases means every one of those cross-cutting connections (Grafana's datasource URLs, Prometheus's Alertmanager target, PodMonitor/ServiceMonitor discovery scope, the `kube-system` control-plane proxy resources) silently breaks unless re-specified per release — and the chart's defaults fail *quietly*, not with an error. Every issue listed on [[Local-Monitoring-Project]] is a direct consequence of this. Moving Grafana to a standalone chart didn't just reduce render cost — it eliminated its entire category of wiring bug (no more auto-generated datasource assuming same-release colocation), since the standalone chart has no such convenience layer to fight in the first place.
- **More moving parts to keep in sync-wave order.** A single Application has no ordering problem; 5 Applications need explicit `sync-wave` values so the CRDs/operator land before anything that depends on them.

None of this means the split was the wrong call for this project — being able to reason about "is Grafana healthy" independently of "is Prometheus healthy" is a real, valuable property, and it's the more realistic pattern for how you'd actually operate this in a team setting. It's just not free, and the price is paid in repo-server load and a longer list of things that have to be wired back together by hand — worth reducing where a component (like Grafana) turns out not to need the shared chart at all.

## Why SOPS/KSOPS instead of a secrets manager

This repo needs to store real secrets (Kafka credentials, app config) in Git in a way Argo CD can decrypt at sync time — that's a hard requirement of GitOps: the desired state, secrets included, has to live in the repo Argo CD watches. Two standard ways to solve that were deliberately ruled out for this project:

- **A hosted secrets manager** (AWS Secrets Manager, Doppler, 1Password, etc.) — costs money, and pulls in an external dependency + API credentials just to run a local sandbox. Not proportional to what this project needs.
- **A self-hosted HashiCorp Vault** — free, but is itself a whole piece of infrastructure: you'd need to deploy it, unseal it, configure auth backends and policies, and keep it running and healthy *before* it can even help bootstrap the rest of the cluster. That's a lot of operational surface for a single-operator local environment.

**What's used instead: [SOPS](https://github.com/getsops/sops) + [age](https://github.com/FiloSottile/age) + [KSOPS](https://github.com/viaduct-ai/kustomize-sops).** SOPS encrypts individual values inside a YAML/JSON file (not the whole file), so encrypted secrets can sit directly in Git as normal-looking, diffable files. `age` is the encryption backend — a single keypair, no CA, no server. KSOPS is a Kustomize plugin that transparently decrypts SOPS-encrypted resources during `kustomize build`, which is exactly what `argocd-repo-server` runs under the hood — so Argo CD decrypts secrets on the fly at sync time with zero app-level changes needed.

The only piece of infrastructure this actually requires is one Kubernetes `Secret` (`sops-age`) holding the private key, synced into the cluster once by `cluster_creation.sh` from a local key file (`~/.config/sops/age/keys.txt`) that never leaves your machine. No service to run, no accounts, no cost — the tradeoff is that key distribution is manual (you share the *public* key with any app repo that needs to encrypt secrets for this cluster) rather than handled by a central service, which is a fine tradeoff at this scale and a bad one at team scale.
