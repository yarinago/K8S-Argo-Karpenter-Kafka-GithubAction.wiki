# Splitwise Runtime — App Workloads

*Part of [[Local-Home]] → [[Local-Splitwise-Project]].*

**Files:** `producer-rollout.yaml`, `producer-rollout-services.yaml`, `producer-podmonitor.yaml`, `loadgen-rollout.yaml`, `loadgen-rollout-services.yaml`, `runtime-podmonitor.yaml`, `kafka-ui.yaml` (all under `Environment/local/argocd/apps/splitwise/runtime/base/`)

## `producer-rollout.yaml` — the Kafka producer, as a blue-green `Rollout`

Not a plain `Deployment` — an Argo Rollouts `Rollout` (see [[Local-Argo-Rollouts]]) using the `blueGreen` strategy:

```yaml
strategy:
  blueGreen:
    activeService: splitwise-producer-active
    previewService: splitwise-producer-preview
    autoPromotionEnabled: false
    previewReplicaCount: 1
    scaleDownDelaySeconds: 30
```

`autoPromotionEnabled: false` means every new version stops as an unpromoted "preview" until manually promoted (dashboard or CLI) — the old version keeps serving `active` traffic untouched the whole time. `revisionHistoryLimit: 3` (base default; prod overrides to 10 — see [[Local-Splitwise-Environments]]).

Runs as `APP_MODE=producer`, reads Kafka connection info from a `ConfigMap`/`Secret` (`splitwise-export-config`/`-secrets`), exposes metrics on port 9090. Hardened pod security context throughout this repo's workloads: non-root (`runAsUser: 10001`), read-only root filesystem, all capabilities dropped, no privilege escalation.

## `producer-rollout-services.yaml`

Two plain `Service`s, both selecting the same pod labels — `splitwise-producer-active` and `splitwise-producer-preview`. The Rollout controller flips which ReplicaSet each service's endpoints point at; the Service objects themselves never change.

## `producer-podmonitor.yaml`

A `PodMonitor` on `component: producer` pods, scraping `/metrics` every 30s. Carries `release: monitoring` — a legacy label from before the monitoring split (see [[Local-Monitoring-Project]]); harmless now since Prometheus's selectors are set to match everything (`{}`) regardless of this label.

## `loadgen-rollout.yaml` / `loadgen-rollout-services.yaml`

Same blue-green pattern as the producer, but **`replicas: 0`** by default — this is a synthetic load generator (`APP_MODE=loadgen`, configurable messages/sec and payload size via env vars), scaled to zero unless someone deliberately turns it on to generate demo/test traffic. No `previewReplicaCount` set, so preview also defaults to 0 replicas until you manually scale something up.

## `runtime-podmonitor.yaml`

A `PodMonitor` on `component: runtime` pods (the app repo's own consumer/web process, not something defined in this repo) with **two** scrape endpoints — `http` and `con-metrics` — since that process apparently exposes metrics on two separate ports.

## `kafka-ui.yaml`

A plain `Deployment` + `Service` (not a Rollout — no blue-green needed for a debugging tool) running [kafbat/kafka-ui](https://github.com/kafbat/kafka-ui), a web UI for browsing topics/consumer groups/messages. Points at `splitwise-kafka-kafka-bootstrap:9092`. Exposed via environment-specific ingress — see [[Local-Splitwise-Environments]].

## Note: two orphaned files in this directory

`producer-deployment.yaml` and `loadgen-deployment.yaml` also exist in `runtime/base/` but are **not referenced** by `kustomization.yaml` — leftovers from before the migration to Argo Rollouts. Harmless (Kustomize/Argo CD never touches them), but worth knowing they're dead weight if you're looking for "the" producer manifest and find two.
