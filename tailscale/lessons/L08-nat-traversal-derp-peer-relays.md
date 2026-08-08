# Making the Mesh Connect: NAT Traversal, DERP, and Peer Relays
> **The plumber's tour**: Every Tailscale connection starts relayed and races to go direct — here is exactly how that race works, why it sometimes fails, and how to read the outcome.

**Tier:** Advanced  ·  **Lesson handle:** Use `tailscale ping` and `tailscale netcheck` to determine whether two nodes have a direct or relayed connection, identify the NAT/firewall reason when it is relayed, and describe one concrete change (port mapping, firewall rule) that could promote it to direct.

---

## Intuition

Picture two people trying to have a private conversation at a loud party. They could walk across the room and whisper directly — fast, private, ideal. But the room is full of bouncers (NAT routers and firewalls) who only let people through if they were already on a guest list. So before the direct conversation can happen, both people shout through a mutually trusted intermediary standing in the doorway. The intermediary relays their words without understanding them — the message is in a private code only the two of them know. The moment the bouncers get out of the way, the two people drop the intermediary and talk directly.

That intermediary is a DERP server. The private code is WireGuard encryption. The bouncers are NAT and firewalls. And the act of getting the bouncers to step aside is NAT traversal.

This lesson is about how Tailscale orchestrates that entire sequence: starting on DERP, racing to discover direct paths, upgrading when it can, and staying honest with you through `tailscale ping` and `tailscale netcheck` about exactly which path is in use and why.

---

## What's Actually Happening

### The problem: NAT was not designed for peer-to-peer

The internet's addressing model was built for client-server traffic. You initiate a request outward; a reply is allowed back in. NAT routers maintain a table of those outbound connections and let replies match them. What NAT was never designed to handle is two machines — both behind separate NAT routers — initiating connections to *each other* simultaneously. Neither machine has a stable, reachable public address. Neither machine knows the other's external port. And each NAT router will silently drop inbound packets that don't match an existing outbound session.

This is the fundamental problem Tailscale must solve for every peer-to-peer connection.

### NAT types: easy vs. hard

Not all NAT routers are equally difficult. The spectrum runs roughly like this:

**Full-cone / endpoint-independent NAT (easy NAT):** When your device sends a UDP packet out on port 41641, the router assigns it a stable external port — say, 51234 — and keeps that mapping open for any inbound packets. Anyone who knows `your-public-ip:51234` can reach you. Tailscale loves this. STUN tells both sides their external address/port pair, and direct communication is straightforward.

**Port-restricted cone NAT (medium NAT):** The router creates a mapping, but only allows inbound packets from the specific IP that you first contacted. This is common on home routers. Tailscale handles it with simultaneous hole-punching: both peers send packets to each other at the same time, so each router sees an outbound connection and creates a mapping. The inbound packets that arrive a moment later match those mappings and are let through. When this works, it produces a direct connection.

**Symmetric / address-and-port-dependent NAT (hard NAT):** Every outbound connection — even to a different destination at the same moment — gets its own randomized external port. There is no stable port that a peer can predict and target. Simultaneous hole-punching fails because peer B cannot know which port peer A's router will assign for packets destined to B. This is the primary culprit when Tailscale is stuck on a relayed connection. The `tailscale netcheck` output will report `MappingVariesByDestIP: true` when you are behind a symmetric NAT.

### STUN: discovering your external address

Before Tailscale can attempt hole-punching, each device needs to know what the outside world sees as its address. It learns this via a STUN-style exchange: the Tailscale client sends a probe to a DERP server (which doubles as a STUN server), and that server reports the public IP and UDP port it observed. The client also sends probes to multiple DERP servers from multiple network interfaces to collect all candidate endpoints. This is similar in concept to ICE candidate gathering in WebRTC, though Tailscale implements its own protocol rather than standard ICE.

The result is a set of *candidate endpoints* — a list of (IP, port) pairs that might be able to reach this device. These candidates are exchanged between peers through the coordination server.

### Port mapping: asking the router nicely

