# The WireGuard Foundation and the Mesh Model
> **Built on bedrock**: WireGuard gives every node its own keypair and encrypts traffic end-to-end — the coordination server brokers introductions, never your data.

**Tier:** Beginner  ·  **Lesson handle:** Diagram the mesh for a 3-node tailnet showing each node's WireGuard keypair and the encrypted tunnels, and explain in plain English why traffic between two nodes is encrypted end-to-end even if it passes through a relay.

---

## Intuition

Imagine you and two friends want to pass secret notes in a crowded room. Before the party starts, each of you generates a padlock (your public key) and keeps the matching key (your private key) in your own pocket. You swap padlocks with each other — but crucially, nobody ever hands over their pocket key. Now when Alice wants to send Bob a note, she seals it inside Bob's padlock. Only Bob's pocket key can open it. Even if the note passes through Charlie's hands on the way, Charlie cannot read it — he doesn't have Bob's key.

Tailscale's WireGuard layer works exactly like this. Every device in your tailnet generates its own keypair at enrollment time. Public keys travel through the coordination server (the party host who helps you swap padlocks). Private keys never leave the device that created them. Once two nodes know each other's public keys, they negotiate a shared session secret directly and encrypt all traffic between themselves. The coordination server — even Tailscale's own servers — cannot decrypt that traffic. It literally never sees it.

This is not a marketing claim. It follows directly from how WireGuard's cryptographic design works, and by the end of this lesson you will be able to trace each step and explain it to someone else.

---

## What's actually happening

### WireGuard: the fast lane underneath Tailscale

WireGuard is a modern, open-source VPN protocol created by Jason Donenfeld and first merged into the Linux kernel in 2020 (kernel 5.6). It is intentionally minimal — the reference implementation is around 4,000 lines of code compared to OpenVPN's hundreds of thousands. That minimalism makes it auditable, fast, and easy to reason about. Tailscale chose it precisely because of those properties: they wanted to inherit its security model and add only what WireGuard deliberately left out (key distribution, NAT traversal, policy).

When Tailscale enrolls a device, it generates a WireGuard keypair for that device and registers the public key with the coordination server. From that moment on, the device's identity in the data plane is its WireGuard public key. Everything else — IP addresses, hostnames, access control rules — is layered on top of that identity.

### The Noise Protocol Framework

WireGuard's handshake is built on the **Noise Protocol Framework**, specifically a pattern called `Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s`. That name is a precise recipe:

- **IK**: the initiating side knows the responder's long-term static public key in advance (the `I` = the initiator's static key is transmitted; the `K` = the responder's static key is already known).
- **25519**: all Diffie-Hellman operations use **Curve25519**, an elliptic curve selected for speed and resistance to implementation bugs.
- **ChaChaPoly**: symmetric encryption uses **ChaCha20-Poly1305**, an authenticated encryption cipher that is both fast (no hardware AES acceleration needed) and provides integrity checking so a tampered packet is detected and dropped.
- **BLAKE2s**: the hash function used in key derivation, faster than SHA-2 on smaller inputs.
- **psk2**: supports an optional pre-shared symmetric key for post-quantum defense in depth, inserted at the second message.

You do not need to memorize the pattern name. What you do need to hold onto is the structure: WireGuard uses a **1.5-round-trip handshake** (initiator sends, responder replies, initiator confirms). After that handshake completes, both sides hold a pair of symmetric session keys — one for each direction — that were derived from the Diffie-Hellman computation. Those session keys are what encrypt your actual data packets.

### Long-term vs. ephemeral keys

WireGuard distinguishes two types of keys:

**Long-term static keypair**: generated once for the lifetime of the WireGuard interface. In Tailscale's case, this is generated at device enrollment. The public key is what gets registered with the coordination server and shared with peers. The private key sits on-device in memory (and on disk, protected by the OS).

**Ephemeral keypair**: generated fresh for every handshake. The ephemeral key is used in the Diffie-Hellman computation and then thrown away. This provides **forward secrecy**: even if someone records your encrypted traffic today and later steals your long-term static private key, they cannot decrypt past sessions because the ephemeral keys that produced those session keys no longer exist.

