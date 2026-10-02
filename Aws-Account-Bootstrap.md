# Account Bootstrap

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment.*

**Files:** `Environment/aws/global/backend-bootstrap/`, `Environment/aws/global/github-oidc/`, `Environment/aws/global/dns/`

## Purpose

Two roots have an irreducible chicken-and-egg problem, and have to be applied locally, by hand, exactly once per AWS account, before any CI workflow can touch AWS at all:

- **`backend-bootstrap`** creates the S3 bucket every other Terraform root's state lives in. Nothing can use a remote backend before this exists.
- **`github-oidc`** creates the OIDC trust relationship every GitHub Actions workflow in this repo authenticates with. Nothing can run via CI before this exists.

Neither has anything to authenticate against yet on a brand-new account — classic bootstrap problem, solved by doing it once by hand instead of trying to make CI bootstrap its own trust.

## What gets created

1. **`backend-bootstrap`** — the S3 state bucket (native S3 locking, no DynamoDB table needed) and the `terraform-bootstrap` IAM user.
2. **`github-oidc`** — the GitHub Actions OIDC identity provider + the `github-actions-terraform` IAM role, trust-scoped to this repo (any branch, plus PRs).
3. **`dns`** (CI-managed from here on, unlike the two above) — looks up the registered domain's hosted zone and requests the wildcard ACM cert (`*.<domain>`) every environment's ingress uses.

## Order

```sh
cd Environment/aws/global/backend-bootstrap
terraform init
terraform import aws_iam_user.terraform_bootstrap terraform-bootstrap   # adopt if it already exists
terraform apply

cd ../github-oidc
terraform init
terraform apply
```

Then: take `github-oidc`'s `github_actions_role_arn` output and set it as the `AWS_ROLE_ARN` repo variable in GitHub Actions settings — every OIDC-authenticated workflow reads it from there. After this, no workflow in this repo ever needs a stored AWS credential again.

Domain registration itself is a deliberate manual step too (AWS Console → Route53 → Registered domains), never Terraform — nothing here should silently re-purchase or release something you pay real money for. Registering auto-creates the public hosted zone `dns` looks up.

## Asymmetric destroy policy (deliberate, not an oversight)

`backend-bootstrap` and `github-oidc` are **never destroyed by any workflow**, including `terraform-aws-account-setup.yaml`'s own `destroy` action, which only covers `dns`. If either ever needs to be torn down, that's a manual, local `terraform destroy`, same as its apply.

## Gotchas (from real incidents in this project)

- **`github-oidc`'s destroy step was deliberately removed from CI entirely** (2026-09-14) after being hit live: destroying it from a workflow means it deletes its own trust relationship as its last authorized action — which breaks OIDC auth for *every* workflow, including the one that just ran, until someone re-bootstraps it locally by hand. There is no way to make this safe from inside CI; the fix was removing the button, not adding a guard.
- **`dev` is deployable from any branch, `prod` only from `main`** — and this can't live in `github-oidc`'s trust policy, because IAM has no visibility into which environment a given workflow run selected (that's a workflow input, not part of the OIDC token). The restriction is enforced in `terraform-aws-envs.yaml` itself instead, as a guard step that fails the run before anything touches AWS. See [[Aws-CICD-Workflows]].
- **`envs/*/01-cluster` reads `dns`'s `hosted_zone_id` straight out of its Terraform state** via `terraform_remote_state`, not a variable — `domain_name` is only ever typed once, into `dns`'s own apply.
