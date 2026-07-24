# Monitoring Project

*Part of [[Local-Home]] — documents the local k3d environment.*

**Files:** `Environment/local/argocd/apps/monitoring/monitoring-project.yaml`, `Environment/local/argocd/apps/monitoring/kustomization.yaml`

## Purpose

`monitoring-project.yaml` is a dedicated Argo CD `AppProject`, scoping 5 separate Applications: [[Local-Prometheus-Operator]], [[Local-Prometheus]], [[Local-Alertmanager]], [[Local-Grafana]], [[Local-Loki]]. All 5 install from the **same underlying `kube-prometheus-stack` Helm chart** (except Loki, which uses `loki-stack`) — they were originally one single Application/Helm release, and were deliberately split apart.

## Why split one chart into 5 releases

The original setup was one Argo CD Application installing `kube-prometheus-stack` with everything (operator, Prometheus, Alertmanager, Grafana, kube-state-metrics, node-exporter) enabled in a single Helm release. That meant you could never sync, scale, or reason about any one piece independently — a Grafana change and a Prometheus change were the same blast radius. The split gives each service its own sync lifecycle, at the cost of needing to explicitly wire the pieces back together (see the Gotchas section — this cost was significant and is the reason several other pages in this wiki exist).

**How the split works technically:** each Application installs the *same* `kube-prometheus-stack` chart as its own Helm release (distinct `releaseName`), with every sibling component's `*.enabled` flag set `false` except the one it owns. `crds.enabled: true` only in `prometheus-operator`'s values — everywhere else it's `false`, so only one release ever installs the CRDs (two releases both trying to own the same CRDs causes ownership conflicts).

## AppProject key fields

- **`sourceRepos`**: the `prometheus-community` and `grafana` Helm repos, plus this GitOps repo (for values files and raw extra manifests).
- **`destinations`**: scoped to the `infrastructure` namespace only — tighter than the wide-open `argocd-bootstrap` project these apps used to share.
- **`sync-wave: "-2"`** — must exist before any of the 5 Applications that reference `project: monitoring`.

## Sync ordering across the 5 apps

```
prometheus-operator   sync-wave -1   (CRDs + operator — must land first)
prometheus            sync-wave  0   (needs the operator's CRDs to create its Prometheus CR)
alertmanager          sync-wave  0   (needs the operator's CRDs to create its Alertmanager CR)
grafana               sync-wave  0   (no CRD dependency — self-contained)
loki                  sync-wave  1   (unchanged from before the split)
```

## Gotchas (this is where the real incident history lives)

These are the actual problems hit while doing this split, kept here because they're non-obvious chart behaviors that will bite again if this pattern is reused elsewhere:

1. **`{}` selectors are silently ignored.** `podMonitorSelector: {}` / `serviceMonitorSelector: {}` / `ruleSelector: {}` look like "match everything," but an empty map is *falsy* in the chart's Go templates. The chart's `{{- if .Values...selector }}` check skips the override entirely and falls back to `*SelectorNilUsesHelmValues: true` (the default), which restricts discovery to resources labeled `release: <this-release-name>`. Fix: explicitly set `podMonitorSelectorNilUsesHelmValues: false` (and the equivalent for serviceMonitor/rule/probe/scrapeConfig) — see [[Local-Prometheus]]. Without this, an entire other repo's PodMonitors (Splitwise's) were invisible to Prometheus with no error anywhere.
2. **Grafana's built-in "Prometheus"/"Alertmanager" datasources assume same-release colocation.** The chart always generates datasources pointing at `{grafana-release-name}-kube-prometheus-st-*`, regardless of whether `prometheus.enabled`/`alertmanager.enabled` are true in that release. Since they're separate releases here, those URLs point nowhere. Fix: the chart provides explicit overrides for exactly this (`grafana.sidecar.datasources.url`, `.alertmanager.url`) — see [[Local-Grafana]].
3. **Prometheus doesn't auto-discover Alertmanager either**, for the same reason — the chart only populates `Prometheus.spec.alerting.alertmanagers` when `alertmanager.enabled: true` in that same release. Fix: `prometheus.prometheusSpec.alertingEndpoints`, set explicitly — see [[Local-Prometheus]].
4. **kube-system control-plane proxy resources fire regardless of your enable flags.** The chart tries to create Service/ServiceMonitor proxies for `kube-controller-manager`/`kube-scheduler`/`kube-proxy`/`coredns`/`kube-etcd` in `kube-system`, independent of the `prometheus`/`alertmanager`/`grafana` toggles. The `monitoring` AppProject doesn't permit `kube-system` as a destination (the old shared project did, which is why this never surfaced before the split) — and k3d doesn't expose these as real scrape targets anyway. Fixed by explicitly disabling each of these five sub-components in every values file.
5. **None of this was verifiable by guessing.** Every fix above was confirmed by pulling the actual chart source onto the live `argocd-repo-server` pod (`helm pull ... --untar`) and reading the template logic directly, then test-rendering the values file with `helm template` before pushing — the repo-server's own `helm` binary is the only reliable oracle for "what will this chart actually do," since chart documentation doesn't cover multi-release-split scenarios.