### Symmetric session keys and their rotation

After the handshake, WireGuard derives two symmetric session keys using HKDF (HMAC-based Key Derivation Function) with BLAKE2s:
- A key for the initiator-to-responder direction
- A key for the responder-to-initiator direction

Data packets are encrypted with ChaCha20-Poly1305 using these session keys. WireGuard then **rotates** these session keys approximately every 2 minutes (REKEY_AFTER_TIME ≈ 120 seconds) as long as traffic is flowing. If a session goes completely quiet for roughly 3 minutes (REJECT_AFTER_TIME ≈ 180 seconds), it is considered stale and the next packet triggers a new handshake. Ephemeral keys and session keys are zeroed from memory after they expire — this is called **key erasure** and it is what makes forward secrecy meaningful in practice.

Why does this matter for Tailscale? It means that even a device-level compromise at a point in time exposes only a narrow window of past traffic, not everything since the device was enrolled.

### The mesh topology

A traditional corporate VPN works like a hub-and-spoke road system. Every office sends all its traffic to headquarters (the hub), which routes it to the right destination. This creates a bottleneck, adds latency, and means the hub sees everything.

A **mesh network** is different. Every node can talk directly to every other node. There is no central routing hub for data traffic. Think of it like a city where every building has a direct road to every other building — you never have to go through downtown.

For a 3-node tailnet — call them **Laptop**, **Server**, and **Phone** — the mesh looks like this:

```
         Laptop
        /      \
     [tunnel]  [tunnel]
      /              \
   Server ----[tunnel]---- Phone
```

Each line is an independent, bidirectional WireGuard tunnel. Laptop and Server share a session key pair negotiated between just those two nodes. Server and Phone share a different session key pair. Laptop and Phone share yet another. No node can decrypt tunnels it is not a party to.

Each node also holds:
- Its own long-term static keypair (private key never leaves the device)
- The **public** keys of every other node it is allowed to reach
- A symmetric session key pair for each active peer connection

Here is that same 3-node picture annotated with keys:

```
Laptop
  private key: sk_L (stays on Laptop only)
  public key:  pk_L (known by Server and Phone)

Server
  private key: sk_S (stays on Server only)
  public key:  pk_S (known by Laptop and Phone)

Phone
  private key: sk_P (stays on Phone only)
  public key:  pk_P (known by Laptop and Server)

Tunnels (session keys derived from Diffie-Hellman):
  Laptop ↔ Server:  session keys derived from (sk_L, pk_S) + ephemerals
  Server ↔ Phone:   session keys derived from (sk_S, pk_P) + ephemerals
  Laptop ↔ Phone:   session keys derived from (sk_L, pk_P) + ephemerals
```

This is what "peer-to-peer mesh" means precisely: every pair of nodes negotiates their own shared secret from their own private material. No third party participates in or can observe that negotiation.

### The coordination server's actual role

