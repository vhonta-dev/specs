# Spec Delta

## MODIFIED Requirements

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
