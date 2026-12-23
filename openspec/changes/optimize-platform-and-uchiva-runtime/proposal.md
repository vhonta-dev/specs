# Proposal

## Why

Following the completed Google Cloud migration (`onboard-uchiva`), a platform and runtime performance audit identified avoidable overhead and constraints across the shared K3s cluster, Cloud SQL PostgreSQL 17 instance, External Secrets Operator, and Traefik ingress:

- Uchiva currently runs an in-process 15-second account-deletion polling timer inside its single web pod (11,520 write transactions/day) because tenant Argo CD projects and `validate.rb` do not yet permit `batch/v1` `CronJob` workloads, the `uchiva` namespace has only `16Mi` of unused memory request quota, and `uchiva_runtime`'s 5-connection PostgreSQL budget is fully consumed by the web pool (`4`) plus its dedicated `LISTEN` client (`1`).
- Cloud SQL PostgreSQL runs on `PD_SSD` with default planner flags tuned for spinning disks (`random_page_cost = 4.0`) and no slow-query or lock-wait logging.
- `ExternalSecret` resources poll GCP Secret Manager every `5m` (~51,840 accesses/month, exceeding the 30,000 accesses/month planning estimate).
- Uchiva's `readinessProbe` executes `GET /api/db/health` every `5s` (17,280 database queries/day), and Traefik forwards HTML, JS, CSS, and JSON without HTTP response compression.

All of these improvements fit within the existing `e2-medium` K3s VM, `db-f1-micro` Cloud SQL instance, and 1,700 CZK/month platform budget target with zero incremental recurring cost (and lower Secret Manager API usage).

## What Changes

- **Allow bounded tenant `CronJob` workloads in `uchiva`:** Permit `batch/v1` `CronJob` in Argo CD `AppProject/uchiva` (`gitops/platform/argocd/projects.yaml`) and enforce pinned image digests, matching source revisions, bounded resources, `concurrencyPolicy: Forbid`, and `ttlSecondsAfterFinished` in `scripts/gitops/validate.rb`.
- **Add daily Uchiva housekeeping `CronJob`:** Deploy a `uchiva-housekeeping` `CronJob` in `gitops/apps/uchiva/` scheduled once daily at `30 4 * * *` (`Etc/UTC`, staggered after the 02:00 Cloud SQL backup, 03:00 VM snapshot, and 04:00 `database-export` CronJob). It reuses `serviceAccountName: runtime`, the pinned Uchiva image digest, and Workload Identity for GCS/Firebase while omitting session signing and VAPID secrets.
- **Adjust `uchiva` namespace quota and PostgreSQL connection budget:** Raise `uchiva`'s `ResourceQuota` headroom to accommodate the bounded daily housekeeping pod alongside `uchiva` and `push-proxy`, and increase `uchiva`'s `runtime` database role budget from `5` to `7` in `terraform/enrollment/data-services.json` (total enrolled connections `10/25`, preserving `15 >= 9` reserved connections).
- **Tune Cloud SQL PostgreSQL 17 flags:** Add `random_page_cost = 1.1`, `effective_io_concurrency = 200`, `log_min_duration_statement = 250`, and `log_lock_waits = on` in `terraform/data-services.tf`.
- **Tune ingress, secrets, and probes:** Add a Traefik `compress` middleware to `gitops/platform/ingress/uchiva-middleware.yaml` (preserving SSE `text/event-stream` and skipping already-compressed images), increase `ExternalSecret` `refreshInterval` from `5m` to `1h` in `gitops/platform/data-services/stores.yaml`, relax `uchiva` `readinessProbe.periodSeconds` from `5` to `15`, and configure graceful shutdown (`terminationGracePeriodSeconds` and `preStop` drain) in `gitops/apps/uchiva/deployment.yaml`.

### Out of Scope

- Resizing the `e2-medium` Compute Engine VM or `db-f1-micro` Cloud SQL tier.
- Introducing PgBouncer or switching Uchiva from single-replica `Recreate` to multi-replica `RollingUpdate`.
- Changing IAM/Workload Identity bindings in `vhonta-uchiva-auth` (reused as-is via `system:serviceaccount:uchiva:runtime`).
- Application-level PostgreSQL indexes, lock scoping, CLI worker implementation, and mobile/watch optimizations (owned by Uchiva's `optimize-postgres-and-housekeeping` and `optimize-watch-and-mobile-scoring` changes).

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `application-delivery`: Permit reviewed, digest-pinned `batch/v1` `CronJob` workloads within approved application namespaces sharing the application's reviewed release revision.
- `shared-postgresql`: Increase Uchiva's enrolled `runtime` connection budget from `5` to `7` within the existing `max_connections = 25` envelope and apply SSD-appropriate planner and diagnostic database flags.
- `shared-kubernetes-runtime`: Expand `uchiva` namespace capacity for its bounded daily housekeeping job, lengthen `ExternalSecret` refresh intervals to `1h`, and tune Uchiva readiness probes and graceful shutdown.
- `application-ingress`: Enable HTTP response compression for Uchiva's ingress middleware chain while preserving incremental Server-Sent Events streaming.

## Impact

Implementation lives in [vhonta-dev/infra](https://github.com/vhonta-dev/infra) (`terraform/data-services.tf`, `terraform/enrollment/data-services.json`, `gitops/apps/uchiva/*`, `gitops/platform/**/*`, `scripts/gitops/validate.rb`, and `docs/governance-cost-estimate.md`). It coordinates with Uchiva's [optimize-postgres-and-housekeeping](https://github.com/vhonta-dev/uchiva/tree/main/openspec/changes/optimize-postgres-and-housekeeping) change, which supplies the standalone `run-housekeeping.js` CLI entrypoint and removes the in-process 15-second deletion timer. Estimated incremental monthly cost: **0 CZK** (net reduction in Secret Manager API calls).