The coordination server (Tailscale's hosted service, or a self-hosted Headscale instance) does exactly one thing relevant to the data plane: it acts as a **public key directory**. When Laptop joins the tailnet, the coordination server tells it: "here are the public keys and network endpoints of Server and Phone." Laptop then uses those public keys to initiate WireGuard handshakes directly with Server and Phone.

The coordination server:
- Stores and distributes **public keys** — not private keys
- Enforces access control (which nodes are allowed to talk to which)
- Tells each node the current network endpoints (IP addresses and ports) of its peers
- Never terminates a WireGuard session itself
- Never sees the plaintext of any data packet

This is why Tailscale can truthfully say the coordination server never sees your traffic. It does not have the session keys. It was not a party to the Noise handshake. The session keys exist only in the memory of the two nodes that negotiated them.

### What happens when traffic must relay through DERP

Sometimes two nodes cannot establish a direct connection — both are behind NAT that doesn't cooperate, or a firewall blocks UDP. In that case, Tailscale routes traffic through a **DERP** (Designated Encrypted Relay for Packets) server.

Here is the critical point for this lesson: even when traffic passes through a DERP relay, it is **still end-to-end encrypted with WireGuard**. The DERP server is a dumb forwarder. It receives WireGuard-encrypted packets addressed (by public key) to a destination node and forwards them. It cannot decrypt them because it does not hold the session keys — those exist only on Laptop and Server (or whatever pair is communicating).

Think of it like the postal service. The post office (DERP) carries sealed envelopes between you and a friend. The post office can see the outside of the envelope (the destination public key) but cannot read the letter inside (the encrypted payload). You sealed it with a lock only your friend can open.

This property — that end-to-end encryption holds whether the path is direct or relayed — is central to Tailscale's security model and is what the next several lessons build on.

---

## The workflow (copy this)

These steps let you inspect the WireGuard layer on any Tailscale node and observe the concepts above with real data.

**Prerequisites**: A tailnet with at least two nodes enrolled (from L01). Tailscale running on both.

1. **Confirm Tailscale is using WireGuard**

   On Linux:
   ```bash
   sudo wg show
   ```
   On macOS (Tailscale uses a userspace WireGuard implementation; inspect via the CLI):
   ```bash
   sudo tailscale debug peer-status
   ```
   On Windows, open PowerShell as Administrator:
   ```powershell
   tailscale debug peer-status
   ```

2. **Read your node's public key**

   ```bash
   tailscale debug netmap | grep -A2 "Self"
   ```
   Or on any OS:
   ```bash
   tailscale status --json | jq '.Self.PublicKey'
   ```
   Note the public key. This is the key the coordination server shares with your peers.

3. **See your peers' public keys**

   ```bash
   tailscale status --json | jq '.Peer[] | {Hostname: .HostName, PublicKey: .PublicKey}'
   ```
   Each peer appears with its own public key. Confirm these are different from your own.

4. **Observe the handshake timer on Linux**

   ```bash
   sudo wg show all latest-handshakes
   ```
   The timestamp shown is the most recent WireGuard handshake with each peer. Watch it update as traffic flows; it should refresh approximately every 2 minutes. This is the session key rotation in action.

5. **Check whether a connection is direct or relayed**

   ```bash
   tailscale ping <peer-hostname-or-ip>
   ```
   The output reports whether the path is direct or going through a DERP server. Try from a machine behind a strict NAT (e.g., a phone on cellular) and from one on an open network. Notice that the encryption is the same either way — only the path differs.

6. **Force a fresh handshake (Linux)**

   ```bash
   sudo wg set <interface> peer <peer-pubkey> persistent-keepalive 0
   # ... send some traffic ...
   sudo wg show all latest-handshakes
   ```
   Observe the handshake timestamp update.

---

## Produce the artifact

Draw or type out the following diagram for your own 3-node tailnet. If you only have 2 nodes, use a hypothetical third.

```
============================================================
  MY TAILNET MESH — WireGuard Key Map
============================================================

NODE A: _____________________________ (hostname)
  Device type: _______________________
  Public key (first 8 chars): pk_A = ___________...
  Private key: [stays on device — never written down]

NODE B: _____________________________ (hostname)
  Device type: _______________________
  Public key (first 8 chars): pk_B = ___________...
  Private key: [stays on device — never written down]

NODE C: _____________________________ (hostname, real or hypothetical)
  Device type: _______________________
  Public key (first 8 chars): pk_C = ___________...
  Private key: [stays on device — never written down]

TUNNELS:
  A ←——[WireGuard, E2E encrypted]——→ B
    Session keys derived from: DH(sk_A, pk_B) + ephemeral keys
    Key rotation: ~every 2 minutes while traffic flows
    Path: [ ] direct  [ ] via DERP relay

  B ←——[WireGuard, E2E encrypted]——→ C
    Session keys derived from: DH(sk_B, pk_C) + ephemeral keys
    Key rotation: ~every 2 minutes while traffic flows
    Path: [ ] direct  [ ] via DERP relay

  A ←——[WireGuard, E2E encrypted]——→ C
    Session keys derived from: DH(sk_A, pk_C) + ephemeral keys
    Key rotation: ~every 2 minutes while traffic flows
    Path: [ ] direct  [ ] via DERP relay

COORDINATION SERVER ROLE:
  Sees: pk_A, pk_B, pk_C (public keys only)
  Does NOT see: sk_A, sk_B, sk_C (private keys)
  Does NOT see: session keys or plaintext traffic
  Role: public key directory + access control enforcement

ANSWER: Why can't a DERP relay read my traffic?
  ___________________________________________________
  ___________________________________________________
  ___________________________________________________
  (Write your answer in plain English before reading the pitfalls section.)
============================================================
```

Fill in the public key values using `tailscale status --json | jq '.Self.PublicKey'` and `tailscale status --json | jq '.Peer[] | .PublicKey'`. Check the path boxes using `tailscale ping`. Write your answer to the DERP question before moving on.

---

## Pitfalls

**Pitfall 1: Confusing "Tailscale encrypts traffic" with "Tailscale the company can't read traffic."**

Both are true, but for different reasons. Tailscale-the-protocol encrypts using WireGuard. Tailscale-the-company cannot read your traffic because the session keys are derived on your devices and never transmitted to or through the coordination server. The company operates the coordination server but the coordination server participates only in the control plane (key distribution), not the data plane. Verify this claim yourself by checking what data `tailscale status --json` exposes: you see public keys, not private keys or session keys.

**Pitfall 2: Thinking DERP means your traffic is unencrypted.**

Students sometimes read "relay server" and assume the encryption stops there. It does not. DERP servers forward WireGuard-encrypted packets opaquely. The Tailscale team has confirmed publicly that DERP servers cannot decrypt traffic because they do not hold WireGuard session keys, which exist only in the memory of the two communicating nodes. If you run your own DERP server, you can confirm this: you will see encrypted bytes arrive and leave, but you cannot reconstruct the payload.

**Pitfall 3: Conflating long-term static keys with session keys.**

WireGuard uses two distinct key types. The long-term static keypair is your node's identity. The session keys are what actually encrypt data, and they are derived fresh every ~2 minutes from a Diffie-Hellman computation that includes ephemeral keys. Losing your long-term static private key is serious (an attacker can impersonate your node), but it does not automatically expose past traffic, because the session keys that protected that traffic were derived from ephemeral keys that have since been erased.

**Pitfall 4: Assuming every pair of nodes has a pre-established tunnel.**

WireGuard tunnels are established on demand. If Laptop and Phone have never communicated, there is no active session key between them. The first packet Laptop sends to Phone triggers a handshake. The coordination server has already provided the public keys and endpoints, so the handshake can happen directly. The tunnel appears when needed.

**Pitfall 5: Thinking the mesh means N² persistent connections.**

The mesh topology means every node *can* talk to every other node. It does not mean there are always N² active WireGuard sessions. Inactive sessions time out. Only pairs that are actively communicating maintain live sessions. This is important for large tailnets (hundreds of nodes): a node typically has active sessions with only a handful of peers at any given time.

**Pitfall 6: Running `wg show` and seeing nothing on macOS or Windows.**

Tailscale uses a userspace WireGuard implementation on those platforms (not the kernel module), so `wg show` may not surface the interface. Use `tailscale debug peer-status` or `tailscale status --json` instead. The WireGuard layer is still there; it's just not exposed through the kernel `wg` tool.

---

## Terms used

**WireGuard**: A modern VPN protocol that uses public-key cryptography to establish encrypted tunnels between peers. Merged into the Linux kernel in 2020. Tailscale uses it as the data-plane encryption layer.

**Noise Protocol Framework**: A family of cryptographic handshake protocols designed by Trevor Perrin. WireGuard uses the `Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s` pattern, which governs how two parties exchange public information and derive shared session keys.

**Long-term static keypair**: The Curve25519 public/private key pair generated once for a WireGuard interface (in Tailscale's case, at device enrollment). The public key serves as the node's identity. The private key never leaves the device.

**Ephemeral keypair**: A Curve25519 key pair generated fresh for each WireGuard handshake and erased immediately afterward. Provides forward secrecy.

**Diffie-Hellman (DH)**: A mathematical technique that lets two parties each compute the same shared secret using only their own private key and the other party's public key, without ever transmitting the shared secret. WireGuard uses the Curve25519 variant.

**Curve25519**: An elliptic curve designed by Daniel Bernstein, chosen for WireGuard because it is fast, constant-time (resists timing attacks), and has a clean security proof.

**ChaCha20-Poly1305**: An authenticated encryption cipher used by WireGuard to encrypt data packets. ChaCha20 provides confidentiality; Poly1305 provides integrity (a tampered packet is detected and dropped). Does not require hardware AES acceleration.

**BLAKE2s**: A fast cryptographic hash function used by WireGuard in key derivation. More efficient than SHA-2 for short inputs.

**Session keys**: The symmetric keys derived at the end of a Noise handshake, used to encrypt actual data packets. Exist only in the memory of the two communicating nodes. Rotate approximately every 2 minutes while traffic flows.

**Forward secrecy**: The property that compromise of long-term keys does not expose past session keys, because those session keys were derived from ephemeral keys that have since been erased.

**Key erasure**: The practice of zeroing cryptographic key material from memory once it is no longer needed. WireGuard erases ephemeral keys and session keys after they expire.

**Mesh topology**: A network design where every node can reach every other node directly, without routing data through a central hub. Tailscale implements a mesh over WireGuard tunnels.

**Tailnet**: Tailscale's term for your private mesh network — the set of devices enrolled under your account and connected through WireGuard tunnels.

**REKEY_AFTER_TIME**: WireGuard's internal constant (~120 seconds / 2 minutes) after which a new handshake is initiated if traffic is flowing. Controls session key rotation frequency.

**REJECT_AFTER_TIME**: WireGuard's internal constant (~180 seconds / 3 minutes) after which a stale session is rejected. The next packet triggers a new handshake.

**Coordination server**: The central Tailscale service (or self-hosted Headscale) that distributes public keys, network endpoints, and access policies to nodes. Participates in the control plane only; never terminates WireGuard sessions or sees data-plane traffic.

**DERP (Designated Encrypted Relay for Packets)**: Tailscale's relay infrastructure used when direct peer-to-peer connections cannot be established (e.g., both peers behind restrictive NAT). DERP servers forward WireGuard-encrypted packets opaquely; they cannot decrypt traffic because they do not hold session keys.

**HKDF (HMAC-based Key Derivation Function)**: The key derivation function WireGuard uses (with BLAKE2s) to derive session keys from the Diffie-Hellman output.

**Userspace WireGuard**: An implementation of the WireGuard protocol that runs in user space rather than as a kernel module. Tailscale uses this on macOS, Windows, and iOS for compatibility. Functionally equivalent to the kernel module from a security standpoint.

---

## Going deeper

**Understand the Noise Protocol formally**: The WireGuard paper (wireguard.com/papers/wireguard.pdf) is surprisingly readable for a cryptography paper. Section 5 describes the handshake in full. You do not need to understand every proof, but reading the handshake message layout will solidify what you learned here.

**Read Tailscale's own explanation**: tailscale.com/blog/how-tailscale-works is authoritative and goes into NAT traversal in more depth than this lesson covers. It is the canonical source for the control-plane/data-plane separation.

**Inspect a live DERP path**: Use `tailscale ping --verbose` and compare the output when one device is on a mobile network (typically relayed) vs. on the same Wi-Fi as another device (typically direct). Notice the latency difference, and confirm that neither path is unencrypted.

**Verify forward secrecy experimentally**: On Linux, run `sudo wg show all session-keys` to see the current session keys. Wait 2+ minutes and run it again. The keys will have changed. This is the rotation you read about above.

**Bridge to Lesson 3**: You now know that WireGuard handles the data plane (encrypted peer-to-peer tunnels with rotating session keys) and that the coordination server handles identity and key distribution. The next lesson, *Control Plane vs Data Plane: How Coordination Works*, digs into exactly what the coordination server does — how it authenticates devices, distributes the network map, and enforces policy — without ever touching your data. That separation is the foundation for everything in the access control and architecture lessons that follow.
