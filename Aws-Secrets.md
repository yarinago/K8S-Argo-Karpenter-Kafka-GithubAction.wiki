# Secrets

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment.*

**Files:** `Environment/aws/models/secrets/`, `Environment/aws/envs/us-east-1/<env>/02-platform/main.tf` (External Secrets + `ClusterSecretStore`), `.github/workflows/terraform-aws-envs.yaml`

## Purpose

Replaces local's SOPS/KSOPS entirely — AWS's Argo CD has no KSOPS installed. Real secret values flow through AWS Secrets Manager instead, pulled into the cluster at runtime by the External Secrets Operator. Crucially, the *source of truth for secret content* is still the same SOPS-encrypted app-repo config local uses — only the delivery mechanism changes per environment.

## The chain, end to end

1. **`01-cluster`** creates two empty Secrets Manager containers via `models/secrets`: `splitwise/<env>/app-config`, `splitwise/<env>/kafka-credentials`. `recovery_window_in_days = 0` is deliberate, not a shortcut — this project destroys/recreates environments often, and the default 7–30 day recovery window would block recreating a same-named secret shortly after a destroy.
2. **`terraform-aws-envs.yaml` populates `splitwise_app_config` automatically**, no manual copy-paste: it checks out the app repo (`splitwise-household-expenses`, public), decrypts its `k8s/base/configmap.yaml` and `k8s/overlays/<env>/secret.enc.yaml` with SOPS, and merges both into the 13-key map Terraform expects — the exact same source of truth the app itself decrypts locally via KSOPS, so it can never go stale between environments.
3. **`02-platform`** installs External Secrets and a `ClusterSecretStore` (`aws-secrets-manager`) scoped to exactly this cluster's own `splitwise/<env>/*` path — dev's role can never resolve to a prod secret ARN and vice versa, since each cluster has an entirely separate OIDC provider/role, not just a namespace boundary.
4. **The app repo's own `ExternalSecret` manifest** (pulled in via the app-of-apps tree, see [[Aws-App-Of-Apps-Structure]]) references that store and materializes a real Kubernetes `Secret` the app's pods consume normally.

## The one-time secret this needs

- **Where:** repo Settings → Environments → `aws-dev` (and later `aws-prod`) → Environment secrets → New secret
- **Name:** `SOPS_AGE_KEY`
- **Value:** the contents of `~/.config/sops/age/keys.txt` — the private half of the same age keypair already used for the local cluster and the app repo's own overlays

Missing this secret doesn't break anything — `splitwise_app_config` just falls back to its own default (`{}`), same as before this existed, so an environment that hasn't set it up yet still applies cleanly with an empty secret container (and the app running with no real upstream credentials — see [[Aws-Splitwise-Runtime-App]] for what that looks like in practice).

## Gotcha: a full `terraform apply` can want to destroy the live secret *version*

If `TF_VAR_splitwise_app_config` isn't set when running Terraform locally (as opposed to via CI, where it's always populated), Terraform sees the variable fall back to `{}` and wants to delete the currently-live secret version to match. This was hit live. The fix when applying locally without CI's auto-population is `-target=module.eks` (or whatever specific module is actually being changed) — never a full untargeted `apply` against a cluster whose secret was populated by CI.

## Related

- [[Aws-Destroy-And-Teardown]] — External Secrets' controller has to still be alive when `ExternalSecret` objects are deleted, or their finalizer hangs.
