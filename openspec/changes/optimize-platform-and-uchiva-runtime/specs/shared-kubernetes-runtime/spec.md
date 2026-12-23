# Spec Delta

## ADDED Requirements

### Requirement: Support bounded scheduled tenant housekeeping

The platform SHALL allow an enrolled application namespace to run reviewed, bounded `batch/v1` `CronJob` workloads within an explicit namespace `ResourceQuota`, enforcing `concurrencyPolicy: Forbid`, automatic finished-job cleanup (`ttlSecondsAfterFinished`), restricted Pod Security standards, and existing network isolation.

#### Scenario: Daily Uchiva housekeeping runs on schedule

- **WHEN** the daily `uchiva-housekeeping` `CronJob` triggers in the `uchiva` namespace
- **THEN** Kubernetes schedules one restricted pod within `uchiva`'s quota using the `runtime` workload identity, completes bounded database/GCS/Firebase housekeeping without mounting session signing or VAPID secrets, and cleans up finished pods automatically

#### Scenario: A prior housekeeping run is still active

- **WHEN** the next scheduled window arrives while a housekeeping job has not finished
- **THEN** Kubernetes skips starting a concurrent pod under `concurrencyPolicy: Forbid`

### Requirement: Minimize idle platform polling overhead

The platform SHALL configure External Secrets refresh intervals and application database readiness probe periods to avoid unnecessary cloud API and database load while maintaining timely health signaling and secret rotation.

#### Scenario: External Secrets reconciles steady-state credentials

- **WHEN** enrolled `ExternalSecret` objects operate under normal conditions
- **THEN** they poll Secret Manager at a `1h` interval rather than every `5m`, staying well within the monthly Secret Manager access allowance

#### Scenario: Kubelet checks Uchiva database readiness

- **WHEN** the Uchiva runtime pod is healthy and serving traffic
- **THEN** kubelet probes `/api/db/health` at a `15s` interval and allows graceful connection draining during pod termination
