# AWS Environment (Terraform / EKS / Karpenter) — Documentation Home

> **Scope note:** every page under the `Aws-*` prefix documents **`Environment/aws/`** — the Terraform-provisioned EKS platform running on real AWS infrastructure, with Karpenter doing node autoscaling instead of a fixed node count. It does **not** cover `Environment/local/` (the k3d sandbox) — see [[Local-Home]] for that.

## What this environment is

The same Argo CD app-of-apps GitOps pattern as [[Local-Home]], but on a real EKS cluster instead of k3d: a VPC, a managed EKS control plane, Karpenter for on-demand node provisioning, and the AWS-native equivalents of local's platform pieces (ALB + `external-dns` instead of Traefik, External Secrets Operator + Secrets Manager instead of SOPS/KSOPS). `dev` and `prod` are **fully separate clusters** — separate VPCs, non-overlapping CIDRs, never peered — not namespaces in one cluster, so destroying `dev` can never touch `prod`.

This is a real-money track: nothing here runs for free. Every environment should be torn down (`scripts/destroy_environment.sh`) when not actively in use — see [[Aws-Destroy-And-Teardown]].

## The two-stage apply, and why

Each environment is split into two Terraform roots applied in order:

1. **`01-cluster`** — VPC, EKS cluster, Karpenter's IAM, Secrets Manager containers, IRSA roles. See [[Aws-Vpc-And-Eks-Cluster]].
2. **`02-platform`** — Karpenter's NodePools, the ALB controller, `external-dns`, External Secrets, and Argo CD itself. See [[Aws-ArgoCD-Install]], [[Aws-Karpenter]].

The split exists to avoid a chicken-and-egg problem: `02-platform`'s Kubernetes/Helm Terraform providers need to authenticate against a live EKS cluster, which doesn't exist yet in the same plan as the one creating it. `01-cluster` has to fully apply first.

From there, Argo CD takes over — see [[Aws-App-Of-Apps-Structure]].

## Prerequisites

- An AWS account with a valid payment method — domain registration is a real purchase, and everything under `envs/` incurs real hourly cost once applied.
- A registered domain you control (this project uses a `.click` domain — cheap, no first-year-vs-renewal price jump).
- Terraform, the AWS CLI, and `kubectl` installed locally.
- One-time, by-hand account bootstrap before any of this can run at all — see [[Aws-Account-Bootstrap]].

## Page index

### Getting started
- [[Aws-Account-Bootstrap]] — the one-time, by-hand account setup (state bucket, OIDC, domain/DNS) with an irreducible chicken-and-egg problem
- [[Aws-Vpc-And-Eks-Cluster]] — `01-cluster`: VPC, EKS, IAM/IRSA, KMS, Secrets Manager containers
- [[Aws-ArgoCD-Install]] — `02-platform`: how Argo CD is installed and exposed on AWS

### GitOps structure
- [[Aws-App-Of-Apps-Structure]] — how the root Application fans out, and the remote-URL pattern for pulling app-repo manifests across repos

### Platform components
- [[Aws-Karpenter]] — the two capacity profiles, and the on-demand scaling demo script
- [[Aws-Alb-External-Dns]] — ingress and DNS automation
- [[Aws-Secrets]] — Secrets Manager + External Secrets Operator, and how CI populates real values from the app repo's own SOPS-encrypted config
- [[Aws-Storage]] — the two StorageClasses, and the RollingUpdate deadlock that made a second one necessary
- [[Aws-Argo-Rollouts]] — blue-green deployment controller + dashboard

### Monitoring (the `monitoring` AppProject)
- [[Aws-Monitoring-Project]] — same 5-Application split as local, plus a real incident where a single dead EC2 instance took the whole stack down at once
- [[Aws-Prometheus-Operator]] — CRDs + operator only
- [[Aws-Prometheus]] — metrics, scrape config, alert rules
- [[Aws-Alertmanager]] — alert routing
- [[Aws-Grafana]] — dashboards + datasources
- [[Aws-Loki]] — log aggregation

### Splitwise (the demo application)
- [[Aws-Strimzi-And-Kafka]] — the Kafka operator and cluster, and the ephemeral-storage trade-off that cost a real cluster its data
- [[Aws-Splitwise-Runtime-App]] — producer/consumer/web, blue-green Rollout, and two incidents specific to running this app on AWS instead of local

### Operations
- [[Aws-Destroy-And-Teardown]] — the destroy script, and the finalizer gaps that made it unsafe before they were found and fixed
- [[Aws-CICD-Workflows]] — the three GitHub Actions workflows, and the asymmetric dev/prod trust model

## The short version of "why is it built this way"

1. **Everything that was GitOps-managed locally stays GitOps-managed here.** The app-of-apps pattern, the Kustomize fan-out, the project-scoped Argo CD Applications — all identical in shape to [[Local-Home]]. What changes is the infrastructure underneath (real VPC/EKS instead of k3d) and the AWS-native platform pieces plugged into the same pattern.
2. **Karpenter replaces a fixed node count.** Two capacity profiles (`general`, `batch`) instead of local's fixed k3d agent count — see [[Aws-Karpenter]].
3. **Secrets flow through AWS Secrets Manager + External Secrets Operator, not SOPS/KSOPS.** AWS's Argo CD has no KSOPS installed at all. See [[Aws-Secrets]] for the full chain, including how CI still sources real values from the same SOPS-encrypted app-repo config local uses, so there's exactly one source of truth for secret *content* even though the delivery mechanism differs per environment.
4. **Two StorageClasses, not one.** `gp3` (EBS) is the default for everything; one single PVC needed `efs-sc` (EFS) instead, after a RollingUpdate deadlock that `gp3`'s `ReadWriteOnce` access mode couldn't solve — see [[Aws-Storage]].
5. **Kafka's storage is ephemeral, on purpose, same call as local** — but the consequences are more visible here, because a real cloud node can genuinely die (not just stop/start). See [[Aws-Strimzi-And-Kafka]]'s Gotchas for what that looked like in practice.
