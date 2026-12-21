# Spec Delta

## ADDED Requirements

### Requirement: Reconcile Uchiva production releases

The platform SHALL enroll Uchiva's approved source workflow and private registry repository, and reconcile its reviewed digest and source revision into the assigned production namespace. Production release verification SHALL include the app's health and schema compatibility, with migrations and imports executed through the authorized operations namespace.

#### Scenario: An approved Uchiva image is published

- **WHEN** Uchiva's protected publishing workflow completes the required checks and publishes an immutable release
- **THEN** its image digest and source revision can be reviewed and reconciled into the Uchiva namespace using its assigned Argo CD project

#### Scenario: An application migration needs elevated database permission

- **WHEN** maintainers execute a reviewed Uchiva schema migration or initial import
- **THEN** the authorized operations workload uses the enrolled migration role and ordinary runtime credentials remain unable to change the schema

#### Scenario: A production revision needs recovery

- **WHEN** the current release is unhealthy or incompatible
- **THEN** the operator can reconcile a reviewed compatible retained digest and use the protected Uchiva recovery export without exposing or altering an unrelated application
