# Proposal

## Why

The shared platform will support multiple pet projects on one billed GCP account. We need reliable, reviewable infrastructure changes and cost visibility before creating recurring resources.

## What Changes

- Connect Terraform to the existing protected GCS state bucket and establish reproducible infrastructure changes through GitHub Actions.
- Establish dedicated, short-lived deployment identities, reviewed changes, individual maintainer access and narrowly scoped permissions.
- Limit public CI output to safe status and aggregate change counts, with detailed infrastructure diagnostics available privately to authorized maintainers for seven days.
- Adopt the agreed Warsaw region and monthly budgets, track spend before promotional credits, and review material cost increases before provisioning.
- Verify the manually created project, billing account, budgets and bucket and bring agreed resources under management without replacing them.

## Capabilities

### New Capabilities

- `platform-change-control`: protected state, authenticated infrastructure automation, and review and recovery requirements.
- `platform-cost-controls`: predictable spending, cost visibility and review thresholds for shared resources.

### Modified Capabilities

## Impact

Implementation belongs in [infra](https://github.com/vhonta-dev/infra), using the existing Terraform root and new CI workflows. The shared store captures the controls that every hosted project depends on. Existing Play publishing and Cloudflare production remain outside this change. This is the prerequisite for the other platform proposals.
