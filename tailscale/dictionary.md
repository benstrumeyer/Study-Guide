---
title: "Tailscale — Mesh VPN: Dictionary"
tags: [tailscale, networking, vpn, wireguard, glossary]
---

# Tailscale — Mesh VPN: Dictionary

Exhaustive, alphabetically sorted glossary of Tailscale terminology. Every term is defined plainly in 1–3 sentences, with a brief example where it adds clarity. Precise limits and pricing are omitted where they change frequently — check current Tailscale docs for exact figures.

---

## A

**ACL (Access Control List)**
A legacy rule format in the tailnet policy file that specifies which sources can reach which destinations on which ports. Tailscale is migrating away from `acls` toward `grants`, which carry application-layer permissions too; ACLs will receive no new features. Example: an ACL entry might allow `group:eng` to reach `tag:server` on TCP 22.

**ACL tests**
Assertions written inside the tailnet policy file under the `tests` key that verify your access rules behave as intended before they are applied. Each test names a source, destination, and port, and declares whether the connection should be allowed or denied. Running the admin console's policy editor evaluates these tests automatically.

**Advertise routes**
The act of a subnet router announcing one or more IP prefixes (e.g., `192.168.1.0/24`) to the coordination server so that other tailnet nodes can reach those subnets through it. A node advertises routes with `tailscale up --advertise-routes=<prefix>`, but an admin must then approve the routes before traffic flows.

**Auth key**
A pre-generated token that lets a device join a tailnet without an interactive SSO login. Auth keys are useful for headless servers, CI runners, and containers. A key can be one-time or reusable, ephemeral or persistent, and optionally pre-authorized.

**Autogroup**
A built-in, automatically maintained set of nodes that Tailscale manages based on system state rather than manual membership. Examples: `autogroup:member` (all human-identity nodes), `autogroup:tagged` (all tagged nodes), `autogroup:self` (each node relative to itself), `autogroup:admin`, `autogroup:internet` (used to route traffic to exit nodes / app connectors). Autogroups appear in `src` and `dst` fields of grants.

**autogroup:member**
The autogroup containing every node authenticated by a human SSO identity in the tailnet. Using `autogroup:member` as a grant source grants access to all interactive users. Contrast with `autogroup:tagged`, which contains only tag-authenticated (non-human) nodes.

**autogroup:tagged**
The autogroup containing every node that carries at least one Tailscale tag, meaning it authenticated via an auth key rather than a human identity. Tagged nodes are typically servers or automated workloads.

---

## C

**CGNAT range (100.64.0.0/10)**
The IPv4 address block reserved by RFC 6598 for carrier-grade NAT, which Tailscale reuses for stable tailnet addresses (e.g., `100.x.y.z`). Every device in a tailnet receives a unique address from this range, called its Tailscale IP or "MagicIP." ISP or corporate networks that also use this block can create routing conflicts; the Tailscale docs cover mitigation steps.

**Check mode**
A Tailscale SSH policy option that requires a user to re-authenticate (via SSO) before a session is established, even if they are already logged in to the tailnet. It is commonly applied to sensitive connections such as `root` logins or connections to production servers. Check mode is distinct from a blanket block — the connection is permitted, but only after fresh proof of identity.

**Coordination server**
The central Tailscale cloud service (at `controlplane.tailscale.com`) that acts as a rendezvous point for key exchange and network-map distribution. It stores each node's public key and IP assignment and pushes updated network maps to all peers; it never sees the plaintext content of traffic. The open-source alternative is Headscale.

**Control plane**
The out-of-band management layer responsible for authentication, key distribution, policy enforcement, and network-map updates. In Tailscale, the control plane is the coordination server. It is strictly separated from the data plane — control-plane traffic is TLS-encrypted HTTPS, while data-plane traffic is WireGuard-encrypted UDP.

---

## D

**Data plane**
The layer that carries actual user traffic between nodes, implemented using WireGuard tunnels running directly between peers (or via DERP relays as a fallback). The data plane operates independently of the coordination server once keys have been distributed; nodes can continue to communicate even if the coordination server is temporarily unreachable.

**Deny-by-default**
Tailscale's baseline security posture: unless a grant (or ACL rule) explicitly permits a connection, it is denied. A freshly created tailnet with an empty `grants` or `acls` array blocks all inter-node traffic. This mirrors zero-trust principles — access must be explicitly granted, not assumed.

