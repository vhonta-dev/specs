# Tasks

## 1. Registry and publishing permissions

- [ ] 1.1 Complete governance and cluster readiness. Add Warsaw Artifact Registry allocations and per-repository cleanup policies in `infra/terraform/`, with protected active/rollback digests. Review cost and cleanup dry-run results before enabling deletion.
- [x] 1.2 Add dedicated publishing federation bindings and node pull-only access in the privileged bootstrap root. Configure the pinned kubelet registry credential provider in the node maintenance configuration and verify private image pushes, an uncached pull after credential expiry and denial of cross-project publishing.

## 2. Establish GitOps reconciliation

- [x] 2.1 Create `infra/gitops/platform/` with pinned lean Argo CD configuration and a checked-in private bootstrap procedure. Install through IAP and verify the Argo CD API/UI is accessible to authorized operators privately, with no public ingress, load balancer or internet access to its administrative endpoints.
- [x] 2.2 Establish the protected root application, restricted default project, per-app AppProject, approved sources/destinations and namespace resource restrictions. Verify that platform policies have one reconciliation owner and that a synthetic deployment targeting a forbidden namespace or cluster-scoped resource is rejected.
- [x] 2.3 Add and document the per-app desired-state template under `infra/gitops/apps/` plus the build-to-digest PR handoff. Build and push a disposable image from a trusted workflow, review its digest in an infra PR, and verify Argo CD syncs that exact digest with healthy status.

## 3. Establish HTTPS ingress and hostname control

- [x] 3.1 Confirm an owner-approved validation hostname. Add the required Cloud DNS validation zone/record configuration and coordinate delegation with current authoritative DNS. Verify DNS resolution to the reserved address while the existing Uchiva production record stays intact.
- [x] 3.2 Configure Traefik's HTTPS, persistent ACME data, renewal and host-routing/request limits in GitOps. Verify a staging ACME challenge and a valid test certificate, correct routing, HTTP-to-HTTPS behavior, rejection of an unknown hostname and rejection of a duplicate hostname assignment during PR validation.
- [x] 3.3 Test a synthetic incremental event response through ingress and confirm appropriate timeout, health and resource-limit behavior. Document how an application supplies route and readiness settings.

## 4. Exercise delivery recovery

- [x] 4.1 Deploy an intentionally unhealthy test revision and review a revert to the prior compatible digest. Verify an authorized operator can inspect failure status, diffs, events and synthetic workload logs through IAP and restore the healthy service without rebuilding the image. Verify unauthorized external access is denied and detailed cluster diagnostics are absent from public CI logs, summaries and artifacts.
- [ ] 4.2 Measure node capacity with Argo CD, Traefik and the synthetic workload, record the recurring cost baseline and verify the registry retention policy protects the rollback versions. Remove temporary workload and test artifacts.

## Workflow follow-up

- Record the infra PR and onboarding contract in the shared change before archiving.
- Enable application-specific publishing and production DNS routing when their own reviewed migration proposals are ready.

## Rollout evidence and deferred checks

The owner reviewed the deployed platform on 21 December 2026 and requested the archive with operational follow-up retained. The implementation and rollout are recorded in [infra #8](https://github.com/vhonta-dev/infra/pull/8), [#12](https://github.com/vhonta-dev/infra/pull/12), [#19](https://github.com/vhonta-dev/infra/pull/19), [#20](https://github.com/vhonta-dev/infra/pull/20), [#22](https://github.com/vhonta-dev/infra/pull/22), [#23](https://github.com/vhonta-dev/infra/pull/23), [#24](https://github.com/vhonta-dev/infra/pull/24) and [#26](https://github.com/vhonta-dev/infra/pull/26).

- Both trusted image releases published. Private pull-only node access, scoped Argo CD visibility, denial of foreign destinations and forbidden resource types, deliberate unhealthy reconciliation and exact-digest rollback passed. The K3s service restart recovered reconciliation and a fresh uncached private pull. Public administrative access was denied. The trusted certificate and incremental stream passed, using DNS-01 with renewable permissions scoped to the delegated validation zone; the certificate persisted through the K3s restart.
- The owner deferred the full Compute Engine VM reboot until Uchiva is deployed, so the recovery drill exercises an actual application. Verify node startup, reconciliation, fresh registry pull, certificate recovery and Uchiva readiness during that maintenance window.
- Task 1.1 remains open until the registry cleanup dry-run evaluation and cost review. Active and rollback tags were verified; data-write audit logging is enabled. Keep cleanup in dry-run mode until a separately reviewed deletion-mode plan.
- Task 4.2 remains open for actual billed cost review and operator retirement of the `gitops-smoke` application. The sampled pilot node used 19% CPU, 76% allocatable memory and 23% root-disk capacity. The operator can remove the synthetic application's Deployment, Service and Ingress with a cascading Argo CD application deletion.
- Owner decision: retain the validation DNS entries. Reuse the proven ingress and delegated DNS setup for Uchiva's reviewed production hostname cutover when the existing Cloudflare deployment is retired. Preserve the current production records until that reviewed migration and certificate readiness verification.
