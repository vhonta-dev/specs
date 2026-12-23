# Spec Delta

## MODIFIED Requirements

### Requirement: Keep application connection semantics intact

The shared ingress SHALL preserve application request paths, required HTTP headers, and supported long-lived response streams. The platform SHALL allow bounded per-application request limits to protect other services and SHALL enable HTTP response compression (`br`/`gzip`) for compressible web and API responses while excluding Server-Sent Events (`text/event-stream`) and already-compressed image formats.

#### Scenario: An application opens a supported event stream

- **WHEN** an authorized client connects to a healthy service that emits `text/event-stream` events
- **THEN** the ingress bypasses response compression and forwards events incrementally within the configured connection lifetime

#### Scenario: A client fetches compressible web or JSON API content

- **WHEN** a client sends `Accept-Encoding: br, gzip` for a compressible HTML, JS, CSS, or JSON response exceeding the minimum compression threshold
- **THEN** the ingress returns a compressed response with appropriate `Content-Encoding` and `Vary` headers