**DERP relay (Designated Encrypted Relay for Packets)**
A globally distributed set of Tailscale-operated (or self-hosted) relay servers that forward encrypted WireGuard packets between nodes that cannot establish a direct connection. All connections start through DERP while NAT traversal is attempted; most upgrade to direct connections within seconds. The relay never decrypts traffic because WireGuard keys are not shared with it.

**Device approval**
An admin setting that requires an administrator to explicitly approve each new node before it can join the tailnet, even if the user authenticated successfully. Pre-authorized auth keys bypass this gate for automated workloads. When device approval is off, any authenticated user can add nodes freely.

**Direct vs. relayed connection**
The two modes in which a Tailscale node pair can communicate. A *direct* connection uses a WireGuard tunnel sent as UDP straight between the two peers' public endpoints, discovered via STUN/disco. A *relayed* connection forwards packets through a peer relay or DERP server when a direct path cannot be established due to symmetric NAT or firewall restrictions. Tailscale always prefers direct.

**disco protocol**
Tailscale's internal peer-discovery and path-selection protocol, layered on top of WireGuard and handled by magicsock. Disco messages are used to probe candidate UDP endpoints (STUN-discovered, local, and previously known addresses), perform hole-punching, and verify that a direct path is live. Disco packets are authenticated with node keys so they cannot be spoofed.

---

## E

**Ephemeral node**
A node created with an ephemeral auth key that is automatically removed from the tailnet shortly after it disconnects. Ephemeral nodes are ideal for containers, CI jobs, and serverless functions where persistent registration is undesirable. Because the node key does not survive a restart, each new run registers as a fresh node.

**Exit node**
A node configured to receive and forward *all* internet-bound traffic from other tailnet members, effectively acting as a VPN gateway. Any tailnet device can advertise itself as an exit node; users select one with `tailscale up --exit-node=<name>`. Exit nodes are useful for routing traffic through a trusted datacenter or bypassing geographic restrictions.

---

## F

**4via6**
A Tailscale feature that resolves routing ambiguity when multiple subnet routers advertise overlapping IPv4 subnets (e.g., multiple office LANs all using `192.168.1.0/24`). Tailscale encodes each (site, subnet) pair as a unique IPv6 address, letting nodes address the correct physical subnet unambiguously. The name reflects "IPv4 routing via IPv6 addressing."

---

## G

**Grant**
The modern access-rule primitive in the tailnet policy file, superseding the legacy `acls` array. A grant specifies a `src` (set of sources), `dst` (set of destinations), and `ip` (ports/protocols), and can additionally carry application-layer attributes such as SSH permissions. Tailscale recommends using grants for all new configurations.

**Group**
A named, manually maintained set of user identities defined in the tailnet policy file under the `groups` key. Example: `"group:eng": ["alice@example.com", "bob@example.com"]`. Groups can be used as `src` or `dst` in grants and as tag owners in `tagOwners`. Unlike autogroups, groups are static and must be updated manually.

---

## H

**Headscale**
An open-source, self-hosted reimplementation of the Tailscale coordination server. Organizations that cannot send metadata to Tailscale's cloud can run Headscale to retain control of the control plane while still using the standard Tailscale client and WireGuard data plane. Headscale is a community project, not officially supported by Tailscale Inc.

**HuJSON**
"Human JSON" — a superset of JSON that allows single-line (`//`) and block (`/* */`) comments and trailing commas in arrays/objects. Tailscale uses HuJSON for the tailnet policy file so administrators can annotate rules. HuJSON is valid wherever Tailscale's policy editor accepts input; it is not standard JSON.

---

## I

**Identity provider (IdP)**
An external authentication service that Tailscale delegates login to via SSO. Tailscale natively integrates with Google, Microsoft (Azure AD / Entra ID), Okta, GitHub, and OneLogin. Custom IdPs can be connected via OpenID Connect (OIDC). The IdP determines who can authenticate to the tailnet; Tailscale controls what they can access.

---

## K

**Key expiry**
The automatic invalidation of a node's authentication after a configurable period (default: 180 days). When a key expires, the node is disconnected from the tailnet until the user re-authenticates. Key expiry can be disabled per-device for servers via the admin console or API. It is distinct from node key rotation, which rotates the WireGuard keys themselves.

