# Alertmanager

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment. See [[Aws-Monitoring-Project]] for why monitoring is split into 5 Applications.*

**Files:** `Environment/aws/argocd/apps/dev/monitoring/alertmanager-application.yaml`, `Environment/aws/argocd/values/alertmanager-values-dev.yaml`

## Purpose

Alert routing — same role as [[Local-Alertmanager]], ALB-backed Ingress at `alertmanager-dev.<domain>` instead of Traefik.

## Key config

```yaml
alertmanagerSpec:
  replicas: 1
route:
  group_by: ['alertname', 'namespace']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 12h
  receiver: 'null'
  routes:
    - matchers: [alertname = "Watchdog"]
      receiver: 'null'
    - matchers: [alertname =~ "KubeControllerManagerDown|KubeProxyDown|KubeSchedulerDown"]
      receiver: 'null'
receivers:
  - name: 'null'
```

Two deliberate always-`null` routes:
- **`Watchdog`** — an always-firing heartbeat alert the chart ships by default; sinking it keeps the UI clean rather than showing a permanently-firing "alert."
- **`KubeControllerManagerDown`/`KubeProxyDown`/`KubeSchedulerDown`** — EKS's control plane isn't scraped at all (see [[Aws-Prometheus-Operator]]'s toggles), so these would be guaranteed false positives for the exact same reason they are on k3d.

No real receiver (email/Slack/PagerDuty) is configured — everything routes to `'null'` by default except whatever's explicitly matched. This is an intentionally minimal starting point, not a finished alerting pipeline.
