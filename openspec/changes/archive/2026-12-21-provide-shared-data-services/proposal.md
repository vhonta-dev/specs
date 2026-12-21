# Proposal

## Why

The shared platform needs durable, independently recoverable application data. Managed PostgreSQL and private object storage will remove the current network persistence bridge while allowing future apps to share infrastructure without sharing credentials or data.

## What Changes

- Provide one private managed PostgreSQL instance, with a separate database and runtime and migration roles per application.
- Provide private per-application object storage and protected backup exports with bounded retention.
- Provide workload-specific credentials and secure delivery of runtime secrets from Google Cloud.
- Establish backup and recovery checks, bounded connections and storage growth, and verify isolation between two synthetic application identities.

## Capabilities

### New Capabilities

- `shared-postgresql`: private database access, application isolation, capacity protection and recovery.
- `application-object-storage`: private application-owned objects and protected exports.
- `application-workload-identity`: least-privilege cloud access and secure delivery of application secrets.

### Modified Capabilities

## Impact

Implementation belongs in [infra](https://github.com/vhonta-dev/infra) and depends on `establish-platform-governance`, `establish-shared-cluster` and `establish-gitops-delivery` so operational workloads can be reconciled through GitOps. The first empty database and storage allocation is for Uchiva. Uchiva owns its application schema, D1 import, avatar migration and application integration in later changes. This change uses synthetic data only.
