# Proposal

## Why

A shared Kubernetes platform needs a repeatable application delivery process with clear ownership, verified releases and a reliable way to recover from failed deployments. GitOps also allows new apps to join the platform without being granted cluster administrator access.

## What Changes

- Establish Argo CD and a private regional container registry with per-project publishing permissions.
- Define reviewed, digest-pinned application deployments, project-scoped reconciliation, readiness verification and rollback.
- Keep Argo CD administration, reconciliation diagnostics and workload logs restricted to authorized operators.
- Establish HTTPS ingress and hostname management using a safe validation hostname before introducing production traffic.
- Provide a reusable onboarding procedure and prove it with a small synthetic workload.

## Capabilities

### New Capabilities

- `application-delivery`: build, publication, reviewed deployment, reconciliation and rollback contracts.
- `application-ingress`: HTTPS host routing, certificate renewal and safe DNS changes.

### Modified Capabilities

## Impact

Implementation belongs in [infra](https://github.com/vhonta-dev/infra) and depends on `establish-platform-governance` and `establish-shared-cluster`. The first real app delivery uses the selected contract in a later Uchiva migration. App-specific build and migration jobs remain with their application repositories. Cloudflare traffic and authoritative production DNS will stay in place until the cutover change.
