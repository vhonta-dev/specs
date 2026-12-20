# Spec Delta

## Purpose

Ensure shared infrastructure changes are attributable, reviewed and recoverable across all repositories that use the platform.

## ADDED Requirements

### Requirement: Review infrastructure changes

The platform SHALL require a reviewed infrastructure change linked to an approved shared proposal before applying changes to cloud resources. Each apply SHALL use an authenticated plan for the approved revision and be traceable to its initiating maintainer and source revision.

#### Scenario: An infrastructure update is proposed

- **WHEN** a pull request changes the infrastructure configuration
- **THEN** formatting and configuration validation run before review, and the proposed infrastructure changes can be reviewed before apply

#### Scenario: An untrusted contribution requests access

- **WHEN** a workflow runs for an untrusted pull request or fork
- **THEN** the workflow can validate configuration without obtaining cloud credentials or reading remote state

### Requirement: Authenticate infrastructure automation

Infrastructure automation SHALL use short-lived credentials scoped to trusted deployment workflows and the cloud resources they manage. Human maintainers SHALL use individual authenticated identities with least-privilege access and multi-factor authentication.

#### Scenario: An approved deployment runs

- **WHEN** a trusted workflow applies an approved infrastructure revision
- **THEN** it authenticates without a long-lived cloud key and only receives permissions needed for the planned operations

#### Scenario: An application workflow attempts an infrastructure apply

- **WHEN** a workflow authorized only to build an application requests infrastructure management credentials
- **THEN** the credential request is denied

### Requirement: Protect infrastructure state

The platform SHALL store infrastructure state in restricted, encrypted, versioned storage with write serialization and recovery controls. Access SHALL be limited to authorized infrastructure operators and automation.

#### Scenario: Two infrastructure applies overlap

- **WHEN** two applies attempt to modify the same state concurrently
- **THEN** state locking and pipeline concurrency prevent conflicting writes

#### Scenario: A state version is corrupted or deleted

- **WHEN** an authorized maintainer needs to recover a prior state version
- **THEN** a recoverable version is available and restoration can be verified without creating duplicate resources

### Requirement: Protect credentials and configuration material

Credentials and secret values SHALL be kept outside public repositories, application artifacts and publicly accessible infrastructure logs. State and saved plans SHALL be treated as sensitive, and secret values SHALL be managed outside the infrastructure change artifacts.

#### Scenario: A maintainer reviews a proposed change

- **WHEN** a plan or configuration is shared for review
- **THEN** credentials and unredacted sensitive plan or state contents are absent from publicly visible output
