# Tasks

## 1. Enroll the application release workflow

- [ ] 1.1 Confirm the named Uchiva application change, protected publishing workflow reference, numeric repository ID, approved GitHub environment and current platform headroom/budget. Verify the existing Uchiva registry, namespace, data-service allocation and AppProject against the shared inventory and record approved inputs privately.
- [ ] 1.2 Implement and apply the reviewed bootstrap publishing enrollment and environment configuration through the existing governance path. Verify short-lived artifact publishing to the Uchiva repository, denied push to other repositories, uncached pull after credential expiry and absence of cluster credentials in CI.
- [ ] 1.3 Add the reviewed Uchiva app manifests and private operator Application render path with exact published image digest/source revision, one replica/Recreate, bounded resources, non-root security context, ClusterIP and readiness/liveness. Verify dry-run validation, namespace/host ownership enforcement, Argo sync and actual image ID. Document active/rollback protection and cleanup handling.

## 2. Connect scoped data, identity and secret services

- [ ] 2.1 Verify the enrolled Cloud SQL instance/database, separate runtime/migration/backup roles, CA validation, connection ceilings and daily backup status. Mount the private data-contract and runtime secret configuration into the candidate; verify encrypted application connection, runtime DDL denial, wrong CA/non-TLS failure and denied unrelated data access.
- [ ] 2.2 Enroll reviewed session signing, refresh recovery and VAPID secret references through bootstrap and External Secrets. Generate keys or securely transfer the existing VAPID material as agreed with the application team. Verify secret synchronization, scope, correct key configuration and a rotation procedure without logging sensitive values.
- [ ] 2.3 Mount the projected runtime token and separate GCS direct/identity-project impersonated credential configurations, confirm ordinary private DNS routing and the final provider verification from prepare-application-identity. Verify actual app client access to the assigned assets bucket, public token certificates, identity lifecycle API, renewable credentials and denial of unrelated project access and wrong workload subjects.
- [ ] 2.4 Confirm the private asset allocation and controlled deletion-receipt prefix, agree receipt lifecycle covering backup retention, and provide authorized recovery-reader access using the existing maintainer path or reviewed prefix-scoped binding. Verify it is private, avatar cleanup cannot target receipt objects, runtime still cannot read or delete protected exports, and recovery can retrieve needed receipts. Document lifecycle and recovery access.

## 3. Add restricted notification egress

- [ ] 3.1 Add the bounded non-root egress proxy Deployment/ClusterIP and reviewed scoped network policies, with approved Web Push CONNECT hostname/port restrictions, DNS rebinding protection, destination IP filtering and no runtime credentials. Validate manifest policies and reject arbitrary hosts, private/metadata/service addresses, other ports and access from an unrelated namespace.
- [ ] 3.2 Configure Uchiva's push sending to use the scoped proxy route while preserving TLS verification and private Google API path. Exercise synthetic Web Push delivery and reject forbidden endpoints/redirects. Verify ordinary runtime cannot access arbitrary public destinations and proxy access is denied across namespaces. Measure pod/resource/connection use and document the approved egress and diagnostics.

## 4. Prepare production routing and certificates

- [ ] 4.1 Review current authoritative DNS inventory, DNSSEC, wildcard and exact records including Firebase Hosting ownership/ACME, production DNS destination and TTL. Allocate Uchiva production hostname and a temporary validation hostname if needed via the reviewed platform host/admission registry; validate no duplicate hostname, wrong namespace or incorrect TLS admission.
- [ ] 4.2 Create the approved DNS-only ACME challenge delegation for uchiva.vhonta.dev into the managed Google Cloud DNS validation zone; verify scoped Traefik workload permission and challenge propagation, adjusting reviewed permission or DNS records if necessary. Obtain the trusted production certificate ahead of routing and verify hostname/TLS and renewal monitoring without switching current production traffic.
- [ ] 4.3 Set reviewed HTTPS ingress, path preservation, per-route request/concurrency limits and health behavior. Validate candidate by exact Host/SNI and approved validation hostname, including public page/API paths, unauthenticated/forged header rejection, incremental authenticated SSE, unknown hostname denial, Firebase callback TLS and production DNS preservation. Document exact cutover and recovery commands.

