# VPC & EKS Cluster (`01-cluster`)

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment.*

**Files:** `Environment/aws/envs/us-east-1/<env>/01-cluster/main.tf`, `Environment/aws/models/{vpc,eks,iam-oidc,secrets,karpenter}/`

## Purpose

The first of the two-stage apply (see [[Aws-Home]]). Creates everything a live EKS cluster needs to exist *before* Kubernetes/Helm-level Terraform providers can authenticate against it: the VPC, the EKS control plane itself, every IRSA role the platform's controllers will need, the empty Secrets Manager containers, and Karpenter's own IAM surface.

## What it creates

- **`module.vpc`** — one VPC, `10.0.0.0/16`, a single NAT gateway (not one per AZ — this environment is disposable, so the resilience of per-AZ NAT doesn't pay for itself). Private/public subnets are tagged for both EKS (`kubernetes.io/cluster/<name>`, `kubernetes.io/role/elb` etc.) and Karpenter discovery (`karpenter.sh/discovery`).
- **`module.eks`** — the EKS cluster, `API_AND_CONFIG_MAP` auth mode (modern access entries, not the legacy `aws-auth` ConfigMap), one untainted "bootstrap" managed node group, and the `vpc-cni`/`kube-proxy`/`coredns` addons.
- **`module.karpenter`** — Karpenter's node IAM role and the interruption SQS queue, kept standalone from `models/eks` since Karpenter-launched nodes need their own access entry (`EC2_LINUX` type, no `policy_associations`) distinct from the managed node group's auto-created one.
- **`aws_kms_key.secrets`** — customer-managed, not the AWS-managed default, so External Secrets' IRSA role needs an explicit `kms:Decrypt` grant rather than getting it implicitly.
- **`module.secrets`** — two empty Secrets Manager containers (`splitwise/<env>/app-config`, `splitwise/<env>/kafka-credentials`). See [[Aws-Secrets]] for how they get populated.
- **`module.iam_oidc`** — every platform controller's IRSA role (Karpenter, `external-dns`, External Secrets, ALB controller, EBS CSI driver, EFS CSI driver) in one place, each trust-scoped to this cluster's own OIDC provider.
- **`aws_eks_addon.ebs_csi_driver`** / **`aws_eks_addon.efs_csi_driver`** — standalone, not inside `models/eks`'s `cluster_addons` block (see Gotcha below).

## Why the bootstrap node group has no taint

The `bootstrap` managed node group is deliberately left untainted. This was tried once with a taint and broke the cluster: CoreDNS and the EBS CSI driver are core EKS addons that have to run *somewhere*, and the bootstrap node is the only one that exists before Karpenter itself is even running. Neither tolerates an arbitrary custom taint — both got stuck permanently `DEGRADED` ("untolerated taint") and timed out. A stray small app pod occasionally landing on the bootstrap node before Karpenter scales up is a minor, harmless cost — nowhere near as bad as core system addons being unable to schedule at all.

## Gotchas (from real incidents in this project)

- **The EBS/EFS CSI driver addons can't live inside `models/eks`'s own `cluster_addons` block.** They need an IRSA role (`service_account_role_arn`), or their controller pods have no AWS API permissions, crash-loop, and the addon sits in `CREATING` until it times out (~20 min, hit live). That role needs this same cluster's own OIDC provider output, which doesn't exist until the cluster itself is created — a module can't depend on its own output, so the addon is created as a standalone `aws_eks_addon` resource one level up (`01-cluster/main.tf`) instead, after `models/iam-oidc`, in the same apply.
- **`aws_efs_mount_target`'s `for_each` over `module.vpc.private_subnet_ids` fails outright on a true from-scratch plan** (`Invalid for_each argument ... values derived from resource attributes that cannot be determined until apply`) — the subnet IDs don't exist before `module.vpc` applies. Fixed by switching to `count = length(module.vpc.private_subnet_ids)`, which only needs the list's *length* (statically known from `models/vpc`'s own `azs`-driven expression), not each element's value. Migrating an already-applied `for_each`-keyed resource to `count` needs `terraform state mv`, not a destroy/recreate — AWS only allows one EFS mount target per AZ, so a naive apply tries to create the new one before the old one is gone and fails with `MountTargetConflict`.
- **`admin_principal_arn` is a list, not a single ARN** — `[local.admin_iam_user_arn, local.github_actions_role_arn]`, both fully deterministic from the account ID and `global/`'s fixed resource names (no need to copy outputs between roots by hand). If either resource is ever renamed in `global/`, these two literals need updating to match.