---

## L

**Least privilege**
The security principle of granting a node or user the minimum access required for their role and nothing more. In Tailscale this is enforced through granular grants, tags, and autogroups — for example, giving a CI runner only access to a specific tagged deploy target rather than the whole tailnet.

---

## M

**MagicDNS**
Tailscale's automatic DNS service that registers short, human-readable hostnames for every device in the tailnet (e.g., `laptop`, `server01`). With MagicDNS enabled, devices can reach each other by name instead of 100.x IP address. MagicDNS is required for Tailscale Funnel and is the foundation for the `.ts.net` domain.

**magicsock**
Tailscale's custom UDP socket abstraction that multiplexes WireGuard traffic, disco messages, and DERP relay connections over a single UDP port. magicsock continuously probes available paths and switches between direct and relayed connections transparently, without dropping live sessions. It is the core of Tailscale's NAT traversal logic.

**Mesh VPN**
A VPN topology in which every node can communicate directly with every other node, as opposed to a hub-and-spoke model where all traffic passes through a central gateway. Tailscale implements a mesh VPN by giving each pair of nodes their own WireGuard tunnel (or DERP-relayed path), so traffic takes the shortest available route.

---

## N

**NAT traversal**
Techniques for establishing direct UDP connections between nodes sitting behind Network Address Translation devices, which would otherwise block unsolicited inbound packets. Tailscale uses a combination of STUN (address discovery), UPnP-IGD/NAT-PMP/PCP (port mapping), and disco hole-punching. When all traversal attempts fail, DERP relays provide fallback connectivity.

**NAT-PMP (NAT Port Mapping Protocol)**
An older protocol (predecessor to PCP) that allows a device to request a port mapping on a NAT router, creating a publicly reachable endpoint. Tailscale attempts NAT-PMP as one of several strategies to open a direct path.

**netcheck**
The `tailscale netcheck` CLI command (and underlying diagnostic subsystem) that measures latency to all DERP servers, detects NAT type, and reports UDP reachability. The output helps diagnose why a node is stuck on a relayed connection. It is run by magicsock automatically and can be triggered manually.

**Network flow logs**
Structured logs of which source IP/port communicated with which destination IP/port through the tailnet, exportable to SIEM tools. Network flow logs are disabled by default and available on higher-tier plans. They do not contain payload content — only metadata about connection events — supporting security monitoring and compliance auditing.

**Node key**
A WireGuard public/private keypair generated locally on each Tailscale device. The private key never leaves the device; the public key is uploaded to the coordination server and distributed to peers. Node keys are the cryptographic identities used to authenticate WireGuard sessions between peers.

**Node key rotation**
The process of generating a new WireGuard keypair on a device and publishing the new public key to the coordination server, typically triggered by re-authentication. Rotation invalidates old sessions and is part of the re-authentication flow when a key expires.

**Noise protocol**
The cryptographic handshake framework used by WireGuard (specifically the `Noise_IKpsk2` variant). It provides forward secrecy, mutual authentication, and resistance to replay attacks. Tailscale inherits this framework directly from WireGuard; administrators generally do not configure it directly.

---

## O

**OIDC (OpenID Connect)**
An identity layer on top of OAuth 2.0 used by Tailscale to authenticate users against custom or enterprise identity providers. Tailscale supports OIDC for organizations whose IdP is not in the native integration list. The IdP issues an ID token that Tailscale validates to grant tailnet access.

**Overlay network**
A virtual network built on top of an existing physical network (the underlay), providing connectivity that ignores physical topology. Tailscale's tailnet is an overlay network: nodes appear to be on the same LAN (via 100.x addresses and MagicDNS) regardless of their actual location or ISP.

---

## P

**PCP (Port Control Protocol)**
The successor to NAT-PMP, allowing devices to request port mappings and IPv6 prefix assignments from a NAT/firewall. Tailscale tries PCP alongside NAT-PMP and UPnP-IGD when seeking a stable public endpoint for direct connections.

**Peer relay**
A node in the tailnet that forwards traffic between two other nodes that cannot connect directly. Peer relays are distinct from DERP servers — they are regular tailnet members (often homelab devices in well-connected locations) that volunteer to relay packets. Tailscale prefers peer relays over DERP as a first fallback after a direct connection fails.

