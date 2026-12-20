# Tasks

## 1. Provision the identity project

- [ ] 1.1 Complete platform governance and confirm the dedicated Uchiva Firebase project ID, billing linkage and approved provider scope. Review the projected cost and budget inclusion, accounting for the free-tier social sign-in allowance.
- [ ] 1.2 In the maintainer-run infra bootstrap root, provision the dedicated project and supported Firebase/Identity Platform resources with deletion protection. Verify the resulting project, enabled services, billing association and disabled metered authentication methods.
- [ ] 1.3 Add the identity project to the agreed paid-project budget scope, verify its cost visibility and document that the brother's Spark project and current Uchiva production login configuration were untouched.

## 2. Register trusted clients and identity providers

- [ ] 2.1 Register the approved Uchiva web, Android and iPhone client identities using the existing package/bundle IDs and verified signing certificate fingerprints and authorized origins. Verify each registration in Firebase against the current app/store identity.
- [ ] 2.2 Configure Google and Apple provider settings using owner-approved OAuth/Apple credentials through a protected channel where the provider requires secret payloads. Verify the correct provider/redirect configuration and that public Firebase client config contains no server credential. Document credential rotation ownership.

## 3. Verify scoped provider integration

- [ ] 3.1 After `provide-shared-data-services`, grant the enrolled Uchiva backend identity only needed identity-project authorization through the bootstrap IAM configuration. Verify permitted user lifecycle API calls via short-lived credentials and deny access to an unrelated project.
- [ ] 3.2 Use synthetic accounts and a disposable verification client to verify the configured issuer, audience, provider sign-in and identity administration flow. Reject a wrong-project token and delete synthetic accounts after verification.
- [ ] 3.3 Document the non-secret client configuration, issuer/audience, authorized domains, credential references, service cost and verification results for Uchiva's local authentication proposal. Verify the current application release and production authentication still use their original flows.

## Workflow follow-up

- Record the infra PR and the identity-provider handoff before archiving.
- Make Uchiva's product-level sign-in, session linking and account deletion changes through its own OpenSpec root.
