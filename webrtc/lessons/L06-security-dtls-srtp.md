# Security: DTLS-SRTP and the Trust Model
> **"WebRTC is encrypted" is not the same as "you are safe"**: the encryption chain is only as strong as the signaling channel that carries its keys.

**Tier:** Advanced  ·  **Lesson handle:** Trace the DTLS fingerprint from the SDP to the actual handshake in `chrome://webrtc-internals`, then write a threat model paragraph explaining what an attacker who controls the signaling server can and cannot do, and how fingerprint verification defends the media path.

---

## Intuition

Picture a secure courier service. You want to send a confidential letter. The courier company encrypts the package — meaning nobody on the road can open it — but you, the sender, hand the package to the courier at the front desk. If an imposter runs the front desk and accepts your package first, they can open it, read it, re-seal it in a new encrypted envelope, and send it along. The delivery driver is perfectly honest. The encryption in transit is unbroken. But you were compromised at the desk.

That is almost exactly the trust model of WebRTC.

The media on the wire is always encrypted. No unencrypted RTP packet is ever sent. This is not optional, configurable, or a best-practice — it is enforced by the browser at the protocol level. An eavesdropper on your network cannot read your audio or video frames. That part is genuinely strong.

The weakness lives in the handshake setup, not the encryption itself. Before two peers encrypt anything, they need to agree on keys. They do that through the DTLS handshake. And the DTLS handshake is bootstrapped by a fingerprint that was exchanged over your signaling channel during the offer/answer process covered in Lesson 3. If someone controls that signaling channel, they control whose fingerprint each peer trusts — and they can substitute their own.

Understanding this distinction — robust encryption on the wire, brittle trust in the bootstrap — is the entire lesson.

---

## What's actually happening

### The mandatory encryption stack

WebRTC mandates two protocols working in concert: **DTLS** (Datagram TLS) and **SRTP** (Secure RTP). These are combined through the mechanism defined in **RFC 5764**, called **DTLS-SRTP**.

- **SRTP** is the encrypted transport for audio and video RTP packets. It provides confidentiality, message authentication, and replay protection for media. You cannot send bare RTP in a WebRTC session — the browser refuses.
- **DTLS** is TLS adapted to run over UDP (because WebRTC runs over UDP, not TCP). Standard TLS assumes reliable, ordered delivery; DTLS adds retransmission and sequencing logic to make TLS work on an unreliable transport.
- **DTLS-SRTP** is the combination: a DTLS handshake is run over the UDP path to negotiate and exchange the keying material (master key and salt) that both peers then use to initialize SRTP. The DTLS channel itself is used for the key exchange only; actual media does not flow over DTLS, it flows over SRTP using the negotiated keys.

For data channels, the framing is different: SCTP (the data channel protocol from Lesson 5) runs *inside* DTLS, so data channel packets are directly DTLS-encrypted, not SRTP-encrypted.

### The DTLS handshake in one paragraph

When an ICE connection (Lesson 4) becomes ready, the browser immediately begins a DTLS handshake on that UDP path. Like TLS, this handshake negotiates cipher suites, exchanges certificates, and proves possession of the private key corresponding to the certificate. Unlike traditional PKI-backed TLS, WebRTC endpoints use **self-signed certificates**. There is no CA chain to verify. Instead, trust is established through the fingerprint mechanism described next. As of 2025–2026, browsers have migrated to **DTLS 1.3** (RFC 9147) by default, which reduces the handshake from two round trips to one and mandates ephemeral key exchange (giving Perfect Forward Secrecy). DTLS 1.0 and 1.1 are deprecated and rejected by modern browsers.

### The fingerprint: the load-bearing piece

Every `RTCPeerConnection` generates a self-signed X.509 certificate when it is created. The SHA-256 hash of that certificate — the **fingerprint** — is embedded in the SDP that the peer sends during the offer/answer exchange. Concretely, you will see a line like this in an SDP body:

```
a=fingerprint:sha-256 4A:AD:B9:B1:3F:82:18:3B:54:02:12:DF:3E:5D:49:6B:
               19:E5:7C:AB:3E:14:B3:E5:F6:79:C9:78:8D:23:AE:62
```

When the DTLS handshake completes on the media path, each peer does the following:

