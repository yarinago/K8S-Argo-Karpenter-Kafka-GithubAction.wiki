# Argo CD Install & Access

*Part of [[Local-Home]] — documents the local k3d environment.*

**Files:** `Environment/local/argocd/values/argocd-values.yaml`, `Environment/local/argocd/access/argocd/*`

## Purpose

Argo CD itself is installed once, directly by `cluster_creation.sh` via `helm upgrade --install` (not GitOps-managed by itself — it can't bootstrap its own installation). Everything else in the cluster *is* GitOps-managed, starting from the root Application this Helm install creates.

## `argocd-values.yaml` — key fields

Per-component `resources.requests`/`resources.limits` blocks for `server`, `repoServer`, `applicationSet`, `controller`, `notifications`, `redis`. These aren't decorative — every one of them has been raised at least once after a real `OOMKilled` incident:

| Component | Why it needs headroom |
|---|---|
| `controller` (application-controller) | Has to hold the full reconciled state of every Application in memory. A full cluster restart forces it to rebuild this all at once — spikes far above steady-state. |
| `repoServer` | Renders Helm charts on every sync. Rendering the *same* large chart (`kube-prometheus-stack`) 4 times concurrently — once per split monitoring release — pushed memory well past what one render needs. |

`repoServer.volumes` / `repoServer.initContainers` — this is where KSOPS gets installed. An `install-sops-and-ksops` init container downloads the `ksops` and `sops` binaries into a shared `emptyDir` volume that the main `repo-server` container also mounts, so Argo CD can decrypt SOPS-encrypted values without a custom image build.

## Access — two deliberately separate paths

1. **NodePort Service** (`access/argocd/nodeport-service.yaml`) — applied **directly by `cluster_creation.sh`**, not through Argo CD/GitOps. This is intentional: it's the fallback path (`localhost:31002`) that has to work even if the ingress layer (Traefik, synced via Argo CD) is broken or hasn't synced yet.
2. **Ingress** (`access/argocd/ingress.yaml`) — this one *is* GitOps-managed, as the `argocd-local-access` child Application (see [[Local-Infra-Bootstrap-Project]]). Gives the friendlier `argocd.localtest.me:8080` URL, but depends on Traefik already being up.

Note the asymmetry: the NodePort service's own `kustomization.yaml` only lists `ingress.yaml`, not `nodeport-service.yaml` — that's not an oversight, it's why the NodePort has to be applied outside of Kustomize/Argo CD in the first place.

## Gotcha

If `argocd.localtest.me:8080` doesn't load after a fresh bootstrap or a branch reference change, check whether **Traefik itself synced** before assuming Argo CD is broken — this ingress is useless without it, and depends on both Traefik being healthy and DNS-free `*.localtest.me` resolution (which just resolves to `127.0.0.1`, no hosts-file changes needed).