## 5. Exercise operations and recovery

- [ ] 5.1 Prepare reviewed digest-pinned one-off migration/import jobs in uchiva-operations using the migration role, mounted CA, bounded resource settings and approved private export transfer. Verify runtime denial of migration privileges and repeatable migrations into isolated data, with no production dump or credentials in logs, Git or workflows.
- [ ] 5.2 Rehearse the Uchiva import/export procedure, including source snapshot integrity, avatar transfer/recovery and schema compatibility. Confirm import completion evidence with the application team and remove temporary transfer grants after the rehearsal. Exercise daily database export and isolated restore with checksum markers and deletion receipt reconciliation.
- [ ] 5.3 Exercise compatible image rollback by reviewed digest and source revision; verify readiness failure and recovery, retained active/rollback images, uncached pulls and private administrative access. Measure actual cluster headroom, connection allocation and billing impact; approve any required resource adjustment through existing governance. Record private evidence and update delivery/data-services runbooks.

## 6. Coordinate the production cutover

- [ ] 6.1 Confirm the app's validated production candidate, updated native releases, successful provider handoff, user approval/owner enrollment, tested import and planned maintenance window. Record prior DNS/Cloudflare routing, recovery snapshot retention and write-freeze/rollback procedure.
- [ ] 6.2 During downtime, verify the Cloudflare app and scheduled writes are frozen; coordinate final source export and destination schema/import using the operations identity. Verify the application's row/object checks and recovery evidence before authorizing new writes.
- [ ] 6.3 Change only the approved production application DNS record to the reserved ingress destination, preserving Firebase and unrelated records. Verify authoritative and public DNS, trusted TLS, HTTPS redirects, public routes, Firebase Google/Apple callbacks, API health/readiness and authenticated SSE; coordinate rollback if pre-write validation fails.
- [ ] 6.4 Verify actual migrated player identity/history, manual approval, new game/scoring, live updates, both phone/watch pairs, avatar persistence, deletion and notification delivery with the application team. Confirm export/backup recency, recovery and private diagnostics, and observe resource usage under representative traffic.
- [ ] 6.5 After verified operation and agreed source recovery retention, coordinate reviewed retirement of obsolete Uchiva-specific Cloudflare hosting, Access policies and storage. Confirm DNS and dedicated Firebase Hosting remain functional, production writes are authoritative on PostgreSQL, temporary validation access and transfer grants are removed, and bounded export retention and recovery documentation are current.

## Workflow follow-up

- Record the infra implementation PRs, approved application source revision/digest, app change, identity handoff and private rollout evidence before archiving.

## Rollout references

- Infrastructure implementation and rollout: [infra #29](https://github.com/vhonta-dev/infra/pull/29), [#30](https://github.com/vhonta-dev/infra/pull/30), [#31](https://github.com/vhonta-dev/infra/pull/31), [#32](https://github.com/vhonta-dev/infra/pull/32), [#36](https://github.com/vhonta-dev/infra/pull/36), and [#37](https://github.com/vhonta-dev/infra/pull/37).
- Application migration and Cloudflare retirement: [uchiva #157](https://github.com/vhonta-dev/uchiva/pull/157), [#158](https://github.com/vhonta-dev/uchiva/pull/158), [#160](https://github.com/vhonta-dev/uchiva/pull/160), [#161](https://github.com/vhonta-dev/uchiva/pull/161), [#162](https://github.com/vhonta-dev/uchiva/pull/162), and [#164](https://github.com/vhonta-dev/uchiva/pull/164).
- Published production image revision `7d1bf063b7e721f5fee788d77c2534cae5e1d1c2` (`sha256:017ca6dc748b4441bd1f38a4af54d2a2650b0d8591f66c9b52b9987614cd523a`).
- Archived after production cutover and Cloudflare artifact retirement; private operator evidence remains in local maintainer records.
