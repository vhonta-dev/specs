# Design

## Context

The shared platform uses the `shared-k3s` Ubuntu 24.04 VM in `europe-central2-b`, an `e2-medium` with a retained boot disk and the reserved public ingress address. `infra/terraform/cluster.tf` assigns node address `10.60.0.10` in the `10.60.0.0/24` subnet, allows TCP 80/443 publicly and permits TCP 22 only from the IAP forwarder range. OS Login and OS Login 2FA are enabled. K3s uses `10.42.0.0/16` for pods and `10.43.0.0/16` for services. Cloud SQL uses the separate `10.61.0.0/16` allocation. The node's existing `nftables` configuration restricts pod traffic to host credentials and metadata.

Argo CD is privately exposed through a ClusterIP service and a same-namespace ingress policy. Today the operator reaches that service by combining an IAP tunnel with a loopback-only Kubernetes port-forward. The installed Argo server certificate includes `argocd-server.argocd` among its DNS names. The existing K3s administrator kubeconfig is readable only by root on the node. See `proposal.md` for the motivation and the spec deltas for the access contract.

## Goals / Non-Goals

**Goals**

- Support one approved laptop with a persistent, split-tunnel VPN and repeatable access to the three authorized administrative interfaces.
- Keep cloud and host filtering, endpoint authentication and scoped service permissions independently effective.
- Keep the privileged IAP recovery path usable during installation, key rotation, node recovery and rollback.

**Non-Goals**

- Adding a VPN VM, public load balancer, commercial VPN service, shared device keys, site-to-site routing or a general internet exit gateway.
- Direct VPN access to PostgreSQL, arbitrary VPC networks, pod and service networks, or Kubernetes and Argo administrative privileges beyond their approved roles.
- Changing the production DNS, ingress, GitOps ownership model, workload identities or application authentication.

## Decisions

### Reuse the node and its external address

Install Ubuntu's supported `wireguard-tools` from the signed OS package repository and use the Linux kernel implementation, `wg-quick` and a dedicated systemd service. Keep the existing VM allocation and address. The platform Terraform root will add one separately managed ingress firewall rule targeting the existing node, for UDP 51820 from IPv4 internet addresses so the laptop can roam. Review the exact saved plan and verify the host protection first. The existing public TCP ingress rules and the IAP source-restricted SSH rule remain in force. A separate VPN appliance would consume additional compute, an address and maintenance capacity. [WireGuard concepts](https://www.wireguard.com/) · [Ubuntu WireGuard documentation](https://ubuntu.com/server/docs/explanation/intro-to/wireguard-vpn/) · [Google Cloud VPC firewall rules](https://cloud.google.com/vpc/docs/firewalls)

### Route only the approved endpoints

Reserve a disjoint IPv4 tunnel allocation, initially proposed as `10.250.254.0/30` with server `.1` and laptop `.2`. Verify the allocation and the node's private address against the laptop's actual local and VPN routes before activation. Change the private tunnel addresses during enrollment if a conflict is found. The peer definition on the node accepts only the laptop's assigned `/32`. On the laptop, `AllowedIPs` contains the VPN server `/32` and the existing node private `/32`; the default route and the laptop's DNS settings remain local. The endpoint is the existing reserved public IPv4 address and UDP 51820. Use a keepalive when the laptop's NAT requires it. The small set of host routes avoids routing complete VPC or Kubernetes networks. [WireGuard quick start](https://www.wireguard.com/quickstart/)

| Laptop destination | TCP port | Authorized service |
| --- | ---: | --- |
| `10.60.0.10` | 22 | SSH through individual OS Login and MFA |
| `10.60.0.10` | 6443 | Kubernetes API using the named diagnostic identity |
| VPN server address | 8443 | TLS-passthrough relay to the Argo CD server |

Use a dedicated `inet` nftables table with an ingress allowlist on the WireGuard interface before destination NAT. Allow only the approved source and three destination/port combinations, drop all other decrypted traffic (including IPv6 and link-local metadata), and independently deny forwarding to or from the WireGuard interface. Apply the rules atomically and require successful installation before the VPN interface or Argo relay can start. Protect the relay even if its address is accidentally reached from another interface. The existing K3s metadata firewall and Kubernetes-managed tables remain separately owned. No VPN-route advertisement, masquerading, VPC IP forwarding, database route or additional Kubernetes network-policy allowance is needed. A client-side route list alone would be insufficient because a peer controls its own routes.