**Policy file** — see *Tailnet policy file*.

**Pre-authorized device**
A device joining via an auth key that has the "pre-authorized" flag set, which causes it to bypass device approval even when device approval is enabled for the tailnet. This is the standard pattern for automated infrastructure — the key grants pre-approval so the server can join without an admin clicking "approve."

**PROXY protocol**
An industry-standard header prepended to TCP connections so that a backend server behind a proxy (such as Tailscale Funnel or Tailscale Serve) can see the original client IP address. Tailscale Serve and Funnel support emitting the PROXY protocol header to backends that understand it.

**Public/private keypair**
The asymmetric cryptographic pair at the heart of each node's identity. WireGuard uses Curve25519 key pairs: the private key encrypts/decrypts locally; the public key is shared with peers to authenticate and encrypt traffic. Tailscale generates and manages these keys automatically, rotating them on re-authentication.

---

## R

**Re-authentication**
The process by which a node renews its tailnet membership, typically triggered by key expiry. The user logs in via SSO, a new node keypair is generated, and the new public key is distributed to peers. On servers with key expiry disabled, re-authentication is not required automatically.

**Route approval**
An administrator action required after a subnet router advertises routes before other nodes will use those routes. This two-step design (advertise then approve) prevents any node from silently hijacking routing for arbitrary subnets. Approval is done in the admin console or via the Tailscale API.

**Reusable key**
An auth key that can be used to authenticate multiple devices, rather than being consumed on first use. Reusable keys are common for fleet provisioning scripts. They should be treated as secrets and rotated regularly, since anyone holding the key can add nodes to the tailnet.

---

## S

**SCIM (System for Cross-domain Identity Management)**
A protocol used by identity providers (such as Okta or Microsoft Entra ID) to automatically provision and deprovision users and groups in Tailscale. With SCIM enabled, adding a user in your IdP automatically grants them tailnet access; removing them revokes it. A single SCIM API key is configured per tailnet.

**Session recording**
A Tailscale SSH feature (available on higher-tier plans) that captures an end-to-end encrypted record of SSH session activity (terminal I/O). Recordings are stored externally (e.g., in an S3-compatible bucket) and can be reviewed by admins for auditing. Content is encrypted so only the destination storage system can read it.

**Signing node**
A node that participates in Tailnet Lock by holding a network lock key and cosigning the public keys of new nodes before they are accepted into the tailnet. A tailnet must have at least one signing node active for Tailnet Lock to function. If all signing nodes are offline, no new nodes can be added until one comes back.

**Site-to-site**
A Tailscale configuration in which two or more subnets (at different physical locations or cloud VPCs) are connected by deploying subnet routers at each site. Devices on each subnet can reach devices on remote subnets without installing Tailscale on every machine. This mirrors a traditional site-to-site VPN without requiring static tunnels or firewall rules.

**Split DNS**
A DNS configuration where only certain domain suffixes are resolved by the tailnet's DNS servers, while all other queries go to the device's normal resolver. Tailscale supports split DNS so that, for example, `*.internal.corp` resolves via a corporate DNS server on the tailnet, while `google.com` resolves via the public internet.

**SSO (Single Sign-On)**
An authentication pattern where users log in once to a central identity provider and are granted access to multiple services — in Tailscale's case, the tailnet. Tailscale delegates all human authentication to SSO, meaning it never stores passwords itself.

**STUN (Session Traversal Utilities for NAT)**
A protocol (RFC 5389/8489) that lets a node discover its public IP address and port as seen from the internet, by querying a STUN server. Tailscale's magicsock uses STUN to discover candidate endpoints for direct peer-to-peer connections. Tailscale operates its own STUN servers at the same infrastructure as DERP.

**Subnet router**
A Tailscale node that acts as a gateway, advertising one or more physical subnets to the rest of the tailnet. Devices on those subnets do not need to run Tailscale themselves — they appear to tailnet peers as if they were directly connected. A single host running `tailscaled` with `--advertise-routes` becomes a subnet router after admin approval.

---

## T

**Tag**
A label applied to a node (rather than a user identity) to describe its role, such as `tag:server` or `tag:ci-runner`. Tags are used in grants as sources or destinations, and they transfer ownership of a node from the authenticating user to the tag's owners. A tagged node does not count against a user's personal device limit and is managed through the `tagOwners` stanza.

