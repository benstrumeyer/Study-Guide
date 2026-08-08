# Control Plane vs Data Plane: How Coordination Works

> **The post office never reads your letters**: Tailscale's coordination server arranges introductions and hands out public keys — but your encrypted traffic flies directly between peers, invisible to it.

**Tier:** Novice  ·  **Lesson handle:** Trace what happens from `tailscale up` to a working peer connection, labeling every step as control plane or data plane — and state what an attacker who compromised the coordination server could and could not do.

---

## Intuition

Picture a corporate mailroom that handles addresses and forwarding rules, but all the actual envelopes are sealed with locks only the sender and recipient hold keys to. The mailroom knows *who* is on the distribution list and *where* everyone sits. It does not know — and cannot know — what is written inside any envelope, because it never had a key.

Tailscale's coordination server is that mailroom. Its job is:

- Collecting and publishing each node's **public key** and **current address** (so peers know how to reach each other)
- Distributing the **network map** (the list of every node in your tailnet, their names, IPs, and tags)
- Pushing **policy** (ACL rules, DNS settings, route advertisements)

Everything above is the **control plane**: management traffic, metadata, orchestration.

Once two nodes know each other's public keys and where to find each other, they form a **WireGuard tunnel** directly — peer to peer. That tunnel is the **data plane**. No coordination server is involved. No coordination server can see inside it, because the encryption keys are generated on each device and the private halves never leave.

This split is not just an implementation detail; it is the *central architectural decision* that defines Tailscale's security model. Understanding it deeply lets you reason about trust, about what you are handing to a third party, and about what stays under your control regardless of what happens to that third party.

---

## What's actually happening

### The cast of characters

Before tracing the flow, name the components precisely.

**`tailscaled`** — the daemon (background process) that runs on every Tailscale node. On Linux it runs as a systemd service; on macOS and Windows it runs as a system extension or background service. Everything Tailscale does on a device — speaking to the coordination server, managing the WireGuard interface, enforcing ACLs locally — is orchestrated by `tailscaled`.

**`LocalBackend`** — the central in-process orchestrator inside `tailscaled`. It is the glue layer that receives network maps from the control client and translates them into WireGuard configuration. Think of it as the conductor: it never plays an instrument itself, but it tells every section what to do.

**`controlclient`** — the module inside `tailscaled` that speaks to the coordination server over HTTPS, using a custom Noise IK protocol (X25519 key exchange, ChaCha20-Poly1305 encryption). This is the control-plane pipe. It is long-lived: after initial registration it holds a persistent streaming connection for map updates.

