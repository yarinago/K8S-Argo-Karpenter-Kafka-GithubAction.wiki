# Splitwise Project & ApplicationSet

*Part of [[Local-Home]] — documents the local k3d environment.*

**Files:** `Environment/local/argocd/apps/splitwise/splitwise-household-expenses-project.yaml`, `Environment/local/argocd/apps/splitwise/splitwise-household-expenses-applicationset.yaml`

## Purpose

Splitwise is the demo application this whole platform exists to run. It's the one component in this repo that spans **two Git repositories**: the app's own code/manifests live in `splitwise-household-expenses` (separate repo), while the Kafka runtime layer (topic, cluster sizing, rollout wiring) lives in *this* repo under `runtime/`. The `ApplicationSet` is what stitches both repos into one Application per environment.

## `splitwise-household-expenses-project.yaml` — the AppProject

Same purpose as [[Local-Infra-Bootstrap-Project]]'s AppProject, scoped to Splitwise specifically rather than shared with unrelated infra apps — deliberately its own project (per its own comment) rather than reusing the broader `local-platform`/`argocd-bootstrap` project.

**Key fields:**
- **`sourceRepos`**: exactly two — the Splitwise app repo *and* this GitOps repo. Not wide open like `argocd-bootstrap`'s `"*"`.
- **`destinations`**: exactly two namespaces, `splitwise-dev` and `splitwise` (prod). Nothing else.
- **`sync-wave: "-2"`** — must exist before the ApplicationSet's generated Applications reference it.

## `splitwise-household-expenses-applicationset.yaml` — one Application per environment

Uses a **`list` generator** with two hardcoded elements (dev, prod) rather than something dynamic like a Git directory generator — appropriate here since there are exactly two environments and they're not expected to grow without a deliberate decision.

Each generated element defines:

| | `dev` | `prod` |
|---|---|---|
| `namespace` | `splitwise-dev` | `splitwise` |
| `path` (in app repo) | `k8s/overlays/dev` | `k8s/overlays/prod` |
| `revision` (app repo) | `feature/add-logs-to-splitwise-and-kafka` | `main` |
| URL | `splitwise-dev.localtest.me` | `splitwise.localtest.me` |

**Notable:** dev tracks a *feature branch* of the app repo, not `main`. This is a real, current, intentional-looking choice (dev is where in-progress app changes get tested before merging), but it's also exactly the kind of thing that goes stale — if that branch gets merged and deleted, dev's sync breaks with a "can't resolve revision" error until this is updated to `main` or whatever the next active branch is.

**The generated `Application` template** combines **two sources**:
1. The Splitwise app repo, at `{{path}}`/`{{revision}}` — web Deployment, Service, ConfigMap, Ingress.
2. *This* repo, at `Environment/local/argocd/apps/splitwise/runtime/{{env}}` — the Kafka runtime overlay (see [[Local-Splitwise-Runtime-Kafka]], [[Local-Splitwise-Runtime-App]]), which **overwrites** source 1's web-only Deployment with a merged web+consumer Deployment.

`syncOptions: [CreateNamespace=true, ServerSideApply=true]` — server-side apply matters here specifically because two sources are merging fields onto some of the same resources.

## Gotcha

Both generated Applications (`splitwise-household-expenses`, `splitwise-household-expenses-dev`) have a known, currently-unresolved `RepeatedResourceWarning`: `KafkaTopic/splitwise-expenses-v1` (or `splitwise-dev/...`) appears twice among the Application's resources. Doesn't currently break anything (Argo just applies whichever source's version it processes; last-applied wins), but it means these two Applications sit permanently `OutOfSync` even when actually healthy — don't mistake that for an active problem without checking further.
