# Spec Delta

## ADDED Requirements

### Requirement: Tune shared PostgreSQL for SSD storage and query diagnostics

The shared Cloud SQL PostgreSQL instance SHALL configure storage-appropriate planner cost parameters for `PD_SSD` (`random_page_cost` and `effective_io_concurrency`) and enable bounded slow-query (`log_min_duration_statement`) and lock-wait (`log_lock_waits`) diagnostics without logging routine fast queries.

#### Scenario: Planner evaluates indexed access paths on SSD

- **WHEN** PostgreSQL plans queries against indexed application tables on `PD_SSD`
- **THEN** planner cost estimates reflect SSD random I/O rather than rotational-disk defaults

#### Scenario: A query or lock wait degrades

- **WHEN** a statement exceeds the configured slow-query duration threshold or waits on a lock beyond `deadlock_timeout`
- **THEN** PostgreSQL records the diagnostic entry for operator review while omitting routine sub-threshold queries

## MODIFIED Requirements

### Requirement: Bound database capacity

The service SHALL expose connection and storage metrics, enforce explicit per-app connection budgets, and bound storage growth. Enrolled budgets SHALL reserve at least nine instance connections for operations, and Uchiva's `runtime` role SHALL allow `7` connections (within `max_connections = 25`) for concurrent web runtime and daily housekeeping. Capacity increases SHALL be reviewed for cost and impact.

#### Scenario: An application opens excessive connections

- **WHEN** an application reaches its connection budget
- **THEN** subsequent connections are limited without consuming the database's reserved operational capacity

#### Scenario: Scheduled housekeeping runs alongside live traffic

- **WHEN** Uchiva's daily housekeeping `CronJob` opens its single bounded runtime connection while the web pod holds its pool and `LISTEN` connection
- **THEN** both workloads operate within Uchiva's `7`-connection runtime budget without exhausting the role limit or reserved platform connections

#### Scenario: Storage approaches its configured limit

- **WHEN** the database reaches an early-warning storage threshold
- **THEN** maintainers receive an alert before the configured storage ceiling is reached
