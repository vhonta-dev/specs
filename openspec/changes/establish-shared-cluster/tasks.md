# Tasks

## 1. Terraform cloud resources

- [ ] 1.1 Complete `establish-platform-governance`. Confirm Warsaw zone and quotas, select non-overlapping VPC/subnet/service/pod ranges, and attach a regional cost estimate to the plan.
- [ ] 1.2 In `infra/terraform/`, add the custom VPC, subnet, reserved public address and firewall rules, and add narrowly scoped OS Login/IAP and node-identity IAM in the bootstrap root. Validate the plan and after reviewed apply verify that only HTTP/HTTPS are publicly accessible and IAP administration works.
- [ ] 1.3 Define one initial `e2-medium` VM, balanced 30 GiB disk and pinned supported OS image with automatic restart. Review the cost and apply through trusted CI, then verify instance status, zone, disk size and the absence of an additional VM or load balancer.

## 2. Kubernetes bootstrap and tenancy

- [ ] 2.1 Add the idempotent, version-pinned K3s bootstrap and maintenance scripts, enabling secret encryption and ensuring compatible CIDRs. Apply to the node through the approved path and verify node Ready status, system workloads, repeated bootstrap safety and restricted API access.
- [ ] 2.2 Add initial namespaced policies under `infra/gitops/platform/`, including resource limits, RBAC, Pod Security and network/metadata access controls. Verify with two synthetic namespaces that allowed DNS/ingress paths work and prohibited cross-namespace, host, metadata and privileged access is rejected.
- [ ] 2.3 Document how this initially bootstrapped configuration is handed to Argo CD once GitOps is installed, and verify all non-secret configuration is reproducible from Git.

## 3. Capacity and recovery

- [ ] 3.1 Configure monitoring, log policy and critical resource alerts in Terraform. Verify node and workload health metrics, a test alert and the initial resource usage/cost baseline.
- [ ] 3.2 Implement and document the bounded private recovery mechanism for the node and K3s state. Exercise reconstruction or isolated restoration using only synthetic data, verify operator access and the retained ingress address, and remove temporary resources.
- [ ] 3.3 Verify a synthetic healthy service remains available after inactivity, node restart and configured namespace load limits. Record capacity headroom and the resulting monthly forecast before introducing Argo CD or real app workloads.

## Workflow follow-up

- Record the infra PR and verification results before archiving.
- Recheck node headroom after GitOps and data-service controllers are added.