In parallel with STUN discovery, Tailscale also attempts to negotiate an explicit port mapping on the local router using **UPnP-IGD**, **NAT-PMP**, or **PCP** (Port Control Protocol, the modern successor to NAT-PMP). If the router supports one of these protocols and has them enabled, Tailscale asks the router to create a stable, persistent mapping: "please forward UDP packets arriving at your external port X to my internal address on port 41641." This sidesteps the symmetric NAT problem entirely, because now there *is* a stable external address for the peer to target.

The `tailscale netcheck` output shows which port mapping protocols were detected on your router under the `PortMapping` field. If you see `UPnP`, `NAT-PMP`, or `PCP` listed there, Tailscale was able to negotiate mappings and your odds of a direct connection are much higher. If the field is empty, your router either doesn't support these protocols or has them disabled — a common reason for falling back to relay.

One caveat: UPnP in particular has a poor security reputation, because it allows any device on your LAN to instruct your router to open external ports — including malware. NAT-PMP and PCP are narrower in scope. Whether to enable them is a tradeoff you make consciously; Tailscale uses them if available but does not require them.

### The disco protocol: peer-to-peer path discovery

Once both peers have a set of candidate endpoints, Tailscale's **disco** (discovery) protocol takes over. Disco is a lightweight datagram-based handshake built into magicsock. Its job is to test whether a given candidate endpoint is actually reachable and whether it belongs to the expected peer.

Disco messages are authenticated with the peer's public key, so a man-in-the-middle cannot replay or forge them. The protocol exchanges `Ping` and `Pong` messages: peer A sends a disco ping to every candidate endpoint it has for peer B; peer B replies to each one that arrived. When A receives a pong, it has confirmed: (a) that endpoint is reachable, and (b) it is actually talking to peer B, not an impersonator.

If multiple working paths are discovered — say, both IPv4 and IPv6 work, or there are multiple interfaces — Tailscale races them and keeps the path with the lowest observed latency. This is the "adaptive" part of the adaptive transport.

### magicsock: the adaptive transport layer

**magicsock** is the Go package that implements all of this. It is Tailscale's custom UDP socket that sits beneath the WireGuard layer. WireGuard thinks it is talking to a single peer endpoint; magicsock invisibly manages path discovery, path switching, and fallback. When a better path is found mid-session, magicsock migrates the connection without WireGuard (or the application above it) noticing a thing.

magicsock continuously monitors the health of the active path. If it detects that packets are being lost or latency has spiked, it re-runs path discovery in the background. This is why a connection that starts relayed may quietly upgrade to direct minutes later: magicsock found a working hole-punch after the initial attempt failed, or the NAT mapping stabilized.

### DERP: the always-available encrypted relay

**DERP** stands for Detoured Encrypted Routing Protocol. It is Tailscale's relay system of last resort — and also the starting point of every connection.

DERP is a TCP-based relay protocol that runs over TLS, typically on port 443. This means it looks like ordinary HTTPS traffic to firewalls, which is why Tailscale works even in heavily restricted environments where only port 443 outbound is allowed. When a Tailscale client cannot find a direct path, traffic flows: your device → DERP server → peer device.

The single most important thing to understand about DERP: **the relay server cannot read your traffic.** WireGuard encryption happens end-to-end between the two devices using keys that never leave those devices. The DERP server receives already-encrypted WireGuard packets, looks up the destination public key in its connection table, and forwards the packet blindly. It is a dumb forwarder of ciphertext. This is not a performance optimization — it is a fundamental architectural guarantee: Tailscale the company cannot inspect your traffic even when it is flowing through Tailscale's own servers.

DERP servers are deployed globally by Tailscale in multiple regions. The client measures latency to each DERP region on startup (visible in `tailscale netcheck` output) and selects the lowest-latency region as its "home" DERP server. Peers that share a home DERP server get lower relay latency; peers in different regions relay through their respective home servers with a hop between them.

The connection flow for every new peer pair is:

