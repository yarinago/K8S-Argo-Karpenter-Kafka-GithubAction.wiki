# Grafana

*Part of [[Local-Home]] → [[Local-Monitoring-Project]].*

**Files:** `Environment/local/argocd/apps/monitoring/grafana-application.yaml`, `Environment/local/argocd/values/grafana-values.yaml`, `Environment/local/argocd/apps/monitoring/grafana-extra/*`

## Purpose

Installs Grafana. Unlike [[Local-Prometheus]] and [[Local-Alertmanager]], Grafana has **no dependency on the Prometheus Operator's CRDs** — it doesn't create any custom resources itself, it just needs a URL to talk to Prometheus/Alertmanager/Loki over HTTP. `sync-wave: "0"`, self-contained.

## Key values

- **`grafana.ini.auth.anonymous`** — anonymous access enabled, `org_role: Viewer`, login form disabled. This is a local-convenience decision: no credentials needed to view dashboards. Would be a real security problem in any shared/production environment.
- **`ingress`** annotations `ignore-healthcheck`/`ignore-default-links` — Grafana's own health endpoint doesn't play perfectly with how Argo CD probes ingress health locally; these annotations tell Argo CD to trust its own link config instead of guessing.
- **`sidecar.dashboards`/`sidecar.datasources`** — Grafana runs a `k8s-sidecar` container that watches for ConfigMaps labeled `grafana_dashboard: "1"` / `grafana_datasource: "1"` across all namespaces (`searchNamespace: ALL`) and auto-mounts them as provisioned dashboards/datasources. This is how `grafana-extra/` (below) gets picked up without a Grafana restart.
- **`additionalDataSources`** — currently just Loki (`http://loki:3100`), added directly via chart values rather than through the sidecar mechanism.
- **`sidecar.datasources.url` / `sidecar.datasources.alertmanager.url`** — **the fix for a real chart limitation.** The chart *always* auto-generates "Prometheus" and "Alertmanager" datasources assuming those components live in this same Helm release, defaulting their URLs to `{this-release-name}-kube-prometheus-st-*`. Since they're separate releases here ([[Local-Prometheus]], [[Local-Alertmanager]]), those default URLs resolve to nothing. These two fields are the chart's own supported override mechanism for exactly this — confirmed by pulling the chart's `templates/grafana/configmaps-datasources.yaml` and reading the template logic directly, not guessed. (An earlier attempt tried overriding by duplicating the datasource entry with a matching `uid` in `additionalDataSources` — that does **not** work; Grafana's file provisioning keeps the *first* entry for a duplicate `uid`, not the last.)

## `grafana-extra/` — raw manifests this Application also deploys

- **`grafana-splitwise-kafka-dashboard.yaml`** — a ConfigMap wrapping the full "Splitwise Kafka Observability" dashboard JSON. Panels: broker count, under-replicated partitions, consumer group members, message throughput, consumer lag (by topic/partition), topic offsets, in-sync replica count, pod restarts, CPU/memory usage (per-pod, using already-scraped cAdvisor metrics), and a Loki log panel — all scoped by a dashboard-level `$namespace` template variable (`splitwise-dev` / `splitwise`) so one dashboard covers both environments.
- **`grafana-datasource-loki.yaml`** — a ConfigMap defining a Loki datasource. **Deliberately not wired into `kustomization.yaml`'s `resources:` list** — it's redundant with the `additionalDataSources` Loki entry in chart values above, kept in the repo as a reference but not actually applied. Worth knowing so you don't wonder why editing this file has no effect.
