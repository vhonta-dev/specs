# private-administrative-access Specification

## Purpose

Provide a convenient, individually authorized private network path for platform maintenance, with narrowly scoped connectivity, service-level credentials and dependable access recovery.

## Requirements

### Requirement: Enroll an individually approved administrator device

The platform SHALL permit at most one enrolled laptop in the initial VPN allocation, with a unique device key and assigned address for the approved maintainer. Enrollment and replacement SHALL require the owner's approval through an authenticated maintenance path. VPN and service private credentials SHALL be protected on their owning devices and excluded from public artifacts, infrastructure state, metadata and logs.

#### Scenario: An approved laptop connects

- **WHEN** the enrolled laptop initiates an authenticated encrypted VPN connection from an available internet connection
- **THEN** it can establish private connectivity using its assigned address, including after changing its external network

#### Scenario: An unapproved device attempts to connect

- **WHEN** an unenrolled device attempts a VPN handshake or an enrolled device presents a source address outside its allocation
- **THEN** no unauthorized private traffic is accepted

### Requirement: Limit the private administrative network path

The platform SHALL provide split-tunnel access only to the node's SSH port, Kubernetes API and Argo CD UI/API. The server SHALL independently enforce the enrolled source and destination allowlist, including against a client that changes its routes. Ordinary internet traffic SHALL continue to use the laptop's existing connection.

#### Scenario: The maintainer performs routine administration

- **WHEN** the approved laptop connects to the VPN and uses the appropriate service credentials
- **THEN** it can access the three administrative interfaces without opening separate IAP tunnels or Kubernetes port-forwards

#### Scenario: A connected peer exceeds the approved network scope

- **WHEN** the connected peer attempts direct access to Cloud SQL, arbitrary pod or service addresses, other host ports, VM metadata, another peer, or the internet through the VM
- **THEN** the traffic is denied by the server, even if the peer modifies its local routing configuration

### Requirement: Preserve separate administrative authentication

VPN enrollment SHALL establish device connectivity only. SSH SHALL require individual OS Login with MFA. Kubernetes access SHALL use a named maintainer identity with short-lived, MFA-authorized credentials and scoped permissions for routine diagnostics. Argo CD SHALL retain authenticated sessions, assigned RBAC and certificate-validated TLS over its private endpoint.

#### Scenario: A connected laptop lacks service credentials

- **WHEN** a connected peer requests SSH, the Kubernetes API or Argo CD without the required valid service credential
- **THEN** the corresponding service denies administrative access

#### Scenario: A scoped Kubernetes maintainer performs diagnostics

- **WHEN** the named maintainer uses a valid credential to inspect cluster health, authorized workload status, events, metrics or logs
- **THEN** the permitted diagnostic operations succeed, and attempts to read secrets, obtain other identities, execute arbitrary commands in pods, forward ports or mutate privileged resources are denied

#### Scenario: An Argo CD operator accesses deployment details

- **WHEN** an operator reaches the private Argo CD endpoint and authenticates using their assigned role
- **THEN** the UI and API enforce existing operational visibility and application restrictions with normal TLS verification

### Requirement: Revoke and recover private administrative access

The platform SHALL support persistent removal and replacement of the enrolled VPN key, scoped service credential renewal and revocation, and reproducible startup recovery. IAP SSH with individual MFA SHALL remain available for privileged bootstrap and recovery independently of VPN availability. A failure to establish the VPN's isolation controls SHALL prevent that VPN path from serving administrative traffic.

#### Scenario: An enrolled laptop is lost or replaced

- **WHEN** a maintainer revokes its peer key and associated administrative credentials through the recovery path
- **THEN** the old peer cannot establish further VPN connectivity or use the revoked authorization, including after node restart, and an approved replacement key can be enrolled

#### Scenario: The VPN or node is restarted

- **WHEN** the reviewed VPN configuration is reapplied or the node restarts
- **THEN** the approved peer and restricted endpoints recover with the isolation controls in effect, and IAP remains available if recovery fails

#### Scenario: The VPN is unavailable during maintenance

- **WHEN** the maintainer disables the VPN or its network becomes unreachable
- **THEN** the maintainer can reach the existing IAP SSH recovery path with individual MFA and can restore or disable the VPN without changing application ingress
