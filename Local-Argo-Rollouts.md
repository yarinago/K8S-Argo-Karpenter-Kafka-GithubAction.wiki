# Argo Rollouts

*Part of [[Local-Home]] — documents the local k3d environment.*

**Files:** `Environment/local/argocd/apps/infrastructure/argo-rollouts/argo-rollouts-application.yaml`, `Environment/local/argocd/values/argo-rollouts-values.yaml`

## Purpose

Installs the Argo Rollouts controller — the thing that makes `Rollout` a real Kubernetes resource with blue-green/canary semantics, instead of a plain `Deployment`. This is what the Splitwise producer and load generator use for deployments (see [[Local-Splitwise-Runtime-App]]). Also installs the Argo Rollouts **dashboard**, a small web UI for watching and promoting rollouts.

## Key values

- **`controller.resources`** — small (`64Mi`/`128Mi` limits): the controller itself is lightweight, it just watches `Rollout` objects and reconciles ReplicaSets/Services.
- **`dashboard.enabled: true`** + **`dashboard.ingress`** (`rollouts.localtest.me`) — the dashboard is the primary way to interact with in-flight rollouts locally: watch a blue-green rollout progress, and click promote/abort, without needing the `kubectl argo rollouts` CLI plugin installed.

## How this connects to Splitwise's blue-green setup

Both `splitwise-producer` and `splitwise-loadgen` are `Rollout` resources (not `Deployment`s) using the `blueGreen` strategy with `autoPromotionEnabled: false` — every new version requires a manual promote via the dashboard (or the `kubectl argo rollouts promote` CLI) before it receives live traffic. See [[Local-Splitwise-Runtime-App]] for the full mechanics of how the active/preview services work.

## Gotcha

The `kubectl argo rollouts` CLI plugin is **not installed by default** on a machine that just ran `cluster_creation.sh` — it's a separate `kubectl` plugin you install yourself (`kubectl krew install argo-rollouts`, or download the binary directly). The dashboard doesn't require it, but the CLI is more convenient for scripting promotions.
