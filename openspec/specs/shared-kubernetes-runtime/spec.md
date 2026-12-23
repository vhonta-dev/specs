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

The platform SHALL expose only approved HTTP and HTTPS application ingress and the single reviewed UDP VPN transport endpoint to the public internet. The VPN transport SHALL authenticate enrolled device peers before admitting private administrative traffic. Administrative access, Kubernetes control-plane endpoints and private data services SHALL be restricted to authenticated and authorized operators or workloads.

#### Scenario: An internet client probes administrative ports

- **WHEN** an unauthenticated external client tries to connect to SSH or the Kubernetes API
- **THEN** the connection is denied

#### Scenario: A maintainer administers the node

- **WHEN** an authorized maintainer connects through the platform's identity-aware administration path
- **THEN** the maintainer can reach the authorized administrative interface without opening it publicly

#### Scenario: An internet client probes the administrative endpoints

- **WHEN** a client without an enrolled VPN device key attempts to access the private Argo CD interface or tries to use the VPN listener to reach administrative or data services
- **THEN** the private endpoints remain unreachable and the VPN transport does not admit administrative traffic

#### Scenario: The administrator enables private VPN access

- **WHEN** the approved VPN listener and administrative access configuration are deployed
- **THEN** the existing identity-aware IAP path, approved public application ingress and namespace isolation continue to operate with their existing access controls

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

### Requirement: Restrict external application notification egress

The platform SHALL provide a reviewed, bounded HTTPS egress path for Uchiva's approved Web Push providers while maintaining the default workload isolation, private Google API path and metadata denial. The application and platform SHALL enforce the approved push destination boundary.

#### Scenario: An enrolled Uchiva workload sends a notification

- **WHEN** the authorized workload connects to an approved Web Push provider
- **THEN** it can send the notification over trusted HTTPS within configured request and connection limits

#### Scenario: A workload attempts an unapproved destination

- **WHEN** a caller supplies a push URL targeting private or unrelated services, uses an unapproved hostname or tries to redirect an authorized notification
- **THEN** delivery is denied without reaching the unintended service

#### Scenario: Another application bypasses its egress policy

- **WHEN** a different namespace attempts to use Uchiva's notification egress path or access its workload credentials
- **THEN** the request is denied
