# Design

## Context

The infrastructure root starts with no cloud resources. The migration targets Warsaw and a small shared cluster for roughly three current and at most twenty Uchiva users. The runtime can tolerate a brief maintenance window or a zone outage while operators restore service.

## Goals / Non-Goals

**Goals**

- Establish an always-running, inexpensive K3s cluster with reproducible maintenance and recovery.
- Provide private service connectivity and a single controlled public ingress address.

**Non-Goals**

- Multi-node high availability, production DNS cutover or Uchiva deployment.
- Storing live application databases on the node's boot disk.

## Decisions

1. **One regional network and one node.** In the existing `infra/terraform/` root create a dedicated custom-mode VPC, regional subnet, reserved external IPv4 address, firewall rules and one Shielded Linux VM in an available Warsaw zone. Use an `e2-medium` (4 GiB RAM) and 30 GiB balanced disk, with regular restart policy and no autoscaling, NAT gateway or managed load balancer. Choose a supported LTS Linux image. Configure OS Login and IAP for SSH, limiting port 22 to IAP forwarding and authorized maintainers. Permit only ingress TCP 80/443 publicly. Kubernetes API access stays within the restricted administration path. [Compute Engine regions](https://cloud.google.com/compute/docs/regions-zones) · [IAP SSH](https://cloud.google.com/compute/docs/connect/ssh-using-iap)

2. **K3s bootstrap on Compute Engine.** Use a version-pinned, idempotent node bootstrap script checked into `infra`, with verified installation artifacts, secrets encryption enabled and a stable configuration for cluster and service CIDRs that do not overlap the VPC or future private service ranges. The script must support controlled reconfiguration and recovery without storing secrets in VM metadata or Terraform state. Retain K3s's single-node datastore and built-in Traefik/ServiceLB for the lean ingress. Multi-node K3s or managed GKE would introduce additional recurring capacity and operations. [K3s requirements](https://docs.k3s.io/installation/requirements) · [K3s secrets encryption](https://docs.k3s.io/security/secrets-encryption)

3. **Isolate applications.** Define namespaced deployment policy, Pod Security admission, resource quotas and default-deny network policies with explicit DNS, ingress and required private/API egress. Restrict any privileged system namespace to infrastructure maintainers. Block ordinary pod access to the VM metadata endpoint through host/network enforcement and restricted pod admission, then test actual connectivity. Use a dedicated minimal node identity, with only required logging/monitoring permissions and later registry read access. Application credentials are added in the data-services change. Manifests in `infra/gitops/platform/` become Argo CD's desired state when GitOps is established. Initial installation uses the checked-in bootstrap procedure and avoids simultaneous ownership. [K3s hardening guidance](https://docs.k3s.io/security/hardening-guide)

4. **Observe and recover.** Configure Cloud Monitoring and a bounded logging policy, initially 30-day log retention, with alerts for instance health, disk usage, memory and CPU saturation. Keep essential administrative logs while excluding unnecessary sensitive payloads. Back up the node/control-plane recovery material using restricted, retained snapshots or a protected backup. Rebuild and restore using reviewed Terraform and manifests. Credentials, K3s server token and signing/encryption material must remain protected.

## Risks / Trade-offs

- A single node and zone permit downtime. Document restoration and test the recovery procedure before production.
- Four GiB is a tight budget for K3s, Argo CD and apps. Measure combined resource consumption during the delivery smoke test. Resize to `e2-standard-2` only after a new cost review if headroom is insufficient.
- Network policies can accidentally block DNS or service bootstrap. Test allowed and denied paths with synthetic workloads.
- Budget estimate for VM compute is about $30/month in Warsaw, plus disk, public IPv4 and low-volume monitoring/recovery storage. Recheck actual SKUs and quotas before apply. [Warsaw compute pricing](https://instances.usage.ai/gcp/compute/region/europe-central2)

## Migration Plan

1. Complete governance, reserve non-overlapping subnet/service address ranges and review the plan for the single node.
2. Apply cloud resources through trusted CI and run the pinned bootstrap. Inspect readiness using IAP.
3. Test denied public administrative access, allowed operator access, tenant boundaries, metadata access restrictions and workload health using only synthetic services.
4. Exercise recovery and record capacity baseline, alert health and underlying monthly cost. Remove the test resources.

Do not redirect existing app traffic during this change. A failed initial bootstrap can be repaired or the empty node recreated while preserving the approved IP/network configuration and state.
