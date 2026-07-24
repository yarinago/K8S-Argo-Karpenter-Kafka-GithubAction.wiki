# Strimzi Kafka Operator

*Part of [[Local-Home]] — documents the local k3d environment.*

**Files:** `Environment/local/argocd/apps/infrastructure/kafka/strimzi-operator-application.yaml`, `Environment/local/argocd/values/strimzi-values.yaml`

## Purpose

Installs the Strimzi Cluster Operator, which turns `Kafka`, `KafkaNodePool`, `KafkaTopic`, etc. into real running Kafka clusters. This is the operator only — the actual Kafka cluster used by the Splitwise app is defined separately, in `runtime/base/kafka-cluster.yaml` (see [[Local-Splitwise-Runtime-Kafka]]). `sync-wave: "-1"`, same early-install reasoning as Traefik: things that create `Kafka`/`KafkaTopic` custom resources need the operator's CRDs to exist first.

## Key values (`strimzi-values.yaml`)

- **`watchNamespaces: [splitwise-dev, splitwise]`** — the operator is explicitly scoped to only reconcile Kafka custom resources in these two namespaces, not cluster-wide. If you ever add a third Kafka-using namespace, it needs to be added here or the operator will silently ignore resources in it.
- **`livenessProbe`/`readinessProbe` with `initialDelaySeconds: 60`** — the operator's own startup is slow enough that the chart's tighter defaults were causing probe failures; this is a deliberate loosening, not arbitrary.

## Relationship to the CRDs this project's monitoring split depends on

Unrelated in function but worth knowing: this operator's CRDs (`Kafka`, `KafkaNodePool`, `KafkaTopic`, etc.) and the Prometheus Operator's CRDs (`ServiceMonitor`, `PodMonitor`, `PrometheusRule`) are managed by two completely separate operators. A `PodMonitor` targeting a Kafka exporter pod (see [[Local-Splitwise-Runtime-App]]) only works once *both* operators are healthy — Strimzi to run the pod, Prometheus Operator to have registered the CRD Prometheus watches.
