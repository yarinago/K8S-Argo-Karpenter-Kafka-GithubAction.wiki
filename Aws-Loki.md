# Loki

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment. See [[Aws-Monitoring-Project]] for why monitoring is split into 5 Applications.*

**Files:** `Environment/aws/argocd/apps/dev/monitoring/loki-application.yaml`, `Environment/aws/argocd/values/loki-values-dev.yaml`

## Purpose

Log aggregation via the `loki-stack` chart (Loki + Promtail) — same role as [[Local-Loki]], with one deliberate difference: **persistent storage here, not ephemeral.**

```yaml
loki:
  persistence:
    enabled: true
    storageClassName: gp3
    size: 10Gi
  config:
    limits_config:
      retention_period: 720h   # 30 days (prod)
      retention_stream:
        - selector: '{namespace="splitwise-dev"}'
          priority: 1
          period: 168h          # 7 days for dev
```

Local uses ephemeral filesystem storage — losing all log history on every pod restart is an acceptable trade-off for a disposable k3d cluster. It isn't here: a real environment's log history has value worth paying `gp3` storage for, so this is the one piece of the monitoring stack where AWS deliberately diverges from local's defaults rather than just translating them.

## Promtail scope

```yaml
config:
  snippets:
    extraRelabelConfigs:
      - action: keep
        source_labels: [__meta_kubernetes_namespace]
        regex: "splitwise.*|infrastructure|argocd"
```

Scoped to just the namespaces this project actually cares about — not cluster-wide, which would include `kube-system` and Karpenter's own churn noise.

## Gotcha: don't let the chart's bundled Grafana wiring fight the standalone one

```yaml
grafana:
  enabled: false
  sidecar:
    datasources:
      enabled: false
```

The `loki-stack` chart can auto-generate its own Grafana datasource ConfigMap with `isDefault: true` — which conflicts with Prometheus's own `isDefault: true` from the standalone Grafana release (see [[Aws-Grafana]]). Both flags have to be explicitly disabled here; Loki is wired into Grafana through the explicit `datasources:` block in `grafana-values-dev.yaml` instead.
