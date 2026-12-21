# shared-postgresql Specification

## Purpose

Offer independently isolated, privately accessible and recoverable PostgreSQL data storage for multiple applications on the shared platform.

## Requirements

### Requirement: Provide private application databases

The platform SHALL provide a shared managed PostgreSQL service reachable only over authorized private connectivity with encrypted, certificate-validated client connections. Each enrolled application SHALL receive its own database and independently scoped runtime and migration identities.

#### Scenario: An enrolled runtime requests its database

- **WHEN** an authorized application establishes a valid encrypted connection to its database
- **THEN** it can perform its permitted operations

#### Scenario: An unrelated application or public client connects

- **WHEN** another app's identity attempts to connect to the database or a public internet client attempts to reach the database endpoint
- **THEN** access is denied

### Requirement: Separate runtime and schema modification permissions

The application runtime role SHALL be limited to the data operations required by its application. A separately authorized migration role SHALL control schema changes for that application, with cross-database and administrative privileges restricted.

#### Scenario: Runtime code attempts a privileged schema change

- **WHEN** a runtime application identity attempts a schema migration or database administration operation
- **THEN** PostgreSQL denies the operation while the authorized migration role can apply changes to its own schema

### Requirement: Bound database capacity

The service SHALL expose connection and storage capacity metrics, use explicit per-app connection budgets, and use a bounded storage growth policy. Capacity increases SHALL be reviewed for their cost and the impact on other applications.

#### Scenario: An application opens excessive connections

- **WHEN** an application reaches its connection budget
- **THEN** subsequent connections are limited without consuming the database's reserved operational capacity

#### Scenario: Storage approaches its configured limit

- **WHEN** the database reaches an early-warning storage threshold
- **THEN** maintainers receive an alert before the configured storage ceiling is reached

### Requirement: Recover data at both instance and application boundaries

The service SHALL retain daily managed backups and seven days of point-in-time recovery coverage. It SHALL retain daily independent application exports for 14 days in protected storage and permit recovery testing without modifying other applications' data.

#### Scenario: One application's data is damaged

- **WHEN** a maintainer needs to recover one enrolled application
- **THEN** its protected export can be restored into an isolated recovery database and verified without replacing an unrelated application's database

#### Scenario: The shared instance is unavailable

- **WHEN** operators exercise instance recovery to a selected time within the recovery window
- **THEN** the restored instance can be validated in isolation before any production connection is redirected
