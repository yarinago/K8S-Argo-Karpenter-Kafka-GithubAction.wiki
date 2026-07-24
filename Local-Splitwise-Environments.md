# Splitwise — Dev vs Prod Environments

*Part of [[Local-Home]] → [[Local-Splitwise-Project]].*

**Files:** `Environment/local/argocd/apps/splitwise/runtime/base/kustomization.yaml`, `runtime/dev/kustomization.yaml`, `runtime/prod/kustomization.yaml`, `runtime/dev/kafka-ui-ingress.yaml`, `runtime/prod/kafka-ui-ingress.yaml`

## Purpose

Standard Kustomize base/overlay pattern: `runtime/base/` defines every resource ([[Local-Splitwise-Runtime-Kafka]], [[Local-Splitwise-Runtime-App]]) once; `runtime/dev/` and `runtime/prod/` each reference `../base` and layer environment-specific differences on top.

## What actually differs between dev and prod today

| | dev | prod |
|---|---|---|
| `namespace` | `splitwise-dev` | `splitwise` |
| App image tag | `latest` | `prod` |
| `kafka-ui-ingress.yaml` host | `kafka-ui-dev.localtest.me` | `kafka-ui.localtest.me` |
| Rollout `revisionHistoryLimit` | `3` (base default, unpatched) | `10` (patched — see below) |
| Kafka topology | 3 brokers, RF=3 (base, unpatched) | 3 brokers, RF=3 (base, unpatched) |

Both overlays' `kustomization.yaml` follow the same shape: `namespace:`, `resources: [../base, kafka-ui-ingress.yaml]`, and an `images:` block rewriting the app image tag.

## `revisionHistoryLimit` — an example of the intended patch pattern

Prod patches both Rollouts up from the base default of 3 to 10, via a JSON6902 patch in `prod/kustomization.yaml`:

```yaml
patches:
  - target:
      kind: Rollout
      name: splitwise-producer
    patch: |-
      - op: replace
        path: /spec/revisionHistoryLimit
        value: 10
  - target:
      kind: Rollout
      name: splitwise-loadgen
    patch: |-
      - op: replace
        path: /spec/revisionHistoryLimit
        value: 10
```

Reasoning: prod wants deeper rollback history (5–10 old ReplicaSets kept around); dev is disposable and fast-moving, so the lower base default (3) is fine there without needing its own override.

## Why Kafka topology is *not* currently differentiated (a real incident, not a design choice)

It would be reasonable to expect dev to run a cheaper, single-broker Kafka while prod keeps 3 — and a JSON6902 patch for exactly that (`KafkaNodePool.spec.replicas: 1`, plus matching replication-factor config, plus the topic's own `replicas`) was written and briefly deployed to `dev/kustomization.yaml`.

**It broke the live dev cluster.** See the Gotcha in [[Local-Splitwise-Runtime-Kafka]] for the mechanics — in short, Strimzi doesn't support shrinking replication factor on an existing topic, and the recovery attempt (delete+recreate the topic) caused a partition to lose its leader entirely when a broker was removed mid-reassignment. The patch was reverted and dev was manually repaired back to a healthy 3-broker state.

**If you want single-broker dev Kafka**, the pattern above (a `patches:` block in `dev/kustomization.yaml`, same shape as the `revisionHistoryLimit` example) is still the right *mechanism* — Kustomize per-env patching works fine for this. The lesson was specifically about **migrating a live cluster in place**: don't apply that kind of patch to a cluster that already has a broker count/replication factor baked into existing topics. Set it up as a fresh cluster/topic from the start instead, or accept the topic-recreation disruption deliberately (dev data is disposable — the disruption itself is fine, it's the *mid-flight broker removal* that caused the actual outage).