```text
Laptop -- encrypted UDP 51820 --> shared-k3s / wg-admin
                                   | approved host TCP 22   --> OS Login + MFA
                                   | approved host TCP 6443 --> named K8s identity
                                   | approved wg TCP 8443   --> Argo TLS relay --> ClusterIP:443
                                   ' drop other decrypted and forwarded traffic

IAP --> existing SSH :22 --> privileged bootstrap and recovery
```

### Retain SSH, Kubernetes and Argo CD service authentication

For SSH, use the existing GCP OS Login identity via the routed node IP (`gcloud compute ssh shared-k3s --internal-ip` with the verified project and zone). Preserve the current host-key verification and MFA requirement. The laptop's WireGuard key authenticates a device and does not replace the human OS Login identity. [Google Cloud OS Login](https://cloud.google.com/compute/docs/oslogin/set-up-oslogin)

For direct Kubernetes diagnostics, issue a named individual client certificate using the Kubernetes CertificateSigningRequest API and the `kubernetes.io/kube-apiserver-client` signer. Generate the private key on the laptop, authorize the CSR through MFA-protected OS Login and verify the requested subject and actual certificate lifetime. Request a maximum 24-hour credential lifetime, verify the existing K3s signing path and install only the approved certificate and server CA in a separate local kubeconfig. Use the existing node IP and verify the API server's TLS SAN and CA; add the exact private IP via reviewed K3s configuration only if necessary. Keep the root administrator kubeconfig and cluster CA signing keys on the node. Copying that kubeconfig would create a shared, unrestricted administrative credential. [K3s cluster access](https://docs.k3s.io/cluster-access) · [Kubernetes client CSR authentication](https://kubernetes.io/docs/tasks/tls/certificate-issue-client-csr/)

