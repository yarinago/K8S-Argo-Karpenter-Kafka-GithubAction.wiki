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

## `revisionHistoryLimit` can't be templated inside `template.spec` — use `templatePatch`

Both generator elements carry a per-environment `revisionHistoryLimit` (dev: 3, prod: 10 — Application-level sync/rollback history, *not* the Rollout's own `revisionHistoryLimit` for old ReplicaSets, which is set separately per-overlay — see [[Local-Splitwise-Environments]]). Getting this value into the generated `Application` object turned out to have no working solution inside `template.spec` at all:

- **Quoted** (`revisionHistoryLimit: "{{.revisionHistoryLimit}}"`) parses as valid YAML, but the `ApplicationSet` CRD types `template.spec.revisionHistoryLimit` as a real `integer` — so the raw `ApplicationSet` object fails K8s API schema validation on apply (`must be of type integer: "string"`), before Argo's own Go-template rendering ever gets a chance to run.
- **Unquoted** (`revisionHistoryLimit: {{.revisionHistoryLimit}}`) isn't valid YAML in the first place — a leading `{{` parses as opening a flow mapping.

Both directions are broken for different reasons; there's no quoting choice inside `template.spec` that satisfies both YAML parsing and the CRD's strict typing. The actual fix: move it out of `template.spec` entirely and into **`spec.templatePatch`**, a sibling field the CRD types as a plain `string` — so template placeholders inside it are just string content until the ApplicationSet controller renders and merges it onto the already-built (and already schema-valid) `Application` object:

```yaml
templatePatch: |
  spec:
    revisionHistoryLimit: {{.revisionHistoryLimit}}
```

**Why this went unnoticed for a while:** the `ApplicationSet` object had already been created successfully from an earlier, working (pre-template) revision of this file. Once the broken `template.spec` version was pushed, `kubectl apply`/Argo's own sync of the `ApplicationSet` resource itself started failing — but the *already-generated* `splitwise-household-expenses`/`-dev` Applications kept reconciling independently off their last-good generated spec, so nothing downstream looked broken. It only surfaced when the k3d cluster was recreated from scratch (2026-08-22, see [[Local-Bootstrap-And-Cluster]]) and there was no prior `ApplicationSet` object to fall back on — `splitwise-household-expenses` never got created at all until this was fixed.

## Note (resolved)

Both generated Applications previously showed a `RepeatedResourceWarning`: `KafkaTopic/splitwise-expenses-v1` appeared twice among the Application's resources, because both this repo's `runtime/base/topic.yaml` *and* the app repo's own `k8s/base/kafka-topic.yaml` defined it (with different specs — replicas 3 vs 2). Fixed by deleting the app repo's copy; the GitOps repo's runtime overlay is the documented owner of the Kafka topic. See [[Local-Splitwise-Runtime-App]] for the full breakdown of what actually lives in that app-repo pod.
