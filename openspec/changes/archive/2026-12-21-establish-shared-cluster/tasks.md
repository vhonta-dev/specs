# Tasks

## 1. Terraform cloud resources

- [x] 1.1 Complete `establish-platform-governance`. Confirm Warsaw zone and quotas, select non-overlapping VPC/subnet/service/pod ranges, and attach a regional cost estimate to the plan.
- [x] 1.2 In `infra/terraform/`, add the custom VPC, subnet, reserved public address and firewall rules, and add narrowly scoped OS Login/IAP and node-identity IAM in the bootstrap root. Validate the plan and after reviewed apply verify that only HTTP/HTTPS are publicly accessible and IAP administration works.
- [x] 1.3 Define one initial `e2-medium` VM, balanced 30 GiB disk and pinned supported OS image with automatic restart. Review the cost and apply through trusted CI, then verify instance status, zone, disk size and the absence of an additional VM or load balancer.

## 2. Kubernetes bootstrap and tenancy

- [ ] 2.1 Add the idempotent, version-pinned K3s bootstrap and maintenance scripts, enabling secret encryption and ensuring compatible CIDRs. Apply to the node through the approved path and verify node Ready status, system workloads, repeated bootstrap safety and restricted API access.
- [ ] 2.2 Add initial namespaced policies under `infra/gitops/platform/`, including resource limits, RBAC, Pod Security and network/metadata access controls. Verify with two synthetic namespaces that allowed DNS/ingress paths work and prohibited cross-namespace, host, metadata and privileged access is rejected.
- [x] 2.3 Document how this initially bootstrapped configuration is handed to Argo CD once GitOps is installed, and verify all non-secret configuration is reproducible from Git.

## 3. Capacity and recovery

- [ ] 3.1 Configure monitoring, log policy and critical resource alerts in Terraform. Verify node and workload health metrics, a test alert and the initial resource usage/cost baseline.
- [ ] 3.2 Implement and document the bounded private recovery mechanism for the node and K3s state. Exercise reconstruction or isolated restoration using only synthetic data, verify operator access and the retained ingress address, and remove temporary resources.
- [ ] 3.3 Verify a synthetic healthy service remains available after inactivity, node restart and configured namespace load limits. Record capacity headroom and the resulting monthly forecast before introducing Argo CD or real app workloads.

## Workflow follow-up

- Implementation PR: [vhonta-dev/infra#5](https://github.com/vhonta-dev/infra/pull/5) (merged; main validation passed). Follow-up [vhonta-dev/infra#6](https://github.com/vhonta-dev/infra/pull/6) corrects the default Logging bucket import (merged; PR and main validation passed).
- Bootstrap API enablement completed. Warsaw zone availability and E2 VM quotas were verified, planned CIDRs are disjoint from existing subnet ranges, and the existing default Logging bucket was verified at 30-day retention. The corrected full bootstrap applied one import and 23 expected IAM/monitoring creations with zero updates or deletes. The subsequent bootstrap plan showed zero changes. The [protected platform plan](https://github.com/vhonta-dev/infra/actions/runs/50772340639) matches merged revision `78450b6`, with the regional cost estimate attached and exactly 13 expected creations, zero updates and zero deletes. The maintainer approved the plan and the protected apply succeeded with 13 added, zero changed/deleted, and a post-apply no-change check. Live inventory verified the single Warsaw `e2-medium`, automatic restart, 30 GiB balanced disk, pinned Ubuntu image, associated reserved address, and zero forwarding rules. The two firewall rules match the approved ingress and IAP sources.
- Verified 2.3 from a clean Git archive of `41c9a6e`: deterministic Kustomize rendering, checked-in node and maintenance scripts, no local state, plan, or variable files. See the cluster runbook for the Argo CD handoff.
- Live external TCP probes on the reserved ingress address reached 80/443 and were denied on 22/6443. The maintainer authenticated over IAP and successfully configured and used local kubectl through the SSH forwarding tunnel. Node read-only checks showed 1/1 Ready node, K3s `v1.35.12+k3s1`, 4/4 Ready non-completed system pods, and 116m CPU (7%) / 999 MiB memory (34%) usage at one sample. Recent readiness and unready-pod metrics were 1 and 0 respectively. The baseline tenant manifests had not been applied at this observation.
- Archived on 2026-12-21 with the maintainer's explicit approval after successful deployment and confirmed local kubectl access. Five verification tasks remain open (2.1, 2.2, 3.1, 3.2 and 3.3). The canonical runtime specification records the approved behavioral requirements; the unchecked tasks preserve the outstanding operational evidence.
- Remaining verification: repeat node bootstrap and verify encryption status (2.1); apply the baseline tenant policies and exercise synthetic namespace isolation, metadata denial, admission and quota checks (2.2); exercise alert delivery and establish the cost baseline (3.1); rehearse safe recovery using synthetic data and retire temporary resources (3.2); test service health after inactivity, node restart and namespace load, and record capacity and monthly forecast (3.3). Complete these checks in accordance with the reviewed runbook and preserve the original readiness conditions before onboarding workloads.
- Recheck node headroom after GitOps and data-service controllers are added.