1. Receives the remote peer's DTLS certificate during the handshake.
2. Computes SHA-256 over that certificate.
3. Compares the result to the `a=fingerprint` value it received in the remote peer's SDP.
4. If they match, the identity is verified. If they do not match, the connection is aborted.

This binding — "the certificate that appeared on the wire must match what was announced in SDP" — is the entire identity mechanism. There is no other CA, no certificate authority, no out-of-band trust anchor. The signaling channel *is* the trust anchor.

### Why signaling integrity is therefore load-bearing

Because the fingerprint arrives over the signaling channel, the security of the media path is exactly as strong as the confidentiality and integrity of signaling.

Consider what a **man-in-the-middle on signaling** can do:

1. Alice sends her SDP offer (containing her DTLS fingerprint) to the signaling server.
2. The attacker intercepts it, removes Alice's fingerprint, substitutes their own (Mallory's fingerprint).
3. The modified SDP is forwarded to Bob, who believes it came from Alice.
4. Bob connects to Mallory's DTLS endpoint, whose certificate matches the fingerprint in the SDP he saw — so verification passes.
5. Mallory, having also intercepted Bob's SDP and replaced his fingerprint, does the same toward Alice.
6. Mallory now sits between Alice and Bob, decrypting both streams and re-encrypting toward each party. Alice and Bob each see a valid DTLS handshake. Neither detects anything wrong.

```mermaid
sequenceDiagram
    participant Alice
    participant Mallory as Mallory (on the signaling path)
    participant Bob

    Alice->>Mallory: SDP offer, fingerprint = Alice's
    Mallory->>Bob: SDP offer, fingerprint substituted for Mallory's
    Bob->>Mallory: SDP answer, fingerprint = Bob's
    Mallory->>Alice: SDP answer, fingerprint substituted for Mallory's
    Note over Alice,Bob: Each side's DTLS handshake completes<br/>against Mallory, not against each other
    Alice->>Mallory: encrypted media
    Mallory->>Bob: media, decrypted and re-encrypted
    Bob->>Mallory: encrypted media
    Mallory->>Alice: media, decrypted and re-encrypted
```

*Both DTLS handshakes succeed. The break happened earlier, in an unauthenticated signaling channel.*

This is a classical MITM. The encryption worked perfectly; the trust establishment was poisoned.

The defense is simple and non-negotiable: **always use WSS (WebSocket Secure) or HTTPS for signaling**. TLS on the signaling channel means an attacker on the network cannot modify the SDP in transit. Your signaling server must present a valid certificate. This is not belt-and-suspenders security — it is the load-bearing structure.

### The WebRTC identity provider (IdP): an advanced option

RFC 8827 describes an additional mechanism: a third-party **Identity Provider** that can cryptographically vouch for the binding between a user identity (e.g., an email address) and a DTLS fingerprint. This goes beyond "the channel was not intercepted" to "I can prove this fingerprint belongs to alice@example.com." In practice, IdP integration is rarely used in production systems today — most applications rely on application-level authentication (the user logs in, the server knows who they are, the server is trusted not to substitute fingerprints). But you should know it exists for contexts where the signaling server itself must be untrusted.

### P2P encryption versus server-terminated encryption

When Alice and Bob connect peer-to-peer, the DTLS handshake runs between their two browsers. Mallory's server is never in the picture. The encryption is genuinely end-to-end: only Alice's and Bob's browsers ever see unencrypted media.

The moment you introduce a **media server** — an SFU, MCU, or recording server (covered in Lessons 7 and 10) — this property is lost. The server terminates the DTLS-SRTP session. Alice's browser encrypts media toward the server's DTLS endpoint. The server decrypts it, then re-encrypts it toward Bob's DTLS endpoint. The server sees plaintext audio and video frames. DTLS-SRTP is intact in both legs, but the call is *not* end-to-end encrypted: the server is a trusted decryption point.

This is not a flaw. It is the necessary design for a system that needs to route, mix, record, or adapt media server-side. But it is critical that you understand it, because "we use WebRTC, which is encrypted" is not sufficient assurance in contexts where the server operator must also be outside the trust boundary — healthcare, legal, financial, or other confidential scenarios.

