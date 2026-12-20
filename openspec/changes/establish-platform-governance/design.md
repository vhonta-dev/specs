# Design

## Context

The public `vhonta-dev/infra` repository has a Terraform root with the Google provider, a partially configured GCS backend using the `platform` prefix, and Warsaw as the default region. The project and state bucket were created manually. The exact project, bucket and billing account identifiers and existing budget IDs will be verified during bootstrap.

## Goals / Non-Goals

**Goals**

- Establish a reliable, keyless GitHub Actions path for routine platform changes.
- Protect the state, budget configuration and privilege boundaries before provisioning recurring services.

**Non-Goals**

- Provisioning the VM, Cloud SQL, application storage or a deployment.
- Changing the current Google Play JSON credential or the brother's Firebase project.

## Decisions

1. **Separate privileged bootstrap from routine changes.** Use a small maintainer-run Terraform root under `terraform/bootstrap/` for the state backend policy, billing budgets, API enablement and deployment identity trust and permissions. Keep the existing root and `platform` prefix for runtime resources. A single root with project IAM administration in the CI identity would simplify setup but grant unnecessary escalation capabilities. Privileged IAM and budget updates can be reviewed and applied by a named maintainer with local application default credentials.

2. **Adopt existing resources.** Verify the manually created bucket's region, uniform access, public access prevention, soft-delete/versioning configuration and current IAM. Import the bucket and any matching budgets into the bootstrap root after checking the plan for unintended replacement. Use a separate `bootstrap` state prefix, with access to the `platform/` managed folder scoped to CI identities and administrative access retained by maintainers. Test the actual backend's list, lock and object permissions. If folder-level isolation is incompatible with the backend, use a small separate private bootstrap-state bucket. Keep bucket deletion protected and retain recent state versions with a bounded lifecycle. [GCS backend](https://developer.hashicorp.com/terraform/language/backend/gcs) · [GCS managed folders](https://cloud.google.com/storage/docs/managed-folders)

3. **Authenticate using federation.** Bootstrap a dedicated GitHub Actions workload identity pool/provider and deployment identity limited to the numeric repository and organization IDs, trusted workflow and protected deployment branch or environment. Provide only required project-scoped roles and resource-level bindings, including access to the platform state. Separate infrastructure plan/apply identities where their permissions differ. Application build identities and the Play publisher remain independently scoped. [Google Cloud workflow federation](https://cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines)

4. **Use protected CI with a review gate.** Ordinary PR checks run `fmt`, backend-disabled init and validation without cloud credentials. The trusted workflow on the approved revision authenticates and generates a plan, emits an action summary and updated cost estimate for review, then applies the same reviewed plan through a protected GitHub environment. Use a restricted, short-lived private plan location if separate jobs need the saved binary plan. Avoid publishing raw plan or state in public Actions logs or artifacts. Serialize applies and verify the resulting state. Supply `GCP_PROJECT_ID`, `TF_STATE_BUCKET` and federation identifiers as ordinary GitHub variables.

5. **Observe underlying costs.** Use actual-spend thresholds of 50%, 75%, 90% and 100% and a 100% forecast alert on the two agreed CZK budgets, excluding promotional credits while retaining ordinary free-tier savings. Verify both notifications and visibility in Billing reports even during the trial. Budgets support alerts and human intervention. Compute Engine and Cloud SQL require resource limits and review instead of assuming enforced spend caps. [Budget alerts](https://cloud.google.com/billing/docs/how-to/budgets)

## Risks / Trade-offs

- Bootstrap privilege access remains a deliberate, occasional maintainer operation. Keep security-sensitive changes in the restricted bootstrap root.
- A public repository makes workflow output public. Review sensitive plans through the protected mechanism.
- Billing alerts can lag and the invoice includes currency/tax considerations. Keep a margin below 2,300 CZK, review forecast cost and trial expiry, and confirm the paid billing account before production.
- Incorrect import or IAM changes could lock out operators. Inspect existing resources and preserve a working human administration path before changing access.

## Migration Plan

1. Confirm identifiers, billing status, current IAM and existing budget settings.
2. Initialize the private backend using maintainer credentials and import matching resources.
3. Review the bootstrap plan and apply approved state protection, budget, identity and API changes.
4. Configure protected GitHub Actions variables and environments. Verify a trusted no-change cloud plan and a backend-disabled PR check.
5. Document state recovery, credential revocation and budget review. Recover a test state version in isolation before onboarding billable services.

The existing Cloudflare production deployment is unaffected throughout. If CI trust fails, revoke the federation binding and continue with the reviewed maintainer-run Terraform path while fixing the configuration.
