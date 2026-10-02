# Prometheus

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment. See [[Aws-Monitoring-Project]] for why monitoring is split into 5 Applications.*

**Files:** `Environment/aws/argocd/apps/dev/monitoring/prometheus-application.yaml`, `Environment/aws/argocd/values/prometheus-values-dev.yaml`, `Environment/resources/monitoring/prometheus-extra/`

## Purpose

Metrics storage, scrape discovery, and alert rule evaluation — same [[Local-Prometheus]] role, exposed here through an ALB Ingress at `prometheus-dev.<domain>` instead of Traefik.

## Key values

- **`retention: 15d`**, not local's throwaway 2d — this is a real environment, and losing history on every pod restart isn't acceptable the way it was for a disposable k3d cluster.
- **`storageSpec.volumeClaimTemplate`** — `gp3`, `ReadWriteOnce`, 10Gi. See [[Aws-Storage]] for why this PVC in particular does *not* need `ReadWriteMany` the way the Splitwise app's does: Prometheus is a single StatefulSet replica with no concurrent-pod rolling-update deadlock to solve.
- **The same Go-template falsy-empty-map selector gotcha as local**: an empty `{}` selector is falsy in Helm's templating, so it silently restricts discovery to `release: prometheus`-labeled resources unless the `*SelectorNilUsesHelmValues` flags are explicitly set `false` alongside the empty selectors:
  ```yaml
  podMonitorSelectorNilUsesHelmValues: false
  serviceMonitorSelectorNilUsesHelmValues: false
  ruleSelectorNilUsesHelmValues: false
  podMonitorSelector: {}
  serviceMonitorSelector: {}
  ruleSelector: {}
  ```
- **`alertingEndpoints` points at Alertmanager explicitly** — the chart only auto-wires Prometheus → Alertmanager when they're the same release, and they're deliberately separate releases here, same as local.

## Custom alert rules

`Environment/resources/monitoring/prometheus-extra/kafka-alert-rules.yaml` — shared between local and AWS, not AWS-specific — ~14 `PrometheusRule`s covering Kafka health (`KafkaConsumerLagHigh`, `KafkaBrokerOffline`, `KafkaUnderReplicatedPartitions`, `KafkaISRShrunk`), pod health (`PodCrashLooping`, `PodNotReady`, `PodsPendingTooLong`), Argo CD health (`ArgoCDAppOutOfSync`, `ArgoCDAppUnhealthy`), and Prometheus's own health (`PrometheusTargetDown`, `PrometheusRuleEvaluationFailed`).

## Related

- [[Aws-Grafana]] — reads this as its default datasource.
- [[Aws-Monitoring-Project]]'s incident — what it actually looks like when Prometheus itself goes down.
