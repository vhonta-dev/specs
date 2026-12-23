# Design

## Context

The shared Warsaw platform runs K3s on one `e2-medium` VM (2 vCPU / 4 GiB RAM) alongside one `db-f1-micro` Cloud SQL PostgreSQL 17 instance (`PD_SSD`, `max_connections = 25`). Monthly spend is estimated at ~1,577 CZK against the 1,700 CZK platform target (~123 CZK margin). Any performance optimization must preserve security boundaries, single-node stability, and zero recurring cost growth.

## Goals / Non-Goals

**Goals:**
- Offload Uchiva's periodic account deletion and database/avatar housekeeping from an in-process 15-second timer into a once-daily Kubernetes `CronJob` with minimal K3s pod churn and zero idle database polling.
- Provide database connection and namespace quota headroom for the daily `CronJob` without weakening isolation or risking connection exhaustion on `uchiva_runtime`.
- Eliminate zero-cost platform inefficiencies: HDD planner assumptions on `PD_SSD`, missing slow-query/lock-wait logs, uncompressed HTTP responses, 5-minute Secret Manager polling, and 5-second database readiness probe churn.

**Non-Goals:**
- Changing VM or Cloud SQL machine types or adding managed load balancers/CDNs/PgBouncer.
- Granting tenant namespaces unrestricted `batch/Job` or cluster-scoped privileges.
- Changing the `uchiva-operations` manual migration or recovery workflow.

## Decisions

### 1. Run `uchiva-housekeeping` `CronJob` in the `uchiva` Namespace
- **Decision:** Place the `batch/v1` `CronJob` in `gitops/apps/uchiva/housekeeping-cronjob.yaml` (`namespace: uchiva`) using `serviceAccountName: runtime`, rather than creating a new identity in `uchiva-operations`.
- **Rationale:**
  - `system:serviceaccount:uchiva:runtime` already holds the exact least-privilege Workload Identity bindings required for housekeeping (GCS avatar object deletion + receipt verification in `terraform/bootstrap/data-services.tf` and Firebase user deletion in `terraform/bootstrap/application-identity.tf`), avoiding duplicate Terraform IAM grants and secret mirroring across namespaces.
  - Keeping the `CronJob` in `gitops/apps/uchiva/` lets `scripts/gitops/validate.rb` enforce that `uchiva`, `push-proxy`, and `uchiva-housekeeping` all reference the **exact same reviewed image digest and source revision**, preventing schema/worker drift.
  - The `CronJob` container mounts only `data-contract`, `identity-contract`, `runtime-db`, `workload-token`, and `tmp` — omitting `uchiva-runtime-app` (`APPLICATION_SESSION_KEYS`, `APPLICATION_SESSION_RECOVERY_KEY`, `VAPID_*`) and `WEB_PUSH_PROXY_URL`.
  - NetworkPolicy `approved-data-services` in `uchiva` already restricts egress to Cloud SQL (`10.61.0.0/16:5432`) and Private Google Access (`199.36.153.8/30:443`) while denying arbitrary internet egress.
- **Schedule & Safety Bounds:**
  - `schedule: "30 4 * * *"`, `timeZone: Etc/UTC` — runs once daily at 04:30 UTC after Cloud SQL backup (02:00), VM disk snapshot (03:00), and `database-export` CronJob (04:00).
  - `concurrencyPolicy: Forbid`, `startingDeadlineSeconds: 3600`, `successfulJobsHistoryLimit: 2`, `failedJobsHistoryLimit: 2`.
  - `jobTemplate.spec`: `backoffLimit: 1`, `activeDeadlineSeconds: 600`, `ttlSecondsAfterFinished: 3600`, `restartPolicy: Never`.
  - Container env sets `PGPOOL_MAX: "1"` and `NODE_OPTIONS: "--max-old-space-size=192"`; resources `requests: {cpu: 100m, memory: 128Mi, ephemeral-storage: 64Mi}`, `limits: {cpu: 250m, memory: 256Mi, ephemeral-storage: 128Mi}`.

