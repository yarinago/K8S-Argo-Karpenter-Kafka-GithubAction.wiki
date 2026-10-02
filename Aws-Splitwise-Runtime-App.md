# Splitwise Runtime App

*Part of [[Aws-Home]] — documents the AWS Terraform/EKS environment.*

**Files:** `Environment/aws/argocd/apps/dev/splitwise/app/`, `Environment/resources/splitwise-runtime/base/{producer-rollout,loadgen-rollout}.yaml` (shared with local), app repo (`splitwise-household-expenses`) `k8s/base/{deployment,pvc}.yaml`, `read_model.py`, `kafka_runtime.py`, `templates/{index,tables}.html`

## What's running

Three pieces, same shape as local but worth stating precisely:

- **`splitwise-export` Deployment** — two containers, `web` (Flask dashboard, serves the UI) and `consumer` (materializes Kafka events into a local SQLite read-model, `SPLITWISE_READ_MODEL_DB=/data/splitwise-read-model.db`). Single replica, backed by `splitwise-read-model-pvc` — see [[Aws-Storage]] for why that PVC is `efs-sc`, not `gp3`.
- **`splitwise-producer` Rollout** (not a plain Deployment — blue-green via Argo Rollouts, see [[Aws-Argo-Rollouts]]) — fetches real data from the Splitwise API and publishes `expense_upsert`/`group_state` events to `splitwise.expenses.v1`.
- **`splitwise-loadgen` Rollout** — kept at `replicas: 0` by default; synthetic traffic generator, doesn't touch the real Splitwise API at all. See [[Aws-Karpenter]]'s demo script for what it's for.

## Incident: SQLite's WAL mode doesn't work over EFS/NFS

The moment `splitwise-read-model-pvc` moved from `gp3` to `efs-sc` (see [[Aws-Storage]]), the `web` container started hanging on every request — not crashing, not erroring, just never responding. `/healthz` liveness checks timed out (`context deadline exceeded`), kubelet killed and restarted the pod, repeat.

**Root cause:** `read_model.py` opened its SQLite connection with `PRAGMA journal_mode = WAL`. WAL mode needs `mmap`-backed shared memory (the `-shm` file) to coordinate readers and writers — which network filesystems, EFS included, don't support reliably. No corruption occurred; every query against the database just hung indefinitely waiting on that coordination.

**Fix:**
```python
# Not WAL -- see the AWS wiki's Splitwise-Runtime-App page for why.
conn.execute("PRAGMA journal_mode = DELETE")
```
`DELETE` is SQLite's own documented recommendation for network filesystems — coarser whole-file locking instead of WAL's finer-grained scheme, the right trade for this app's actual write pattern anyway (one consumer process appending, not many concurrent writers).

## Incident: a Kafka consumer group's committed offset outlived its own database

After an unrelated PVC swap wiped the local read-model database (expected — see [[Aws-Storage]] for why that's an acceptable trade for this particular PVC), the consumer came back up, reported `LAG=0` on every partition, and the dashboard still showed zero data.

**Root cause:** a Kafka consumer group's committed offset lives on the *broker*, entirely independent of whatever local database a given consumer process is backed by. The group (`splitwise-dashboard-materializer`) had already committed past the topic's current content from a previous, now-discarded database generation. The new consumer process resumed from "already caught up" and never re-read a single message — `LAG=0` was technically true and completely misleading about whether the data had actually been materialized anywhere.

**Fix, and why the obvious one wasn't used:** resetting the group's offset with `kafka-consumer-groups.sh --reset-offsets` requires the group to have zero active members, which means stopping the Deployment first — and `kubectl scale --replicas=0` on an Argo CD-managed Deployment gets reverted by `selfHeal` almost immediately (seconds, not the next multi-minute poll), making a clean stop-reset-restart sequence unreliable in practice. The actual fix: give the consumer a **temporary new `KAFKA_GROUP_ID`** via a scoped Kustomize patch (not a live `kubectl set env`, which hits the same selfHeal-reversion problem — see [[Aws-App-Of-Apps-Structure]]'s Gotcha on live edits). A fresh group has no committed offset at all, so `KAFKA_AUTO_OFFSET_RESET=earliest` (already set) replays the whole topic into the current database on its own, with zero need to touch replica counts or fight Argo CD. The patch was reverted once the replay completed.

## Privacy: blurring personal data in the UI

`templates/index.html` and `templates/tables.html` use a shared `.blur` CSS class (`filter: blur(12px); user-select: none;`) applied to member names, the Splitwise group ID, expense descriptions, and every dynamically-named `<name>_owes` table column — deliberately a CSS filter, not removing the data from the rendered HTML, so the dashboard's layout and functionality stay identical while a screen recording or screenshot can't read the underlying values. The `*_owes` columns are matched generically (`col.endswith('_owes')`) rather than by a hardcoded member name, so it covers whichever members are actually configured without the template needing to know their names.

## The real Splitwise API: two separate access problems, not one

Two genuinely different failure modes were hit in sequence against the real Splitwise API, worth distinguishing clearly since the symptoms look similar:

1. **Cloudflare rate limiting (`429`, `error code: 1015`)** — confirmed via a direct response header (`Retry-After: 345`), a real, finite, self-clearing rate-limit window. The producer's own retry logic (5 rapid attempts with short backoff, every ~15-minute cycle) likely re-armed Cloudflare's cooldown on every cycle rather than ever letting it fully clear — a self-perpetuating loop, not a permanent block.
2. **`403 SplitwiseNotAllowedException`, "developer doesn't have an active Splitwise Pro subscription"** — a genuine account-tier restriction, not a rate limit, confirmed later directly from the producer's own logs. No amount of retrying or backoff fixes this; it needs a paid Splitwise Pro subscription on the account the API token belongs to.

Because of (2), the app repo's own Kustomize patch points the Deployment's `readinessProbe` at `/healthz` (unconditional liveness) instead of the app's own `/readyz` (reports `not_ready` with no materialized dataset) — see [[Aws-App-Of-Apps-Structure]]. Without that patch, a pod could sit permanently out of the ALB target group (0 targets, a constant 503 from outside) despite being completely healthy, for as long as the real API access problem persists.

**Practical consequence:** for any demo or screen recording that needs to show real, moving data, don't depend on the real producer — use `splitwise-loadgen` instead (see [[Aws-Karpenter]]). It has zero dependency on Splitwise's API or Cloudflare's rate limits.
