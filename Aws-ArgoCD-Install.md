# Argo CD Install (`02-platform`)

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment.*

**Files:** `Environment/aws/envs/us-east-1/<env>/02-platform/main.tf`

## Purpose

`02-platform` is the second half of the two-stage apply (see [[Aws-Home]]): everything that needs a live EKS cluster to exist first. It installs Karpenter's NodePools (see [[Aws-Karpenter]]), the ALB controller and `external-dns` (see [[Aws-Alb-External-Dns]]), External Secrets (see [[Aws-Secrets]]), and finally Argo CD itself with a root Application pointing at `argocd/apps/<env>` — the same app-of-apps pattern as local, see [[Aws-App-Of-Apps-Structure]].

## How Argo CD is exposed

An ALB-backed Ingress, same shape as every other Ingress in this project:

```hcl
values = [<<-YAML
  configs:
    params:
      server.insecure: true
  server:
    ingress:
      enabled: true
      annotations:
        kubernetes.io/ingress.class: alb
        alb.ingress.kubernetes.io/scheme: internet-facing
        alb.ingress.kubernetes.io/target-type: ip
        alb.ingress.kubernetes.io/ssl-redirect: "443"
        external-dns.alpha.kubernetes.io/hostname: argocd-dev.${var.domain_name}
      hostname: argocd-dev.${var.domain_name}
YAML
]
```

This is a raw `values` block, not `set` blocks like this file's other `helm_release`s, because the annotations map has dotted keys *and* comma-containing JSON values together — too fragile to encode through `set`'s escaping rules.

`server.insecure: true` is required alongside the Ingress, not optional: `argocd-server` otherwise expects to speak TLS itself, but the ALB's backend traffic is plain HTTP (same ssl-redirect-at-the-edge pattern used everywhere else) — without this the server would reject or redirect every request arriving from the ALB.

Login: `admin` / the `argocd-initial-admin-secret` Kubernetes Secret (`kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d`). CLI access needs `argocd login argocd-dev.<domain> --grpc-web` — the ALB proxies grpc-web over HTTP/1.1, not raw gRPC.

## The cascade-delete finalizer, and why it's load-bearing

```hcl
resource "kubectl_manifest" "argocd_root_app" {
  depends_on = [helm_release.argocd]
  # ... metadata.finalizers: [resources-finalizer.argocd.argoproj.io]
}
```

Without this finalizer, destroying the root Application object just removes the root `Application` CR itself and leaves everything it fanned out into (Grafana, Prometheus, `splitwise-app`, every `ExternalSecret`, every ALB-backed Ingress...) running completely unmanaged. Since this resource `depends_on` `helm_release.argocd`, Terraform destroys it *before* Argo CD, External Secrets, and the ALB controller — so with the finalizer, Argo CD's own controller (still alive at that point) properly prunes everything it owns first, handing each Ingress/`ExternalSecret` back to its real controller for correct cleanup (ALB deletion, finalizer removal) while that controller is still running.

Hit live without this: an orphaned `ExternalSecret` CR hung External Secrets' CRD deletion for the full 5-minute Helm uninstall timeout, and 4 ALBs (plus their target groups and security groups) were left permanently orphaned in AWS.

That same finalizer gap, one level deeper, is the subject of [[Aws-Destroy-And-Teardown]]'s main Gotcha — the root `Application`'s finalizer alone isn't enough; every *child* Application needs one too.

## Gotchas (from real incidents in this project)

- **A known, real gotcha with the ALB controller's mutating webhook:** it registers for `Service` objects *cluster-wide* the moment the chart's webhook config is created — not scoped to just its own resources — so any other release creating a `Service` (`external-dns`, External Secrets, Argo CD, even Karpenter's own metrics `Service`) can get intercepted by a webhook whose backing pods aren't ready yet, failing with `no endpoints available for service aws-load-balancer-webhook-service`. `helm_release` already waits for its own release's resources to become ready (`wait = true` default) — the fix is making every other `Service`-creating release in this file explicitly `depends_on` the ALB controller's release, so Terraform doesn't even start them until the controller's pods are actually up, not just until `helm install` returns.
- **The chart's `server.ingress.hosts:` field is silently ignored** — the correct key is the singular `server.ingress.hostname:`. The first attempt with `hosts:` produced an Ingress with host `argocd.example.com` and a `FailedBuildModel` ALB controller error.
