# Tailscale: The Complete Mesh VPN Mini-Course

Tailscale turns any set of devices — laptops, phones, servers, containers — into a private encrypted network that works no matter where those devices sit or what NAT/firewalls stand between them. Instead of a traditional hub-and-spoke VPN (every packet through one central gateway), Tailscale builds a **mesh**: each pair of nodes talks directly, encrypted end-to-end with WireGuard, and only falls back to a relay when a direct path is truly impossible. After Level 10 you will be able to: explain precisely why the coordination server can't read your traffic, provision and tag devices correctly for their lifecycle, write and test a real access-control policy, bridge non-Tailscale networks in and out of the mesh, diagnose and fix NAT traversal problems, expose services safely (or deliberately to the public), and design a full security architecture — tag taxonomy, key-expiry strategy, and a reasoned Tailnet Lock decision — against a stated threat model.

The ten levels build strictly on each other: 1–2 give you the mental model and the crypto primitive (WireGuard). 3–4 separate "what talks to what" (control plane) from "who is this device" (identity/auth). 5–6 add naming and access policy. 7–8 extend the mesh's reach and explain how it actually finds paths through the real, messy internet. 9 puts application-layer services on top. 10 pulls every earlier concept into one coherent security design.

**How to use this lesson**: Read it top to bottom once, then use it as a spoken-review script — pause after each level's "Teaching" section and try to explain the concepts back out loud before reading the "Prove it" line. The Glossary at the end is your fast lookup during Q&A; every term you'll hear across the levels is defined there.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain overlay mesh vs. hub-and-spoke; install, log in, get a stable 100.x address; use `tailscale up`/`status`/`ping` |
| 2 | Beginner | Explain WireGuard as the encryption layer: keypairs, Noise handshake, mesh topology, session-key rotation |
| 3 | Novice | Separate control plane (coordination) from data plane (WireGuard); know `tailscaled`'s role; know Headscale exists |
| 4 | Novice | Understand identity via IdP, auth-key types, tagged vs. user-owned devices, device approval |
| 5 | Intermediate | Use MagicDNS names instead of IPs; configure split DNS and understand exit-node DNS interaction |
| 6 | Intermediate | Read/write the HuJSON policy file; understand deny-by-default, tags/groups/autogroups, ACLs vs. Grants, policy tests |
| 7 | Advanced | Configure subnet routers and exit nodes; understand route approval, 4via6, site-to-site, HA |
| 8 | Advanced | Diagnose NAT traversal with `ping`/`netcheck`; understand disco, magicsock, DERP, Peer Relays |
| 9 | Expert | Configure Serve (tailnet-only), Funnel (public), and Tailscale SSH (identity-based, check mode, recording) |
| 10 | Master | Threat-model the control plane; design key-expiry policy, Tailnet Lock, tag taxonomy, audit logging |

---

## Level 1 — Your First Tailnet: What Tailscale Actually Is

**Capability:** Explain the overlay mesh model versus hub-and-spoke, install the client, authenticate, and read `tailscale status`.

**Concepts in this level's cluster:** the mental model of an overlay mesh VPN vs. a traditional hub-and-spoke VPN; what a tailnet is; installing the client; logging in with an identity provider; the 100.x.y.z (CGNAT) address space; the admin console; `tailscale up` / `status` / `ping`.

### Teaching

A traditional corporate VPN is **hub-and-spoke**: every device tunnels its traffic to a central gateway server, which then routes it onward. If your laptop in London wants to reach a server in Dublin, traffic physically travels London → hub → Dublin. That hub is a bottleneck, a single point of failure, and a latency tax — and someone has to keep it patched and scaled.

Tailscale is a **mesh**: devices connect peer-to-peer. There is still a central server — the **coordination server** — but it only does bookkeeping: handing out cryptographic identities, publishing public keys, and pushing policy. Your actual data never touches it. This split between *control plane* (coordination) and *data plane* (the encrypted tunnels themselves) is the single most important idea in the entire system, and you'll rediscover it at every level.

The set of all devices under one Tailscale account is a **tailnet** — think of it as your own private internet that exists only for devices you enroll. Every enrolled device gets a stable IP from `100.64.0.0/10`, the CGNAT range reserved by RFC 6598. This block is not routable on the public internet, so these addresses are invisible externally and never collide with typical LAN subnets (though occasionally an ISP or router already uses this range internally, which requires reconfiguration to avoid conflicts). Unlike DHCP addresses, a device's Tailscale IP is **stable for the life of its enrollment** — same address whether it's on home Wi-Fi, cellular, or in a datacenter.

Tailscale deliberately has **no password system of its own**. You authenticate through an existing **identity provider** — Google, Microsoft/Entra ID, Okta, GitHub, OneLogin, or any custom OIDC provider. Your Tailscale identity *is* your IdP identity: revoke someone's Google Workspace account and their Tailscale access lapses at next re-auth, with no separate deprovisioning step.

Mechanically: when a device enrolls, it generates a WireGuard keypair locally — the private key never leaves the device. It sends its public key to the coordination server, which distributes it to every other device in the tailnet. From then on, any two devices that know each other's public keys can establish an encrypted tunnel directly. Tailscale tries hard to make that connection **direct** (peer-to-peer); only when NAT/firewalls make that truly impossible does it fall back to a **DERP** relay — and even then the relay only forwards already-encrypted bytes, never plaintext (this becomes fully precise in Levels 2, 3, and 8).

The **admin console** (`login.tailscale.com/admin`) is your authoritative view: every enrolled device, its IP, OS, owner, and connection state. `tailscale up` starts the daemon and authenticates a new device (prints a login URL if unauthenticated). `tailscale status` lists every peer visible to the local node — IP, hostname, owning identity, OS, and connection state (`active; direct <endpoint>`, `active; relay <DERP region>`, or `-` for peers not yet contacted — connections are on-demand, not pre-established). `tailscale ping <peer>` is a Tailscale-aware ping that additionally reports whether the path is direct or relayed and which DERP region was used, distinguishing it from plain ICMP ping.

**Prove it:** Install Tailscale on two devices, log in with the same identity, and ping one from the other by its 100.x address — then read `tailscale status` and explain what each device row means (name, IP, OS, online state, key expiry).

---

## Level 2 — The WireGuard Foundation and the Mesh Model

**Capability:** Explain WireGuard as the encryption/transport layer, describe the mesh topology precisely with keys, and know why encryption holds even through a relay.

