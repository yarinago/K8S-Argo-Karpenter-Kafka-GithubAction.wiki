# Prometheus Operator

*Part of [[Local-Home]] → [[Local-Monitoring-Project]].*

**Files:** `Environment/local/argocd/apps/monitoring/prometheus-operator-application.yaml`, `Environment/local/argocd/values/prometheus-operator-values.yaml`

## Purpose

The narrowest of the 5 monitoring Applications: installs **only** the `kube-prometheus-stack` chart's CRDs (`Prometheus`, `Alertmanager`, `ServiceMonitor`, `PodMonitor`, `PrometheusRule`, etc.) and the Prometheus Operator deployment that reconciles them. Nothing else. `sync-wave: "-1"` — must land before [[Local-Prometheus]] and [[Local-Alertmanager]], which create instances of those CRDs.

## Key values

- **`crds.enabled: true`** — the only one of the 5 monitoring releases with this set. Every sibling release has it `false`, specifically to avoid two Helm releases both claiming ownership of the same cluster-scoped CRD objects.
- **`prometheusOperator.enabled: true`**, everything else (`prometheus`, `alertmanager`, `grafana`, `kubeStateMetrics`, `nodeExporter`) `false`.
- **The five `kube*`/`coreDns` control-plane toggles, all `false`** (`kubeControllerManager`, `kubeEtcd`, `kubeScheduler`, `kubeProxy`, `coreDns`) — see the [[Local-Monitoring-Project]] gotcha list for why: these fire independent of the main enable flags and try to create resources in `kube-system`, which this project's `monitoring` AppProject doesn't permit.

## `ignoreDifferences`

Ignores `Secret/prometheus-operator-kube-p-admission`'s `/data` field — the admission webhook's Job regenerates this secret's cert material on every run, which would otherwise show as permanent drift. Note the resource name: the chart truncates `kube-prometheus` to `kube-p` in generated names — confirmed against the actual deployed resource, not guessed (an earlier version of this `ignoreDifferences` entry had the wrong, un-truncated name and silently matched nothing).
