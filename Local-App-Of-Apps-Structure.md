# App-of-Apps Structure

*Part of [[Local-Home]] — documents the local k3d environment.*

**Files:** `Environment/local/argocd/apps/kustomization.yaml`, `Environment/local/argocd/apps/infrastructure/kustomization.yaml`, `Environment/local/argocd/apps/monitoring/kustomization.yaml`, `Environment/local/argocd/apps/splitwise/kustomization.yaml`

## Purpose

This is the mechanism that makes the whole platform self-assembling. Argo CD's root Application (`argocd-bootstrap-root`, created by `cluster_creation.sh`) points at exactly one path: `Environment/local/argocd/apps`. Everything under that path is a **Kustomize tree**, not a flat list of manifests — and Kustomize's `resources:` field can point at directories, which is what lets this fan out.

## How the fan-out works

```
apps/kustomization.yaml                    (root: resources: [infrastructure, monitoring, splitwise])
  ├─ infrastructure/kustomization.yaml      (resources: [argo-cd/*, network/*, kafka/*, argo-rollouts/*])
  ├─ monitoring/kustomization.yaml          (resources: [monitoring-project.yaml, *-application.yaml])
  └─ splitwise/kustomization.yaml           (resources: [project, applicationset])
```

`kubectl kustomize` (which is exactly what `argocd-repo-server` runs under the hood) walks this tree and flattens it into one big list of raw manifests — mostly Argo CD `Application` and `AppProject` objects, plus a couple of `ApplicationSet`s. Argo CD then applies that whole list. Every `Application` object in that list becomes its own independent sync unit, watched and reconciled separately from then on.

**Practical consequence:** adding a new platform component is: write its `Application` manifest, add one line to the nearest `kustomization.yaml`, commit, push. You never touch Argo CD directly — the root app's own sync (which has `automated: {prune: true, selfHeal: true}`) picks up the new child Application and creates it.

## Why three top-level directories

- **`infrastructure/`** — ingress, Kafka operator, Argo Rollouts, and Argo CD's own bootstrap project/self-access app. The "platform plumbing" that everything else depends on.
- **`monitoring/`** — its own `AppProject`, deliberately separated from `infrastructure` (see [[Local-Monitoring-Project]] for why).
- **`splitwise/`** — the demo application's `AppProject` + `ApplicationSet`, deliberately separated again so it has its own scoped permissions (see [[Local-Splitwise-Project]]).

## Gotcha: this tree is itself Helm-values-adjacent

Several child Applications are **multi-source**: one source is an upstream Helm chart, a second source is *this same repo* purely so its `$values` reference can pull a values file from `Environment/local/argocd/values/`. If you rename or move a values file, you have to update the `Application` manifest's `valueFiles:` path too — Kustomize won't catch that for you, and the failure mode is a repo-server error about a missing file, not a Kustomize build error.
