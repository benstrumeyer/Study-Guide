Tailscale. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/high-level-lesson.md)
5. [What Tailscale Is And First Tailnet](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/lessons/L01-what-tailscale-is-and-first-tailnet.md)
6. [Wireguard Foundation Mesh Model](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/lessons/L02-wireguard-foundation-mesh-model.md)
7. [Control Plane Vs Data Plane](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/lessons/L03-control-plane-vs-data-plane.md)
8. [Identity Auth Keys Device Lifecycle](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/lessons/L04-identity-auth-keys-device-lifecycle.md)
9. [Magicdns Names And Discovery](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/lessons/L05-magicdns-names-and-discovery.md)
10. [Acls Tags Grants Policy As Code](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/lessons/L06-acls-tags-grants-policy-as-code.md)
11. [Subnet Routers Exit Nodes](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/lessons/L07-subnet-routers-exit-nodes.md)
12. [Nat Traversal Derp Peer Relays](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/lessons/L08-nat-traversal-derp-peer-relays.md)
13. [Serve Funnel Tailscale Ssh](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/lessons/L09-serve-funnel-tailscale-ssh.md)
14. [Security Model Key Expiry Tailnet Lock](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/lessons/L10-security-model-key-expiry-tailnet-lock.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/tailscale/dictionary.md)


Part 1. Index.

Tailscale, Mesh VPN.
From "I connected two machines" to "I design secure private networking with Tailscale."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: what tailscale is and first tailnet
L02: wireguard foundation mesh model
L03: control plane vs data plane
L04: identity auth keys device lifecycle
L05: magicdns names and discovery
L06: acls tags grants policy as code
L07: subnet routers exit nodes
L08: nat traversal derp peer relays
L09: serve funnel tailscale ssh
L10: security model key expiry tailnet lock


Part 2. Rubric.

Tailscale, Mesh VPN: Self Assessment Rubric.

Tailscale is one of those tools that looks simple on the surface (install, log in, done) and rewards you for going deeper. The first few rungs are genuinely accessible in a weekend; the upper rungs require hands on production experience and a willingness to read source code and threat model documents. Be honest with yourself, the gap between "I've used it" and "I understand why it works" is large, and that gap is exactly what this rubric is designed to expose.


Part 3. Concepts.

Tailscale, Mesh VPN: CONCEPTS ladder.

Tailscale turns any collection of devices, laptops, servers, containers, phones, into a private encrypted network that works regardless of where those devices are physically located or what NAT and firewalls sit between them. Unlike a traditional VPN that funnels all traffic through a central gateway server, Tailscale builds a peer to peer mesh: each node talks directly to each other node (or through a relay only when a direct path is impossible). The rungs below climb from first install to security architecture.
Beginner Your First Tailnet: What Tailscale Actually Is.

Cluster: Mental model of an overlay mesh VPN vs. a traditional hub and spoke VPN; what a tailnet is; installing the client; logging in with an identity provider; the 100.x.y.z (CGNAT) address space; the admin console; / status / ping.

When you install Tailscale on two devices and log into the same account, those two devices form a tailnet, your private overlay network. Each device gets a stable IP in the 100.64.0.0/10 CGNAT range (RFC 6598), so addresses like never collide with your LAN or the public internet. Unlike a hub and spoke VPN where all traffic passes through a central server, devices on a tailnet aim to connect directly to each other. The admin console at login.tailscale.com is where you see, approve, and manage every device.