1. Both devices register with their home DERP server, effectively saying "I am reachable here."
2. Device A wants to reach device B. A sends the first packets to B via DERP immediately — no waiting. Traffic starts flowing.
3. Simultaneously, magicsock begins disco path discovery in the background.
4. If a direct path is found, magicsock switches to it transparently. The DERP relay stops seeing traffic for this session.
5. If no direct path is found (e.g., symmetric NAT on both sides), DERP continues as the permanent relay.

This "start on DERP, upgrade to direct" pattern means you never wait for NAT traversal to succeed before getting connectivity. The worst case is slower; the best case is fast. You are never stuck waiting.

```mermaid
sequenceDiagram
    participant A as Device A
    participant D as DERP relay
    participant B as Device B
    A->>D: WireGuard packet, encrypted, via TLS/443
    D->>B: forward packet, still encrypted
    Note over A,B: magicsock disco path discovery in background
    A->>B: disco ping to candidate endpoint
    B-->>A: disco pong, path confirmed
    Note over A,B: magicsock switches to the direct path
    A->>B: WireGuard packet, direct UDP
```
*Every connection starts on DERP for instant connectivity, then silently upgrades to direct once disco confirms a working path.*

### Peer relays: your own infrastructure as a relay tier

Introduced in October 2025, **Tailscale Peer Relays** add a middle tier between direct connections and DERP. A peer relay is a node in your own tailnet that you designate to relay traffic for other nodes. When a direct connection between A and B fails, magicsock tries any available peer relays in the tailnet *before* falling back to DERP.

Why does this matter? DERP servers are shared infrastructure with throughput limits. Peer relays are your own hardware, on your own network, sized however you like. Early users report throughput close to that of a direct connection — potentially orders of magnitude higher than a DERP relay — making peer relays valuable for high-throughput workloads behind strict NAT, such as database replication or media streaming within a corporate network.

Peer relays are configured via a grant policy in the tailnet policy file (see L06 on ACLs and grants). You tag designated relay nodes and write a grant that allows specific source devices to use those relay nodes. Tailscale then advertises the peer relay's address to the tailnet, and magicsock tries it as a candidate path during discovery.

The `tailscale ping` output reveals which relay tier a connection is using. A peer relay appears as:

```
pong from hostname (100.x.x.x) via peer-relay(198.51.100.5:7777) in 12ms
```

A DERP relay appears as:

```
pong from hostname (100.x.x.x) via DERP(iad) in 38ms
```

A direct connection appears as:

```
pong from hostname (100.x.x.x) via 203.0.113.42:41641 in 4ms
```

The presence of a raw IP:port in `via` is the tell for a direct path. The `DERP(iad)` label names the region code of the DERP server being used. `peer-relay(...)` names the relay node's address.

---

## The Workflow (copy this)

The goal: run `tailscale ping` between two nodes, read the connection type, use `tailscale netcheck` to diagnose why it is relayed if needed, and identify one actionable change.

**1. Confirm both nodes are in the tailnet**

```
tailscale status
```

Both devices should appear with a `100.x.x.x` address and status `active`. If a device is offline, troubleshoot authentication and connectivity first (L01 and L04).

**2. Run tailscale ping against the target node**

On the source node, ping the target by hostname or Tailscale IP. Use several rounds so magicsock has time to attempt path upgrade:

```
tailscale ping --c 5 target-hostname
```

Read the output:
- `via DERP(region)` — traffic is relayed through Tailscale's infrastructure. Note the region code.
- `via peer-relay(ip:port)` — traffic is relayed through your own peer relay node.
- `via ip:port` (a bare public IP and port number) — direct connection. This is the goal.

If the first ping shows DERP and later pings show direct, magicsock upgraded the path mid-run. That is normal and healthy.

**3. If stuck on DERP, run netcheck on both nodes**

On the source node:

```
tailscale netcheck
```

Read the key fields:

```
Report:
  * UDP: true
  * IPv4: yes, 203.0.113.42:41641
  * IPv6: no
  * MappingVariesByDestIP: true      ← symmetric NAT
  * PortMapping: UPnP                ← port mapping available
  * DERP latency:
    - iad: 12ms
    - ord: 28ms
    - lax: 55ms
```

