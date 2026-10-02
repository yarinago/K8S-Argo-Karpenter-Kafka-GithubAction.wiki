# Argo Rollouts

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment.*

**Files:** `Environment/aws/argocd/apps/dev/argo-rollouts/argo-rollouts-application.yaml`, `Environment/aws/argocd/values/argo-rollouts-values-dev.yaml`

## Purpose

Same controller + dashboard as [[Local-Argo-Rollouts]], same `sync-wave: "-1"` reasoning (Rollout custom resources created elsewhere need this controller's CRDs to exist first, or the whole consuming Application fails to sync, not just the offending resource). The dashboard is ALB-backed and reachable at `rollouts-dev.<domain>`.

## Gotcha: a large CRD can be permanently, falsely `OutOfSync` — and the obvious fix only half-works

`rollouts.argoproj.io` alone renders to ~586KB. `kubectl apply`'s client-side apply caps the `kubectl.kubernetes.io/last-applied-configuration` annotation it uses for diffing at 262144 bytes — past that, the annotation silently gets truncated, and Argo CD's diff sees drift that was never actually there. The Application sat permanently `OutOfSync` (while genuinely `Healthy` the whole time) as a result — confirmed live: these 5 CRDs were the *only* resources ever reported `OutOfSync`.

**The first fix tried, `ServerSideApply=true` as a sync option, only solved half the problem.** It correctly stopped using the size-limited annotation (confirmed via `managedFields` showing a single clean `argocd-controller Apply` entry, no stale client-side-apply manager) — but Argo CD still *predicted the diff* client-side by default, and that prediction doesn't account for fields the Kubernetes API server defaults in on apply. The CRDs stayed `OutOfSync` even though they were now being applied correctly.

**The actual fix** is a second, separate setting most people reach for `ServerSideApply` without realizing is independent:

```yaml
metadata:
  annotations:
    argocd.argoproj.io/compare-options: ServerSideDiff=true
```

This makes the API server compute the diff instead of Argo CD predicting it — which is what actually resolves the phantom drift. This is a documented, known Argo CD gap (see `argoproj/argo-cd` issues [#11106](https://github.com/argoproj/argo-cd/issues/11106) and [#11630](https://github.com/argoproj/argo-cd/issues/11630)), not something specific to this project's CRDs — any sufficiently large CRD hits the same two-step fix.
