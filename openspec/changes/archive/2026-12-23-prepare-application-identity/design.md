# Design

## Context

Uchiva's current product specs describe Cloudflare Access and app-managed sessions. Its existing Android application ID is `dev.vhonta.uchiva`, its iPhone bundle ID is `dev.vhonta.uchiva.ios`, and the production origin is `https://uchiva.vhonta.dev`. These identities and their signing arrangements are preserved. The brother's project already uses Firebase Spark.

## Goals / Non-Goals

**Goals**

- Establish the dedicated identity-provider project and secure configuration handoff for Uchiva.
- Support Google and Apple provider setup within the agreed small-user budget.
- Provide a branded OAuth callback domain, `auth.uchiva.vhonta.dev`, for both providers.

**Non-Goals**

- Changing the app login flow, sessions, player mapping, watch pairing, account deletion or authorization.
- Migrating existing users, changing existing production DNS records, app signing or Google Play publishing credentials.

## Decisions

1. **Separate its identity project.** Create a dedicated Uchiva Google Cloud project, enable Firebase and Identity Platform and link it to the agreed billing account after reviewing the incremental cost. Use the reviewed maintainer-run Terraform bootstrap root for project creation and identity-project IAM. Manage supported Firebase project, Identity Platform settings and client registration declaratively where safe. Firebase's Terraform support is evolving and enabling Identity Platform is an irreversible project upgrade. A shared cross-application Firebase user pool would couple unrelated account lifecycles and billing decisions. [Firebase Terraform support](https://firebase.google.com/docs/projects/terraform/get-started)

2. **Register approved clients.** Use the existing Android and iPhone application identities and approved web origins. Obtain the actual Play App Signing and supported debug/release certificate fingerprints from the owner. Register only required domains and redirects. Configure Google and Sign in with Apple for Uchiva, with the Apple Services ID, team and key details supplied through a protected setup. If the provider configuration requires secret payloads that would otherwise be persisted in Terraform state, configure those values through the restricted provider console or API and retain a secret reference and rotation procedure. Public Firebase configuration can be supplied to the app separately. A temporary staging identity project or emulator provides isolation for testing the later application migration. [Firebase authorized domains](https://firebase.google.com/docs/auth/faq-and-troubleshooting) · [Apple provider setup](https://firebase.google.com/docs/auth/android/apple)

3. **Use scoped server access.** Bind the Uchiva backend's dedicated federated workload identity to a narrowly scoped identity-project service account for necessary user lifecycle actions. Verify the supported Firebase Admin SDK/Google API credential path with short-lived federated credentials in a disposable test workload. Avoid relying on the VM identity. Hand off the issuer, audience, public client config and administrative identity reference to the application team. The subsequent local Uchiva change defines token verification, stable player linking and app sessions; this infrastructure change validates the provider and its access boundary only. [Firebase Admin setup](https://firebase.google.com/docs/admin/setup)

4. **Control costs and consent.** The expected user count fits the published Firebase Authentication with Identity Platform no-cost social sign-in allowance of 50,000 monthly active users on Blaze. Track the new project's usage within the overall budget. Disable metered phone/SMS auth and unrelated paid services by default. Keep the brother's Spark project on its original plan unless separately enrolled. [Firebase Auth pricing](https://firebase.google.com/docs/auth/#usage_limits)

5. **Use a branded authentication domain.** Associate `auth.uchiva.vhonta.dev` with the dedicated identity project’s Firebase Hosting site. Manage the supported site, custom-domain association and Firebase authorized-domain configuration through the maintainer-run bootstrap root. Add only the required DNS-only records for this specific hostname (including Google’s ownership and certificate validation records) at the authoritative Cloudflare DNS provider. Preserve existing DNS and production routing, including wildcard records. Verify the managed TLS certificate and the Firebase reserved authentication endpoints before testing providers. Register `https://auth.uchiva.vhonta.dev/__/auth/handler` in the Google OAuth web client and Apple Services ID and hand off `auth.uchiva.vhonta.dev` as the web SDK `authDomain`; retain the existing project ID, issuer and audience. The Firebase-provided domain remains available for setup and recovery. Use the Hosting site only for Firebase authentication helpers. The app’s local proposal owns browser integration, including testing popup sign-in and redirect behavior with browser storage restrictions. [Custom OAuth domains](https://firebase.google.com/docs/auth/web/google-signin#customizing-the-redirect-domain-for-google-sign-in) · [Hosting custom domains](https://firebase.google.com/docs/hosting/custom-domain) · [Redirect best practices](https://firebase.google.com/docs/auth/web/redirect-best-practices)

6. **Budget the authentication-only domain.** Firebase Hosting includes 10 GB of storage and 10 GB/month of transferred data at no charge on the current plan; the expected volume of authentication helper requests fits this allowance. Incremental planned Hosting spend is 0 CZK/month within those quotas. Track Hosting usage under the existing paid-project budget. The Blaze plan charges for excess usage, currently $0.026/GB of storage and $0.15/GB of monthly transfer. Review actual usage with authentication costs, keep the site limited to authentication helper endpoints, and require separate review for hosting application assets or unrelated services. [Hosting usage and pricing](https://firebase.google.com/docs/hosting/usage-quotas-pricing)

## Risks / Trade-offs

- Provider credentials, signing fingerprints and Apple identifiers must match the existing app/store registrations. Verify these with the owner before configuration.
- Enabling billing creates a potential variable cost even with free-tier social sign-in. Review the budget scope and usage thresholds before enabling the service.
- Federated administrative access must be verified with the intended SDK and APIs. If an SDK operation fails, resolve its credential path using scoped short-lived Google API access before product cutover.
- DNS propagation and certificate provisioning can delay use of the branded hostname. Verify HTTPS and both callback flows before application cutover.
- Provider configuration changes or project mismatch can invalidate sign-in. Start with a new identity project and synthetic accounts so production Access remains available.

## Migration Plan

1. After governance, review identity-project ID and billing scope, then create and configure the dedicated project with deletion protection.
2. Register approved clients. Provision the authentication-only Hosting association, verify the exact DNS records and managed certificate, and configure both providers with the branded callback URI using the verified app/store identifiers and authorized origins.
3. After the data-services identity capability is available, grant the narrow backend identity access and verify token and admin operations using synthetic accounts. Verify a mismatched identity project is rejected.
4. Record non-secret client configuration and secret/identity references for the later Uchiva authentication proposal.
5. Clean up synthetic accounts. Preserve the current production authentication flow until the local product change and cross-repo cutover are verified.

## Open Questions

- Confirm the exact dedicated Firebase project ID, provider credentials and signing certificate fingerprints during enrollment. These values can be supplied without changing the agreed identity boundary.
