# ALB Controller & external-dns

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment.*

**Files:** `Environment/aws/envs/us-east-1/<env>/02-platform/main.tf`, `Environment/aws/models/iam-oidc/files/alb-controller-policy.json`

## Purpose

The AWS-native replacement for local's Traefik. Every Ingress in this project is ALB-backed and gets its DNS record created automatically — no manual Route53 work, no hardcoded certificate ARN anywhere.

## AWS Load Balancer Controller

Standard Helm install, IRSA-authenticated:

```hcl
resource "helm_release" "alb_controller" {
  set { name = "clusterName"; value = local.cluster_name }
  set { name = "region"; value = "us-east-1" }
  set { name = "vpcId"; value = data.terraform_remote_state.cluster.outputs.vpc_id }
  set { name = "serviceAccount.annotations.eks\\.amazonaws\\.com/role-arn"; value = ... }
}
```

The IRSA policy (`alb-controller-policy.json`) is **not hand-written** — it's ~40 statements maintained upstream and revised with each controller release:

```sh
curl -o files/alb-controller-policy.json \
  https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/install/iam_policy.json
```

Re-fetch it whenever the controller's Helm chart version bumps.

Every Ingress in this project uses the same annotation shape:

```yaml
kubernetes.io/ingress.class: alb
alb.ingress.kubernetes.io/scheme: internet-facing
alb.ingress.kubernetes.io/target-type: ip
alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
alb.ingress.kubernetes.io/ssl-redirect: "443"
external-dns.alpha.kubernetes.io/hostname: <service>-dev.<domain>
```

**No `certificate-arn` is ever hardcoded.** The ALB controller finds the right cert by matching the Ingress hostname against the wildcard cert from `global/dns` (`*.<domain>` + the apex) — the cert's ARN isn't stable across a `dns` re-apply, so matching by hostname avoids having to track and update it anywhere.

## external-dns

```hcl
set { name = "policy"; value = "sync" }       # not upsert-only
set { name = "provider"; value = "aws" }
set { name = "txtOwnerId"; value = local.cluster_name }
set { name = "domainFilters[0]"; value = var.domain_name }
```

`policy = "sync"`, not the more conservative `upsert-only`: this project destroys/recreates environments often, and stale Route53 records from deleted Ingresses should actually get cleaned up, not just left behind to accumulate.

## Gotchas (from real incidents in this project)

- **The ALB controller's mutating webhook registers for `Service` objects cluster-wide the instant its webhook config exists — not scoped to its own resources.** Any other release creating a `Service` in the same apply (`external-dns`, External Secrets, Argo CD, even Karpenter's own metrics `Service`) can get intercepted by a webhook whose backing pods aren't ready yet, failing with `no endpoints available for service aws-load-balancer-webhook-service`. Fixed by making every other `Service`-creating `helm_release` in `02-platform` explicitly `depends_on` the ALB controller's release, so Terraform doesn't start them until the controller's pods are actually serving, not just until `helm install` returns.
- **The chart's values schema rejects a null/unset `policy`** as of a recent `external-dns` chart version (`Invalid type. Expected: string, given: null`) — `policy` has to be set explicitly, it can no longer rely on the chart's own default.