Handle: Install Tailscale on two devices, log in with the same identity, and ping one from the other by its 100.x address, then read and explain what each device row means (name, IP, OS, whether it's online, and key expiry).
Beginner The WireGuard Foundation and the Mesh Model.

Cluster: WireGuard as the encryption layer; public/private key pairs per node; the Noise protocol handshake conceptually; why it's a peer to peer mesh (every node can talk to every other) rather than routing everything through a server; symmetric data plane key rotation (roughly every few minutes per WireGuard session).

Tailscale uses WireGuard for all encrypted tunnels. Each node generates a public/private key pair; the Noise protocol (a modern handshake framework) authenticates peers using those keys and derives session keys for bulk encryption, no certificate authority required. Because WireGuard sessions are point to point, a three node tailnet has up to three separate tunnels (A and B, A and C, B and C), not one central pipe. Session keys rotate periodically as part of WireGuard's ratcheting design; check current WireGuard documentation for the exact rotation interval, but it is on the order of minutes.

Handle: Diagram the mesh for a 3 node tailnet, label each node's WireGuard keypair and the encrypted tunnels between them. Explain in plain English why traffic between two nodes is encrypted end to end even when it passes through a DERP relay.
Novice Control Plane vs. Data Plane: How Coordination Works.

Cluster: The coordination server's job (key distribution, device discovery, policy push, endpoint exchange) vs. the data plane (actual WireGuard traffic between peers); why the control server never decrypts traffic; the local agent (tailscaled) and its role; self hosted control planes (e.g., Headscale) conceptually.

Tailscale separates what devices exist and what policy applies (control plane, managed by the Tailscale coordination server) from actual encrypted traffic (data plane, pure WireGuard between peers). When you run, the local tailscaled daemon registers with the coordination server, which hands out WireGuard public keys and endpoint hints for other nodes, but never handles your data packets. Because traffic is WireGuard encrypted end to end with keys the control server distributed but cannot hold simultaneously, a compromised coordination server cannot read your traffic; it can only issue misleading key material, which is exactly what Tailnet Lock (Rung 10) defends against. Headscale is an open source reimplementation of the coordination server you can self host.

Handle: Write a one page explainer tracing what happens from to a working peer connection, separating each step into control plane (coordination) or data plane (WireGuard), and state precisely what an attacker who fully compromised the control server could and could not do.
Novice Identity, Auth Keys, and Device Lifecycle.

Cluster: Devices bound to user identities via an external IdP (Google, Microsoft/Entra, Okta, GitHub, OneLogin, custom OIDC); SSO and MFA inherited from the IdP; reusable vs. one time vs. ephemeral auth keys; pre authorized devices; tagged devices that belong to no user; device approval; SCIM user/group provisioning (verify exact provider support in current docs).

Every interactive device on a tailnet is tied to the identity of the user who authenticated, using whatever SSO/MFA rules your identity provider enforces, so revoking a user at the IdP propagates to Tailscale. For headless servers and CI runners that cannot do an interactive browser login, you instead use auth keys: reusable keys enroll many devices, one time keys enroll exactly one, and ephemeral keys cause the device to be automatically removed from the tailnet when it disconnects (ideal for short lived workloads). Tagged devices (e.g., ) are owned by no individual user, survive user offboarding, and are governed purely by ACL/grant policy. Device pre authorization lets new devices join without manual admin approval; device approval does the opposite, requiring admin sign off.

Handle: Provision a headless server onto the tailnet using an auth key (not interactive login), choose between ephemeral and reusable key types for the use case, and explain when a tagged identity is preferable to a user identity.
Intermediate MagicDNS: Names Instead of Numbers.

Cluster: MagicDNS auto assigning DNS names to devices; the tailnet domain (xxxx.ts.net); device naming and name based access; split DNS / global nameservers / "Override local DNS"; search domains; how exit nodes shift your DNS resolver; MagicDNS and automatic HTTPS certificates.

MagicDNS assigns every device a stable DNS name derived from its hostname and your tailnet domain (e.g., ), so you never have to memorize 100.x addresses. The Tailscale coordination server acts as a local nameserver on each device, intercepting queries for and resolving them from the tailnet's live device list. Split DNS lets you route queries for specific private domains (like internal.corp) to a chosen resolver while everything else goes to the public internet, enabling coexistence with existing internal DNS. When you use an exit node, your DNS queries follow the exit node's resolver, which can expose or change name resolution behavior; understanding this interaction matters for privacy and correctness. MagicDNS is a prerequisite for Tailscale provisioned HTTPS certificates (via Let's Encrypt), which Serve and Funnel (Rung 9) depend on.

Handle: Enable MagicDNS, reach a service on another node by its name instead of its 100.x address, then configure a split DNS rule so a specific internal domain resolves through a chosen private nameserver.
Intermediate Policy as Code: ACLs, Tags, and Grants.

Cluster: The tailnet policy file in HuJSON (JSON with comments and trailing commas); deny by default posture; tag owners and tagging devices; groups and autogroups; classic ACL rules (src/dst/ports) vs. the Grants model; coexistence of ACLs and Grants; ACL test blocks.

The tailnet policy file is the single source of truth for network access. By default, all inter device traffic is denied; you write rules to permit it. Devices can be tagged (e.g., ), and tags are owned by specific users or groups defined in the policy, preventing unauthorized self tagging. ACLs (the original syntax) express rules and will continue to work indefinitely, but Tailscale has frozen new feature development for ACLs. Grants are Tailscale's current recommended syntax, they can do everything ACLs do and also express application layer permissions (beyond just network allow/deny); grants receive ongoing feature additions. You can migrate gradually: ACLs and Grants coexist in the same policy file. Always include tests blocks in the policy file to assert that specific paths are allowed or denied, these run on every policy push.

Handle: Write a policy file defining and, using Grants to allow the web tier to reach the db tier on exactly one port and nothing else, with an ACL test block proving a disallowed path is denied. Verify the policy saves cleanly in the admin console.
Advanced Bridging Networks: Subnet Routers and Exit Nodes.

Cluster: Subnet routers advertising CIDR routes so non Tailscale devices become reachable; route approval in the admin console; exit nodes routing all internet traffic; overlapping subnets and the 4via6 feature; site to site connectivity.

A subnet router is a Tailscale node that advertises a local CIDR (e.g., ) into the tailnet, making devices on that LAN reachable by their real IPs without installing Tailscale on each one, useful for reaching printers, NAS boxes, or legacy servers. An admin must approve advertised routes in the console before they take effect. Exit nodes route all internet bound traffic from a client through one node, changing the client's apparent egress IP, useful for privacy or reaching geo restricted resources. When two subnet routers advertise overlapping ranges (a common multi site collision), the 4via6 feature resolves conflicts by encoding IPv4 routes as site scoped IPv6 addresses via; check current docs for CLI syntax and version requirements. Combining subnet routers at two sites gives site to site connectivity without dedicated VPN hardware.

Handle: Set up a subnet router to expose a LAN CIDR, approve the route, reach a non Tailscale LAN device from a remote node, then configure an exit node and verify your egress IP changes when you select it with.
Advanced Making the Mesh Connect: NAT Traversal, DERP, and Peer Relays.

Cluster: Why direct connections are hard (NAT, firewalls); the disco protocol and magicsock adaptive transport; STUN style endpoint discovery; port mapping via UPnP IGD / NAT PMP / PCP; DERP relays as encrypted fallback (TLS/443, never decrypting traffic); the start on DERP then upgrade to direct pattern; Peer Relays as a higher throughput relay option; reading / netcheck.

When two nodes both sit behind NAT, neither can receive inbound connections without help. Tailscale's disco protocol (built on magicsock) performs STUN style hole punching: each node advertises its local and external endpoints via the coordination server, then both sides fire simultaneous UDP packets to coax the NAT mappings open. If that fails, Tailscale tries port mapping protocols (UPnP IGD, NAT PMP, PCP). When all direct paths fail, traffic falls back to DERP (Designated Encrypted Relay for Packets), Tailscale operated relay servers that forward already encrypted WireGuard payloads over TLS on port 443 without decrypting them. Connections start on DERP immediately so they work right away, then upgrade to direct in the background. Peer Relays are a newer addition: Tailscale nodes within your tailnet can serve as relays, offering lower latency and higher throughput than geographically distant DERP servers; check current docs for availability and configuration. Use to see whether a path is direct or relayed, and to diagnose NAT type and reachability.

Handle: Use and to determine whether two nodes have a direct or relayed connection, identify the NAT/firewall reason when it's relayed, and describe one concrete change (a firewall rule, port mapping enablement) that could promote it to direct.
Expert Exposing and Accessing Services: Serve, Funnel, and Tailscale SSH.

Cluster: Tailscale Serve publishing a local service privately within the tailnet with automatic HTTPS; Tailscale Funnel exposing a service to the public internet through Tailscale's edge; the PROXY protocol for preserving client source IP; Tailscale SSH where the control plane authorizes and authenticates SSH via tailnet identity; check mode and session recording; security tradeoffs of each.

Tailscale Serve runs a local reverse proxy that makes a service available to your tailnet over HTTPS, with a certificate automatically provisioned via Let's Encrypt against your name, no cert management required, and the service is invisible to the public internet. Tailscale Funnel extends Serve by punching a hole through Tailscale's edge so the public internet can reach your service at your URL; it requires HTTPS and MagicDNS to be enabled, and it carries real privacy/security implications since the service is publicly addressable. When you need to preserve the connecting client's original IP (e.g., for logging), enable the PROXY protocol on the Serve/Funnel listener. Tailscale SSH replaces traditional SSH key distribution: the control plane authenticates the connecting user's tailnet identity and enforces policy rules (e.g., only may SSH to ), so you can remove entirely. Check mode requires a second human approval for sensitive sessions; session recording streams SSH sessions to a storage target for audit. The tradeoff: Tailscale SSH centralizes trust in the control plane, so its compromise matters more here than for the data plane.

Handle: Use Serve to expose an internal web app over HTTPS to your tailnet, then evaluate whether Funnel is appropriate to make it public (state the threat model). Separately, configure Tailscale SSH so access is governed by a grants/ACL rule keyed on identity or tags, not distributed SSH keys.
Master The Security Model: Key Expiry, Tailnet Lock, and Architecting Trust.

Cluster: Threat model of the control plane; node key expiry (default 180 days; re auth flow); tagged devices have key expiry disabled by default; data plane key rotation vs. node key expiry; Tailnet Lock requiring trusted signing nodes to admit new node keys; TOFU bootstrapping; tailnet wide design, least privilege grants, tag taxonomy, ephemeral nodes for CI, audit logging/network flow logs, segmentation; managed vs. self hosted control.

Tailscale's security model rests on a crucial property: the control plane distributes WireGuard public keys but cannot decrypt data plane traffic because it never holds private keys. A compromised coordination server can issue misleading key material, directing you to connect to a malicious node, but cannot read existing sessions. Node key expiry (default 180 days, configurable from 1, 180 days; tagged devices have expiry disabled by default) forces periodic re authentication, limiting how long a stolen device credential stays valid; verify the current default and options in the admin console since Tailscale may update defaults. Tailnet Lock defends against the key material injection attack: you designate a set of trusted signing nodes that must cryptographically co sign any new node key before the tailnet accepts it, using a Trust on First Use (TOFU) bootstrap; once initialized, even a fully compromised coordination server cannot admit an unsigned node. For production tailnet design, build a tag taxonomy that mirrors your blast radius boundaries (e.g., ), use ephemeral keys for all short lived workloads (CI runners, containers), write grants at minimum privilege, enable network flow logs and audit logging for incident response, and decide consciously whether the control plane trust model is acceptable or whether self hosting (Headscale) is warranted given your threat model.

Handle: Produce a one page security architecture for a real org: a tag taxonomy and grants policy, key expiry and re auth strategy, whether Tailnet Lock is warranted and how it's bootstrapped, plus audit/logging and ephemeral node choices, and justify each decision against a stated threat model.


Part 4. High Level Lesson.

Tailscale: The Complete Mesh VPN Mini Course.

Tailscale turns any set of devices, laptops, phones, servers, containers, into a private encrypted network that works no matter where those devices sit or what NAT/firewalls stand between them. Instead of a traditional hub and spoke VPN (every packet through one central gateway), Tailscale builds a mesh: each pair of nodes talks directly, encrypted end to end with WireGuard, and only falls back to a relay when a direct path is truly impossible. After Level 10 you will be able to: explain precisely why the coordination server can't read your traffic, provision and tag devices correctly for their lifecycle, write and test a real access control policy, bridge non Tailscale networks in and out of the mesh, diagnose and fix NAT traversal problems, expose services safely (or deliberately to the public), and design a full security architecture, tag taxonomy, key expiry strategy, and a reasoned Tailnet Lock decision, against a stated threat model.

The ten levels build strictly on each other: 1, 2 give you the mental model and the crypto primitive (WireGuard). 3, 4 separate "what talks to what" (control plane) from "who is this device" (identity/auth). 5, 6 add naming and access policy. 7, 8 extend the mesh's reach and explain how it actually finds paths through the real, messy internet. 9 puts application layer services on top. 10 pulls every earlier concept into one coherent security design.

How to use this lesson: Read it top to bottom once, then use it as a spoken review script, pause after each level's "Teaching" section and try to explain the concepts back out loud before reading the "Prove it" line. The Glossary at the end is your fast lookup during Q&A; every term you'll hear across the levels is defined there.

The 10 Level Map.

Level 1, Your First Tailnet: What Tailscale Actually Is.

Capability: Explain the overlay mesh model versus hub and spoke, install the client, authenticate, and read.

Concepts in this level's cluster: the mental model of an overlay mesh VPN vs. a traditional hub and spoke VPN; what a tailnet is; installing the client; logging in with an identity provider; the 100.x.y.z (CGNAT) address space; the admin console; / status / ping.

Teaching.

A traditional corporate VPN is hub and spoke: every device tunnels its traffic to a central gateway server, which then routes it onward. If your laptop in London wants to reach a server in Dublin, traffic physically travels London becomes hub becomes Dublin. That hub is a bottleneck, a single point of failure, and a latency tax, and someone has to keep it patched and scaled.

Tailscale is a mesh: devices connect peer to peer. There is still a central server, the coordination server, but it only does bookkeeping: handing out cryptographic identities, publishing public keys, and pushing policy. Your actual data never touches it. This split between control plane (coordination) and data plane (the encrypted tunnels themselves) is the single most important idea in the entire system, and you'll rediscover it at every level.

The set of all devices under one Tailscale account is a tailnet, think of it as your own private internet that exists only for devices you enroll. Every enrolled device gets a stable IP from, the CGNAT range reserved by RFC 6598. This block is not routable on the public internet, so these addresses are invisible externally and never collide with typical LAN subnets (though occasionally an ISP or router already uses this range internally, which requires reconfiguration to avoid conflicts). Unlike DHCP addresses, a device's Tailscale IP is stable for the life of its enrollment, same address whether it's on home Wi Fi, cellular, or in a datacenter.

Tailscale deliberately has no password system of its own. You authenticate through an existing identity provider, Google, Microsoft/Entra ID, Okta, GitHub, OneLogin, or any custom OIDC provider. Your Tailscale identity is your IdP identity: revoke someone's Google Workspace account and their Tailscale access lapses at next re auth, with no separate deprovisioning step.

Mechanically: when a device enrolls, it generates a WireGuard keypair locally, the private key never leaves the device. It sends its public key to the coordination server, which distributes it to every other device in the tailnet. From then on, any two devices that know each other's public keys can establish an encrypted tunnel directly. Tailscale tries hard to make that connection direct (peer to peer); only when NAT/firewalls make that truly impossible does it fall back to a DERP relay, and even then the relay only forwards already encrypted bytes, never plaintext (this becomes fully precise in Levels 2, 3, and 8).

The admin console  is your authoritative view: every enrolled device, its IP, OS, owner, and connection state. starts the daemon and authenticates a new device (prints a login URL if unauthenticated). lists every peer visible to the local node, IP, hostname, owning identity, OS, and connection state (, or for peers not yet contacted, connections are on demand, not pre established). is a Tailscale aware ping that additionally reports whether the path is direct or relayed and which DERP region was used, distinguishing it from plain ICMP ping.

Prove it: Install Tailscale on two devices, log in with the same identity, and ping one from the other by its 100.x address, then read and explain what each device row means (name, IP, OS, online state, key expiry).

Level 2, The WireGuard Foundation and the Mesh Model.

Capability: Explain WireGuard as the encryption/transport layer, describe the mesh topology precisely with keys, and know why encryption holds even through a relay.

Concepts in this level's cluster: WireGuard as the encryption layer; public/private key pairs per node; the Noise protocol handshake conceptually; why it's a peer to peer mesh rather than routing everything through a server; symmetric data plane key rotation (roughly every few minutes per WireGuard session).

Teaching.

WireGuard is Tailscale's entire data plane encryption layer, not a Tailscale invention, but a modern, deliberately minimal VPN protocol ( 4,000 lines vs. OpenVPN's hundreds of thousands) that Tailscale builds on top of. Every node generates its own long term static keypair at enrollment (Curve25519). Public keys travel through the coordination server; private keys never leave the device. This is the padlock analogy: you swap padlocks (public keys) but never hand over your pocket key (private key), so even someone who handles the sealed envelope in transit can't open it.

The handshake is built on the Noise Protocol Framework, specifically the pattern Noise IKpsk2 25519 ChaChaPoly BLAKE2s. Unpacking that name: IK means the initiator already knows the responder's static public key before the handshake starts (no certificate authority needed, the coordination server already distributed it); 25519 is Curve25519 for the Diffie Hellman math; ChaChaPoly is ChaCha20 Poly1305, an authenticated cipher that's both fast (no hardware AES needed) and integrity checked (tampered packets are dropped); BLAKE2s is the hash function used in key derivation via HKDF. The handshake is a fast 1.5 round trip exchange, after which both sides hold a pair of symmetric session keys, one per direction.

A second, separate key type matters here: the ephemeral keypair, generated fresh for every handshake and then discarded. Because session keys are derived using these ephemeral keys, compromising your long term private key later does not let an attacker decrypt past sessions, the ephemeral material that produced those old session keys is already gone. This is forward secrecy, achieved through key erasure (zeroing key material from memory once it's no longer needed).

Session keys themselves rotate roughly every 2 minutes while traffic flows (WireGuard's REKEY AFTER TIME ≈ 120 seconds), and a session goes stale after roughly 3 minutes of silence (REJECT AFTER TIME ≈ 180 seconds), triggering a fresh handshake on the next packet. Practical upshot: a device level compromise at any given moment exposes only a narrow recent window of traffic, not everything since enrollment.

Why mesh, not hub and spoke: every node can talk directly to every other node. For a 3 node tailnet (Laptop, Server, Phone), there are three independent, bidirectional WireGuard tunnels, Laptop and Server, Server and Phone, Laptop and Phone, each with its own session key pair derived from just those two nodes' key material. No third party, including the coordination server, participates in or can observe that negotiation. (Note: mesh capability doesn't mean N² active sessions at all times, inactive pairs simply have no live session until they need one.)

The coordination server's role here is precise and narrow: it is a public key directory. It stores and distributes public keys, enforces access policy, and tells nodes each other's current network endpoints. It never terminates a WireGuard session and never sees plaintext. This is why, even when traffic must relay through a DERP server (Level 8) because a direct path can't be established, the traffic is still fully end to end encrypted, DERP forwards opaque WireGuard ciphertext blindly, holding no session keys at all. Like a post office forwarding sealed envelopes it cannot open.

Prove it: Diagram the mesh for a 3 node tailnet, label each node's WireGuard keypair and the encrypted tunnels between them. Explain in plain English why traffic between two nodes stays encrypted even when it passes through a DERP relay.

Level 3, Control Plane vs. Data Plane: How Coordination Works.

Capability: Cleanly separate what the coordination server does from what WireGuard does, and reason precisely about a compromised control plane threat model.

Concepts in this level's cluster: the coordination server's job (key distribution, device discovery, policy push, endpoint exchange) vs. the data plane; why the control server never decrypts traffic; the local agent (tailscaled) and its role; self hosted control planes (Headscale) conceptually.

Teaching.

Precisely defined: the control plane is Tailscale's coordination server (or self hosted Headscale) handling device registration, distributing public keys, pushing policy, and brokering endpoint addresses. The data plane is the direct WireGuard traffic between peers, encrypted with keys the control server never holds. On every device, the tailscaled daemon is the single process orchestrating both sides: it contains a controlclient module (talks HTTPS/Noise IK to the coordination server), a LocalBackend (the conductor translating received network maps into WireGuard peer configuration), and the WireGuard engine itself (manages the actual encrypted sessions). Beneath the WireGuard engine sits magicsock, the UDP transport that finds the best real path to each peer (full treatment in Level 8).

Trace the full flow from to a working connection: (1) the device generates its WireGuard keypair locally, no network involved yet; (2) it authenticates via SSO through the coordination server, which mints a stable node key identity tied to your user account; (3) it uploads its public key and observed network endpoints; (4) it receives a network map (MapResponse) listing every peer it's authorized to reach, names, Tailscale IPs, public keys, endpoints, and applicable policy, which LocalBackend uses to configure WireGuard peers locally. Steps 1, 4 are entirely control plane. Once two nodes each hold the other's public key and endpoint hints, the coordination server's job for that pair is done, it steps aside. The actual WireGuard Noise handshake (data plane) happens directly between the two nodes, deriving a session key the control server never sees or could derive, because it holds neither node's private key and wasn't a party to the handshake. From then on, magicsock finds the best transport path (direct UDP, port mapped, or DERP fallback) and traffic flows, again, entirely data plane. Note the control channel is persistent: controlclient maintains a long lived connection so that new devices, policy changes, or endpoint changes propagate to affected nodes within seconds, even when no data is flowing.

What the coordination server knows: every node's public key and Tailscale IP, current network endpoints, tailnet membership/tags, and the ACL/grant policy you wrote. What it does not know: any private key, any session key, or the content of any packet.

The threat model, worked precisely. If an attacker fully compromised the coordination server, they could: inject a rogue node into your network map (the most serious risk, if your policy allows that node to reach services, it can connect); distribute stale/incorrect endpoint info; modify or suppress policy; see your network topology (device names, IPs, identity associations); or redirect traffic through an attacker controlled DERP relay (which would still see only ciphertext). They could not: decrypt any existing or future WireGuard session (session keys derive from private keys that never left the nodes); impersonate a node a peer has already verified; read traffic through DERP; or retroactively decrypt past sessions (forward secrecy holds regardless of control plane compromise). The practical conclusion: a compromised control plane is a serious integrity/availability event but not a confidentiality one, this is exactly the gap Tailnet Lock (Level 10) is built to close, by requiring rogue node keys to be cryptographically co signed by trusted signing nodes before peers accept them.

Headscale proves the architecture is genuinely separable: it's an open source reimplementation of the coordination server protocol that you self host. Official Tailscale clients connect to it exactly as they would to Tailscale's hosted service, and the WireGuard data plane is bit for bit unchanged, you replaced the mailroom, not the encryption. The tradeoff: Headscale doesn't implement every feature (notably Funnel and some enterprise/identity backend dependent features are missing or lag), and you now own its availability and security.

Prove it: Write a one page explainer tracing what happens from to a working peer connection, separating each step into control plane or data plane, and state precisely what an attacker who fully compromised the control server could and could not do.

Level 4, Identity, Auth Keys, and Device Lifecycle.

Capability: Provision headless devices correctly using auth keys, choose the right key type, and understand tagged vs. user identity.

Concepts in this level's cluster: devices bound to user identities via an external IdP; SSO/MFA inherited from the IdP; reusable vs. one time vs. ephemeral auth keys; pre authorized devices; tagged devices that belong to no user; device approval; SCIM provisioning.

Teaching.

Every human facing device is bound to the identity of the user who authenticated, via SSO through your IdP. Because Tailscale delegates authentication entirely, your MFA policy is whatever your IdP enforces, and user offboarding at the IdP level propagates automatically. Every device has a node key (its WireGuard keypair); for user owned devices this expires by default after 180 days, forcing periodic re authentication, the mechanism by which access is revoked when someone leaves (verify the current default in the admin console, since Tailscale has adjusted defaults before).

For headless servers and CI runners that can't do an interactive browser login, you use auth keys, pre shared credentials generated in the admin console (or via API) and passed with. Auth keys have their own separate expiry (governing how long the key can be used to enroll new devices, distinct entirely from node key expiry, which governs how long an already enrolled device stays on the tailnet). There are three properties you configure independently on a key:
One time vs. reusable: a one time key is consumed and auto revoked after its first use, ideal for a single specific machine, since a leaked but already used key is worthless to an attacker. A reusable key can enroll many devices repeatedly until expiry or manual revocation, necessary for fleets (Terraform, Kubernetes), but must be treated like a long lived password (secrets manager, not plaintext).
Ephemeral: a flag on either key type. An ephemeral node is automatically removed from the tailnet shortly after it disconnects, the right model for CI runners, containers, and any stateless workload, since your tailnet never accumulates dead entries.
Pre authorized: bypasses the device approval queue entirely, so the device joins immediately rather than waiting for admin sign off.

Tagged devices are the conceptual leap that everything downstream (Levels 6, 9, 10) depends on. A user owned device's access derives from that user's identity, correct for a laptop, catastrophic for a production database (permissions would evaporate the moment the owner's account is deprovisioned). A tag (e.g. ) gives a device a role identity instead: applying a tag for the first time removes the user ownership association, disables key expiry by default (there's no human to periodically re authenticate a server meant to run indefinitely), and makes ACL/grant membership derive from the tag rather than any person. Only users listed as tag owners in the policy file's tagOwners stanza can apply a given tag, a deliberate choke point, since tags represent long lived escalated trust. Because compromised tagged nodes don't naturally rotate credentials via re auth, pairing tags with least privilege grants (Level 6) is what actually limits blast radius.

Device approval (an optional tailnet setting) holds every newly enrolling device in a pending state until an admin explicitly approves it, regardless of how it authenticated, a defense in depth gate for regulated environments. Pre authorized keys bypass this.

For ongoing automated provisioning, Tailscale recommends OAuth clients over static reusable keys: a long lived, scoped API credential that programmatically mints fresh auth keys at provision time (all such keys must be tagged, you cannot mint a user owned key from an OAuth client this way), minimizing the exposure window of any single key. SCIM provisioning (available with select IdPs like Okta and Entra ID on higher tier plans, verify current support) automatically syncs users/groups from your IdP into Tailscale, so IdP side deprovisioning propagates without manual Tailscale side action.

Prove it: Provision a headless server onto the tailnet using an auth key (not interactive login), choose between ephemeral and reusable key types for the use case, and explain when a tagged identity is preferable to a user identity.

Level 5, MagicDNS: Names Instead of Numbers.

Capability: Use device names instead of IPs, and configure split DNS for coexistence with existing internal DNS.

Concepts in this level's cluster: MagicDNS auto assigning DNS names; the tailnet domain (xxxx.ts.net); device naming and name based access; split DNS / global nameservers / "Override local DNS"; search domains; exit nodes shifting your DNS resolver; MagicDNS and automatic HTTPS certificates.

Teaching.

When you enable MagicDNS, Tailscale installs a virtual resolver at on every node (an address within the CGNAT range, reachable from any node running the client). This resolver lives entirely inside the tailscaled process: when it sees a query for a tailnet device name, it answers instantly from its already maintained in memory peer map, no network round trip. For a query matching a configured split DNS domain, it forwards to the specified nameserver. Everything else forwards to your configured global nameservers (or the pre existing system resolver if none are set). This local answer property is why tailnet name resolution has essentially zero latency.

Every tailnet gets a permanent domain of the form. A device named myserver is reachable at the FQDN. Because MagicDNS automatically pushes the tailnet domain as a search domain to every node, you can type just myserver and the OS tries the full FQDN before giving up, the daemon resolves it locally and returns the 100.x address. Device names come from the OS hostname at enrollment; duplicates get numeric suffixes; you can rename in the admin console without changing the underlying Tailscale IP.

Split DNS is implemented via "restricted nameservers": you add a custom nameserver in the admin console and check "Restrict to domain," which tells every node's resolver to forward queries matching that suffix to the specified IP, while everything else goes to global resolvers. This lets resolve via your internal AD/Pi hole/Bind server while google.com still resolves publicly, but the internal nameserver must itself be reachable via the tailnet (either it runs Tailscale, or it's behind a subnet router from Level 7). A nameserver added without the domain restriction becomes a global nameserver, answering everything the daemon doesn't handle locally. "Override local DNS" goes further: it forces every node to ignore OS/DHCP assigned resolvers entirely and use only Tailscale configured ones, powerful for uniform policy, but dangerous if your configured resolver becomes unreachable (all DNS on that machine fails).

Exit nodes change the resolver in play. When a node activates an exit node (Level 7), all its traffic, including DNS, routes through the exit node before reaching the internet. The local resolver still answers tailnet names locally regardless, but global queries now follow the exit node's routing table, so a global nameserver that's only reachable on your original LAN may silently stop working. The fix is to point split DNS or global nameservers at either a public IP or a Tailscale peer address, which remains reachable regardless of exit node routing.

MagicDNS is also the prerequisite for Tailscale's HTTPS certificate feature: because is a real public domain, enabling HTTPS in the admin console lets Tailscale provision genuine Let's Encrypt certificates for device FQDNs via. The tradeoff is that issuing a public certificate means the FQDN appears in public Certificate Transparency logs, the naming scheme becomes publicly searchable (though the device itself remains tailnet restricted). Certificates last 90 days and need renewal (automatable via cron/systemd timer). This certificate infrastructure is a direct dependency for Serve and Funnel (Level 9).

Prove it: Enable MagicDNS, reach a service on another node by its name instead of its 100.x address, then configure a split DNS rule so a specific internal domain resolves through a chosen private nameserver.

Level 6, Policy as Code: ACLs, Tags, and Grants.

Capability: Read and write the tailnet policy file, understand deny by default, and write tested least privilege rules.

Concepts in this level's cluster: the tailnet policy file in HuJSON; deny by default posture; tag owners and tagging devices; groups and autogroups; classic ACL rules (src/dst/ports) vs. the Grants model; coexistence of ACLs and Grants; ACL test blocks.

Teaching.

The tailnet policy file is the single source of truth for all access control, stored on the coordination server, pushed to every node, and enforced locally by each device without a round trip through any central gateway. It's written in HuJSON ("Human JSON"): standard JSON plus single line  and block  comments and trailing commas, so that rules can be annotated inline, essential once the file gets long and someone needs to know why a rule exists, not just what it says.

The baseline posture is deny by default: there is no explicit "deny" action in the syntax, every listed rule is an allow, and anything not covered by a rule is implicitly blocked. A fresh tailnet with an empty policy is fully dark for peer to peer traffic.

Tags (Level 4 recap) let you write rules against roles instead of individual machines. Before a tag can be used anywhere, it must be declared in tagOwners, which maps each to the users/groups/autogroups permitted to apply that tag, an empty array means only can. Groups are manually maintained named lists of users. Autogroups are built in, automatically maintained sets: (every human authenticated user), (tailnet admins), (every tagged device), and (the public internet, used for exit node rules).

There are two coexisting rule syntaxes, and getting the distinction right matters: ACLs (acls key) are the original format, each rule has, a src array, and a dst array where the port is embedded directly in the string. ACLs still work indefinitely but are frozen, no new features. Grants (grants key) are the current recommended syntax: the action field disappears (grants are always allows), and destination/port are split into separate fields, dst (hosts/tags only) and ip (an array of port/protocol specifiers like, or for everything). Grants additionally support application layer permissions (app), route filtering (via), and device posture checks (srcPosture) that ACLs will never receive. ACLs and grants can coexist in the same file during migration, but be careful: a connection is allowed if either a matching ACL or a matching grant permits it, so a stale wildcard ACL can silently undermine grants meant to restrict something.

Policy tests (the tests block) are assertions evaluated on every save or CI push: each test names a src and lists accept (must be reachable) and deny (must not be reachable) destination:port pairs. If any test fails, the entire policy update is rejected, this is what makes "policy as code" an enforced guarantee rather than a slogan. The habit that prevents real incidents: write more deny tests than accept tests, since the risk in a growing policy is accidental over grant, not under grant. A concrete worked example: tagOwners declares and; a grant allows on only; a test asserts that path is accepted and that (SSH) and from are denyed, plus that (ordinary humans) can't reach the DB tier directly at all. Because policy tests run as static analysis against the rules (not against live traffic), they execute in milliseconds and can block a bad policy before it's ever live.

The recommended operational practice is GitOps: store the policy file in a private Git repository, review changes via pull request, and run (or the official GitHub Action) in CI on every change, applying validated changes to the tailnet automatically on merge.

Prove it: Write a policy file defining and, using Grants to allow the web tier to reach the db tier on exactly one port and nothing else, with an ACL test block proving a disallowed path is denied. Verify the policy saves cleanly in the admin console.

Level 7, Bridging Networks: Subnet Routers and Exit Nodes.

Capability: Expose non Tailscale LAN devices into the tailnet, and route all internet traffic through a chosen node.

Concepts in this level's cluster: subnet routers advertising CIDR routes so non Tailscale devices become reachable; route approval in the admin console; exit nodes routing all internet traffic; overlapping subnets and the 4via6 feature; site to site connectivity.

Teaching.

A subnet router is a Tailscale node that bridges a physical LAN it sits on into the tailnet, so devices on that LAN, printers, NAS boxes, legacy servers with no Tailscale client, become reachable by their real IPs without installing anything on them. Mechanically, tells the coordination server "route packets for this CIDR to me." Crucially, this advertisement is not automatically propagated, an admin must explicitly approve it in the admin console first (or via an autoApprovers policy stanza for automated infrastructure). This is a deliberate safety gate: without it, any compromised node could declare itself the router for an arbitrary subnet and hijack traffic. Once approved, clients must also opt in on their own side with, enabled by default on Windows/macOS/iOS/Android, but requiring an explicit flag on Linux (so server operators aren't surprised by silently overridden routing tables).

On the router itself, the Linux kernel needs IP forwarding enabled (net.ipv4.ip forward); without it, packets destined for the LAN are simply dropped as not addressed to this machine. The router also typically performs masquerade (source NAT), rewriting the source IP of forwarded packets to its own LAN address, otherwise the LAN device would see a reply destination of, have no route back to it, and drop the response.

An exit node solves a different problem: it advertises the two default routes, and, so a client selecting it routes all internet bound traffic through that node, useful for privacy or for presenting a known egress IP. Tailscale automatically carves out exceptions so control plane and DERP traffic bypass the exit node tunnel (otherwise the control plane would try to route through itself). Enable with (still requires admin approval), select with on the client, and disable with (empty).

4via6 solves the overlapping subnet problem in multi site deployments: if Site A and Site B both advertise (extremely common, since it's a default home router range), the tailnet can't distinguish them by CIDR alone. 4via6 deterministically encodes a site ID plus the original IPv4 address into a unique IPv6 address, so each site's devices become unambiguously addressable even with identical IPv4 ranges. MagicDNS can even synthesize human readable names for these addresses. Requires Tailscale v1.24+ on the subnet router; check current docs for exact plan availability.

Two or more subnet routers can advertise the same CIDR for high availability, Tailscale treats the oldest as primary and fails over (roughly 15 seconds) if it goes offline; regional routing on higher tier plans routes clients to the nearest healthy router instead of one global primary. One important gotcha: don't enable on a standby router sharing routes with a peer in the same region, or it will inefficiently route its own local traffic through the other router. Combining subnet routers at two physical sites, each exposing the other's LAN, gives you site to site connectivity without dedicated VPN hardware.

Prove it: Set up a subnet router to expose a LAN CIDR, approve the route, reach a non Tailscale LAN device from a remote node, then configure an exit node and verify your egress IP changes when you select it with.

Level 8, Making the Mesh Connect: NAT Traversal, DERP, and Peer Relays.

Capability: Diagnose whether a connection is direct or relayed, understand why, and know how to fix it.

Concepts in this level's cluster: why direct connections are hard (NAT, firewalls); the disco protocol and magicsock adaptive transport; STUN style endpoint discovery; port mapping via UPnP IGD/NAT PMP/PCP; DERP relays as encrypted fallback; the start on DERP then upgrade to direct pattern; Peer Relays as a higher throughput relay option; reading / netcheck.

Teaching.

NAT was designed for client initiated traffic (you send a request out, a reply is allowed back). It was never designed for two machines behind separate NATs to initiate connections to each other simultaneously, neither has a stable, externally reachable address, and routers silently drop unsolicited inbound packets. NAT types fall on a spectrum: full cone/endpoint independent NAT (easy) assigns a stable external port regardless of destination, so simple discovery suffices; port restricted cone NAT (medium), common on home routers, requires simultaneous hole punching, both peers fire packets at each other's discovered endpoint at the same instant, so each router sees an "outbound" connection and opens a matching inbound mapping; symmetric/address and port dependent NAT (hard) assigns a fresh randomized port for every destination, defeating hole punching entirely because neither side can predict the port the other will get. reports this directly as.

Before any hole punching can happen, each device must learn its own external address via a STUN style exchange (RFC 5389/8489), probing DERP servers, which double as STUN servers, from multiple interfaces to gather a set of candidate endpoints. In parallel, Tailscale tries to negotiate an explicit stable mapping via UPnP IGD, NAT PMP, or PCP (the modern successor to NAT PMP), if the router supports and has one enabled, this sidesteps the symmetric NAT problem entirely by creating a predictable external port. (UPnP has a security downside worth naming: it lets any LAN device, including malware, request port forwards; NAT PMP/PCP are narrower in scope.) netcheck's PortMapping field shows what was detected.

Once candidate endpoints exist on both sides, the disco protocol (built into magicsock) runs authenticated ping/pong probes to each candidate, authenticated with node keys so a man in the middle can't spoof them, confirming both reachability and peer identity. magicsock is Tailscale's custom adaptive UDP transport sitting beneath WireGuard: it continuously monitors path health, races multiple working paths and keeps the lowest latency one, and can silently migrate an active session to a better path without WireGuard or the application noticing.

When no direct path can be found, most commonly symmetric NAT on one or both sides, or outbound UDP blocked entirely, traffic falls back to DERP (Designated/Detoured Encrypted Relay for Packets). DERP runs as a TCP over TLS relay, typically on port 443, which is why Tailscale works even in heavily locked down networks where only outbound 443 is permitted. The critical property, worth restating precisely because it's easy to doubt: DERP servers forward already encrypted WireGuard ciphertext and cannot decrypt it, because session keys never leave the two communicating devices. Every connection actually starts on DERP (so you get connectivity immediately, without waiting for NAT traversal to finish) and races to upgrade to direct in the background, the pattern is "start relayed, upgrade to direct," never the reverse. If direct traversal keeps failing, DERP simply remains the permanent path, with identical security properties to a direct connection, only latency differs.

Peer Relays (introduced October 2025) add a middle tier: a node inside your own tailnet, designated via a grant policy, that can relay traffic for other nodes at throughput much closer to a direct connection than a geographically distant shared DERP server can offer, valuable for high throughput workloads (database replication, media streaming) stuck behind hard NAT. magicsock tries available peer relays before falling back to DERP. Configuration requires an explicit grant in the policy file naming which sources may use which relay nodes, simply tagging a node is not sufficient.

Reading the tools: (run several rounds, since the first pong is almost always via DERP while disco races in the background) reports the path as, or (a bare address = direct, the goal). reports UDP availability, IPv4/IPv6 reachability, MappingVariesByDestIP, detected PortMapping protocols, and per region DERP latency, run it on both sides of a stuck connection, since NAT traversal is inherently a two sided problem. Concrete fixes: enable NAT PMP/PCP on the router and restart Tailscale to renegotiate; open a firewall pinhole for inbound/outbound UDP 41641; or, if direct is structurally impossible, deploy a peer relay.

Prove it: Use and to determine whether two nodes have a direct or relayed connection, identify the NAT/firewall reason when it's relayed, and describe one concrete change (a firewall rule, port mapping enablement) that could promote it to direct.

Level 9, Exposing and Accessing Services: Serve, Funnel, and Tailscale SSH.

Capability: Publish services privately or publicly with automatic HTTPS, and replace SSH key management with identity based access.

Concepts in this level's cluster: Tailscale Serve publishing a local service privately within the tailnet with automatic HTTPS; Tailscale Funnel exposing a service to the public internet through Tailscale's edge; the PROXY protocol for preserving client source IP; Tailscale SSH where the control plane authorizes and authenticates SSH via tailnet identity; check mode and session recording; security tradeoffs of each.

Teaching.

Think of these as three concentric circles of exposure. Tailscale Serve runs a local reverse proxy on the device: listens on 443 at the device's MagicDNS name and forwards to, with a TLS certificate provisioned via a DNS 01 ACME challenge (the control plane sets the necessary DNS TXT record; your private key never leaves the device). Access is tailnet private by construction, the MagicDNS name resolves only to a Tailscale IP, unreachable from the public internet, and your existing grants (Level 6) still govern who inside the tailnet can actually reach it. Serve can also proxy a static directory or a literal text response, and makes the config persist beyond the invoking terminal session; inspects current state.

Tailscale Funnel extends Serve by punching a hole through Tailscale's edge so the public internet can reach the same endpoint. Mechanically: Tailscale advertises your hostname in public DNS pointing at a Funnel relay server; a public client's HTTPS connection to that hostname reaches the relay, which opens an encrypted tunnel back to your device; the relay is a TCP passthrough that cannot decrypt payload (same DERP style guarantee). Hard constraints: only ports 443, 8443, and 10000 are allowed; TLS is mandatory; and your tailnet policy must carry the funnel node attribute for the relevant tag/node. By default your backend sees the relay's IP, not the real visitor's, if you need genuine client IPs (rate limiting, logging), enable the PROXY protocol, but your backend must be explicitly configured to parse it (nginx; Caddy: a proxy protocol listener wrapper) or requests will be garbled. Because Funnel URLs are publicly resolvable, expect them to be crawled/scanned, never rely on URL obscurity, and add real application layer auth before funneling anything sensitive.

Tailscale SSH replaces distributed authorized keys entirely: makes tailscaled intercept connections to port 22 on the device's Tailscale IP and authenticate them using the connecting node's already established WireGuard/tailnet identity rather than handing off to sshd's key verification (conventional sshd keeps working unaffected on the public/LAN IP in parallel). Access is governed by an ssh block in the policy file, where each rule specifies: action, (immediate, relying purely on current tailnet identity) or (requires a fresh IdP re authentication, including any MFA your IdP enforces, before the session is granted, mandatory practice for root or production access); src (users/groups/tags allowed to initiate); dst (destination tags or, never bare ); users (which Unix accounts are reachable, is the sane least privilege default); and, for rules, checkPeriod (how long a successful check is cached before re prompting, from 1 minute to 168 hours, or to force fresh auth on every single connection). Revoking someone's tailnet membership or tightening the policy revokes SSH access instantly, no key rotation ceremony anywhere.

Session recording streams terminal output (screen content, not keystrokes) in asciinema compatible format to a designated recorder node (tagged, running tsrecorder, writing to local disk or S3 compatible storage) for compliance/audit. denies the session outright if no recorder is reachable ("fail closed", the right default for regulated environments); the default false lets sessions proceed unrecorded if recorders are down ("fail open"). A web based SSH Console in the admin console offers the same policy enforced access without any local SSH client setup.

Prove it: Use Serve to expose an internal web app over HTTPS to your tailnet, then evaluate whether Funnel is appropriate to make it public (state the threat model). Separately, configure Tailscale SSH so access is governed by a grants/ACL rule keyed on identity or tags, not distributed SSH keys.

Level 10, The Security Model: Key Expiry, Tailnet Lock, and Architecting Trust.

Capability: Threat model the control plane precisely and design a full, defensible tailnet security architecture.

Concepts in this level's cluster: threat model of the control plane; node key expiry (default 180 days; re auth flow); tagged devices have key expiry disabled by default; data plane key rotation vs. node key expiry; Tailnet Lock requiring trusted signing nodes to admit new node keys; TOFU bootstrapping; tailnet wide design, least privilege grants, tag taxonomy, ephemeral nodes for CI, audit logging/network flow logs, segmentation; managed vs. self hosted control.

Teaching.

Everything in this level rests on keeping three distinct key types straight, since they have entirely different lifecycles and management concerns. WireGuard session keys are ephemeral, generated per handshake via Diffie Hellman, rotate roughly every two minutes automatically, are never stored anywhere, and are never a management concern, this is the layer that gives Tailscale its "the control plane literally cannot decrypt your traffic" property, unconditionally. Node keys are the long lived X25519 identity keypairs registered with the coordination server at enrollment; these are what expire, 180 days by default for user owned devices (verify current default), forcing periodic re authentication as a hygiene measure so a stolen credential doesn't persist forever. Auth keys are separate again: one time or limited use enrollment tokens with their own configurable expiry that governs only the enrollment window, not the device's ongoing access once enrolled, conflating the two is a common and consequential mistake.

Key expiry is deliberately not a cryptographic requirement but a security hygiene forcing function. Two design choices manage its operational cost: tagged nodes have key expiry disabled by default (there's no human to click through re auth on a server meant to run indefinitely, you now rely on your policy file and control plane trust instead, so pair this with monthly node audits and flow log anomaly alerts), and ephemeral nodes expire on disconnect rather than on a timer, eliminating the orphan key problem for CI/containers entirely.

Tailnet Lock is the architecturally most significant security feature, because it removes the coordination server from the trust chain for node admission. Normally, when the coordination server says "trust node X's public key," peers simply do. Tailnet Lock introduces a Tailnet Key Authority (TKA), an append only, cryptographically signed log of trusted node keys that only a quorum of signing nodes (devices whose signing keys you personally control, never transmitted to the coordination server) can extend. The coordination server distributes TKA updates but cannot forge them, because it never possesses a signing key. Bootstrapping uses Trust on First Use (TOFU): on an already enrolled node generates its signing key and initializes the log with all currently enrolled nodes signed in; designates additional signing nodes for redundancy. After initialization, any new node's key must be countersigned by a signing node before peers accept it, meaning a fully compromised coordination server cannot unilaterally admit a rogue device. The operational cost is real and worth naming honestly: you need at least one signing node online to add any new device, and initializing with only a single signing node is a serious mistake (losing it means you can never add another device), always bootstrap with at least two, in separate physical locations.

Grants for security architecture (building on Level 6): tag based grants survive personnel changes (a rule from to doesn't rot when engineers join or leave, unlike a rule keyed to a specific person's email), encode intent explicitly and auditably, and let you start broad and tighten incrementally toward true least privilege without a rewrite.

Audit logging has two genuinely distinct surfaces, worth not conflating: configuration audit logs record who changed the tailnet's config itself, policy edits, node approvals, key expiry changes, answering governance questions like "who approved that server?" Network flow logs record which node communicated with which other node, on what port, for how long, and how much data, metadata about the fact of communication, never content (Tailscale genuinely cannot see content, as established in Levels 2, 3). Both are plan gated (verify current availability) and both can stream to an external SIEM; flow logs retain only 30 days natively, so any organization with a real incident response SLA needs to stream to durable storage from day one, not as a future improvement.

Managed vs. self hosted is a genuine, non obvious tradeoff, not a default good vs bad choice: managed Tailscale means trusting Tailscale, Inc.'s SOC 2 audited, globally available infrastructure, for most organizations the residual risk (an insider or breach forging node keys, absent Tailnet Lock) is acceptable given the operational benefit. Headscale shifts that trust from "the vendor" to "your own ability to operate infrastructure securely", appropriate given real operational maturity and/or regulatory requirements, actively harmful if a single unpatched Headscale instance becomes your new highest value target.

Putting it together, a real security architecture states an explicit threat model first (credible adversaries, crown jewel assets, acceptable blast radius for one compromised node, you cannot design controls without naming what you fear), then derives: a tag taxonomy mapping every machine class to a role and environment tag (never share a tag between CI runners and long lived infrastructure, a CI compromise shouldn't imply database access); a grants policy built from deny all upward; a per device class key expiry table (default expiry for personal laptops, disabled but audited for tagged servers, ephemeral for CI, possibly explicit re auth schedules for high privilege subnet routers/exit nodes); a reasoned Tailnet Lock decision (most organizations legitimately answer "not warranted", that's a valid, defensible outcome if documented against the stated threat model, not an oversight); and audit/flow logging with SIEM streaming and at least one concrete alert rule (e.g., any policy change outside a change window).

Prove it: Produce a one page security architecture for a real org: a tag taxonomy and grants policy, key expiry and re auth strategy, whether Tailnet Lock is warranted and how it's bootstrapped, plus audit/logging and ephemeral node choices, and justify each decision against a stated threat model.

Glossary.

ACL (Access Control List), The legacy tailnet policy rule format (src/dst/ports, port embedded in dst). Frozen for new features but supported indefinitely; superseded by Grants.

ACL tests / Policy tests, Assertions in the tests block naming a source and its required accept/deny destinations. Run on every policy save; a failing test rejects the whole update.

Advertise routes, A subnet router announcing a CIDR to the coordination server via; requires separate admin approval before other nodes see it.

Auth key, A pre generated token  letting a device join without interactive SSO. One time, reusable, ephemeral, and pre authorized are independent configurable properties.

Autogroup, A built in, automatically maintained set of nodes: (all human identity nodes), (all tagged nodes).

CGNAT range (100.64.0.0/10), RFC 6598 block Tailscale reuses for stable tailnet IPs; not publicly routable.

Check mode, A Tailscale SSH rule requiring fresh IdP re authentication before a session, cached for checkPeriod.

Coordination server, Tailscale's central control plane service; stores/distributes public keys and policy; never sees plaintext traffic.

Control plane, The management layer (coordination server + controlclient): identity, key distribution, policy, network maps.

Data plane, The layer carrying actual traffic: WireGuard tunnels between peers (direct or via DERP/peer relay).

Deny by default, Tailscale's baseline posture: absence of an explicit allow rule means the connection is blocked.

DERP (Designated/Detoured Encrypted Relay for Packets), Tailscale's TLS/443 relay servers, used as the immediate starting path for every connection and the permanent fallback when direct fails. Cannot decrypt traffic.

Device approval, Optional tailnet setting holding new devices in a pending state until admin approval; pre authorized keys bypass it.

Direct vs. relayed connection, Direct = peer to peer WireGuard UDP; relayed = via peer relay or DERP.

disco protocol, Tailscale's authenticated ping/pong path discovery protocol, layered on magicsock.

Ephemeral node, A device enrolled with an ephemeral auth key, auto removed from the tailnet shortly after disconnecting.

Exit node, A node advertising /, routing a client's entire internet bound traffic through it.

4via6, Encodes a site ID + IPv4 address into a unique IPv6 address to resolve overlapping subnet collisions across sites.

Grant, The modern policy primitive: src, dst, ip (ports/protocols), plus app, via, srcPosture. Receives ongoing feature development.

Group, A manually maintained named list of users in the policy file (groups key).

Headscale, An open source, self hosted reimplementation of the coordination server; unchanged WireGuard data plane, some features (e.g. Funnel) missing.

HuJSON, "Human JSON": JSON plus comments and trailing commas, used for the tailnet policy file.

Identity provider (IdP), External SSO service (Google, Entra ID, Okta, GitHub, OneLogin, custom OIDC) that Tailscale delegates all human authentication to.

Key expiry, Automatic node key invalidation after a configurable period (default 180 days for user devices; disabled by default for tagged devices).

Least privilege, Granting only the minimum access required; enforced via granular grants/tags/autogroups.

MagicDNS, Automatic DNS naming for every tailnet device via a local resolver at.

magicsock, Tailscale's adaptive UDP transport beneath WireGuard; handles path discovery, switching, and relay fallback transparently.

Mesh VPN, Topology where every node connects directly to every other node, vs. hub and spoke's central gateway.

NAT traversal, Techniques (STUN, port mapping, disco hole punching) for establishing direct UDP connections through NAT; DERP is the fallback when it fails.

NAT PMP / PCP, Protocols for requesting a port mapping from a NAT router; PCP is the modern successor to NAT PMP.

netcheck: diagnoses NAT type, UDP reachability, port mapping support, and DERP latency.

Network flow logs, Metadata only logs of which node talked to which, exportable to SIEM; no payload content.

Node key, The WireGuard keypair identifying a device; public half distributed via the coordination server; subject to expiry.

Node key rotation, Generating a fresh node keypair, typically triggered by re authentication after expiry.

Noise protocol, WireGuard's handshake framework (Noise IKpsk2 variant), providing forward secrecy and mutual authentication.

OIDC (OpenID Connect), The identity layer on OAuth 2.0 used for custom/enterprise IdP integration.

Overlay network, A virtual network (the tailnet) built atop the physical internet, ignoring physical topology.

Peer relay, A tailnet member node volunteering as a higher throughput relay tier, preferred over DERP when direct fails. Requires a grant policy.

Pre authorized device, A device joining via a key flagged to bypass device approval.

PROXY protocol, A header preserving the original client IP through Serve/Funnel, must be explicitly supported by the backend.

Public/private keypair, Curve25519 asymmetric keys underlying every node's WireGuard identity; private half never leaves the device.

Re authentication, Renewing tailnet membership (typically via SSO) after node key expiry; generates a new keypair.

Route approval, Required admin action after a subnet router advertises routes, before other nodes can use them.

Reusable key, An auth key usable for multiple device enrollments until expiry/revocation.

SCIM, Protocol syncing users/groups from an IdP into Tailscale automatically (select IdPs, higher tier plans).

Session recording, Tailscale SSH feature capturing terminal output to a recorder node in asciinema format.

Signing node, A device holding a TKA signing key, able to countersign new node keys under Tailnet Lock.

Site to site, Connecting two physical sites' subnets via subnet routers at each end.

Split DNS, Routing queries for specific domains to a chosen nameserver while other queries go elsewhere.

SSO (Single Sign On), Authenticating once via IdP for tailnet access; Tailscale stores no passwords.

STUN, Protocol for a device to learn its own public IP/port as seen externally; used in endpoint discovery.

Subnet router, A node advertising a physical LAN's CIDR into the tailnet.

Tag, A role label  applied to a device, removing personal ownership and governing access via policy.

Tag owner, Users/groups authorized (via tagOwners) to apply a specific tag.

tailscaled, The background daemon on every node; orchestrates control plane communication and the WireGuard data plane.

Tailnet, The private network formed by all devices under one Tailscale account.

Tailnet Key Authority (TKA), The append only signed log of trusted node keys underlying Tailnet Lock.

Tailnet Lock, Requires new node keys to be signed by trusted signing nodes before acceptance, even by a compromised coordination server.

Tailnet policy file, The single HuJSON document defining all access rules, groups, tags, DNS settings, and tests.

Tailscale Funnel, Exposes a Serve published service to the public internet via Tailscale's edge relays (ports 443/8443/10000 only).

Tailscale ping, Diagnostic peer ping reporting direct vs. relayed path, latency, and DERP region/peer relay.

Tailscale Serve, Publishes a local port/file/text to tailnet members only, over automatic HTTPS via MagicDNS certs.

Tailscale SSH, Authenticates/authorizes SSH via tailnet identity and policy grants instead of distributed SSH keys.

ts.net domain, The public DNS domain under which tailnet MagicDNS names are registered, enabling real HTTPS certs.

UPnP IGD, A router protocol for automatic port forwarding; convenient but broader security exposure than NAT PMP/PCP.

WireGuard, The kernel level VPN protocol underlying all Tailscale data plane encryption; Noise handshake + ChaCha20 Poly1305.

Zero trust, The security model requiring authentication/authorization for every connection regardless of network location; Tailscale implements this via node identity plus deny by default policy.


Part 5. What Tailscale Is And First Tailnet.

Your First Tailnet: What Tailscale Actually Is.
Overlay mesh VPN: every device gets a stable private IP and talks directly to every other device, no matter where in the world it is.

Tier: Beginner Lesson handle: Install Tailscale on two devices, log in with the same identity, and ping one from the other by its 100.x address, then read and explain what each device row means.

Intuition.

Imagine you and a colleague both plug extension cords into the same power strip. Doesn't matter that you're in different cities, or that your colleague's building has a completely different electrical grid, the strip is a shared bus, and anything plugged into it reaches anything else on it.

That's Tailscale. It creates a virtual private network, not a physical cable, but a software layer, that makes your laptop in a coffee shop, your home server, your cloud VM in Frankfurt, and your phone on LTE all behave as if they share one private Ethernet segment. Each device gets a stable address in the range (something like ), and that address never changes, no matter which Wi Fi network the device is currently on.

Now contrast that with how most people picture a "VPN." The classic corporate VPN is a hub and spoke design: every device tunnels all its traffic to a central server (the hub), and that server routes it onward. If your laptop in London wants to reach a server in Dublin, the traffic physically travels London becomes New York hub becomes Dublin. The hub is a bottleneck, a single point of failure, and a latency tax. It also means someone has to operate that hub, keep it patched, and make sure it doesn't fall over when the whole company logs in Monday morning.

Tailscale is a mesh: London talks directly to Dublin, peer to peer. There is a central server, Tailscale's coordination server, but it only does bookkeeping: handing out cryptographic identities, publishing each node's public key, and distributing policy. Your actual data never touches it. The coordination server never sees your traffic; it only ensures that every node knows how to reach every other node. This distinction between the control plane (the coordination server) and the data plane (the actual encrypted tunnels between peers) is the single most important idea in Tailscale. You will see it again in every subsequent lesson.

The set of all devices that belong to the same Tailscale account is called a tailnet. Think of it as your private internet, a mini internet that exists only for the devices you choose to enroll.

What's Actually Happening.

The address space.

Tailscale allocates addresses from, the CGNAT range reserved by RFC 6598. This is not routable on the public internet, which means your Tailscale IPs are invisible to external observers but also cannot accidentally collide with normal public traffic. The range gives roughly 4 million addresses, enough for any reasonable tailnet. Tailscale assigns each device one IPv4 address and one IPv6 address (in the range); for day to day use you mostly interact with the form.

Crucially, these addresses are stable. The same device always gets the same address, regardless of whether it is on home Wi Fi, a corporate network, 4G, or sitting in a datacenter. This is different from DHCP addresses that change every day. It is also different from the public IPs your ISP assigns, which may be shared or rotated. Your Tailscale IP is yours for the lifetime of that device's enrollment.

Identity via your existing SSO.

Tailscale deliberately does not have its own username and password system. There are no Tailscale passwords. Instead, you authenticate through an existing identity provider: Google, Microsoft (Entra ID / Azure AD), GitHub, Okta, OneLogin, or any provider that speaks OpenID Connect (OIDC). When you run on a device, it opens a browser tab, you log in with your Google account (or whichever provider your tailnet uses), and that login grants the device a cryptographic certificate tied to your identity.

The implications are significant. Your Tailscale identity is your Google identity (or GitHub identity, etc.). Revoke someone's Google Workspace account, and their Tailscale devices become unauthenticated, no separate deprovisioning step. This will matter a lot more once you reach Lesson 4 (auth keys, tags, and device lifecycle), but for now just internalize: Tailscale identity = your SSO identity.

The coordination server's actual job.

When a new device logs in, it generates a WireGuard key pair locally. The private key never leaves the device. The device sends its public key to Tailscale's coordination server, along with its current IP addresses. The coordination server distributes that public key to every other device in the same tailnet. Every other device now knows how to initiate an encrypted tunnel to the new device, and vice versa.

The coordination server also holds your access policy: the rules that say which devices can talk to which other devices on which ports. When you change a policy rule in the admin console, the coordination server pushes the new policy to all connected devices within seconds.

What the coordination server does not do: handle any of your application data. When your laptop pings your home server, the ICMP packets go directly from your laptop to your home server through an encrypted WireGuard tunnel. They do not pass through Tailscale's servers.

WireGuard underneath.

The encrypted tunnels themselves are WireGuard tunnels. WireGuard is a modern, lean VPN protocol that lives in the Linux kernel (and in userspace on other platforms). It uses contemporary cryptography (Curve25519, ChaCha20 Poly1305, BLAKE2s) and has an unusually small, auditable codebase. Tailscale builds on top of WireGuard and adds everything WireGuard deliberately leaves out: key distribution, peer discovery, NAT traversal, access control, and a user friendly enrollment flow. You will go deep on WireGuard in Lesson 2; for now, just know that each connection is a WireGuard tunnel, and WireGuard is the reason that tunnel is fast and cryptographically sound.

Peer to peer vs relayed.

Tailscale tries hard to establish a direct encrypted connection between any two nodes. Most of the time it succeeds, even across NAT and firewalls, using a combination of STUN (a protocol that lets a device learn its public IP and port) and hole punching. When a direct path is genuinely impossible, both nodes are behind symmetric NAT that cannot be traversed, Tailscale falls back to its DERP relay servers (Designated Encrypted Relay for Packets). DERP connections are still end to end encrypted; the relay server can forward packets but cannot read them. Lesson 8 covers this machinery in depth.

The Workflow (Copy This).

This procedure assumes you have two machines: call them machine A (e.g., your laptop) and machine B (e.g., a second laptop, a Raspberry Pi, a cloud VM, or your phone). Both need internet access. The procedure is identical on any platform; the install step differs by OS.

Step 1, Create a Tailscale account
Go to https://login.tailscale.com/start.
Click "Sign up" and choose your identity provider (Google, GitHub, Microsoft, etc.).
Complete the OAuth flow. Tailscale creates a new tailnet associated with your identity.

You now have an empty tailnet and an admin console at https://login.tailscale.com/admin.

Step 2, Install Tailscale on machine A

Choose the method for your OS:
macOS: Download the Mac app from tailscale.com/download or install via. There are two macOS variants (app store version and a network extension variant); either works for this exercise.
Linux: Run the official one liner:

This adds Tailscale's package repository and installs the daemon. Check the current docs at tailscale.com/docs/install/linux if you prefer manual steps or a specific distro package.
Windows: Download the installer from tailscale.com/download. It installs a system service and a tray icon.
iOS / Android: Install from the App Store or Google Play.

Step 3, Authenticate machine A

On Linux or macOS (CLI):

Tailscale prints a URL. Open it in a browser on any device, log in with the same identity provider you used in Step 1, and click "Connect." On macOS with the GUI app, or on Windows, the app opens the browser automatically when you click "Log in."

Once authenticated, the terminal returns (or the tray icon changes to connected). Verify:

You should see one row, machine A itself, with a address and the state or similar.

Step 4, Note machine A's Tailscale IP

This prints just the IPv4 address, e.g. Write it down or copy it. You will use it from machine B.

Step 5, Install and authenticate machine B

Repeat Steps 2 and 3 on machine B using the same identity provider and the same account. If machine B is a Linux server with no browser, prints a URL, paste that URL into a browser on any device where you are already logged in, then click "Connect."

Step 6, Verify both machines appear in the admin console

Go to https://login.tailscale.com/admin/machines. You should see both machine A and machine B listed with their addresses and a green "Connected" indicator. If a machine shows as offline, it simply means its Tailscale daemon is not running, start it with (Linux) or launch the app (macOS/Windows).

Step 7, Ping machine A from machine B

On machine B, use the Tailscale aware ping:

(substitute machine A's actual address)

You should see output like:

The first line shows an initial relay bounce (DERP) before the direct path was established. The second line shows the direct peer to peer WireGuard connection. Subsequent pings will consistently use the direct path.

You can also use regular ICMP ping:

Both work. gives you extra diagnostic information (direct vs relayed, latency, which DERP region was used).

Step 8, Read and understand it

Run on either machine:

Expected output shape:

Each row is one device in your tailnet. The columns are:
Tailscale IP: the address assigned to that device.
Hostname: the device name as registered (usually the machine's hostname at enrollment time; rename it in the admin console if you want something cleaner).
User: the identity the device was authenticated as (your SSO email).
OS: reported operating system.
Connection state: for the local device, shows when a direct WireGuard path exists, when using a relay, or for peers where no connection has been established yet (which is fine, connections are on demand).

Produce the Artifact.

Fill in this template for your tailnet. You should be able to complete every field after finishing the workflow above.

Once every field is filled in, you have completed the artifact for this lesson.

Pitfalls.

The browser URL expires before you open it.
When prints an authentication URL on a headless server, the URL has a limited time window. If you wait too long, it will be rejected. Run again to get a fresh URL. The device is not permanently blocked, just re initiate enrollment.

Machine B cannot ping machine A, even though both appear in the admin console.
The most common cause is a local firewall on machine A that blocks ICMP. On Linux, check or. Tailscale traffic arrives on the tailscale0 network interface; ensure your firewall accepts traffic on that interface. On Windows, Windows Defender Firewall may need a rule to allow ICMPv4 inbound.

shows the remote peer as offline or.
This is normal until you actually try to communicate with that peer. Tailscale establishes connections on demand, not proactively. Run to initiate a connection, then re run.

Machine stays in relay (DERP) and never goes direct.
Give it a few seconds, the transition from relay to direct typically takes one to three seconds as Tailscale's path discovery completes. If it never goes direct after 30 seconds, it means both machines are behind NAT that Tailscale cannot traverse with hole punching (symmetric NAT). The relay still works and is still end to end encrypted; you are not losing security, only some latency. Lesson 8 explains why this happens and what you can do about it.

says "already connected" but pings fail.
The daemon may have a stale connection state. Try to force re authentication and reconnection. On macOS/Windows, quit the app and relaunch it.

Both machines enrolled but under different identities.
If you accidentally used a different Google account on machine B than on machine A, they will be in different tailnets and will not see each other at all. Log out of machine B with, then re run and authenticate with the same account as machine A.

CGNAT conflict: your physical network is already using addresses.
Some ISPs use the CGNAT range for their infrastructure, and some home routers are configured to assign addresses from it. If your LAN already routes, Tailscale addresses may be unreachable. Tailscale's documentation on CGNAT conflicts explains the options, which include configuring your router to use a different private range. Check for current remediation steps.

Machine removed from tailnet after idle timeout.
Tailscale's default key expiry (set at the tailnet level) will eventually invalidate a device's credentials, causing it to show as expired in the admin console. You can re authenticate with and then approve it in the console, or disable key expiry for specific devices in the admin console. Lesson 4 covers key expiry and the device lifecycle in detail.

Terms Used.

Tailnet
The set of all devices enrolled under the same Tailscale account. Every device in a tailnet can potentially reach every other device, subject to access policy rules.

CGNAT range
Carrier Grade NAT, the IPv4 address block defined by RFC 6598. Tailscale uses this range for its overlay addresses. The block is not routable on the public internet.

Overlay network
A virtual network built on top of an existing physical network (the internet). The overlay creates the illusion of a single flat private network even though the underlying physical paths vary.

Mesh VPN
A VPN topology where every node can communicate directly with every other node, rather than routing all traffic through a central hub. Tailscale is a mesh VPN.

Hub and spoke VPN
The traditional VPN topology: all client traffic is tunneled to a central server (the hub) which then routes it onward. OpenVPN and most corporate VPN appliances use this model.

Coordination server
Tailscale's central server, hosted at controlplane.tailscale.com. It distributes cryptographic public keys, access policy, and peer addresses. It is part of the control plane and never sees user data.

Control plane
The component responsible for configuration, key distribution, and policy. In Tailscale, this is the coordination server. It answers the question: "Who is allowed to talk to whom, and how do they find each other?"

Data plane
The component that carries actual user data. In Tailscale, this is the encrypted WireGuard tunnels between devices. It answers the question: "How does a packet travel from A to B?"

WireGuard
The VPN protocol underlying Tailscale's encrypted tunnels. WireGuard is lean, modern, and uses public key cryptography. Each peer's private key stays on that device; only public keys are shared.

DERP (Designated Encrypted Relay for Packets)
Tailscale's relay servers, used when a direct WireGuard connection cannot be established due to NAT or firewalls. Traffic relayed through DERP remains end to end encrypted, the relay sees ciphertext only.

Direct connection
A peer to peer WireGuard path established directly between two nodes, without any relay. This is the preferred path; Tailscale always tries to achieve it.

Identity provider (IdP)
An external service that authenticates users via OAuth 2.0 / OIDC. Tailscale supports Google, GitHub, Microsoft Entra ID, Okta, OneLogin, and custom OIDC providers. There are no native Tailscale passwords.

The CLI command that starts the Tailscale daemon and initiates authentication. Running it on an unenrolled device generates a login URL; running it on an enrolled device reconnects.

The CLI command that shows every device in your tailnet visible to the local node, along with Tailscale IPs, owner identities, connection state, and bandwidth counters.

A diagnostic command that probes a peer using Tailscale's DISCO protocol. Unlike plain ICMP ping, it reports whether the connection is direct or relayed, which DERP region is involved, and round trip latency.

A CLI command that prints the local device's Tailscale IP address(es). prints only the IPv4 address.

Admin console
The web UI at. It shows all enrolled devices, lets you manage access policy, and is the authoritative view of your tailnet's state.

Going Deeper.

You now have a working two node tailnet and a concrete mental model: Tailscale is an overlay mesh that gives each device a stable address, authenticates through your existing SSO, and routes traffic peer to peer without a data plane hub.

Several questions naturally arise. Why is WireGuard so much better than older VPN protocols? What does "key based encryption" actually mean, and what does it guarantee? If there are no central servers carrying your data, how do two nodes even find each other and agree on encryption keys?

These questions are exactly what Lesson 2, The WireGuard Foundation and the Mesh Model addresses. You will learn how WireGuard's public key design works, why the mesh topology scales better than hub and spoke, and how Tailscale uses WireGuard as a primitive rather than as a finished product. The key insight of Lesson 2 is that each node holds its own private key and that the data plane is therefore end to end encrypted by construction, not by policy, not by configuration, but by the mathematics of the key exchange. Understanding that will make everything about Tailscale's security model (Lesson 10) click into place.


Part 6. Wireguard Foundation Mesh Model.

The WireGuard Foundation and the Mesh Model.
Built on bedrock: WireGuard gives every node its own keypair and encrypts traffic end to end, the coordination server brokers introductions, never your data.

Tier: Beginner Lesson handle: Diagram the mesh for a 3 node tailnet showing each node's WireGuard keypair and the encrypted tunnels, and explain in plain English why traffic between two nodes is encrypted end to end even if it passes through a relay.

Intuition.

Imagine you and two friends want to pass secret notes in a crowded room. Before the party starts, each of you generates a padlock (your public key) and keeps the matching key (your private key) in your own pocket. You swap padlocks with each other, but crucially, nobody ever hands over their pocket key. Now when Alice wants to send Bob a note, she seals it inside Bob's padlock. Only Bob's pocket key can open it. Even if the note passes through Charlie's hands on the way, Charlie cannot read it, he doesn't have Bob's key.

Tailscale's WireGuard layer works exactly like this. Every device in your tailnet generates its own keypair at enrollment time. Public keys travel through the coordination server (the party host who helps you swap padlocks). Private keys never leave the device that created them. Once two nodes know each other's public keys, they negotiate a shared session secret directly and encrypt all traffic between themselves. The coordination server, even Tailscale's own servers, cannot decrypt that traffic. It literally never sees it.

This is not a marketing claim. It follows directly from how WireGuard's cryptographic design works, and by the end of this lesson you will be able to trace each step and explain it to someone else.

What's actually happening.

WireGuard: the fast lane underneath Tailscale.

WireGuard is a modern, open source VPN protocol created by Jason Donenfeld and first merged into the Linux kernel in 2020 (kernel 5.6). It is intentionally minimal, the reference implementation is around 4,000 lines of code compared to OpenVPN's hundreds of thousands. That minimalism makes it auditable, fast, and easy to reason about. Tailscale chose it precisely because of those properties: they wanted to inherit its security model and add only what WireGuard deliberately left out (key distribution, NAT traversal, policy).

When Tailscale enrolls a device, it generates a WireGuard keypair for that device and registers the public key with the coordination server. From that moment on, the device's identity in the data plane is its WireGuard public key. Everything else, IP addresses, hostnames, access control rules, is layered on top of that identity.

The Noise Protocol Framework.

WireGuard's handshake is built on the Noise Protocol Framework, specifically a pattern called Noise IKpsk2 25519 ChaChaPoly BLAKE2s. That name is a precise recipe:
IK: the initiating side knows the responder's long term static public key in advance (the I = the initiator's static key is transmitted; the K = the responder's static key is already known).
25519: all Diffie Hellman operations use Curve25519, an elliptic curve selected for speed and resistance to implementation bugs.
ChaChaPoly: symmetric encryption uses ChaCha20 Poly1305, an authenticated encryption cipher that is both fast (no hardware AES acceleration needed) and provides integrity checking so a tampered packet is detected and dropped.
BLAKE2s: the hash function used in key derivation, faster than SHA 2 on smaller inputs.
psk2: supports an optional pre shared symmetric key for post quantum defense in depth, inserted at the second message.

You do not need to memorize the pattern name. What you do need to hold onto is the structure: WireGuard uses a 1.5 round trip handshake (initiator sends, responder replies, initiator confirms). After that handshake completes, both sides hold a pair of symmetric session keys, one for each direction, that were derived from the Diffie Hellman computation. Those session keys are what encrypt your actual data packets.

Long term vs. ephemeral keys.

WireGuard distinguishes two types of keys:

Long term static keypair: generated once for the lifetime of the WireGuard interface. In Tailscale's case, this is generated at device enrollment. The public key is what gets registered with the coordination server and shared with peers. The private key sits on device in memory (and on disk, protected by the OS).

Ephemeral keypair: generated fresh for every handshake. The ephemeral key is used in the Diffie Hellman computation and then thrown away. This provides forward secrecy: even if someone records your encrypted traffic today and later steals your long term static private key, they cannot decrypt past sessions because the ephemeral keys that produced those session keys no longer exist.

Symmetric session keys and their rotation.

After the handshake, WireGuard derives two symmetric session keys using HKDF (HMAC based Key Derivation Function) with BLAKE2s:
A key for the initiator to responder direction
A key for the responder to initiator direction

Data packets are encrypted with ChaCha20 Poly1305 using these session keys. WireGuard then rotates these session keys approximately every 2 minutes (REKEY AFTER TIME ≈ 120 seconds) as long as traffic is flowing. If a session goes completely quiet for roughly 3 minutes (REJECT AFTER TIME ≈ 180 seconds), it is considered stale and the next packet triggers a new handshake. Ephemeral keys and session keys are zeroed from memory after they expire, this is called key erasure and it is what makes forward secrecy meaningful in practice.

Why does this matter for Tailscale? It means that even a device level compromise at a point in time exposes only a narrow window of past traffic, not everything since the device was enrolled.

The mesh topology.

A traditional corporate VPN works like a hub and spoke road system. Every office sends all its traffic to headquarters (the hub), which routes it to the right destination. This creates a bottleneck, adds latency, and means the hub sees everything.

A mesh network is different. Every node can talk directly to every other node. There is no central routing hub for data traffic. Think of it like a city where every building has a direct road to every other building, you never have to go through downtown.

For a 3 node tailnet, call them Laptop, Server, and Phone, the mesh looks like this:

Each line is an independent, bidirectional WireGuard tunnel. Laptop and Server share a session key pair negotiated between just those two nodes. Server and Phone share a different session key pair. Laptop and Phone share yet another. No node can decrypt tunnels it is not a party to.

Each node also holds:
Its own long term static keypair (private key never leaves the device)
The public keys of every other node it is allowed to reach
A symmetric session key pair for each active peer connection

Here is that same 3 node picture annotated with keys:

This is what "peer to peer mesh" means precisely: every pair of nodes negotiates their own shared secret from their own private material. No third party participates in or can observe that negotiation.

The coordination server's actual role.

The coordination server (Tailscale's hosted service, or a self hosted Headscale instance) does exactly one thing relevant to the data plane: it acts as a public key directory. When Laptop joins the tailnet, the coordination server tells it: "here are the public keys and network endpoints of Server and Phone." Laptop then uses those public keys to initiate WireGuard handshakes directly with Server and Phone.

The coordination server:
Stores and distributes public keys, not private keys
Enforces access control (which nodes are allowed to talk to which)
Tells each node the current network endpoints (IP addresses and ports) of its peers
Never terminates a WireGuard session itself
Never sees the plaintext of any data packet

This is why Tailscale can truthfully say the coordination server never sees your traffic. It does not have the session keys. It was not a party to the Noise handshake. The session keys exist only in the memory of the two nodes that negotiated them.

What happens when traffic must relay through DERP.

Sometimes two nodes cannot establish a direct connection, both are behind NAT that doesn't cooperate, or a firewall blocks UDP. In that case, Tailscale routes traffic through a DERP (Designated Encrypted Relay for Packets) server.

Here is the critical point for this lesson: even when traffic passes through a DERP relay, it is still end to end encrypted with WireGuard. The DERP server is a dumb forwarder. It receives WireGuard encrypted packets addressed (by public key) to a destination node and forwards them. It cannot decrypt them because it does not hold the session keys, those exist only on Laptop and Server (or whatever pair is communicating).

Think of it like the postal service. The post office (DERP) carries sealed envelopes between you and a friend. The post office can see the outside of the envelope (the destination public key) but cannot read the letter inside (the encrypted payload). You sealed it with a lock only your friend can open.

This property, that end to end encryption holds whether the path is direct or relayed, is central to Tailscale's security model and is what the next several lessons build on.

The workflow (copy this).

These steps let you inspect the WireGuard layer on any Tailscale node and observe the concepts above with real data.

Prerequisites: A tailnet with at least two nodes enrolled (from L01). Tailscale running on both.
Confirm Tailscale is using WireGuard

On Linux:

On macOS (Tailscale uses a userspace WireGuard implementation; inspect via the CLI):

On Windows, open PowerShell as Administrator:
Read your node's public key

Or on any OS:

Note the public key. This is the key the coordination server shares with your peers.
See your peers' public keys

Each peer appears with its own public key. Confirm these are different from your own.
Observe the handshake timer on Linux

The timestamp shown is the most recent WireGuard handshake with each peer. Watch it update as traffic flows; it should refresh approximately every 2 minutes. This is the session key rotation in action.
Check whether a connection is direct or relayed

The output reports whether the path is direct or going through a DERP server. Try from a machine behind a strict NAT (e.g., a phone on cellular) and from one on an open network. Notice that the encryption is the same either way, only the path differs.
Force a fresh handshake (Linux)

Observe the handshake timestamp update.

Produce the artifact.

Draw or type out the following diagram for your own 3 node tailnet. If you only have 2 nodes, use a hypothetical third.

Fill in the public key values using and. Check the path boxes using. Write your answer to the DERP question before moving on.

Pitfalls.

Pitfall 1: Confusing "Tailscale encrypts traffic" with "Tailscale the company can't read traffic."

Both are true, but for different reasons. Tailscale the protocol encrypts using WireGuard. Tailscale the company cannot read your traffic because the session keys are derived on your devices and never transmitted to or through the coordination server. The company operates the coordination server but the coordination server participates only in the control plane (key distribution), not the data plane. Verify this claim yourself by checking what data exposes: you see public keys, not private keys or session keys.

Pitfall 2: Thinking DERP means your traffic is unencrypted.

Students sometimes read "relay server" and assume the encryption stops there. It does not. DERP servers forward WireGuard encrypted packets opaquely. The Tailscale team has confirmed publicly that DERP servers cannot decrypt traffic because they do not hold WireGuard session keys, which exist only in the memory of the two communicating nodes. If you run your own DERP server, you can confirm this: you will see encrypted bytes arrive and leave, but you cannot reconstruct the payload.

Pitfall 3: Conflating long term static keys with session keys.

WireGuard uses two distinct key types. The long term static keypair is your node's identity. The session keys are what actually encrypt data, and they are derived fresh every 2 minutes from a Diffie Hellman computation that includes ephemeral keys. Losing your long term static private key is serious (an attacker can impersonate your node), but it does not automatically expose past traffic, because the session keys that protected that traffic were derived from ephemeral keys that have since been erased.

Pitfall 4: Assuming every pair of nodes has a pre established tunnel.

WireGuard tunnels are established on demand. If Laptop and Phone have never communicated, there is no active session key between them. The first packet Laptop sends to Phone triggers a handshake. The coordination server has already provided the public keys and endpoints, so the handshake can happen directly. The tunnel appears when needed.

Pitfall 5: Thinking the mesh means N² persistent connections.

The mesh topology means every node can talk to every other node. It does not mean there are always N² active WireGuard sessions. Inactive sessions time out. Only pairs that are actively communicating maintain live sessions. This is important for large tailnets (hundreds of nodes): a node typically has active sessions with only a handful of peers at any given time.

Pitfall 6: Running and seeing nothing on macOS or Windows.

Tailscale uses a userspace WireGuard implementation on those platforms (not the kernel module), so may not surface the interface. Use or instead. The WireGuard layer is still there; it's just not exposed through the kernel wg tool.

Terms used.

WireGuard: A modern VPN protocol that uses public key cryptography to establish encrypted tunnels between peers. Merged into the Linux kernel in 2020. Tailscale uses it as the data plane encryption layer.

Noise Protocol Framework: A family of cryptographic handshake protocols designed by Trevor Perrin. WireGuard uses the Noise IKpsk2 25519 ChaChaPoly BLAKE2s pattern, which governs how two parties exchange public information and derive shared session keys.

Long term static keypair: The Curve25519 public/private key pair generated once for a WireGuard interface (in Tailscale's case, at device enrollment). The public key serves as the node's identity. The private key never leaves the device.

Ephemeral keypair: A Curve25519 key pair generated fresh for each WireGuard handshake and erased immediately afterward. Provides forward secrecy.

Diffie Hellman (DH): A mathematical technique that lets two parties each compute the same shared secret using only their own private key and the other party's public key, without ever transmitting the shared secret. WireGuard uses the Curve25519 variant.

Curve25519: An elliptic curve designed by Daniel Bernstein, chosen for WireGuard because it is fast, constant time (resists timing attacks), and has a clean security proof.

ChaCha20 Poly1305: An authenticated encryption cipher used by WireGuard to encrypt data packets. ChaCha20 provides confidentiality; Poly1305 provides integrity (a tampered packet is detected and dropped). Does not require hardware AES acceleration.

BLAKE2s: A fast cryptographic hash function used by WireGuard in key derivation. More efficient than SHA 2 for short inputs.

Session keys: The symmetric keys derived at the end of a Noise handshake, used to encrypt actual data packets. Exist only in the memory of the two communicating nodes. Rotate approximately every 2 minutes while traffic flows.

Forward secrecy: The property that compromise of long term keys does not expose past session keys, because those session keys were derived from ephemeral keys that have since been erased.

Key erasure: The practice of zeroing cryptographic key material from memory once it is no longer needed. WireGuard erases ephemeral keys and session keys after they expire.

Mesh topology: A network design where every node can reach every other node directly, without routing data through a central hub. Tailscale implements a mesh over WireGuard tunnels.

Tailnet: Tailscale's term for your private mesh network, the set of devices enrolled under your account and connected through WireGuard tunnels.

REKEY AFTER TIME: WireGuard's internal constant ( 120 seconds / 2 minutes) after which a new handshake is initiated if traffic is flowing. Controls session key rotation frequency.

REJECT AFTER TIME: WireGuard's internal constant ( 180 seconds / 3 minutes) after which a stale session is rejected. The next packet triggers a new handshake.

Coordination server: The central Tailscale service (or self hosted Headscale) that distributes public keys, network endpoints, and access policies to nodes. Participates in the control plane only; never terminates WireGuard sessions or sees data plane traffic.

DERP (Designated Encrypted Relay for Packets): Tailscale's relay infrastructure used when direct peer to peer connections cannot be established (e.g., both peers behind restrictive NAT). DERP servers forward WireGuard encrypted packets opaquely; they cannot decrypt traffic because they do not hold session keys.

HKDF (HMAC based Key Derivation Function): The key derivation function WireGuard uses (with BLAKE2s) to derive session keys from the Diffie Hellman output.

Userspace WireGuard: An implementation of the WireGuard protocol that runs in user space rather than as a kernel module. Tailscale uses this on macOS, Windows, and iOS for compatibility. Functionally equivalent to the kernel module from a security standpoint.

Going deeper.

Understand the Noise Protocol formally: The WireGuard paper (wireguard.com/papers/wireguard.pdf) is surprisingly readable for a cryptography paper. Section 5 describes the handshake in full. You do not need to understand every proof, but reading the handshake message layout will solidify what you learned here.

Read Tailscale's own explanation: tailscale.com/blog/how tailscale works is authoritative and goes into NAT traversal in more depth than this lesson covers. It is the canonical source for the control plane/data plane separation.

Inspect a live DERP path: Use and compare the output when one device is on a mobile network (typically relayed) vs. on the same Wi Fi as another device (typically direct). Notice the latency difference, and confirm that neither path is unencrypted.

Verify forward secrecy experimentally: On Linux, run to see the current session keys. Wait 2+ minutes and run it again. The keys will have changed. This is the rotation you read about above.

Bridge to Lesson 3: You now know that WireGuard handles the data plane (encrypted peer to peer tunnels with rotating session keys) and that the coordination server handles identity and key distribution. The next lesson, Control Plane vs Data Plane: How Coordination Works, digs into exactly what the coordination server does, how it authenticates devices, distributes the network map, and enforces policy, without ever touching your data. That separation is the foundation for everything in the access control and architecture lessons that follow.


Part 7. Control Plane Vs Data Plane.

Control Plane vs Data Plane: How Coordination Works.
The post office never reads your letters: Tailscale's coordination server arranges introductions and hands out public keys, but your encrypted traffic flies directly between peers, invisible to it.

Tier: Novice Lesson handle: Trace what happens from to a working peer connection, labeling every step as control plane or data plane, and state what an attacker who compromised the coordination server could and could not do.

Intuition.

Picture a corporate mailroom that handles addresses and forwarding rules, but all the actual envelopes are sealed with locks only the sender and recipient hold keys to. The mailroom knows who is on the distribution list and where everyone sits. It does not know, and cannot know, what is written inside any envelope, because it never had a key.

Tailscale's coordination server is that mailroom. Its job is:
Collecting and publishing each node's public key and current address (so peers know how to reach each other)
Distributing the network map (the list of every node in your tailnet, their names, IPs, and tags)
Pushing policy (ACL rules, DNS settings, route advertisements)

Everything above is the control plane: management traffic, metadata, orchestration.

Once two nodes know each other's public keys and where to find each other, they form a WireGuard tunnel directly, peer to peer. That tunnel is the data plane. No coordination server is involved. No coordination server can see inside it, because the encryption keys are generated on each device and the private halves never leave.

This split is not just an implementation detail; it is the central architectural decision that defines Tailscale's security model. Understanding it deeply lets you reason about trust, about what you are handing to a third party, and about what stays under your control regardless of what happens to that third party.

What's actually happening.

The cast of characters.

Before tracing the flow, name the components precisely.

tailscaled, the daemon (background process) that runs on every Tailscale node. On Linux it runs as a systemd service; on macOS and Windows it runs as a system extension or background service. Everything Tailscale does on a device, speaking to the coordination server, managing the WireGuard interface, enforcing ACLs locally, is orchestrated by tailscaled.

LocalBackend, the central in process orchestrator inside tailscaled. It is the glue layer that receives network maps from the control client and translates them into WireGuard configuration. Think of it as the conductor: it never plays an instrument itself, but it tells every section what to do.

controlclient, the module inside tailscaled that speaks to the coordination server over HTTPS, using a custom Noise IK protocol (X25519 key exchange, ChaCha20 Poly1305 encryption). This is the control plane pipe. It is long lived: after initial registration it holds a persistent streaming connection for map updates.

The coordination server (login.tailscale.com for Tailscale's hosted service), the central broker. It stores public keys, tailnet membership, device metadata, and policy. It issues node IDs. It never stores or sees WireGuard session keys or decrypted traffic.

WireGuard engine, the component inside tailscaled (wrapping wgengine) that manages the actual WireGuard interface and peer configurations. This is the data plane inside the device: it encrypts outgoing packets and decrypts incoming ones using the shared session keys derived from each node's private key.

magicsock, Tailscale's UDP transport layer that sits below WireGuard. It is responsible for finding the best real world path to a peer (direct UDP, via port mapping, or via DERP relay) and switching paths transparently. You will learn more about magicsock in L08; for now just know it is how WireGuard packets actually travel between machines.

The two planes, defined precisely.

The step by step flow from to working connection.

Walk through this with two machines: Node A (your laptop) and Node B (a server), both about to join the same tailnet for the first time.

Phase 1, Control Plane: Node A registers.

Step 1: Key generation (local, never leaves the device)

When tailscaled starts for the first time, it generates a WireGuard private/public key pair using Curve25519. The private key is stored in local state (typically on Linux) and never transmitted anywhere. Only the public key will be shared.

This is control plane setup, but it happens entirely locally, no network involved yet.

Step 2: Authentication with the coordination server

Node A's controlclient opens an HTTPS connection to login.tailscale.com. Because Node A is new, it has no node key known to the server. tailscaled prints a URL (or opens a browser) pointing to Tailscale's OAuth flow. You log in with your SSO provider (Google, GitHub, Microsoft, or your IdP). The coordination server mints a node key, a stable identity for this device within your tailnet, and associates it with your user account.

Everything in steps 1, 2 is control plane: identity establishment.

Step 3: Node A uploads its public key and current endpoints

After authentication, controlclient sends Node A's WireGuard public key and its observed network endpoints (its LAN IP, any public IP visible from the outside, UDP port numbers) to the coordination server. The server stores these, associates them with Node A's identity, and makes them available to other authorized nodes.

Think of this as Node A saying: "Here is my public lock. Anyone who wants to send me encrypted traffic should use this. And here is where I can currently be found."

Control plane: key publication, endpoint registration.

Step 4: Node A receives the network map

The coordination server responds with a MapResponse, a structured message containing the list of all other nodes in the tailnet: their names, Tailscale IPs (100.x.y.z addresses from the Carrier Grade NAT range 100.64.0.0/10), WireGuard public keys, current endpoints, tags, and applicable ACL rules.

LocalBackend ingests this network map and hands it to the WireGuard engine, which configures WireGuard peers for every node Node A is allowed to reach. From this point, Node A's WireGuard interface has Node B's public key installed as an allowed peer.

Control plane: map distribution and local WireGuard configuration.

Phase 2, Control Plane: Node B does the same.

Node B goes through an identical process (steps 1, 4). After it completes, the coordination server sends an updated MapResponse to Node A (because the tailnet changed, a new node appeared), and Node A's WireGuard engine adds or updates Node B's peer entry.

The coordination server also sends Node B a MapResponse that includes Node A's public key and endpoints.

At this point, both nodes hold each other's public keys and endpoint hints. The coordination server has done its job for this connection. It steps aside.

Control plane: incremental map update pushed to all affected nodes.

Phase 3, Data Plane: The WireGuard handshake.

Step 5: WireGuard initiates a session directly

When Node A first sends traffic to Node B's Tailscale IP, the WireGuard engine performs a two message handshake (Initiator becomes Responder, Responder becomes Initiator) using the Noise IK handshake pattern with the Curve25519 key pairs. This handshake:
Authenticates both endpoints (each proves it holds the private key matching the public key the other has on file)
Establishes a shared session key (ephemeral, forward secret) via ECDH
Never involves the coordination server

After the handshake, both nodes have a symmetric session key. All subsequent packets are encrypted with ChaCha20 Poly1305 (or AES 256 GCM on hardware with AES acceleration, though Tailscale defaults to ChaCha20). The coordination server cannot derive this session key even if it wanted to, it has neither node's private key and was not present for the Noise handshake.

Data plane: the coordination server is not involved, does not know the session key, cannot decrypt traffic.

Step 6: magicsock finds the best path

While WireGuard handles the cryptographic session, magicsock handles path discovery. It tries:
Direct UDP to the endpoint addresses Node B reported to the coordination server
Port mapped address obtained via UPnP or NAT PMP from the local router
DERP relay (Designated Encrypted Relay for Packets), Tailscale's globally distributed relay servers, as a fallback when direct paths fail

Even when traffic flows through a DERP relay, it is still WireGuard encrypted end to end. The DERP server sees opaque encrypted bytes and forwards them without being able to decrypt them. DERP is a data plane path, not a control plane path.

Data plane: path selection, transparent to the application.

Step 7: Traffic flows

From this point, your SSH session, HTTP request, or database query flows as WireGuard UDP packets, encrypted with the session key, over whatever path magicsock found. The coordination server sees none of this. It continues to receive keepalive pings from the controlclient connection and to push incremental map updates when things change (a device goes offline, ACLs are updated, a new device joins).

Control plane registration hands out keys; the data plane WireGuard handshake never touches the coordination server.

The long lived control channel.

After initial registration, controlclient maintains a persistent long polling HTTPS connection to the coordination server. This is how Tailscale pushes changes without polling:
New device joins the tailnet becomes your node gets an updated MapResponse within seconds
Admin changes an ACL rule becomes policy update arrives on the same channel
A node's IP address changes (it moved to a different network) becomes updated endpoints arrive and magicsock switches paths

The control channel is always on, low bandwidth, and carries only metadata. The data plane is separate and only active when you have traffic to send.

What the coordination server knows and doesn't know.

It knows:
Every node's WireGuard public key and Tailscale assigned IP
Current network endpoints (IPs and ports) for each node
Tailnet membership, tags, user to device associations
ACL policy (you write it in the admin console; it stores and distributes it)
Approximate connectivity state (whether nodes are online)

It does not know:
Any node's WireGuard private key (generated locally, never transmitted)
WireGuard session keys (derived by the two peers during the Noise handshake)
The contents of any packet flowing between nodes
Which specific services nodes are accessing, or what data they are exchanging

If an attacker compromised the coordination server.

This is the most important threat model question for this architecture. The answer has a hard ceiling defined by the cryptographic separation.

What the attacker COULD do:
Add a rogue node to your tailnet. The coordination server controls tailnet membership. A compromised server could inject a node with a crafted public key into your network map, making all your nodes add that rogue node as a WireGuard peer. If your ACL policy allows that rogue node to reach services, it could connect to them. This is the most serious risk.
Distribute stale or incorrect endpoint information, causing nodes to believe a peer is unreachable or routing traffic to the wrong endpoint address.
Modify or suppress ACL policy, either removing restrictions (opening access that should be closed) or adding restrictions (a denial of service for legitimate access).
See your network topology: which devices exist, what their names and IPs are, their SSO identity associations.
Redirect traffic through a DERP relay under attacker control. Because DERP is a data plane path, and WireGuard encryption is end to end, the attacker controlled relay would still see only encrypted bytes, but they could observe traffic patterns and timing.

What the attacker COULD NOT do:
Decrypt any existing or future WireGuard sessions. Session keys are derived from private keys that never left the nodes. The coordination server has no way to obtain them.
Impersonate an existing legitimate node to a node that has already verified that node's public key, because impersonation requires holding the private key.
Read traffic flowing between nodes, even traffic flowing through DERP relays (which see only ciphertext).
Retroactively decrypt past sessions, WireGuard uses ephemeral session keys, so forward secrecy means past sessions are safe even if future keys are compromised.

The practical conclusion: A compromised coordination server is a serious event, it can undermine access control, inject unauthorized nodes, and disrupt operations. But it cannot break the confidentiality of your traffic. The cryptographic floor holds. This is why Tailscale describes its model as "the control server never sees your traffic", that claim is not a policy statement, it is a cryptographic fact.

Tailnet Lock as a mitigation: Tailscale's Tailnet Lock feature (covered in L10) addresses the rogue node injection risk by requiring that new node keys be co signed by designated signing nodes within your tailnet before other nodes will accept them. With Tailnet Lock enabled, even a compromised coordination server cannot unilaterally inject a rogue node, it would need to forge signatures from your trusted signers.

Headscale: swapping out the control plane.

Because the control plane and data plane are architecturally separate, you can replace the control plane without changing anything about how WireGuard traffic flows between devices.

Headscale is an open source reimplementation of Tailscale's coordination server protocol. You run it yourself (a single Go binary, typically on a VPS or home server). The official Tailscale clients on all platforms, Linux, macOS, Windows, iOS, Android, connect to your Headscale instance instead of login.tailscale.com by pointing to your server's URL.

The data plane is completely unchanged. WireGuard peer to peer tunnels form just as they would with Tailscale's hosted service. magicsock, DERP (you can run your own DERP servers), and all path discovery logic continues to work identically.

What you gain: full control over your tailnet's coordination infrastructure, no dependence on Tailscale's cloud, and potentially stronger privacy properties for your network topology metadata.

What you trade away: Headscale does not implement every Tailscale feature. Tailscale Funnel (public internet exposure), some newer enterprise features, and integrations that depend on Tailscale's identity backend are not available. MagicDNS, ACLs, exit nodes, and subnet routing all work.

The existence of Headscale is itself a proof of concept for the architectural separation: anyone who understands the coordination protocol can implement the control plane. The data plane is defined by WireGuard and does not care who ran the coordination.

The workflow (copy this).

Walk through this on your actual tailnet, with two devices already enrolled.

1. Observe the control channel in action

On a Linux node, watch the control client logs:

On macOS, you can use:

In another terminal, make a change on the admin console, rename a device, or toggle a tag. Watch the log line appear within seconds showing the updated MapResponse arriving. That stream is your control plane, live.

2. Identify the data path for a connection

On Node A, check the status of a connection to Node B:

shows you the latency and whether the path is direct or via relay:

Note that the control plane IP is never mentioned here. You are seeing the data plane path.

3. Trace what the coordination server actually sent

On a Linux node:

This prints the current network map your node received from the coordination server. You can see every peer's name, Tailscale IP, WireGuard public key (in base64), allowed IPs, and endpoint addresses. Everything visible here is control plane data. None of it is the session key that encrypts your traffic.

4. Confirm the key separation

Open the network map output and find a peer's field, that is their WireGuard public key. Now try to find a session key in the output. You will not. Session keys are ephemeral, held only in kernel WireGuard state, and not exposed through any Tailscale debug command, because they are not control plane data.

5. Label each step on paper

Draw a timeline for a single SSH connection from Node A to Node B:

Whenever you are unsure which plane a step belongs to, ask: Is the coordination server involved? Is this metadata/policy, or is this actual application traffic?

Produce the artifact.

Fill in this template based on your own tailnet. Use and to gather real values.

Pitfalls.

Pitfall 1: Assuming "centrally managed" means "can read your traffic"

Many people hear "there's a cloud server managing your VPN" and assume it can see what flows through. With Tailscale (and WireGuard), the control channel and the traffic channel are cryptographically separate. The coordination server distributes public keys, instruments of encryption, not decryption. It never possesses the private keys needed to decrypt traffic.

Fix: Internalize the public/private key distinction. The coordination server is a keyring for public keys only. Private keys stay on devices.

Pitfall 2: Treating the control plane as always on for traffic

controlclient is always connected to the coordination server for map updates, but your application traffic does not route through it. Even if the coordination server goes offline after your nodes have their network maps, existing WireGuard sessions continue to function. New nodes cannot join, and map updates stop, but current peer to peer connections are unaffected.

Fix: When thinking about availability, separate the two questions: "Can existing connections keep working?" (yes, data plane is independent) and "Can new devices join or policy changes propagate?" (no, needs control plane).

Pitfall 3: Believing DERP relay = control plane exposure

DERP relays are run by Tailscale (or yourself), and traffic passes through them when direct paths fail. Some people assume this means Tailscale can see the traffic. It cannot. DERP relays handle encrypted WireGuard packets, they forward ciphertext, not plaintext. The session keys are never known to DERP servers.

Fix: DERP is a data plane transport fallback, not a control plane component. Encrypted is encrypted, regardless of which physical path the ciphertext takes.

Pitfall 4: Thinking Headscale gives you a different data plane

When you switch to Headscale, the WireGuard tunnels between your nodes are bit for bit identical to Tailscale coordinated tunnels. You replaced the mailroom, not the envelopes. The cryptographic properties are unchanged.

Fix: Keep the planes separate in your mental model. Control plane = what you replaced. Data plane = unchanged WireGuard.

Pitfall 5: Conflating node key with WireGuard session key

The coordination server knows your node's WireGuard public key (stable, used to establish sessions with peers). It does not know your WireGuard session key (ephemeral, generated fresh for each handshake, used for the actual symmetric encryption of your traffic). These are different keys serving different purposes.

Fix: There are three distinct key concepts here: (a) the long lived WireGuard private/public keypair, public half shared via coordination server; (b) the ephemeral session key, derived by peers during the Noise handshake, never leaves the handshaking nodes; (c) auth keys, one time tokens for enrolling devices, unrelated to encryption.

Pitfall 6: Underestimating the blast radius of a compromised coordination server

The other common mistake runs in the opposite direction: "it's end to end encrypted, so a compromised coordination server is harmless." This is wrong. A compromised coordination server can inject nodes, modify ACLs, and disrupt your network topology. It just cannot break traffic confidentiality.

Fix: State the impact precisely. Confidentiality: unaffected. Integrity of access control: at risk. Integrity of network topology: at risk. This is why Tailnet Lock exists.

Terms used.

Control plane, The management layer of a network: the systems responsible for distributing configuration, routing information, and policy so that the data plane knows what to do. In Tailscale, the coordination server and controlclient are the control plane.

Data plane, The forwarding layer of a network: the path actual traffic takes between endpoints. In Tailscale, the WireGuard engine and magicsock are the data plane.

tailscaled, The Tailscale daemon running on every node. It contains both control plane logic (via controlclient) and data plane logic (via the WireGuard engine and magicsock).

LocalBackend, The central orchestrator inside tailscaled that bridges the control client and the WireGuard engine. Receives network maps and translates them into WireGuard peer configuration.

controlclient, The module inside tailscaled that maintains the persistent HTTPS/Noise connection to the coordination server and receives MapResponse updates.

Coordination server, Tailscale's hosted control plane service (login.tailscale.com). Stores public keys, tailnet membership, and policy; distributes network maps. Never in the path of data plane traffic.

Network map (MapResponse), The structured message the coordination server sends to each node listing all peers, their public keys, Tailscale IPs, current endpoints, and applicable policy. This is control plane data.

WireGuard engine, The component inside tailscaled (wrapping the wgengine package) that manages the WireGuard interface and cryptographic sessions with peers.

Noise IK, The Noise Protocol Framework handshake pattern used by Tailscale's control channel. "IK" means the initiator knows the responder's static public key before the handshake begins. Uses X25519 for key exchange.

Session key, The ephemeral symmetric key derived by two WireGuard peers during the Noise handshake. Used to encrypt/decrypt traffic between them. Discarded and refreshed periodically. Never known to the coordination server.

WireGuard public/private key pair, The long lived Curve25519 keypair generated locally by tailscaled on first run. The public key is published to the coordination server. The private key never leaves the device.

magicsock, Tailscale's UDP transport layer beneath WireGuard. Discovers and maintains the best real world path to each peer (direct UDP, port mapped, or DERP relay). Part of the data plane.

DERP (Designated Encrypted Relay for Packets), Tailscale's globally distributed relay servers. Forward encrypted WireGuard packets when direct paths are unavailable. Part of the data plane; cannot decrypt traffic.

Headscale, An open source reimplementation of Tailscale's coordination server protocol. Allows you to self host the control plane while using the official Tailscale clients for the data plane.

Tailnet Lock, A Tailscale feature requiring that new node keys be signed by designated nodes within the tailnet before peers accept them. Mitigates the rogue node injection risk that exists if the coordination server is compromised.

tailcfg.MapResponse, The Go struct type (in Tailscale's codebase) representing the network map message sent by the coordination server. Contains peer lists, endpoints, ACL policy, and DNS configuration.

Forward secrecy, The property that compromising a long term key does not compromise past session keys. WireGuard achieves this via ephemeral ECDH during the Noise handshake.

Going deeper.

Recommended next:
Read Tailscale's blog post "How Tailscale Works", the original authoritative explanation, with diagrams, written by the founders.
Read the official "Control and data planes" doc, the current reference page, kept up to date as the product evolves.
Skim the DeepWiki page on "Control Plane Communication"  if you want to go one level deeper into how controlclient, LocalBackend, and MapResponse interact in the actual source code.
Look at the Headscale GitHub repo, reading its README and issue tracker gives you a clear picture of which coordination server features are well specified vs. proprietary.

Bridge to L04:

Every piece of the control plane flow above depends on a node having an identity, something the coordination server recognizes and associates with a user or service account. In L04 (Identity, Auth Keys, and Device Lifecycle) you will zoom in on exactly how that identity is established: the difference between interactive SSO enrollment and pre authenticated auth keys, how tagged devices get a non human identity, and what it means for a device to expire or be removed. The control plane you understand now is the mechanism; L04 is about what it means to be a trusted participant in that mechanism.


Part 8. Identity Auth Keys Device Lifecycle.

Identity, Auth Keys, and Device Lifecycle.
Who are you, and who vouches for you?: Every node on a tailnet has a cryptographic identity that traces back either to a human via SSO or to an automated credential, and the type of credential you choose determines how the device behaves for its entire lifetime.

Tier: Novice Lesson handle: Provision a headless/server node onto the tailnet using an auth key (not interactive login), choosing the right key type (ephemeral vs reusable) for the use case, and explain when you'd use a tagged identity instead of a user identity.

Intuition.

Think of a nightclub with a bouncer. Regular guests walk up, show a government issued ID (your SSO login), the bouncer checks it against the guest list (the coordination server), and hands them a wristband (a node key). The wristband is good for the night, after a while it expires and you need to come back to the door.

Now imagine the kitchen staff. They can't pause mid shift, walk to the front of the line, show ID, and get a wristband. Instead, the venue manager pre issued them a staff badge (an auth key). The badge is printed before the shift, handed to the employee, and they walk in through the side door without ever touching the main queue. Some badges are single use, the manager rips them up after the first swipe. Some badges are reusable, the same badge opens the door every shift. And some badges are tied to the role ("Kitchen Staff") rather than to a named person, so if one cook leaves and another joins, the badge and its permissions travel with the role, not with the human.

Tailscale's auth key system is exactly this: a way to get a node credentialed onto the tailnet without requiring a human being to open a browser. The "role badge" model is what Tailscale calls a tag.

What's actually happening.

The identity hierarchy.

Tailscale itself does not issue or store user identities. It delegates that entirely to an external identity provider (IdP). When you sign up for a tailnet, you choose one of Tailscale's supported SSO providers, Google, Microsoft/Entra ID, Okta, GitHub, OneLogin, or any custom OpenID Connect (OIDC) compliant provider. Every human user on the tailnet authenticates through that IdP, which means:
Your MFA policy is whatever your IdP enforces.
Your user lifecycle (offboarding, suspensions) is handled in the IdP, not in Tailscale. Remove someone from Google Workspace and their Tailscale access lapses at next re auth.
Tailscale never sees your password. The coordination server only receives a token that proves "this user authenticated successfully against the IdP."

When a user logs into Tailscale on a device, the flow is:
The Tailscale client opens a browser to the coordination server.
The coordination server redirects to the IdP.
The IdP authenticates the user (password, MFA, whatever your policy says) and returns an OIDC token.
The coordination server verifies the token, records the user's identity, and registers the device's WireGuard public key under that user's account.
The device receives its tailnet IP and peer list.

The result is what Tailscale calls a node identity: the device's WireGuard keypair is cryptographically bound to the user's IdP identity. The node knows who it belongs to.

Node keys and key expiry.

Every node has a node key, the WireGuard keypair generated locally on that device. The coordination server stores the public half and distributes it to peers, so they can encrypt traffic to this node.

Node keys expire. For user owned devices, Tailscale defaults to a 180 day expiry. When a node key expires, the device falls off the tailnet and the user must re authenticate (open a browser, go through SSO again) to renew it. This is intentional: it forces periodic re validation that the human still has valid IdP credentials and hasn't been offboarded. Think of it as the wristband that expires at midnight.

You can disable key expiry on a per device basis, but for user devices Tailscale deliberately leaves it on to keep the human re auth loop intact.

Where auth keys fit.

Auth keys are a pre shared credential that lets a device authenticate to the tailnet without a browser based SSO flow. You generate an auth key in the admin console (or via the API), then pass it to the Tailscale client on the new device using the flag. The device presents the key to the coordination server, which validates it, registers the node, and issues the node key, all without a human clicking anything.

Auth keys have their own expiry (between 1 and 90 days; if you don't specify, they default to the maximum of 90 days). This is the key's expiry, how long it can be used to enroll new devices. It is separate from the node key's expiry, which governs how long a device stays on the tailnet once enrolled.

The three auth key types.

Tailscale offers three distinct auth key configurations. They are not mutually exclusive options on a single dial, they are different tools for different situations:

One time (single use) keys. The key is consumed the moment a device uses it. After that first use, the key is automatically revoked. Use this when you're provisioning a single, specific machine and you want to ensure the credential can't be reused if it leaks. A human sends the key to a cloud instance's user data script, the instance enrolls once, and the key is dead. If someone intercepts the key during transit but the instance already used it, the attacker gets nothing.

Reusable keys. The same key can enroll multiple devices, repeatedly, until it expires or you manually revoke it. Use this for automation pipelines where you spin up many identical nodes, a Kubernetes cluster spinning up worker pods, a Terraform module provisioning a fleet of servers. The risk is obvious: a leaked reusable key can enroll arbitrary devices onto your tailnet until someone notices and revokes it. Treat reusable keys like long lived passwords, store them in a secrets manager, not in plaintext config files.

Ephemeral keys / ephemeral nodes. This is a flag on either a one time or reusable key, not a separate key type. When you mark a key as ephemeral, the enrolled device is automatically removed from the tailnet shortly after it goes offline. The device doesn't accumulate in your machines list; it vanishes when it disconnects. This is the right model for stateless workloads: CI runners, short lived containers, Lambda style jobs. Each run enrolls, does its work, disconnects, and disappears. Your tailnet stays clean.

You can also mark a key as pre authorized, which means devices enrolled with that key skip the device approval queue entirely and join immediately. Without pre authorization, if your tailnet has device approval enabled, a new device waits in a pending state until an admin approves it.

OAuth clients: the modern automation path.

For ongoing automation, anything that programmatically creates auth keys rather than using a manually generated one, Tailscale recommends OAuth clients over static auth keys. An OAuth client is a long lived credential (it doesn't expire the way auth keys do) that has API access scoped to specific operations, including generating auth keys. The critical constraint: all auth keys created via an OAuth client must use tags. You cannot generate a user owned auth key from an OAuth client.

This matters for infrastructure as code setups. Your Terraform or Helm chart holds an OAuth client ID and secret in a secrets manager, calls the Tailscale API at provisioning time to generate a fresh auth key, and passes that key to the new node. The auth key is brand new and single use, so its exposure window is minimal.

Tags: identity without a human owner.

Here is the conceptual leap that makes the rest of access control work.

A user owned device has an identity like. Its ACL permissions derive from Alice's user identity. If Alice leaves the company, the device's permissions evaporate with her IdP account. This is correct behavior for a laptop. It is catastrophically wrong for a production database server.

Tags solve this. A tagged device has no user owner, it belongs to the tailnet itself, identified by its role. is not a person; it's a logical role that can be targeted by access control policy independently of any individual's employment status.

Under the hood, when you apply a tag to a device for the first time, Tailscale does three things:
It removes the user ownership association from that node.
It disables key expiry for that node, because there's no human to click "re authenticate" every 180 days, and tagged servers are intended to run indefinitely without human intervention.
It makes the node's ACL membership derive from the tag, not from a user.

Who can apply a tag? Only users listed as tag owners in the policy file (tagOwners in the ACL JSON). This is a deliberate choke point: tags represent escalated, long lived trust, so only designated humans can grant them.

To enroll a server with a tag from the start, you embed the tag in the auth key at creation time. The device arrives on the tailnet already tagged, already ownerless, already with key expiry disabled. You never have to manually re tag it.

Device approval.

If your tailnet has device approval enabled (an optional admin setting), no device, regardless of how it authenticated, joins the active network immediately. It sits in a "pending" state until an administrator explicitly approves it from the admin console or API. Pre authorized auth keys bypass this step.

Device approval is a defense in depth measure for regulated environments: even if an auth key leaks, the attacker's device still can't reach anything until a human approves it.

A device is in exactly one lifecycle state at a time; tagging a device removes the Expired transition entirely (key expiry disabled).

SCIM: user lifecycle at the IdP level.

For enterprises, Tailscale supports SCIM (System for Cross domain Identity Management) with select identity providers (at the time of writing, Microsoft Entra ID and Okta, check the current docs for the exact list). SCIM keeps the tailnet's user and group list synchronized with the IdP automatically:
When you deprovision a user in Okta, SCIM propagates that removal to Tailscale.
When you add a user to a group in Entra ID, SCIM syncs the group membership so Tailscale's policy can reference IdP groups directly.

The SCIM integration uses a dedicated SCIM API key that does not expire and is separate from auth keys. The key is configured once in the IdP's SCIM provisioning settings and then operates silently in the background. This is a feature generally available on Tailscale's enterprise plans, verify current plan availability in the docs before designing around it.

The workflow (copy this).

The following procedure provisions a headless Linux server onto the tailnet using an auth key with a tag, which is the production correct pattern for any machine that will run without a logged in user.

Prerequisites:
A tailnet with at least one other device (from L01).
Admin access to the Tailscale admin console.
A Linux server (a VM, a cloud instance, or a spare machine) where you can run commands as root. It does not need a browser.

Step 1: Define the tag in your policy file.

Before you can create a tagged auth key, the tag must exist in the ACL policy. Open the admin console, go to Access Controls, and add a tagOwners stanza. You are the owner for now:

is a built in Tailscale group that includes all tailnet administrators. Save and apply the policy. The tag now exists.

Step 2: Generate an auth key.

In the admin console, go to Settings becomes Keys (the exact navigation label may read "Auth keys" or "Trust credentials", check current docs). Click Generate auth key (or the equivalent button in the current UI).

Configure the key:
Reusable: off (you're provisioning one specific server).
Ephemeral: off (this is a long running server, not a transient job).
Pre authorized: on (skip the device approval queue for this exercise).
Tags: select.
Expiry: 1 day is sufficient; you only need to use it once.

Copy the generated key. It looks like. This is a secret, treat it accordingly.

Step 3: Install Tailscale on the headless server.

SSH into your server (or open a console session). Install Tailscale using the official install script:

This installs the Tailscale daemon but does not start it or connect it to any tailnet.

Step 4: Join the tailnet with the auth key.

No browser opens. The daemon presents the key to the coordination server, which validates it, registers the device as, and hands back the node's tailnet IP. The process completes in seconds.

Step 5: Verify.

On the server:

You should see the server's own entry plus any other nodes already on your tailnet. Note the server's tailnet IP (a address).

From another tailnet device:

Or, if MagicDNS is enabled on your tailnet (covered in L05):

Step 6: Inspect the device in the admin console.

Open the admin console and go to Machines. Find your new server. Observe:
Owner: None (it's tagged, not user owned).
Tags.
Key expiry: Disabled.

Compare this to your laptop entry, which will show your user email as owner and a key expiry date roughly 180 days out.

Variation: ephemeral node for a CI job.

To see the ephemeral pattern, generate a second auth key with Ephemeral: on and Reusable: on (so you can use it in a loop). Run:

Then bring Tailscale down:

Wait a minute or two and refresh the Machines page in the admin console. The device should have disappeared automatically. That is the ephemeral lifecycle working correctly.

Produce the artifact.

Fill in the blanks below and keep this as your reference for any new server you provision:

Filling this out forces you to consciously choose each key property rather than accepting defaults, which is the habit that prevents security mistakes at scale.

Pitfalls.

Pitfall 1: Using a reusable key when you only need one time.

The mistake: You copy a reusable key from an old runbook and paste it into your cloud instance's startup script. The key leaks via a logged environment variable. An attacker uses it to enroll their own device onto your tailnet.

The fix: Default to one time keys for every specific machine. Only reach for reusable keys when you genuinely need to enroll many identical nodes from a single key. And when you do, store the key in a secrets manager (AWS Secrets Manager, HashiCorp Vault, etc.), not in version controlled config.

Pitfall 2: Forgetting to define the tag in tagOwners before creating the auth key.

The mistake: You try to create an auth key with but Tailscale rejects it or the tag doesn't appear in the dropdown. You add the tag after the fact, but the key was created without it.

The fix: Always edit the ACL policy first to add the tag and its owners, save it, and only then generate the auth key. The tag must exist in the policy before it can be attached to a key.

Pitfall 3: Expecting key expiry to protect you if a tagged node is compromised.

The mistake: You assume tagged servers with key expiry disabled will re authenticate periodically and refresh their credentials, giving you natural rotation.

The fix: Tagged nodes do not re authenticate automatically. If a tagged node is compromised, you must manually expire or remove it from the admin console. This is why combining tagged nodes with ACL least privilege (covered in L06) is important: a compromised node should only be able to reach services it needs, limiting blast radius.

Pitfall 4: Confusing auth key expiry with node key expiry.

The mistake: You see your auth key expire after 90 days and panic that your server has lost access to the tailnet.

The fix: The auth key's expiry only controls how long you can use the key to enroll new devices. Once a device is enrolled, the auth key is irrelevant, the device's own node key governs its continued access. For tagged devices, that node key never expires (unless you manually enable expiry). The server stays connected indefinitely after enrollment regardless of what happens to the auth key.

Pitfall 5: Storing the auth key in plaintext in a Dockerfile or source repo.

The mistake: in a public Dockerfile. The key is now in your git history, your Docker image layers, and any CI artifact that includes the image.

The fix: Pass the auth key as a runtime secret, not a build time value. In Docker Compose, use. In Kubernetes, use a Secret object and mount it as an environment variable at pod start. In GitHub Actions, use a repository secret and access it via. Never let the key touch a build artifact.

Pitfall 6: Not enabling device approval and then forgetting about it.

The mistake: You turn on device approval for security, generate a pre authorized key for your automation, but later generate a plain (non pre authorized) key for a quick test. The test device sits in the pending queue for a week and you wonder why it can't reach anything.

The fix: When device approval is enabled, be explicit about pre authorization on every key you generate. The admin console shows the pending device queue, check it if a new device isn't showing up in on other nodes.

Terms used.

Identity provider (IdP): An external service (Google, Okta, Entra ID, GitHub, or a custom OIDC provider) that authenticates users and issues OIDC tokens. Tailscale delegates all user authentication to the IdP.

OIDC (OpenID Connect): An identity layer built on OAuth 2.0. Tailscale uses it to receive a signed, verifiable token from the IdP confirming a user's identity.

Node identity: The binding of a device's WireGuard public key to either a user identity (for human owned devices) or a tag (for server devices) in the coordination server's records.

Node key: The WireGuard keypair generated on a device. The public half is registered with the coordination server and distributed to peers. The private half never leaves the device.

Key expiry (node key expiry): The automatic invalidation of a device's node key after a set period. Defaults to 180 days for user owned devices; disabled by default for tagged devices. When expired, the device must re authenticate to rejoin the tailnet.

Auth key: A pre shared secret, generated in the admin console or via the API, used to enroll a device onto the tailnet without interactive browser based SSO.

Auth key expiry: How long an auth key can be used to enroll new devices. Range: 1, 90 days (check current docs). Distinct from node key expiry.

One time auth key: An auth key that is automatically revoked after a single device uses it.

Reusable auth key: An auth key that can enroll multiple devices until it expires or is manually revoked.

Ephemeral node: A device enrolled with an ephemeral flag that is automatically removed from the tailnet shortly after it goes offline.

Pre authorized key: An auth key whose enrolled devices bypass the device approval queue and join the tailnet immediately.

Tag: A named role label applied to a device (e.g., ). A tagged device has no user owner; its access policies are determined by the tag, and its node key expiry is disabled by default.

tagOwners: A stanza in the Tailscale ACL policy file that specifies which users or groups are authorized to apply a given tag to a device.

OAuth client: A long lived API credential used to programmatically access the Tailscale API, including generating auth keys. All auth keys generated via OAuth clients must use tags.

Device approval: An optional tailnet setting that holds newly enrolling devices in a pending state until an administrator explicitly approves them.

SCIM (System for Cross domain Identity Management): A protocol that synchronizes user and group data from an IdP (Okta, Entra ID) into Tailscale automatically. Check current Tailscale docs for the exact list of supported providers and plan requirements.

Going deeper.

You now understand the full device lifecycle: how a node gets an identity, what kind of credential it uses to enroll, and why the user/tag distinction matters for long term access management.

The natural next question is: once nodes are on the tailnet, how do they find each other by name rather than raw IP? That is MagicDNS, covered in L05. MagicDNS takes the device identities you've been setting up, including the hostnames of your tagged servers, and makes them addressable by name across the tailnet, with optional split DNS so the tailnet can resolve your internal domains too.

Before you move on, make sure you can answer these without looking:
Why does Tailscale disable key expiry on tagged devices by default?
What is the difference between an auth key expiring and a node key expiring?
Why should an OAuth client be preferred over a manually generated reusable auth key for CI automation?
What prevents an arbitrary user from applying to their laptop?


Part 9. Magicdns Names And Discovery.

MagicDNS: Names Instead of Numbers.
Human names, zero configuration: MagicDNS gives every node in your tailnet a stable DNS name automatically, so you never have to memorize a 100.x address again.

Tier: Intermediate Lesson handle: Enable MagicDNS, reach a service on another node by name (e.g. ) instead of its 100.x address, then configure a split DNS rule so a specific internal domain resolves through a chosen nameserver.

Intuition.

Picture a city where every building has a street address, but the only way anyone gives directions is by reciting the GPS coordinates. "Meet me at 40.712776, 74.005974." You can get there. It works. But it is exhausting, and the moment the building moves to a new block, every card you ever handed out is wrong.

MagicDNS is the city naming the streets.

The moment you enable it, Tailscale's coordination server assigns a DNS name to every device that joins your tailnet. Your Raspberry Pi becomes. Your laptop becomes. You can also reach them by short name, just raspberrypi, when your device's search domain is set to the tailnet domain. The 100.x address still exists underneath and never changes, but now it is an implementation detail, not something you interact with.

The analogy extends one level further: split DNS is like having a private phone book for internal extensions that only employees can look up. You configure Tailscale to say, "any query for should go to our internal DNS server, not to the public internet." Everyone inside the tailnet gets the private answer; people outside the tailnet cannot even reach the DNS server. The tailnet is the trust boundary.

What's actually happening.

The 100.100.100.100 magic resolver.

When you enable MagicDNS, Tailscale installs a virtual DNS resolver on every node at the address. This address is within the Tailscale CGNAT range (100.64.0.0/10) and is reachable on every node that runs the Tailscale client. Tailscale configures the operating system's DNS settings to point at this resolver for tailnet specific queries.

The resolver at is implemented entirely inside the Tailscale daemon (tailscaled). When a query arrives, the daemon checks whether it is for a name it knows about:
If it is a tailnet device name (e.g. ), the daemon answers from its in memory map of peers, the same map it already maintains for routing. No round trip to any external server.
If it is for a split DNS domain you have configured, the daemon forwards the query to the nameserver you specified for that domain.
For everything else, the daemon forwards to whatever global nameservers you have configured (or, if none, to the node's pre existing system resolvers).

This is why MagicDNS has essentially zero latency for peer lookups: the answer lives in the local daemon process, not on any remote server.

The tailnet domain.

Every tailnet is assigned a permanent name in the form, where is a short identifier Tailscale derives from your account (for personal accounts, it is often derived from your email handle; for organizations, it follows the organization name). The full domain is shown on the DNS page of the Tailscale admin console.

A device named myserver in a tailnet called would have the FQDN. You can also address it as just myserver from any other tailnet device if that device has the search domain configured, which MagicDNS sets automatically.

Device names come from the hostname the OS reports at enrollment time. If two devices share the same hostname, Tailscale disambiguates them by appending a numeric suffix (myserver, ). You can rename a device in the admin console to something more readable without affecting its Tailscale IP.

Search domains and short name resolution.

When MagicDNS is active, Tailscale appends your tailnet domain (e.g. ) to the OS search domain list. That means when you type, your OS tries before giving up. Because the daemon knows that FQDN, it resolves it locally and returns the node's 100.x address. You never had to type the full name.

Search domains are automatically pushed to all nodes by the coordination server. There is no per machine configuration required.

Split DNS: per domain nameserver routing.

Split DNS is the ability to say "queries for this domain go to this nameserver; everything else goes somewhere else." Tailscale implements it via restricted nameservers in the admin console.

When you add a custom nameserver and check Restrict to domain, you are telling every node's local resolver: "when you see a query matching this suffix, forward it to this IP, not to the global resolvers." The internal DNS server you point to can be a Pi hole, a Bind/Unbound instance, an Active Directory domain controller, or anything else that can answer DNS queries. As long as that server is reachable via the tailnet (either because it runs Tailscale itself, or because it is behind a subnet router, see L07), the resolver can forward to it.

Crucially, split DNS does not affect queries that do not match the configured suffix. A query for google.com still goes to whatever global resolver is configured. Only goes to the internal server.

Global nameservers and "Override local DNS".

If you add a nameserver without restricting it to a domain, it becomes a global nameserver, it answers all queries that the local daemon does not handle itself. You can set this to a public resolver like, to a private resolver inside your tailnet, or to a filtering DNS service like NextDNS or Control D.

The Override local DNS toggle takes this one step further: it tells every node to use only Tailscale's configured resolvers and completely ignore whatever DNS the OS or DHCP has set. This is powerful (you get uniform DNS policy across all nodes) but it is also the toggle most likely to surprise you. If your configured global nameserver is unreachable, every DNS query on the machine will fail. Enable it deliberately.

Exit nodes change the DNS picture.

When a node activates an exit node, all its traffic, including DNS, is tunneled through the exit node before reaching the internet. If you have configured a global nameserver that is reachable only inside the tailnet, activating an exit node may break resolution of public names depending on how the exit node handles forwarding.

Tailscale's DNS settings include an option to mark a nameserver as "Restrict to search domain" or to use it only when an exit node is active. Understanding this interaction is important in deployments where exit nodes are used: the rule is that the local daemon at still handles tailnet names locally regardless of exit node status, but global queries follow the exit node's routing table once an exit node is in use.

HTTPS certificates and the public ledger trade off.

Because is a real public domain, Tailscale can issue real TLS certificates for your devices. When you enable HTTPS in the admin console (under the DNS page), Tailscale provisions certificates via Let's Encrypt using its own ACME automation. Running on a node fetches the certificate and private key for that node.

The trade off: Let's Encrypt requires a public DNS entry to issue a certificate, which means your device's FQDN  and tailnet name appear in Certificate Transparency logs, a publicly searchable ledger. This does not expose your Tailscale IPs or traffic, but it does expose the naming scheme. For most homelab and small team deployments this is acceptable; for deployments where even the names of machines must be secret, you would need to avoid this feature or use a private CA instead.

Certificates issued this way have a 90 day lifetime and require renewal. The command handles renewal when run again; you can automate it with a cron job or systemd timer.

The workflow (copy this).

The following procedure assumes you have at least two nodes already enrolled in a tailnet (completed in L01) and that you have admin access to the Tailscale admin console.

1. Enable MagicDNS

Log into the Tailscale admin console at. Navigate to DNS. Under the MagicDNS section, click Enable MagicDNS. The toggle turns green. That's it, all enrolled nodes receive updated DNS configuration within seconds via the coordination channel.

2. Find your tailnet domain

On the same DNS page, look for the Tailnet name or Tailnet domain field. It will read something like. Write this down; you will use it in later steps.

3. Verify name resolution from a node

On any enrolled node, run:

If the ping resolves and succeeds (ICMP must be allowed by ACLs, see L06 for policy details), MagicDNS is working. If name resolution fails but the 100.x address works, see Pitfalls below.

4. Reach a service by name

Start a simple HTTP server on one node (or use any service already running there):

On a different node, access it by name:

You have now used a human name instead of a 100.x address.

5. Add a split DNS rule for an internal domain

This step assumes you have an internal DNS server (for example, a Pi hole at on the tailnet, or an internal resolver at reachable via subnet router).

In the admin console, go to DNS Nameservers Add nameserver Custom.
Nameserver IP: the IP of your internal resolver (e.g. )
Check Restrict to domain
Domain: corp.example.com (or whatever internal domain your resolver handles)

Click Save.

6. Verify split DNS

On any enrolled node:

The app.corp.example.com query should return the private IP your internal DNS server knows about. The google.com query should resolve normally through whatever global resolver is active.

7. (Optional) Enable HTTPS certificates

On the DNS page of the admin console, under HTTPS Certificates, click Enable HTTPS. Acknowledge the Certificate Transparency disclosure.

On a node you want to serve HTTPS from:

This writes a certificate file and a key file to the current directory (or to depending on your platform). Point your web server at those files.

Produce the artifact.

Below is the DNS configuration reference you should fill in for your own tailnet and keep alongside your policy file. Treat this as a living document.

Fill in your tailnet name, your real nameserver IPs, and the domains you need to route internally. Add a row to split dns rules for each internal domain.

Pitfalls.

Pitfall 1: MagicDNS is enabled but short names do not resolve

Symptom: returns, but works.

Cause: The node's DNS configuration was not updated. This can happen immediately after enabling MagicDNS if the daemon has not yet received the push, or on Linux if or resolvconf is managing DNS independently of Tailscale.

Fix: Run and check that MagicDNS is listed as active. On Linux, check, it should point at. If it does not, ensure tailscaled has permission to modify DNS (it needs to be run with the appropriate capabilities, usually granted at install time). Restart tailscaled if needed.

Pitfall 2: "Override local DNS" breaks all internet access

Symptom: After enabling Override local DNS, no public domains resolve.

Cause: You have Override local DNS enabled but either (a) no global nameserver configured, or (b) the configured nameserver is a private IP that is not reachable.

Fix: Always configure at least one reachable global nameserver before enabling Override local DNS. A public resolver like or is a safe fallback. If you want to use a private resolver as the global nameserver, make sure it is reachable via the tailnet (i.e. it runs Tailscale or is behind a subnet router).

Pitfall 3: Split DNS rule created but internal domain still resolves publicly (or not at all)

Symptom: returns the wrong answer, or NXDOMAIN.

Cause A: The internal nameserver is not reachable from the querying node. If the nameserver IP is a LAN address (e.g. ) and the querying node is not on that LAN, the query will time out. Tailscale's resolver does not automatically route traffic to the nameserver, you need the nameserver to be reachable.

Fix A: Either run Tailscale on the nameserver itself (giving it a 100.x address you can use as the split DNS IP), or use a subnet router to bridge the LAN containing the nameserver (L07 covers this).

Cause B: The domain in the split DNS rule does not match exactly. corp.example.com as a restricted domain will match app.corp.example.com and db.corp.example.com, but it will not match example.com or examplecorp.com. The match is suffix based.

Fix B: Double check the domain string in the admin console. Trailing dots are not required and may cause mismatches on some platforms.

Pitfall 4: Device name conflicts after renaming a host

Symptom: After you rename a server's OS hostname, it appears in the tailnet under the old name, or with a 1 suffix.

Cause: Tailscale assigns the DNS name at enrollment and does not automatically track hostname changes. The old name persists.

Fix: Rename the device in the Tailscale admin console (Machines page three dot menu Edit machine name). Alternatively, remove and re enroll the device.

Pitfall 5: HTTPS certificate command fails with a permissions error

Symptom: returns a permissions error.

Cause: The command requires that HTTPS certificates are enabled in the admin console and that the invoking user has permission to write the certificate files to the target path.

Fix: Enable HTTPS in the admin console first. Run the command as root or with sudo if writing to system paths. On some platforms you may need to specify an output directory.

Pitfall 6: DNS breaks when an exit node is active

Symptom: After selecting an exit node, internal domain names stop resolving, or all DNS stops working.

Cause: When an exit node is active, all traffic (including DNS forwarded from to a non tailnet nameserver) is routed through the exit node. If your global nameserver is a LAN IP, it is no longer reachable via the exit node's routing table.

Fix: Use a nameserver that is reachable from the exit node's perspective, either a public IP like, or a nameserver that is a Tailscale peer (100.x address), which remains directly reachable regardless of exit node routing. For split DNS rules, point to nameservers with Tailscale IPs wherever possible.

Terms used.

MagicDNS
Tailscale's feature that automatically assigns a DNS name to every enrolled device and installs a local resolver  to answer those names without external DNS infrastructure.

Tailnet domain
The domain suffix assigned to your tailnet, of the form. Every device's FQDN is.

FQDN (Fully Qualified Domain Name)
A complete DNS name including all labels down to the root: (the trailing dot is implicit). In contrast, myserver is a short name that relies on a search domain to expand.

100.100.100.100
The virtual DNS resolver address Tailscale installs on every node when MagicDNS is enabled. All DNS queries from the node are directed here first; the daemon answers tailnet names locally and forwards everything else.

Search domain
A domain suffix appended to unqualified names before resolution is attempted. MagicDNS automatically sets the tailnet domain as a search domain on all nodes, enabling short name resolution.

Split DNS
DNS configuration where different domains are resolved by different nameservers. In Tailscale, implemented via "restricted nameservers", nameservers that only respond to a specified domain suffix.

Global nameserver
An unrestricted nameserver configured in the Tailscale admin console. It handles all DNS queries not answered locally (tailnet names) or by a matching split DNS rule.

Override local DNS
A Tailscale admin console toggle that forces all nodes to ignore their OS/DHCP assigned DNS servers and use only the nameservers configured in Tailscale. Enables uniform DNS policy; creates a dependency on Tailscale's configured resolvers.

Restricted nameserver
A nameserver configured in Tailscale that only handles queries matching a specified domain suffix. The mechanism behind split DNS.

Certificate Transparency (CT) log
A public, append only ledger of TLS certificates issued by certificate authorities. When Tailscale issues HTTPS certificates for your ts.net device names, those names are published in CT logs and become publicly searchable (though the devices themselves remain Tailscale access restricted).

The CLI command that fetches and renews a TLS certificate (from Let's Encrypt via Tailscale's ACME automation) for a specific device FQDN. Requires HTTPS certificates to be enabled in the admin console.

Going deeper.

The exit node and DNS interaction is covered in detail in L07 (Subnet Routers and Exit Nodes). Once you have a subnet router bridging your LAN, you can place internal DNS servers (Pi hole, Unbound, Active Directory DNS) behind that router and use their LAN IPs directly in split DNS rules.

ACL policy controls who can reach what by name. The name resolves, but if no ACL grant allows the connection, the TCP handshake will be refused. L06 (Policy as Code: ACLs, Tags, and Grants) shows you how to write least privilege rules that complement MagicDNS rather than silently blocking connections you expect to work.

HTTPS and Serve/Funnel are the application layer on top of names and certificates. L09 covers (publish a service privately within the tailnet, with automatic TLS from the cert infrastructure you just enabled) and (expose it to the public internet with Tailscale managing the TLS termination). The MagicDNS setup you completed here is a direct prerequisite for both.

For deeper reading on the DNS internals, how interacts with, mDNSResponder, and resolvconf across platforms, the Tailscale blog post "Private DNS with MagicDNS" and the reference page "DNS in Tailscale" in the official docs are the authoritative sources. Platform specific quirks (especially Linux resolver management) are documented in the GitHub issue tracker and change between Tailscale daemon versions, so check the current docs when troubleshooting a specific OS.
Bridge to L06: You can now reach myserver by name from anywhere in the tailnet. But can everyone in the tailnet reach it? By default, the answer is yes, Tailscale's default policy allows all traffic between nodes. L06 teaches you to replace that open default with explicit, version controlled ACL grants so that only the right identities can connect to the right services.


Part 10. Acls Tags Grants Policy As Code.

Policy as Code: ACLs, Tags, and Grants.
Access control you can diff: The tailnet policy file is a single HuJSON document that encodes every access decision your network makes, version it, review it, test it.

Tier: Intermediate Lesson handle: Write a policy file that defines and, allows the web tier to reach the db tier on a single port and nothing else, expresses it using grants, and includes an ACL test that proves a disallowed path is denied.

Intuition.

Imagine your tailnet is a building. Every device is a person with a badge. Without any access rules, Tailscale's default posture is deny everything, every door is locked, nobody can go anywhere, no matter how trusted their badge looks. To open a door, you write a policy rule that says "badge type A can pass through door X."

The old way (legacy ACLs) described each door in terms of IP addresses and port numbers: "the machine at 100.64.0.5 can reach the machine at 100.64.0.12 on port 5432." That works for a handful of machines, but it doesn't scale: IP addresses change, machines come and go, and you end up with a wall of number soup nobody can audit.

The modern way, tags and grants, describes access in terms of roles, not addresses. You stamp a machine with a tag  the way you'd write a job title on a badge. Then you write a rule that says "machines with the web role can reach machines with the db role on port 5432." The specific IPs are irrelevant; the tag is the identity.

The entire policy lives in one file. You can put it in Git, require a pull request review before it changes, run automated tests that assert specific paths are allowed or denied, and have GitHub Actions push validated changes to your tailnet automatically. That's what "policy as code" means: your network's access rules get the same review discipline as your application code.

What's actually happening.

The tailnet policy file and HuJSON.

The tailnet policy file is the single source of truth for all access control in your tailnet. It's stored on Tailscale's coordination server and distributed to every node so that access decisions are enforced locally, without any round trip to a central gateway. When you update the file, the coordination plane pushes the new policy to all peers; devices re evaluate it the next time a connection is attempted.

The file uses HuJSON (Human JSON), a strict superset of JSON that allows:
Single line comments
Block comments
Trailing commas on the last item in an array or object

This matters in practice because policy files get long, and comments explaining why a rule exists are just as important as the rule itself. HuJSON preserves those comments in the visual editor and in diffs.

Deny by default.

Tailscale access control is allowlist only. If no grant (or legacy ACL) covers a source/destination/port combination, that traffic is blocked. There is no explicit "deny" rule in the policy syntax, every listed rule is an allow. Anything not listed is implicitly denied. This means a fresh tailnet with no rules is fully dark: devices can reach the coordination plane to stay enrolled, but no peer to peer traffic flows.

Tags and tagOwners.

A tag is a string starting with that you assign to a device. Tags replace the user identity on a device, a machine tagged no longer has a "personal" owner; it's a role account. This has an important security consequence: tagged devices cannot be used to exfiltrate data by logging in as a user, because tagged devices have no associated user session.

Before you can apply a tag to a device, you must declare the tag and its tagOwners in the policy file. tagOwners is an object mapping each to an array of users, groups, or autogroups that are allowed to apply that tag. An empty array means only (tailnet administrators) can assign it, a common pattern for security sensitive roles.

If a tag is used in a grant but not declared in tagOwners, the policy file will fail validation.

Groups and autogroups.

Groups are named collections of users you define manually:

Autogroups are built in collections maintained automatically by Tailscale:

You reference these anywhere you'd reference a user or group, in tagOwners, in grant src fields, everywhere.

Legacy ACLs vs. Grants: the fork in the road.

Tailscale has two syntaxes for expressing access rules, and this is frequently confusing. Here's the definitive summary:

Legacy ACLs (acls key) are the original syntax. Each rule is an object with, a src array, a dst array of strings, and an optional proto field.

Grants (grants key) are the modern, recommended syntax. The action field is gone (all grants are allows). The destination and port are separated: dst is an array of hosts/tags, and ip is an array of port/protocol specifiers. Grants also support an app field for application layer capabilities (used with Tailscale's application connectors and SSH control), a via field for route filtering, and a srcPosture field for device posture checks, features that ACLs will never get.

Tailscale's official position (as of 2025, 2026): Grants are generally available and are the recommended approach for all new tailnets and all new rules in existing tailnets. ACLs are not being removed and will continue to work indefinitely, but they are frozen, no new features will be added. Grants and ACLs can coexist in the same file during migration.

The lesson artifact uses grants exclusively.

The ip field specifier syntax.

Inside a grant's ip array, you specify network layer capabilities:

Policy tests.

The tests section of the policy file lets you write assertions that run every time the file is validated, in the admin console, in a GitOps CI pipeline, or with. If any assertion fails, Tailscale rejects the updated policy file entirely. This is the enforcement mechanism that turns "policy as code" from a slogan into a guarantee.

Each test has:
src: the identity doing the connecting (a user email, tag, or group)
accept: destination:port pairs that must be reachable from src
deny: destination:port pairs that must not be reachable from src

Tests run against the policy logic, not against live traffic. They're static analysis, not integration tests. That's intentional, they run in milliseconds and can block a bad policy from ever going live.

The workflow (copy this).

This procedure takes you from a blank tailnet policy to a working, tested, two tier access model. Steps 1, 4 happen in the Tailscale admin console (or your GitOps repo). Steps 5, 6 happen on the devices themselves.

1. Open the policy file.
In the Tailscale admin console, navigate to Access Controls. You'll see the current policy file in HuJSON. If your tailnet is brand new, it contains the permissive default ( allows everything). You're going to replace that.

2. Declare your tags in tagOwners.
Add the tagOwners block. Make the owner of both tags so only admins can stamp machines with these roles.

3. Write grants for the allowed paths.
Add the grants array. Write one grant for the web to db path (TCP 5432 only). Do not write a grant for db to web, web to web, or db to db unless you actually need those paths.

4. Add tests that assert both the allowed path and the denied path.
Write at least one deny test. The denied path test is the one that protects you from future accidents, someone adds a wildcard grant thinking it's harmless, and the test immediately tells them it breaks the intended isolation.

5. Save and validate.
The admin console runs the tests before accepting the file. If they pass, the new policy is pushed to all enrolled devices within seconds.

6. Tag your devices.
In the admin console, open each device's detail page becomes Edit tags, and apply or. Once tagged, those devices lose their personal user identity and operate under tag based policy only.

7. Verify connectivity from a tagged device.
From a machine: should connect (or at least reach the port). should be refused. If MagicDNS is enabled (L05), you can use hostnames instead of IPs.

Optional step 8: Move the file to Git.
Create a private GitHub repository. Push your policy file as policy.hujson. Add the Tailscale GitHub Actions workflow. From now on, every PR that changes the policy runs the test suite automatically, and merges to main apply the policy to your tailnet.

Produce the artifact.

Below is a complete, annotated policy file implementing the / two tier access model. Every section is explained inline. Copy this into your admin console's policy editor, then adapt it to your tailnet.

What you should see when you save this.
The admin console runs all five test blocks in sequence.
If every accept is reachable and every deny is blocked by the current policy, the file is accepted and pushed.
If any test fails, for example, if you accidentally left a wildcard ACL from the default policy, you'll see an error like:

Fix the conflict (remove the wildcard) and save again.

Pitfalls.

Pitfall 1: Forgetting to declare a tag in tagOwners

If you reference in a grant but don't declare in tagOwners, the policy file will fail validation with an error like. Tags must be declared before they can be used anywhere in the file.

Fix: Always add the tag to tagOwners before referencing it in grants or tests.

Pitfall 2: Leaving the default wildcard grant in place

New tailnets often ship with a permissive default:

If you add new grants without removing this one, your "least privilege" policy is meaningless, the wildcard overrides everything. Your deny tests will fail immediately, which is exactly what they're there for.

Fix: Remove the wildcard grant entirely when you switch to an explicit policy. If you need a migration period, remove it as the last step and confirm all happy path tests still pass.

Pitfall 3: Writing tests only for the allowed path

It's tempting to write only accept tests, "the thing that should work, works." But the value of tests is catching accidental over grants. If you have no deny tests, a future wildcard grant will slip through undetected.

Fix: For every sensitive resource (databases, internal admin UIs, secret stores), write at least one explicit deny test for a source that should not have access.

Pitfall 4: Mixing acls and grants incorrectly

ACLs and grants can coexist in the same file, but they are evaluated independently. A connection is allowed if either a matching ACL or a matching grant permits it. This means an old wildcard ACL can silently permit traffic that your grants are meant to restrict.

Fix: When migrating from ACLs to grants, remove each ACL rule as you add the equivalent grant. Don't leave both in place for the same resource. Use deny tests to prove the ACL rules are truly gone.

Pitfall 5: Tagging devices but forgetting they lose user identity

When you apply to a device, it is no longer "owned" by a user. It loses access to any grants that reference that user's email address. If a developer was using their personal laptop as a test node, they'll find their personal access to other resources is gone.

Fix: Only tag dedicated machines, servers, CI runners, always on devices. Never tag personal laptops unless you intend them to operate purely as service nodes. Use a separate untagged device for personal access.

Pitfall 6: Using dst with a port in grants (ACL style habit)

In legacy ACLs, the destination includes the port. In grants, the destination and port are separated: dst takes just, and the port goes in ip. Mixing these up produces a validation error.

Fix: In grants, dst is always just the host or tag. Port specs go in ip.

Pitfall 7: Testing with user email in src when the device is tagged

If you write a test with and Alice's device is tagged, the test runs from Alice's user identity, but tagged devices don't have a user identity. The test may not reflect real behavior.

Fix: When testing tagged device paths, use the tag as the src (e.g., ). Use email addresses in src only when testing paths for human users on untagged personal devices.

Terms used.

HuJSON
Human JSON. A superset of JSON that permits trailing commas and or comments. Used for all Tailscale tailnet policy files because human readable comments are essential for auditable access control.

Tailnet policy file
The single HuJSON document that defines all access control rules, tag declarations, groups, and test assertions for a tailnet. Stored on the coordination server and distributed to all peers.

Deny by default
Tailscale's baseline posture: if no grant or ACL explicitly permits a connection, it is silently dropped. There is no "block" or "deny" action to write, absence of an allow rule is the deny.

Tag
A string beginning with applied to a device to give it a role identity instead of (or in addition to) a personal user identity. Tags are the primary mechanism for grouping server class machines in access policies.

tagOwners
The tagOwners object in the policy file maps each tag name to the list of users, groups, or autogroups that are authorized to apply that tag to a device. A tag must be declared in tagOwners before it can be used anywhere else in the policy.

Group
A named list of user identities defined in the groups section of the policy file. Useful for giving a set of humans a shared name that appears in grants and tagOwners.

Autogroup
A built in, automatically maintained group. Common autogroups: (all tailnet users), (admins), (all tagged devices), (the public internet).

ACL (legacy)
The original Tailscale access rule syntax, using the acls key. Each rule has, src, and dst (with port embedded in the destination string). Still supported indefinitely but frozen, no new features.

Grant
The modern, recommended Tailscale access rule syntax, using the grants key. Separates destination from port (dst vs. ip), supports application layer capabilities (app), route filtering (via), and posture checks (srcPosture). Receives ongoing feature development.

ip field (in grants)
The network layer capability specifier inside a grant. An array of port/protocol strings such as, or (all). Replaces the embedded port notation in ACL dst strings.

Policy tests
Assertions in the tests section of the policy file. Each test specifies a src identity and lists accept (must reach) and deny (must not reach) destination:port pairs. Tests are run on every save or CI push; a failing test causes the entire policy update to be rejected.

GitOps for Tailscale
A workflow where the policy file is stored in a version controlled Git repository. A CI pipeline (GitHub Actions, GitLab CI, Bitbucket) runs on every pull request and applies the policy on merge. Provides audit history, peer review, and automated validation.

Going deeper.

What to study next.

Understand how your grants affect real traffic paths, especially across subnet routers and exit nodes. Lesson L07 covers subnet routers and exit nodes. Once you have strict tag based grants in place, you'll want to understand how traffic flows when a device is not running Tailscale natively (bridged via a subnet router) or when you've deployed an exit node. The via field in grants, which lets you restrict how traffic reaches a destination, not just what it can reach, connects directly to those concepts.

Put the policy file in Git. Even before you have a CI pipeline, committing the file to a private repository gives you free audit history. Add a comment at the top of the file on every change, it costs nothing and makes incident response dramatically faster.

Use the visual editor for exploration, the text editor for production. Tailscale's visual editor (introduced in 2024, 2025) is excellent for understanding the current policy interactively, but it generates ACL syntax output in some views. For any policy you intend to maintain, write it by hand in grants syntax and validate with the test suite. The visual editor is a great tool for spot checking, not for authoring.

Write more deny tests than accept tests. As your policy grows, the risk is accidental over grant, not under grant. A new engineer adds thinking it's scoped, your deny tests catch it immediately. Maintain the invariant that every sensitive resource has at least one deny test covering a source that should never reach it.

Bridge to L07.

L07 takes the access model you've built here and extends it spatially: what happens when some machines on your network cannot run Tailscale at all? Subnet routers let you advertise a physical LAN's CIDR into the tailnet, so your tagged nodes can reach legacy infrastructure, a bare metal database, a managed switch, an old NAS, without installing any client. The grants you've written today continue to govern who can reach what; the subnet router just extends the reachable address space. You'll also deploy an exit node and understand how the destination fits into the grants model for full tunnel egress.

Sources used for factual grounding: Tailscale grants vs ACLs reference Grants syntax reference Tailnet policy file syntax Grants generally available GitOps for Tailscale Group devices with tags Grant examples


Part 11. Subnet Routers Exit Nodes.

Bridging Networks: Subnet Routers and Exit Nodes.
The mesh reaches further than you think: Extend Tailscale to devices that can never run Tailscale, and tunnel all internet traffic through any node you choose.

Tier: Advanced Lesson handle: Set up a subnet router to expose a LAN CIDR to the tailnet, approve the route, reach a non Tailscale LAN device from a remote node, then configure that or another node as an exit node and verify your egress IP changes when you select it.

Intuition.

Picture a hotel with one concierge who has a master key. Guests can visit other guests directly, room to room, that is the mesh you built in earlier lessons. But there is a back of house area: the kitchen, the laundry, the boiler room. Those spaces have no guest keycards; you cannot get in on your own. The concierge is the only one who can take you there, because they hold the key and know the layout.

A subnet router is that concierge. It is a single Tailscale node that knows two worlds: the tailnet and a physical LAN that has no Tailscale agents running on it. When you want to reach a printer, a managed switch, a legacy server, or an IoT device on that LAN, your traffic arrives at the subnet router on the tailnet side, and the router forwards it onward into the LAN, and brings responses back the other way. The devices on the far side never know anything about Tailscale; they just see traffic arriving from a local IP. The subnet router handles the translation.

An exit node is a different idea. Here, the hotel analogy shifts: instead of reaching a back of house room, you want all your internet traffic to leave through the hotel's loading dock rather than through your room's window. The exit node is that loading dock. When you activate one, your device sends every packet, to Google, to Netflix, to any public destination, through that Tailscale node, which then forwards it out to the internet. The world sees the exit node's public IP, not yours. This is useful for privacy, for accessing geo locked content, or for ensuring all your road warrior traffic exits through a known corporate IP before hitting the internet.

These two features are related but orthogonal. A subnet router answers the question "how do I reach machines on that LAN?" An exit node answers "through which public IP does my internet traffic leave?" The same physical machine can serve both roles simultaneously.

What's actually happening.

Subnet routing: the mechanics.

When you run on a node, that node sends an advertisement to the coordination server saying: "I can reach 192.168.1.0/24; route packets for that CIDR to me." The coordination server records this advertisement but does not propagate it to other nodes yet, a human (or an auto approver policy) must approve it first. This approval step is a deliberate safety gate: without it, any compromised node could declare itself a router for any subnet and hijack traffic.

Once approved, the coordination server distributes the route to all nodes in the tailnet via its key exchange mechanism (covered in L03). Each client updates its local WireGuard routing table to point packets destined for toward the subnet router's WireGuard endpoint. Critically, the client that wants to reach must also have route acceptance enabled, otherwise it ignores the advertised routes entirely.

On the subnet router itself, the kernel must be configured to forward packets between interfaces, specifically, between the Tailscale interface (tailscale0 on Linux) and the physical LAN interface (eth0 or similar). This is the net.ipv4.ip forward sysctl. Without it, the kernel receives the packet destined for the LAN, realizes it is not addressed to this machine, and drops it. With it enabled, the kernel acts as a router and sends it out the LAN facing interface.

Because the non Tailscale LAN devices have no idea the packet came from the tailnet, the subnet router typically also performs source NAT (masquerading), rewriting the source IP of forwarded packets to its own LAN IP. This means replies come back to the subnet router, which then forwards them back across WireGuard. Without masquerade, the LAN device would receive a packet from a Tailscale IP address, not know how to route back to it, and drop the reply. Tailscale enables masquerade automatically on most Linux configurations.

Exit nodes: the mechanics.

An exit node works by advertising two special routes: (all IPv4 traffic) and (all IPv6 traffic). These are the default routes, the catch all. When a client activates an exit node, it installs these routes with the exit node as the next hop, overriding the device's normal default gateway for everything not destined for the tailnet itself or for local LAN traffic.

The exit node must have IP forwarding enabled and must be able to perform source NAT (masquerade) for outbound internet traffic, the same way a home router does, except the inbound traffic arrives over WireGuard rather than from a local Ethernet port.

Tailscale carves out exceptions from the exit node tunnel automatically: traffic to the coordination server, traffic to DERP relay servers, and traffic to the tailnet itself all bypass the exit node so the control plane does not accidentally route through itself. This exception handling lives in the client's local route table.

Route acceptance and the accept routes flag.

This is one of the most common stumbling blocks. Advertising a route on the subnet router is only half the picture. Every client that wants to use those routes must explicitly accept them. The behavior differs by platform:
Windows, iOS, Android, macOS (App Store and standalone): accept routes by default.
Linux and other POSIX platforms: do not accept routes by default. You must pass explicitly.

This asymmetry exists because on Linux, accepting routes silently would override system routing tables in potentially surprising ways for server operators.

4via6: when subnets overlap.

In a multi site deployment, you will quickly hit a common problem: every site uses because that is what every home router defaults to. If Site A and Site B both advertise, which subnet router should a client use? The tailnet cannot distinguish them, both routes have the same CIDR.

Tailscale's solution is 4via6. The idea: generate a unique IPv6 address for each IPv4 address in an overlapping subnet, using a deterministic algorithm based on a site ID you assign. The IPv6 address encodes both the site and the original IPv4 address, making it globally unambiguous within your tailnet even when the IPv4 ranges are identical.

To use it, you assign each site a small integer site ID (for example, Site A =, Site B = ). You then run:

This produces an IPv6 prefix like (the exact value is deterministic but opaque, let the CLI generate it). You advertise that IPv6 prefix as the subnet route for Site A, and the equivalent IPv6 prefix for site ID for Site B. Now the routes no longer overlap.

From a client, you reach at Site A by connecting to the 4via6 IPv6 address for site 1 and that IPv4 address. MagicDNS can even synthesize names like to make this human readable. Tailscale handles the encoding and decoding transparently; the LAN device on the far side still sees a normal IPv4 connection.

4via6 requires Tailscale v1.24 or later on the subnet router. Clients using the route can run older versions. Check the current docs for plan availability, at time of writing this feature is available on Personal, Premium, and Enterprise plans.

High availability.

You can advertise the same route from two subnet routers simultaneously. Tailscale treats the first (oldest) as the primary and fails over to the next in line if the primary goes offline. Failover is not instantaneous, expect up to roughly 15 seconds after a primary goes offline before clients switch. Regional routing (grouping routers by geographic region) is available on higher tier plans and routes clients to the nearest healthy router instead of always using a single global primary.

Important gotcha: do not enable on the subnet routers themselves when they share the same routes in the same region. If standby router B has on and router A is advertising, router B will route its own locally connected traffic through router A instead of directly, an inefficient loop.

The workflow (copy this).

Part 1: Subnet router.

Step 1, Choose your router node.
Pick a Linux machine that is already on the LAN you want to expose and has Tailscale installed. It should be stable (not a laptop that sleeps). A Raspberry Pi, a VM, or a NAS are all fine choices.

Step 2, Enable IP forwarding.

Verify it took effect:

Step 3, Advertise the subnet route.

Replace with your actual LAN CIDR. You can advertise multiple CIDRs in a comma separated list:

Step 4, Approve the route in the admin console.
Open https://login.tailscale.com/admin/machines.
Find your subnet router node. It will show a "Subnets" badge.
Click the node, then click Edit route settings.
Check the box next to each CIDR you want to approve.
Click Save.

Until you approve the route, no other node will see or use it. This is intentional.

Step 5, Enable route acceptance on your client node.

On Linux clients:

On Windows/macOS/mobile clients, route acceptance is enabled by default, no action needed.

Step 6, Verify connectivity to a non Tailscale LAN device.

From your client node, ping a device on the LAN that does not run Tailscale:

If the subnet router is working correctly, you will see replies. The traffic is flowing: your node becomes WireGuard tunnel becomes subnet router becomes LAN device becomes back.

You can also check that the route is in your routing table:

You should see pointing toward your tailscale0 interface.

Part 2: Exit node.

Step 7, Advertise the exit node.

On the node that will serve as the exit node (can be the same subnet router node or a different one):

This advertises the and routes. You still need to approve it in the admin console.

Step 8, Approve the exit node in the admin console.
In the admin console, find the node.
Click Edit route settings.
Toggle Use as exit node on.
Save.

Step 9, Select the exit node on a client.

From a client, activate the exit node via CLI:

Example:

To stop using the exit node:

On desktop GUI clients (Windows, macOS), you can select the exit node from the system tray menu without using the CLI.

Step 10, Verify your egress IP changed.

While the exit node is active, check your public IP from the client:

The IP address returned should match the exit node's public IP, not your client's. If it still shows your local IP, check that IP forwarding is enabled on the exit node and that the route was approved.

Step 11, Disable the exit node when done.

Produce the artifact.

Here is a ready to use checklist you can keep in your notes. Fill in the bracketed values for your environment.

Pitfalls.

1. Forgetting to approve the route in the admin console.

Symptom: you advertise the route, enable on the client, and still cannot ping LAN devices. The route simply does not appear in routing tables.

Fix: go to the admin console becomes Machines becomes your subnet router becomes Edit route settings. The route must be explicitly checked and saved. Unapproved routes are invisible to the rest of the tailnet.

2. Forgetting on Linux clients.

Symptom: the route is advertised and approved, the subnet router is healthy, but from your Linux laptop you cannot reach LAN devices. shows the route exists on the router.

Fix. Check with, you should see route information listed. Remember this persists across restarts once set.

3. IP forwarding not enabled on the subnet router.

Symptom: you can ping the subnet router's Tailscale IP, but pings to LAN devices time out. Sometimes itself warns about this.

Fix: run the sysctl commands in Step 2 and verify. Also check if you need IPv6 LAN access.

4. LAN devices send replies to an unknown destination.

Symptom: the subnet router forwards your packet to, but replies never come back. You might see this with tcpdump on the router, outbound packets leave toward the LAN device, nothing returns.

Cause: the LAN device received a packet with source IP (the Tailscale address of your client). It has no route back to that address, so it drops the reply or sends it to its default gateway, which also has no route for it.

Fix: Tailscale normally enables masquerade automatically on Linux. If it is not working, verify with. You should see a masquerade rule for the tailscale0 interface. If missing, check your firewalld or nftables configuration, some distros need explicit masquerade allowance.

5. on a standby HA router causes routing loops.

Symptom: the standby subnet router is routing LAN traffic destined for its own subnet through the primary router rather than directly.

Fix: do not enable on subnet routers when they share the same advertised routes with a peer in the same region. Subnet routers generally do not need to consume each other's routes.

6. Exit node does not change your public IP.

Symptom: you activate the exit node, but still returns your local IP.

Possible causes:
IP forwarding not enabled on the exit node.
Exit node not approved in the admin console.
Client platform that does not support exit nodes in the same way (some corporate MDM environments block route overrides).
You ran but did not supply the correct node name, check for the exact name.

7. Overlapping subnets across sites, traffic goes to the wrong site.

Symptom: you have Site A and Site B both advertising. Depending on which route Tailscale picked as primary, you always land on one site even when you want the other.

Fix: use 4via6. Assign each site a unique integer site ID, generate the IPv6 prefix with, advertise that IPv6 prefix as the subnet route instead, and address devices via the 4via6 IPv6 address or a synthesized MagicDNS name. See Tailscale 4via6 documentation for the full procedure.

8. Subnet router goes offline and failover takes too long.

Symptom: your primary subnet router reboots and clients lose access to LAN devices for longer than expected.

Fix: deploy a second subnet router advertising the same CIDR. Tailscale will fail over to the secondary (failover time is up to roughly 15 seconds after the primary goes offline). For faster or geographically aware failover, investigate regional routing on supported plans.

Terms used.

Subnet router
A Tailscale node that advertises one or more CIDR ranges to the tailnet, acting as a gateway between the tailnet and a physical network whose devices do not (and may not be able to) run Tailscale. Other tailnet nodes route packets for those CIDRs through the subnet router.

Advertised route
A CIDR prefix that a Tailscale node has declared it can forward packets for, via. Advertised routes must be approved before they are distributed to the rest of the tailnet.

Route approval
The administrative act of accepting an advertised route in the Tailscale admin console (or via an auto approver policy in the tailnet policy file). Without approval, an advertised route is invisible to other nodes, a deliberate security gate.

A Tailscale client flag that tells the node to install other nodes' advertised subnet routes into its local routing table. Enabled by default on Windows, iOS, Android, and macOS; must be set explicitly on Linux.

Exit node
A Tailscale node that advertises the default routes and, causing clients that select it to route all internet bound traffic through it. The world sees the exit node's public IP rather than the client's.

The flag passed to on the exit node to declare willingness to serve as an exit node. Still requires admin console approval before any client can use it.

The flag passed to on a client to select which exit node to use. Pass an empty value to stop using an exit node.

IP forwarding
A Linux kernel capability (net.ipv4.ip forward) that allows the kernel to forward packets between network interfaces rather than only accepting packets addressed to itself. Required on any node acting as a subnet router or exit node.

Masquerade / source NAT
A network address translation technique where the subnet router rewrites the source IP of forwarded packets to its own LAN IP. This ensures LAN devices can reply to the router rather than to the unreachable Tailscale IP of the originating client.

4via6
A Tailscale feature that encodes an IPv4 address and a site ID into a deterministic IPv6 address, making it possible to unambiguously address devices across multiple sites that share identical IPv4 CIDRs. The name reads "IPv4 via IPv6 routing." Requires Tailscale v1.24+ on the subnet router.

Site ID
A small integer (assigned by you) that 4via6 uses to generate unique per site IPv6 prefixes. There is no central registry; you pick the numbers and must keep them consistent across your tailnet.

Auto approver
A policy construct in the tailnet policy file (autoApprovers section) that allows specified users or tags to have their advertised routes automatically approved without manual admin console action. Useful for CI/CD pipelines and automated infrastructure. Note: auto approver changes do not retroactively approve previously unapproved routes, you must re advertise.

High availability (HA) subnet router
A configuration where two or more nodes advertise the same subnet routes. Tailscale uses the oldest node as primary and fails over to the next oldest if it goes offline.

Regional routing
A Tailscale capability (plan dependent) where overlapping subnet router advertisements are grouped by geographic region and clients are routed to the nearest healthy router rather than a single global primary.

A Tailscale CLI subcommand used to compute the deterministic IPv6 prefix for a given site ID and IPv4 CIDR, as used by 4via6.

Going deeper.

Tailscale official documentation to read next:
Subnet routers setup guide, step by step with platform specific notes.
Exit nodes setup guide, covers approval, selection, and platform differences.
4via6 subnet routers, full procedure for overlapping CIDR disambiguation.
Site to site networking, connecting two full networks bidirectionally.
High availability setup, redundant routers and regional routing.
Auto approvers blog post, automating route approval for infrastructure pipelines.

Concepts to deepen from prior lessons:
The ACL/grants model from L06 applies here: you can write grant rules that restrict which tailnet nodes are allowed to use an approved subnet route or exit node, approval in the admin console is necessary but not always sufficient in a strict policy environment.

Bridge to Lesson 8:
Now that you understand how traffic is routed through the mesh, the natural next question is: how do peers find each other in the first place, especially when they are behind NAT or firewalls? Lesson 8 pulls back the curtain on magicsock, the path discovery engine, and DERP, the always available encrypted relay that catches packets when direct paths cannot be opened.


Part 12. Nat Traversal Derp Peer Relays.

Making the Mesh Connect: NAT Traversal, DERP, and Peer Relays.
The plumber's tour: Every Tailscale connection starts relayed and races to go direct, here is exactly how that race works, why it sometimes fails, and how to read the outcome.

Tier: Advanced Lesson handle: Use and to determine whether two nodes have a direct or relayed connection, identify the NAT/firewall reason when it is relayed, and describe one concrete change (port mapping, firewall rule) that could promote it to direct.

Intuition.

Picture two people trying to have a private conversation at a loud party. They could walk across the room and whisper directly, fast, private, ideal. But the room is full of bouncers (NAT routers and firewalls) who only let people through if they were already on a guest list. So before the direct conversation can happen, both people shout through a mutually trusted intermediary standing in the doorway. The intermediary relays their words without understanding them, the message is in a private code only the two of them know. The moment the bouncers get out of the way, the two people drop the intermediary and talk directly.

That intermediary is a DERP server. The private code is WireGuard encryption. The bouncers are NAT and firewalls. And the act of getting the bouncers to step aside is NAT traversal.

This lesson is about how Tailscale orchestrates that entire sequence: starting on DERP, racing to discover direct paths, upgrading when it can, and staying honest with you through and about exactly which path is in use and why.

What's Actually Happening.

The problem: NAT was not designed for peer to peer.

The internet's addressing model was built for client server traffic. You initiate a request outward; a reply is allowed back in. NAT routers maintain a table of those outbound connections and let replies match them. What NAT was never designed to handle is two machines, both behind separate NAT routers, initiating connections to each other simultaneously. Neither machine has a stable, reachable public address. Neither machine knows the other's external port. And each NAT router will silently drop inbound packets that don't match an existing outbound session.

This is the fundamental problem Tailscale must solve for every peer to peer connection.

NAT types: easy vs. hard.

Not all NAT routers are equally difficult. The spectrum runs roughly like this:

Full cone / endpoint independent NAT (easy NAT): When your device sends a UDP packet out on port 41641, the router assigns it a stable external port, say, 51234, and keeps that mapping open for any inbound packets. Anyone who knows can reach you. Tailscale loves this. STUN tells both sides their external address/port pair, and direct communication is straightforward.

Port restricted cone NAT (medium NAT): The router creates a mapping, but only allows inbound packets from the specific IP that you first contacted. This is common on home routers. Tailscale handles it with simultaneous hole punching: both peers send packets to each other at the same time, so each router sees an outbound connection and creates a mapping. The inbound packets that arrive a moment later match those mappings and are let through. When this works, it produces a direct connection.

Symmetric / address and port dependent NAT (hard NAT): Every outbound connection, even to a different destination at the same moment, gets its own randomized external port. There is no stable port that a peer can predict and target. Simultaneous hole punching fails because peer B cannot know which port peer A's router will assign for packets destined to B. This is the primary culprit when Tailscale is stuck on a relayed connection. The output will report when you are behind a symmetric NAT.

STUN: discovering your external address.

Before Tailscale can attempt hole punching, each device needs to know what the outside world sees as its address. It learns this via a STUN style exchange: the Tailscale client sends a probe to a DERP server (which doubles as a STUN server), and that server reports the public IP and UDP port it observed. The client also sends probes to multiple DERP servers from multiple network interfaces to collect all candidate endpoints. This is similar in concept to ICE candidate gathering in WebRTC, though Tailscale implements its own protocol rather than standard ICE.

The result is a set of candidate endpoints, a list of (IP, port) pairs that might be able to reach this device. These candidates are exchanged between peers through the coordination server.

Port mapping: asking the router nicely.

In parallel with STUN discovery, Tailscale also attempts to negotiate an explicit port mapping on the local router using UPnP IGD, NAT PMP, or PCP (Port Control Protocol, the modern successor to NAT PMP). If the router supports one of these protocols and has them enabled, Tailscale asks the router to create a stable, persistent mapping: "please forward UDP packets arriving at your external port X to my internal address on port 41641." This sidesteps the symmetric NAT problem entirely, because now there is a stable external address for the peer to target.

The output shows which port mapping protocols were detected on your router under the PortMapping field. If you see UPnP, or PCP listed there, Tailscale was able to negotiate mappings and your odds of a direct connection are much higher. If the field is empty, your router either doesn't support these protocols or has them disabled, a common reason for falling back to relay.

One caveat: UPnP in particular has a poor security reputation, because it allows any device on your LAN to instruct your router to open external ports, including malware. NAT PMP and PCP are narrower in scope. Whether to enable them is a tradeoff you make consciously; Tailscale uses them if available but does not require them.

The disco protocol: peer to peer path discovery.

Once both peers have a set of candidate endpoints, Tailscale's disco (discovery) protocol takes over. Disco is a lightweight datagram based handshake built into magicsock. Its job is to test whether a given candidate endpoint is actually reachable and whether it belongs to the expected peer.

Disco messages are authenticated with the peer's public key, so a man in the middle cannot replay or forge them. The protocol exchanges Ping and Pong messages: peer A sends a disco ping to every candidate endpoint it has for peer B; peer B replies to each one that arrived. When A receives a pong, it has confirmed: (a) that endpoint is reachable, and (b) it is actually talking to peer B, not an impersonator.

If multiple working paths are discovered, say, both IPv4 and IPv6 work, or there are multiple interfaces, Tailscale races them and keeps the path with the lowest observed latency. This is the "adaptive" part of the adaptive transport.

magicsock: the adaptive transport layer.

magicsock is the Go package that implements all of this. It is Tailscale's custom UDP socket that sits beneath the WireGuard layer. WireGuard thinks it is talking to a single peer endpoint; magicsock invisibly manages path discovery, path switching, and fallback. When a better path is found mid session, magicsock migrates the connection without WireGuard (or the application above it) noticing a thing.

magicsock continuously monitors the health of the active path. If it detects that packets are being lost or latency has spiked, it re runs path discovery in the background. This is why a connection that starts relayed may quietly upgrade to direct minutes later: magicsock found a working hole punch after the initial attempt failed, or the NAT mapping stabilized.

DERP: the always available encrypted relay.

DERP stands for Detoured Encrypted Routing Protocol. It is Tailscale's relay system of last resort, and also the starting point of every connection.

DERP is a TCP based relay protocol that runs over TLS, typically on port 443. This means it looks like ordinary HTTPS traffic to firewalls, which is why Tailscale works even in heavily restricted environments where only port 443 outbound is allowed. When a Tailscale client cannot find a direct path, traffic flows: your device becomes DERP server becomes peer device.

The single most important thing to understand about DERP: the relay server cannot read your traffic. WireGuard encryption happens end to end between the two devices using keys that never leave those devices. The DERP server receives already encrypted WireGuard packets, looks up the destination public key in its connection table, and forwards the packet blindly. It is a dumb forwarder of ciphertext. This is not a performance optimization, it is a fundamental architectural guarantee: Tailscale the company cannot inspect your traffic even when it is flowing through Tailscale's own servers.

DERP servers are deployed globally by Tailscale in multiple regions. The client measures latency to each DERP region on startup (visible in output) and selects the lowest latency region as its "home" DERP server. Peers that share a home DERP server get lower relay latency; peers in different regions relay through their respective home servers with a hop between them.

The connection flow for every new peer pair is:
Both devices register with their home DERP server, effectively saying "I am reachable here."
Device A wants to reach device B. A sends the first packets to B via DERP immediately, no waiting. Traffic starts flowing.
Simultaneously, magicsock begins disco path discovery in the background.
If a direct path is found, magicsock switches to it transparently. The DERP relay stops seeing traffic for this session.
If no direct path is found (e.g., symmetric NAT on both sides), DERP continues as the permanent relay.

This "start on DERP, upgrade to direct" pattern means you never wait for NAT traversal to succeed before getting connectivity. The worst case is slower; the best case is fast. You are never stuck waiting.

Every connection starts on DERP for instant connectivity, then silently upgrades to direct once disco confirms a working path.

Peer relays: your own infrastructure as a relay tier.

Introduced in October 2025, Tailscale Peer Relays add a middle tier between direct connections and DERP. A peer relay is a node in your own tailnet that you designate to relay traffic for other nodes. When a direct connection between A and B fails, magicsock tries any available peer relays in the tailnet before falling back to DERP.

Why does this matter? DERP servers are shared infrastructure with throughput limits. Peer relays are your own hardware, on your own network, sized however you like. Early users report throughput close to that of a direct connection, potentially orders of magnitude higher than a DERP relay, making peer relays valuable for high throughput workloads behind strict NAT, such as database replication or media streaming within a corporate network.

Peer relays are configured via a grant policy in the tailnet policy file (see L06 on ACLs and grants). You tag designated relay nodes and write a grant that allows specific source devices to use those relay nodes. Tailscale then advertises the peer relay's address to the tailnet, and magicsock tries it as a candidate path during discovery.

The output reveals which relay tier a connection is using. A peer relay appears as:

A DERP relay appears as:

A direct connection appears as:

The presence of a raw IP:port in via is the tell for a direct path. The label names the region code of the DERP server being used. names the relay node's address.

The Workflow (copy this).

The goal: run between two nodes, read the connection type, use to diagnose why it is relayed if needed, and identify one actionable change.

1. Confirm both nodes are in the tailnet

Both devices should appear with a address and status active. If a device is offline, troubleshoot authentication and connectivity first (L01 and L04).

2. Run tailscale ping against the target node

On the source node, ping the target by hostname or Tailscale IP. Use several rounds so magicsock has time to attempt path upgrade:

Read the output, traffic is relayed through Tailscale's infrastructure. Note the region code., traffic is relayed through your own peer relay node.
(a bare public IP and port number), direct connection. This is the goal.

If the first ping shows DERP and later pings show direct, magicsock upgraded the path mid run. That is normal and healthy.

3. If stuck on DERP, run netcheck on both nodes

On the source node:

Read the key fields:

Run the same on the target node. You need both sides' NAT posture to understand why the connection is relayed.

4. Interpret the diagnostic

5. Make the change

Choose one intervention based on step 4. Common options:

Option A, Enable NAT PMP or PCP on the router: Log into the router admin interface and enable NAT PMP or PCP (not necessarily UPnP, which has wider security implications). Restart Tailscale on the affected node  so it renegotiates the port mapping.

Option B, Open a firewall pinhole: If a corporate or cloud firewall is blocking inbound UDP 41641, add a rule allowing it for the node's IP. On a Linux host with ufw:

On a cloud security group (AWS, GCP, Azure), add an inbound rule: UDP, port 41641, source 0.0.0.0/0 (or the specific CIDR if you know it).

Option C, Deploy a peer relay: If direct is structurally impossible (symmetric NAT on both sides, no ability to change router settings), designate a well connected node as a peer relay via a grant policy in your tailnet ACL. Traffic will still be relayed, but through your own hardware at much higher throughput than DERP.

6. Verify the change

Re run and. Confirm the connection type changed. A successful promotion to direct should show consistently across multiple pings.

Produce the Artifact.

Fill in this diagnostic worksheet after running the commands above on your own two nodes.

Pitfalls.

Pitfall 1: Assuming "first ping via DERP" means "stuck on DERP"

magicsock upgrades paths asynchronously. The very first pong will almost always be via DERP because that is where traffic flows while disco runs in the background. Run at least five pings  and watch whether later pings switch to direct. If they do, everything is working correctly.

Pitfall 2: Only running netcheck on one side

NAT traversal is a two sided problem. If the source node has easy NAT but the target node has symmetric NAT, direct will fail, and you won't know why until you check both. Always run on both nodes.

Pitfall 3: Enabling UPnP without understanding the security tradeoff

UPnP lets any device on your LAN open external ports on your router. That includes malware. If you are on a home network you control, the risk is low. If you are on a corporate LAN, enabling UPnP to help Tailscale may violate security policy. Prefer NAT PMP or PCP, which are narrower in scope, or use the pinhole firewall approach instead.

Pitfall 4: Opening only TCP 443 and wondering why direct UDP fails

DERP runs on TCP 443 and is how Tailscale gets connectivity in any network. But direct WireGuard connections use UDP, typically on port 41641. If your firewall allows outbound TCP 443 but blocks outbound UDP, Tailscale will work (via DERP) but will never go direct. Opening outbound UDP 41641 (or even all outbound UDP) allows direct connections to form.

Pitfall 5: Confusing DERP region latency with end to end latency

The latency values in are your device's latency to each DERP server, not to your peer. If your peer is in the same city but behind a geographically distant DERP server, the relayed latency will be higher than the DERP server's local latency suggests. Read peer latency directly from.

Pitfall 6: Expecting peer relay to be automatic without a grant policy

Peer relays must be explicitly configured with a grant in the tailnet policy file. Simply tagging a node is not enough, you must write a grant that specifies which source devices can use which relay nodes. Without the grant, the relay node is reachable as a normal tailnet device but will not be used as a relay for other traffic. Check current Tailscale docs for the exact grant syntax, as this feature is actively evolving.

Pitfall 7: Forgetting that DERP is still end to end encrypted

Some people treat DERP relayed connections as "less secure" and try to avoid them for that reason. This is a misunderstanding. The WireGuard encryption between your two devices is identical whether the path is direct or DERP relayed. The DERP server only ever sees opaque ciphertext. A DERP relayed connection and a direct connection have the same security properties; the difference is purely performance.

Terms Used.

magicsock, Tailscale's adaptive UDP socket layer that sits below WireGuard. It manages path discovery, endpoint selection, relay fallback, and silent path migration. WireGuard is unaware of which physical path magicsock has chosen.

disco, Tailscale's peer to peer path discovery protocol. Sends authenticated ping/pong datagrams to candidate endpoints to test reachability and verify peer identity before committing to a path.

STUN (Session Traversal Utilities for NAT), A protocol for a device to discover its own public IP address and port as observed by an external server. Tailscale uses DERP servers as STUN servers during endpoint discovery.

Hole punching, A NAT traversal technique in which both peers simultaneously send packets to each other's discovered public endpoint, causing each NAT router to create a mapping that allows the incoming packets from the other side to pass through. Works on cone NAT; fails on symmetric NAT.

Symmetric NAT (hard NAT), A NAT behavior where each outbound connection gets a new, randomized external port. This breaks hole punching because peers cannot predict the port number in advance. Reported as in.

Endpoint independent / cone NAT (easy NAT), A NAT behavior where outbound connections from the same internal address/port get a consistent external port regardless of destination. Enables straightforward hole punching and direct connections.

DERP (Detoured Encrypted Routing Protocol), Tailscale's TCP based relay protocol, running over TLS (typically port 443). Forwards already encrypted WireGuard packets between peers. The DERP server cannot read the payload. Used as both the initial transport for every connection and the permanent fallback when direct paths cannot be established.

Peer relay, A node in your own tailnet designated as a high throughput relay for other nodes. Sits between direct connections and DERP in the connection priority order. Introduced October 2025. Configured via grant policy in the tailnet ACL.

UPnP IGD (Universal Plug and Play Internet Gateway Device), A protocol that allows LAN devices to programmatically request port forwarding from the router. Convenient but has security implications.

NAT PMP (NAT Port Mapping Protocol), A narrower protocol than UPnP that lets LAN devices request external port mappings from the router. Predecessor to PCP.

PCP (Port Control Protocol), The IETF standardized successor to NAT PMP. Allows a device to request a persistent, specific external port mapping from a NAT router.

DERP region, A geographic grouping of DERP servers. Each Tailscale client measures latency to all regions and selects a home region. Region codes like iad (Ashburn, VA), ord (Chicago), lax (Los Angeles) appear in and output., A CLI command that sends Tailscale layer pings to a peer and reports the path taken (direct IP:port, DERP region, or peer relay) and round trip latency for each probe., A CLI command that reports local network conditions: public IP, NAT type, UDP availability, port mapping support, and latency to all DERP regions. Essential for diagnosing why a connection is relayed.

MappingVariesByDestIP, A field that is true when the local NAT is symmetric (hard NAT). A true value on either side of a connection is the primary indicator that direct connection will be difficult or impossible.

Going Deeper.

Read the canonical source. Tailscale's engineering blog post How NAT traversal works is one of the most thorough explanations of NAT, STUN, hole punching, and DERP in one place. It predates peer relays but the fundamentals are unchanged. The NAT traversal improvements blog series covers the ongoing engineering effort to handle edge cases like symmetric NAT and cloud NAT environments.

Study the connection type reference. The Connection types and Device connectivity pages in Tailscale's docs are the authoritative reference for what each output field means.

Explore peer relays. The Peer Relays feature page and the peer relays blog post explain configuration in detail. This feature is actively evolving, check current docs for the grant policy syntax.

Understand the firewall picture. What firewall ports should I open? documents every port Tailscale uses and why, which is invaluable when you are working in a corporate environment and need to justify firewall rules to a network team.

Bridge to L09. Now that you understand how traffic flows between peers, and how that flow is encrypted at the WireGuard layer regardless of path, you are ready to look at what Tailscale builds on top of that transport. L09 covers Serve (publishing services privately inside the tailnet), Funnel (controlled public exposure), and Tailscale SSH (replacing SSH key management with identity based access). These are application layer features that assume the mesh is already connected; understanding how it connects, which is what this lesson taught, is the prerequisite for reasoning about what you should expose over it and to whom.

Sources consulted for factual grounding:
How NAT traversal works, Tailscale Blog
How Tailscale is improving NAT traversal (part 1)
NAT traversal improvements, pt. 3: looking ahead
DERP servers Tailscale Docs
Connection types Tailscale Docs
Device connectivity Tailscale Docs
Tailscale Peer Relays Tailscale Docs
Using Tailscale's Peer Relays to fix a homelab connection from across the globe
Tailscale Peer Relays: High throughput relays for secure, flexible networks
What firewall ports should I open to use Tailscale? Tailscale Docs
What is STUN? Tailscale Docs
Tailscale ping message types Tailscale Docs


Part 13. Serve Funnel Tailscale Ssh.

Exposing and Accessing Services: Serve, Funnel, and Tailscale SSH.
Tailscale as a platform: Publish services privately, optionally open them to the world, and replace scattered SSH keys with identity driven access, all governed by the same policy file.

Tier: Expert Lesson handle: Use Serve to expose an internal web app over HTTPS to the tailnet, then decide whether Funnel is appropriate to make it public; separately, configure Tailscale SSH so access is governed by a policy rule keyed on identity and tags rather than distributed SSH keys.

Intuition.

Think of Tailscale's three application layer features as three concentric circles of exposure.

The innermost circle is Tailscale SSH: it replaces the question "does this machine trust this SSH key?" with "does this node's identity satisfy a rule in the tailnet policy file?" No key files to distribute, no authorized keys to audit, and the same grant model you already use for network access.

The middle circle is Tailscale Serve: it publishes a local port (or a file, or static text) to the rest of your tailnet, and only your tailnet, over automatic HTTPS. Think of it as an nginx reverse proxy that provisions its own TLS certificate, is visible only inside the mesh, and requires zero firewall config.

The outermost circle is Tailscale Funnel: it punches one small, deliberate hole through the edge so that anyone on the public internet can reach that same service. The traffic still flows through an encrypted Tailscale relay, the relay server never decrypts it, but the URL is publicly resolvable.

The concrete analogy: imagine you run a web app on your laptop.
With Serve, you staple a sticky note on the inside of your apartment door. Everyone who has a key to your building (tailnet members) can read it; strangers outside cannot.
With Funnel, you move that sticky note to the building's public lobby glass. Anyone walking by can read it, but the building's security cameras (Tailscale's relay) watch who enters and the content is still tamper proof.
With Tailscale SSH, you replace the lock on your apartment door with a face recognition system that checks your company's HR directory. No more spare keys hiding under the mat.

Understanding which circle is appropriate for which problem, and the tradeoffs of each, is the expert skill this lesson builds.

What's actually happening.

Tailscale Serve.

When you run, the Tailscale daemon starts a local TLS reverse proxy that:
Listens on port 443 at your device's MagicDNS name (e.g., ).
Forwards inbound HTTPS connections to.
Terminates TLS using a certificate provisioned through a DNS 01 ACME challenge. Your device generates a private key, the Tailscale control plane sets the necessary DNS TXT record, and Let's Encrypt (or Tailscale's configured CA) issues the cert. The private key never leaves your device.

Access is restricted to tailnet members by construction: the MagicDNS name resolves to your Tailscale IP, which is unreachable from the public internet. Your existing ACL/grants rules apply, if a tailnet node can't reach your device's Tailscale IP on port 443, it can't use Serve either.

Serve supports three source types beyond proxying a local port:
Port proxy: reverse proxies a local HTTP/HTTPS listener.
Static files/directory: serves a directory tree over HTTPS.
Plain text: returns a literal string.

The daemon can run a Serve config persistently in the background with (background). Without, the serve terminates when the command exits. For production style setups, or a system service wrapping the CLI is the right approach.

You can inspect the current Serve state at any time:

And tear down a specific served port:

Tailscale Funnel.

Funnel extends Serve by making your endpoint publicly reachable. When you run, Tailscale's infrastructure:
Advertises your hostname in public DNS, pointing to one of Tailscale's relay (Funnel) servers.
When a public client connects to that hostname on port 443 (or 8443 or 10000, the only three allowed), the relay server opens an encrypted WireGuard tunneled TCP connection back to your device.
Traffic transits as an opaque encrypted tunnel; the relay server acts as a TCP passthrough and cannot read the payload.
On your device, the Tailscale daemon decrypts and forwards to your local service.

Key constraints to internalize:
Three allowed ports only: 443, 8443, 10000. You cannot expose arbitrary ports.
TLS is mandatory: Funnel only works over TLS encrypted connections; you cannot funnel raw TCP without TLS.
Your real IP is hidden: the relay's IP appears in DNS, not your device's.
Policy file requirement: your tailnet policy must include the funnel node attribute for the source tag/node. If it's absent, the CLI will prompt you or error.
Available on all plans (check current docs for any per plan bandwidth or session limits).

PROXY protocol for real client IPs

By default, your backend sees the relay server's IP as the client address, not the original visitor's IP. If your application needs the real source IP (for rate limiting, geo blocking, logging), you can tell Funnel to prepend a PROXY protocol v1 header:

Your backend must be configured to parse and trust PROXY protocol headers (nginx, Caddy: ). Never trust PROXY headers from untrusted sources, only enable this when you control the full path from Funnel to your backend.

Tailscale SSH.

Traditional SSH trusts keys. A server holds authorized keys; a client holds a private key file. This model scatters trust across every machine you manage. Rotating access means touching every authorized keys on every host.

Tailscale SSH replaces this with identity plane trust. When you enable it on a host:

The Tailscale daemon begins intercepting TCP connections to port 22 on the device's Tailscale IP. Instead of handing off to sshd for key verification, it authenticates the connection using the connecting node's WireGuard identity, the same keys that already secure all Tailscale traffic. The SSH handshake still happens (you get normal SSH terminal behavior), but authentication is resolved by the control plane against your tailnet policy file's ssh block, not against a local authorized keys file.

What this means in practice:
A user connecting with is authenticated by virtue of already being a valid tailnet member with the right policy grant. No key pair needed on the client.
You can still use conventional sshd in parallel, Tailscale SSH intercepts only connections arriving on the Tailscale IP; connections to the machine's public IP still go to sshd.
Revoking someone's tailnet membership (or adjusting the policy) instantly revokes their SSH access. No key rotation ceremony required.

The SSH policy block.

SSH rules live in the tailnet policy file under the key. Each rule has four required fields and several optional ones:

action, the connection is allowed immediately, relying solely on the tailnet identity already established. The user does not need to touch their browser., before the session is granted, Tailscale requires the user to complete an identity provider authentication (which may include MFA). Once verified, the grant is cached for the checkPeriod duration (default 12 hours). Use for anything running as root or reaching production systems.

src, who is allowed to initiate. Accepts users, groups, tags, or.

dst, which devices can be connected to. Can be tags, (a user can SSH into their own devices), or a specific device name. Cannot be bare.

users, which Unix usernames on the destination host are permissible., any non root user, the least privileged sensible default.
A literal username like or., maps the email's local part to a matching Unix username (Premium/Enterprise plans; check current docs for availability).

checkPeriod, only meaningful with. Ranges from 1 minute to 168 hours (one week). The special value forces a fresh identity provider authentication on every connection, useful for the highest sensitivity targets.

Check mode in practice.

When a user hits a rule, the Tailscale client on their machine opens a browser window to the identity provider. After successful authentication (and MFA if required by the IdP), the session is established. This is not a separate second factor added by Tailscale, it delegates entirely to whatever your SSO enforces, so if your IdP requires a hardware key for admin logins, check mode inherits that requirement automatically.

The checkPeriod countdown is per user, per device pair. A single successful check opens access to that specific destination for the duration, without re prompting for subsequent connections in the window.

Session recording.

For compliance and audit, Tailscale SSH can stream session recordings to a dedicated recorder node. Recordings capture all terminal output (not keystrokes, what appears on screen, not what was typed). The format is asciinema compatible newline delimited JSON, making recordings text searchable.

Configure recording per SSH rule, the tag assigned to your recorder node(s). Tailscale routes recording streams to any online node carrying this tag., if no recorder is reachable, deny the session rather than proceed unrecorded. Set to false (default) if you prefer sessions to proceed even when recorders are down ("fail open").

The recorder node itself is typically a dedicated machine or container running the image. It writes recordings to a local path or an S3 compatible bucket. Session recording is available on Personal and Enterprise plans (verify current plan details in the Tailscale admin console).

Tailscale SSH Console.

Beyond CLI SSH, the Tailscale admin console provides a web based SSH terminal, the SSH Console. Navigate to the Machines page, click a device, and select SSH. Authentication still goes through the policy rules; for rules, the console prompts reauthentication inline. This is useful for quick access from a machine where you haven't set up your SSH client config, or for sharing access with someone who doesn't have an SSH client.

The workflow (copy this).

Part A, Publish an internal service with Serve.

Prerequisites: MagicDNS enabled, HTTPS enabled in the admin console (DNS page becomes HTTPS Certificates becomes Enable).

Part B, Decide whether to Funnel it.

Before running, answer these questions honestly:
Does this service need to be reached by people who are not tailnet members?
Am I comfortable with this URL appearing in public DNS and potentially being indexed or scanned?
Is the service designed to be public facing (auth, rate limiting, no sensitive internal data)?
Do I understand that Funnel traffic originates from Tailscale's relay IPs, not user IPs, unless I configure the PROXY protocol?

If the answers are all yes, proceed:

Part C, Enable and govern Tailscale SSH.

Step 1: Enable Tailscale SSH on the target host.

Step 2: Add SSH rules to the tailnet policy file (Admin console becomes Access Controls).

Step 3: Test SSH access.

Step 4: Verify existing sshd is not disrupted.

Tailscale SSH intercepts only connections on the Tailscale IP. Connections to the machine's public/LAN IP still reach sshd. Confirm both paths work if you need them:

Step 5: Remove stale authorized keys entries (optional, after confirming Tailscale SSH works).

Once you're confident in Tailscale SSH, you can start pruning old keys. Do this gradually. Do not delete the authorized keys file on production hosts until you have confirmed fallback access via a known good path (console, bastion, etc.).

Produce the artifact.

Fill in this policy file skeleton for a small team with two server tiers:

On the Serve side, document your running services:

Pitfalls.

Pitfall: Forgetting that Funnel URLs are publicly indexed.
Search engines and internet scanners will find your Funnel URL. If you stand up Funnel for a quick demo and leave it running, expect crawler traffic. Always add authentication at the application layer for anything sensitive. Never rely on obscurity of the URL alone.

Fix: Tear down Funnel when the immediate need is over. Add application layer auth (JWT, OAuth, basic auth over HTTPS) before funneling anything non trivial.

Pitfall: PROXY protocol mismatch.
You enable on the Funnel side but forget to configure your backend to parse it. Your backend sees a garbled request header and either crashes or logs an error.

Fix: Enable PROXY protocol support on both ends simultaneously, or not at all. Check your web server docs, nginx uses in the server block; Caddy uses in the servers block.

Pitfall: Using for root SSH into production.
An accept rule means anyone in src who is currently authenticated to the tailnet can SSH as root, no extra friction.

Fix: Always use with a tight checkPeriod (or ) for root access and production hosts. If your SREs rarely SSH as root, is not a significant UX burden and provides the strongest guarantee.

Pitfall: on compliance sensitive hosts.
The default (false) means sessions proceed even if the recorder is down. In a regulated environment, an unrecorded session may be a compliance violation.

Fix: Set for hosts requiring audit trails. This does mean that recorder downtime blocks SSH access, design your recorder nodes for high availability (multiple nodes with the same tag) accordingly.

Pitfall: Enabling Tailscale SSH but leaving sshd open on a public IP.
Tailscale SSH secures the Tailscale path, but if sshd still accepts connections on port 22 via the public internet, the old key based attack surface remains.

Fix: Use a firewall rule to drop port 22 traffic from non Tailscale sources once Tailscale SSH is working and validated. Keep one emergency break glass path (cloud provider console, physical KVM) documented before you do this.

Pitfall: The dst field in SSH rules accepting wildcard.
Unlike ACL rules, the SSH block does not accept as dst. Using it causes a policy validation error.

Fix: Use if you want users to SSH into their own devices, or explicitly list tags. Run the policy file through the admin console's built in linter before saving.

Pitfall: Serve and Funnel cannot share the same port.
If you already have running and try, you will get a conflict error.

Fix: Stop the Serve config for that port first, then start Funnel. Alternatively, run your service on different local ports and expose each under a different Funnel path with.

Pitfall: HTTPS not enabled in the admin console.
Running before enabling HTTPS in the DNS page of the admin console causes cert provisioning to fail, and the CLI will prompt or error out.

Fix: Go to Admin Console becomes DNS becomes HTTPS Certificates becomes Enable. This is a one time per tailnet step. After that, all devices can provision individual certs on demand.

Terms used.

Tailscale Serve, A built in reverse proxy that exposes a local service (port, file, or static text) to tailnet members over automatic HTTPS, using the device's MagicDNS name. Tailnet private by construction.

Tailscale Funnel, An extension of Serve that makes the service reachable on the public internet, routing traffic through Tailscale's edge relay nodes. Limited to ports 443, 8443, and 10000.

Funnel relay, Tailscale's infrastructure nodes that accept incoming public connections and forward them as encrypted WireGuard tunnels to the target device. They are TCP passthroughs; they cannot decrypt payload content.

PROXY protocol, A lightweight header prepended to a TCP connection by a proxy (here, the Funnel relay) that carries the original client's IP and port. Allows backends to see real visitor IPs rather than the relay's IP.

Tailscale SSH, Tailscale's SSH implementation that authenticates users via tailnet identity rather than SSH key pairs. Enabled per host with; governed by the ssh block in the tailnet policy file., SSH rule action that permits connection immediately on the basis of the user's current tailnet identity. No additional browser/IdP challenge., SSH rule action that requires the user to complete a fresh IdP authentication before the session is granted. The grant is cached for checkPeriod before re prompting.

checkPeriod, Duration (1 minute to 168 hours, or ) for which a single successful check authenticates the user on a given destination. Applies only to rules.

Session recording, Tailscale SSH feature that streams terminal output (screen content, not keystrokes) from SSH sessions to a designated recorder node in asciinema format. Controlled by the recorder and enforceRecorder fields in each SSH rule.

enforceRecorder, Boolean SSH rule field. When true, SSH sessions are denied if no recorder node is reachable. When false (default), sessions proceed unrecorded if the recorder is down.

Recorder node, A dedicated tailnet device (typically a container running ) that receives and stores session recording streams. Tagged with a specific tag referenced in SSH rules., A built in user group in Tailscale SSH policy meaning "any Unix user account that is not root." A safe, least privilege default for the users field., In SSH rule dst, allows a tailnet user to SSH into devices they own. Avoids over broad grants.

Background mode, CLI flag for and that runs the config persistently after the command exits, rather than only for the lifetime of the terminal session.

DNS 01 challenge, The ACME certificate validation method Tailscale uses to provision Let's Encrypt TLS certificates. Tailscale's control plane sets the required DNS TXT record on behalf of the device, so no inbound port 80 is needed.

Going deeper.

Tailscale SSH Console, The web based SSH terminal in the admin console is worth exploring hands on. It surfaces the same policy enforcement as CLI SSH but requires no client SSH config. Good for understanding how check mode manifests to users.

Funnel examples, The official Funnel examples page (tailscale.com/kb/1247) documents patterns like exposing a webhook receiver, sharing a dev server, and combining Funnel with Caddy for custom domains and additional TLS handling.

PROXY protocol backends, If you're using Caddy as your backend (a common pairing with Tailscale), the Tailscale blog's Caddy article walks through the full integration, including mutual TLS between Caddy and the Tailscale daemon for extra layering.

Multiple recorder nodes, For production grade session recording, you want at least two recorder nodes tagged with the same tag so that recorder downtime doesn't block SSH access when. The official KB article on deploying multiple recorder nodes covers the deployment and failover model.

Bridge to L10, This lesson treated each feature as something you operate. The final lesson steps back and asks: against what threat model do these features matter? Key expiry, Tailnet Lock, and least privilege grants are the architectural glue that ties Serve, Funnel, and Tailscale SSH into a coherent security design. L10 is where you defend your choices rather than just implement them.


Part 14. Security Model Key Expiry Tailnet Lock.

The Security Model: Key Expiry, Tailnet Lock, and Architecting Trust.
Architect level: Reason rigorously about what each trust boundary actually protects, then combine key expiry, Tailnet Lock, grants, segmentation, and audit logging into a coherent security design you can defend against a real threat model.

Tier: Master Lesson handle: Produce a one page security architecture for a real org: tag taxonomy and grants policy, key expiry and re auth strategy, whether Tailnet Lock is warranted and how it's bootstrapped, plus audit/logging and ephemeral node choices, each justified against a stated threat model.

Intuition.

Think of your tailnet like a building with two separate security layers that operate independently.

The data plane is the building's walls and locks, WireGuard encryption that never involves Tailscale's servers at all. Once two nodes have exchanged keys and established a session, they talk directly. Tailscale cannot read those packets. Compromising Tailscale's infrastructure does not break this layer. WireGuard rotates session keys automatically every two minutes, providing forward secrecy even within a long running session.

The control plane is the building's front desk, the coordination server that hands out identity badges (node keys), maintains the guest list (your policy file), and broadcasts changes to everyone. This is where Tailscale, Inc. (or whoever runs your control plane) sits. A compromised or malicious control plane could in theory issue a fraudulent badge and instruct peers to trust an attacker's node. Your data would still be encrypted, but you might be encrypted talking to the wrong person.

Most Tailscale users accept this as a reasonable trust trade off. But for organizations with strong threat models, government, finance, infrastructure, that residual risk is unacceptable. Tailnet Lock is the feature that eliminates it: it makes the set of trusted node keys a locally verified, cryptographically append only log that the coordination server cannot silently modify. It shifts the trust root off the server and onto a quorum of devices you physically control.

The mental model for this lesson: layered trust boundaries, explicitly designed for an explicit threat model. You cannot architect security without first naming what you are afraid of.

What's actually happening.

The three distinct key types.

Understanding Tailscale's security requires keeping three different kinds of keys in your head simultaneously. They are not the same thing and they have very different lifecycles.

WireGuard session keys are the symmetric keys that actually encrypt your traffic. These are ephemeral, generated fresh per session using a Diffie Hellman handshake, and rotated every two minutes automatically by WireGuard's handshake protocol. They are never stored anywhere, never touch the coordination server, and are never a management concern. This is the layer that gives Tailscale its "end to end encrypted even against the coordination server" property.

Node keys (sometimes called machine keys) are X25519 key pairs that identify a device to the coordination server and to other peers. The public half is registered with the control plane during enrollment and distributed to all peers in the tailnet. These are the keys that expire. By default, node keys expire after 180 days (check the current docs, Tailscale has changed this default before and may again). When a node key expires, that node is effectively evicted from the tailnet: peers stop accepting its connections, and the human user or automation must re authenticate to get a fresh key. For non tagged personal devices, re auth means the owner clicks through a browser SSO flow. For tagged server nodes, re auth means running with a fresh auth key.

Auth keys are the one time (or limited use) tokens used during device enrollment, not for ongoing authentication. They are separate from node keys and have their own expiry (configurable at creation time). Once a device has enrolled, it holds its node key and the auth key is no longer needed. Auth key expiry is therefore about enrollment window, not about operational security.

Key expiry: the re auth forcing function.

Key expiry is a security hygiene mechanism, not a cryptographic requirement. Its purpose is to ensure that orphaned or compromised devices are periodically evicted unless someone actively re authenticates them. A node with a stolen or leaked node key cannot stay in your tailnet indefinitely, at most 180 days, after which it gets dropped.

The operational tradeoff is real: for servers and headless devices, key expiry without automation means an outage when the 180 day timer runs out and nobody notices. Tailscale addressed this with two design choices:

Tagged nodes have key expiry disabled by default. When a device authenticates with an ACL tag (e.g., ), Tailscale disables key expiry for that device automatically. The rationale: tagged devices are governed by your policy file, not by individual user identity, and they tend to be long running infrastructure. The security tradeoff is that you now rely on your policy file's access controls and on Tailscale's control plane rather than on periodic forced re auth. For high security environments, you may want to explicitly re enable expiry even for tagged nodes.

Ephemeral nodes expire on disconnection. Ephemeral auth keys create nodes that Tailscale automatically removes from the tailnet when the node disconnects. This is the right pattern for CI runners, containers, functions, and any short lived workload. The node is fully trusted while alive and leaves no orphan entry when it dies. There is no key expiry timer to manage.

Tailnet Lock: removing trust in the coordination server.

Tailnet Lock is the most architecturally significant security feature Tailscale has built. Its mechanism is worth understanding precisely.

Normally, the coordination server is authoritative: when it says "node X has public key Y, trust it," peers trust it. If Tailscale's infrastructure were compromised, or if a sufficiently privileged insider at Tailscale acted maliciously, a forged node could potentially be inserted into your tailnet.

Tailnet Lock makes this attack detectable and preventable by introducing a Tailnet Key Authority (TKA). The TKA is an append only, signed log of trusted node keys. Only a quorum of signing nodes, devices whose TKA signing keys you control, can add new entries to this log. The coordination server distributes updates to the log but cannot forge them: it does not possess the signing keys. Every node in the tailnet verifies new node key signatures against the local copy of the TKA before trusting a new peer.

The bootstrapping process matters:
You run on an already enrolled node. This generates a TKA signing key for that node and initializes the append only log. All currently enrolled nodes have their existing keys signed and included.
You designate one or more additional signing nodes with. Each signing node holds its own signing key; removing trust requires a quorum.
Once initialized, any new node that the coordination server tries to add must have its node key signed by one of the trusted signing keys. The coordination server hands out unsigned keys; signing nodes must countersign them before peers accept the new node.

The coordination server can hand out an unsigned key, but peers only trust it once a signing node countersigns it.

The practical implication: you need at least one signing node online and reachable to add new devices to the tailnet after Tailnet Lock is enabled. This is the operational cost. For most organizations, the benefit is not worth this friction. For organizations that genuinely fear supply chain compromise of their coordination provider, or who operate under regulatory frameworks requiring it, Tailnet Lock is the right answer.

Signing keys are never transmitted to the coordination server. They live only on the signing nodes themselves. This is the property that makes the attack impossible, not just detectable.

The grants model: policy as explicit access declarations.

Lessons 6 covered grants in depth; here we treat them from a security architecture perspective.

The old ACL model specified traffic rules: "source can reach destination on port." Grants are more expressive and more aligned with least privilege thinking: "source is granted specific named capabilities toward destination." A node is only allowed to do what it is explicitly granted, the default is deny all.

For security architecture, grants are important for three reasons:

They survive personnel changes. A grant from to on port 5432 does not break when engineers join or leave. A grant from a specific user's device to a database becomes stale and creates both security gaps and support burden.

They encode intent explicitly. A grant that says documents not just what is permitted but why: the monitoring system needs to scrape metrics. This is auditable and reviewable.

They enable incremental least privilege. You can start broad (a single tag for all internal nodes) and refine toward strict segmentation as you understand your access patterns better. Grants let you tighten over time without rewriting the whole policy.

Audit logging: two distinct surfaces.

Tailscale provides two separate logging surfaces with different purposes:

Configuration audit logs record who changed what in the tailnet configuration: policy file edits, node approvals, key expiry changes, admin console actions. These logs are for governance, "who approved that server?" or "when did the ACL change that opened port 22?" Configuration audit logs are available on higher tier plans; check current docs for plan availability.

Network flow logs record which node communicated with which other node, on what protocol and port, for how long, and how much data transferred. These logs capture the fact of communication, not the content (Tailscale cannot see content, as covered above). Network flow logs retain data for approximately 30 days as of current documentation; verify this against current Tailscale docs for your plan. Flow logs are available on Premium and Enterprise plans and require Tailscale v1.34 or later on the nodes generating telemetry. As of recent releases, Tailscale enriches flow log entries with actor context, user identity, device name, so you can answer "who sent this traffic" not just "what IP."

Both logs can be streamed to external SIEM systems (Datadog, Panther, Splunk, etc.) via Tailscale's log streaming feature. For any organization with a security team, streaming to a SIEM is the right approach: it gives you durable retention, alerting, and correlation with other log sources.

Managed vs. self hosted: where the trust sits.

The coordination server is the central trust anchor for your tailnet. Two options:

Managed Tailscale means you trust Tailscale, Inc. They operate a globally distributed, highly available control plane with SOC 2 compliance, a security disclosure process, and a bug bounty program. Their infrastructure team handles availability, patching, and incident response. The implicit risk: Tailscale employees with sufficient access could (in theory, absent Tailnet Lock) manipulate your tailnet's node registry. For the vast majority of organizations, this is an acceptable risk, the operational benefits far outweigh it.

Self hosted (e.g., Headscale) means you operate your own coordination server. Headscale is an open source compatible implementation. You own the data, the availability, and the security posture of the control plane. The cost: you now need to patch it, back it up, secure it against intrusion, and manage its availability. A single node Headscale instance is a single point of failure and a high value target. For organizations with the operational maturity to run infrastructure at this level, and regulatory requirements demanding it, self hosting is viable. For everyone else, the risk of a poorly operated self hosted server exceeds the risk of trusting Tailscale's managed offering.

The honest framing: self hosting moves the control plane risk from "trust the vendor" to "trust yourself to operate infrastructure securely." Neither is inherently better; it depends on your threat model and operational capability.

The workflow (copy this).

This workflow walks you through producing the security architecture artifact. Do each step in sequence; the decisions compound.

1. Write your threat model first (15 minutes)

Before touching any Tailscale settings, write down three things:
Who are your adversaries? (Opportunistic attackers? Nation state? Malicious insider? Vendor compromise?)
What are your crown jewels? (Production databases? Customer PII? Source code? Financial systems?)
What is the blast radius you can accept if one node is fully compromised?

This document drives every subsequent decision. Without it, you are guessing.

2. Design your tag taxonomy

Map every class of machine in your infrastructure to a tag. Rules:
Tags describe function and trust level, not team ownership.
Use a two level hierarchy: (e.g., ).
Humans get user based access, not tags. Tags are for machines.
CI/CD gets its own tag and ephemeral auth keys; it should never share a tag with long lived infrastructure.

3. Write your grants policy

Open your tailnet policy file and draft grants for each tag pair that needs to communicate. Start from deny all and add only what is necessary. Example skeleton:

4. Decide key expiry per device class

5. Evaluate Tailnet Lock

Answer these questions honestly:
Do you have a credible threat model that includes compromise of a cloud vendor's coordination infrastructure? (Most organizations: no.)
Do you have regulatory requirements that mandate it?
Do you have the operational maturity to manage signing nodes, ensuring they are available when adding devices, backed up, and never all on the same blast radius?

If all three answers are yes, proceed with Tailnet Lock. If not, document the reasoning and revisit annually.

To enable Tailnet Lock (once you have decided it is warranted):

Keep signing node credentials in separate physical locations. Losing all signing nodes while Tailnet Lock is enabled is a hard recovery scenario.

6. Configure audit logging and flow logs

In the admin console:
Enable configuration audit logging (records who changed what).
Enable network flow logs for production nodes (records who talked to whom).
Configure log streaming to your SIEM or log aggregation system.

Write one alert rule immediately: notify when any policy file change occurs outside your change management window. This is your canary for unauthorized access to the control plane.

7. Review and version control your policy file

Store your policy file in a private git repository. Set up a CI check using (or the equivalent in your tool) before merging changes. Require a second approver for any change that broadens access (adding grants). Require no approval for changes that narrow access (removing grants). This asymmetry encodes the principle of least privilege into your engineering process, not just your config.

Produce the artifact.

Fill in this one page security architecture template for your organization. It is the concrete deliverable of this lesson.

Pitfalls.

Pitfall: Treating "disable key expiry" as a free action.
Many operators disable key expiry on all servers to avoid re auth disruptions and then forget about it entirely. Disabled expiry means a compromised server node stays in your tailnet indefinitely unless you notice and manually revoke it. Compensate by scheduling monthly node audits and by enabling flow log alerts for anomalous traffic patterns.

Pitfall: One signing node for Tailnet Lock.
Initializing Tailnet Lock with a single signing node is tempting (simpler) but dangerous. If that node is lost, stolen, or destroyed, and you have no other signing node, you cannot add any new nodes to your tailnet. Always bootstrap with at least two signing nodes on different physical machines in different physical locations.

Pitfall: Using user based grants for servers.
Writing works but creates fragile policy: the rule breaks or becomes stale when Alice leaves, changes roles, or her account is renamed. Always use tags for machines to machine grants. Use user identity only for human to machine access (and prefer Tailscale SSH with access rules for that).

Pitfall: CI runners sharing a tag with long lived servers.
If your CI runner and your API server both have, a grant that gives access to your database also gives every CI runner full database access. CI environments are high blast radius: secrets are shared across many builds, many contributors trigger them. Give CI runners their own tag with the minimum necessary access.

Pitfall: Confusing auth key expiry with node key expiry.
These are different timers. An auth key with a 24 hour expiry means you have 24 hours to enroll a device; after that, you cannot use that auth key to enroll more devices. It says nothing about when the already enrolled device's node key expires. Operators sometimes set a short auth key expiry thinking they have created a short lived node, they have not.

Pitfall: Ignoring the data plane / control plane distinction in incident response.
If you suspect your Tailscale admin account is compromised, the attacker cannot decrypt historical WireGuard traffic, that traffic is encrypted with per session keys that are gone. What they can do is add new nodes to your tailnet or change your policy file. Your incident response should focus on: rotate admin credentials, review audit logs for policy changes, audit enrolled nodes for unknown devices. Do not conflate "Tailscale account compromised" with "network traffic exposed."

Pitfall: No SIEM integration for flow logs.
Flow logs stored only in Tailscale's 30 day retention window disappear if you need to investigate an incident that started 45 days ago. Set up log streaming to a destination with retention that matches your incident response SLA. This is a day one configuration, not a future improvement.

Pitfall: Policy file not in version control.
The tailnet policy file is code. It controls who can reach what in your entire infrastructure. Not having it in git, with change history, code review, and CI validation, is the same as not having version control for your infrastructure provisioning code. Put it in a private repository, require pull request review for changes that broaden access, and run in CI.

Terms used.

Node key, The X25519 key pair that identifies a Tailscale enrolled device. Registered with the coordination server during enrollment; distributed to peers for session establishment. Subject to expiry policy.

Auth key, A one time or limited use enrollment token used to authenticate a new device during initial enrollment. Distinct from the node key the device holds after enrollment.

Key expiry, The policy that causes node keys to expire after a configured duration (default 180 days). Forces periodic re authentication as a security hygiene measure. Disabled by default for tagged nodes.

Ephemeral node, A node enrolled with an ephemeral auth key that Tailscale automatically removes from the tailnet when the node disconnects. Appropriate for short lived workloads like CI runners and containers.

Tailnet Key Authority (TKA), The append only, cryptographically signed log that forms the basis of Tailnet Lock. Records which node keys are trusted. Locally verified by all nodes; cannot be forged by the coordination server.

Tailnet Lock, The feature that requires new node keys to be countersigned by trusted signing nodes before peers will accept them. Eliminates the ability of a compromised coordination server to insert fraudulent nodes.

Signing node, A device that holds a TKA signing key, granting it the authority to countersign new node keys when Tailnet Lock is enabled.

WireGuard session key, The ephemeral symmetric key used to encrypt actual data plane traffic. Generated fresh per session via Diffie Hellman; rotated every two minutes automatically. Never stored, never transmitted to the coordination server.

Configuration audit log, Records who changed what in tailnet configuration (policy file edits, node approvals, admin actions). For governance and compliance.

Network flow log, Records which node communicated with which other node, on what protocol and port. Does not capture traffic content. For security monitoring and incident investigation.

Log streaming, Tailscale's feature for forwarding audit and flow logs to external SIEM or log aggregation systems in real time.

Grant, An explicit access declaration in the tailnet policy file: "source is permitted to reach destination with this capability." The recommended model over legacy ACLs; more expressive and still receiving new features.

HuJSON, Human JSON; standard JSON extended with comments and trailing commas. The format for Tailscale's policy file.

Headscale, An open source, self hosted implementation of the Tailscale coordination server. Shifts the control plane trust boundary from Tailscale, Inc. to the operator.

Control plane, The coordination infrastructure (Tailscale's servers, or Headscale) responsible for identity, key distribution, and policy. Distinct from the data plane.

Data plane, The WireGuard encrypted peer to peer traffic between nodes. End to end encrypted; the coordination server cannot see it.

Threat model, An explicit statement of which adversaries you consider credible, what assets you are protecting, and what level of harm is acceptable if a control fails. The starting point for any security architecture.

Going deeper.

This lesson completes the Tailscale curriculum, but the security model it introduces connects outward to several adjacent domains:

Zero trust network architecture (ZTNA), Tailscale's grant model is one implementation of zero trust principles. The canonical NIST SP 800 207 document formalizes the broader framework; reading it will help you evaluate Tailscale's design against the standard and identify gaps.

WireGuard's cryptographic design, The handshake protocol that gives Tailscale its forward secrecy is specified in the WireGuard whitepaper (Jason Donenfeld, 2017). Understanding the Noise Protocol Framework that WireGuard is built on will give you a precise account of what "key rotation every two minutes" actually means and what threat it mitigates.

Supply chain security and SLSA, Tailnet Lock addresses one supply chain scenario (coordination server compromise). The broader question of how you verify that the Tailscale client binary on your nodes has not been tampered with is addressed by supply chain frameworks like SLSA (Supply chain Levels for Software Artifacts). The two problems compose.

SIEM and log correlation, Network flow logs become powerful when correlated with application logs, authentication logs, and cloud audit trails. Building effective detection rules requires understanding both what Tailscale's logs contain and how your SIEM's detection logic works.

Headscale operational security, If you have decided self hosted is the right choice, the next study area is operating the Headscale control server itself: hardening the host, TLS certificate management, database backup, and incident response for the coordination server itself becoming the attack surface.

The ten rungs of this guide have taken you from "what is a tailnet" to "how do I design one I can defend." The leap from rung ten to real world competence is practice: stand up a test tailnet, write a policy file, enable Tailnet Lock in a lab environment, trigger a key expiry, watch the flow logs. Security architecture that you have only read about is architecture you do not yet trust. Go break things safely.

Sources consulted while writing this lesson:
Key expiry Tailscale Docs
Tagged Nodes No Longer Require Key Renewal
Tailnet Lock Tailscale Docs
Tailnet Lock white paper Tailscale Docs
Tailnet Lock is generally available
Network flow logs Tailscale Docs
Configuration audit logging Tailscale Docs
Log streaming Tailscale Docs
Grants Tailscale Docs
Grants vs. ACLs Tailscale Docs
Auth keys Tailscale Docs
Key Management Characteristics in the Tailscale Control Protocol


Part 15. Debug.

Tailscale, Mesh VPN: Debugging at Staff Level.
How a tailnet actually breaks, the order you look at things, and when you stop root causing and stabilize instead.

Debugging Tailscale is unusual because the system is designed to hide its own failures. A connection that can't go direct silently falls back to a relay and keeps working; a policy that denies a port drops packets with no error; an expired key looks identical to a network outage. The friendliness that makes Tailscale a joy to run makes it a liar to debug. The staff level discipline is to stop trusting the "it mostly works" surface and instead ask, layer by layer, which specific machine believes what, because a tailnet failure is almost always a disagreement between the local daemon, the coordination server, and the network in between. Read this alongside./tools.md, which covers the instruments; this page covers the judgment.

How this layer fails.

Tailnet failures cluster into a handful of characteristic shapes. Naming them is half the battle, because each one has a different home layer and mistaking one for another is the dominant time sink:
Identity/key expiry failures. A node's key expires (default 180 days) or a user is revoked at the IdP, and the node drops off the tailnet. This looks exactly like a network outage, the peer is simply "gone", but no amount of NAT debugging will fix it. This is the single most misdiagnosed Tailscale failure.
Authorization failures (deny by default bites). The network path is perfect, the peer is online and direct, but a grant/ACL rule silently drops the packets. There is no error, no rejection, just a connection that hangs or times out. Because the tailnet denies by default, most "can't connect" incidents are actually this.
NAT traversal degradation. The connection works but only through a DERP relay because direct hole punching failed (symmetric NAT, filtered UDP, no port mapping). Symptom: it works but it's slow, or throughput is capped. The system deliberately masks this by staying functional, so it's easy to miss until someone complains about latency.
Route/approval failures. A subnet router advertises a CIDR but an admin never approved it, so the route is invisible on the wire, reachable from nowhere, with everything looking configured. Or two subnet routers advertise overlapping ranges and traffic goes to the wrong site.
DNS/name resolution failures. MagicDNS is off, a split DNS rule misroutes an internal domain, or an exit node redirected the resolver, so names fail while the underlying 100.x connectivity is completely fine. Classically misread as "the network is down."
Control plane / coordination failures. Rare, but when the coordination server can't be reached, new key exchanges and policy pushes stall even though existing WireGuard sessions keep flowing, producing the eerie state where established connections work but nothing new can be set up.

The triage sequence, the first fifteen minutes.

Order matters here because each check is cheap to expensive and rules out an entire failure class before you spend effort on the next. Do them in this order and resist the urge to jump ahead to the exciting NAT theory, and look at key expiry first. Ten seconds, and it eliminates the most misdiagnosed failure class outright. Is the peer even online? Is any key expired? Is the path direct or relayed? You are reading the whole board to see which row is anomalous relative to the others. An expired key ends the investigation here, re auth and move on.
Establish the layer with. This is the fork in the road. No replies at all becomes reachability or authorization problem, go to step 3. Replies, but stuck on a relay becomes NAT traversal problem, skip to step 4. You run this before anything else expensive because it cleanly splits "can't connect" from "connects but degraded," and those are entirely different investigations.
If no replies: check the console, policy and route approval, in that order. Because deny by default makes authorization the likeliest culprit, confirm the grant/ACL actually permits this source becomes destination becomes port. If the target sits behind a subnet router, confirm the route was approved, not merely advertised. This is where most "can't connect" incidents actually resolve.
If relayed: netcheck on both ends. Get the NAT type, UDP usability, and port mapping support for each side. Direct connection needs at least one punchable side; two symmetric NATs is a known dead end. This names the cause of the relay that ping only reported as a symptom.
Only now, DNS. If the complaint was name shaped, confirm you can reach the target by its 100.x address. IP works but name doesn't becomes it's MagicDNS/split DNS/exit node resolver, never the mesh.

The logic of the order: identity (free) becomes layer split (cheap) becomes authorization (likely) becomes network cause (expensive) becomes naming (orthogonal). You never run netcheck before status, because a two second key expiry check can save you a twenty minute NAT expedition that was never going to find anything.

Localizing the fault, cutting the search space in half.

A tailnet has three axes of "where": which node, which layer (identity / policy / network / DNS), and which direction (A becomes B vs. B becomes A). Effective bisection cuts along whichever axis the symptom exposes cheapest:
Bisect by node, using status as a differential. If one peer is relayed or unreachable while its LAN mates are direct and fine, the fault is that node or its specific path, not your daemon, not the tailnet. Conversely, if every peer went bad at once, suspect the local node's network or its control plane connection, not each peer individually. One glance at collapses "is it me or them?" immediately.
Bisect by layer with the ping/netcheck fork. returning nothing vs. returning but relayed is a clean cut between the authorization/reachability half of the world and the NAT half. You never debug both halves at once; the fork tells you which half to enter.
Bisect by direction. NAT traversal is asymmetric, run and netcheck from both endpoints. The side behind the more restrictive NAT usually tells the revealing story, and comparing directions localizes blame to one node's network in a single comparison.
Bisect authorization by shrinking the path, not the rule. When policy is suspect, don't stare at the rules, write an ACL tests assertion for the exact failing source becomes dest becomes port and push it. A failing test proves it's policy and pins the offending rule; a passing test exonerates policy entirely and sends you back to the network layer. You've halved the search space with a provable fact instead of a guess.
Bisect time with logs. For "it worked yesterday," the network flow log for that source/destination pair across the failure window converts a vague regression into a timestamp you can line up against policy pushes, key expiry events, and relay changes.

The hard bugs.

These are the ones that eat afternoons. Each has a signature and a way a staff engineer corners it:
The silent relay downgrade (the throughput heisenbug). Everything works, but one path quietly fell back to DERP and never upgraded to direct, so throughput is capped and latency is up, and it's intermittent because whether hole punching succeeds depends on NAT state that changes over time. Cornering it: stop trusting a snapshot. Let run for several seconds to watch whether the path upgrades, and diff netcheck against your healthy baseline to catch a router that silently disabled UPnP or tightened UDP. The bug hides in a system that's still "working," so you must measure how it works, not whether.
The expired key wearing a network costume. A critical node vanishes and every instinct says "network." Hours later you discover the node key hit its 180 day expiry. Cornering it: this is why key expiry is step one of triage. Preempt it entirely by tracking expiry dates for load bearing nodes and deciding deliberately between tagged identities (expiry disabled by default) and user identities for infrastructure, verify the current default in the console rather than assuming.
The advertised but unapproved route. A subnet router is configured perfectly, the CIDR is advertised, the config review passes, and traffic reaches nothing, because no admin ever clicked approve. Cornering it: whenever a route "works from nowhere," check approval in the console before touching any node. Advertised ≠ approved is invisible from the CLI and burns people who trust the node side config.
The overlapping subnet collision (prod only, multi site). Two sites each advertise, say, and traffic silently goes to the wrong site, a bug that only appears once both sites are live, so it never shows in a single site test. Cornering it: this is exactly what the 4via6 feature exists to resolve (via; consult current docs for syntax and version requirements). The staff move is to design the tag/route taxonomy to avoid overlap up front, because debugging it live means chasing packets that go to a plausible but wrong destination.
The exit node DNS surprise. A user selects an exit node and suddenly internal names stop resolving, because DNS queries now follow the exit node's resolver, not the local one. It looks like the internal network broke. Cornering it: correlate the failure with exit node selection. If names break exactly when an exit node is active and recover when it's off, the resolver shift is your culprit, and the fix is a split DNS rule so internal domains resolve locally regardless of egress.
The control plane split brain. The coordination server is unreachable, so existing WireGuard sessions keep flowing while new connections and policy pushes silently stall, an eerie half working state where the tailnet is simultaneously up and down. Cornering it: the tell is "old connections fine, new ones dead, policy edits not taking effect." Confirm control plane reachability before you debug any individual peer, because every per peer theory will be a dead end while the coordinator is dark.

False trails.

These symptoms reliably send people to the wrong layer. Recognizing them is pure time saved:
"The peer is gone, so the network's down." Far more often it's an expired key or an IdP revocation, an identity failure, not a network one. Check key expiry before you touch NAT.
"It's slow, so it's Tailscale/WireGuard overhead." Slowness is almost always a relayed path that should be direct, or a distant DERP region, a NAT traversal fix, not an inherent overhead fact. will show the relay.
"The route is configured, so routing is fine." Advertised routes do nothing until approved, and overlapping routes go to the wrong place. Configuration correctness is not on the wire reachability.
"The name won't resolve, so the mesh is broken." Reach the target by 100.x first. If the IP works, it's DNS (MagicDNS off, a split DNS rule, or an exit node resolver shift), the mesh is fine.
"Traffic is blocked, so it's a firewall / NAT problem." On a deny by default network, a blocked connection with a healthy path is almost always a grant/ACL denial. Prove it with an ACL tests assertion before you go hunting for firewall rules.
"The control server is compromised, so my traffic is exposed." The coordination server distributes public keys but never holds the material to decrypt data plane traffic (see control plane vs. data plane). A compromised coordinator can inject misleading key material, the threat Tailnet Lock defends against, but it cannot read existing sessions. Aim the response at the real risk.

When to stop debugging.

Root cause is a luxury; availability is the obligation. A staff engineer stops root causing and stabilizes when the blast radius is growing faster than understanding is, or when a known good state is one action away. The judgment calls:
Mitigate first when a safe fallback exists. If a path degraded to a relay and users are hurting, accept the relay (it works, just slower) and root cause the direct connection failure afterward, the relay is the mitigation Tailscale built in. Don't hold an outage open chasing a direct path when a functional relayed one is already carrying traffic.
Roll back first when a change preceded the break. If connectivity died right after a policy push, revert the policy before diagnosing which rule did it. The tailnet policy file is version controlled and testable; restoring the last good version is fast and safe, and you can bisect the bad rule in a tests block at leisure once service is restored. A deny by default network makes policy your highest frequency outage source, so "roll back the policy" is your most reliable stabilization move.
Re auth first when a node is simply gone. If a key expired, re authenticate the node to restore service now; investigate why expiry surprised you (missing tracking, wrong identity type) after the node is back.
Preserve evidence while you stabilize. Before you roll back or re auth, capture the state that's about to vanish: save the current and netcheck output, note the timestamps, and, because flow and audit logs are retrospective, confirm they're on and pull the relevant window. The mitigation destroys the live symptom; the logs and captured output are what let you finish the root cause tomorrow without having to reproduce the outage. If flow logging was off during the incident, record that gap as the first fix so the next incident is diagnosable.

The rule of thumb: if you can name a fast, safe, reversible path back to working, take it, then debug from safety. Tailscale hands you two of those on a plate, relay fallback and version controlled policy, so the stabilize first move is usually right there.

See also./tools.md, the instruments: status, ping, netcheck, the console, policy tests, and logs./concepts.md, the CONCEPTS ladder these failures map onto, rung by rung./incident response/ index.md, the general discipline of running an incident: mitigate first, evidence, comms./debugging/ index.md, systematic debugging technique independent of domain./dns/ index.md, deeper on the resolution failures behind the MagicDNS and split DNS false trails.


Part 16. Tools.

Tailscale, Mesh VPN: Tools.
The staff engineer's instrument panel for a tailnet, what each tool sees, what it's blind to, and what to wire up before the pager goes off.

Tailscale hides an enormous amount of machinery, NAT hole punching, key distribution, policy evaluation, relay fallback, behind a handful of commands that mostly "just work." That's a gift right up until something doesn't work, and then the friendliness becomes fog. This page is the panel you learn to read so the fog lifts fast. The reflex to build is: before you form a theory about a tailnet, ask each instrument what it actually observes, and never let one tool's silence stand in for another tool's answer. The single most common Tailscale mistake is trusting the local daemon's view of the world when the truth lives in the coordination server, or vice versa (see control plane vs. data plane).

The toolbox at a glance.

Core tools, deeply., the dashboard you read first.

What it is. A snapshot of your node's view of the whole tailnet: every peer's name, its 100.x address, OS, online/offline state, whether the current path to it is direct or via a DERP relay, and warnings like an expired node key. It is the cheapest, fastest orientation you have.

How a staff engineer actually uses it. Not as "is my VPN up?" but as a differential instrument. You read the whole board and ask which rows are anomalous relative to each other. If one peer shows while every other peer on the same LAN shows direct, the problem is peer specific, not node wide, that immediately rules out "my daemon is broken" and points at that one path's NAT/firewall situation. The tutorial reads status once; the staff engineer reads it repeatedly and watches what changes, because a tailnet is a living system that upgrades relayed connections to direct in the background (see NAT traversal & DERP).

Power move. Scan the whole board for key expiry before you debug connectivity at all. A node whose key has expired is not a networking problem, it's an identity problem wearing a networking costume, and no amount of netcheck will fix it. Catching an expired key in the first ten seconds saves you from an hour of chasing NAT ghosts.

Blind spot. status reports your node's opinion. It cannot tell you what the coordination server believes, whether a route was approved in the console, or whether a grant/ACL rule is silently dropping the packets. A peer can show "online, direct" and still be unreachable because policy denies the port. Status sees reachability, not authorization., the truth about one path.

What it is. A Tailscale aware ping that reports not just latency but how the packet got there: through DERP or as a direct WireGuard connection. Crucially, it shows the path evolving, the classic output is a first reply via a relay, then subsequent replies going direct as hole punching succeeds.

How a staff engineer actually uses it. As the tool that distinguishes "can't connect at all" from "connects, but only relayed." Those are completely different bugs. If never returns anything, you have a reachability or policy failure, go to the console and netcheck. If it returns but stays on the relay and never upgrades to direct, you have a NAT traversal failure, the nodes can talk, but something (symmetric NAT, a firewall blocking UDP, no port mapping) is preventing the direct upgrade. Staff engineers let run for several seconds specifically to watch whether the upgrade happens, because a snapshot lies about a system that's mid negotiation.

Power move. Run it from both ends of the troubled pair. NAT traversal is asymmetric: the side behind the more restrictive NAT often tells the more revealing story, and comparing the two directions frequently localizes the blame to one node's network in a single step.

Blind spot. It tells you the shape of the path (direct vs. relay) but not the cause of a bad shape. "Relayed" is a symptom; won't name the NAT type or the blocked port. For the why, you need netcheck., the environment report.

What it is. A diagnostic of the network conditions around a single node: NAT type, whether UDP works, whether IPv6 is available, port mapping protocol support (UPnP IGD / NAT PMP / PCP), and latency to each DERP region so you can see which relay a node will fall back to.

How a staff engineer actually uses it. As the explainer for a that's stuck on a relay. ping says "relayed"; netcheck says "because this node is behind a hard/symmetric NAT with UDP filtered and no port mapping available." That sentence is the difference between an actionable fix (open a UDP port, enable UPnP on the router, move the node) and helpless shrugging. Run it on both endpoints, a direct connection needs at least one side to be punchable, so two symmetric NATs facing each other is a known dead end that only netcheck on both ends reveals.

Power move. Capture a netcheck baseline from your important nodes while everything is healthy and keep it. NAT type and port mapping support are properties of the site's network gear, and when they silently change (a router firmware update disables UPnP, a firewall tightens), the diff against your baseline is the fastest possible root cause.

Blind spot. It describes the local network environment, not the peer's, and not the policy layer. A perfect netcheck on both ends with traffic still blocked means the fault is in ACLs/grants or key expiry, not the network, go to the console.

The admin console, the control plane's version of the truth.

What it is. The web view of everything the coordination server knows: the device list with tags and key expiry dates, advertised and pending routes awaiting approval, the tailnet policy file, device approval queue, and the identity binding for every node.

How a staff engineer actually uses it. As the authority that settles disputes between local tools and reality. shows a peer online and direct, but the user still can't reach it? The console tells you whether policy allows the port, whether the subnet route was ever approved (advertised ≠ approved, an unapproved route is invisible on the wire), and whether the device is even the identity you think it is. The console is also where the slow burn failures live: a key expiry date that's about to lapse, a device that offboarding should have removed but didn't. Staff engineers treat the console as the source of truth for intent and the CLI as the source of truth for observed behavior, and reconcile the two.

Power move. When a "route works from some nodes but not others" mystery appears, check route approval and the grants/ACL scope in the console before touching any node. Nine times out of ten the route is approved but a grant only permits a subset of source tags, a policy fact no amount of node side poking will reveal.

Blind spot. The console shows intent and configuration, not live packet flow. It will happily show a beautifully approved route and a permissive grant while a symmetric NAT wall keeps two nodes on a relay. Config correct is not the same as connected.

The policy file and its tests blocks, access as code you can prove.

What it is. The tailnet policy file (HuJSON, JSON with comments and trailing commas) is the single source of truth for who may reach what, expressed as ACLs and/or grants. Its tests blocks are executable assertions that a given source may or may not reach a given destination, and they run on every policy push (see ACLs, tags, grants).

How a staff engineer actually uses it. As the instrument that turns "I think this is allowed" into "the policy engine confirms this is allowed." Because the tailnet is deny by default, most "it's blocked" incidents are policy incidents, and staring at rules by eye is how you ship the outage twice. Instead you write the intended path as a tests assertion, push, and let the engine adjudicate. The staff move is to add a tests block for the exact path in the incident, encoding the bug as a failing test, then edit the grant until the test passes, so the fix is proven, not hoped.

Power move. Keep a standing library of tests for your load bearing paths (web becomes db on the one allowed port, CI becomes prod denied, etc.). Every policy edit then runs your entire regression suite for free, and a well meaning rule change that would have quietly opened to fails the push instead of leaking to production.

Blind spot. tests prove authorization intent. They say nothing about whether the two nodes can physically form a path, whether MagicDNS resolves the name, or whether a key has expired. A passing test and a dead connection means the fault is below the policy layer.

Flow logs, audit logs, and, depth when you need it.

What they are. Network flow logs record which connections actually occurred; audit logs record who changed policy, keys, and devices. exposes the daemon's raw internals, endpoint lists, the DERP map, current prefs, connectivity guts, the stuff the friendly commands summarize away.

How a staff engineer actually uses them. Flow and audit logs answer the two questions the live tools can't: what happened when I wasn't looking and who changed the thing that broke. "It worked yesterday" is a log query, not a live debug. subcommands are the escalation path when status/ping/netcheck have given all they have and you need the unsummarized state, but you reach for them last precisely because they're verbose and easy to misread. ( is also the mechanism behind the 4via6 overlapping subnet feature, see subnet routers & exit nodes; check current docs for exact syntax rather than guessing it.)

Power move. For any hard to reproduce path failure, pull the flow log for that source/destination pair across the failure window, it turns "sometimes it drops" into a timestamped pattern you can correlate against key expiry events, policy pushes, and relay changes.

Blind spot. Logs are retrospective and depend entirely on your having enabled and retained them before the incident. If flow logging was off, the connection that broke everything is simply gone. That is exactly why the next section exists.

Choosing under pressure.
"Node A can't reach node B at all." Start with on A (is B online? key expired?). If B looks fine, run, no replies means reachability/policy, so go to the console and check the grant/ACL for that port and whether B's route (if it's behind a subnet router) is approved. Replies that stay relayed means NAT: run netcheck on both ends.
"It connects but it's slow." This is almost always a relayed path that never upgraded to direct. to confirm relay, then netcheck on both ends to find the NAT/firewall/UDP reason, then make one concrete network change (open UDP, enable port mapping, or accept a Peer Relay if available).
"Some users can reach the service, others can't." This is a policy or route approval fault, not a network fault. Go straight to the console and the policy file: compare the working and broken users' tags/identities against the grant's source scope, and confirm the subnet route is approved. Encode the broken path as a tests assertion and fix until it passes.
"A name won't resolve ( or an internal domain)." This is MagicDNS/split DNS, not connectivity (see MagicDNS). Confirm you can reach the target by its 100.x address first, if the IP works and the name doesn't, the fault is DNS config (MagicDNS disabled, a split DNS rule, or an exit node redirecting your resolver), not the mesh.

The through line: let the symptom pick the layer. Reachability failures live in ping/netcheck; authorization failures live in the console/policy; name failures live in DNS; identity failures live in key expiry. Reaching for the wrong layer's tool is how a fifteen minute fix becomes an afternoon.

Setup that pays rent.

The incident is not the time to add logging. Wire these up while things are calm, because every one of them converts a future outage from guesswork into a lookup:
Turn on network flow logs and audit logging now. Retrospective questions ("what changed?", "when did this path last work?") are unanswerable without them, and you cannot retroactively log a connection that already failed. This is the single highest leverage pre instrumentation move.
Capture and store a netcheck baseline for every load bearing node. NAT type and port mapping support are site properties that drift silently; a baseline turns "why did this go relayed?" into a one line diff.
Build a tests block for every path you care about, before you need it. A deny by default network means policy edits are your most frequent outage source; a standing regression suite of ACL tests makes every push prove it didn't break a load bearing path.
Make key expiry visible, not surprising. Node keys expire (default 180 days; see the security model); a key lapse looks exactly like a connectivity failure and wastes hours if you don't expect it. Track expiry dates for critical nodes and decide deliberately which infrastructure should use tagged identities (whose expiry is disabled by default) versus user identities, verify the current default in the admin console rather than trusting memory.
Give critical services stable MagicDNS names and provision their HTTPS certs ahead of time. Reaching things by name, and having Serve/Funnel certs already valid, removes a whole class of "it's the DNS / it's the cert" confusion from future incidents (see Serve, Funnel, Tailscale SSH).
Prefer ephemeral keys for CI and containers. Short lived workloads that self remove on disconnect keep your device list honest, so stays a signal instead of a graveyard of dead runners you have to mentally filter every time you debug.

The debugging playbook, how to actually run an incident with these instruments, is in./debug.md.


Part 17. Dictionary.

Tailscale, Mesh VPN: Dictionary.

Exhaustive, alphabetically sorted glossary of Tailscale terminology. Every term is defined plainly in 1, 3 sentences, with a brief example where it adds clarity. Precise limits and pricing are omitted where they change frequently, check current Tailscale docs for exact figures.

A.

ACL (Access Control List)
A legacy rule format in the tailnet policy file that specifies which sources can reach which destinations on which ports. Tailscale is migrating away from acls toward grants, which carry application layer permissions too; ACLs will receive no new features. Example: an ACL entry might allow to reach on TCP 22.

ACL tests
Assertions written inside the tailnet policy file under the tests key that verify your access rules behave as intended before they are applied. Each test names a source, destination, and port, and declares whether the connection should be allowed or denied. Running the admin console's policy editor evaluates these tests automatically.

Advertise routes
The act of a subnet router announcing one or more IP prefixes (e.g., ) to the coordination server so that other tailnet nodes can reach those subnets through it. A node advertises routes with, but an admin must then approve the routes before traffic flows.

Auth key
A pre generated token that lets a device join a tailnet without an interactive SSO login. Auth keys are useful for headless servers, CI runners, and containers. A key can be one time or reusable, ephemeral or persistent, and optionally pre authorized.

Autogroup
A built in, automatically maintained set of nodes that Tailscale manages based on system state rather than manual membership. Examples: (all human identity nodes), (all tagged nodes), (each node relative to itself), (used to route traffic to exit nodes / app connectors). Autogroups appear in src and dst fields of grants.

autogroup:member
The autogroup containing every node authenticated by a human SSO identity in the tailnet. Using as a grant source grants access to all interactive users. Contrast with, which contains only tag authenticated (non human) nodes.

autogroup:tagged
The autogroup containing every node that carries at least one Tailscale tag, meaning it authenticated via an auth key rather than a human identity. Tagged nodes are typically servers or automated workloads.

C.

CGNAT range (100.64.0.0/10)
The IPv4 address block reserved by RFC 6598 for carrier grade NAT, which Tailscale reuses for stable tailnet addresses (e.g., ). Every device in a tailnet receives a unique address from this range, called its Tailscale IP or "MagicIP." ISP or corporate networks that also use this block can create routing conflicts; the Tailscale docs cover mitigation steps.

Check mode
A Tailscale SSH policy option that requires a user to re authenticate (via SSO) before a session is established, even if they are already logged in to the tailnet. It is commonly applied to sensitive connections such as root logins or connections to production servers. Check mode is distinct from a blanket block, the connection is permitted, but only after fresh proof of identity.

Coordination server
The central Tailscale cloud service (at controlplane.tailscale.com) that acts as a rendezvous point for key exchange and network map distribution. It stores each node's public key and IP assignment and pushes updated network maps to all peers; it never sees the plaintext content of traffic. The open source alternative is Headscale.

Control plane
The out of band management layer responsible for authentication, key distribution, policy enforcement, and network map updates. In Tailscale, the control plane is the coordination server. It is strictly separated from the data plane, control plane traffic is TLS encrypted HTTPS, while data plane traffic is WireGuard encrypted UDP.

D.

Data plane
The layer that carries actual user traffic between nodes, implemented using WireGuard tunnels running directly between peers (or via DERP relays as a fallback). The data plane operates independently of the coordination server once keys have been distributed; nodes can continue to communicate even if the coordination server is temporarily unreachable.

Deny by default
Tailscale's baseline security posture: unless a grant (or ACL rule) explicitly permits a connection, it is denied. A freshly created tailnet with an empty grants or acls array blocks all inter node traffic. This mirrors zero trust principles, access must be explicitly granted, not assumed.

DERP relay (Designated Encrypted Relay for Packets)
A globally distributed set of Tailscale operated (or self hosted) relay servers that forward encrypted WireGuard packets between nodes that cannot establish a direct connection. All connections start through DERP while NAT traversal is attempted; most upgrade to direct connections within seconds. The relay never decrypts traffic because WireGuard keys are not shared with it.

Device approval
An admin setting that requires an administrator to explicitly approve each new node before it can join the tailnet, even if the user authenticated successfully. Pre authorized auth keys bypass this gate for automated workloads. When device approval is off, any authenticated user can add nodes freely.

Direct vs. relayed connection
The two modes in which a Tailscale node pair can communicate. A direct connection uses a WireGuard tunnel sent as UDP straight between the two peers' public endpoints, discovered via STUN/disco. A relayed connection forwards packets through a peer relay or DERP server when a direct path cannot be established due to symmetric NAT or firewall restrictions. Tailscale always prefers direct.

disco protocol
Tailscale's internal peer discovery and path selection protocol, layered on top of WireGuard and handled by magicsock. Disco messages are used to probe candidate UDP endpoints (STUN discovered, local, and previously known addresses), perform hole punching, and verify that a direct path is live. Disco packets are authenticated with node keys so they cannot be spoofed.

E.

Ephemeral node
A node created with an ephemeral auth key that is automatically removed from the tailnet shortly after it disconnects. Ephemeral nodes are ideal for containers, CI jobs, and serverless functions where persistent registration is undesirable. Because the node key does not survive a restart, each new run registers as a fresh node.

Exit node
A node configured to receive and forward all internet bound traffic from other tailnet members, effectively acting as a VPN gateway. Any tailnet device can advertise itself as an exit node; users select one with. Exit nodes are useful for routing traffic through a trusted datacenter or bypassing geographic restrictions.

F.

4via6
A Tailscale feature that resolves routing ambiguity when multiple subnet routers advertise overlapping IPv4 subnets (e.g., multiple office LANs all using ). Tailscale encodes each (site, subnet) pair as a unique IPv6 address, letting nodes address the correct physical subnet unambiguously. The name reflects "IPv4 routing via IPv6 addressing."

G.

Grant
The modern access rule primitive in the tailnet policy file, superseding the legacy acls array. A grant specifies a src (set of sources), dst (set of destinations), and ip (ports/protocols), and can additionally carry application layer attributes such as SSH permissions. Tailscale recommends using grants for all new configurations.

Group
A named, manually maintained set of user identities defined in the tailnet policy file under the groups key. Example. Groups can be used as src or dst in grants and as tag owners in tagOwners. Unlike autogroups, groups are static and must be updated manually.

H.

Headscale
An open source, self hosted reimplementation of the Tailscale coordination server. Organizations that cannot send metadata to Tailscale's cloud can run Headscale to retain control of the control plane while still using the standard Tailscale client and WireGuard data plane. Headscale is a community project, not officially supported by Tailscale Inc.

HuJSON
"Human JSON", a superset of JSON that allows single line  and block  comments and trailing commas in arrays/objects. Tailscale uses HuJSON for the tailnet policy file so administrators can annotate rules. HuJSON is valid wherever Tailscale's policy editor accepts input; it is not standard JSON.

I.

Identity provider (IdP)
An external authentication service that Tailscale delegates login to via SSO. Tailscale natively integrates with Google, Microsoft (Azure AD / Entra ID), Okta, GitHub, and OneLogin. Custom IdPs can be connected via OpenID Connect (OIDC). The IdP determines who can authenticate to the tailnet; Tailscale controls what they can access.

K.

Key expiry
The automatic invalidation of a node's authentication after a configurable period (default: 180 days). When a key expires, the node is disconnected from the tailnet until the user re authenticates. Key expiry can be disabled per device for servers via the admin console or API. It is distinct from node key rotation, which rotates the WireGuard keys themselves.

L.

Least privilege
The security principle of granting a node or user the minimum access required for their role and nothing more. In Tailscale this is enforced through granular grants, tags, and autogroups, for example, giving a CI runner only access to a specific tagged deploy target rather than the whole tailnet.

M.

MagicDNS
Tailscale's automatic DNS service that registers short, human readable hostnames for every device in the tailnet (e.g., laptop, server01). With MagicDNS enabled, devices can reach each other by name instead of 100.x IP address. MagicDNS is required for Tailscale Funnel and is the foundation for the domain.

magicsock
Tailscale's custom UDP socket abstraction that multiplexes WireGuard traffic, disco messages, and DERP relay connections over a single UDP port. magicsock continuously probes available paths and switches between direct and relayed connections transparently, without dropping live sessions. It is the core of Tailscale's NAT traversal logic.

Mesh VPN
A VPN topology in which every node can communicate directly with every other node, as opposed to a hub and spoke model where all traffic passes through a central gateway. Tailscale implements a mesh VPN by giving each pair of nodes their own WireGuard tunnel (or DERP relayed path), so traffic takes the shortest available route.

N.

NAT traversal
Techniques for establishing direct UDP connections between nodes sitting behind Network Address Translation devices, which would otherwise block unsolicited inbound packets. Tailscale uses a combination of STUN (address discovery), UPnP IGD/NAT PMP/PCP (port mapping), and disco hole punching. When all traversal attempts fail, DERP relays provide fallback connectivity.

NAT PMP (NAT Port Mapping Protocol)
An older protocol (predecessor to PCP) that allows a device to request a port mapping on a NAT router, creating a publicly reachable endpoint. Tailscale attempts NAT PMP as one of several strategies to open a direct path.

netcheck
The CLI command (and underlying diagnostic subsystem) that measures latency to all DERP servers, detects NAT type, and reports UDP reachability. The output helps diagnose why a node is stuck on a relayed connection. It is run by magicsock automatically and can be triggered manually.

Network flow logs
Structured logs of which source IP/port communicated with which destination IP/port through the tailnet, exportable to SIEM tools. Network flow logs are disabled by default and available on higher tier plans. They do not contain payload content, only metadata about connection events, supporting security monitoring and compliance auditing.

Node key
A WireGuard public/private keypair generated locally on each Tailscale device. The private key never leaves the device; the public key is uploaded to the coordination server and distributed to peers. Node keys are the cryptographic identities used to authenticate WireGuard sessions between peers.

Node key rotation
The process of generating a new WireGuard keypair on a device and publishing the new public key to the coordination server, typically triggered by re authentication. Rotation invalidates old sessions and is part of the re authentication flow when a key expires.

Noise protocol
The cryptographic handshake framework used by WireGuard (specifically the Noise IKpsk2 variant). It provides forward secrecy, mutual authentication, and resistance to replay attacks. Tailscale inherits this framework directly from WireGuard; administrators generally do not configure it directly.

O.

OIDC (OpenID Connect)
An identity layer on top of OAuth 2.0 used by Tailscale to authenticate users against custom or enterprise identity providers. Tailscale supports OIDC for organizations whose IdP is not in the native integration list. The IdP issues an ID token that Tailscale validates to grant tailnet access.

Overlay network
A virtual network built on top of an existing physical network (the underlay), providing connectivity that ignores physical topology. Tailscale's tailnet is an overlay network: nodes appear to be on the same LAN (via 100.x addresses and MagicDNS) regardless of their actual location or ISP.

P.

PCP (Port Control Protocol)
The successor to NAT PMP, allowing devices to request port mappings and IPv6 prefix assignments from a NAT/firewall. Tailscale tries PCP alongside NAT PMP and UPnP IGD when seeking a stable public endpoint for direct connections.

Peer relay
A node in the tailnet that forwards traffic between two other nodes that cannot connect directly. Peer relays are distinct from DERP servers, they are regular tailnet members (often homelab devices in well connected locations) that volunteer to relay packets. Tailscale prefers peer relays over DERP as a first fallback after a direct connection fails.

Policy file, see Tailnet policy file.

Pre authorized device
A device joining via an auth key that has the "pre authorized" flag set, which causes it to bypass device approval even when device approval is enabled for the tailnet. This is the standard pattern for automated infrastructure, the key grants pre approval so the server can join without an admin clicking "approve."

PROXY protocol
An industry standard header prepended to TCP connections so that a backend server behind a proxy (such as Tailscale Funnel or Tailscale Serve) can see the original client IP address. Tailscale Serve and Funnel support emitting the PROXY protocol header to backends that understand it.

Public/private keypair
The asymmetric cryptographic pair at the heart of each node's identity. WireGuard uses Curve25519 key pairs: the private key encrypts/decrypts locally; the public key is shared with peers to authenticate and encrypt traffic. Tailscale generates and manages these keys automatically, rotating them on re authentication.

R.

Re authentication
The process by which a node renews its tailnet membership, typically triggered by key expiry. The user logs in via SSO, a new node keypair is generated, and the new public key is distributed to peers. On servers with key expiry disabled, re authentication is not required automatically.

Route approval
An administrator action required after a subnet router advertises routes before other nodes will use those routes. This two step design (advertise then approve) prevents any node from silently hijacking routing for arbitrary subnets. Approval is done in the admin console or via the Tailscale API.

Reusable key
An auth key that can be used to authenticate multiple devices, rather than being consumed on first use. Reusable keys are common for fleet provisioning scripts. They should be treated as secrets and rotated regularly, since anyone holding the key can add nodes to the tailnet.

S.

SCIM (System for Cross domain Identity Management)
A protocol used by identity providers (such as Okta or Microsoft Entra ID) to automatically provision and deprovision users and groups in Tailscale. With SCIM enabled, adding a user in your IdP automatically grants them tailnet access; removing them revokes it. A single SCIM API key is configured per tailnet.

Session recording
A Tailscale SSH feature (available on higher tier plans) that captures an end to end encrypted record of SSH session activity (terminal I/O). Recordings are stored externally (e.g., in an S3 compatible bucket) and can be reviewed by admins for auditing. Content is encrypted so only the destination storage system can read it.

Signing node
A node that participates in Tailnet Lock by holding a network lock key and cosigning the public keys of new nodes before they are accepted into the tailnet. A tailnet must have at least one signing node active for Tailnet Lock to function. If all signing nodes are offline, no new nodes can be added until one comes back.

Site to site
A Tailscale configuration in which two or more subnets (at different physical locations or cloud VPCs) are connected by deploying subnet routers at each site. Devices on each subnet can reach devices on remote subnets without installing Tailscale on every machine. This mirrors a traditional site to site VPN without requiring static tunnels or firewall rules.

Split DNS
A DNS configuration where only certain domain suffixes are resolved by the tailnet's DNS servers, while all other queries go to the device's normal resolver. Tailscale supports split DNS so that, for example, resolves via a corporate DNS server on the tailnet, while google.com resolves via the public internet.

SSO (Single Sign On)
An authentication pattern where users log in once to a central identity provider and are granted access to multiple services, in Tailscale's case, the tailnet. Tailscale delegates all human authentication to SSO, meaning it never stores passwords itself.

STUN (Session Traversal Utilities for NAT)
A protocol (RFC 5389/8489) that lets a node discover its public IP address and port as seen from the internet, by querying a STUN server. Tailscale's magicsock uses STUN to discover candidate endpoints for direct peer to peer connections. Tailscale operates its own STUN servers at the same infrastructure as DERP.

Subnet router
A Tailscale node that acts as a gateway, advertising one or more physical subnets to the rest of the tailnet. Devices on those subnets do not need to run Tailscale themselves, they appear to tailnet peers as if they were directly connected. A single host running tailscaled with becomes a subnet router after admin approval.

T.

Tag
A label applied to a node (rather than a user identity) to describe its role, such as or. Tags are used in grants as sources or destinations, and they transfer ownership of a node from the authenticating user to the tag's owners. A tagged node does not count against a user's personal device limit and is managed through the tagOwners stanza.

Tag owner
A user or group listed in the tagOwners stanza of the tailnet policy file who is allowed to apply a specific tag to nodes. Only tag owners can create auth keys that produce nodes with that tag. Example: means only members of can issue keys that tag nodes as.

tailscaled
The Tailscale background daemon (on Linux; IPNExtension on macOS, integrated into the system on Windows/iOS/Android) that manages the WireGuard interface, runs magicsock, communicates with the coordination server, and enforces policy. All tailscale CLI commands communicate with tailscaled over a local IPC socket.

Tailnet
The private virtual network formed by all devices belonging to a single Tailscale account (or organization). Every node in a tailnet can potentially reach every other node, subject to ACL/grant policy. A tailnet has a unique name (e.g., example.com or a random handle) that appears in MagicDNS hostnames.

Tailnet Lock
A security feature that requires existing trusted nodes in the tailnet to cryptographically sign the public key of any new node before it is accepted. This means even a compromise of the Tailscale coordination server cannot introduce a rogue node, the coordination server cannot forge signatures. Tailnet Lock is configured with the CLI command.

Tailnet policy file
The HuJSON document edited in the admin console (or via API) that defines all access control rules, group memberships, tag owners, DNS overrides, and node attributes for a tailnet. It is the single source of truth for what is allowed within the network. Changes take effect immediately and are pushed to all nodes.

Tailscale Funnel
A feature that exposes a service running on a tailnet node to the public internet, via Tailscale's infrastructure, without opening firewall ports. Funnel terminates TLS and forwards traffic to a local Tailscale Serve listener. It can only serve HTTPS on ports 443, 8443, and 10000, and requires MagicDNS and HTTPS certificates to be enabled.

Tailscale ping
The CLI command that sends a series of disco pings to a peer and reports whether the connection is direct or relayed, the round trip latency, and which DERP region is being used. It is the primary tool for diagnosing whether two nodes are taking the optimal path.

Tailscale Serve
A feature that exposes a local port, directory, or text response to other nodes within the tailnet only, under a URL on the device's MagicDNS name. Example: makes forward to, visible only inside the tailnet. It is the internal only counterpart to Tailscale Funnel.

Tailscale SSH
A facility in which Tailscale's daemon intercepts SSH connections destined for a node and authenticates them using tailnet identity instead of SSH keys or passwords. Access is governed by the tailnet policy file's ssh grants (including check mode), eliminating the need to manage authorized keys files. Session recording is an optional extension.

ts.net domain
The public DNS domain under which every tailnet's MagicDNS names are registered. A device named laptop in the tailnet is reachable at. Tailscale provisions valid HTTPS certificates for these names, enabling TLS for Serve and Funnel without manual certificate management.

U.

UPnP IGD (Universal Plug and Play, Internet Gateway Device)
A protocol that lets a device automatically request port forwarding on a home or office router, creating a publicly addressable endpoint without manual configuration. Tailscale tries UPnP IGD as one of several mechanisms to establish a direct connection; it is disabled on many corporate or hardened routers.

W.

WireGuard
The open source, kernel level VPN protocol that Tailscale uses for all data plane encryption. WireGuard uses the Noise protocol framework for handshakes and ChaCha20 Poly1305 for data encryption, offering strong security with minimal code surface area. Tailscale layers its coordination, key distribution, and NAT traversal logic on top of raw WireGuard.

Z.

Zero trust
A security model that assumes no network location (including inside a corporate LAN) is inherently trustworthy, and that every access request must be authenticated and authorized. Tailscale implements zero trust by requiring node identity (node key + SSO identity) for every connection, enforcing deny by default ACLs, and supporting check mode for step up authentication on sensitive resources.
