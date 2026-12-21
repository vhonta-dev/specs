# application-workload-identity Specification

## Purpose

Give each application and operational job an individually scoped identity for cloud services and access to its designated runtime secrets.

## Requirements

### Requirement: Authenticate application workloads individually

The platform SHALL issue short-lived cloud credentials to enrolled workload identities. Access SHALL be restricted to the workload's approved namespace, service identity and required cloud resources. Each runtime, migration and backup task SHALL have only the permissions needed for its role.

#### Scenario: An enrolled workload accesses its assigned cloud resource

- **WHEN** a pod presents its valid workload identity for its assigned role
- **THEN** it receives authorized, short-lived access to the relevant resource

#### Scenario: A workload impersonates a different application

- **WHEN** a pod presents a token from the wrong namespace, service identity, issuer or audience
- **THEN** the credential exchange or cloud resource access is denied

#### Scenario: A workload restarts after its credentials expire

- **WHEN** an enrolled pod needs cloud access beyond the lifetime of a previous token
- **THEN** it can obtain fresh credentials without a stored service account private key

### Requirement: Deliver runtime secrets securely

The platform SHALL store application credentials in a restricted secret store and deliver them only to authorized application or operational workloads. Git, Terraform configuration and deployment manifests SHALL contain secret references and exclude secret payloads.

#### Scenario: A workload reads a named secret

- **WHEN** an authorized workload needs its assigned database or integration secret
- **THEN** its approved secret version is available without disclosing it to unrelated workloads or GitOps operators

#### Scenario: A secret is rotated

- **WHEN** an operator replaces a secret version according to its runbook
- **THEN** the authorized workload can use the replacement and the previous credential can be revoked after successful verification
