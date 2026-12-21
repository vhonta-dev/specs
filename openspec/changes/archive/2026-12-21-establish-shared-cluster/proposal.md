# Proposal

## Why

Uchiva currently runs behind a Cloudflare Worker and container that can become cold between matches. A small, continuously running Kubernetes platform will provide a shared runtime for Uchiva and future applications while maintaining clear isolation and predictable costs.

## What Changes

- Establish a private network and one always-on K3s node in Warsaw, initially sized for the pilot workload.
- Provide a shared ingress address, restricted administrative access, baseline application namespace isolation, and resource limits.
- Establish platform health monitoring, secure maintenance and a rehearsed node recovery procedure.
- Keep production routing on the existing platform while the shared cluster is proven.

## Capabilities

### New Capabilities

- `shared-kubernetes-runtime`: low-cost application hosting, network exposure, tenant boundaries, capacity and operator recovery.

### Modified Capabilities

## Impact

Implementation belongs in [infra](https://github.com/vhonta-dev/infra) and depends on `establish-platform-governance`. Terraform owns cloud resources and repeatable node bootstrap. Kubernetes manifests own the cluster policies. GitOps and data services build on this runtime in subsequent changes. No app is migrated and no existing DNS record is changed by this proposal.
