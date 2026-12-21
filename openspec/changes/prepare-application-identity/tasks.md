# Tasks

## 1. Provision the identity project

- [x] 1.1 Complete platform governance and confirm the dedicated Uchiva Firebase project ID, billing linkage and approved provider scope. Review the projected cost and budget inclusion, accounting for the free-tier social sign-in allowance.
- [x] 1.2 In the maintainer-run infra bootstrap root, provision the dedicated project and supported Firebase/Identity Platform resources with deletion protection. Verify the resulting project, enabled services, billing association and disabled metered authentication methods.
- [x] 1.3 Add the identity project to the agreed paid-project budget scope, verify its cost visibility and document that the brother's Spark project and current Uchiva production login configuration were untouched.

## 2. Register trusted clients and identity providers

- [x] 2.1 Register the approved Uchiva web, Android and iPhone client identities using the existing package/bundle IDs and verified signing certificate fingerprints and authorized origins. Verify each registration in Firebase against the current app/store identity.
  - Web, Android and iPhone registrations and authorized domains verified via the Firebase API on December 21, 2026. Owner supplied the SHA-1 and SHA-256 fingerprints of both active Play signing certificates (classical and post-quantum). Applied the reviewed bootstrap plan (one Android app updated) and verified the exact eight-fingerprint set including the debug and sideloaded release certificate fingerprints. Refreshed and verified the Android SDK configuration; refresh all client configuration after provider activation.
- [ ] 2.2 Provision an authentication-only Firebase Hosting association for `auth.uchiva.vhonta.dev` in the dedicated project and authorize the domain. Publish the exact required DNS-only records while preserving existing records and wildcard routing. Verify ownership, trusted HTTPS, reserved authentication endpoints, and the Hosting cost allowance within the existing account-wide budget.
  - Reviewed bootstrap plan imported the existing Hosting site and API, added the custom-domain association, and updated the site deletion protection and authorized domains (2 imported, 1 added, 2 changed, 0 destroyed). The live Firebase API confirmed the domain is authorized; the full bootstrap plan reported no changes. Owner DNS updates, ownership and TLS verification remain pending. The existing paid-project budget includes Hosting usage.
- [ ] 2.3 Configure Google and Apple provider settings using owner-approved OAuth/Apple credentials through a protected channel where the provider requires secret payloads. Register and verify `https://auth.uchiva.vhonta.dev/__/auth/handler` for both providers and confirm that public Firebase client configuration contains no server credential. Document credential rotation ownership.
  - Google sign-in enabled by the owner and live provider configuration verified. Refreshed the non-secret Android, iPhone and web SDK config; Google and Apple branded callback registration and Apple activation remain pending.

## 3. Verify scoped provider integration

- [x] 3.1 After `provide-shared-data-services`, grant the enrolled Uchiva backend identity only needed identity-project authorization through the bootstrap IAM configuration. Verify permitted user lifecycle API calls via short-lived credentials and deny access to an unrelated project.
  - Live K3s projected token exchange and scoped impersonation succeeded; synthetic create, lookup, update and delete succeeded. The non-runtime subject and provider configuration access were denied, identity-project permission test returned exactly four user-lifecycle permissions, unrelated-project permission test returned none, and user cleanup was verified. Private DNS reconciliation follows infra PR #28 review.
- [ ] 3.2 Use synthetic accounts and a disposable verification client to verify the configured issuer, audience, provider sign-in and identity administration flow. Reject a wrong-project token and delete synthetic accounts after verification.
  - Disposable loopback browser verification client prepared, but provider sign-in is deferred until the owner enables the providers. Resume using the local identity rollout evidence; verify both providers through the branded HTTPS callback, wrong-project rejection and user cleanup.
- [ ] 3.3 Document the non-secret client configuration (including branded web `authDomain`), issuer/audience, authorized domains, credential references, service and Hosting costs and verification results for Uchiva's local authentication proposal. Verify the current application release and production authentication still use their original flows.
  - Initial handoff in infra `docs/application-identity-runbook.md` and the ignored local `scripts/rollout-local/identity-rollout.local.md` records app IDs, token contract, budget, credential rotation procedure and passed backend verification. Provider credential references, refreshed client settings, social sign-in results and final private DNS reconciliation remain pending. Production authentication endpoints still rejected unauthenticated probes and the existing app/store identity was confirmed.

## Workflow follow-up

- Record the infra PR and the identity-provider handoff before archiving.
  - Implementation review: [infra PR #28](https://github.com/vhonta-dev/infra/pull/28) (draft pending verification).
- Make Uchiva's product-level sign-in, session linking and account deletion changes through its own OpenSpec root.
