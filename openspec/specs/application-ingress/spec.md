# application-ingress Specification

## Purpose

Expose approved applications securely through a shared ingress while retaining clear hostname ownership and safe DNS change procedures.

## Requirements

### Requirement: Route approved hostnames securely

The platform SHALL route an approved application hostname to its designated service over HTTPS with a valid certificate and automated renewal. Unknown hostnames SHALL receive a safe default response rather than another application's content.

#### Scenario: An approved hostname receives a request

- **WHEN** a client resolves and requests an application's configured hostname
- **THEN** the ingress presents a certificate valid for that hostname and forwards requests to the intended service

#### Scenario: A client requests an unknown hostname

- **WHEN** the TLS or HTTP hostname does not match an approved application route
- **THEN** the request is rejected or receives a safe default response without exposing another application's service

#### Scenario: An application requests an already assigned hostname

- **WHEN** a deployment requests a hostname allocated to another application
- **THEN** the conflicting route is denied and the original application retains its hostname

### Requirement: Keep application connection semantics intact

The shared ingress SHALL preserve application request paths, required HTTP headers and supported long-lived response streams. The platform SHALL allow bounded per-application request limits to protect other services.

#### Scenario: An application opens a supported event stream

- **WHEN** an authorized client connects to a healthy test service that emits streamed events
- **THEN** the ingress forwards events incrementally within the configured connection lifetime

### Requirement: Verify DNS and certificates before production routing

Hostname provisioning SHALL verify control of the requested domain, address resolution and certificate readiness. Production DNS changes SHALL be treated as a reviewed cutover with a recorded previous configuration and recovery steps.

#### Scenario: A platform validation route is prepared

- **WHEN** maintainers configure an approved non-production hostname
- **THEN** they can verify resolution, HTTPS and application routing while current production records continue serving their existing destinations

#### Scenario: An authoritative DNS change is proposed

- **WHEN** a change would modify nameservers or existing domain records
- **THEN** maintainers review the existing record inventory, required verification and mail records, DNSSEC configuration, TTLs and recovery steps before applying it

### Requirement: Route the Uchiva production origin

The platform SHALL assign `uchiva.vhonta.dev` to the Uchiva HTTPS service with a trusted automatically renewed certificate. The cutover SHALL preserve `auth.uchiva.vhonta.dev` as the dedicated Firebase Hosting authentication domain and preserve unrelated DNS records.

#### Scenario: An operator validates the destination before production cutover

- **WHEN** the approved Uchiva destination is prepared for deployment
- **THEN** maintainers can verify trusted HTTPS, public showcase and API routing, authenticated event streaming and hostname isolation without prematurely enabling production writes

#### Scenario: Production routing is switched

- **WHEN** maintainers approve the verified data and application cutover
- **THEN** ordinary web and native requests to the existing production origin reach the reviewed Uchiva service over HTTPS
- **AND** the branded Firebase authentication callbacks continue to reach Firebase Hosting using trusted HTTPS

#### Scenario: The destination fails before accepting production writes

- **WHEN** DNS or destination validation detects a failed cutover
- **THEN** maintainers can restore the recorded previous application route while preserving unrelated services and callback records
