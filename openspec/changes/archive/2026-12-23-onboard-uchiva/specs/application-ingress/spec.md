# Spec Delta

## ADDED Requirements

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