Bind the named user to an explicit routine diagnostic role. Permit read-only cluster health and metrics (nodes, namespaces, metrics), and approved namespace workload status, services, events, metrics and pod logs. Scope namespace access to the reviewed platform and enrolled application namespaces. Exclude Secrets, SecretStore data, credential and token creation, impersonation, CSR approval, role binding changes, pod exec/attach/port-forward, proxy subresources and workload mutations. Approved deployment changes still enter through GitOps, and privileged bootstrap uses MFA-protected SSH. Keep the user out of `system:masters`; remove the exact RBAC binding when revoking access. Use Kubernetes RBAC to verify both permitted reads and denied operations. [Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

### Use a private, TLS-preserving Argo CD relay

Keep `svc/argocd-server` as ClusterIP, with its current network policy, authentication and role configuration. Use a socket-activated TCP relay on the host (systemd `ListenStream` on the VPN server IP at port 8443 and `BindToDevice` on the VPN interface, with `systemd-socket-proxyd` forwarding to the verified Argo CD service IP on port 443). The relay runs with an unprivileged service identity, uses one fixed upstream and has no cluster credential. A protected installation/reconciliation step resolves the exact service from the local cluster, confirms the allocated ClusterIP, and updates the relay after a service replacement. Start the relay only after K3s, the approved service, the VPN interface and the host allowlist are ready. Validate host-origin connectivity to the ClusterIP without widening workload network policies. The existing policy permits node-origin traffic, which already supports the private port-forward workflow. [Kubernetes NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/) · [systemd socket activation](https://www.freedesktop.org/software/systemd/man/latest/systemd.socket.html) · [systemd TCP socket proxy](https://www.freedesktop.org/software/systemd/man/latest/systemd-socket-proxyd.html)

Reuse the current certificate's verified `argocd-server.argocd` name through a laptop-local hostname mapping to the VPN IP, then connect to `https://argocd-server.argocd:8443`. Obtain and verify the existing Argo server certificate privately through IAP, trust that specific certificate for the browser and CLI, and repeat trust verification during certificate renewal or recovery. If the certificate no longer contains the approved private hostname, install an appropriate Argo server TLS certificate through the protected bootstrap path and verify it before use. Keep TLS end-to-end to Argo CD and require its existing authenticated session and approved RBAC for all administrative operations. The enrolled device's protected private key and independently authenticated operator credential remain separate access factors. Avoid a public ingress, NodePort, managed load balancer, wildcard relay, public DNS change or manually maintained `kubectl port-forward`. [Argo CD TLS configuration](https://argo-cd.readthedocs.io/en/stable/operator-manual/tls/)

### Store keys privately and make revocation persistent

Generate the server key on the node in a root-only directory with mode `0700` and key/config files `0600`. Generate the laptop key through the official WireGuard macOS client or its trusted tools, keep the private key on that laptop, and exchange only the public keys over the existing authenticated channel. Manage the live configuration through an idempotent installer and protected systemd units with fail-closed ordering. Keep the owner's approved public-key/address inventory in the protected maintainer workspace outside the VM as the current enrollment record. The retained encrypted disk and controlled backups protect server recovery material. Terraform, VM metadata, Git, CI and public evidence contain no private WireGuard key, pre-shared key, client private key or service credential. [WireGuard key generation and peer setup](https://www.wireguard.com/quickstart/)

For a lost or replaced laptop, remove the old peer from both the running interface and persistent configuration via IAP, remove the associated Kubernetes user binding, revoke or expire impacted service credentials and enroll the approved replacement with a new key. Check that the old key remains denied after a restart. Revoke a compromised server key by rotating it via IAP and updating the enrolled laptop's pinned server public key. If a node is restored from an older snapshot, keep the public UDP rule disabled until its peer configuration has been reconciled with the current trusted enrollment record and host rules. This prevents a stale snapshot from restoring a revoked peer. Keep IAP's existing SSH role, firewall rule and MFA controls available even when the VPN rules are absent.

### Use the existing governance and capacity envelope

This adds no VM, reserved IP, managed gateway or paid load balancer. Budget an initial incremental 5 CZK/month for low-volume VPN administrative traffic: an illustrative 1 GiB of egress at the existing planning rate of $0.12/GiB and 23 CZK/USD is approximately 2.8 CZK, leaving a small allowance for associated metrics and logs. Review the actual Premium Tier regional prices and current billing baseline before apply. The last planning platform total was approximately 1,567 CZK/month against 1,700 CZK, yielding an illustrative 128 CZK margin after this allowance. Measure CPU, memory, disk and egress with the live pilot plus representative SSH, kubectl and Argo traffic. Monitor private handshake/transfer counters and use the existing log retention and budget alerts. Investigate sustained traffic above the one-GiB planning allocation or loss of node headroom before approving expansion. [Google Cloud network pricing](https://cloud.google.com/vpc/pricing)

## Risks / Trade-offs

- The public UDP listener introduces an additional network entry point. Restrict its GCP target to the shared node and enforce the decrypted allowlist and forwarding denial independently of the peer configuration.
- A device key is durable. Keep device keys local, require service-level authentication, record enrollment and revocation privately, and use short-lived named Kubernetes certificates. A compromised device or credential is removed through IAP.
- Local networks can overlap private route allocations. Check the laptop route table and normal internet connectivity before activating the two host routes.
- The relay depends on the existing single-node K3s service and its certificate. Verify the exact ClusterIP and TLS identity after service replacement. Retain the current IAP and loopback port-forward recovery procedure.
- A failed host-firewall deployment could affect access or workloads. Load only a dedicated table in an atomic transaction, verify guards before enabling the interface, and maintain an independent IAP session during rollout or rollback.
- The pilot has limited RAM and CPU headroom. Keep the WireGuard/relay services small and verify resource use against the platform budget prior to deployment.

## Migration Plan

1. Review the exact node/Argo endpoint inventory, budget estimate, laptop route conflicts, owner device approval and public key over the trusted path. Confirm IAP access and current application health.
2. Implement the reviewed Terraform rule, idempotent host installer, isolated nftables table, persistent WireGuard service, private Argo relay, named Kubernetes diagnostic RBAC and maintainer runbook in infra. Validate configuration, routing constraints and rollout checks before cloud apply.
3. Install and verify the host protections through IAP with the public VPN firewall still closed. Establish the initial peer and verify the protected service bindings. Apply the reviewed platform Terraform plan allowing UDP 51820 only to the appropriate node.
4. From the approved laptop, activate the split tunnel and verify route, TLS and service authentication. Complete positive diagnostics, peer/source negative probes, denied Cloud SQL, metadata and other host/service destinations, and unauthenticated external probes. Verify existing application ingress and pod protections.
5. Exercise revocation and replacement, credential expiry or binding revocation, startup persistence and IAP recovery without weakening the platform controls. Coordinate a full VM reboot verification with the already planned platform maintenance window and verify application readiness afterward.
6. Record private evidence, final cost/capacity data, enrollment and recovery steps. On rollback, disable the VPN listener/peer and its relay, remove the reviewed GCP UDP rule and laptop profile, and retain the IAP recovery path and existing application policies.