**Concepts in this level's cluster:** WireGuard as the encryption layer; public/private key pairs per node; the Noise protocol handshake conceptually; why it's a peer-to-peer mesh rather than routing everything through a server; symmetric data-plane key rotation (roughly every few minutes per WireGuard session).

### Teaching

WireGuard is Tailscale's entire data-plane encryption layer — not a Tailscale invention, but a modern, deliberately minimal VPN protocol (~4,000 lines vs. OpenVPN's hundreds of thousands) that Tailscale builds on top of. Every node generates its own **long-term static keypair** at enrollment (Curve25519). Public keys travel through the coordination server; private keys never leave the device. This is the padlock analogy: you swap padlocks (public keys) but never hand over your pocket key (private key) — so even someone who handles the sealed envelope in transit can't open it.

The handshake is built on the **Noise Protocol Framework**, specifically the pattern `Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s`. Unpacking that name: **IK** means the initiator already knows the responder's static public key before the handshake starts (no certificate authority needed — the coordination server already distributed it); **25519** is Curve25519 for the Diffie-Hellman math; **ChaChaPoly** is ChaCha20-Poly1305, an authenticated cipher that's both fast (no hardware AES needed) and integrity-checked (tampered packets are dropped); **BLAKE2s** is the hash function used in key derivation via HKDF. The handshake is a fast 1.5-round-trip exchange, after which both sides hold a pair of symmetric **session keys** — one per direction.

