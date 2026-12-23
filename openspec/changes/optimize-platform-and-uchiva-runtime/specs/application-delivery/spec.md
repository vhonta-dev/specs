# Spec Delta

## MODIFIED Requirements

### Requirement: Reconcile Uchiva production releases

The platform SHALL enroll Uchiva's publishing workflow and private registry, and reconcile one reviewed digest and source revision across Uchiva's deployments and scheduled housekeeping `CronJob` in its production namespace. Release verification SHALL check health, schema compatibility, and matching pinned digests, while migrations and imports run in the operations namespace.

#### Scenario: An approved Uchiva image is published

- **WHEN** Uchiva's protected publishing workflow completes the required checks and publishes an immutable release
- **THEN** its image digest and source revision can be reviewed and reconciled across Uchiva's runtime deployment, push proxy, and housekeeping `CronJob` using its assigned Argo CD project

#### Scenario: A CronJob references a mismatched or unpinned image

- **WHEN** a GitOps manifest for Uchiva's `CronJob` specifies a mutable tag, omits bounded resources or `concurrencyPolicy: Forbid`, or diverges from the reviewed release digest
- **THEN** GitOps validation rejects the manifest before reconciliation

#### Scenario: An application migration needs elevated database permission

- **WHEN** maintainers execute a reviewed Uchiva schema migration or initial import
- **THEN** the authorized operations workload uses the enrolled migration role and ordinary runtime credentials remain unable to change the schema

#### Scenario: A production revision needs recovery

- **WHEN** the current release is unhealthy or incompatible
- **THEN** the operator can reconcile a reviewed compatible retained digest across Uchiva's deployments and housekeeping `CronJob` and use the protected Uchiva recovery export without exposing or altering an unrelated application
