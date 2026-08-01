# Splitwise Runtime — Kafka Cluster

*Part of [[Local-Home]] → [[Local-Splitwise-Project]].*

**Files:** `Environment/local/argocd/apps/splitwise/runtime/base/kafka-cluster.yaml`, `kafka-nodepool.yaml`, `topic.yaml`, `kafka-exporter-podmonitor.yaml`

## Purpose

The actual Kafka cluster Splitwise runs on — defined here, not in the app repo, since it's infrastructure this GitOps repo owns regardless of which app version is deployed. Depends on the Strimzi operator (see [[Local-Strimzi-Operator]]) already being installed.

## `kafka-nodepool.yaml` — `KafkaNodePool`

Defines the actual broker pods. **`replicas: 3`**, roles `[controller, broker]` (KRaft mode — no separate ZooKeeper), ephemeral storage (no PVCs — data doesn't survive a full cluster wipe, which is fine for demo/dev data). Resources: `500m`/`1Gi` requests, `1`/`2Gi` limits per broker.

**Why 3, not 1:** this is the actual thing the project demonstrates about Kafka HA. See the Gotcha below — this was tested.

## `kafka-cluster.yaml` — `Kafka`

The cluster-level config, annotated for `strimzi.io/node-pools: enabled` and `strimzi.io/kraft: enabled` (Strimzi's newer, ZooKeeper-free mode). Key replication settings, all coupled to the 3-broker count above:

| Field | Value | Meaning |
|---|---|---|
| `default.replication.factor` | 3 | Every new topic defaults to 3 copies of each partition. |
| `min.insync.replicas` | 2 | A write needs acknowledgment from ≥2 replicas to succeed — survives 1 broker failure without data loss. |
| `offsets.topic.replication.factor` / `transaction.state.log.replication.factor` | 3 | Kafka's own internal bookkeeping topics get the same durability guarantee as app topics. |

Also configures `kafkaExporter` (topic/group regex `.*`, `showAllOffsets: true`) — this is what emits the `kafka_*` metrics Prometheus scrapes (see `kafka-exporter-podmonitor.yaml` below and [[Local-Prometheus]]).

## `topic.yaml` — `KafkaTopic`

`splitwise.expenses.v1`, 3 partitions, `replicas: 3`, `min.insync.replicas: 2` (mirrors the cluster defaults above — redundant but explicit), 7-day retention (`retention.ms: 604800000`).

## `kafka-exporter-podmonitor.yaml`

A `PodMonitor` selecting pods labeled `strimzi.io/cluster: splitwise-kafka, strimzi.io/component-type: kafka-exporter` — Strimzi's own labels on the exporter pod it manages, not a label this repo set manually.

## Issues I faced: replication factor cannot be changed in-place on a live topic

This was tried and hit a real production-shaped failure. Shrinking `KafkaNodePool.spec.replicas` from 3→1 and the cluster's replication config to match does **not** shrink an *already-existing* topic's replication factor — Kafka's `KafkaTopic` reconciliation reports `"Replication factor change not supported"` and refuses. Worse: if we delete/recreate the topic to force a fresh RF, Kafka's partition-assignment algorithm doesn't necessarily consolidate replicas onto the remaining broker(s) — it can spread even RF=1 partitions across whichever brokers still exist, and if Strimzi removes a broker mid-reassignment, a partition can end up with **no leader at all** (a real, active outage on that partition, not just a metrics gap).

**Practical takeaway:** don't attempt to shrink a live Kafka cluster's broker count/replication factor in place. If we want a smaller topology (e.g., a 1-broker dev cluster to save resources), we need to build it as a fresh cluster/topic from the start — see [[Local-Splitwise-Environments]] for why dev and prod currently share identical Kafka topology as a direct result of this.
