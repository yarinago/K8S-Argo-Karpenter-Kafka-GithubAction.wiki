# Strimzi Operator & Kafka Cluster

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment.*

**Files:** `Environment/aws/argocd/apps/dev/kafka/`, `Environment/resources/splitwise-runtime/base/{kafka-nodepool,kafka-cluster,topic}.yaml` (shared with local, not AWS-specific)

## Purpose

Installs the Strimzi Cluster Operator — same role as [[Local-Strimzi-Operator]]. The actual Kafka cluster definition (`KafkaNodePool` + `Kafka` custom resources) is shared verbatim with local via `Environment/resources/splitwise-runtime/base/`, not duplicated per environment.

## Cluster shape

KRaft mode (no separate ZooKeeper) — 3 pods, each both broker and controller:

```yaml
# kafka-nodepool.yaml
spec:
  replicas: 3
  roles: [controller, broker]
  storage:
    type: ephemeral   # see below
```

```yaml
# kafka-cluster.yaml
spec:
  kafka:
    config:
      auto.create.topics.enable: false
      default.replication.factor: 3
      min.insync.replicas: 2
      transaction.state.log.replication.factor: 3
      transaction.state.log.min.isr: 2
```

`min.insync.replicas: 2` only means something because there are 3 brokers — a write survives exactly 1 broker failure without data loss. These replication settings are coupled to the broker count; a previous attempt to shrink both together, in place, on a running cluster left a partition with no leader mid-reassignment (full incident on [[Local-Splitwise-Runtime-Kafka]]) — if a smaller topology is ever wanted, build it as a fresh cluster, don't migrate this one live.

## Ephemeral storage: the trade-off, and what it actually costs on real infrastructure

```yaml
storage:
  # No PVCs — data does not survive a full pod/cluster wipe. Acceptable
  # for local dev/demo data, not for anything that needs to persist.
  type: ephemeral
```

This was always a deliberate, documented trade-off — acceptable for disposable demo data, explicitly not for anything that needs to persist. On local (k3d), the practical cost of this was abstract: a pod restart loses data, but a pod restart was rare and self-inflicted.

**On AWS, the same setting had a real, concrete cost.** A single EC2 node's kubelet crashing (see [[Aws-Monitoring-Project]]'s full incident) stranded 2 of the cluster's 3 brokers. Recovering control-plane health required cycling **all three** brokers (the third had crash-looped too, unable to reach Raft quorum with 2 of 3 voters unreachable) — and because all three use ephemeral storage, that recovery sequence wiped every broker's local log data simultaneously. The topic's actual message history — real data that had been successfully produced and verified moments earlier — was permanently gone, even though the cluster's control plane came back completely healthy.

This is the sharpest version of "acceptable for demo data, not for anything that needs to persist" actually playing out: the storage choice didn't cause the incident, but it turned a node-level failure (recoverable) into a full data-loss event (not recoverable) once all three replicas needed to restart around the same time.

## Related

- [[Aws-Splitwise-Runtime-App]] — what this data loss looked like from the consumer's side, and a second, independent bug it exposed (a Kafka consumer group's committed offset outliving the local database it was tracking against).