### True E2EE through an SFU: Insertable Streams and SFrame

If you need end-to-end encryption that survives a media server, you need an additional encryption layer that the server cannot touch.

The browser API for this is **RTCRtpScriptTransform** (the stable successor to the original experimental Insertable Streams API, now supported in Chrome, Edge, and with Firefox catching up — check current browser compatibility tables). It gives you a transform stream that intercepts encoded media frames — after they have been compressed by the codec but before SRTP encryption — and lets you apply arbitrary transforms.

**SFrame** (RFC 9143, published 2022) is the purpose-built standard for this layer. It adds a small header to the encoded frame, then encrypts the frame payload with AES-256-GCM using a key shared only among call participants (never held by the server). The encrypted SFrame payload is handed to SRTP as opaque data; SRTP wraps it in its normal transport encryption. On the receive side, SRTP is stripped, then SFrame is decrypted using the shared key.

The SFU forwards the frames without ever being able to decrypt the SFrame payload. It can still perform congestion control, jitter buffering, and simulcast layer selection based on the SFrame header and unencrypted RTP metadata — it just cannot see the content.

Key distribution for SFrame (deciding how participants securely share a per-call key without the server learning it) is a separate problem, typically solved with a Messaging Layer Security (MLS) group key protocol, which is outside the scope of this lesson but worth knowing exists.

The practical situation as of 2026: `RTCRtpScriptTransform` is production-ready in Chrome and Edge; Firefox support is stabilizing; Safari support lags. AES-256-GCM is hardware-accelerated (AES-NI) on most modern CPUs, keeping overhead low. The primary deployment cost is key management, not encryption performance.

---

## The workflow (copy this)

This procedure lets you trace the fingerprint from SDP through the DTLS handshake with real browser tooling.

**What you need:** Chrome or Edge, a working two-peer WebRTC session (your own demo from Lessons 2–5, or any WebRTC site you control with browser DevTools access).

1. **Open `chrome://webrtc-internals`** in a new tab before initiating the call. This page captures all RTCPeerConnection activity in real time.

2. **Initiate the call** in another tab. As soon as the offer is created, `webrtc-internals` will show an entry for the PeerConnection.

3. **Click on the PeerConnection entry** and find the **"setLocalDescription"** call in the event log. Click "SDP" to expand it. Locate the `a=fingerprint:sha-256` line and copy the hex value.

   ```
   a=fingerprint:sha-256 4A:AD:B9:B1:3F:82:18:3B:54:02:12:DF:
                         3E:5D:49:6B:19:E5:7C:AB:3E:14:B3:E5:
                         F6:79:C9:78:8D:23:AE:62
   ```

4. **Find the "setRemoteDescription"** call and copy the remote peer's fingerprint from that SDP as well.

5. **Scroll to the "Stats" section** in `webrtc-internals`. Look for a `RTCTransport` stats row. It will report:
   - `dtlsState`: should be `connected`
   - `dtlsRole`: either `client` or `server` (whichever role this peer took)
   - `localCertificateId` and `remoteCertificateId`

6. **Click the `remoteCertificateId`** link (if your Chrome version exposes it) to see the certificate details including the fingerprint. Compare it byte-by-byte against the fingerprint you captured from the remote SDP in step 4. They must be identical.

7. If you have Wireshark with a DTLS dissector, you can also capture the UDP packets and observe the DTLS `Certificate` message in the handshake, confirming the same DER-encoded certificate appears on the wire.

8. **(Optional) Force a mismatch for learning.** In your JavaScript, after creating the `RTCPeerConnection` but before calling `setRemoteDescription`, manually modify the remote SDP string to corrupt one character of the fingerprint hex. Observe that the DTLS handshake fails and `dtlsState` transitions to `failed`. The browser logs a security error.

---

## Produce the artifact

Fill in this threat model template. Write it as a paragraph you could include in a security design document.

---

**Threat model: WebRTC call security (P2P with signaling server)**

*Context:* Two browser clients, Alice and Bob, conduct a video call. Signaling is handled by [your server technology — e.g., a WebSocket relay you operate]. No media server; traffic flows peer-to-peer after ICE completes.

