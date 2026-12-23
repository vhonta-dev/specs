# VHonta Dev shared specifications

This repository is the OpenSpec store for changes that span projects in [vhonta-dev](https://github.com/vhonta-dev). Its store ID is `vhonta-dev-specs`.

Shared specifications cover the Google Cloud platform, Kubernetes, GitOps deployments, application integration contracts, security, reliability, and resource budgets. Uchiva is the first application to use the platform. Product-specific requirements live with their respective application repositories.

## Repositories

- [infra](https://github.com/vhonta-dev/infra) manages the shared cloud platform with Terraform and GitOps.
- [uchiva](https://github.com/vhonta-dev/uchiva) contains Uchiva's application code and product specifications.
- [Uchiva GCP migration (archived)](https://github.com/vhonta-dev/uchiva/tree/main/openspec/changes/archive/2026-12-23-migrate-to-gcp) records the completed application migration.

## Getting started

Install [OpenSpec](https://openspec.dev/docs/installation) with store support, then run these commands from this repository's root:

```sh
openspec store register .
openspec store doctor vhonta-dev-specs
openspec status --store vhonta-dev-specs
```

The registration records the local checkout on your machine. Keep this checkout current with Git before working on shared changes.

## Working on changes

- `openspec/specs/` contains the current shared requirements.
- `openspec/changes/` contains proposals, spec deltas, designs, and implementation tasks.
- `openspec/changes/archive/` preserves completed changes.

Use the shared store for cross-project proposals, for example:

```sh
openspec new change establish-shared-platform --store vhonta-dev-specs
openspec status --change establish-shared-platform --store vhonta-dev-specs
```

Review the proposal and specs in a pull request before implementation. Link the implementation pull requests in the participating repositories to the shared change. When a change also alters a product's requirements, update its local specs. Archive the shared change after the implementation has been verified across the participating repositories.

OpenSpec stores use ordinary Git branches and pull requests. Pull the approved specs before implementing changes, and use the explicit `--store vhonta-dev-specs` flag when working on shared changes from an application repository. See the [OpenSpec stores guide](https://openspec.dev/docs/stores).

This repository is public. Keep credentials, keys, Terraform state, user data, and other sensitive values in their designated private storage.
