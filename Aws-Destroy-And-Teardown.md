# Destroy & Teardown

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment.*

**Files:** `Environment/aws/scripts/destroy_environment.sh`

## Purpose

The single entry point for tearing down one environment completely:

```sh
./scripts/destroy_environment.sh dev    # or prod
```

Drains Karpenter-provisioned nodes first (they're outside Terraform state entirely — Karpenter creates them directly via the EC2 API, not through a Terraform resource), then destroys `02-platform`, then `01-cluster`. Never touches `global/` — the state bucket, OIDC role, and DNS/cert all survive an environment teardown (see [[Aws-Account-Bootstrap]]). Same thing via CI: `terraform-aws-envs.yaml`, `action=destroy` (see [[Aws-CICD-Workflows]]), which calls this exact script rather than re-implementing its drain logic.

## The core problem this script solves, and why it took several real incidents to get right

Deleting the Argo CD root Application (see [[Aws-ArgoCD-Install]]) only cascades to its own *direct* resources — in an app-of-apps tree, those are the child `Application` objects themselves, not whatever those children deployed. The root's own `resources-finalizer.argocd.argoproj.io` finalizer isn't enough on its own; **every child Application needs that same finalizer**, or deleting the root prunes nothing but the Application CRs, in under a second, and leaves everything they actually deployed (Ingresses, Deployments, the Kafka cluster, every `ExternalSecret`) running completely unmanaged while Terraform goes on to tear down the controllers that would have cleaned them up properly.

Confirmed live: the root's cascade deleted all 9 child Applications within 600ms — far too fast for a real cascade through the resources those children owned — and zero delete events ever followed for anything underneath them. Fixed by adding the finalizer to every child Application manifest, not just the root.

## The wait loop

```sh
echo "-- Deleting the Argo CD root Application --"
kubectl delete application aws-bootstrap-root -n argocd --timeout=300s --wait=false || true

echo "-- Waiting for every Ingress/TargetGroupBinding/ExternalSecret cluster-wide to actually be gone --"
count_remaining() { kubectl get "$1" -A --no-headers 2>/dev/null | wc -l || true; }
DEADLINE=$((SECONDS + 900))
while [[ $SECONDS -lt $DEADLINE ]]; do
  # ... strip any KafkaTopic finalizer stuck because its Kafka cluster is
  # already gone — it can never clear on its own otherwise, and blocks
  # the Application cascade (and everything queued behind it) indefinitely.
  for T in $(kubectl get kafkatopic -A -o jsonpath='...'); do
    kubectl patch kafkatopic "${T#*/}" -n "${T%/*}" --type merge -p '{"metadata":{"finalizers":null}}'
  done
  # ...
done
```

Before proceeding to `terraform destroy`, the script actively waits for every Ingress, `TargetGroupBinding`, and `ExternalSecret` cluster-wide to genuinely reach zero — not just for the root Application to report deleted. Those three resource types all have controllers (ALB controller, External Secrets) that need to still be *alive* to clean up their own finalizers correctly; if Terraform tears down `alb_controller`/`external_secrets` while any of these are still pending deletion, their finalizers hang forever with no controller left to ever clear them, and the underlying AWS resources (ALBs, target groups, security groups) are orphaned permanently.

`kubectl get <type> | wc -l || true` on each individual call (not the pipe overall) is deliberate, not sloppy: a CRD-backed type whose CRD no longer exists at all (e.g. `externalsecrets`, if a previous run's cleanup already let it fully delete) exits non-zero under `kubectl get`, and under `set -euo pipefail` that non-zero survives `| wc -l` and kills the whole script with no diagnostic output — hit live, right after a prior incident's cleanup had already removed the `externalsecrets` CRD. That's not a real failure, it's the type being legitimately and correctly absent.

The Argo CD server Ingress (see [[Aws-ArgoCD-Install]]) is Terraform-managed, not Application-managed, so the root's cascade never touches it at all — it would sit in this wait loop forever on its own. The script deletes it explicitly, right after the root app, while the ALB controller is still alive to release its ALB.

## Gotcha: a wrong Karpenter straggler tag filter leaves orphaned running instances

Karpenter-launched instances are tagged `karpenter.sh/nodepool` and `kubernetes.io/cluster/<name>=owned` — **not** `karpenter.sh/discovery`, which is the tag *subnets and security groups* use for Karpenter's own resource discovery instead. An orphaned instance left running under the wrong filter can block subnet and security group deletion outright (ENIs still attached), surfacing as a confusing `DependencyViolation` error on `module.vpc` far later in the destroy, with no obvious connection back to the real cause.

## Gotcha: manual cleanup after an incomplete destroy

If a destroy run leaves orphaned ALBs/target groups/security groups behind (the exact failure mode the wait loop above exists to prevent, but possible if an earlier run of the script predates one of these fixes): `aws elbv2 describe-load-balancers` to find them, `aws elbv2 delete-load-balancer`, then check for a leftover security-group rule on the shared frontend SG referenced by an `elbv2.k8s.aws/targetGroupBinding=shared` tag on the node SG before the SG itself can be deleted.
