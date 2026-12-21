# Design

## Context

The shared K3s node and GitOps delivery contract already support the Uchiva namespace, AppProject, private Artifact Registry allocation and the Cloud SQL database and GCS buckets enrolled in `terraform/enrollment/data-services.json`. The current ingress hostname registry contains only the synthetic validation service. The owner has configured the separate Firebase project `vhonta-uchiva-auth` and branded authentication domain. The shared identity change still requires final real provider-flow verification and handoff.

The Uchiva repo owns the application migration, PostgreSQL schema, data import and validation, session/authentication and updated mobile clients. This change implements infrastructure in [infra](https://github.com/vhonta-dev/infra), coordinating with [migrate-to-gcp](https://github.com/vhonta-dev/uchiva/tree/main/openspec/changes/migrate-to-gcp).

## Goals / Non-Goals

**Goals**

- Enroll and host the tested production image through the existing reviewed delivery path.
- Reuse the assigned runtime, data services and identity permissions with bounded connections, resources and protected operations.
- Prepare trusted HTTPS and validate the cutover while the current production route remains authoritative.

**Non-Goals**

- A new cluster, database instance, public registry, load balancer, static workload key or public administrative interface.
- Multi-replica delivery, migration of the parent DNS zone, or changes to unrelated application resources.
- Product signup, approval, schema or client behavior, which the Uchiva change defines.

## Decisions

### Reuse the established GitOps delivery flow

Follow `gitops/apps/template/README.md` and `docs/gitops-delivery-runbook.md`. Bind the exact protected-main Uchiva publishing workflow reference and numeric repository ID using the bootstrap `uchiva_publisher` enrollment. The approved GitHub environment and narrowly scoped short-lived writer grant may publish into the Uchiva repository only. The protected platform plan applies the reviewed resources. Kubelet continues using the enrolled private registry reader and renewable credential provider. Verify denied cross-repository push and private pulls after credential expiry.

Add `gitops/apps/uchiva` manifests, using the existing AppProject and namespace, an immutable reviewed image digest, source annotation, bounded resources, non-root security context, ClusterIP and liveness/readiness probes. Use the private operator Application renderer to supply the actual registry prefix while preserving the reviewed digest. Start with one replica and Recreate strategy so the application pool plus notification listener does not exceed the aggregate five runtime connections. Measure memory, CPU and connection usage under representative SSE, scoring, avatar and push workload within the existing quota (250m CPU requests, 500m limits, 256Mi memory requests, 512Mi limits, four pods). If the measured allocation requires change, review it against other namespace headroom and the existing shared budget before increasing it. Protect active and rollback digests with the established tags and review the cleanup preview. Argo administration and diagnostic output remain private.

Execute schema migrations and import in `uchiva-operations` with the existing migration role and protected maintainer execution path. The app's runtime image provides a migration entry point, but schema changes do not run automatically during ordinary startup. Use a digest-pinned, reviewed one-off operational Job with bounded resources, the migration secret and private connectivity. Stage the encrypted export and required avatar data through approved private operator/storage transfer. Supply only the temporary access necessary for the import, revoke it after verification, and keep source data and user identities out of public workflows. Use the established daily independent export and verified restore procedure, comparing data in an isolated recovery database. Runtime and migration stay unable to access backup exports except through their separately assigned operations identities.

### Provide scoped runtime configuration

Use the existing `data-contract` ConfigMap, runtime DB password from External Secrets, instance CA and `verify-ca` connection, direct federated runtime GCS credentials and projected service-account token. Mount the dedicated identity-project impersonation configuration separately for Firebase administrative operations using the existing `uchiva/runtime` subject, the reviewed project-specific user lifecycle permissions, and renewable tokens. Verify the approved certificate and identitytoolkit endpoints resolve via the private Google API path and that the actual app SDK clients work with the provisioned credentials. Avoid global ADC confusion by explicitly selecting the GCS and Firebase credential configurations.

Create only the required per-Uchiva Secret Manager entries for session signing/rotation, session recovery encryption, and Web Push private key and associated configuration. Extend the existing scoped runtime-secrets ExternalSecret references, with each secret restricted to its named workload identity. Generate new application signing and recovery keys during enrollment. Transfer the existing VAPID key securely if available, otherwise coordinate re-subscription with the app migration. Supply public Firebase configuration and verified owner Firebase UID through reviewed application configuration, with the owner UID established from the verified identity handoff. No user or service-account private key, secret payload, production dump, or raw token is placed in Git, Terraform variables, manifests or CI logs.

Use the private assets allocation for application objects and independently retained deletion receipts needed to reconcile a database restore. Keep receipt objects in a distinct protected prefix with access restricted to the enrolled application and authorized recovery operator. Apply an agreed bounded retention covering relevant backups and ensure avatar lifecycle cleanup cannot target receipt objects. Use the storage maintainer or an explicitly reviewed prefix-scoped restore grant to read receipts in an isolated recovery drill. Keep export protection and runtime denial of export access intact.

### Add an app-specific restricted external egress path

The existing tenant NetworkPolicies allow DNS, private PostgreSQL and the private Google API VIP. The previous Worker sent encrypted Web Push requests to Apple, Google, Mozilla and the approved Windows push service hosts. Keep those sends working through a small, isolated, app-specific HTTPS CONNECT egress proxy Deployment and ClusterIP in Uchiva. Give the proxy no runtime cloud identity, DB secret or mounted credentials; explicitly assign approved namespace ingress and an egress rule for DNS and public HTTPS only, excluding private, loopback, link-local, metadata, service/pod, reserved and other internal address ranges. Keep the existing default network boundary and app connectivity to the private Google VIP.

The proxy accepts CONNECT only to exact approved hosts and the existing bounded Windows hostname pattern on port 443. Resolve destinations, reject non-public addresses and pin the approved resolution for the outbound connection to prevent DNS rebinding. Enforce bounded concurrent connections and timeouts. The application preserves end-to-end TLS verification, validates destination URL, forbids redirects and uses the proxy only for Web Push. Review the existing namespace-wide internal egress policy and proxy network scope; deny other namespaces and keep ordinary runtime from arbitrary internet egress. Adjust quota only if representative tests require additional capacity. A broad HTTPS egress rule for the application would remove its independent destination boundary.

### Prepare the hostname and certificate before switching traffic

Add production hostname ownership and per-route request limits to the shared hostname/admission registry. Add a temporary approved validation hostname if necessary with separate synthetic data and explicitly approved Firebase client origin. Production uses `uchiva.vhonta.dev`, DNS-only A routing to the existing reserved ingress address, and Traefik's current Let's Encrypt DNS-01 resolver. Preserve `auth.uchiva.vhonta.dev` and its Firebase Hosting ownership/certificate records. The authoritative parent remains Cloudflare DNS.

The current Traefik resolver manages the delegated Google Cloud DNS validation zone and its exact federated identity. Delegate only the production ACME challenge by a DNS-only CNAME from `_acme-challenge.uchiva.vhonta.dev` to an approved unique challenge name in that managed validation zone, after inspecting existing challenge records and DNSSEC. Traefik's ACME client supports CNAME delegation. Verify actual scoped DNS permissions, record propagation and renewal, and apply reviewed changes if the existing permissions need adjustment. This avoids delegating the whole Uchiva subtree or granting access to the parent DNS account. [Traefik DNS-01 configuration](https://doc.traefik.io/traefik/https/acme/) · [Lego Google Cloud DNS provider](https://go-acme.github.io/lego/dns/gcloud/)

With production DNS still pointing to Cloudflare, validate the intended ingress certificate and routing against the reserved address using the real production Host and SNI (for example with `curl --resolve`). Inspect valid TLS, public routes, origin redirects, expected readiness, spoofed header rejection and incremental SSE with ordinary certificates. For actual end-user login, use the authorized validation origin or verify the production origin in a controlled maintenance window, since browser OAuth callbacks depend on the exact registered origins. Review prior DNS records and TTLs, reduce TTL if appropriate and record recovery steps. Switch only the approved Uchiva application destination once the source has been frozen and the destination data verified. Retain the ACME delegation for renewal.

### Verify capacity and recoverability

The platform already budgets the K3s node, Artifact Registry allocation, shared private PostgreSQL, GCS buckets and the dedicated Firebase identity project. Check actual node headroom, DB connection usage, object/export usage, registry retention, HTTPS egress and current bill against the approved capacity and account-wide budget. No new instance or separate payment tier is required by this design. Record the verified incremental consumption and adjust only through the governance review if needed. Confirm managed backup and independent export recency, isolated recovery and restored deletion reconciliation, and exercise a compatible digest rollback before production.

## Risks / Trade-offs

- **DNS/certificate issuance.** Validate the challenge delegation and trusted certificate before public routing. Preserve the exact prior DNS destination and Firebase callback records.
- **Unverified provider flows or credential-client incompatibility.** Finish the shared identity verification and test actual short-lived SDK credential exchange, wrong-project denial and renewal using synthetic users before cutover.
- **Egress boundary and capacity.** Verify blocked arbitrary destinations, private-address rebinding and cross-namespace proxy access, and successful sends to each supported push provider. Monitor quota usage and keep the proxy small.
- **Single-node availability.** Use readiness, protected image and database recovery, and a controlled maintenance window. Reconcile the application and verify private data connectivity after restart.
- **Data divergence after rollback.** Before enabling writes, rollback can restore the prior routing and frozen source. Once new writes exist, keep PostgreSQL authoritative unless a verified reverse/recovery migration reconciles them.

## Migration Plan

1. Confirm identity-provider handoff, platform resource/headroom, private data/secret contract and publishing enrollment. Review bootstrap and platform changes using the established approval workflow.
2. Publish and protect the tested Uchiva candidate image; reconcile the reviewed manifests, scoped proxy and secret references. Verify app readiness, authorized operations access, cross-app denials and TLS on the candidate. Prepare the validation route and production certificate without switching the production app DNS.
3. Rehearse schema migration, data transfer and logical export/restore through authorized operations. Run cross-client smoke tests with synthetic data, including approval, SSE and notifications, and exercise digest rollback.
4. Agree on a maintenance window, freeze old writes/jobs, verify final source export and destination integrity with the Uchiva maintainers. Record previous production DNS and Cloudflare app configuration. Switch DNS to the reserved ingress only after the verified candidate is ready. Verify authoritative/DNS resolution, HTTPS and both callback flows.
5. Confirm new app and updated clients, health/readiness, authenticated game reads/writes, private avatars, SSE, background deletion, notifications, isolated data recovery and capacity. Retire only former Uchiva hosting, Access policies and obsolete data resources after reviewed verification and the agreed source retention period. Preserve unrelated DNS and Firebase authentication resources. Record exact reviewed infra and app release revisions, private outcomes and rollback evidence.