### 2. GitOps Policy & Quota Adjustments
- **Argo CD `AppProject/uchiva` (`gitops/platform/argocd/projects.yaml`):** Add `{group: batch, kind: CronJob}` to `namespaceResourceWhitelist`.
- **Validator (`scripts/gitops/validate.rb`):** Allow `CronJob` in app namespaces alongside `Deployment`, `Service`, `ConfigMap`, `Ingress`. For `uchiva`, require the `uchiva-housekeeping` `CronJob` to share the same reviewed digest and `platform.vhonta.dev/source-revision` as `uchiva` and `push-proxy`, use `concurrencyPolicy: Forbid`, define bounded `resources` (`cpu`, `memory`, `ephemeral-storage`), set `ttlSecondsAfterFinished`, and enforce non-root restricted security context.
- **Namespace Quota (`gitops/platform/namespaces/uchiva/`):** Patch `application-capacity` for `uchiva` (rather than inflating every tenant namespace) from `requests.cpu: 250m / limits.cpu: 500m / requests.memory: 256Mi / limits.memory: 512Mi / pods: 4` to `requests.cpu: 400m / limits.cpu: 750m / requests.memory: 448Mi / limits.memory: 768Mi / pods: 6`. Active baseline (`uchiva` + `push-proxy`) remains `220m CPU / 240Mi RAM`, with temporary burst to `320m CPU / 368Mi RAM` for <1 minute once per day.

### 3. PostgreSQL Connection Budget & Planner Flags
- **Connection Budget (`terraform/enrollment/data-services.json`):** Raise `uchiva.connections.runtime` from `5` to `7`.
  - Web pod uses `4` pool connections + `1` `LISTEN` connection = `5`.
  - Daily housekeeping `CronJob` uses `PGPOOL_MAX=1` = `1` connection, leaving `1` spare slot for overlap/reconnect jitter.
  - Total enrolled connections across the instance become `7 (runtime) + 2 (migration) + 1 (backup) = 10`, leaving `15` connections reserved (`>= 9` precondition in `terraform/data-services.tf` satisfied).
  - Re-run `scripts/data-services/provision.sh uchiva` via IAP so `ALTER ROLE uchiva_runtime CONNECTION LIMIT 7` takes effect in PostgreSQL.
- **Cloud SQL Database Flags (`terraform/data-services.tf`):**
  - `random_page_cost = "1.1"` (accurate for `PD_SSD`; avoids unnecessary sequential scans as tables grow).
  - `effective_io_concurrency = "200"` (appropriate for GCP SSD persistent disks).
  - `log_min_duration_statement = "250"` (logs queries slower than 250ms to Cloud Logging for visibility without logging routine queries or sensitive volumes).
  - `log_lock_waits = "on"` (surfaces lock contention exceeding `deadlock_timeout`).
  - Verify whether any flag requires an instance restart in Terraform plan before applying during a maintenance window.

### 4. Traefik Compression, ESO Interval & Probe/Shutdown Tuning
- **Traefik Compression (`gitops/platform/ingress/uchiva-middleware.yaml`):** Add `uchiva-compress` (`spec.compress: { minResponseBodyBytes: 1024, excludedContentTypes: ["text/event-stream", "image/webp", "image/png", "image/jpeg"] }`) to the `uchiva-limits` chain. Traefik 3 negotiates `br` or `gzip` transparently and skips SSE streams so events flush incrementally without buffering.
- **ESO Refresh Interval (`gitops/platform/data-services/stores.yaml`):** Change `refreshInterval` from `5m` to `1h` on all four `ExternalSecret` objects (`runtime-db`, `uchiva-runtime-app`, `migration-db`, `backup-db`), cutting Secret Manager API requests from ~51,840/month to ~4,320/month. Operators can still trigger an immediate sync with an annotation bump during emergency rotations.
- **Readiness Probe & Graceful Shutdown (`gitops/apps/uchiva/deployment.yaml`):**
  - Change `readinessProbe.periodSeconds` from `5` to `15` (`timeoutSeconds: 4`, `failureThreshold: 3`), cutting idle kubelet DB checks by 3× while still marking unhealthy pods unready within 45s.
  - Add `terminationGracePeriodSeconds: 30` and a brief `preStop: { exec: { command: ["sleep", "3"] } }` (or signal-safe drain aligned with Node's `enableShutdownHooks()` and `keepAliveTimeout`) so Traefik removes endpoints before the container closes active sockets.

## Risks / Trade-offs

- **Daily deletion cadence:** Account deletions and organizer handoffs execute once daily (04:30 UTC) rather than within 15 seconds. Accounts remain fenced immediately on acceptance (`POST /api/me/deletion`), and operators can trigger an ad-hoc Job from the `CronJob` (`kubectl create job --from=cronjob/uchiva-housekeeping ...`) whenever immediate execution is desired.
- **Cloud SQL flag restart:** Adding certain PostgreSQL flags may trigger a brief Cloud SQL instance restart (~1–2 min) during Terraform apply; inspect the saved plan first and schedule apply accordingly.
- **Rollout ordering:** The Uchiva application image containing `apps/backend/dist/account-deletion/run-housekeeping.js` must be published before activating `uchiva-housekeeping` in GitOps (`suspend: false`), and `provision.sh uchiva` (`CONNECTION LIMIT 7`) must run before the first CronJob execution.