**The coordination server** (`login.tailscale.com` for Tailscale's hosted service) — the central broker. It stores public keys, tailnet membership, device metadata, and policy. It issues node IDs. It never stores or sees WireGuard session keys or decrypted traffic.

**WireGuard engine** — the component inside `tailscaled` (wrapping `wgengine`) that manages the actual WireGuard interface and peer configurations. This is the data plane inside the device: it encrypts outgoing packets and decrypts incoming ones using the shared session keys derived from each node's private key.

**`magicsock`** — Tailscale's UDP transport layer that sits below WireGuard. It is responsible for finding the best real-world path to a peer (direct UDP, via port mapping, or via DERP relay) and switching paths transparently. You will learn more about magicsock in L08; for now just know it is how WireGuard packets actually travel between machines.

---

### The two planes, defined precisely

| | Control Plane | Data Plane |
|---|---|---|
| **What flows** | Public keys, node metadata, network maps, ACL policy, endpoint hints | Encrypted WireGuard packets carrying your actual application traffic |
| **Who is involved** | `tailscaled` ↔ coordination server (HTTPS/Noise) | `tailscaled` (WireGuard engine) ↔ `tailscaled` (WireGuard engine) on the peer — direct |
| **Protocol** | HTTPS with Noise IK handshake; `tailcfg.MapResponse` messages | WireGuard: Curve25519 ECDH + ChaCha20-Poly1305 |
| **Can coordination server read it?** | Yes — it originated this data | No — it is not in the path |
| **Persists across reconnects?** | Re-synced on reconnect | WireGuard sessions re-handshake independently |

---

### The step-by-step flow from `tailscale up` to working connection

Walk through this with two machines: **Node A** (your laptop) and **Node B** (a server), both about to join the same tailnet for the first time.

#### Phase 1 — Control Plane: Node A registers

**Step 1: Key generation (local, never leaves the device)**

When `tailscaled` starts for the first time, it generates a **WireGuard private/public key pair** using Curve25519. The private key is stored in local state (typically `/var/lib/tailscale/tailscaled.state` on Linux) and *never transmitted anywhere*. Only the public key will be shared.

*This is control plane setup, but it happens entirely locally — no network involved yet.*

**Step 2: Authentication with the coordination server**

Node A's `controlclient` opens an HTTPS connection to `login.tailscale.com`. Because Node A is new, it has no node key known to the server. `tailscaled` prints a URL (or opens a browser) pointing to Tailscale's OAuth flow. You log in with your SSO provider (Google, GitHub, Microsoft, or your IdP). The coordination server mints a **node key** — a stable identity for this device within your tailnet — and associates it with your user account.

*Everything in steps 1–2 is control plane: identity establishment.*

**Step 3: Node A uploads its public key and current endpoints**

After authentication, `controlclient` sends Node A's WireGuard public key and its observed network endpoints (its LAN IP, any public IP visible from the outside, UDP port numbers) to the coordination server. The server stores these, associates them with Node A's identity, and makes them available to other authorized nodes.

Think of this as Node A saying: *"Here is my public lock. Anyone who wants to send me encrypted traffic should use this. And here is where I can currently be found."*

*Control plane: key publication, endpoint registration.*

**Step 4: Node A receives the network map**

The coordination server responds with a `MapResponse` — a structured message containing the list of all other nodes in the tailnet: their names, Tailscale IPs (100.x.y.z addresses from the Carrier-Grade NAT range 100.64.0.0/10), WireGuard public keys, current endpoints, tags, and applicable ACL rules.

`LocalBackend` ingests this network map and hands it to the WireGuard engine, which configures WireGuard peers for every node Node A is allowed to reach. From this point, Node A's WireGuard interface has Node B's public key installed as an allowed peer.

*Control plane: map distribution and local WireGuard configuration.*

#### Phase 2 — Control Plane: Node B does the same

Node B goes through an identical process (steps 1–4). After it completes, the coordination server sends an updated `MapResponse` to Node A (because the tailnet changed — a new node appeared), and Node A's WireGuard engine adds or updates Node B's peer entry.

The coordination server also sends Node B a `MapResponse` that includes Node A's public key and endpoints.

At this point, both nodes hold each other's public keys and endpoint hints. **The coordination server has done its job for this connection. It steps aside.**

*Control plane: incremental map update pushed to all affected nodes.*

#### Phase 3 — Data Plane: The WireGuard handshake

**Step 5: WireGuard initiates a session directly**

When Node A first sends traffic to Node B's Tailscale IP, the WireGuard engine performs a **two-message handshake** (Initiator → Responder, Responder → Initiator) using the Noise_IK handshake pattern with the Curve25519 key pairs. This handshake:

- Authenticates both endpoints (each proves it holds the private key matching the public key the other has on file)
- Establishes a shared **session key** (ephemeral, forward-secret) via ECDH
- Never involves the coordination server

After the handshake, both nodes have a symmetric session key. All subsequent packets are encrypted with ChaCha20-Poly1305 (or AES-256-GCM on hardware with AES acceleration, though Tailscale defaults to ChaCha20). The coordination server cannot derive this session key even if it wanted to — it has neither node's private key and was not present for the Noise handshake.

*Data plane: the coordination server is not involved, does not know the session key, cannot decrypt traffic.*

**Step 6: magicsock finds the best path**

While WireGuard handles the cryptographic session, `magicsock` handles path discovery. It tries:

1. **Direct UDP** to the endpoint addresses Node B reported to the coordination server
2. **Port-mapped address** obtained via UPnP or NAT-PMP from the local router
3. **DERP relay** (Designated Encrypted Relay for Packets) — Tailscale's globally distributed relay servers — as a fallback when direct paths fail

Even when traffic flows through a DERP relay, it is still WireGuard-encrypted end-to-end. The DERP server sees opaque encrypted bytes and forwards them without being able to decrypt them. DERP is a **data plane** path, not a control plane path.

*Data plane: path selection, transparent to the application.*

**Step 7: Traffic flows**

From this point, your SSH session, HTTP request, or database query flows as WireGuard UDP packets, encrypted with the session key, over whatever path magicsock found. The coordination server sees none of this. It continues to receive keepalive pings from the `controlclient` connection and to push incremental map updates when things change (a device goes offline, ACLs are updated, a new device joins).

```mermaid
sequenceDiagram
    participant A as Node A
    participant CS as Coordination Server
    participant B as Node B
    Note over A,CS: Control plane - registration
    A->>CS: Register public key and endpoints
    CS-->>A: MapResponse, network map
    B->>CS: Register public key and endpoints
    CS-->>A: Updated MapResponse, B joined
    CS-->>B: MapResponse, includes A
    Note over A,B: Data plane - WireGuard handshake
    A->>B: Noise IK handshake, initiate
    B-->>A: Noise IK handshake, response
    Note over A,B: Session key derived, traffic flows directly
```
*Control-plane registration hands out keys; the data-plane WireGuard handshake never touches the coordination server.*

---

### The long-lived control channel

After initial registration, `controlclient` maintains a **persistent long-polling HTTPS connection** to the coordination server. This is how Tailscale pushes changes without polling:

- New device joins the tailnet → your node gets an updated `MapResponse` within seconds
- Admin changes an ACL rule → policy update arrives on the same channel
- A node's IP address changes (it moved to a different network) → updated endpoints arrive and magicsock switches paths

The control channel is always on, low-bandwidth, and carries only metadata. The data plane is separate and only active when you have traffic to send.

---

### What the coordination server knows and doesn't know

**It knows:**
- Every node's WireGuard *public* key and Tailscale-assigned IP
- Current network endpoints (IPs and ports) for each node
- Tailnet membership, tags, user-to-device associations
- ACL policy (you write it in the admin console; it stores and distributes it)
- Approximate connectivity state (whether nodes are online)

**It does not know:**
- Any node's WireGuard *private* key (generated locally, never transmitted)
- WireGuard session keys (derived by the two peers during the Noise handshake)
- The contents of any packet flowing between nodes
- Which specific services nodes are accessing, or what data they are exchanging

---

### If an attacker compromised the coordination server

This is the most important threat-model question for this architecture. The answer has a hard ceiling defined by the cryptographic separation.

**What the attacker COULD do:**

1. **Add a rogue node to your tailnet.** The coordination server controls tailnet membership. A compromised server could inject a node with a crafted public key into your network map, making all your nodes add that rogue node as a WireGuard peer. If your ACL policy allows that rogue node to reach services, it could connect to them. This is the most serious risk.

2. **Distribute stale or incorrect endpoint information**, causing nodes to believe a peer is unreachable or routing traffic to the wrong endpoint address.

3. **Modify or suppress ACL policy**, either removing restrictions (opening access that should be closed) or adding restrictions (a denial-of-service for legitimate access).

4. **See your network topology**: which devices exist, what their names and IPs are, their SSO identity associations.

5. **Redirect traffic through a DERP relay under attacker control.** Because DERP is a data-plane path, and WireGuard encryption is end-to-end, the attacker-controlled relay would still see only encrypted bytes — but they could observe traffic patterns and timing.

**What the attacker COULD NOT do:**

1. **Decrypt any existing or future WireGuard sessions.** Session keys are derived from private keys that never left the nodes. The coordination server has no way to obtain them.

2. **Impersonate an existing legitimate node** to a node that has already verified that node's public key — because impersonation requires holding the private key.

3. **Read traffic flowing between nodes**, even traffic flowing through DERP relays (which see only ciphertext).

4. **Retroactively decrypt past sessions** — WireGuard uses ephemeral session keys, so forward secrecy means past sessions are safe even if future keys are compromised.

**The practical conclusion:** A compromised coordination server is a serious event — it can undermine access control, inject unauthorized nodes, and disrupt operations. But it cannot break the confidentiality of your traffic. The cryptographic floor holds. This is why Tailscale describes its model as *"the control server never sees your traffic"* — that claim is not a policy statement, it is a cryptographic fact.

**Tailnet Lock as a mitigation:** Tailscale's Tailnet Lock feature (covered in L10) addresses the rogue-node injection risk by requiring that new node keys be co-signed by designated signing nodes within your tailnet before other nodes will accept them. With Tailnet Lock enabled, even a compromised coordination server cannot unilaterally inject a rogue node — it would need to forge signatures from your trusted signers.

---

### Headscale: swapping out the control plane

Because the control plane and data plane are architecturally separate, you can replace the control plane without changing anything about how WireGuard traffic flows between devices.

**Headscale** is an open-source reimplementation of Tailscale's coordination server protocol. You run it yourself (a single Go binary, typically on a VPS or home server). The official Tailscale clients on all platforms — Linux, macOS, Windows, iOS, Android — connect to your Headscale instance instead of `login.tailscale.com` by pointing to your server's URL.

The data plane is completely unchanged. WireGuard peer-to-peer tunnels form just as they would with Tailscale's hosted service. magicsock, DERP (you can run your own DERP servers), and all path-discovery logic continues to work identically.

What you gain: full control over your tailnet's coordination infrastructure, no dependence on Tailscale's cloud, and potentially stronger privacy properties for your network topology metadata.

What you trade away: Headscale does not implement every Tailscale feature. Tailscale Funnel (public internet exposure), some newer enterprise features, and integrations that depend on Tailscale's identity backend are not available. MagicDNS, ACLs, exit nodes, and subnet routing all work.

The existence of Headscale is itself a proof-of-concept for the architectural separation: anyone who understands the coordination protocol can implement the control plane. The data plane is defined by WireGuard and does not care who ran the coordination.

---

## The workflow (copy this)

Walk through this on your actual tailnet, with two devices already enrolled.

**1. Observe the control channel in action**

On a Linux node, watch the control client logs:

```bash
journalctl -u tailscaled -f | grep -i "map\|peer\|control\|update"
```

On macOS, you can use:

```bash
log stream --predicate 'process == "tailscaled"' --level debug 2>/dev/null | grep -i "map\|peer"
```

In another terminal, make a change on the admin console — rename a device, or toggle a tag. Watch the log line appear within seconds showing the updated `MapResponse` arriving. That stream is your control plane, live.

**2. Identify the data path for a connection**

On Node A, check the status of a connection to Node B:

```bash
tailscale status
tailscale ping <node-b-hostname>
```

`tailscale ping` shows you the latency and whether the path is direct or via relay:

```
pong from node-b (100.x.y.z) via <IP>:<port> in 4ms    # direct
pong from node-b (100.x.y.z) via DERP(nyc) in 42ms     # relayed
```

Note that the control plane IP is never mentioned here. You are seeing the data plane path.

**3. Trace what the coordination server actually sent**

On a Linux node:

```bash
tailscale debug netmap
```

This prints the current network map your node received from the coordination server. You can see every peer's name, Tailscale IP, WireGuard public key (in base64), allowed IPs, and endpoint addresses. Everything visible here is control-plane data. None of it is the session key that encrypts your traffic.

**4. Confirm the key separation**

Open the network map output and find a peer's `Key:` field — that is their WireGuard public key. Now try to find a session key in the output. You will not. Session keys are ephemeral, held only in kernel WireGuard state, and not exposed through any Tailscale debug command — because they are not control-plane data.

**5. Label each step on paper**

Draw a timeline for a single SSH connection from Node A to Node B:

```
[tailscale up → auth → key publish → map receive]   ← CONTROL PLANE
[WireGuard Noise handshake]                          ← DATA PLANE (crypto setup)
[magicsock path discovery]                           ← DATA PLANE (transport)
[SSH packets flow, encrypted]                        ← DATA PLANE (application)
[map update pushed: new device joined]               ← CONTROL PLANE (concurrent)
```

Whenever you are unsure which plane a step belongs to, ask: *Is the coordination server involved? Is this metadata/policy, or is this actual application traffic?*

---

## Produce the artifact

Fill in this template based on your own tailnet. Use `tailscale debug netmap` and `tailscale ping` to gather real values.

```markdown
## Control Plane / Data Plane trace — [your tailnet name]

### My two nodes
- Node A: [hostname] · Tailscale IP: 100.___.___.___
- Node B: [hostname] · Tailscale IP: 100.___.___.___

### Control Plane steps observed
1. `tailscale up` on Node A → coordination server URL opened: login.tailscale.com
2. Authentication via: [Google / GitHub / your IdP]
3. Node A public key (from `tailscale debug netmap`, Key field): [first 8 chars]…
4. Network map arrived: [N] peers listed
5. Node B public key as seen by Node A: [first 8 chars]…

### Data Plane path observed
- `tailscale ping node-b` result: [direct / DERP relay]
- Latency: [N]ms
- Path: via [IP:port or DERP region]

### What the coordination server knows about my traffic
- [ ] Which nodes exist: YES
- [ ] Their public keys: YES
- [ ] Their current IP endpoints: YES
- [ ] The contents of my SSH packets: NO
- [ ] The WireGuard session key: NO
- [ ] Whether I successfully ran `ls -la /etc/passwd` on Node B: NO

### If the coordination server were compromised, what is the blast radius?
- Could inject node with key: [YES — describe what access that node would have per my ACL]
- Could read my SSH session: [NO — explain why]
- Could forge Node B's identity to Node A: [NO — explain why]
```

---

## Pitfalls

**Pitfall 1: Assuming "centrally managed" means "can read your traffic"**

Many people hear "there's a cloud server managing your VPN" and assume it can see what flows through. With Tailscale (and WireGuard), the control channel and the traffic channel are cryptographically separate. The coordination server distributes *public* keys — instruments of encryption, not decryption. It never possesses the private keys needed to decrypt traffic.

*Fix:* Internalize the public/private key distinction. The coordination server is a keyring for public keys only. Private keys stay on devices.

**Pitfall 2: Treating the control plane as always-on for traffic**

`controlclient` is always connected to the coordination server for map updates, but your application traffic does not route through it. Even if the coordination server goes offline after your nodes have their network maps, existing WireGuard sessions continue to function. New nodes cannot join, and map updates stop, but current peer-to-peer connections are unaffected.

*Fix:* When thinking about availability, separate the two questions: "Can existing connections keep working?" (yes, data plane is independent) and "Can new devices join or policy changes propagate?" (no, needs control plane).

**Pitfall 3: Believing DERP relay = control plane exposure**

DERP relays are run by Tailscale (or yourself), and traffic passes through them when direct paths fail. Some people assume this means Tailscale can see the traffic. It cannot. DERP relays handle encrypted WireGuard packets — they forward ciphertext, not plaintext. The session keys are never known to DERP servers.

*Fix:* DERP is a data-plane transport fallback, not a control-plane component. Encrypted is encrypted, regardless of which physical path the ciphertext takes.

**Pitfall 4: Thinking Headscale gives you a different data plane**

When you switch to Headscale, the WireGuard tunnels between your nodes are bit-for-bit identical to Tailscale-coordinated tunnels. You replaced the mailroom, not the envelopes. The cryptographic properties are unchanged.

*Fix:* Keep the planes separate in your mental model. Control plane = what you replaced. Data plane = unchanged WireGuard.

**Pitfall 5: Conflating node key with WireGuard session key**

The coordination server knows your node's **WireGuard public key** (stable, used to establish sessions with peers). It does not know your **WireGuard session key** (ephemeral, generated fresh for each handshake, used for the actual symmetric encryption of your traffic). These are different keys serving different purposes.

*Fix:* There are three distinct key concepts here: (a) the long-lived WireGuard private/public keypair — public half shared via coordination server; (b) the ephemeral session key — derived by peers during the Noise handshake, never leaves the handshaking nodes; (c) auth keys — one-time tokens for enrolling devices, unrelated to encryption.

**Pitfall 6: Underestimating the blast radius of a compromised coordination server**

The other common mistake runs in the opposite direction: "it's end-to-end encrypted, so a compromised coordination server is harmless." This is wrong. A compromised coordination server can inject nodes, modify ACLs, and disrupt your network topology. It just cannot break traffic confidentiality.

*Fix:* State the impact precisely. Confidentiality: unaffected. Integrity of access control: at risk. Integrity of network topology: at risk. This is why Tailnet Lock exists.

---

## Terms used

**Control plane** — The management layer of a network: the systems responsible for distributing configuration, routing information, and policy so that the data plane knows what to do. In Tailscale, the coordination server and `controlclient` are the control plane.

**Data plane** — The forwarding layer of a network: the path actual traffic takes between endpoints. In Tailscale, the WireGuard engine and magicsock are the data plane.

**`tailscaled`** — The Tailscale daemon running on every node. It contains both control-plane logic (via `controlclient`) and data-plane logic (via the WireGuard engine and magicsock).

**`LocalBackend`** — The central orchestrator inside `tailscaled` that bridges the control client and the WireGuard engine. Receives network maps and translates them into WireGuard peer configuration.

**`controlclient`** — The module inside `tailscaled` that maintains the persistent HTTPS/Noise connection to the coordination server and receives `MapResponse` updates.

**Coordination server** — Tailscale's hosted control-plane service (`login.tailscale.com`). Stores public keys, tailnet membership, and policy; distributes network maps. Never in the path of data-plane traffic.

**Network map (`MapResponse`)** — The structured message the coordination server sends to each node listing all peers, their public keys, Tailscale IPs, current endpoints, and applicable policy. This is control-plane data.

**WireGuard engine** — The component inside `tailscaled` (wrapping the `wgengine` package) that manages the WireGuard interface and cryptographic sessions with peers.

**Noise IK** — The Noise Protocol Framework handshake pattern used by Tailscale's control channel. "IK" means the initiator knows the responder's static public key before the handshake begins. Uses X25519 for key exchange.

**Session key** — The ephemeral symmetric key derived by two WireGuard peers during the Noise handshake. Used to encrypt/decrypt traffic between them. Discarded and refreshed periodically. Never known to the coordination server.

**WireGuard public/private key pair** — The long-lived Curve25519 keypair generated locally by `tailscaled` on first run. The public key is published to the coordination server. The private key never leaves the device.

**magicsock** — Tailscale's UDP transport layer beneath WireGuard. Discovers and maintains the best real-world path to each peer (direct UDP, port-mapped, or DERP relay). Part of the data plane.

**DERP (Designated Encrypted Relay for Packets)** — Tailscale's globally distributed relay servers. Forward encrypted WireGuard packets when direct paths are unavailable. Part of the data plane; cannot decrypt traffic.

**Headscale** — An open-source reimplementation of Tailscale's coordination server protocol. Allows you to self-host the control plane while using the official Tailscale clients for the data plane.

**Tailnet Lock** — A Tailscale feature requiring that new node keys be signed by designated nodes within the tailnet before peers accept them. Mitigates the rogue-node injection risk that exists if the coordination server is compromised.

**`tailcfg.MapResponse`** — The Go struct type (in Tailscale's codebase) representing the network map message sent by the coordination server. Contains peer lists, endpoints, ACL policy, and DNS configuration.

**Forward secrecy** — The property that compromising a long-term key does not compromise past session keys. WireGuard achieves this via ephemeral ECDH during the Noise handshake.

---

## Going deeper

**Recommended next:**

- Read Tailscale's blog post *"How Tailscale Works"* (`tailscale.com/blog/how-tailscale-works`) — the original authoritative explanation, with diagrams, written by the founders.
- Read the official *"Control and data planes"* doc (`tailscale.com/docs/concepts/control-data-planes`) — the current reference page, kept up to date as the product evolves.
- Skim the DeepWiki page on *"Control Plane Communication"* (`deepwiki.com/tailscale/tailscale/3-control-plane-communication`) if you want to go one level deeper into how `controlclient`, `LocalBackend`, and `MapResponse` interact in the actual source code.
- Look at the Headscale GitHub repo (`github.com/juanfont/headscale`) — reading its README and issue tracker gives you a clear picture of which coordination-server features are well-specified vs. proprietary.

**Bridge to L04:**

Every piece of the control-plane flow above depends on a node having an *identity* — something the coordination server recognizes and associates with a user or service account. In L04 (Identity, Auth Keys, and Device Lifecycle) you will zoom in on exactly how that identity is established: the difference between interactive SSO enrollment and pre-authenticated auth keys, how tagged devices get a non-human identity, and what it means for a device to expire or be removed. The control plane you understand now is the mechanism; L04 is about what it means to be a *trusted participant* in that mechanism.
