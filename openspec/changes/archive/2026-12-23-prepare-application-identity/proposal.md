# Proposal

## Why

The shared platform should support self-service application authentication while keeping each product's end-user identities and authorization independent. Uchiva is currently dependent on Cloudflare Access account approval and needs a dedicated identity provider before its authentication migration.

## What Changes

- Establish an opt-in, per-application identity service on Google Cloud, starting with a dedicated Firebase Authentication project for Uchiva.
- Configure approved origin and client registration boundaries, secure provider credentials, and project-specific token verification information for the application.
- Serve Uchiva’s Google and Apple web OAuth callbacks at `auth.uchiva.vhonta.dev` using Firebase Hosting and its managed TLS certificate.
- Track identity service and authentication-only Hosting costs within the shared budget and avoid enabling paid authentication methods by default.
- Preserve the existing brother's Firebase Spark project and current Uchiva authorization flow until separate application changes are ready.

## Capabilities

### New Capabilities

- `application-identity-service`: independently scoped user identity providers, trusted client configuration and billing controls.

### Modified Capabilities

## Impact

Infrastructure provisioning belongs in [infra](https://github.com/vhonta-dev/infra) and depends on `establish-platform-governance`. Connection of the future Uchiva backend identity to its identity project depends on `provide-shared-data-services`. Uchiva's local specs own signup, linking existing player identities, session management, account deletion, mobile/watch sign-in and authorization. The current production issuer remains active until the app migration is verified.
