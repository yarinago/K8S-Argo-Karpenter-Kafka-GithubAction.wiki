# Prometheus Operator

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment. See [[Aws-Monitoring-Project]] for why monitoring is split into 5 Applications.*

**Files:** `Environment/aws/argocd/apps/dev/monitoring/prometheus-operator-application.yaml`, `Environment/aws/argocd/values/prometheus-operator-values-dev.yaml`

## Purpose

CRDs + operator only — same split as [[Local-Prometheus-Operator]]. Prometheus, Alertmanager, Grafana, kube-state-metrics, and node-exporter are each installed by sibling Applications as separate Helm releases of the same `kube-prometheus-stack` chart (or a standalone chart, for Grafana).

```yaml
crds:
  enabled: true
prometheusOperator:
  enabled: true
prometheus: { enabled: false }
alertmanager: { enabled: false }
grafana: { enabled: false }
kubeStateMetrics: { enabled: false }
nodeExporter: { enabled: false }
```

## Why the control-plane toggles are off

```yaml
kubeControllerManager: { enabled: false }
kubeEtcd: { enabled: false }
kubeScheduler: { enabled: false }
kubeProxy: { enabled: false }
coreDns: { enabled: false }
```

EKS is a managed control plane — `kube-controller-manager`, `etcd`, and the scheduler aren't network-reachable at all from inside the cluster; AWS runs them, not this account. `kube-proxy`/`coreDNS` are left off too, for parity with local's own config rather than a hard technical requirement here.
