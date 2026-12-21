# application-object-storage Specification

## Purpose

Store independent applications' objects and recovery exports with controlled access, bounded retention and clear ownership.

## Requirements

### Requirement: Provide private application object storage

The platform SHALL provide a distinct storage allocation for each enrolled application. Objects SHALL be encrypted at rest and in transit, and public access SHALL be prevented. Any client-facing object delivery SHALL follow the owning application's authorization policy.

#### Scenario: An application writes an authorized object

- **WHEN** an enrolled workload uses its assigned storage identity to upload and retrieve an object in its allocation
- **THEN** the object is persisted and accessible through the authorized operation

#### Scenario: A client or another app tries to bypass access controls

- **WHEN** an unauthenticated client requests the object directly or another application uses its own identity against that allocation
- **THEN** storage access is denied

### Requirement: Protect application recovery exports

Application database exports and any required recovery copies SHALL be stored separately from runtime object access. Export retention SHALL be bounded to 14 days by default, with recovery access restricted to authorized backup and restoration identities.

#### Scenario: A daily export is retained

- **WHEN** a scheduled export completes successfully
- **THEN** its timestamp and integrity can be checked and authorized operators can retrieve it within the retention window

#### Scenario: An application runtime attempts to delete backups

- **WHEN** an ordinary application identity tries to read or delete protected backup exports
- **THEN** the operation is denied

### Requirement: Manage storage lifecycle

Each application's storage allocation SHALL have defined retention, deletion and usage monitoring appropriate to its data. Operators SHALL be able to review growth without exposing object contents.

#### Scenario: Retention for an export expires

- **WHEN** the configured retention period elapses
- **THEN** expired recovery objects are eligible for lifecycle cleanup while live application objects follow the application's own deletion rules
