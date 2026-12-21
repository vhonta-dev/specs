# Tasks

## 1. Bootstrap the protected Terraform backend

- [x] 1.1 In `infra`, inventory the infrastructure project ID, billing account, existing budget IDs, state bucket, region, IAM and local CLI authentication. Verify Billing and GCS metadata against the agreed settings and record non-secret configuration inputs.
- [x] 1.2 Add the maintainer-run `terraform/bootstrap/` root with a protected backend and document initialization for both roots. Run backend-disabled init, format and validate checks for each.
- [x] 1.3 Adopt the existing bucket and any matching budgets using import and protect state storage. Review a plan demonstrating no replacement or loss of the existing bucket. Verify a maintainer can lock, write and recover a synthetic state version in an isolated test path.

## 2. Establish budget and identity controls

- [x] 2.1 Manage the 2,300 CZK paid-projects and 1,700 CZK platform-project budgets with actual and forecast thresholds, excluding promotional credits. Verify scope, recipients and the underlying spend view in Cloud Billing, and document anomaly response and trial expiration checks.
- [x] 2.2 Define required service APIs, scoped human access, dedicated Terraform automation identity and GitHub federation in the bootstrap root. Review IAM changes, verify maintainer MFA and inspect the deployed trust conditions and role scopes for the intended identities.
- [x] 2.3 Document the scope of bootstrap versus routine platform permissions and the cost-estimate requirement for resource changes. Verify the approved roles and initial $100-equivalent budget against the intended account.
- [x] 2.4 Create the separate private diagnostics bucket with seven-day lifecycle and scoped writer/reviewer access. Verify public access is denied, the lifecycle is configured and an authorized maintainer can retrieve a synthetic diagnostic object.

## 3. Introduce the infrastructure delivery workflow

- [x] 3.1 Add GitHub Actions PR checks with pinned dependencies, both Terraform roots, backend-disabled initialization, fmt and validate. Verify a PR/fork run succeeds without cloud or state credentials.
- [x] 3.2 Configure protected branch/environment and trusted plan/apply workflows with federation, runtime input variables, serialized state access, an allowlisted aggregate public plan summary and private seven-day review material. Demonstrate a reviewed no-change platform plan and apply from the expected revision. Verify the trusted identity can lock and write platform state, that privileged state is inaccessible to it, and that unrelated repository or untrusted workflow credentials are denied.
- [x] 3.3 Capture raw authenticated Terraform and supporting-command stdout/stderr privately on success and failure, suppress tracing, and expose only an approved status, aggregate counts and run reference. Test with synthetic sensitive and operational values in both successful and failing commands, including an upload failure, and verify that public logs, summaries, comments and artifacts contain none of those values. Verify that authorized maintainers can retrieve the private diagnostics.
- [x] 3.4 Add and exercise the maintainer recovery and credential-revocation runbook, including recovery of a synthetic state version, failed apply handling, private diagnostic lookup and a check that secrets/saved plans are absent from public Git and CI artifacts.

## Workflow follow-up

- Approved implementation PR: [vhonta-dev/infra#2](https://github.com/vhonta-dev/infra/pull/2) (merged).
- Governance verification: [protected no-change deployment](https://github.com/vhonta-dev/infra/actions/runs/50664259931) succeeded for plan and approved apply with zero resource changes, a no-change verification, observed platform state generation, private diagnostic retrieval and denied privileged-state reads for both CI identities. [Federation denial](https://github.com/vhonta-dev/infra/actions/runs/50663981055) passed; branch and environment protections and deployed trust attributes were inspected.
- Output-boundary tests passed including synthetic sensitive values, failing commands and upload failure. Public success/failure logs contained no checked private identifiers or synthetic values, artifact listings were empty, and Git history contained no tracked state, plans, local variables or inventory.
- Recovery verification used the previously exercised isolated versioned-state recovery, synthetic failed-apply handling, private diagnostics lookup and the revocation runbook command walkthrough with the actual denied untrusted workflow. The healthy production federation remained enabled.