A second, separate key type matters here: the **ephemeral keypair**, generated fresh for every handshake and then discarded. Because session keys are derived using these ephemeral keys, compromising your long-term private key *later* does not let an attacker decrypt *past* sessions — the ephemeral material that produced those old session keys is already gone. This is **forward secrecy**, achieved through **key erasure** (zeroing key material from memory once it's no longer needed).

Session keys themselves rotate roughly every 2 minutes while traffic flows (WireGuard's `REKEY_AFTER_TIME` ≈ 120 seconds), and a session goes stale after roughly 3 minutes of silence (`REJECT_AFTER_TIME` ≈ 180 seconds), triggering a fresh handshake on the next packet. Practical upshot: a device-level compromise at any given moment exposes only a narrow recent window of traffic, not everything since enrollment.

Why **mesh**, not hub-and-spoke: every node *can* talk directly to every other node. For a 3-node tailnet (Laptop, Server, Phone), there are three independent, bidirectional WireGuard tunnels — Laptop↔Server, Server↔Phone, Laptop↔Phone — each with its own session-key pair derived from just those two nodes' key material. No third party, including the coordination server, participates in or can observe that negotiation. (Note: mesh capability doesn't mean N² *active* sessions at all times — inactive pairs simply have no live session until they need one.)

The coordination server's role here is precise and narrow: it is a **public-key directory**. It stores and distributes public keys, enforces access policy, and tells nodes each other's current network endpoints. It never terminates a WireGuard session and never sees plaintext. This is why, even when traffic must relay through a DERP server (Level 8) because a direct path can't be established, the traffic is **still fully end-to-end encrypted** — DERP forwards opaque WireGuard ciphertext blindly, holding no session keys at all. Like a post office forwarding sealed envelopes it cannot open.

**Prove it:** Diagram the mesh for a 3-node tailnet — label each node's WireGuard keypair and the encrypted tunnels between them. Explain in plain English why traffic between two nodes stays encrypted even when it passes through a DERP relay.

---

## Level 3 — Control Plane vs. Data Plane: How Coordination Works

**Capability:** Cleanly separate what the coordination server does from what WireGuard does, and reason precisely about a compromised-control-plane threat model.

**Concepts in this level's cluster:** the coordination server's job (key distribution, device discovery, policy push, endpoint exchange) vs. the data plane; why the control server never decrypts traffic; the local agent (`tailscaled`) and its role; self-hosted control planes (Headscale) conceptually.

### Teaching

Precisely defined: the **control plane** is Tailscale's coordination server (or self-hosted Headscale) handling device registration, distributing public keys, pushing policy, and brokering endpoint addresses. The **data plane** is the direct WireGuard traffic between peers, encrypted with keys the control server never holds. On every device, the **`tailscaled`** daemon is the single process orchestrating both sides: it contains a `controlclient` module (talks HTTPS/Noise-IK to the coordination server), a `LocalBackend` (the conductor translating received network maps into WireGuard peer configuration), and the WireGuard engine itself (manages the actual encrypted sessions). Beneath the WireGuard engine sits **magicsock**, the UDP transport that finds the best real path to each peer (full treatment in Level 8).

Trace the full flow from `tailscale up` to a working connection: (1) the device generates its WireGuard keypair locally — no network involved yet; (2) it authenticates via SSO through the coordination server, which mints a stable **node key** identity tied to your user account; (3) it uploads its public key and observed network endpoints; (4) it receives a **network map** (`MapResponse`) listing every peer it's authorized to reach — names, Tailscale IPs, public keys, endpoints, and applicable policy — which `LocalBackend` uses to configure WireGuard peers locally. Steps 1–4 are entirely control plane. Once two nodes each hold the other's public key and endpoint hints, the coordination server's job for that pair is done — it steps aside. The actual WireGuard Noise handshake (data plane) happens directly between the two nodes, deriving a session key the control server never sees or could derive, because it holds neither node's private key and wasn't a party to the handshake. From then on, `magicsock` finds the best transport path (direct UDP, port-mapped, or DERP fallback) and traffic flows — again, entirely data plane. Note the control channel is *persistent*: `controlclient` maintains a long-lived connection so that new devices, policy changes, or endpoint changes propagate to affected nodes within seconds, even when no data is flowing.

**What the coordination server knows:** every node's public key and Tailscale IP, current network endpoints, tailnet membership/tags, and the ACL/grant policy you wrote. **What it does not know:** any private key, any session key, or the content of any packet.

**The threat model, worked precisely.** If an attacker fully compromised the coordination server, they *could*: inject a rogue node into your network map (the most serious risk — if your policy allows that node to reach services, it can connect); distribute stale/incorrect endpoint info; modify or suppress policy; see your network topology (device names, IPs, identity associations); or redirect traffic through an attacker-controlled DERP relay (which would still see only ciphertext). They *could not*: decrypt any existing or future WireGuard session (session keys derive from private keys that never left the nodes); impersonate a node a peer has already verified; read traffic through DERP; or retroactively decrypt past sessions (forward secrecy holds regardless of control-plane compromise). The practical conclusion: a compromised control plane is a serious integrity/availability event but not a confidentiality one — this is exactly the gap **Tailnet Lock** (Level 10) is built to close, by requiring rogue node keys to be cryptographically co-signed by trusted signing nodes before peers accept them.

**Headscale** proves the architecture is genuinely separable: it's an open-source reimplementation of the coordination-server protocol that you self-host. Official Tailscale clients connect to it exactly as they would to Tailscale's hosted service, and the WireGuard data plane is bit-for-bit unchanged — you replaced the mailroom, not the encryption. The tradeoff: Headscale doesn't implement every feature (notably Funnel and some enterprise/identity-backend-dependent features are missing or lag), and you now own its availability and security.

**Prove it:** Write a one-page explainer tracing what happens from `tailscale up` to a working peer connection, separating each step into control-plane or data-plane — and state precisely what an attacker who fully compromised the control server could and could not do.

---

## Level 4 — Identity, Auth Keys, and Device Lifecycle

**Capability:** Provision headless devices correctly using auth keys, choose the right key type, and understand tagged vs. user identity.

**Concepts in this level's cluster:** devices bound to user identities via an external IdP; SSO/MFA inherited from the IdP; reusable vs. one-time vs. ephemeral auth keys; pre-authorized devices; tagged devices that belong to no user; device approval; SCIM provisioning.

### Teaching

Every human-facing device is bound to the identity of the user who authenticated, via SSO through your IdP. Because Tailscale delegates authentication entirely, your MFA policy is whatever your IdP enforces, and user offboarding at the IdP level propagates automatically. Every device has a **node key** (its WireGuard keypair); for user-owned devices this expires by default after **180 days**, forcing periodic re-authentication — the mechanism by which access is revoked when someone leaves (verify the current default in the admin console, since Tailscale has adjusted defaults before).

For headless servers and CI runners that can't do an interactive browser login, you use **auth keys** — pre-shared credentials generated in the admin console (or via API) and passed with `--auth-key`. Auth keys have their own separate expiry (governing how long the key can be used to *enroll new devices*, distinct entirely from node key expiry, which governs how long an *already-enrolled* device stays on the tailnet). There are three properties you configure independently on a key:

- **One-time vs. reusable**: a one-time key is consumed and auto-revoked after its first use — ideal for a single specific machine, since a leaked-but-already-used key is worthless to an attacker. A reusable key can enroll many devices repeatedly until expiry or manual revocation — necessary for fleets (Terraform, Kubernetes), but must be treated like a long-lived password (secrets manager, not plaintext).
- **Ephemeral**: a flag on either key type. An ephemeral node is automatically removed from the tailnet shortly after it disconnects — the right model for CI runners, containers, and any stateless workload, since your tailnet never accumulates dead entries.
- **Pre-authorized**: bypasses the device-approval queue entirely, so the device joins immediately rather than waiting for admin sign-off.

**Tagged devices** are the conceptual leap that everything downstream (Levels 6, 9, 10) depends on. A user-owned device's access derives from that user's identity — correct for a laptop, catastrophic for a production database (permissions would evaporate the moment the owner's account is deprovisioned). A **tag** (e.g. `tag:prod-db`) gives a device a *role* identity instead: applying a tag for the first time removes the user-ownership association, disables key expiry by default (there's no human to periodically re-authenticate a server meant to run indefinitely), and makes ACL/grant membership derive from the tag rather than any person. Only users listed as **tag owners** in the policy file's `tagOwners` stanza can apply a given tag — a deliberate choke point, since tags represent long-lived escalated trust. Because compromised tagged nodes don't naturally rotate credentials via re-auth, pairing tags with least-privilege grants (Level 6) is what actually limits blast radius.

**Device approval** (an optional tailnet setting) holds every newly-enrolling device in a pending state until an admin explicitly approves it, regardless of how it authenticated — a defense-in-depth gate for regulated environments. Pre-authorized keys bypass this.

For ongoing automated provisioning, Tailscale recommends **OAuth clients** over static reusable keys: a long-lived, scoped API credential that programmatically mints fresh auth keys at provision time (all such keys must be tagged — you cannot mint a user-owned key from an OAuth client this way), minimizing the exposure window of any single key. **SCIM** provisioning (available with select IdPs like Okta and Entra ID on higher-tier plans — verify current support) automatically syncs users/groups from your IdP into Tailscale, so IdP-side deprovisioning propagates without manual Tailscale-side action.

**Prove it:** Provision a headless server onto the tailnet using an auth key (not interactive login), choose between ephemeral and reusable key types for the use case, and explain when a tagged identity is preferable to a user identity.

---

## Level 5 — MagicDNS: Names Instead of Numbers

**Capability:** Use device names instead of IPs, and configure split DNS for coexistence with existing internal DNS.

**Concepts in this level's cluster:** MagicDNS auto-assigning DNS names; the tailnet domain (`xxxx.ts.net`); device naming and name-based access; split DNS / global nameservers / "Override local DNS"; search domains; exit nodes shifting your DNS resolver; MagicDNS and automatic HTTPS certificates.

### Teaching

When you enable **MagicDNS**, Tailscale installs a virtual resolver at `100.100.100.100` on every node (an address within the CGNAT range, reachable from any node running the client). This resolver lives entirely inside the `tailscaled` process: when it sees a query for a tailnet device name, it answers instantly from its already-maintained in-memory peer map — no network round-trip. For a query matching a configured split-DNS domain, it forwards to the specified nameserver. Everything else forwards to your configured global nameservers (or the pre-existing system resolver if none are set). This local-answer property is why tailnet name resolution has essentially zero latency.

Every tailnet gets a permanent domain of the form `tailnet-name.ts.net`. A device named `myserver` is reachable at the FQDN `myserver.tailnet-name.ts.net`. Because MagicDNS automatically pushes the tailnet domain as a **search domain** to every node, you can type just `myserver` and the OS tries the full FQDN before giving up — the daemon resolves it locally and returns the 100.x address. Device names come from the OS hostname at enrollment; duplicates get numeric suffixes (`myserver-1`); you can rename in the admin console without changing the underlying Tailscale IP.

**Split DNS** is implemented via "restricted nameservers": you add a custom nameserver in the admin console and check "Restrict to domain," which tells every node's `100.100.100.100` resolver to forward queries matching that suffix to the specified IP, while everything else goes to global resolvers. This lets `*.corp.example.com` resolve via your internal AD/Pi-hole/Bind server while `google.com` still resolves publicly — but the internal nameserver must itself be reachable via the tailnet (either it runs Tailscale, or it's behind a subnet router from Level 7). A nameserver added *without* the domain restriction becomes a **global nameserver**, answering everything the daemon doesn't handle locally. **"Override local DNS"** goes further: it forces every node to ignore OS/DHCP-assigned resolvers entirely and use only Tailscale-configured ones — powerful for uniform policy, but dangerous if your configured resolver becomes unreachable (all DNS on that machine fails).

