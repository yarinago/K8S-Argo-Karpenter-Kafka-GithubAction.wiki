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

A `PodMonitor` on `component: runtime` pods with **two** scrape endpoints — `http` and `con-metrics`. This pod isn't defined in this repo at all: it comes from the `splitwise-household-expenses` app repo's own `k8s/base/deployment.yaml` (dev tracks its `feature/add-logs-to-splitwise-and-kafka` branch — see the ApplicationSet's `sources` in [[Local-Splitwise-Environments]]), and it's a **two-container** pod, not one:

- **`web`** container (port `http`, 8080) — the Flask dashboard, serving `/`, `/tables`, `/api/dashboard`, plus `/metrics`, `/healthz`, `/readyz`. As of the app's `splitwise_http_requests_total` / `splitwise_http_request_duration_seconds` metrics (added to close the last Milestone 4 gap — no HTTP-level SLI data existed before this), this endpoint also exposes request-rate, latency, and status-code data per route.
- **`consumer`** container (port `con-metrics`, 9090) — a separate process (`APP_MODE=consumer`) that reads `splitwise.expenses.v1` off Kafka and materializes it into a shared SQLite read-model (`SPLITWISE_READ_MODEL_DB`, mounted via a PVC both containers share) so the web container never talks to the Splitwise API or Kafka directly — it just reads the local file.

Both containers also share the pod's `app.kubernetes.io/component: runtime` label, which is what makes this single PodMonitor scrape both ports on the same pod instead of needing two separate PodMonitors.

**Caveat:** the app repo's `main` branch (what *prod* tracks) predates all of this — no `consumer` container, no Kafka wiring, no `/metrics` endpoint at all. The SLI panels on the Grafana dashboard (see [[Local-Grafana]]) will show real data for `splitwise-dev` and stay empty for `splitwise` (prod) until that feature work is promoted to `main`.

## `kafka-ui.yaml`

A plain `Deployment` + `Service` (not a Rollout — no blue-green needed for a debugging tool) running [kafbat/kafka-ui](https://github.com/kafbat/kafka-ui), a web UI for browsing topics/consumer groups/messages. Points at `splitwise-kafka-kafka-bootstrap:9092`. Exposed via environment-specific ingress — see [[Local-Splitwise-Environments]].
