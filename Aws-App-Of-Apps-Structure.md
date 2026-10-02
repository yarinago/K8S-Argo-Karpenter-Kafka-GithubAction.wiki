# App-of-Apps Structure

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment.*

**Files:** `Environment/aws/argocd/apps/dev/kustomization.yaml`, `Environment/aws/argocd/apps/prod/kustomization.yaml`, `Environment/aws/argocd/apps/dev/splitwise/app/kustomization.yaml`

## Purpose

Same mechanism as [[Local-App-Of-Apps-Structure]]: Argo CD's root Application (created by `02-platform`, see [[Aws-ArgoCD-Install]]) points at exactly one path — `Environment/aws/argocd/apps/<env>` — and that path is a Kustomize tree whose `resources:` fan out into every other Application.

```
apps/dev/kustomization.yaml       (resources: [kafka, splitwise, monitoring, argo-rollouts, metrics-server])
  ├─ kafka/                       Strimzi operator
  ├─ splitwise/app/               the web/consumer Deployment — see below
  ├─ splitwise/runtime/           Kafka cluster + producer/loadgen Rollouts
  ├─ monitoring/                  see [[Aws-Monitoring-Project]]
  ├─ argo-rollouts/               see [[Aws-Argo-Rollouts]]
  └─ metrics-server/              required for any HPA to read CPU/memory at all
```

`prod`'s tree is intentionally smaller right now — `kafka` and `splitwise/runtime` only, no `app`, `monitoring`, or `argo-rollouts` yet.

Infrastructure controllers that have to exist *before* Argo CD does (Karpenter, the ALB controller, `external-dns`, External Secrets) are Terraform-managed in `02-platform`, not Argo CD Applications here — same split as local keeping Traefik GitOps-managed vs. this environment's infra controllers being pre-Argo-CD by necessity.

## The remote-URL pattern (AWS-specific, not in local)

`splitwise/app/kustomization.yaml` pulls `deployment.yaml`/`service.yaml`/`pvc.yaml`/`service-monitor.yaml` straight from the **app repo's** `k8s/base/` by raw GitHub URL:

```yaml
resources:
  - https://raw.githubusercontent.com/yarinago/splitwise-household-expenses/main/k8s/base/deployment.yaml
  - https://raw.githubusercontent.com/yarinago/splitwise-household-expenses/main/k8s/base/service.yaml
  - https://raw.githubusercontent.com/yarinago/splitwise-household-expenses/main/k8s/base/pvc.yaml
  - https://raw.githubusercontent.com/yarinago/splitwise-household-expenses/main/k8s/base/service-monitor.yaml
  - configmap.yaml
  - external-secret.yaml
  - ingress.yaml
patches:
  - target: {kind: Deployment, name: splitwise-export}
    patch: |- # fsGroup: 10001, readinessProbe -> /healthz
```

Kustomize's default security sandbox blocks referencing individual files *outside* this directory's own tree — the local-path version of this failed live with `file is not in or below` the build root. A raw URL isn't a local path at all, so it isn't subject to that restriction. This also means the app repo's own `k8s/base/kustomization.yaml` (and its KSOPS generator for an encrypted `configmap.yaml`, which this cluster has no KSOPS installed to run) is never invoked — only these four plain, self-contained files are ever touched, with two local `patches:` layered on top for things that are infra-environment concerns, not app concerns (pod-level `fsGroup` for a freshly-provisioned volume, and which readiness endpoint Kubernetes should actually gate traffic on).

## Gotcha: the raw-URL pin is to `main`, not `develop`

This bit live, twice. Pushing a fix to the app repo's `develop` branch has **zero effect** on what Argo CD actually deploys — the raw URLs are pinned to `main`. The fix has to land on `main` (merge `develop` into `main`, or push directly) before a hard-refresh + sync will pick it up. This is a real, repeatable trap if you're used to `develop` being the "live" branch from the app repo's own CI conventions (its image-tagging workflow treats `develop` as the one that publishes `:latest`, the opposite convention from this kustomization's `main` pin).

## Gotcha: Argo CD's own manifest cache can outlive a destructive live edit

A `kubectl patch`/`kubectl delete` against a resource Argo CD manages can get silently reverted by the next reconcile, *before* a manifest-cache-affecting change (like a new commit to the pinned branch, above) has actually been picked up. The safe sequence for "I need this Application to pick up a fresh commit before I touch its managed resources" is: hard-refresh first (`argocd.argoproj.io/refresh: hard` annotation), wait for it to actually re-render, *then* make the live change — not the other way around. Doing it in the wrong order was hit live: a PVC delete raced Argo's regular reconciliation loop, which recreated it from a stale cached manifest before the refresh had taken effect.
