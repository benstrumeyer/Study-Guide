---
title: "Tailscale — Mesh VPN: CONCEPTS ladder"
tags: [tailscale, networking, vpn, wireguard, security]
---

# Tailscale — Mesh VPN: CONCEPTS ladder

Tailscale turns any collection of devices — laptops, servers, containers, phones — into a private encrypted network that works regardless of where those devices are physically located or what NAT and firewalls sit between them. Unlike a traditional VPN that funnels all traffic through a central gateway server, Tailscale builds a peer-to-peer mesh: each node talks directly to each other node (or through a relay only when a direct path is impossible). The rungs below climb from first install to security architecture.

---

## 1. [Beginner] Your First Tailnet: What Tailscale Actually Is

**Cluster:** Mental model of an overlay mesh VPN vs. a traditional hub-and-spoke VPN; what a tailnet is; installing the client; logging in with an identity provider; the 100.x.y.z (CGNAT) address space; the admin console; `tailscale up` / `status` / `ping`.

When you install Tailscale on two devices and log into the same account, those two devices form a *tailnet* — your private overlay network. Each device gets a stable IP in the 100.64.0.0/10 CGNAT range (RFC 6598), so addresses like `100.101.102.103` never collide with your LAN or the public internet. Unlike a hub-and-spoke VPN where all traffic passes through a central server, devices on a tailnet aim to connect directly to each other. The admin console at `login.tailscale.com` is where you see, approve, and manage every device.

