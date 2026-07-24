# Local Environment (k3d) — Documentation Home

> **Scope note:** every page under the `Local-*` prefix documents **`Environment/local/`** — the k3d + Argo CD GitOps stack that runs entirely on your machine. It does **not** cover `Environment/aws/` (the Terraform/EKS/Karpenter work), which will get its own separate set of wiki pages once that's built out. If you're looking for cloud infrastructure docs, this isn't it yet.

## What this environment is

A local, disposable Kubernetes platform built with [k3d](https://k3d.io/) (k3s-in-Docker) that bootstraps Argo CD and then lets Argo CD manage everything else via the app-of-apps GitOps pattern. One command (`./Environment/local/cluster_creation.sh`) takes you from nothing to a fully synced platform: ingress, Kafka, monitoring, and the Splitwise demo application.

Nothing in this environment is applied by hand except the very first bootstrap step. After that, all changes flow through Git — you edit a YAML file, commit, push, and Argo CD reconciles the cluster to match.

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
2. **Monitoring is 5 separate Helm releases of the same chart**, not 1. This was a deliberate split (see [[Local-Monitoring-Project]]) so each piece (Prometheus, Alertmanager, Grafana...) can be reasoned about, synced, and scaled independently — but it came with real gotchas around cross-release wiring that are documented where they apply.
3. **Dev and prod share one base** (`runtime/base/`) and differ only through Kustomize overlays (`runtime/dev/`, `runtime/prod/`) — image tag, namespace, and (deliberately, after a real incident) nothing about the Kafka cluster topology itself. See [[Local-Splitwise-Environments]] for why that last part matters.