**Exit nodes change the resolver in play.** When a node activates an exit node (Level 7), all its traffic — including DNS — routes through the exit node before reaching the internet. The local `100.100.100.100` resolver still answers tailnet names locally regardless, but global queries now follow the exit node's routing table, so a global nameserver that's only reachable on your original LAN may silently stop working. The fix is to point split-DNS or global nameservers at either a public IP or a Tailscale peer address, which remains reachable regardless of exit-node routing.

MagicDNS is also the prerequisite for Tailscale's **HTTPS certificate** feature: because `*.ts.net` is a real public domain, enabling HTTPS in the admin console lets Tailscale provision genuine Let's Encrypt certificates for device FQDNs via `tailscale cert`. The tradeoff is that issuing a public certificate means the FQDN appears in public **Certificate Transparency logs** — the naming scheme becomes publicly searchable (though the device itself remains tailnet-restricted). Certificates last 90 days and need renewal (automatable via cron/systemd timer). This certificate infrastructure is a direct dependency for Serve and Funnel (Level 9).

**Prove it:** Enable MagicDNS, reach a service on another node by its `.ts.net` name instead of its 100.x address, then configure a split-DNS rule so a specific internal domain resolves through a chosen private nameserver.

---

## Level 6 — Policy as Code: ACLs, Tags, and Grants

**Capability:** Read and write the tailnet policy file, understand deny-by-default, and write tested least-privilege rules.

**Concepts in this level's cluster:** the tailnet policy file in HuJSON; deny-by-default posture; tag owners and tagging devices; groups and autogroups (`autogroup:tagged`, `autogroup:member`); classic ACL rules (`src`/`dst`/`ports`) vs. the Grants model; coexistence of ACLs and Grants; ACL test blocks.

### Teaching

The **tailnet policy file** is the single source of truth for all access control — stored on the coordination server, pushed to every node, and enforced locally by each device without a round-trip through any central gateway. It's written in **HuJSON** ("Human JSON"): standard JSON plus single-line (`//`) and block (`/* */`) comments and trailing commas, so that rules can be annotated inline — essential once the file gets long and someone needs to know *why* a rule exists, not just what it says.

The baseline posture is **deny-by-default**: there is no explicit "deny" action in the syntax — every listed rule is an allow, and anything not covered by a rule is implicitly blocked. A fresh tailnet with an empty policy is fully dark for peer-to-peer traffic.

**Tags** (Level 4 recap) let you write rules against roles instead of individual machines. Before a tag can be used anywhere, it must be declared in `tagOwners`, which maps each `tag:name` to the users/groups/autogroups permitted to *apply* that tag — an empty array means only `autogroup:admin` can. **Groups** are manually-maintained named lists of users (`"group:eng": ["alice@example.com"]`). **Autogroups** are built-in, automatically-maintained sets: `autogroup:member` (every human-authenticated user), `autogroup:admin` (tailnet admins), `autogroup:tagged` (every tagged device), and `autogroup:internet` (the public internet, used for exit-node rules).

There are two coexisting rule syntaxes, and getting the distinction right matters: **ACLs** (`acls` key) are the original format — each rule has `action: "accept"`, a `src` array, and a `dst` array where the port is embedded directly in the string (`"tag:db:5432"`). ACLs still work indefinitely but are **frozen** — no new features. **Grants** (`grants` key) are the current recommended syntax: the `action` field disappears (grants are always allows), and destination/port are split into separate fields — `dst` (hosts/tags only) and `ip` (an array of port/protocol specifiers like `"tcp:5432"`, `"udp:53"`, `"tcp:8080-8090"`, or `"*"` for everything). Grants additionally support application-layer permissions (`app`), route filtering (`via`), and device-posture checks (`srcPosture`) that ACLs will never receive. ACLs and grants can coexist in the same file during migration — but be careful: a connection is allowed if *either* a matching ACL or a matching grant permits it, so a stale wildcard ACL can silently undermine grants meant to restrict something.

**Policy tests** (the `tests` block) are assertions evaluated on every save or CI push: each test names a `src` and lists `accept` (must-be-reachable) and `deny` (must-not-be-reachable) destination:port pairs. If any test fails, the entire policy update is rejected — this is what makes "policy as code" an enforced guarantee rather than a slogan. The habit that prevents real incidents: write *more* deny tests than accept tests, since the risk in a growing policy is accidental over-grant, not under-grant. A concrete worked example: `tagOwners` declares `tag:web` and `tag:db`; a grant allows `tag:web → tag:db` on `tcp:5432` only; a test asserts that path is `accept`ed and that `tag:db:22` (SSH) and `tag:db:80` from `tag:web` are `deny`ed, plus that `autogroup:member` (ordinary humans) can't reach the DB tier directly at all. Because policy tests run as static analysis against the rules (not against live traffic), they execute in milliseconds and can block a bad policy before it's ever live.

The recommended operational practice is **GitOps**: store the policy file in a private Git repository, review changes via pull request, and run `tailscale policy test` (or the official `tailscale/gitops-acls` GitHub Action) in CI on every change, applying validated changes to the tailnet automatically on merge.

**Prove it:** Write a policy file defining `tag:web` and `tag:db`, using Grants to allow the web tier to reach the db tier on exactly one port and nothing else, with an ACL test block proving a disallowed path is denied. Verify the policy saves cleanly in the admin console.

---

## Level 7 — Bridging Networks: Subnet Routers and Exit Nodes

**Capability:** Expose non-Tailscale LAN devices into the tailnet, and route all internet traffic through a chosen node.

**Concepts in this level's cluster:** subnet routers advertising CIDR routes so non-Tailscale devices become reachable; route approval in the admin console; exit nodes routing all internet traffic; `--advertise-routes`, `--advertise-exit-node`, `--exit-node`; overlapping subnets and the 4via6 feature; site-to-site connectivity.

### Teaching