Run the same on the *target* node. You need both sides' NAT posture to understand why the connection is relayed.

**4. Interpret the diagnostic**

| Condition | Meaning | Likely fix |
|---|---|---|
| `MappingVariesByDestIP: true` on one side | That side is behind symmetric NAT | Enable UPnP/NAT-PMP on router, or add firewall pinhole rule |
| `MappingVariesByDestIP: true` on both sides | Hard NAT on both ends — direct is nearly impossible | Accept DERP, or put a subnet router/peer relay near one side |
| `UDP: false` | Outbound UDP is blocked | Open outbound UDP 41641 on local firewall |
| `PortMapping:` empty | Router doesn't support UPnP/NAT-PMP/PCP | Enable NAT-PMP or PCP in router admin UI |
| IPv6 available on both sides | IPv6 often bypasses NAT entirely | Ensure IPv6 is not blocked by a firewall rule |

**5. Make the change**

Choose one intervention based on step 4. Common options:

*Option A — Enable NAT-PMP or PCP on the router:* Log into the router admin interface and enable NAT-PMP or PCP (not necessarily UPnP, which has wider security implications). Restart Tailscale on the affected node (`sudo tailscale down && sudo tailscale up`) so it renegotiates the port mapping.

*Option B — Open a firewall pinhole:* If a corporate or cloud firewall is blocking inbound UDP 41641, add a rule allowing it for the node's IP. On a Linux host with `ufw`:

```
sudo ufw allow 41641/udp
```

On a cloud security group (AWS, GCP, Azure), add an inbound rule: UDP, port 41641, source 0.0.0.0/0 (or the specific CIDR if you know it).

*Option C — Deploy a peer relay:* If direct is structurally impossible (symmetric NAT on both sides, no ability to change router settings), designate a well-connected node as a peer relay via a grant policy in your tailnet ACL. Traffic will still be relayed, but through your own hardware at much higher throughput than DERP.

**6. Verify the change**

Re-run `tailscale ping` and `tailscale netcheck`. Confirm the connection type changed. A successful promotion to direct should show `via ip:port` consistently across multiple pings.

---

## Produce the Artifact

Fill in this diagnostic worksheet after running the commands above on your own two nodes.

```
## Tailscale Connection Diagnostic

### Source node: _______________
tailscale ping output (first pong):
  via: [ ] DERP(________)   [ ] peer-relay(_____:_____)   [ ] direct(_____:_____)
  latency: _______ ms

tailscale netcheck:
  UDP: _______
  IPv4: _______
  IPv6: _______
  MappingVariesByDestIP: _______
  PortMapping: _______
  Lowest-latency DERP region: _______ (_______ ms)

### Target node: _______________
tailscale netcheck:
  UDP: _______
  MappingVariesByDestIP: _______
  PortMapping: _______

### Connection type conclusion:
[ ] Direct — both sides easy NAT or port mapping available
[ ] Peer relay — direct not possible; peer relay in tailnet
[ ] DERP — hard NAT or UDP blocked; relay is permanent fallback

### If relayed: root cause
_________________________________________________________

### Change attempted to promote to direct (or explain why not possible):
_________________________________________________________

### Result after change:
_________________________________________________________
```

---

## Pitfalls

**Pitfall 1: Assuming "first ping via DERP" means "stuck on DERP"**

magicsock upgrades paths asynchronously. The very first pong will almost always be via DERP because that is where traffic flows while disco runs in the background. Run at least five pings (`--c 5`) and watch whether later pings switch to direct. If they do, everything is working correctly.

**Pitfall 2: Only running netcheck on one side**

NAT traversal is a two-sided problem. If the source node has easy NAT but the target node has symmetric NAT, direct will fail — and you won't know why until you check both. Always run `tailscale netcheck` on both nodes.

**Pitfall 3: Enabling UPnP without understanding the security tradeoff**

UPnP lets *any* device on your LAN open external ports on your router. That includes malware. If you are on a home network you control, the risk is low. If you are on a corporate LAN, enabling UPnP to help Tailscale may violate security policy. Prefer NAT-PMP or PCP, which are narrower in scope, or use the pinhole firewall approach instead.

