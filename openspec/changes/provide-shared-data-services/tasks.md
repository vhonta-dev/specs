# Tasks

## 1. Terraform data-service resources

- [ ] 1.1 Complete governance, cluster and GitOps readiness. Confirm private service address space, PostgreSQL version, regional SKU pricing, instance limitations and synthetic test/restore cost. Record the approved plan and initial capacity assumptions.
- [ ] 1.2 In `infra/terraform/`, add private service access and the Warsaw Cloud SQL Enterprise instance with private-only IP, TLS, deletion protection, 10 GiB storage, 20 GiB auto-increase limit, daily backups and seven-day PITR. Verify the reviewed plan and applied instance's network, backup and capacity settings.
- [ ] 1.3 Add the per-application enrollment configuration and create the initial empty Uchiva database, private asset bucket, protected export storage and secret metadata. Verify that object storage is regionally located, uniformly controlled and public access is prevented, and that the export lifecycle matches the 14-day recovery window.

## 2. Establish independent database and cloud identities

- [ ] 2.1 Implement the restricted idempotent database provisioning procedure for per-app runtime, migration and backup roles, default grants and connection limits. Generate/set credentials through a protected channel and verify TLS access and positive/negative grants using synthetic databases and roles.
- [ ] 2.2 In the bootstrap Terraform root, configure the separate Kubernetes workload identity trust from the private issuer and public JWKS, and per-app/operational role bindings with restricted subjects and audiences. Document rotation and node recovery, and verify an allowed token exchange, expired-token renewal and denial for wrong namespaces or identities.
- [ ] 2.3 Reconcile the version-pinned secrets operator, restricted namespace stores and selected runtime/operational secret references through GitOps. Verify successful secret rotation, denial to unrelated workloads and absence of secret values in Git, Terraform state and public output.

## 3. Backups and operations

- [ ] 3.1 Add per-database daily export jobs and distinct backup and restore permissions in GitOps and the bootstrap IAM root. Verify an export's checksum and isolated logical restore, that ordinary app identities cannot retrieve or delete backups, and that a missed export is detectable.
- [ ] 3.2 Configure database storage, connection and backup alerts plus bucket growth/retention monitoring through Terraform. Verify metrics, early-warning thresholds, bounded connection behavior and operator notification.
- [ ] 3.3 Review the estimated temporary restore cost, exercise PITR into an isolated recovery instance with synthetic data, verify recovery and delete the temporary instance. Record the recovery procedure and the decision about shared-core capacity before production use.

## 4. Validate the service contract

- [ ] 4.1 Run end-to-end synthetic tests from independent namespaces for approved and denied database, storage and secret operations, including role migration privileges and renewed workload credentials. Remove synthetic data and temporary allocations.
- [ ] 4.2 Document Uchiva's non-secret database endpoint/CA, allocated object storage, role and secret references, maximum connection allocation and recovery procedure. Verify those values against the provisioned services and measure remaining node capacity and underlying monthly cost.

## Workflow follow-up

- Record the infra PR and evidence before archiving.
- Use this contract in Uchiva's subsequent PostgreSQL, avatar import and runtime changes. Keep application schema migrations with Uchiva.
