# Traefik Ingress

*Part of [[Local-Home]] — documents the local k3d environment.*

**Files:** `Environment/local/argocd/apps/infrastructure/network/traefik-ingress-application.yaml`, `Environment/local/argocd/values/traefik-values.yaml`

## Purpose

Every `*.localtest.me` hostname in this project routes through this ingress controller. It's installed from the official Traefik Helm chart with `sync-wave: "-1"` — deliberately early, since ingress resources created by other apps depend on Traefik's `IngressClass` already existing.

k3s ships its own Traefik by default. This repo explicitly **disables** that one at cluster-creation time (`--k3s-arg "--disable=traefik@server:*"` in `cluster_creation.sh`), so this GitOps-managed install is the only Traefik running.

## Key values (`traefik-values.yaml`)

- **`deployment.kind: DaemonSet`** — one Traefik pod per node, rather than a fixed replica count. This fits a small local cluster better than a `Deployment` + `Service` + `LoadBalancer` setup.
- **`ports.web.hostPort: 80` / `ports.websecure.hostPort: 443`** — Traefik binds directly to the node's ports instead of going through a Kubernetes `Service` of type `LoadBalancer`. That's why `service.enabled: false`: no `Service` object is created for Traefik at all.
- **`providers.kubernetesIngress.publishedService.enabled: false`** — a side effect of the hostPort approach: Traefik has no "published service" to report status against, so Argo CD's ingress health/status display can look incomplete. That's expected here, not a bug.
- **`tolerations`** — allows scheduling on the control-plane node, relevant for the single-server local topology.
- **`ingressClass.isDefaultClass: true`** — makes `traefik` the default `IngressClass`, so an `Ingress` that omits `ingressClassName` would still work. Most `Ingress` objects in this repo set it explicitly anyway (`ingressClassName: traefik`); this default just exists as a safety net for the ones that don't.

## Gotcha

Don't assume this Traefik setup transfers directly to a cloud cluster. A real environment would use a `LoadBalancer` Service instead of hostPort binding, and would care about `publishedService` for accurate ingress status. This configuration is shaped specifically for a single-machine local cluster.
