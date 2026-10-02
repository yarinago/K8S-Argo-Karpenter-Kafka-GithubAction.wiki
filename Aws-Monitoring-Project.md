# Monitoring Project

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment.*

**Files:** `Environment/aws/argocd/apps/dev/monitoring/monitoring-project.yaml`, `Environment/aws/argocd/apps/dev/monitoring/kustomization.yaml`

## Purpose

Same split as [[Local-Monitoring-Project]], same reasoning: Prometheus Operator, Prometheus, Alertmanager, Grafana, and Loki as 5 separate Argo CD Applications under one scoped `AppProject`, rather than one combined release — so each piece can be reasoned about, synced, and scaled independently. The `monitoring` `AppProject` itself is identical in shape to local's, just scoped to this cluster's `infrastructure` namespace destination.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: monitoring
  annotations: { argocd.argoproj.io/sync-wave: "-2" }
spec:
  sourceRepos:
    - https://prometheus-community.github.io/helm-charts
    - https://grafana.github.io/helm-charts
    - https://github.com/yarinago/K8S-Argo-Karpenter-Kafka-GithubAction.git
  destinations:
    - { server: https://kubernetes.default.svc, namespace: infrastructure }
```

See [[Local-Home]]'s "cost of splitting monitoring" section — the trade-offs (repo-server render cost, cross-release wiring that has to be done by hand, sync-wave ordering) are identical here; nothing about running on EKS instead of k3d changes that calculus.

## Per-service pages

- [[Aws-Prometheus-Operator]] — CRDs + operator only
- [[Aws-Prometheus]] — metrics, scrape config, ALB ingress, alert rules
- [[Aws-Alertmanager]] — alert routing
- [[Aws-Grafana]] — dashboards + datasources
- [[Aws-Loki]] — log aggregation (persistent here, unlike local's ephemeral storage)

## Incident: one dead EC2 instance took the whole stack down at once

This is the one real-world consequence of running this on actual cloud infrastructure instead of local Docker containers, worth recording here rather than on any single service's page because it touched all of them simultaneously.

**What happened:** an EC2 node's kubelet genuinely crashed (prior memory exhaustion) while the underlying instance kept running — not a clean Karpenter-initiated consolidation. That one node happened to be carrying **2 of the cluster's 3 Kafka brokers**, the Prometheus pod, kube-state-metrics, and the Splitwise producer, all at once. Consequences, cascading from a single root cause:

- Prometheus was fully down for the duration — no metrics, which meant Grafana panels showed gaps and Alertmanager had no new rule evaluations arriving, even though Alertmanager's own pod was perfectly healthy the whole time. "No data" across three separate UIs traced back to one node.
- Kafka's remaining single broker then **also** crash-looped, with `Received a fatal error while waiting for the controller to acknowledge that we are caught up` — it couldn't reach the Raft controller quorum, since the other two voters were stuck on the dead node. Losing 2 of 3 KRaft nodes breaks consensus for the one left, even though that one node was otherwise completely fine.

**Recovery, in order:**
1. `kubectl delete node <name>` alone did **not** stick — the half-alive kubelet kept re-registering itself. The Node object reappeared minutes later, still `NotReady`.
2. `kubectl delete nodeclaim <name>` (Karpenter's own object) actually worked, but took several minutes longer than a normal node replacement — AWS had to *force*-detach the node's EBS volumes rather than cleanly detach them, since the instance never acknowledged a graceful shutdown.
3. Once the dead node and its NodeClaim were both confirmed gone, the two stranded Kafka brokers and Prometheus rescheduled onto healthy nodes automatically.
4. The third (previously-healthy) broker was still stuck in `CrashLoopBackOff`'s exponential backoff — `kubectl delete pod` on it forced an immediate retry instead of waiting out the backoff, and it rejoined cleanly the moment quorum was available again.
5. Prometheus took an extra few minutes beyond that: its own `gp3` PVC was still logically attached to the terminated instance, and AWS's EBS force-detach (triggered by an unclean termination) is measurably slower than a clean one.

**What this did *not* fix on its own:** Kafka's brokers use ephemeral storage by design (see [[Aws-Strimzi-And-Kafka]]) — cycling all 3 brokers to recover from this wiped all of their locally-stored log data simultaneously. The cluster's control plane came back fully healthy; the topic's actual message history did not, and had to be regenerated separately. Two genuinely different categories of "recovered," easy to conflate if you only check pod status.