**Pitfall 4: Opening only TCP 443 and wondering why direct UDP fails**

DERP runs on TCP 443 and is how Tailscale gets connectivity in any network. But *direct* WireGuard connections use UDP, typically on port 41641. If your firewall allows outbound TCP 443 but blocks outbound UDP, Tailscale will work (via DERP) but will never go direct. Opening outbound UDP 41641 (or even all outbound UDP) allows direct connections to form.

**Pitfall 5: Confusing DERP region latency with end-to-end latency**

The latency values in `tailscale netcheck` are your device's latency to each DERP *server*, not to your peer. If your peer is in the same city but behind a geographically distant DERP server, the relayed latency will be higher than the DERP server's local latency suggests. Read peer latency directly from `tailscale ping`.

**Pitfall 6: Expecting peer relay to be automatic without a grant policy**

Peer relays must be explicitly configured with a grant in the tailnet policy file. Simply tagging a node is not enough — you must write a grant that specifies which source devices can use which relay nodes. Without the grant, the relay node is reachable as a normal tailnet device but will not be used as a relay for other traffic. Check current Tailscale docs for the exact grant syntax, as this feature is actively evolving.

**Pitfall 7: Forgetting that DERP is still end-to-end encrypted**

Some people treat DERP-relayed connections as "less secure" and try to avoid them for that reason. This is a misunderstanding. The WireGuard encryption between your two devices is identical whether the path is direct or DERP-relayed. The DERP server only ever sees opaque ciphertext. A DERP-relayed connection and a direct connection have the same security properties; the difference is purely performance.

---

## Terms Used

**magicsock** — Tailscale's adaptive UDP socket layer that sits below WireGuard. It manages path discovery, endpoint selection, relay fallback, and silent path migration. WireGuard is unaware of which physical path magicsock has chosen.

**disco** — Tailscale's peer-to-peer path discovery protocol. Sends authenticated ping/pong datagrams to candidate endpoints to test reachability and verify peer identity before committing to a path.

**STUN (Session Traversal Utilities for NAT)** — A protocol for a device to discover its own public IP address and port as observed by an external server. Tailscale uses DERP servers as STUN servers during endpoint discovery.

**Hole-punching** — A NAT traversal technique in which both peers simultaneously send packets to each other's discovered public endpoint, causing each NAT router to create a mapping that allows the incoming packets from the other side to pass through. Works on cone NAT; fails on symmetric NAT.

**Symmetric NAT (hard NAT)** — A NAT behavior where each outbound connection gets a new, randomized external port. This breaks hole-punching because peers cannot predict the port number in advance. Reported as `MappingVariesByDestIP: true` in `tailscale netcheck`.

**Endpoint-independent / cone NAT (easy NAT)** — A NAT behavior where outbound connections from the same internal address/port get a consistent external port regardless of destination. Enables straightforward hole-punching and direct connections.

**DERP (Detoured Encrypted Routing Protocol)** — Tailscale's TCP-based relay protocol, running over TLS (typically port 443). Forwards already-encrypted WireGuard packets between peers. The DERP server cannot read the payload. Used as both the initial transport for every connection and the permanent fallback when direct paths cannot be established.

**Peer relay** — A node in your own tailnet designated as a high-throughput relay for other nodes. Sits between direct connections and DERP in the connection priority order. Introduced October 2025. Configured via grant policy in the tailnet ACL.

**UPnP-IGD (Universal Plug and Play - Internet Gateway Device)** — A protocol that allows LAN devices to programmatically request port forwarding from the router. Convenient but has security implications.

**NAT-PMP (NAT Port Mapping Protocol)** — A narrower protocol than UPnP that lets LAN devices request external port mappings from the router. Predecessor to PCP.

**PCP (Port Control Protocol)** — The IETF-standardized successor to NAT-PMP. Allows a device to request a persistent, specific external port mapping from a NAT router.

