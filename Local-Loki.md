# Loki

*Part of [[Local-Home]] → [[Local-Monitoring-Project]].*

**Files:** `Environment/local/argocd/apps/monitoring/loki-application.yaml`, `Environment/local/argocd/values/loki-values.yaml`

## Purpose

Installs Loki (log aggregation) and Promtail (the log-shipping agent) via the `loki-stack` chart — a different chart from the other 4 monitoring Applications, not another `kube-prometheus-stack` release. `sync-wave: "1"`, syncs after the others.

## Key values

- **`loki.persistence.enabled: false`** — ephemeral storage. Logs don't survive a Loki pod restart; acceptable for a local/demo environment, not for anything real.
- **`limits_config.retention_period: 720h` (30 days) globally**, with a **`retention_stream` override for `namespace="splitwise-dev"` set to `168h` (7 days)** — a real per-namespace retention policy, not just a comment. Dev logs age out faster than prod's.
- **`promtail.config.snippets.extraRelabelConfigs`** — keeps only logs from namespaces matching `splitwise.*|infrastructure|argocd`; everything else (kube-system noise, etc.) is dropped before ingestion, not just filtered at query time.
- **`promtail.config.snippets.pipelineStages`** — parses a `level` label (`TRACE|DEBUG|INFO|WARN|ERROR|FATAL|CRITICAL`) out of log lines via regex, which is what powers the "Log Level" filter dropdown on the Grafana dashboard.
- **`grafana.enabled: false`, `grafana.sidecar.datasources.enabled: false`** — this chart *can* install its own Grafana + auto-provision a Loki datasource, but that's explicitly turned off here since Grafana is a separate release ([[Local-Grafana]]) that already gets a Loki datasource through its own values.

## Gotcha

The comment in `loki-values.yaml` referencing "`monitoring-values.yaml`" as where the Loki datasource is added is **stale** — that file no longer exists after the monitoring split (see [[Local-Monitoring-Project]]). The actual current location is `grafana-values.yaml`'s `additionalDataSources` (see [[Local-Grafana]]). Worth fixing the comment if you're in this file anyway.
