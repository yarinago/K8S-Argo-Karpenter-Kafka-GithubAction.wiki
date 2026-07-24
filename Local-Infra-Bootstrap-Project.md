# Infra Bootstrap Project

*Part of [[Local-Home]] — documents the local k3d environment.*

**Files:** `Environment/local/argocd/apps/infrastructure/argo-cd/argocd-bootstrap-project.yaml`, `argocd-local-access-application.yaml`, `infra-application.yaml`

## `argocd-bootstrap-project.yaml` — the AppProject

An Argo CD `AppProject` is a permission boundary: which repos an Application is allowed to source from, which cluster/namespace it's allowed to deploy into, and which resource kinds it can create. `argocd-bootstrap` is the project used by most infrastructure-level Applications (Traefik, Strimzi, Argo Rollouts, and this project's own child apps).

**Key fields:**
- `sourceRepos: ["*"]` — deliberately open. Comment in the file explains why: the root app needs to keep working even if `GITOPS_REPO_URL` is overridden away from the default.
- `destinations: [{server: "...", namespace: "*"}]` and `clusterResourceWhitelist/namespaceResourceWhitelist: [{group: "*", kind: "*"}]` — fully permissive. This is a deliberate "local bootstrap is intentionally permissive" tradeoff (stated in the file's own comment), not an oversight — some platform apps (Strimzi in particular) need to create RBAC in namespaces outside their own release namespace.
- `sync-wave: "-1"` — must exist before any Application that references `project: argocd-bootstrap` tries to sync.

**Contrast with production practice:** a real production AppProject would scope `sourceRepos` to specific repos and `destinations`/whitelist to specific namespaces/kinds per team or app. This one is intentionally loose because it's a single-operator local sandbox.

## `argocd-local-access-application.yaml`

Deploys `access/argocd/ingress.yaml` (see [[Local-ArgoCD-Install]]) as its own Argo CD Application, so the Argo CD UI's ingress route is GitOps-managed like everything else. `sync-wave: "1"` — after Traefik (see [[Local-Traefik-Ingress]]), since the Ingress is useless without an ingress controller to serve it.

## `infra-application.yaml` — deliberately disabled

Fully commented out. It's a kept-for-reference example of a Helm-chart-based Application pointing at `Environment/local/argocd/charts/infra` (a placeholder chart) with values from `infra-values.yaml` (also just commented placeholder content). To reactivate: uncomment this file back into a real `Application` manifest *and* uncomment its entry in `apps/infrastructure/kustomization.yaml`. Useful as a template if you need to add a new Helm-chart-based platform component later.
