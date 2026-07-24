# Alertmanager

*Part of [[Local-Home]] → [[Local-Monitoring-Project]].*

**Files:** `Environment/local/argocd/apps/monitoring/alertmanager-application.yaml`, `Environment/local/argocd/values/alertmanager-values.yaml`

## Purpose

Installs Alertmanager. Depends on [[Local-Prometheus-Operator]]'s CRDs (it creates an `Alertmanager` custom resource); `sync-wave: "0"`, same tier as [[Local-Prometheus]] and [[Local-Grafana]].

## Key values

- **`alertmanagerSpec.replicas: 1`** — single instance; a real production Alertmanager typically runs ≥3 for gossip-based HA, not needed for a local sandbox.
- **`config.route.routes`** — two deliberate alert-silencing rules worth knowing about if you ever wonder "why isn't this alert showing up":
  - `Watchdog` (an always-firing heartbeat alert meant to confirm the alerting pipeline itself is alive) is routed to the `null` receiver so it doesn't clutter the UI.
  - `KubeControllerManagerDown|KubeProxyDown|KubeSchedulerDown` are also silenced — k3s doesn't expose these control-plane components as scrape targets at all, so these alerts would be permanent false positives on this cluster specifically. This wouldn't apply to a real multi-node cluster with visible control-plane components.
- **No receiver is actually configured** (`receivers: [{name: 'null'}]`) — this Alertmanager doesn't send anywhere (no Slack/email/PagerDuty). It's wired up for the demonstration of alert routing/inhibition logic, not real notification delivery.

## Gotcha: Prometheus has to be told this exists

Alertmanager doesn't pull alerts from Prometheus — Prometheus pushes to whatever's listed in its own `alerting.alertmanagers` config. That config is set in [[Local-Prometheus]]'s values (`prometheusSpec.alertingEndpoints`), not here. If Alertmanager is healthy but shows "no alerts found" even when something is clearly wrong, check that field first — it's the actual, once-real symptom that led to this being documented.
