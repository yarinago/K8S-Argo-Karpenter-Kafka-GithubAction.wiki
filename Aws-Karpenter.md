# Karpenter

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment.*

**Files:** `Environment/aws/envs/us-east-1/<env>/02-platform/main.tf` (NodePools/EC2NodeClasses), `Environment/aws/scripts/demo_karpenter_scale.sh`, `Environment/aws/scripts/demo/cpu-burn-hpa.yaml`

## Purpose

Replaces local's fixed k3d agent count with real on-demand node provisioning. Karpenter watches for unschedulable ("provisionable") pods and launches exactly the EC2 capacity needed to fit them, then consolidates nodes away again once they're underutilized or empty.

## The two capacity profiles

A `NodePool`/`EC2NodeClass` pair each, both using `al2023@latest` and excluding first-generation instance types (`instance-generation Gt 1` — without this, Karpenter's cheapest-first selection can pick something like `m1.small`, which doesn't actually work with the modern AL2023-based EKS-optimized AMI; a pod sat `Pending` for 15+ minutes while Karpenter cycled through two separate bad launches before this constraint was added):

- **`general`** — untainted, `m`/`c` instance categories, for everyday workloads (Splitwise app, Kafka, monitoring).
- **`batch`** — tainted `workload-type=batch:NoSchedule`, `c`-category only, sized for `splitwise-loadgen`.

CPU/memory limits on both are starting guardrails derived from local's measured combined footprint, not tuned production values.

## Why the bootstrap node group exists at all

Karpenter can't provision the node it itself runs on — chicken-and-egg. The `bootstrap` managed node group (see [[Aws-Vpc-And-Eks-Cluster]]) is the fixed, always-on capacity that hosts Karpenter's own controller, CoreDNS, and other cluster-critical add-ons before Karpenter can do anything.

## The on-demand scaling demo

A one-command way to make Karpenter add, and later remove, a node — built because the obvious approaches didn't actually work:

```sh
./scripts/demo_karpenter_scale.sh dev up       # apply a self-overloading Deployment + HPA
./scripts/demo_karpenter_scale.sh dev status   # watch the HPA, its pods, and the nodes
./scripts/demo_karpenter_scale.sh dev down     # delete the demo namespace — full revert
```

`up` deploys a busy-loop container into its own `demo` namespace, requesting `250m` CPU but permanently using well past that. Its `HorizontalPodAutoscaler` (target 50% utilization) reacts by raising replicas roughly every 15s; once replicas outgrow what the current nodes have room for, the extra pods go `Pending` and Karpenter launches a node to fit them. It runs outside Argo CD on purpose, so nothing reconciles the replica count back down mid-demo. `down` deletes the whole `demo` namespace in one step.

Needs [[Aws-Secrets|metrics-server]] already synced — without it the HPA has no CPU metric to scale on and its targets stay `<unknown>`.

### Why not just `kubectl scale` the real app, or raise `maxSurge`

Two things were tried and rejected before landing on the dedicated demo workload:
- **Scaling `splitwise-loadgen` directly** doesn't reliably trigger a new node: each pod requests only `100m` CPU, so even several replicas likely still fit on existing capacity, and the rollout has no `nodeSelector`/toleration actually targeting the `batch` pool despite the README's naming implying it does.
- **Manually scaling anything Argo CD manages gets reverted.** `selfHeal: true` on the owning Application (and the root app-of-apps itself) actively fights a live `kubectl scale`/`kubectl patch` — sometimes within seconds, not on the next multi-minute poll cycle. The demo workload sidesteps this entirely by living outside Argo CD's tracked tree.

## Gotchas (from real incidents in this project)

- **Karpenter-launched instances are tagged `karpenter.sh/nodepool` and `kubernetes.io/cluster/<name>=owned`, not `karpenter.sh/discovery`** — that tag is what *subnets and security groups* use for Karpenter's own discovery; straggler-instance cleanup scripts (see [[Aws-Destroy-And-Teardown]]) need the former, not the latter, or they'll miss orphaned instances entirely.
- **A dead node doesn't mean Karpenter can clean it up quickly.** If an EC2 instance's kubelet genuinely crashes (as opposed to a clean Karpenter-initiated consolidation), the Node object can sit `NotReady` for a long time while the instance keeps running and billing. `kubectl delete node` alone isn't reliable here — the kubelet can be just alive enough to re-register itself. The actual fix is `kubectl delete nodeclaim <name>`, which drives Karpenter's own termination lifecycle (drain → detach volumes → terminate instance) — but even that can take several minutes longer than usual for a genuinely unresponsive instance, since AWS has to *force*-detach EBS volumes rather than cleanly detach them. See [[Aws-Monitoring-Project]] for the full incident this caused.