**Tag owner**
A user or group listed in the `tagOwners` stanza of the tailnet policy file who is allowed to apply a specific tag to nodes. Only tag owners can create auth keys that produce nodes with that tag. Example: `"tag:server": ["group:ops"]` means only members of `group:ops` can issue keys that tag nodes as `tag:server`.

**tailscaled**
The Tailscale background daemon (on Linux; `IPNExtension` on macOS, integrated into the system on Windows/iOS/Android) that manages the WireGuard interface, runs magicsock, communicates with the coordination server, and enforces policy. All `tailscale` CLI commands communicate with `tailscaled` over a local IPC socket.

**Tailnet**
The private virtual network formed by all devices belonging to a single Tailscale account (or organization). Every node in a tailnet can potentially reach every other node, subject to ACL/grant policy. A tailnet has a unique name (e.g., `example.com` or a random `funky-noun.ts.net` handle) that appears in MagicDNS hostnames.

**Tailnet Lock**
A security feature that requires existing trusted nodes in the tailnet to cryptographically sign the public key of any new node before it is accepted. This means even a compromise of the Tailscale coordination server cannot introduce a rogue node — the coordination server cannot forge signatures. Tailnet Lock is configured with the `tailscale lock` CLI command.

**Tailnet policy file**
The HuJSON document edited in the admin console (or via API) that defines all access control rules, group memberships, tag owners, DNS overrides, and node attributes for a tailnet. It is the single source of truth for what is allowed within the network. Changes take effect immediately and are pushed to all nodes.

**Tailscale Funnel**
A feature that exposes a service running on a tailnet node to the public internet, via Tailscale's infrastructure, without opening firewall ports. Funnel terminates TLS and forwards traffic to a local Tailscale Serve listener. It can only serve HTTPS on ports 443, 8443, and 10000, and requires MagicDNS and HTTPS certificates to be enabled.

**Tailscale ping**
The `tailscale ping <peer>` CLI command that sends a series of disco pings to a peer and reports whether the connection is direct or relayed, the round-trip latency, and which DERP region is being used. It is the primary tool for diagnosing whether two nodes are taking the optimal path.

**Tailscale Serve**
A feature that exposes a local port, directory, or text response to other nodes *within the tailnet only*, under a URL on the device's MagicDNS name. Example: `tailscale serve 3000` makes `https://my-laptop.tailnet-name.ts.net` forward to `localhost:3000`, visible only inside the tailnet. It is the internal-only counterpart to Tailscale Funnel.

**Tailscale SSH**
A facility in which Tailscale's daemon intercepts SSH connections destined for a node and authenticates them using tailnet identity instead of SSH keys or passwords. Access is governed by the tailnet policy file's `ssh` grants (including check mode), eliminating the need to manage `authorized_keys` files. Session recording is an optional extension.

**ts.net domain**
The public DNS domain under which every tailnet's MagicDNS names are registered. A device named `laptop` in the tailnet `funky-words` is reachable at `laptop.funky-words.ts.net`. Tailscale provisions valid HTTPS certificates for these names, enabling TLS for Serve and Funnel without manual certificate management.

---

## U

**UPnP-IGD (Universal Plug and Play — Internet Gateway Device)**
A protocol that lets a device automatically request port forwarding on a home or office router, creating a publicly addressable endpoint without manual configuration. Tailscale tries UPnP-IGD as one of several mechanisms to establish a direct connection; it is disabled on many corporate or hardened routers.

---

## W

**WireGuard**
The open-source, kernel-level VPN protocol that Tailscale uses for all data-plane encryption. WireGuard uses the Noise protocol framework for handshakes and ChaCha20-Poly1305 for data encryption, offering strong security with minimal code surface area. Tailscale layers its coordination, key distribution, and NAT traversal logic on top of raw WireGuard.

---

## Z

**Zero trust**
A security model that assumes no network location (including inside a corporate LAN) is inherently trustworthy, and that every access request must be authenticated and authorized. Tailscale implements zero trust by requiring node identity (node key + SSO identity) for every connection, enforcing deny-by-default ACLs, and supporting check mode for step-up authentication on sensitive resources.
