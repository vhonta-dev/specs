# application-identity-service Specification

## Purpose

Offer independently scoped application identity services that support self-service authentication and protect the boundary between end-user login and platform administration.

## Requirements

### Requirement: Isolate application identity projects

Each application that adopts the shared identity service SHALL use a dedicated identity project. Its users, trusted issuer and permitted client configurations SHALL be isolated from unrelated applications and infrastructure identities.

#### Scenario: An enrolled app creates an end-user identity

- **WHEN** a user authenticates through a configured application identity provider
- **THEN** the resulting identity belongs to that application's project and grants no infrastructure management permissions

#### Scenario: An unrelated application's token is presented

- **WHEN** a relying backend receives a token issued for another application's identity project
- **THEN** the configured verification boundary allows the backend to reject the mismatched issuer or audience

### Requirement: Provide trusted client configuration

The identity service SHALL expose the approved issuer, audience and public client configuration to the owning application. Redirect origins and provider configuration SHALL be explicitly assigned to approved clients and environments. Administrative identity actions SHALL require a dedicated authorized server identity.

#### Scenario: An application integrates an approved client

- **WHEN** the app requests its provider configuration for a registered web or mobile client
- **THEN** the app can obtain the correct non-secret client configuration and verify tokens for its own project

#### Scenario: A client requests administrative or cross-project access

- **WHEN** a client attempts an administrative identity operation or reuses another project's identity credentials
- **THEN** the operation is denied without the assigned administrative identity

### Requirement: Serve approved branded OAuth callbacks

Uchiva’s identity service SHALL use `auth.uchiva.vhonta.dev` as its web `authDomain`, with managed TLS from Firebase Hosting in the dedicated identity project. Both social providers SHALL authorize `https://auth.uchiva.vhonta.dev/__/auth/handler`. The authentication domain SHALL preserve the dedicated project issuer and audience.

#### Scenario: An approved web client initiates social sign-in

- **WHEN** the client initiates Google or Apple sign-in using its supplied Firebase configuration
- **THEN** the provider accepts the branded callback over trusted HTTPS and the resulting Firebase token belongs to the dedicated identity project

#### Scenario: The branded authentication hostname is provisioned

- **WHEN** a maintainer provisions the Hosting association and its required DNS records
- **THEN** the certificate and Firebase authentication endpoints are verified, the existing Uchiva production origin and DNS records are preserved, and Hosting usage is included in the existing budget

### Requirement: Control identity service billing

The platform SHALL require review before enabling paid authentication methods or associating an identity project with shared billing. Cost monitoring SHALL include any approved billed identity project and its approved authentication-only Hosting usage.

#### Scenario: An initial social identity provider is provisioned

- **WHEN** a maintainer enables an agreed provider for a low-volume application
- **THEN** only the approved authentication methods are enabled and avoidable metered features remain disabled

#### Scenario: An unrelated application already uses Firebase

- **WHEN** that project has not been explicitly enrolled into the shared identity service
- **THEN** its provider configuration, billing plan and identities are preserved