A **subnet router** is a Tailscale node that bridges a physical LAN it sits on into the tailnet, so devices on that LAN — printers, NAS boxes, legacy servers with no Tailscale client — become reachable by their real IPs without installing anything on them. Mechanically, `tailscale set --advertise-routes=192.168.1.0/24` tells the coordination server "route packets for this CIDR to me." Crucially, this advertisement is **not** automatically propagated — an admin must explicitly approve it in the admin console first (or via an `autoApprovers` policy stanza for automated infrastructure). This is a deliberate safety gate: without it, any compromised node could declare itself the router for an arbitrary subnet and hijack traffic. Once approved, clients must also opt in on their own side with **`--accept-routes`** — enabled by default on Windows/macOS/iOS/Android, but requiring an explicit flag on Linux (so server operators aren't surprised by silently-overridden routing tables).

On the router itself, the Linux kernel needs **IP forwarding** enabled (`net.ipv4.ip_forward`); without it, packets destined for the LAN are simply dropped as not addressed to this machine. The router also typically performs **masquerade (source NAT)**, rewriting the source IP of forwarded packets to its own LAN address — otherwise the LAN device would see a reply-destination of `100.x.x.x`, have no route back to it, and drop the response.

An **exit node** solves a different problem: it advertises the two default routes, `0.0.0.0/0` and `::/0`, so a client selecting it routes *all* internet-bound traffic through that node — useful for privacy or for presenting a known egress IP. Tailscale automatically carves out exceptions so control-plane and DERP traffic bypass the exit-node tunnel (otherwise the control plane would try to route through itself). Enable with `--advertise-exit-node` (still requires admin approval), select with `--exit-node=<name>` on the client, and disable with `--exit-node=` (empty).

**4via6** solves the overlapping-subnet problem in multi-site deployments: if Site A and Site B both advertise `192.168.1.0/24` (extremely common, since it's a default home-router range), the tailnet can't distinguish them by CIDR alone. 4via6 deterministically encodes a site ID plus the original IPv4 address into a unique IPv6 address (`tailscale debug via <site-id> <cidr>`), so each site's devices become unambiguously addressable even with identical IPv4 ranges. MagicDNS can even synthesize human-readable names for these addresses. Requires Tailscale v1.24+ on the subnet router; check current docs for exact plan availability.

Two or more subnet routers can advertise the same CIDR for **high availability** — Tailscale treats the oldest as primary and fails over (roughly 15 seconds) if it goes offline; regional routing on higher-tier plans routes clients to the nearest healthy router instead of one global primary. One important gotcha: don't enable `--accept-routes` on a standby router sharing routes with a peer in the same region, or it will inefficiently route its own local traffic through the other router. Combining subnet routers at two physical sites, each exposing the other's LAN, gives you **site-to-site connectivity** without dedicated VPN hardware.

**Prove it:** Set up a subnet router to expose a LAN CIDR, approve the route, reach a non-Tailscale LAN device from a remote node, then configure an exit node and verify your egress IP changes when you select it with `--exit-node`.

---

## Level 8 — Making the Mesh Connect: NAT Traversal, DERP, and Peer Relays

**Capability:** Diagnose whether a connection is direct or relayed, understand why, and know how to fix it.

**Concepts in this level's cluster:** why direct connections are hard (NAT, firewalls); the disco protocol and magicsock adaptive transport; STUN-style endpoint discovery; port-mapping via UPnP-IGD/NAT-PMP/PCP; DERP relays as encrypted fallback; the start-on-DERP-then-upgrade-to-direct pattern; Peer Relays as a higher-throughput relay option; reading `tailscale ping` / `netcheck`.

### Teaching

NAT was designed for client-initiated traffic (you send a request out, a reply is allowed back). It was never designed for two machines behind *separate* NATs to initiate connections to each other simultaneously — neither has a stable, externally reachable address, and routers silently drop unsolicited inbound packets. NAT types fall on a spectrum: **full-cone/endpoint-independent NAT (easy)** assigns a stable external port regardless of destination, so simple discovery suffices; **port-restricted cone NAT (medium)**, common on home routers, requires simultaneous **hole-punching** — both peers fire packets at each other's discovered endpoint at the same instant, so each router sees an "outbound" connection and opens a matching inbound mapping; **symmetric/address-and-port-dependent NAT (hard)** assigns a fresh randomized port for every destination, defeating hole-punching entirely because neither side can predict the port the other will get. `tailscale netcheck` reports this directly as `MappingVariesByDestIP: true`.

Before any hole-punching can happen, each device must learn its own external address via a **STUN**-style exchange (RFC 5389/8489) — probing DERP servers, which double as STUN servers, from multiple interfaces to gather a set of candidate endpoints. In parallel, Tailscale tries to negotiate an explicit stable mapping via **UPnP-IGD**, **NAT-PMP**, or **PCP** (the modern successor to NAT-PMP) — if the router supports and has one enabled, this sidesteps the symmetric-NAT problem entirely by creating a predictable external port. (UPnP has a security downside worth naming: it lets *any* LAN device — including malware — request port forwards; NAT-PMP/PCP are narrower in scope.) `netcheck`'s `PortMapping` field shows what was detected.

Once candidate endpoints exist on both sides, the **disco** protocol (built into **magicsock**) runs authenticated ping/pong probes to each candidate — authenticated with node keys so a man-in-the-middle can't spoof them — confirming both reachability and peer identity. **magicsock** is Tailscale's custom adaptive UDP transport sitting beneath WireGuard: it continuously monitors path health, races multiple working paths and keeps the lowest-latency one, and can silently migrate an active session to a better path without WireGuard or the application noticing.

When no direct path can be found — most commonly symmetric NAT on one or both sides, or outbound UDP blocked entirely — traffic falls back to **DERP** (Designated/Detoured Encrypted Relay for Packets). DERP runs as a TCP-over-TLS relay, typically on port 443, which is why Tailscale works even in heavily locked-down networks where only outbound 443 is permitted. The critical property, worth restating precisely because it's easy to doubt: DERP servers forward already-encrypted WireGuard ciphertext and **cannot decrypt it**, because session keys never leave the two communicating devices. Every connection actually **starts** on DERP (so you get connectivity immediately, without waiting for NAT traversal to finish) and races to upgrade to direct in the background — the pattern is "start relayed, upgrade to direct," never the reverse. If direct traversal keeps failing, DERP simply remains the permanent path, with identical security properties to a direct connection — only latency differs.

**Peer Relays** (introduced October 2025) add a middle tier: a node inside your own tailnet, designated via a grant policy, that can relay traffic for other nodes at throughput much closer to a direct connection than a geographically-distant shared DERP server can offer — valuable for high-throughput workloads (database replication, media streaming) stuck behind hard NAT. magicsock tries available peer relays before falling back to DERP. Configuration requires an explicit grant in the policy file naming which sources may use which relay nodes — simply tagging a node is not sufficient.

Reading the tools: `tailscale ping <peer> --c 5` (run several rounds, since the first pong is almost always via DERP while disco races in the background) reports the path as `via DERP(region)`, `via peer-relay(ip:port)`, or `via ip:port` (a bare address = direct, the goal). `tailscale netcheck` reports UDP availability, IPv4/IPv6 reachability, `MappingVariesByDestIP`, detected `PortMapping` protocols, and per-region DERP latency — run it on **both** sides of a stuck connection, since NAT traversal is inherently a two-sided problem. Concrete fixes: enable NAT-PMP/PCP on the router and restart Tailscale to renegotiate; open a firewall pinhole for inbound/outbound UDP 41641; or, if direct is structurally impossible, deploy a peer relay.

**Prove it:** Use `tailscale ping` and `tailscale netcheck` to determine whether two nodes have a direct or relayed connection, identify the NAT/firewall reason when it's relayed, and describe one concrete change (a firewall rule, port-mapping enablement) that could promote it to direct.

---

## Level 9 — Exposing and Accessing Services: Serve, Funnel, and Tailscale SSH

**Capability:** Publish services privately or publicly with automatic HTTPS, and replace SSH key management with identity-based access.

**Concepts in this level's cluster:** Tailscale Serve publishing a local service privately within the tailnet with automatic HTTPS; Tailscale Funnel exposing a service to the public internet through Tailscale's edge; the PROXY protocol for preserving client source IP; Tailscale SSH where the control plane authorizes and authenticates SSH via tailnet identity; check mode and session recording; security tradeoffs of each.

### Teaching

Think of these as three concentric circles of exposure. **Tailscale Serve** runs a local reverse-proxy on the device: `tailscale serve 3000` listens on 443 at the device's MagicDNS name and forwards to `localhost:3000`, with a TLS certificate provisioned via a DNS-01 ACME challenge (the control plane sets the necessary DNS TXT record; your private key never leaves the device). Access is tailnet-private *by construction* — the MagicDNS name resolves only to a Tailscale IP, unreachable from the public internet — and your existing grants (Level 6) still govern who inside the tailnet can actually reach it. Serve can also proxy a static directory or a literal text response, and `--bg` makes the config persist beyond the invoking terminal session; `tailscale serve status` inspects current state.

**Tailscale Funnel** extends Serve by punching a hole through Tailscale's edge so the *public* internet can reach the same endpoint. Mechanically: Tailscale advertises your `.ts.net` hostname in public DNS pointing at a Funnel relay server; a public client's HTTPS connection to that hostname reaches the relay, which opens an encrypted tunnel back to your device; the relay is a TCP passthrough that cannot decrypt payload (same DERP-style guarantee). Hard constraints: only ports 443, 8443, and 10000 are allowed; TLS is mandatory; and your tailnet policy must carry the `funnel` node attribute for the relevant tag/node. By default your backend sees the *relay's* IP, not the real visitor's — if you need genuine client IPs (rate limiting, logging), enable the **PROXY protocol** (`--proxy-protocol=v1`), but your backend must be explicitly configured to parse it (nginx: `proxy_protocol on`; Caddy: a `proxy_protocol` listener wrapper) or requests will be garbled. Because Funnel URLs are publicly resolvable, expect them to be crawled/scanned — never rely on URL obscurity, and add real application-layer auth before funneling anything sensitive.

**Tailscale SSH** replaces distributed `authorized_keys` entirely: `tailscale set --ssh` makes `tailscaled` intercept connections to port 22 on the device's Tailscale IP and authenticate them using the connecting node's already-established WireGuard/tailnet identity rather than handing off to `sshd`'s key verification (conventional `sshd` keeps working unaffected on the public/LAN IP in parallel). Access is governed by an `ssh` block in the policy file, where each rule specifies: **`action`** — `"accept"` (immediate, relying purely on current tailnet identity) or `"check"` (requires a fresh IdP re-authentication, including any MFA your IdP enforces, before the session is granted — mandatory practice for root or production access); **`src`** (users/groups/tags allowed to initiate); **`dst`** (destination tags or `autogroup:self`, never bare `*`); **`users`** (which Unix accounts are reachable — `autogroup:nonroot` is the sane least-privilege default); and, for `"check"` rules, **`checkPeriod`** (how long a successful check is cached before re-prompting, from 1 minute to 168 hours, or `"always"` to force fresh auth on every single connection). Revoking someone's tailnet membership or tightening the policy revokes SSH access instantly — no key-rotation ceremony anywhere.

**Session recording** streams terminal output (screen content, not keystrokes) in asciinema-compatible format to a designated **recorder node** (tagged, running `tsrecorder`, writing to local disk or S3-compatible storage) for compliance/audit. `enforceRecorder: true` denies the session outright if no recorder is reachable ("fail closed" — the right default for regulated environments); the default `false` lets sessions proceed unrecorded if recorders are down ("fail open"). A web-based **SSH Console** in the admin console offers the same policy-enforced access without any local SSH client setup.

**Prove it:** Use Serve to expose an internal web app over HTTPS to your tailnet, then evaluate whether Funnel is appropriate to make it public (state the threat model). Separately, configure Tailscale SSH so access is governed by a grants/ACL rule keyed on identity or tags — not distributed SSH keys.

---

## Level 10 — The Security Model: Key Expiry, Tailnet Lock, and Architecting Trust

**Capability:** Threat-model the control plane precisely and design a full, defensible tailnet security architecture.

**Concepts in this level's cluster:** threat model of the control plane; node key expiry (default 180 days; re-auth flow); tagged devices have key expiry disabled by default; data-plane key rotation vs. node key expiry; Tailnet Lock requiring trusted signing nodes to admit new node keys; TOFU bootstrapping; tailnet-wide design — least-privilege grants, tag taxonomy, ephemeral nodes for CI, audit logging/network flow logs, segmentation; managed vs. self-hosted control.

### Teaching

Everything in this level rests on keeping **three distinct key types** straight, since they have entirely different lifecycles and management concerns. **WireGuard session keys** are ephemeral, generated per-handshake via Diffie-Hellman, rotate roughly every two minutes automatically, are never stored anywhere, and are never a management concern — this is the layer that gives Tailscale its "the control plane literally cannot decrypt your traffic" property, unconditionally. **Node keys** are the long-lived X25519 identity keypairs registered with the coordination server at enrollment; these are what expire — 180 days by default for user-owned devices (verify current default), forcing periodic re-authentication as a hygiene measure so a stolen credential doesn't persist forever. **Auth keys** are separate again: one-time or limited-use enrollment tokens with their own configurable expiry that governs only the *enrollment window*, not the device's ongoing access once enrolled — conflating the two is a common and consequential mistake.

**Key expiry** is deliberately not a cryptographic requirement but a security-hygiene forcing function. Two design choices manage its operational cost: **tagged nodes have key expiry disabled by default** (there's no human to click through re-auth on a server meant to run indefinitely — you now rely on your policy file and control-plane trust instead, so pair this with monthly node audits and flow-log anomaly alerts), and **ephemeral nodes expire on disconnect** rather than on a timer, eliminating the orphan-key problem for CI/containers entirely.

**Tailnet Lock** is the architecturally most significant security feature, because it removes the coordination server from the trust chain for node admission. Normally, when the coordination server says "trust node X's public key," peers simply do. Tailnet Lock introduces a **Tailnet Key Authority (TKA)** — an append-only, cryptographically signed log of trusted node keys that only a quorum of **signing nodes** (devices whose signing keys you personally control, never transmitted to the coordination server) can extend. The coordination server distributes TKA updates but cannot forge them, because it never possesses a signing key. Bootstrapping uses **Trust-on-First-Use (TOFU)**: `tailscale lock init` on an already-enrolled node generates its signing key and initializes the log with all currently-enrolled nodes signed in; `tailscale lock add` designates additional signing nodes for redundancy. After initialization, **any new node's key must be countersigned by a signing node before peers accept it** — meaning a fully compromised coordination server cannot unilaterally admit a rogue device. The operational cost is real and worth naming honestly: you need at least one signing node online to add any new device, and initializing with only a single signing node is a serious mistake (losing it means you can never add another device) — always bootstrap with at least two, in separate physical locations.

**Grants for security architecture** (building on Level 6): tag-based grants survive personnel changes (a rule from `tag:ci-runner` to `tag:production-db` doesn't rot when engineers join or leave, unlike a rule keyed to a specific person's email), encode intent explicitly and auditably, and let you start broad and tighten incrementally toward true least privilege without a rewrite.

**Audit logging** has two genuinely distinct surfaces, worth not conflating: **configuration audit logs** record who changed the tailnet's config itself — policy edits, node approvals, key-expiry changes — answering governance questions like "who approved that server?" **Network flow logs** record which node communicated with which other node, on what port, for how long, and how much data — metadata about the fact of communication, never content (Tailscale genuinely cannot see content, as established in Levels 2–3). Both are plan-gated (verify current availability) and both can stream to an external SIEM; flow logs retain only ~30 days natively, so any organization with a real incident-response SLA needs to stream to durable storage from day one, not as a future improvement.

**Managed vs. self-hosted** is a genuine, non-obvious tradeoff, not a default-good-vs-bad choice: managed Tailscale means trusting Tailscale, Inc.'s SOC 2-audited, globally available infrastructure — for most organizations the residual risk (an insider or breach forging node keys, absent Tailnet Lock) is acceptable given the operational benefit. **Headscale** shifts that trust from "the vendor" to "your own ability to operate infrastructure securely" — appropriate given real operational maturity and/or regulatory requirements, actively harmful if a single unpatched Headscale instance becomes your new highest-value target.

Putting it together, a real security architecture states an explicit **threat model** first (credible adversaries, crown-jewel assets, acceptable blast radius for one compromised node — you cannot design controls without naming what you fear), then derives: a **tag taxonomy** mapping every machine class to a role-and-environment tag (never share a tag between CI runners and long-lived infrastructure — a CI compromise shouldn't imply database access); a **grants policy** built from deny-all upward; a **per-device-class key-expiry table** (default expiry for personal laptops, disabled-but-audited for tagged servers, ephemeral for CI, possibly explicit re-auth schedules for high-privilege subnet routers/exit nodes); a **reasoned Tailnet Lock decision** (most organizations legitimately answer "not warranted" — that's a valid, defensible outcome if documented against the stated threat model, not an oversight); and **audit/flow logging with SIEM streaming and at least one concrete alert rule** (e.g., any policy change outside a change window).

**Prove it:** Produce a one-page security architecture for a real org: a tag taxonomy and grants policy, key-expiry and re-auth strategy, whether Tailnet Lock is warranted and how it's bootstrapped, plus audit/logging and ephemeral-node choices — and justify each decision against a stated threat model.

---

## Glossary

**ACL (Access Control List)** — The legacy tailnet policy rule format (`src`/`dst`/`ports`, port embedded in `dst`). Frozen for new features but supported indefinitely; superseded by Grants.

**ACL tests / Policy tests** — Assertions in the `tests` block naming a source and its required `accept`/`deny` destinations. Run on every policy save; a failing test rejects the whole update.

**Advertise routes** — A subnet router announcing a CIDR to the coordination server via `--advertise-routes`; requires separate admin approval before other nodes see it.

**Auth key** — A pre-generated token (`tskey-auth-...`) letting a device join without interactive SSO. One-time, reusable, ephemeral, and pre-authorized are independent configurable properties.

**Autogroup** — A built-in, automatically-maintained set of nodes: `autogroup:member` (all human-identity nodes), `autogroup:tagged` (all tagged nodes), `autogroup:admin`, `autogroup:internet`, `autogroup:self`, `autogroup:nonroot`.

**CGNAT range (100.64.0.0/10)** — RFC 6598 block Tailscale reuses for stable tailnet IPs; not publicly routable.

**Check mode** — A Tailscale SSH `action: "check"` rule requiring fresh IdP re-authentication before a session, cached for `checkPeriod`.

**Coordination server** — Tailscale's central control-plane service; stores/distributes public keys and policy; never sees plaintext traffic.

**Control plane** — The management layer (coordination server + `controlclient`): identity, key distribution, policy, network maps.

**Data plane** — The layer carrying actual traffic: WireGuard tunnels between peers (direct or via DERP/peer relay).

**Deny-by-default** — Tailscale's baseline posture: absence of an explicit allow rule means the connection is blocked.

**DERP (Designated/Detoured Encrypted Relay for Packets)** — Tailscale's TLS/443 relay servers, used as the immediate starting path for every connection and the permanent fallback when direct fails. Cannot decrypt traffic.

**Device approval** — Optional tailnet setting holding new devices in a pending state until admin approval; pre-authorized keys bypass it.

**Direct vs. relayed connection** — Direct = peer-to-peer WireGuard UDP; relayed = via peer relay or DERP.

**disco protocol** — Tailscale's authenticated ping/pong path-discovery protocol, layered on magicsock.

**Ephemeral node** — A device enrolled with an ephemeral auth key, auto-removed from the tailnet shortly after disconnecting.

**Exit node** — A node advertising `0.0.0.0/0`/`::/0`, routing a client's entire internet-bound traffic through it.

**4via6** — Encodes a site ID + IPv4 address into a unique IPv6 address to resolve overlapping-subnet collisions across sites.

**Grant** — The modern policy primitive: `src`, `dst`, `ip` (ports/protocols), plus `app`, `via`, `srcPosture`. Receives ongoing feature development.

**Group** — A manually-maintained named list of users in the policy file (`groups` key).

**Headscale** — An open-source, self-hosted reimplementation of the coordination server; unchanged WireGuard data plane, some features (e.g. Funnel) missing.

**HuJSON** — "Human JSON": JSON plus comments and trailing commas, used for the tailnet policy file.

**Identity provider (IdP)** — External SSO service (Google, Entra ID, Okta, GitHub, OneLogin, custom OIDC) that Tailscale delegates all human authentication to.

**Key expiry** — Automatic node-key invalidation after a configurable period (default 180 days for user devices; disabled by default for tagged devices).

**Least privilege** — Granting only the minimum access required; enforced via granular grants/tags/autogroups.

**MagicDNS** — Automatic DNS naming for every tailnet device via a local resolver at `100.100.100.100`.

**magicsock** — Tailscale's adaptive UDP transport beneath WireGuard; handles path discovery, switching, and relay fallback transparently.

**Mesh VPN** — Topology where every node connects directly to every other node, vs. hub-and-spoke's central gateway.

**NAT traversal** — Techniques (STUN, port mapping, disco hole-punching) for establishing direct UDP connections through NAT; DERP is the fallback when it fails.

**NAT-PMP / PCP** — Protocols for requesting a port mapping from a NAT router; PCP is the modern successor to NAT-PMP.

**netcheck** — `tailscale netcheck`: diagnoses NAT type, UDP reachability, port-mapping support, and DERP latency.

**Network flow logs** — Metadata-only logs of which node talked to which, exportable to SIEM; no payload content.

**Node key** — The WireGuard keypair identifying a device; public half distributed via the coordination server; subject to expiry.

**Node key rotation** — Generating a fresh node keypair, typically triggered by re-authentication after expiry.

**Noise protocol** — WireGuard's handshake framework (`Noise_IKpsk2` variant), providing forward secrecy and mutual authentication.

**OIDC (OpenID Connect)** — The identity layer on OAuth 2.0 used for custom/enterprise IdP integration.

**Overlay network** — A virtual network (the tailnet) built atop the physical internet, ignoring physical topology.

**Peer relay** — A tailnet member node volunteering as a higher-throughput relay tier, preferred over DERP when direct fails. Requires a grant policy.

**Pre-authorized device** — A device joining via a key flagged to bypass device approval.

**PROXY protocol** — A header preserving the original client IP through Serve/Funnel, must be explicitly supported by the backend.

**Public/private keypair** — Curve25519 asymmetric keys underlying every node's WireGuard identity; private half never leaves the device.

**Re-authentication** — Renewing tailnet membership (typically via SSO) after node key expiry; generates a new keypair.

**Route approval** — Required admin action after a subnet router advertises routes, before other nodes can use them.

**Reusable key** — An auth key usable for multiple device enrollments until expiry/revocation.

**SCIM** — Protocol syncing users/groups from an IdP into Tailscale automatically (select IdPs, higher-tier plans).

**Session recording** — Tailscale SSH feature capturing terminal output to a recorder node in asciinema format.

**Signing node** — A device holding a TKA signing key, able to countersign new node keys under Tailnet Lock.

**Site-to-site** — Connecting two physical sites' subnets via subnet routers at each end.

**Split DNS** — Routing queries for specific domains to a chosen nameserver while other queries go elsewhere.

**SSO (Single Sign-On)** — Authenticating once via IdP for tailnet access; Tailscale stores no passwords.

**STUN** — Protocol for a device to learn its own public IP/port as seen externally; used in endpoint discovery.

**Subnet router** — A node advertising a physical LAN's CIDR into the tailnet.

**Tag** — A role label (`tag:server`) applied to a device, removing personal ownership and governing access via policy.

**Tag owner** — Users/groups authorized (via `tagOwners`) to apply a specific tag.

**tailscaled** — The background daemon on every node; orchestrates control-plane communication and the WireGuard data plane.

**Tailnet** — The private network formed by all devices under one Tailscale account.

**Tailnet Key Authority (TKA)** — The append-only signed log of trusted node keys underlying Tailnet Lock.

**Tailnet Lock** — Requires new node keys to be signed by trusted signing nodes before acceptance, even by a compromised coordination server.

**Tailnet policy file** — The single HuJSON document defining all access rules, groups, tags, DNS settings, and tests.

**Tailscale Funnel** — Exposes a Serve-published service to the public internet via Tailscale's edge relays (ports 443/8443/10000 only).

**Tailscale ping** — Diagnostic peer ping reporting direct vs. relayed path, latency, and DERP region/peer relay.

**Tailscale Serve** — Publishes a local port/file/text to tailnet members only, over automatic HTTPS via MagicDNS certs.

**Tailscale SSH** — Authenticates/authorizes SSH via tailnet identity and policy grants instead of distributed SSH keys.

**ts.net domain** — The public DNS domain under which tailnet MagicDNS names are registered, enabling real HTTPS certs.

**UPnP-IGD** — A router protocol for automatic port forwarding; convenient but broader security exposure than NAT-PMP/PCP.

**WireGuard** — The kernel-level VPN protocol underlying all Tailscale data-plane encryption; Noise handshake + ChaCha20-Poly1305.

**Zero trust** — The security model requiring authentication/authorization for every connection regardless of network location; Tailscale implements this via node identity plus deny-by-default policy.
