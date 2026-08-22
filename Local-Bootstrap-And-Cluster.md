# Bootstrap & Cluster

*Part of [[Local-Home]] — documents the local k3d environment.*

**Files:** `Environment/local/cluster_creation.sh`, `Environment/local/README.MD`

## Purpose

`cluster_creation.sh` is the single entry point for this whole environment. It's idempotent — re-running it without `RECREATE=true` skips cluster creation and just re-applies/upgrades Argo CD, so it doubles as a "make sure everything's in the state it should be" command.

## What it actually does, in order

1. **Installs local dependencies if missing** (Docker, k3d, kubectl, Helm, age) — best-effort convenience for a fresh machine, skipped entirely if already present.
2. **Creates the k3d cluster** (`gitops-ha`) with Traefik, ServiceLB, and metrics-server disabled at the k3s level — this repo installs its own Traefik via Argo CD instead of using k3s's bundled one, and disables the metrics-server because it isn't used locally.
3. **Generates or reuses a local SOPS/age key** (`~/.config/sops/age/keys.txt`) and syncs it into the cluster as the `sops-age` secret — this is what lets `argocd-repo-server` decrypt any SOPS-encrypted secrets in Kustomize apps via the KSOPS plugin.
4. **Installs Argo CD via Helm**, using `argocd/values/argocd-values.yaml`, then verifies the KSOPS binary actually landed in the repo-server pod (a real failure mode — see the Gotchas below).
5. **Creates the root Argo CD Application** (`argocd-bootstrap-root`) pointing at `Environment/local/argocd/apps` — this single Application is what makes everything else self-assemble. See [[Local-App-Of-Apps-Structure]].
6. **Prints access info**: Argo CD URL/credentials and your age public key (share the public key, never the private key file, with any app repo that needs to encrypt secrets for this cluster).

## Key environment variables

| Variable | Default | Notes |
|---|---|---|
| `CLUSTER_NAME` | `gitops-ha` | |
| `SERVERS` / `AGENTS` | `1` / `2` | Server count was reduced from 3→1 due to local machine limits — single control-plane is fine for local use. |
| `RECREATE` | `false` | Set `true` to force-delete and recreate the cluster instead of reusing it. |
| `GITOPS_REPO_REVISION` | current git branch | This means the root Application tracks **whatever branch you're on** when you run the script — worth knowing if you bootstrap from a feature branch and wonder why child apps aren't picking up `main`'s changes. |

## Gotchas (from real incidents in this project)

- **`k3d cluster stop` / `start` does not mean "safe to walk away from."** Every component in this stack had its memory limits sized for steady-state, not for the burst of work a full cluster restart causes (Argo CD's controller and repo-server both re-render/reconcile everything at once). Several components got OOMKilled and stuck crash-looping after a stop/start until limits were raised. If something looks broken after a restart, check `kubectl -n argocd get pods` for `CrashLoopBackOff`/`OOMKilled` before assuming the config is wrong.
- **Your local kubeconfig can go stale across a stop/start.** k3d can regenerate cluster cert material in ways that leave a previously-merged kubeconfig pointing at a CA it no longer trusts (`x509: certificate signed by unknown authority`). Fix: `k3d kubeconfig merge gitops-ha --kubeconfig-switch-context`.
- **KSOPS installation is verified, not assumed** — `verify_repo_server_sops()` in the script explicitly checks the binary exists and dumps init-container logs if not, specifically because this failed silently once.
- **On Windows, this script must run inside real WSL2 (e.g. the `Ubuntu` distro), not Git Bash.** It's a Linux bash script — `install_dependencies()` downloads Linux tarballs (`helm-*-linux-amd64.tar.gz`, etc.) and drops the binaries at `/usr/local/bin/*`. Run it from Git Bash/MSYS on Windows and it silently overwrites whatever was at that path with a Linux ELF binary that can't execute there (`cannot execute binary file: Exec format error`) — this happened for real and broke `helm` on the Windows side until the broken binary was deleted and the script was re-run correctly via `wsl -d Ubuntu -- bash -lc "cd /mnt/c/... && bash Environment/local/cluster_creation.sh"`. Git Bash and the Ubuntu WSL distro have entirely separate filesystems and separate `~/.kube/config` files — a fresh cluster's kubeconfig has to be merged into *each* shell you intend to use `kubectl` from (see below).
- **k3s's SQLite-backed datastore (`kine`) degrades badly with age, not just size.** After ~35 days of uptime this cluster accumulated 300,000+ revisions in a 447MB `state.db`; every API request required multiple 1–3s SQL queries, and after a routine Docker/WSL2 restart the whole control plane got stuck compacting for 20+ minutes without ever fully catching up (`kubectl` calls failing with `context deadline exceeded` / `EOF` the whole time, even though the process was alive and burning CPU). k3s uses SQLite here instead of real etcd, and it just isn't built for months of uptime with this much churn. There's no good in-place fix once it's this bad — recreating the cluster (`RECREATE=true`, see above) was faster and more reliable than waiting it out.
- **After any cluster recreate, refresh kubeconfig on every shell you use.** `k3d kubeconfig merge <cluster> --kubeconfig-switch-context` writes a standalone file (`~/.config/k3d/kubeconfig-<cluster>.yaml`) rather than reliably merging into the default `~/.kube/config` on Windows. To merge it properly: delete the stale context/cluster/user entries for the old cluster (`kubectl config delete-context/-cluster/-user ...`), then `KUBECONFIG="<default-path>;<k3d-generated-path>" kubectl config view --flatten > merged.yaml` (semicolon separator on Windows, not colon) and overwrite `~/.kube/config` with the result.