**DERP region** — A geographic grouping of DERP servers. Each Tailscale client measures latency to all regions and selects a home region. Region codes like `iad` (Ashburn, VA), `ord` (Chicago), `lax` (Los Angeles) appear in `tailscale ping` and `tailscale netcheck` output.

**`tailscale ping`** — A CLI command that sends Tailscale-layer pings to a peer and reports the path taken (direct IP:port, DERP region, or peer relay) and round-trip latency for each probe.

**`tailscale netcheck`** — A CLI command that reports local network conditions: public IP, NAT type, UDP availability, port mapping support, and latency to all DERP regions. Essential for diagnosing why a connection is relayed.

**`MappingVariesByDestIP`** — A `tailscale netcheck` field that is `true` when the local NAT is symmetric (hard NAT). A `true` value on either side of a connection is the primary indicator that direct connection will be difficult or impossible.

---

## Going Deeper

**Read the canonical source.** Tailscale's engineering blog post [How NAT traversal works](https://tailscale.com/blog/how-nat-traversal-works) is one of the most thorough explanations of NAT, STUN, hole-punching, and DERP in one place. It predates peer relays but the fundamentals are unchanged. The [NAT traversal improvements blog series](https://tailscale.com/blog/nat-traversal-improvements-pt-1) covers the ongoing engineering effort to handle edge cases like symmetric NAT and cloud NAT environments.

**Study the connection type reference.** The [Connection types](https://tailscale.com/docs/reference/connection-types) and [Device connectivity](https://tailscale.com/docs/reference/device-connectivity) pages in Tailscale's docs are the authoritative reference for what each output field means.

**Explore peer relays.** The [Peer Relays feature page](https://tailscale.com/docs/features/peer-relay) and the [peer relays blog post](https://tailscale.com/blog/peer-relays-beta) explain configuration in detail. This feature is actively evolving — check current docs for the grant policy syntax.

**Understand the firewall picture.** [What firewall ports should I open?](https://tailscale.com/kb/1082/firewall-ports) documents every port Tailscale uses and why, which is invaluable when you are working in a corporate environment and need to justify firewall rules to a network team.

**Bridge to L09.** Now that you understand how traffic flows between peers — and how that flow is encrypted at the WireGuard layer regardless of path — you are ready to look at what Tailscale builds *on top of* that transport. L09 covers Serve (publishing services privately inside the tailnet), Funnel (controlled public exposure), and Tailscale SSH (replacing SSH key management with identity-based access). These are application-layer features that assume the mesh is already connected; understanding *how* it connects, which is what this lesson taught, is the prerequisite for reasoning about what you should expose over it and to whom.

---

*Sources consulted for factual grounding:*
- [How NAT traversal works — Tailscale Blog](https://tailscale.com/blog/how-nat-traversal-works)
- [How Tailscale is improving NAT traversal (part 1)](https://tailscale.com/blog/nat-traversal-improvements-pt-1)
- [NAT traversal improvements, pt. 3: looking ahead](https://tailscale.com/blog/nat-traversal-improvements-pt3-looking-ahead)
- [DERP servers · Tailscale Docs](https://tailscale.com/docs/reference/derp-servers)
- [Connection types · Tailscale Docs](https://tailscale.com/docs/reference/connection-types)
- [Device connectivity · Tailscale Docs](https://tailscale.com/docs/reference/device-connectivity)
- [Tailscale Peer Relays · Tailscale Docs](https://tailscale.com/docs/features/peer-relay)
- [Using Tailscale's Peer Relays to fix a homelab connection from across the globe](https://tailscale.com/blog/peer-relays-international-networks)
- [Tailscale Peer Relays: High-throughput relays for secure, flexible networks](https://tailscale.com/blog/peer-relays-beta)
- [What firewall ports should I open to use Tailscale? · Tailscale Docs](https://tailscale.com/kb/1082/firewall-ports)
- [What is STUN? · Tailscale Docs](https://tailscale.com/docs/reference/stun-protocol)
- [Tailscale ping message types · Tailscale Docs](https://tailscale.com/kb/1465/ping-types)
