# Storage

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment.*

**Files:** `Environment/aws/envs/us-east-1/<env>/02-platform/main.tf` (StorageClasses), `Environment/aws/envs/us-east-1/<env>/01-cluster/main.tf` (EFS filesystem + mount targets)

## Purpose

Two `StorageClass`es, deliberately not the same choice for everything.

## `gp3` — the cluster default

Ordinary EBS-backed `ReadWriteOnce` block storage, used by everything except one PVC (below). The cluster ships with a `gp2` class out of the box, but its in-tree provisioner (`kubernetes.io/aws-ebs`) is deprecated and removed on this cluster's Kubernetes version — any PVC using it just hangs `Pending` forever. `gp3` uses the EBS CSI driver addon instead (see [[Aws-Vpc-And-Eks-Cluster]]), and is marked `storageclass.kubernetes.io/is-default-class`.

## `efs-sc` — EFS, `ReadWriteMany`, one PVC only

Used only by the Splitwise app's read-model PVC (`splitwise-read-model-pvc`, see [[Aws-Splitwise-Runtime-App]]). Dynamically provisions via EFS access points:

```hcl
resource "kubernetes_storage_class" "efs" {
  metadata { name = "efs-sc" }
  storage_provisioner = "efs.csi.aws.com"
  reclaim_policy      = "Delete"   # not Retain — see below
  parameters = {
    provisioningMode = "efs-ap"
    fileSystemId     = data.terraform_remote_state.cluster.outputs.efs_file_system_id
    directoryPerms   = "700"
  }
}
```

`Delete`, not `Retain`: matches `gp3`'s reclaim policy and this project's "destroy/recreate environments often" posture (the same reasoning as `recovery_window_in_days = 0` on Secrets Manager secrets, see [[Aws-Secrets]]) — `Retain` would leave orphaned EFS access points behind on every teardown, the same class of manual-cleanup problem this project already hit with leftover ALBs (see [[Aws-Destroy-And-Teardown]]).

## Why a single-replica Deployment needed `ReadWriteMany` at all

A single-replica Deployment on an ordinary `ReadWriteOnce` (`gp3`) volume deadlocks its own rolling update, permanently, on every deploy:

1. The Deployment's default `RollingUpdate` strategy tries to bring the **new** pod up *before* killing the old one.
2. The new pod needs the PVC mounted to reach `Ready`.
3. Kubernetes won't detach an EBS volume from the still-running old pod until that pod actually terminates.
4. The old pod won't terminate until the new one is `Ready`.

Hit live as a repeating `FailedAttachVolume` / stuck `ContainerCreating` on every single image update. `ReadWriteMany` (EFS) breaks the cycle — both pods can hold the volume at once, so the rollout actually completes. `gp3` stays the default for everything else: Kafka, Prometheus, Loki, and Grafana all genuinely want ordinary block storage, not a network filesystem — EFS is the right call for exactly one disposable, low-write-volume PVC, not a general replacement.

## Gotcha: EFS access points don't get the automatic `fsGroup` chown EBS volumes do

A Kubernetes pod-level `fsGroup` triggers an automatic recursive chown on mount for most CSI drivers — but EFS access points enforce ownership through their own `PosixUser`/`directoryPerms` configuration instead, which the `uid`/`gid` StorageClass parameters control (not set explicitly here, so the CSI driver auto-assigns one from its default range). In practice this worked out fine for this app — all NFS client operations through an access point are transparently mapped to that access point's identity regardless of the container's actual `runAsUser`, so permission checks pass even though `id` inside the container reports a completely different UID. Worth knowing before assuming a permission-denied error on a fresh EFS-backed PVC is the same class of problem the original EBS/`fsGroup` fix solved — it isn't.

## Gotcha: a dead EFS mount target doesn't mean dead data, but it does mean a hang

A pod with an EFS-backed volume whose mount target briefly disappears (see [[Aws-Monitoring-Project]]'s node-failure incident) doesn't error — it **hangs**. `kubectl exec ... ls` on an affected pod can sit for tens of seconds with no output at all, which looks identical to a stuck shell from the outside. This resolved itself once the underlying mount target came back `available`; nothing needed fixing on the Kubernetes side.

## Related

- [[Aws-Splitwise-Runtime-App]] — the SQLite WAL-mode incompatibility this same storage change surfaced, which looks like a totally separate bug (hung HTTP requests) but traces back to this exact `gp3` → `efs-sc` migration.
