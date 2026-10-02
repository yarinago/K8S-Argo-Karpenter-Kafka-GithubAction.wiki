# CI/CD Workflows

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment.*

**Files:** `.github/workflows/terraform-aws-validate.yaml`, `.github/workflows/terraform-aws-envs.yaml`, `.github/workflows/terraform-aws-account-setup.yaml`

## Three workflows, three distinct jobs

| Workflow | Trigger | Does |
|---|---|---|
| `terraform-aws-validate.yaml` | PR into `develop`/`main` | `fmt`/`validate`/`tflint`/`checkov`, then a read-only `plan` for both `envs/dev` and `envs/prod`. Never applies — a review gate before merging into either branch. |
| `terraform-aws-envs.yaml` | Manual dispatch | `plan`/`apply`/`destroy` for `envs/dev` and/or `envs/prod` — two independent checkboxes, run either or both at once. The only place `destroy` exists as a button; calls [[Aws-Destroy-And-Teardown|scripts/destroy_environment.sh]] for that path rather than re-implementing its Karpenter-drain logic. |
| `terraform-aws-account-setup.yaml` | Manual dispatch | `plan`/`apply` for `global/github-oidc` and `global/dns`, but `destroy` **only** for `global/dns` — see [[Aws-Account-Bootstrap]] for why `github-oidc`'s destroy step was removed entirely. |

All three authenticate via OIDC only — no stored AWS credentials anywhere in this repo. `terraform-aws-envs.yaml` and `terraform-aws-account-setup.yaml` both require typing an exact confirmation phrase before `destroy` runs, and use a GitHub Environment (`aws-dev`/`aws-prod`/`aws-account-setup`) so required reviewers can be configured as a manual approval gate.

## The asymmetric dev/prod trust model

`global/github-oidc`'s trust policy allows **any branch** of this repo to assume the deploy role, deliberately — so `dev` can be deployed straight from a feature branch, no merge required first. `prod` is different: it can only ever be deployed from `main`. IAM genuinely cannot see *which environment checkbox* a given workflow run selected — that's a workflow input, not part of the OIDC token itself — so this restriction can't live in the trust policy. It's enforced in `terraform-aws-envs.yaml` instead, as an explicit guard step that fails the run before anything touches AWS:

```yaml
- name: Restrict prod to main
  if: inputs.target_prod == true && github.ref != 'refs/heads/main'
  run: |
    echo "::error::target_prod is only allowed when this workflow is run from main..."
    exit 1
```

`terraform-aws-validate.yaml`'s PR-triggered plan works from any source branch regardless, via the trust policy's separate `:pull_request` condition — it only ever reads, never applies, so the asymmetry doesn't apply to it.

## The plan-before-01-cluster-exists guard

`terraform-aws-envs.yaml`'s `plan` action checks whether `01-cluster`'s state object even exists in S3 before attempting to plan `02-platform` — `02-platform`'s Kubernetes/Helm providers need a live cluster to authenticate against, and planning it against a cluster that's never been applied fails outright with no useful error. The check (`aws s3api head-object` on the state key) has a known gap worth knowing about: it only confirms the state *file* exists, not that it still contains real resources. After a `terraform destroy`, the state file stays in S3 — now empty — so this guard reports "exists" even though the cluster is genuinely gone, and a `plan` run against a freshly-destroyed `dev` will still attempt (and fail) to plan `02-platform`. The real fix (checking for actual resources in the state, not just the file's existence) hasn't been made yet — if you hit this, the answer is `action=apply` first, which applies `01-cluster` then `02-platform` in the correct order and makes future `plan` runs work normally again.

## Secrets auto-population during `apply`

Covered in full on [[Aws-Secrets]]: `terraform-aws-envs.yaml` decrypts the app repo's own SOPS-encrypted config and passes it to Terraform as `TF_VAR_splitwise_app_config`, so real secret values never need manual copy-paste into GitHub Actions secrets beyond the one `SOPS_AGE_KEY` per environment.
