# Grafana

*Part of [[Local-Home]] → [[Local-Monitoring-Project]].*

**Files:** `Environment/local/argocd/apps/monitoring/grafana-application.yaml`, `Environment/local/argocd/values/grafana-values.yaml`, `Environment/local/argocd/apps/monitoring/grafana-extra/*`

## Purpose

Installs Grafana from the **standalone `grafana/grafana` Helm chart** — not `kube-prometheus-stack`, unlike [[Local-Prometheus-Operator]], [[Local-Prometheus]], and [[Local-Alertmanager]]. Grafana has no dependency on the Prometheus Operator or its CRDs; it only needs URLs to talk to Prometheus/Alertmanager/Loki over HTTP. `sync-wave: "0"`, self-contained.

## Why the standalone chart, not another kube-prometheus-stack release

Grafana was *originally* a 4th toggle-only release of `kube-prometheus-stack`, matching the pattern used for the other 3 monitoring Applications (see [[Local-Monitoring-Project]]). That worked, but had a real, measurable cost with no offsetting benefit: `argocd-repo-server` renders the **entire** `kube-prometheus-stack` chart on every sync regardless of how many sub-components are toggled off, and Grafana doesn't use anything from that chart except its own subchart. Since `grafana/grafana` is the exact same upstream chart `kube-prometheus-stack` wraps internally, switching to it directly was a strictly-better move: same Grafana, same behavior, far less rendered YAML per sync.

Confirmed before switching (not guessed): pulled `grafana/grafana` chart version `10.5.15` onto the live `argocd-repo-server` pod, ran `helm template` against the new values file, and compared output to what `kube-prometheus-stack`'s embedded copy had been producing. Result: **483 lines rendered instead of thousands**, and every existing resource name (`Deployment/grafana`, `Service/grafana`, `Secret/grafana`, `ConfigMap/grafana`, RBAC, etc.) matched exactly — since both charts wrap the same upstream template set, this was a clean in-place cutover. The only resource left behind was the old auto-generated `grafana-kube-prometheus-st-grafana-datasource` ConfigMap (see below), which Argo's prune removed automatically on the next sync.

## Key values

- **`grafana.ini.auth.anonymous`** — anonymous access enabled, `org_role: Viewer`, login form disabled. This is a local-convenience decision: no credentials needed to view dashboards. Would be a real security problem in any shared/production environment.
- **`ingress`** annotations `ignore-healthcheck`/`ignore-default-links` — Grafana's own health endpoint doesn't play perfectly with how Argo CD probes ingress health locally; these annotations tell Argo CD to trust its own link config instead of guessing.
- **`sidecar.dashboards`** — Grafana runs a `k8s-sidecar` container that watches for ConfigMaps labeled `grafana_dashboard: "1"` across all namespaces (`searchNamespace: ALL`) and auto-mounts them as provisioned dashboards. This is how `grafana-extra/`'s dashboard ConfigMap (below) gets picked up without a Grafana restart.
- **`datasources`** — this is the biggest structural difference from the old `kube-prometheus-stack`-based setup. The standalone chart has **no auto-generated datasource of any kind** — that convenience (and its bugs) lived entirely in `kube-prometheus-stack`'s own wrapper template, not in the real upstream Grafana chart. All three datasources (Prometheus, Alertmanager, Loki) are now defined explicitly, inline, under `datasources.datasources\.yaml` — more YAML to maintain by hand, but nothing auto-generated to silently point at the wrong place. This is also no longer delivered via the sidecar mechanism (there's no `sidecar.datasources` block anymore) — it's baked directly into the main `grafana` ConfigMap and mounted at startup.

### What this replaced

Previously, `kube-prometheus-stack`'s own template always auto-generated "Prometheus"/"Alertmanager" datasources assuming those components lived in the *same* Helm release, defaulting their URLs to `{this-release-name}-kube-prometheus-st-*`. Since they were separate releases, those URLs resolved to nothing — fixed at the time via the chart's own override fields (`grafana.sidecar.datasources.url`, `.alertmanager.url`), confirmed by reading `templates/grafana/configmaps-datasources.yaml` directly rather than guessing. (An even earlier attempt tried overriding by duplicating the datasource entry with a matching `uid` in `additionalDataSources` — that did **not** work; Grafana's file provisioning keeps the *first* entry for a duplicate `uid`, not the last.) Moving to the standalone chart removed the whole class of problem rather than continuing to patch around it.

## `grafana-extra/` — raw manifests this Application also deploys

- **`grafana-splitwise-kafka-dashboard.yaml`** — a ConfigMap wrapping the full "Splitwise Kafka Observability" dashboard JSON. Panels: broker count, under-replicated partitions, consumer group members, message throughput, consumer lag (by topic/partition), topic offsets, in-sync replica count, pod restarts, CPU/memory usage (per-pod, using already-scraped cAdvisor metrics), three **app-level SLI panels** (below), and a Loki log panel — all scoped by a dashboard-level `$namespace` template variable (`splitwise-dev` / `splitwise`) so one dashboard covers both environments.

### App-level SLI panels (Web Requests/sec, Latency p95, Error Rate)

Added to close the one gap left in Milestone 4 — every other panel on this dashboard describes Kafka/infra health, not the web app's own request-serving behavior. These read two new metrics the app's `web` container now exports (see [[Local-Splitwise-Runtime-App]] for what changed there):

- `splitwise_http_requests_total{method, path, status}` — a counter, labeled by matched route (not raw URL, to keep cardinality bounded) and status code.
- `splitwise_http_request_duration_seconds{method, path}` — a histogram, same labels.

Both are populated via Flask `before_request`/`after_request` hooks, so every route gets covered for free without per-endpoint instrumentation.

**Gotcha hit while building this:** the pod is double-scraped — once by this repo's `runtime-podmonitor.yaml` (job `splitwise-dev/splitwise-runtime`), and once by a `ServiceMonitor` the app repo ships in its own `k8s/base/service-monitor.yaml` (job `splitwise-export`). Querying without a `job` filter would silently double every count. All three panels pin `job="splitwise-export"` to pick one series.

**Second gotcha:** the error-rate panel (`100 * 5xx-rate / total-rate`) went completely blank instead of showing `0%` when zero errors had ever occurred — dividing an empty vector (no `status="5.."` series exist yet) by anything yields *no result* in PromQL, not `0`. Fixed with `sum(rate(...) or vector(0))` on the numerator so the panel always renders a value.
- **`grafana-datasource-loki.yaml`** — a ConfigMap defining a Loki datasource via the sidecar-discovery pattern. **Deliberately not wired into `kustomization.yaml`'s `resources:` list**, and now doubly redundant: Loki is already defined directly in `grafana-values.yaml`'s `datasources` block above, and the sidecar-based datasource-discovery mechanism this file would need isn't even enabled anymore. Kept in the repo as a reference only.
