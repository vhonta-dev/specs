# Design

## Context

The earlier cluster change provides a single K3s node, private administration and one ingress address. The public infra repository will hold both Terraform and GitOps files. Uchiva currently builds a combined NestJS and web Docker image and will reuse that entry point in a later migration.

## Goals / Non-Goals

**Goals**

- Provide one delivery path from checked source to an immutable container image and a reviewed, healthy Kubernetes deployment.
- Verify private image pulls, HTTPS routing, rollback and tenancy using a disposable workload.

**Non-Goals**

- Migrating the Uchiva container, database, authentication or live production hostname.
- Running builds on the small cluster or granting application CI cluster access.

## Decisions

1. **Keep one infra repository.** Use `infra/terraform/` for the regional Artifact Registry repositories, service identities, DNS resources and IAM through the governance boundaries. Use `infra/gitops/platform/` for Argo CD and platform components and `infra/gitops/apps/<app>/` for namespaced application desired state. The app repo owns its build, container, readiness contract and migration script. A separate deployment repo would add additional coordination for two maintainers.

2. **Bootstrap Argo CD through private access.** Install a pinned, non-HA Argo CD configuration using a reviewed bootstrap procedure through IAP. Use the public infra repository's protected main branch as the desired-state source, with one privileged platform project and restricted per-app AppProjects. Disable unrestricted default-project use and keep application source repositories, destinations and resource kinds narrowly scoped. GitOps takes ownership of initial policy manifests without creating dual writers. Keep the Argo CD service internal (ClusterIP) with no public ingress or load balancer. Expose administration only through an authenticated IAP tunnel and Kubernetes port-forward, with Argo CD authentication/RBAC restricting access to the relevant projects. Operators inspect application diffs, events and pod logs through this private path. Exported Cloud Logging data remains IAM-restricted. [Argo CD projects](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/)

3. **Use private regional image repositories.** Create a Docker repository in Warsaw for each enrolled application and a temporary test allocation if needed. Grant each application publishing workflow a dedicated federated identity with repository-level writer access. The node identity receives only pull access for enrolled repositories. Configure K3s kubelet with the version-compatible GCP registry credential provider so pulls renew short-lived credentials. Validate an uncached pull after credential expiry and node restart. Static pull keys add unnecessary rotation and exposure risk. [GCP credential provider](https://github.com/kubernetes/cloud-provider-gcp) · [Kubelet image credentials](https://kubernetes.io/docs/tasks/administer-cluster/kubelet-credential-provider/)

4. **Deploy approved image digests.** Application CI builds and tests artifacts, publishes them and records source commit and immutable digest. Initially a maintainer opens an infra PR updating the image digest. Later a narrowly scoped GitHub App can automate opening that PR. Protected reviews remain the deployment gate, and CI receives no kubeconfig. Argo CD reconciles only approved commits, including readiness probes, limits and failure status. Public workflow output may report build or deployment status and the reviewed image digest; detailed `kubectl` or Argo CD diagnostics, live resource diffs and workload logs remain private with the operational output policy defined in `establish-platform-governance`. Revert manifests to a compatible digest during recovery and review schema compatibility before reversion. Keep active and recent rollback digests protected from registry cleanup.

5. **Use Traefik and Cloud DNS without production changes.** Configure single-replica Traefik with automated Let's Encrypt ACME HTTP challenge and protected persistent certificate storage, central hostname ownership checked in infra PR validation, host restrictions and bounded request/stream settings. Terraform creates a dedicated delegated validation zone or approved validation records in Cloud DNS. The owner delegates the validation hostname where necessary through current authoritative DNS. Validate using ACME staging before obtaining the real test certificate. Preserve the existing `uchiva.vhonta.dev` production record and nameservers until a separate reviewed DNS migration. [Traefik Kubernetes TLS](https://doc.traefik.io/traefik/setup/kubernetes/)

## Risks / Trade-offs

- The combined Argo CD and app footprint could exceed the 4 GiB node allocation. Measure headroom before approving a larger node or real app migration.
- A digest may become unrecoverable if registry cleanup removes it. Preview policy and protect active and approved rollback images.
- A DNS change can affect unrelated services. Limit the first deployment to a dedicated test hostname and document rollback.
- The initial Traefik instance is single-replica. Reissue or recover its certificate on node loss using the documented procedure.

## Migration Plan

1. Complete governance and cluster readiness, then provision registry and any approved validation DNS resources through Terraform.
2. Install Argo CD and move platform reconciliation to the approved GitOps path.
3. Publish and deploy a disposable synthetic image by digest. Verify health, streamed response, HTTPS, isolation, credential refresh and rollback after an intentionally unhealthy revision.
4. Record the capacity baseline and cost forecast, then remove test workloads and unused registry artifacts. Preserve reusable platform components and the reviewed onboarding procedure.

## Open Questions

- Confirm the exact validation hostname and current registrar/DNS delegation details before creating test DNS records. The production record migration is a later change.
