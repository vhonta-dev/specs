# Design

## Context

K3s will run in a private VPC with GitOps reconciliation. Uchiva currently uses D1 via a container transport and R2 for avatars. This proposal establishes empty service allocations and validates them using synthetic data, so its completion does not depend on porting Uchiva's persistence code.

## Goals / Non-Goals

**Goals**

- Establish a private PostgreSQL instance and per-app durable storage and recovery contracts.
- Offer short-lived, per-workload GCP access and securely delivered runtime credentials.

**Non-Goals**

- Owning any application's SQL schema, imports, avatar handling or API response behavior.
- Running a production or staging copy of existing user data.

## Decisions

1. **Use one managed PostgreSQL instance.** In `infra/terraform/`, reserve an appropriate private service access range in the existing VPC and provision Cloud SQL PostgreSQL Enterprise in Warsaw with private IP only, deletion protection, TLS enforced, automated daily backups and seven-day PITR. Start with `db-f1-micro`, 10 GiB SSD and storage auto-increase capped at 20 GiB. Pin a supported PostgreSQL major, initially 17. Authorized clients connect directly through the VPC with server certificate verification. A separate instance per app would use substantially more of the budget. A self-hosted database would require maintaining its own database server and recovery process. [Cloud SQL instance settings](https://cloud.google.com/sql/docs/postgres/instance-settings)

2. **Provision independent databases and roles.** Maintain a platform enrollment map in Terraform for application database names, private buckets, secret containers and scoped service permissions. Create application databases through Terraform. Manage SQL grants, default privileges, per-role connection limits and role passwords through an idempotent restricted provisioning procedure using network access from the cluster or IAP. Restrict PostgreSQL defaults for public access to databases and schemas. Store the database admin and generated runtime, migration and backup passwords in restricted Secret Manager versions outside Terraform state. Only app-specific migration jobs manage the schema. Enforce small client pools and reserve administrative headroom based on actual instance limits.

3. **Use per-app object and recovery storage.** Create distinct regional buckets with uniform access, enforced public access prevention and encryption. Scope the app runtime to its own assets. Protect export buckets from deletion and configure lifecycle expiration after 14 days. Use separate backup and restore permissions and restrict the backup job's database read scope. Daily GitOps-managed backup jobs in the operational namespace produce per-database logical exports, including checksums and completion status. Avoid creating copies of user data for tests. Configure usage and backup failure alerts.

4. **Use self-managed Kubernetes workload identity.** Establish a dedicated workload pool/provider using the private K3s issuer and uploaded public JWKS, with exact namespace/service-account subject conditions and an expected audience. The Kubernetes API remains private. Projected short-lived tokens are exchanged through Google STS, with service account impersonation where needed by a client. Keep deployment and node identities separate and document JWKS rollover and node replacement. Terraform manages the provider and IAM through the privileged bootstrap boundary. [Kubernetes workload federation](https://cloud.google.com/iam/docs/workload-identity-federation-with-kubernetes)

5. **Deliver secrets through Secret Manager.** Terraform creates secret metadata and scoped IAM. Operators create and rotate values through a protected channel. Use a pinned External Secrets Operator with namespaced SecretStores and workload identity federation to synchronize only the assigned secret references into encrypted Kubernetes Secrets. Restrict store/token-request management, use separate runtime and operational workload permissions, and keep Argo CD out of secret payload generation. Direct application ADC can be used for cloud API clients when needed. [External Secrets Google provider](https://external-secrets.io/latest/provider/google-secrets-manager/) · [Argo CD secret management](https://argo-cd.readthedocs.io/en/stable/operator-manual/secret-management/)

## Risks / Trade-offs

- The shared-core pilot database costs about $9.20/month for compute in Warsaw before disk and backups. Google recommends shared-core tiers for development/testing and excludes them from its SLA. Measure capacity and make a production-readiness decision before real use, with a priced upgrade if required. [Cloud SQL pricing](https://cloud.google.com/sql/pricing)
- An exhausted storage ceiling can halt writes. Alert early and require a reviewed storage increase rather than unbounded autosizing.
- SQL and cloud IAM setup spans two permission systems. Exercise positive and negative access for each identity, including backup isolation and default privileges on newly created tables.
- A whole-instance test restore incurs temporary cost. Estimate it, perform it in isolation, and remove temporary resources promptly.
- An additional secrets controller consumes shared node capacity. Include it in the runtime measurement and adjust only with the cost review.

## Migration Plan

1. Complete governance, cluster and GitOps readiness. Estimate and review the Cloud SQL and storage changes.
2. Provision empty service allocations, then set database roles and secret payloads through the restricted bootstrap procedure.
3. Reconcile workload identities, SecretStores and backup jobs. Verify token expiry/renewal, secret rotation, positive and negative storage/database access using two synthetic app identities.
4. Verify one logical export and one isolated point-in-time recovery exercise, health/capacity alerts and cleanup. Delete test data/temporary recovery resources.
5. Record the versioned non-secret connection contract for Uchiva's subsequent persistence and runtime changes. Maintain the existing D1/R2 production deployment until that migration is verified.
