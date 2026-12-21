# shared-kubernetes-runtime Specification

## Purpose

Provide a small, continuously running and recoverable runtime in Warsaw with predictable capacity and isolation for independently maintained applications.

## Requirements

### Requirement: Provide bounded application hosting

The platform SHALL host approved workloads continuously in `europe-central2` with a fixed, reviewed initial allocation. Each application SHALL have a distinct namespace and configured CPU and memory requests, limits and namespace quotas.

#### Scenario: An application has been idle

- **WHEN** a deployed healthy service receives a new request after inactivity
- **THEN** its running workload can handle the request without requiring a platform container cold start

#### Scenario: A workload exceeds its allocation

- **WHEN** an application attempts to create or consume resources exceeding its namespace allocation
- **THEN** the platform enforces the limit or rejects the additional workload, preserving capacity for other namespaces

### Requirement: Restrict network exposure

The platform SHALL expose only approved HTTP and HTTPS application ingress to the public internet. Administrative access, Kubernetes control-plane endpoints and private data services SHALL be restricted to authenticated and authorized operators or workloads.

#### Scenario: An internet client probes administrative ports

- **WHEN** an unauthenticated external client tries to connect to SSH or the Kubernetes API
- **THEN** the connection is denied

#### Scenario: A maintainer administers the node

- **WHEN** an authorized maintainer connects through the platform's identity-aware administration path
- **THEN** the maintainer can reach the authorized administrative interface without opening it publicly

### Requirement: Isolate application workloads

The platform SHALL enforce namespace-scoped access, restricted workload privileges and network boundaries between independent applications. Ordinary app workloads SHALL be unable to access host credentials or administer other namespaces.

#### Scenario: Two synthetic applications are deployed

- **WHEN** an application attempts to use the other application's Kubernetes resources or private network endpoints
- **THEN** the operation is denied unless an explicit shared-service policy permits the destination

#### Scenario: A workload attempts elevated privileges

- **WHEN** an ordinary application deploys a privileged container, host network access or an unauthorized host volume
- **THEN** admission rejects the workload

### Requirement: Observe and recover the shared runtime

Operators SHALL be able to observe node and workload health, resource saturation and failure conditions. The initial single-node platform SHALL support reproducible recovery from node loss using reviewed configuration and protected recovery material.

#### Scenario: The node becomes unhealthy

- **WHEN** the runtime is unavailable or approaches a critical capacity threshold
- **THEN** operators receive an alert and can identify the affected resource

#### Scenario: A node must be replaced

- **WHEN** the existing node cannot be recovered in place
- **THEN** operators can rebuild the runtime with its approved configuration, re-establish administrative controls and reconnect authorized workloads without relying on the failed node as the sole copy of application data
