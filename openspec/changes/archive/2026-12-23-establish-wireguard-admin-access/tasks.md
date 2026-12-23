# Tasks

## 1. Review the access boundary and infrastructure allocation

- [ ] 1.1 Confirm the live K3s node, reserved external address, private node IP, Argo ClusterIP and current server certificate hostname, and check the proposed WireGuard and node host routes against the laptop's actual route table. Record the approved one-laptop enrollment, three endpoint tuples, reviewed regional network estimate and existing node/budget headroom. Verify a fresh IAP SSH session and existing application/control-plane health before installation.
- [ ] 1.2 Add the isolated UDP 51820 ingress rule in the existing platform Terraform root, with the existing node target and reviewed IPv4 source scope. Verify credential-free Terraform formatting/validation and a private saved plan limited to the expected firewall change. Keep the public VPN rule unapplied until host isolation is verified. Record the cost review and staged apply/rollback procedure in the infra runbook.

## 2. Establish the guarded host endpoint

- [ ] 2.1 Implement an idempotent maintainer-run WireGuard installer using the supported Ubuntu `wireguard-tools`, dedicated systemd units and a separate atomic nftables table. Validate configuration and systemd dependencies, check nft syntax and allowlist behavior, and exercise an isolated invalid-firewall configuration to verify the VPN fails closed. Verify existing K3s and metadata firewall ownership in the rendered configuration. Document installation and safe rollback through IAP.
- [ ] 2.2 Install via the authenticated IAP path with the public UDP rule closed. Generate the protected server key and the owner's laptop key on their respective devices. Exchange only approved public keys and keep the current enrollment inventory outside the node, including the peer's unique `/32`. Verify exact peer count, key/config permissions, persistent service state and the absence of private credential material in Terraform state, VM metadata, Git and logs.
- [ ] 2.3 Install the dedicated unprivileged TLS-passthrough Argo relay bound to the VPN IP and interface, targeting only the verified `argocd-server` ClusterIP:443. Verify the service stays ClusterIP and host-origin connectivity works with the existing Argo network policy. Inspect listener bindings, systemd readiness and certificate hostname; document safe relay refresh after Service replacement or TLS certificate rotation.
- [ ] 2.4 Add the named maintainer's explicit diagnostic RBAC to the reviewed platform configuration. Verify allowed health, workload, events, metric and log reads in the intended scope and denied Secret access, arbitrary pod exec/port-forward, proxy, identity/CSR creation and resource mutations. Document short-lived client certificate issuance, renewal, binding removal and kubeconfig creation via MFA-protected OS Login.

## 3. Activate and validate the approved access path

- [ ] 3.1 With a live IAP recovery session, inspect the installed firewall, service bindings, one-peer enrollment and protected host routes before applying the exact reviewed platform plan for the UDP rule. Verify the published listener is the only new ingress, existing IAP SSH remains usable, the public application route responds and direct public SSH, Kubernetes API and Argo administrative TCP ports remain denied.
- [ ] 3.2 Enroll the approved macOS laptop with the pinned server public key, endpoint and two `/32` routes. Verify a successful WireGuard handshake and authenticated SSH using the node's private IP and OS Login MFA, normal internet access and unchanged normal DNS routing, reconnection from a second available network, and no private access for an unenrolled test key or spoofed source address. Record private onboarding commands and verification results.
- [ ] 3.3 Issue the named laptop Kubernetes client certificate through the authenticated CSR approval flow with a maximum 24-hour lifetime. Verify server CA/SAN, `kubectl auth whoami`, permitted live diagnostics and RBAC denial of privileged operations. Verify an unauthenticated API request is rejected and the privileged root kubeconfig stays on the node. Save the verified credential renewal procedure without secret values.
- [ ] 3.4 Connect directly to the Argo relay using the local-only approved hostname and independently verified certificate. Verify normal browser and CLI TLS validation, login, authorized app status and logs, denial of anonymous or unauthorized operations, and no `kubectl port-forward` process needed for VPN access. Confirm the original IAP/loopback recovery path still works.

## 4. Verify isolation, recovery and cost

- [ ] 4.1 From the enrolled laptop, use disposable test routes and harmless connection probes to verify server-side denial of private Cloud SQL, arbitrary pod and service addresses, VM metadata, unauthorized host ports and internet forwarding. Restore the exact split routes after the exercise. Verify an ordinary synthetic workload remains unable to reach the VPN administrative relay or metadata and the existing isolation, ingress and data-service health checks pass.
- [ ] 4.2 Exercise revocation and replacement of the enrolled key with only one active peer at a time and verify the previous key remains denied after restarting WireGuard. Exercise expiration of a short-lived diagnostic certificate and removal of the named RBAC binding, restore only the approved identity, and verify recovery through IAP when the VPN service is stopped. Record the credential revocation and stale-snapshot recovery procedure.
- [ ] 4.3 Verify fail-closed boot ordering and reapplication of the installer without duplicating resources or replacing protected key material. During the reviewed platform maintenance window, reboot the existing VM and verify VPN access, IAP, relay, authenticated Kubernetes diagnostics and existing application/workload readiness. If restoring a snapshot, verify the UDP listener is closed until the current peer inventory is reconciled. Record recovery and rollback results.
- [ ] 4.4 Measure representative VPN administrative traffic, node CPU/memory/disk usage and actual billing or forecast against the approved estimate and existing budget. Verify the final peer inventory and live GCP firewall, protected credentials, removal of temporary test keys/routes/resources, clean deployment checks and the implementation PR/runbook references in the shared change.

## Workflow follow-up

- Record the infra implementation PR and the private laptop enrollment, rollout, recovery and cost evidence before archiving.
- Review and separately approve any expansion of peers, routes or administrative privileges through the shared change-control process.

## Implementation references

- Infrastructure implementation: [infra #34](https://github.com/vhonta-dev/infra/pull/34) and [infra #35](https://github.com/vhonta-dev/infra/pull/35).
- Private laptop enrollment, live validation, recovery, and cost evidence remain in protected local maintainer records.
