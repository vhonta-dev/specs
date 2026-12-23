# Spec Delta

## ADDED Requirements

### Requirement: Restrict external application notification egress

The platform SHALL provide a reviewed, bounded HTTPS egress path for Uchiva's approved Web Push providers while maintaining the default workload isolation, private Google API path and metadata denial. The application and platform SHALL enforce the approved push destination boundary.

#### Scenario: An enrolled Uchiva workload sends a notification

- **WHEN** the authorized workload connects to an approved Web Push provider
- **THEN** it can send the notification over trusted HTTPS within configured request and connection limits

#### Scenario: A workload attempts an unapproved destination

- **WHEN** a caller supplies a push URL targeting private or unrelated services, uses an unapproved hostname or tries to redirect an authorized notification
- **THEN** delivery is denied without reaching the unintended service

#### Scenario: Another application bypasses its egress policy

- **WHEN** a different namespace attempts to use Uchiva's notification egress path or access its workload credentials
- **THEN** the request is denied
