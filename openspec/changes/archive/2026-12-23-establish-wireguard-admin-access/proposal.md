# Proposal

## Why

Routine administration of the shared K3s platform currently requires an IAP SSH session and additional port-forwarding for each private administrative service. A device-scoped WireGuard connection will let the sole maintainer access the approved interfaces directly from their laptop while preserving the platform's existing access and cost controls.

## What Changes

- Establish a split-tunnel WireGuard VPN on the existing Warsaw K3s VM and reserved external IP, with one approved laptop peer.
- Provide direct private access to SSH, the Kubernetes API and the Argo CD UI/API. Each interface retains its own authentication and authorization. Direct Kubernetes access uses a named, scoped maintainer identity for operational diagnostics.
- Permit only the reviewed WireGuard UDP listener in addition to the existing public application ingress. Restrict decrypted traffic to the three approved endpoints and preserve IAP SSH for recovery and privileged bootstrap.
- Define device enrollment, key protection, credential renewal, revocation, startup recovery and verification of isolation from application workloads and other private resources.
- Reuse the current VM and address with a reviewed allowance for incremental administrative traffic and node capacity. Direct Cloud SQL access, additional devices, internet gateway service and product deployment changes are outside this enrollment.

## Capabilities

### New Capabilities

- `private-administrative-access` — individually enrolled devices, scoped administrative connectivity, service authentication, credential recovery and revocation.

### Modified Capabilities

- `shared-kubernetes-runtime` — allow the authenticated WireGuard transport endpoint alongside the existing approved public application ingress, retaining private administrative TCP endpoints and workload isolation.

## Impact

Implementation belongs in [infra](https://github.com/vhonta-dev/infra), using the existing platform Terraform root, host bootstrap and reviewed platform configuration. It builds on `establish-platform-governance`, `establish-shared-cluster` and `establish-gitops-delivery`. The initial VPN serves the platform operator; the application delivery, data service and workload identity boundaries continue to apply. The change is independent of Uchiva's application identity migration.