*What the attacker can do if signaling runs over plain WebSocket (ws://):*

> An attacker with access to the network path between Alice and the signaling server can intercept Alice's SDP offer, replace her `a=fingerprint` attribute with a fingerprint for a certificate the attacker controls, and forward the modified SDP to Bob. Bob, receiving a fingerprint that matches the attacker's DTLS endpoint, will successfully complete a DTLS handshake with the attacker rather than Alice. The attacker performs the same substitution on Bob's answer toward Alice. Both DTLS handshakes complete without error from each peer's perspective. The attacker decrypts and re-encrypts all media. Neither Alice nor Bob observes a connection failure.

*What the attacker cannot do once signaling runs over WSS (HTTPS/TLS):*

> An attacker on the network path can observe that a connection is occurring and can record the encrypted SDP blobs, but cannot modify them without the TLS session key. Alice and Bob's fingerprints arrive at each peer as sent. When the DTLS handshake completes, each side's locally-computed certificate hash matches the fingerprint from SDP, and the connection proceeds. The attacker cannot inject substitute fingerprints, so a DTLS MITM is not feasible. Media is encrypted peer-to-peer; the server operator never sees unencrypted frames.

*Residual trust boundary:*

> The signaling server operator is trusted to forward SDP without modification. If the server operator is also the attacker (i.e., the threat model requires the server to be untrusted), WSS is not sufficient. In that case, true end-to-end encryption via RTCRtpScriptTransform / SFrame is required, with keys established through a mechanism independent of the server (e.g., a pre-shared key, out-of-band verification, or MLS group key agreement).

---

Fill in the bracketed fields, and add a line noting whether your signaling server is operated by you, a third party, or is multi-tenant. That single sentence defines the residual threat boundary.

---

## Pitfalls

**Pitfall 1: "We use WebRTC, so we're encrypted" in a compliance context**

The fix: Encrypt ≠ end-to-end encrypted when a media server is involved. WebRTC mandates DTLS-SRTP on each hop, but the server at the hop boundary decrypts and re-encrypts. Explicitly name who your trusted decryption points are in any compliance document. For a recording server, the server *must* decrypt; that is unavoidable and must be documented.

---

**Pitfall 2: Running signaling over plain WebSocket in development and shipping it**

The fix: Use WSS from day one — not just in production but in staging and any environment where the signaling server is reachable over a network (i.e., not localhost). The habit of `ws://` in development normalizes insecure signaling. A production push that forgets to flip the scheme is a real class of incident.

---

**Pitfall 3: Assuming `dtlsState === 'connected'` means security is intact**

The fix: `dtlsState` tells you the DTLS handshake completed. It does not tell you whose certificate was used. If fingerprints were swapped by a MITM before reaching the browser, DTLS will still complete successfully — against the wrong peer. Fingerprint integrity is guaranteed by the signaling channel's TLS, not by the DTLS handshake itself.

---

**Pitfall 4: Treating localhost as safe for fingerprint integrity**

The fix: `localhost` is genuinely safe for fingerprint integrity because there is no network path to attack. But as soon as the signaling URL is a hostname or IP (even on a LAN), the threat model changes. The development-to-staging boundary is where this bites most teams.

---

**Pitfall 5: Believing SFrame / Insertable Streams is universally supported**

The fix: As of mid-2026, `RTCRtpScriptTransform` is fully supported in Chrome and Edge, stabilizing in Firefox, and limited in Safari. Always check current MDN compatibility tables before committing to an E2EE architecture that depends on it. For a Safari-inclusive deployment, evaluate fallback strategies or accept the limitation explicitly.

---

**Pitfall 6: Conflating data channel security with media security**

The fix: Media (audio/video) is encrypted with SRTP keyed by DTLS. Data channels run SCTP *inside* DTLS directly — there is no SRTP layer. Both are secure. The distinction matters when you are reading `webrtc-internals` stats or debugging connection failures: a media transport failure and a data channel failure have different diagnostic paths even though both use DTLS.

---

**Pitfall 7: Ignoring DTLS version negotiation with media servers**

The fix: Your media server must negotiate DTLS 1.3 with clients that support it, and must not silently fall back to deprecated DTLS 1.0/1.1. Browsers now reject deprecated versions. If your media server's WebRTC library is old, it may offer only DTLS 1.2 or lower, causing handshake failures or, worse, negotiating a weaker version than the client would prefer. Keep your server-side libwebrtc or equivalent up to date.

---

## Terms used

- **DTLS (Datagram TLS):** TLS adapted for UDP, adding retransmission and sequencing. WebRTC uses it to exchange keying material for SRTP and to encrypt data channels directly.
- **SRTP (Secure RTP):** The encrypted transport for WebRTC audio and video. Provides confidentiality, authentication, and replay protection. Cannot be disabled in browser WebRTC.
- **DTLS-SRTP:** The protocol defined in RFC 5764 that uses a DTLS handshake to establish the master key and salt used to initialize SRTP.
- **Self-signed certificate:** An X.509 certificate signed by its own private key, with no CA chain. WebRTC endpoints use these because identity is established via fingerprints, not a CA hierarchy.
- **Fingerprint:** The SHA-256 hash of a peer's DTLS certificate. Embedded in SDP as `a=fingerprint:sha-256 ...`. The binding between signaling identity and the media-layer key.
- **MITM (man-in-the-middle):** An attacker who sits between two communicating parties, intercepting and potentially modifying messages. The primary threat that signaling TLS and fingerprint verification are designed to prevent.
- **End-to-end encryption (E2EE):** A property where only the communicating endpoints can decrypt the content. Satisfied by plain P2P WebRTC. Broken when a media server terminates and re-initiates DTLS-SRTP.
- **RTCRtpScriptTransform:** The W3C API (stable successor to experimental Insertable Streams) that gives JavaScript access to encoded media frames before SRTP encryption, enabling application-layer E2EE.
- **SFrame (RFC 9143):** A standardized per-frame encryption protocol designed to be applied before SRTP, enabling E2EE through SFUs. Encrypts the encoded frame payload with AES-256-GCM.
- **IdP (Identity Provider):** An optional third-party service (RFC 8827) that can cryptographically bind a user identity to a DTLS fingerprint, enabling verified identity assertions beyond signaling-channel trust.
- **Perfect Forward Secrecy (PFS):** A property of key exchange protocols where compromise of a long-term key does not expose past session keys. DTLS 1.3 mandates ephemeral key exchange, providing PFS.
- **`dtlsState`:** An `RTCTransport` attribute and stats field reporting the current state of the DTLS handshake: `new`, `connecting`, `connected`, `closed`, or `failed`.
- **SCTP (Stream Control Transmission Protocol):** The transport protocol underlying WebRTC data channels. Tunneled inside DTLS, providing reliability options and multi-stream delivery.
- **MLS (Messaging Layer Security):** An IETF protocol (RFC 9420) for scalable end-to-end group key distribution. Relevant to WebRTC E2EE as the key management layer that SFrame itself does not define.

---

## Going deeper

**Read:**
- RFC 8827 (WebRTC Security Architecture) — the canonical statement of the trust model. Sections 5–7 are directly relevant to this lesson.
- RFC 5764 — the DTLS-SRTP protocol definition.
- RFC 9143 — the SFrame specification.
- "WebRTC for the Curious," Chapter 4 (Securing) — free online, written by libwebrtc contributors, technically precise.
- The W3C `RTCRtpScriptTransform` specification — for current API shape and browser status.

**Practice:**
- Instrument your Lesson 5 demo to log the `a=fingerprint` from both SDPs and verify they match what `webrtc-internals` reports for `remoteCertificateId`. Write the threat model paragraph using the template above.
- Try the fingerprint corruption exercise from The Workflow step 8 to observe DTLS failure directly.
- Read the `RTCTransport` stats object in JavaScript using `peerConnection.getStats()` and print `dtlsState`, `localCertificateId`, and `remoteCertificateId`.

**Bridge to the next rung:** Now that you understand why P2P encryption is strong but bounded by the signaling trust model, you are ready to ask the scaling question. Two peers exchanging N tracks works, but what happens when N peers each need to receive from every other peer? Lesson 7 — Mesh vs SFU vs MCU — examines exactly that collapse, and the SFU topology that solves it. The media-server-terminates-DTLS trade-off you just learned is the reason SFU E2EE requires SFrame rather than the underlying WebRTC encryption layer.
