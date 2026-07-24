# Prometheus

*Part of [[Local-Home]] → [[Local-Monitoring-Project]].*

**Files:** `Environment/local/argocd/apps/monitoring/prometheus-application.yaml`, `Environment/local/argocd/values/prometheus-values.yaml`, `Environment/local/argocd/apps/monitoring/prometheus-extra/*`

## Purpose

Installs Prometheus itself, plus `kube-state-metrics` and `node-exporter` (grouped here because they exist purely to be scraped by this Prometheus — not split into their own Applications to avoid over-fragmenting). Depends on [[Local-Prometheus-Operator]] having already installed the CRDs and operator; `sync-wave: "0"`.

## Key values

- **`crds.enabled: false`, `prometheusOperator.enabled: false`** — both come from the sibling release.
- **The five `*SelectorNilUsesHelmValues: false` flags** (`podMonitorSelectorNilUsesHelmValues`, `serviceMonitorSelectorNilUsesHelmValues`, `ruleSelectorNilUsesHelmValues`, `probeSelectorNilUsesHelmValues`, `scrapeConfigSelectorNilUsesHelmValues`) — **the single most important, least obvious setting in this whole monitoring stack.** Without these, the `podMonitorSelector: {}` etc. overrides just below them are silently ignored (empty maps are falsy in Go templates), and Prometheus only discovers resources labeled `release: prometheus`. This broke discovery of every PodMonitor/ServiceMonitor from the Splitwise app repo, which doesn't carry that label — see [[Local-Monitoring-Project]] for the full story.
- **`alertingEndpoints`** — explicitly points Prometheus at `alertmanager-kube-promethe-alertmanager.infrastructure:9093`. The chart only auto-wires this when `alertmanager.enabled: true` in the *same* release; since Alertmanager is a separate release here, this has to be set by hand or Prometheus fires alerts into a void (Alertmanager showing "no alerts found" even when things are actively broken was the symptom that surfaced this).
- **`resources`** — `512Mi`/`1536Mi` (raised from an original `256Mi`/`512Mi`). Correctly matching selectors to genuinely discover more scrape targets means Prometheus does more real work; the tighter original limit caused `OOMKilled` immediately after the selector fix landed.

## `prometheus-extra/` — raw manifests this Application also deploys

A second Kustomize-built source alongside the Helm chart, so this Application can own a couple of hand-written custom resources without a separate Application:
- **`argocd-servicemonitor.yaml`** — `ServiceMonitor`s for `argocd-application-controller` and `argocd-server`, so Argo CD's own sync/health/reconcile metrics get scraped.
- **`kafka-alert-rules.yaml`** — a `PrometheusRule` with Kafka consumer-lag/broker-health alerts plus general Kubernetes/Argo CD alert rules (pod crash-looping, pods not ready, high memory, Argo apps out-of-sync/unhealthy).

Both carry the label `release: prometheus` — this matters because, unlike the `{}` selector overrides above (which mean "match everything"), it keeps these resources correctly associated with this specific release for anyone inspecting labels later; it was also the original (now-redundant, since selectors are `{}`) mechanism these would have needed to be discovered under the chart's defaults.
