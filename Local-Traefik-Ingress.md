# Traefik Ingress

*Part of [[Local-Home]] — documents the local k3d environment.*

**Files:** `Environment/local/argocd/apps/infrastructure/network/traefik-ingress-application.yaml`, `Environment/local/argocd/values/traefik-values.yaml`

## Purpose

The ingress controller every `*.localtest.me` hostname in this project routes through. Installed from the official Traefik Helm chart, `sync-wave: "-1"` — deliberately early, since ingress resources created by other apps depend on Traefik's `IngressClass` already existing.

k3s ships its own Traefik by default; this repo explicitly **disables** that one at cluster-creation time (`--k3s-arg "--disable=traefik@server:*"` in `cluster_creation.sh`) so this GitOps-managed install is the only one running.

## Key values (`traefik-values.yaml`)

- **`deployment.kind: DaemonSet`** — one Traefik pod per node, not a fixed replica count. Fits a small local cluster better than a Deployment + Service + LoadBalancer setup.
- **`ports.web.hostPort: 80` / `ports.websecure.hostPort: 443`** — Traefik binds directly to the node's ports rather than going through a Kubernetes `Service` of type LoadBalancer. This is why `service.enabled: false` — no Service object is created for Traefik at all.
- **`providers.kubernetesIngress.publishedService.enabled: false`** — a side effect of the hostPort approach: Traefik has no "published service" to report status against, so Argo CD's ingress health/status display can look incomplete. Not a bug, just a consequence of this setup.
- **`tolerations`** — allows scheduling on the control-plane node, relevant for the single-server local topology.
- **`ingressClass.isDefaultClass: true`** — every `Ingress` in this repo omits `ingressClassName` at its peril; most set it explicitly anyway (`ingressClassName: traefik`), but this default exists as a safety net.

## Gotcha

Don't assume this Traefik setup transfers directly to a cloud cluster — a real environment would use a `LoadBalancer` Service, not hostPort binding, and would care about `publishedService` for accurate ingress status. This config is specifically shaped for a single-machine local cluster.
