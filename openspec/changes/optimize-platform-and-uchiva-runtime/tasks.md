# Tasks

## 1. Terraform & Cloud SQL Tuning (`vhonta-dev/infra`)

- [ ] 1.1 Update `terraform/enrollment/data-services.json` to raise `uchiva.connections.runtime` from `5` to `7` (preserving `>= 9` reserved connections out of `25`).
- [ ] 1.2 Add Cloud SQL PostgreSQL 17 `database_flags` in `terraform/data-services.tf`: `random_page_cost = "1.1"`, `effective_io_concurrency = "200"`, `log_min_duration_statement = "250"`, and `log_lock_waits = "on"`.
- [ ] 1.3 Run `terraform validate`, `terraform test`, and inspect a private `terraform plan` to confirm zero cost increase and check whether flag updates require a brief Cloud SQL restart.
- [ ] 1.4 Apply Terraform and re-run `scripts/data-services/provision.sh uchiva` via IAP to apply `ALTER ROLE uchiva_runtime CONNECTION LIMIT 7`.

## 2. Platform GitOps Extensions & Policy (`vhonta-dev/infra`)

- [ ] 2.1 Allow `group: batch, kind: CronJob` in `gitops/platform/argocd/projects.yaml` under `AppProject/uchiva`.
- [ ] 2.2 Patch `ResourceQuota/application-capacity` in `gitops/platform/namespaces/uchiva/kustomization.yaml` (`requests.cpu: 400m`, `limits.cpu: 750m`, `requests.memory: 448Mi`, `limits.memory: 768Mi`, `pods: "6"`).
- [ ] 2.3 Update `scripts/gitops/validate.rb` and `scripts/tests/gitops-policy-test.sh` + `scripts/tests/uchiva-onboarding-test.sh` to validate `CronJob` manifests in `uchiva` (matching pinned digest & source revision, `concurrencyPolicy: Forbid`, bounded resources, `ttlSecondsAfterFinished`, restricted securityContext).
- [ ] 2.4 Update `gitops/platform/data-services/stores.yaml` to change `ExternalSecret` `refreshInterval` from `5m` to `1h`.
- [ ] 2.5 Add `uchiva-compress` middleware (`minResponseBodyBytes: 1024`, excluding `text/event-stream`, `image/webp`, `image/png`, `image/jpeg`) to `gitops/platform/ingress/uchiva-middleware.yaml` and chain it in `uchiva-limits`.

## 3. Uchiva Runtime & Daily Housekeeping CronJob (`vhonta-dev/infra`)

- [ ] 3.1 Update `gitops/apps/uchiva/deployment.yaml`: set `readinessProbe.periodSeconds: 15`, add `terminationGracePeriodSeconds: 30` and graceful drain `preStop` hook.
- [ ] 3.2 Add `gitops/apps/uchiva/housekeeping-cronjob.yaml` (`schedule: "30 4 * * *"`, `timeZone: Etc/UTC`, `concurrencyPolicy: Forbid`, `backoffLimit: 1`, `activeDeadlineSeconds: 600`, `ttlSecondsAfterFinished: 3600`, `PGPOOL_MAX=1`, `command: ["node", "apps/backend/dist/account-deletion/run-housekeeping.js"]`, pinned to the reviewed Uchiva digest containing the CLI worker) and include it in `gitops/apps/uchiva/kustomization.yaml`.
- [ ] 3.3 Update `docs/governance-cost-estimate.md` and `docs/uchiva-onboarding-runbook.md` to document the daily CronJob, updated quota/connection budget, and reduced Secret Manager access estimate.

## 4. Verification

- [ ] 4.1 Run `./scripts/gitops/validate.rb` and `./scripts/tests/*.sh` in `vhonta-dev/infra`.
- [ ] 4.2 After reconciling via Argo CD, verify `Content-Encoding: br` or `gzip` on `/api/competitions` and web assets, and confirm `/api/competitions/:id/events` remains uncompressed and streams incrementally.
- [ ] 4.3 Trigger one manual test run (`kubectl -n uchiva create job --from=cronjob/uchiva-housekeeping manual-smoke`), confirm it completes with exit `0` using 1 DB connection while the web pod remains healthy, and verify automatic TTL cleanup.