**Handle:** Install Tailscale on two devices, log in with the same identity, and ping one from the other by its 100.x address — then read `tailscale status` and explain what each device row means (name, IP, OS, whether it's online, and key expiry).

---

## 2. [Beginner] The WireGuard Foundation and the Mesh Model

**Cluster:** WireGuard as the encryption layer; public/private key pairs per node; the Noise protocol handshake conceptually; why it's a peer-to-peer mesh (every node can talk to every other) rather than routing everything through a server; symmetric data-plane key rotation (roughly every few minutes per WireGuard session).

Tailscale uses WireGuard for all encrypted tunnels. Each node generates a public/private key pair; the Noise protocol (a modern handshake framework) authenticates peers using those keys and derives session keys for bulk encryption — no certificate authority required. Because WireGuard sessions are point-to-point, a three-node tailnet has up to three separate tunnels (A↔B, A↔C, B↔C), not one central pipe. Session keys rotate periodically as part of WireGuard's ratcheting design; check current WireGuard documentation for the exact rotation interval, but it is on the order of minutes.

**Handle:** Diagram the mesh for a 3-node tailnet — label each node's WireGuard keypair and the encrypted tunnels between them. Explain in plain English why traffic between two nodes is encrypted end-to-end even when it passes through a DERP relay.

---

## 3. [Novice] Control Plane vs. Data Plane: How Coordination Works

**Cluster:** The coordination server's job (key distribution, device discovery, policy push, endpoint exchange) vs. the data plane (actual WireGuard traffic between peers); why the control server never decrypts traffic; the local agent (`tailscaled`) and its role; self-hosted control planes (e.g., Headscale) conceptually.

Tailscale separates *what devices exist and what policy applies* (control plane, managed by the Tailscale coordination server) from *actual encrypted traffic* (data plane, pure WireGuard between peers). When you run `tailscale up`, the local `tailscaled` daemon registers with the coordination server, which hands out WireGuard public keys and endpoint hints for other nodes — but never handles your data packets. Because traffic is WireGuard-encrypted end-to-end with keys the control server distributed but cannot hold simultaneously, a compromised coordination server cannot read your traffic; it can only issue misleading key material, which is exactly what Tailnet Lock (Rung 10) defends against. Headscale is an open-source reimplementation of the coordination server you can self-host.

**Handle:** Write a one-page explainer tracing what happens from `tailscale up` to a working peer connection, separating each step into control-plane (coordination) or data-plane (WireGuard) — and state precisely what an attacker who fully compromised the control server could and could not do.

---

## 4. [Novice] Identity, Auth Keys, and Device Lifecycle

**Cluster:** Devices bound to user identities via an external IdP (Google, Microsoft/Entra, Okta, GitHub, OneLogin, custom OIDC); SSO and MFA inherited from the IdP; reusable vs. one-time vs. ephemeral auth keys; pre-authorized devices; tagged devices that belong to no user; device approval; SCIM user/group provisioning (verify exact provider support in current docs).

Every interactive device on a tailnet is tied to the identity of the user who authenticated — using whatever SSO/MFA rules your identity provider enforces — so revoking a user at the IdP propagates to Tailscale. For headless servers and CI runners that cannot do an interactive browser login, you instead use *auth keys*: reusable keys enroll many devices, one-time keys enroll exactly one, and *ephemeral* keys cause the device to be automatically removed from the tailnet when it disconnects (ideal for short-lived workloads). Tagged devices (e.g., `tag:server`) are owned by no individual user, survive user offboarding, and are governed purely by ACL/grant policy. Device pre-authorization lets new devices join without manual admin approval; device approval does the opposite, requiring admin sign-off.

**Handle:** Provision a headless server onto the tailnet using an auth key (not interactive login), choose between ephemeral and reusable key types for the use case, and explain when a tagged identity is preferable to a user identity.

---

## 5. [Intermediate] MagicDNS: Names Instead of Numbers

**Cluster:** MagicDNS auto-assigning DNS names to devices; the tailnet domain (xxxx.ts.net); device naming and name-based access; split DNS / global nameservers / "Override local DNS"; search domains; how exit nodes shift your DNS resolver; MagicDNS and automatic HTTPS certificates.

MagicDNS assigns every device a stable DNS name derived from its hostname and your tailnet domain (e.g., `myserver.pango-lin.ts.net`), so you never have to memorize 100.x addresses. The Tailscale coordination server acts as a local nameserver on each device, intercepting queries for `*.ts.net` and resolving them from the tailnet's live device list. Split DNS lets you route queries for specific private domains (like `internal.corp`) to a chosen resolver while everything else goes to the public internet — enabling coexistence with existing internal DNS. When you use an exit node, your DNS queries follow the exit node's resolver, which can expose or change name resolution behavior; understanding this interaction matters for privacy and correctness. MagicDNS is a prerequisite for Tailscale-provisioned HTTPS certificates (via Let's Encrypt), which Serve and Funnel (Rung 9) depend on.

**Handle:** Enable MagicDNS, reach a service on another node by its `.ts.net` name instead of its 100.x address, then configure a split-DNS rule so a specific internal domain resolves through a chosen private nameserver.

---

## 6. [Intermediate] Policy as Code: ACLs, Tags, and Grants

**Cluster:** The tailnet policy file in HuJSON (JSON with comments and trailing commas); deny-by-default posture; tag owners and tagging devices; groups and autogroups (`autogroup:tagged`, `autogroup:member`); classic ACL rules (`src`/`dst`/`ports`) vs. the Grants model; coexistence of ACLs and Grants; ACL test blocks.

The tailnet policy file is the single source of truth for network access. By default, all inter-device traffic is denied; you write rules to permit it. Devices can be tagged (e.g., `tag:web`, `tag:db`), and tags are owned by specific users or groups defined in the policy, preventing unauthorized self-tagging. *ACLs* (the original syntax) express `{src, dst, ports}` rules and will continue to work indefinitely, but Tailscale has frozen new feature development for ACLs. *Grants* are Tailscale's current recommended syntax — they can do everything ACLs do and also express application-layer permissions (beyond just network allow/deny); grants receive ongoing feature additions. You can migrate gradually: ACLs and Grants coexist in the same policy file. Always include `tests` blocks in the policy file to assert that specific paths are allowed or denied — these run on every policy push.

```json
{
  "tagOwners": { "tag:web": ["autogroup:admin"] },
  "grants": [
    { "src": ["tag:web"], "dst": ["tag:db"], "ip": ["tcp:5432"] }
  ]
}
```

**Handle:** Write a policy file defining `tag:web` and `tag:db`, using Grants to allow the web tier to reach the db tier on exactly one port and nothing else, with an ACL test block proving a disallowed path is denied. Verify the policy saves cleanly in the admin console.

---

## 7. [Advanced] Bridging Networks: Subnet Routers and Exit Nodes

**Cluster:** Subnet routers advertising CIDR routes so non-Tailscale devices become reachable; route approval in the admin console; exit nodes routing all internet traffic; `--advertise-routes`, `--advertise-exit-node`, `--exit-node`; overlapping subnets and the 4via6 feature; site-to-site connectivity.

A *subnet router* is a Tailscale node that advertises a local CIDR (e.g., `192.168.1.0/24`) into the tailnet, making devices on that LAN reachable by their real IPs without installing Tailscale on each one — useful for reaching printers, NAS boxes, or legacy servers. An admin must approve advertised routes in the console before they take effect. *Exit nodes* route all internet-bound traffic from a client through one node, changing the client's apparent egress IP — useful for privacy or reaching geo-restricted resources. When two subnet routers advertise overlapping ranges (a common multi-site collision), the *4via6* feature resolves conflicts by encoding IPv4 routes as site-scoped IPv6 addresses via `tailscale debug via`; check current docs for CLI syntax and version requirements. Combining subnet routers at two sites gives site-to-site connectivity without dedicated VPN hardware.

**Handle:** Set up a subnet router to expose a LAN CIDR, approve the route, reach a non-Tailscale LAN device from a remote node, then configure an exit node and verify your egress IP changes when you select it with `--exit-node`.

---

## 8. [Advanced] Making the Mesh Connect: NAT Traversal, DERP, and Peer Relays

**Cluster:** Why direct connections are hard (NAT, firewalls); the disco protocol and magicsock adaptive transport; STUN-style endpoint discovery; port-mapping via UPnP-IGD / NAT-PMP / PCP; DERP relays as encrypted fallback (TLS/443, never decrypting traffic); the start-on-DERP-then-upgrade-to-direct pattern; Peer Relays as a higher-throughput relay option; reading `tailscale ping` / `netcheck`.

When two nodes both sit behind NAT, neither can receive inbound connections without help. Tailscale's *disco* protocol (built on *magicsock*) performs STUN-style hole-punching: each node advertises its local and external endpoints via the coordination server, then both sides fire simultaneous UDP packets to coax the NAT mappings open. If that fails, Tailscale tries port-mapping protocols (UPnP-IGD, NAT-PMP, PCP). When all direct paths fail, traffic falls back to *DERP* (Designated Encrypted Relay for Packets) — Tailscale-operated relay servers that forward already-encrypted WireGuard payloads over TLS on port 443 without decrypting them. Connections start on DERP immediately so they work right away, then upgrade to direct in the background. *Peer Relays* are a newer addition: Tailscale nodes within your tailnet can serve as relays, offering lower latency and higher throughput than geographically distant DERP servers; check current docs for availability and configuration. Use `tailscale ping` to see whether a path is direct or relayed, and `tailscale netcheck` to diagnose NAT type and reachability.

**Handle:** Use `tailscale ping` and `tailscale netcheck` to determine whether two nodes have a direct or relayed connection, identify the NAT/firewall reason when it's relayed, and describe one concrete change (a firewall rule, port-mapping enablement) that could promote it to direct.

---

## 9. [Expert] Exposing and Accessing Services: Serve, Funnel, and Tailscale SSH

**Cluster:** Tailscale Serve publishing a local service privately within the tailnet with automatic HTTPS; Tailscale Funnel exposing a service to the public internet through Tailscale's edge; the PROXY protocol for preserving client source IP; Tailscale SSH where the control plane authorizes and authenticates SSH via tailnet identity; check mode and session recording; security tradeoffs of each.

*Tailscale Serve* runs a local reverse proxy that makes a service available to your tailnet over HTTPS, with a certificate automatically provisioned via Let's Encrypt against your `.ts.net` name — no cert management required, and the service is invisible to the public internet. *Tailscale Funnel* extends Serve by punching a hole through Tailscale's edge so the public internet can reach your service at your `.ts.net` URL; it requires HTTPS and MagicDNS to be enabled, and it carries real privacy/security implications since the service is publicly addressable. When you need to preserve the connecting client's original IP (e.g., for logging), enable the PROXY protocol on the Serve/Funnel listener. *Tailscale SSH* replaces traditional SSH key distribution: the control plane authenticates the connecting user's tailnet identity and enforces policy rules (e.g., only `tag:developer` may SSH to `tag:prod`), so you can remove `~/.ssh/authorized_keys` entirely. Check mode requires a second human approval for sensitive sessions; session recording streams SSH sessions to a storage target for audit. The tradeoff: Tailscale SSH centralizes trust in the control plane, so its compromise matters more here than for the data plane.

```bash
tailscale serve --bg 3000    # tailnet-only HTTPS proxy to localhost:3000
tailscale funnel --bg 3000   # same, but reachable from the public internet
```

**Handle:** Use Serve to expose an internal web app over HTTPS to your tailnet, then evaluate whether Funnel is appropriate to make it public (state the threat model). Separately, configure Tailscale SSH so access is governed by a grants/ACL rule keyed on identity or tags — not distributed SSH keys.

---

## 10. [Master] The Security Model: Key Expiry, Tailnet Lock, and Architecting Trust

**Cluster:** Threat model of the control plane; node key expiry (default 180 days; re-auth flow); tagged devices have key expiry disabled by default; data-plane key rotation vs. node key expiry; Tailnet Lock requiring trusted signing nodes to admit new node keys; TOFU bootstrapping; tailnet-wide design — least-privilege grants, tag taxonomy, ephemeral nodes for CI, audit logging/network flow logs, segmentation; managed vs. self-hosted control.

Tailscale's security model rests on a crucial property: the control plane distributes WireGuard public keys but cannot decrypt data-plane traffic because it never holds private keys. A compromised coordination server can *issue* misleading key material — directing you to connect to a malicious node — but cannot read existing sessions. *Node key expiry* (default 180 days, configurable from 1–180 days; tagged devices have expiry disabled by default) forces periodic re-authentication, limiting how long a stolen device credential stays valid; verify the current default and options in the admin console since Tailscale may update defaults. *Tailnet Lock* defends against the key-material-injection attack: you designate a set of trusted signing nodes that must cryptographically co-sign any new node key before the tailnet accepts it, using a Trust-on-First-Use (TOFU) bootstrap; once initialized, even a fully compromised coordination server cannot admit an unsigned node. For production tailnet design, build a tag taxonomy that mirrors your blast-radius boundaries (e.g., `tag:ci`, `tag:prod-web`, `tag:prod-db`), use ephemeral keys for all short-lived workloads (CI runners, containers), write grants at minimum privilege, enable network flow logs and audit logging for incident response, and decide consciously whether the control-plane trust model is acceptable or whether self-hosting (Headscale) is warranted given your threat model.

**Handle:** Produce a one-page security architecture for a real org: a tag taxonomy and grants policy, key-expiry and re-auth strategy, whether Tailnet Lock is warranted and how it's bootstrapped, plus audit/logging and ephemeral-node choices — and justify each decision against a stated threat model.
