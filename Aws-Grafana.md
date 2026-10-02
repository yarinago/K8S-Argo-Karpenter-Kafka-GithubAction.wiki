# Grafana

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment. See [[Aws-Monitoring-Project]] for why monitoring is split into 5 Applications.*

**Files:** `Environment/aws/argocd/apps/dev/monitoring/grafana-application.yaml`, `Environment/aws/argocd/values/grafana-values-dev.yaml`, `Environment/resources/monitoring/grafana-extra/`

## Purpose

Standalone `grafana/grafana` chart, not the `kube-prometheus-stack` bundled one — same reasoning as [[Local-Grafana]] (cuts repo-server's per-sync render cost, and eliminates the auto-datasource-assumes-same-release-colocation wiring bug entirely, since the standalone chart has no such convenience layer to fight in the first place). ALB-backed Ingress at `grafana-dev.<domain>`.

## Key values

```yaml
grafana.ini:
  auth.anonymous:
    enabled: true
    org_role: Viewer
  auth:
    disable_login_form: true
```

Anonymous Viewer access, no login form — reasonable for a disposable demo/dev environment, not something to carry into a real multi-tenant setup.

**Explicit datasources, same as local**, because the standalone chart has no auto-wiring for a same-release Prometheus/Alertmanager and there isn't one here anyway:

```yaml
datasources:
  datasources.yaml:
    datasources:
      - { name: Prometheus, type: prometheus, url: http://prometheus-kube-prometheus-prometheus.infrastructure:9090/, isDefault: true }
      - { name: Alertmanager, type: alertmanager, url: http://alertmanager-kube-promethe-alertmanager.infrastructure:9093/ }
      - { name: Loki, type: loki, url: http://loki:3100 }
sidecar:
  dashboards:
    enabled: true
    label: grafana_dashboard
    labelValue: "1"
    searchNamespace: ALL
```

Service names are identical to local's — same chart, same Helm release names, regardless of which cluster.

## The "Splitwise Kafka Observability" dashboard

`Environment/resources/monitoring/grafana-extra/grafana-splitwise-kafka-dashboard.yaml` — auto-provisioned via the sidecar's label-based discovery (`grafana_dashboard: "1"`), shared between local and AWS. 16 panels: Kafka brokers online, under-replicated partitions, consumer group members/lag (by topic and by partition), topic partition offsets and in-sync replica counts, pod restarts, CPU/memory usage, and three app-level panels (`splitwise_http_requests_total`, request latency p95, error rate) sourced from the Splitwise app's own Prometheus metrics, plus a Loki log panel.

**A panel showing zero isn't necessarily a broken dashboard** — every one of these panels queries real, live metric names (verified directly against Prometheus's `/api/v1/query`, not just assumed from the dashboard JSON). A panel reading zero most often means the underlying data genuinely doesn't exist right now (an empty Kafka topic, an idle consumer group) rather than a misconfigured query. Check the data's actual existence (e.g. `kafka-consumer-groups.sh --describe`) before assuming the dashboard itself needs fixing.

## Gotcha: a panel's `consumergroup=` label is hardcoded

The "Consumer Group Members" and "Consumer Lag" panels filter on `consumergroup="splitwise-dashboard-materializer"` specifically. If the app's actual `KAFKA_GROUP_ID` is ever temporarily overridden (see [[Aws-Splitwise-Runtime-App]]'s stranded-offset incident), these two panels will show zero/empty even though the consumer is healthy and actively consuming — they're watching the wrong group name, not reporting a real problem.
