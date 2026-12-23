# Proposal

## Why

The shared Kubernetes, data-service and GitOps capabilities are available for the first production application. Uchiva needs an approved deployment, scoped connectivity and a coordinated cutover from its existing Cloudflare origin.

## What Changes

- Enroll Uchiva's protected publishing workflow, digest-pinned Deployment, ClusterIP Service and dedicated Argo CD Application using the existing `uchiva` namespace and registry allocation.
- Supply runtime PostgreSQL, GCS, Firebase administrative and session/push secret configuration through the enrolled workload identity and secret contracts. Use the existing `uchiva-operations` boundary for schema migrations, imports and recovery.
- Permit bounded, app-specific HTTPS notification egress to the approved Web Push providers while preserving namespace, private database and metadata isolation.
- Assign `uchiva.vhonta.dev` to the Uchiva ingress, obtain and verify its production certificate and approve the temporary validation hostname and Firebase configuration if needed. Preserve the existing `auth.uchiva.vhonta.dev` Firebase Hosting callback and parent DNS records.
- Exercise deployment, database migration, backup/export, live streams and rollback before freezing the old deployment and switching the production origin. Retire obsolete application-specific Cloudflare hosting only after the new system and migrated data are verified.

## Capabilities

### New Capabilities

### Modified Capabilities

- `application-delivery`: enroll and reconcile the production Uchiva workload with the reviewed release and operations contract.
- `application-ingress`: assign a verified production Uchiva HTTPS route and preserve its separate authentication callback domain during cutover.
- `shared-kubernetes-runtime`: provide scoped outbound delivery for approved external push services within the existing isolation boundary.

## Impact

Implementation belongs in [infra](https://github.com/vhonta-dev/infra), using the existing shared PostgreSQL, object storage, workload identity, cost and governance specifications. The [Uchiva application change](https://github.com/vhonta-dev/uchiva/tree/main/openspec/changes/migrate-to-gcp) owns the application image, Firebase sign-in, approval UI, schema, data conversion and client rollout. Complete the provider verification from [prepare-application-identity](../prepare-application-identity/) before production. Existing IAP administration is sufficient for onboarding.
