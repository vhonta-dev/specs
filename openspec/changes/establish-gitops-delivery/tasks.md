# Tasks

## 1. Registry and publishing permissions

- [ ] 1.1 Complete governance and cluster readiness. Add Warsaw Artifact Registry allocations and per-repository cleanup policies in `infra/terraform/`, with protected active/rollback digests. Review cost and cleanup dry-run results before enabling deletion.
- [ ] 1.2 Add dedicated publishing federation bindings and node pull-only access in the privileged bootstrap root. Configure the pinned kubelet registry credential provider in the node maintenance configuration and verify private image pushes, an uncached pull after credential expiry and denial of cross-project publishing.

## 2. Establish GitOps reconciliation

- [ ] 2.1 Create `infra/gitops/platform/` with pinned lean Argo CD configuration and a checked-in private bootstrap procedure. Install through IAP and verify the Argo CD API/UI is accessible to authorized operators privately, with no public ingress, load balancer or internet access to its administrative endpoints.
- [ ] 2.2 Establish the protected root application, restricted default project, per-app AppProject, approved sources/destinations and namespace resource restrictions. Verify that platform policies have one reconciliation owner and that a synthetic deployment targeting a forbidden namespace or cluster-scoped resource is rejected.
- [ ] 2.3 Add and document the per-app desired-state template under `infra/gitops/apps/` plus the build-to-digest PR handoff. Build and push a disposable image from a trusted workflow, review its digest in an infra PR, and verify Argo CD syncs that exact digest with healthy status.

## 3. Establish HTTPS ingress and hostname control

- [ ] 3.1 Confirm an owner-approved validation hostname. Add the required Cloud DNS validation zone/record configuration and coordinate delegation with current authoritative DNS. Verify DNS resolution to the reserved address while the existing Uchiva production record stays intact.
- [ ] 3.2 Configure Traefik's HTTPS, persistent ACME data, renewal and host-routing/request limits in GitOps. Verify a staging ACME challenge and a valid test certificate, correct routing, HTTP-to-HTTPS behavior, rejection of an unknown hostname and rejection of a duplicate hostname assignment during PR validation.
- [ ] 3.3 Test a synthetic incremental event response through ingress and confirm appropriate timeout, health and resource-limit behavior. Document how an application supplies route and readiness settings.

## 4. Exercise delivery recovery

- [ ] 4.1 Deploy an intentionally unhealthy test revision and review a revert to the prior compatible digest. Verify an authorized operator can inspect failure status, diffs, events and synthetic workload logs through IAP and restore the healthy service without rebuilding the image. Verify unauthorized external access is denied and detailed cluster diagnostics are absent from public CI logs, summaries and artifacts.
- [ ] 4.2 Measure node capacity with Argo CD, Traefik and the synthetic workload, record the recurring cost baseline and verify the registry retention policy protects the rollback versions. Remove temporary workload and test artifacts.

## Workflow follow-up

- Record the infra PR and onboarding contract in the shared change before archiving.
- Enable application-specific publishing and production DNS routing when their own reviewed migration proposals are ready.
