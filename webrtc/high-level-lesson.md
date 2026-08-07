# WebRTC — Peer-to-Peer Media and Data: The Complete Lesson

WebRTC is the browser's built-in stack for sending audio, video, and arbitrary data directly between peers at real-time latency — no plugin, no native binary, and (in the pure peer-to-peer case) no media server in between. It isn't a single product; it's a collection of standards. The W3C defines the JavaScript APIs (`getUserMedia`, `RTCPeerConnection`, `RTCDataChannel`); the IETF defines the wire protocols underneath (SDP, ICE, DTLS-SRTP, SCTP). Every major browser ships a full implementation today.

By the end of level 10 you will be able to: explain exactly what WebRTC gives you for free versus what you must build; stand up a signaling server and drive a full offer/answer handshake; reason about NAT traversal well enough to debug why a call won't connect; own the full lifecycle of a peer connection including tracks, data channels, and teardown; explain the security trust model and its actual boundaries; choose the right multi-party topology and defend the choice with numbers; configure simulcast/SVC for heterogeneous networks; read bandwidth-estimation stats to diagnose a bad call; and write a real architecture-and-cost brief for running WebRTC in production.

The ten levels build strictly on each other. Each rung surfaces the failure mode that the next rung exists to fix: level 1 gives you media capture, which is useless without level 2's rendezvous; level 2's rendezvous is useless without level 3's negotiation; level 3's negotiation produces a session neither side can reach without level 4's NAT traversal; and so on up to level 10, where all nine prior concerns collide into one operational system.

## How to use this lesson

Read top to bottom once, the way you'd read a course. Then use it as a reference during voice Q&A — ask "explain the glare problem again" or "why does TURN cost so much" and the answer is self-contained in this document; you won't need to look anything up elsewhere. The Glossary at the end is for quick lookups mid-conversation.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain the mental model: WebRTC is the call, not the phone book. Capture camera/mic with `getUserMedia`. |
| 2 | Novice | Build the signaling channel yourself — WebRTC deliberately doesn't specify one. |
| 3 | Novice | Drive the SDP offer/answer handshake and handle the signaling state machine, including glare. |
| 4 | Intermediate | Explain ICE/STUN/TURN and why NAT forces relay for a meaningful fraction of real connections. |
| 5 | Intermediate | Own `RTCPeerConnection`'s full lifecycle: state machines, tracks, transceivers, data channels, teardown. |
| 6 | Advanced | Explain the mandatory DTLS-SRTP encryption stack and its real trust boundary (the signaling channel). |
| 7 | Advanced | Choose mesh vs. SFU vs. MCU with bandwidth math, not vibes. |
| 8 | Expert | Configure codecs, simulcast, and SVC to serve heterogeneous devices/networks from one publisher. |
| 9 | Expert | Read GCC/TWCC/NACK/PLI/FEC stats to diagnose and explain call degradation on bad networks. |
| 10 | Master | Design and cost a production deployment: TURN economics, SFU geo-distribution, recording, observability, build vs. buy. |

---

## Level 1 — [Beginner] What WebRTC Actually Is (and Isn't)

**Capability:** Explain the mental model without handwaving — WebRTC is a browser-native stack for real-time P2P audio/video/data, not a product or a drop-in "add video" SDK. Know the three core APIs, know the secure-context requirement, and articulate the central gap WebRTC leaves for you to fill.

**Concept cluster:** The mental model.

### Teaching

Think of WebRTC as the telephone, not the phone book. It gives you a device that can capture your voice, transmit it, encrypt it, and play it back on the other end — a genuinely impressive stack of codec pipelines, encrypted transport, jitter buffers, congestion control, and hardware-accelerated media, all shipped in the browser with zero plugins. What it does *not* give you is any way for two strangers to find each other. It cannot tell peer A where peer B is, and it specifies no protocol for exchanging that information. That missing piece — called **signaling** — is application code you write yourself, using whatever transport you like (WebSocket is dominant, but HTTP polling, message queues, XMPP, even copy-paste all work, because the browser never touches it).

This is the single most important boundary in the whole subject: **WebRTC owns the media path; you own the rendezvous path.** Nearly every beginner confusion — "why can't I just connect two tabs?" — traces back to not having drawn this line clearly.

The three browser APIs that compose into the system:

- **`MediaDevices.getUserMedia()`** — prompts for camera/mic permission and resolves to a `Promise<MediaStream>` containing `MediaStreamTrack` objects (typically one `kind: "video"` and one `kind: "audio"`). Constraints (resolution, facing mode, noise suppression) are advisory by default; use the `exact` keyword to make them mandatory (the promise then rejects if hardware can't comply). This API lives in the separate Media Capture and Streams spec and works entirely standalone — no peer connection required.
- **`RTCPeerConnection`** — the heart of WebRTC. Manages SDP offer/answer negotiation, ICE candidate gathering and NAT traversal, the mandatory DTLS-SRTP encryption layer, and codec encode/decode pipelines. You add local tracks with `addTrack()`; remote tracks arrive via the `track` event. Its lifecycle is exposed through state properties (`connectionState`, `iceConnectionState`, `iceGatheringState`) — covered in depth at level 5.
- **`RTCDataChannel`** — a bidirectional channel for arbitrary text/binary data over the same peer connection, with no media involved. Configurable at creation as reliable/ordered (TCP-like) or unreliable/unordered (UDP-like). You can have very many data channels per connection (practical limits vary by browser).

**Why a secure context is mandatory:** `navigator.mediaDevices` is only defined in a secure context — HTTPS, or `localhost`/`127.0.0.1` for local dev (some browsers also permit `file://`, inconsistently — don't rely on it). On plain HTTP, `navigator.mediaDevices` is `undefined`, full stop, no graceful degradation. This is deliberate: it prevents silent eavesdropping by malicious iframes or MITM HTTP injection. Every downstream WebRTC API inherits this requirement.

**The permission model:** the first `getUserMedia()` call on an origin triggers a browser permission prompt. Denial rejects with `NotAllowedError`; missing hardware rejects with `NotFoundError`; hardware already in use rejects with `NotReadableError`. Once you have a stream, `track.enabled = false` mutes in software (hardware and light stay on); `track.stop()` releases the hardware permanently and cannot be undone — you must call `getUserMedia` again to resume. `RTCRtpSender.replaceTrack()` lets you swap the source track on a live connection (e.g., camera → screen-share) — detailed at level 5.

**The clean summary table** of what's provided vs. what's on you: WebRTC gives media capture, codec negotiation (SDP), NAT traversal (ICE), encryption (DTLS-SRTP), P2P data transfer, jitter buffers, and congestion control. It does *not* give you a way for peer A to find peer B, a signaling protocol or server, a STUN server URL, a TURN server, user identity/authentication, session/room management, or recording infrastructure. Every item in that second list is application code or infrastructure you own — none of it is optional, and getting your own camera on screen is roughly 5% of building a real call. The remaining 95% is coordination.

**Prove it:** Capture the local camera and mic with `getUserMedia`, render the stream in a `<video>` element on an HTTPS (or localhost) page, then write one paragraph correctly stating which parts of a real call WebRTC does and does not give you for free.

---

## Level 2 — [Novice] Signaling: The Part You Have to Build

**Capability:** Understand that WebRTC deliberately does not specify signaling; you must build (or closely understand) a channel that carries offers, answers, and ICE candidates before any media flows. Understand room/presence concepts as part of signaling.

**Concept cluster:** Rendezvous before media.

### Teaching

Picture two strangers meeting for lunch through a mutual friend who passes a note — "meet at the corner café at noon" — then steps away from the table entirely once the meeting starts. Signaling is that mutual friend. Before two browsers can exchange audio, video, or data they must agree on codecs, network addresses, and encryption keys. Neither side knows any of this about the other, and the browser can *generate* the necessary messages but has no built-in way to *deliver* them. That delivery channel — the signaling channel — is ordinary application code you write.

The W3C spec is silent on signaling *on purpose*: forcing one wire format would break integration with existing systems (SIP PBXes, XMPP, proprietary platforms). So the spec standardizes the browser-side machinery and leaves transport entirely up to you. This is a gift disguised as homework — more code upfront, but full control over your wire format, authentication, and metadata.

**What signaling carries**, precisely three categories: (1) SDP offers and answers — text blobs describing codecs, directions, and DTLS fingerprints, generated by `createOffer()`/`createAnswer()` and installed via `setLocalDescription()`/`setRemoteDescription()`; (2) ICE candidates — network addresses discovered incrementally and relayed via **trickle ICE** as they arrive, continuing to trickle in even after the offer/answer exchange completes; (3) application control messages — room presence, join/leave events — entirely application-defined, no standard format.

**What signaling does NOT carry:** no audio samples, no video frames, no data-channel payloads. None of that touches your server in a pure P2P setup. This is why a modest signaling server can handle thousands of concurrent calls on trivial bandwidth — it moves kilobytes of setup messages, not megabytes-per-second of media.

**The chicken-and-egg resolution:** you need an existing channel to establish a new one. The resolution is that the signaling channel is just an ordinary, pre-existing server connection (e.g., a WebSocket opened on page load) — it requires no WebRTC machinery itself. The peer connection is the *result* of messages flowing over that ordinary channel.

**The signaling state machine** (`RTCPeerConnection.signalingState`): `stable` (no negotiation in progress — the starting and healthy-ending state), `have-local-offer` (this peer called `setLocalDescription` with an offer, awaiting a response), `have-remote-offer` (this peer received and installed an offer, must now answer), `closed`. Illegal transitions throw — e.g., calling `createOffer()` while not `stable`. This state machine is the key to avoiding "glare" (both sides sending offers simultaneously), formally resolved by perfect negotiation at level 3.

**Transport tradeoffs:** WebSocket is the default choice — low latency, full-duplex, well-supported (Node's `ws` library is the standard minimal implementation). HTTP long-polling and Server-Sent Events work through more restrictive proxies at higher server load. Message queues (Redis pub/sub) suit horizontally scaled servers. Out-of-band exchange (email, QR codes, manual copy-paste) works too, proving the spec's transport-agnosticism, though it's human-speed. For nearly everything you'll build, WebSocket is right.

A minimal signaling server is just a **dumb relay**: it groups named clients into rooms and forwards opaque JSON between them without inspecting content. Its job is message relay, not business logic — keep it thin.

**Prove it:** Build a minimal WebSocket signaling server that relays opaque JSON messages between two named clients in a room, and demonstrate two browser tabs exchanging arbitrary text through it — no media yet.

---

## Level 3 — [Novice] Offer/Answer and the SDP Handshake

**Capability:** Walk the negotiation dance from memory: `createOffer` → `setLocalDescription` → signal → `setRemoteDescription` → `createAnswer` → `setLocalDescription` → signal back → `setRemoteDescription`. Know what SDP is and isn't. Know the signaling state machine and the perfect-negotiation glare fix.

**Concept cluster:** Negotiation before connection.

### Teaching

Before media can flow, two peers exchange capability manifests. SDP (Session Description Protocol, RFC 8866/RFC 4566) is the plain-text, line-oriented format that describes a session: codecs, clock rates, payload-type mappings, directions, transport parameters, DTLS fingerprints, and ICE credentials. It is generated by the browser, not hand-authored — you treat it as a mostly-opaque artifact you inspect but rarely edit ("SDP munging" is a real technique used by media servers, but it is fragile, browser-specific, and breaks across versions; reserve it for well-tested advanced cases).

**The six-step API sequence** that runs the whole negotiation: (1) offerer calls `createOffer()`, serializing attached tracks and capabilities into an SDP string; (2) offerer calls `setLocalDescription(offer)`, which stores it and kicks off ICE gathering; (3) offer is sent via signaling; answerer calls `setRemoteDescription(offer)`; (4) answerer calls `createAnswer()`, producing a strict subset of the offer's capabilities intersected with its own; (5) answerer calls `setLocalDescription(answer)`; (6) answer travels back; offerer calls `setRemoteDescription(answer)`. Both peers now sit in `signalingState: stable` with a consistent shared view of the session — codecs and transport parameters agreed. Modern browsers support calling `setLocalDescription()` with **no arguments**: the browser inspects current `signalingState` and auto-generates the correct offer, answer, or rollback. Use this modern form; it eliminates a whole class of "wrong type" errors.

**What SDP structurally contains:** session-level lines (`v=`, `o=`, `s=`, `t=`, with `t=0 0` meaning unbounded); one `m=` (media) section per media type, each listing payload-type numbers; and attribute lines (`a=`) inside each section carrying the substance — `a=rtpmap:<PT> <codec>/<rate>` maps a payload type to a codec name (e.g. `a=rtpmap:111 opus/48000/2`), `a=fmtp:<PT> <params>` carries codec-specific parameters, `a=ice-ufrag`/`a=ice-pwd` are ICE credentials (fresh on every renegotiation), `a=fingerprint:sha-256 ...` is the DTLS certificate hash (load-bearing for security, level 6), `a=sendrecv`/`sendonly`/`recvonly`/`inactive` sets directionality, and `a=mid` tags a media section for BUNDLE multiplexing (RFC 8843 — all media/data sharing one transport instead of one DTLS handshake per track). The answer's codec list must be a subset of the offer's, in matching `mid` order — that intersection property is what makes negotiation converge.

**`negotiationneeded`:** fires whenever local state changes in a way that needs a fresh offer/answer — adding a track after initial setup, creating a data channel. It does *not* fire during the very first setup (you call `createOffer` manually then). The standard handler pattern calls `setLocalDescription()` with no arguments and sends the result over signaling.

**Glare and perfect negotiation.** Glare is the collision where both peers send offers at roughly the same instant, leaving both in `have-local-offer` when a remote offer arrives — without a rule for who yields, this deadlocks or breaks the connection. **Perfect negotiation** resolves it by assigning roles: the **polite** peer rolls back its own pending offer (via the no-argument `setLocalDescription()` implicit-rollback form) and accepts the incoming one; the **impolite** peer ignores an incoming offer if it already has one pending. Roles must be asymmetric — both polite or both impolite re-creates deadlock. A common assignment: whoever initiated the room/connection is impolite; the joiner is polite. The pattern's core logic:

```js
const offerCollision = description.type === 'offer' &&
  (makingOffer || pc.signalingState !== 'stable');
ignoreOffer = !polite && offerCollision;
if (ignoreOffer) return; // impolite: drop the incoming offer, keep ours
await pc.setRemoteDescription(description); // polite or no collision: accept
```

Because both peers can run *identical* code (only the `polite` boolean differs), this pattern is the standard modern approach for any app that renegotiates mid-call — screen-share toggles, adding tracks, etc.

**Prove it:** Wire two `RTCPeerConnection` instances through your level-2 signaling server to complete a full offer/answer exchange, log both SDP blobs, and annotate where the codecs and connection-state transitions appear.

---

## Level 4 — [Intermediate] ICE, STUN, TURN, and Why NAT Is the Enemy

**Capability:** Explain the connectivity problem precisely: most peers sit behind NAT and cannot be dialed directly. Know the three candidate types, STUN vs. TURN's respective jobs, trickle ICE, and why symmetric NAT forces relay.

**Concept cluster:** Connectivity under real network conditions.

### Teaching

Picture mailing a letter to someone's internal office address — "desk 42, third floor" — which means nothing to the postal system outside the building. Most devices have a private IP (`192.168.x.x`, `10.x.x.x`) invisible from the open internet; a NAT router rewrites addresses on the way out and maintains a mapping table built *from outbound traffic only*. An unexpected inbound packet — like a remote peer trying to punch through — has no matching entry and gets silently dropped. **ICE (Interactive Connectivity Establishment, RFC 8445)** is the protocol that solves this: it does not route packets, it *discovers* every possible address a peer might be reachable at (a **candidate**), ships that list to the other side, and methodically tests every pairing until one works.

**NAT types matter enormously.** Full-cone and (address/port-)restricted-cone NATs reuse the same external port for all outbound traffic from a given internal source, so hole-punching generally succeeds. **Symmetric NAT** assigns a *unique* external port per destination — so the port a STUN server observes is only valid for traffic *from that STUN server*, not from your actual peer. Hole-punching fails categorically; you need a relay. Carrier-grade NATs used by mobile networks and many ISPs are almost always symmetric, which is why roughly 15–20% of real-world WebRTC sessions end up relayed even in 2026 (verify against your own population — mobile-heavy or enterprise-heavy audiences swing this higher).

**The three (really four) candidate types**, gathered in this priority order roughly: **host** (the device's actual local interface address — works on the same LAN, always gathered first); **server-reflexive (srflx)** (your public IP:port as observed by a STUN server, via a simple Binding Request/Response — works when at least one side is behind a cone NAT); **relay** (an address allocated on a TURN server that forwards all traffic on your behalf — works essentially always, at the cost of latency and the TURN operator's bandwidth bill); and **peer-reflexive (prflx)**, discovered dynamically mid-connectivity-check when an unanticipated source address shows up (you don't configure this — it just appears in `webrtc-internals`).

**STUN** (RFC 5389/8489) does exactly one thing: echo back the source address of an incoming request, telling a client its own public IP:port. It does not establish a connection and cannot help behind symmetric NAT — a common misconception. **TURN** (RFC 5766/8656) extends this with allocation: it opens a socket on your behalf, hands back that address as a relay candidate, and forwards every packet between you and the peer. TURN requires authentication (an open relay would be an abuse magnet); production credentials are short-TTL, HMAC-based, generated server-side per session — never hardcoded in client JS. TURN can run over TCP or even TLS on port 443 as a "nuclear fallback" indistinguishable from HTTPS traffic, for firewalls that block UDP outright.

**ICE's four phases:** (1) **Gathering** — host candidates emitted immediately, then STUN Binding Requests fired at each configured STUN server for srflx candidates, then TURN allocation for relay candidates; `iceGatheringState` transitions `new → gathering → complete`. (2) **Exchange via signaling** — each candidate fires the `icecandidate` event as it's found; with **trickle ICE** (RFC 8838) you relay each one immediately rather than waiting for full gathering, dramatically cutting setup latency. (3) **Connectivity checks** — ICE builds a checklist (the Cartesian product of local × remote candidates, a "candidate pair" per combination), fires STUN Binding Requests across all pairs, and the first pair to succeed becomes the **selected candidate pair**; priority roughly favors host > srflx > relay. (4) **Consent freshening** — even after connecting, ICE periodically re-checks the path is alive; silent failures (laptop moves networks) trigger `failed` and can be recovered via `pc.restartIce()`.

A crucial operational detail: `addIceCandidate()` throws if called before `setRemoteDescription()` has been set, because the browser needs the ICE credentials from the SDP to validate the candidate. The standard fix is a candidate queue — buffer incoming candidates, flush after `setRemoteDescription` resolves. This is one of the most common sources of "works sometimes" bugs.

**Prove it:** Configure `iceServers` with a public STUN server, observe candidate gathering and the selected candidate pair via `getStats()` or `chrome://webrtc-internals`, and produce a decision tree mapping NAT scenarios (your NAT type × peer's NAT type) to host/reflexive/relay outcomes.

---

## Level 5 — [Intermediate] PeerConnection Lifecycle, Tracks, and Data Channels

**Capability:** Own `RTCPeerConnection` over its full lifetime — interpret its overlapping state machines, add/replace/remove tracks correctly, choose the right data-channel reliability mode, and tear down cleanly with no leaked resources.

**Concept cluster:** Owning the connection object end-to-end.

### Teaching

`RTCPeerConnection` is not fire-and-forget; it's a switchboard running three *independent* state machines simultaneously, each firing its own events. **`signalingState`** tracks the offer/answer exchange (`stable`, `have-local-offer`, `have-remote-offer`, `closed`, etc. — see level 3). **`iceConnectionState`** tracks ICE specifically: happy path `new → checking → connected → completed`; failure branches to `disconnected` (often transient, may self-heal) or `failed` (permanent without an ICE restart). **`connectionState`** is the aggregate rollup of ICE + DTLS + SCTP health: `new → connecting → connected → disconnected → failed → closed`, and `closed` is terminal — you cannot reuse a closed connection, only construct a new one. The operational rule that separates working apps from flaky ones: **watch `connectionState` for user-facing status; watch `iceConnectionState` only for diagnostics** — the ICE layer can transiently blip to `disconnected` and recover without the call actually failing, and surfacing that to users as "call dropped" is a common, avoidable UX bug.

**Tracks and transceivers.** Every track you add via `addTrack()` gets paired into an `RTCRtpTransceiver` — a wrapper owning one `RTCRtpSender` (outbound) and one `RTCRtpReceiver` (inbound), exposing a `direction` (`sendrecv`, `sendonly`, `recvonly`, `inactive`). `addTrack()` triggers `negotiationneeded` because the remote side must learn about the new m-line. The important exception is **`replaceTrack()`**, called directly on a sender: swapping a camera track for a screen-share track through the *same* sender usually requires *no* renegotiation, because both are video and the already-negotiated codec/resolution envelope still applies — though the spec allows browsers latitude to renegotiate anyway if parameters fall outside that envelope, so test cross-browser. Receiving remote tracks happens via the `track` event, whose `event.streams` array gives you the `MediaStream` to attach to a `<video>` element.

**RTCDataChannel runs over SCTP, tunneled inside the same DTLS association as media** — not RTP at all. SCTP is message-boundary-oriented (one `send()` = one delivery unit, unlike TCP's byte stream). Reliability is configured at creation and is permanent for the channel's life: default `{ ordered: true }` behaves like TCP (good for chat, file transfer); `{ ordered: false, maxRetransmits: 0 }` is fire-and-forget (good for cursor positions or fast-changing game state, where a late update is worse than a dropped one); `{ ordered: false, maxPacketLifeTime: N }` discards after N ms. `maxRetransmits` and `maxPacketLifeTime` are mutually exclusive — passing both throws. Watch message size: keep individual sends comfortably under roughly 16 KB, since SCTP fragmentation behavior differs across browsers and oversized messages have historically closed channels silently in Chromium; chunk large payloads (like file transfers) at the application layer.

**Graceful teardown** matters because leaked connections cause real damage: the ICE agent keeps sending keepalives, camera/mic hardware and its indicator light stay live, and the remote peer may never learn the call ended (there's no TCP-FIN equivalent in ICE — its remote-side `iceConnectionState` degrades only after keepalives silently stop arriving). Correct sequence: stop all local tracks (`track.stop()` — releases hardware immediately), close data channels, call `pc.close()`, then null your reference. Send an explicit "hangup" message over signaling first if you want the remote to know immediately rather than waiting for consent-freshening timeouts to notice.

**Prove it:** Ship a working two-peer app that streams live video, opens a data channel carrying chat or cursor positions, handles a mid-call `replaceTrack` (camera to screen-share), and cleanly tears down on hangup with no leaked connections.

---

## Level 6 — [Advanced] Security: DTLS-SRTP and the Trust Model

**Capability:** Understand that WebRTC encryption is mandatory with no opt-out — and precisely where that guarantee's boundary sits: the signaling channel's integrity, not the DTLS handshake itself.

**Concept cluster:** Mandatory encryption and what it actually protects.

### Teaching

Picture a secure courier: the package is genuinely encrypted in transit, unbreakable on the road — but if an imposter runs the front desk where you hand off the package, they can open it, reseal it, and send it on. The delivery is perfectly honest; you were compromised at the desk. That is WebRTC's exact trust model.

**The mandatory stack:** every byte of media travels as **SRTP** (Secure RTP, RFC 3711) — confidentiality plus authentication plus replay protection; plain RTP is never permitted. Keys for SRTP are established by a **DTLS** (Datagram TLS) handshake — TLS adapted for unreliable UDP delivery, adding its own retransmission/sequencing. The combination is **DTLS-SRTP** (RFC 5764): DTLS's sole job is exchanging keying material; media itself flows over SRTP, not DTLS. Data channels, by contrast, run SCTP directly *inside* DTLS — no SRTP layer for them at all. As of the mid-2020s browsers have migrated to **DTLS 1.3** (RFC 9147), cutting the handshake to one round trip and mandating ephemeral key exchange for Perfect Forward Secrecy; deprecated DTLS 1.0/1.1 are rejected outright by modern browsers.

**WebRTC endpoints use self-signed certificates — there is no CA chain.** Trust is instead anchored entirely on the **fingerprint**: every `RTCPeerConnection` generates a certificate on creation, and the SHA-256 hash of that certificate is embedded in SDP as `a=fingerprint:sha-256 ...`. When the DTLS handshake completes, each peer computes the SHA-256 of the certificate actually presented on the wire and compares it against the fingerprint it received via SDP earlier. Match → trust established; mismatch → the connection aborts. This is the *entire* identity mechanism — no CA, no other anchor.

**This means the signaling channel is the trust anchor**, full stop. An attacker who controls signaling can intercept Alice's offer, strip her fingerprint, substitute their own, forward the doctored SDP to Bob — who then completes a "successful" DTLS handshake with the attacker, believing it's Alice. Do the same in the other direction and the attacker sits in the middle, decrypting and re-encrypting both streams, while both DTLS handshakes report success on both ends. Neither peer detects anything wrong; the encryption *worked*, the trust *establishment* was poisoned. The fix is simple and non-negotiable: **always run signaling over WSS/HTTPS.** TLS on signaling means an attacker cannot tamper with the SDP in transit, so fingerprint substitution isn't possible. `localhost` is a genuine exception — there's no network path to attack there — but the moment signaling has a real hostname, even on a LAN, the threat model is live.

**"End-to-end encrypted" has a precise scope.** Plain P2P WebRTC genuinely is end-to-end — only the two browsers ever see plaintext. The instant a media server (SFU, MCU, recording bot) sits in the path, it must terminate DTLS to do its job, so it sees plaintext frames even though DTLS-SRTP is intact on both legs. This is not a flaw — it's required for routing, mixing, or recording server-side — but it means "we use WebRTC, so we're encrypted" is *not* sufficient compliance language whenever the server operator must also sit outside your trust boundary (healthcare, legal, financial contexts).

**True E2EE through an SFU** requires an additional application-layer encryption pass the server cannot strip. The browser API is `RTCRtpScriptTransform` (the stabilized successor to the experimental Insertable Streams API), which exposes encoded frames — after codec compression, before SRTP — as a transform stream you can hook. **SFrame** (RFC 9143) is the purpose-built protocol for this: it adds a small header and encrypts the frame payload with AES-256-GCM using a key shared only among participants, never the server; the SFU still forwards the (now-doubly-wrapped) frame and can still do congestion control and simulcast layer selection from unencrypted RTP metadata, it just can't read content. Key distribution for SFrame is a separate hard problem, typically solved with an MLS (Messaging Layer Security, RFC 9420) group-key protocol. As of the mid-2020s, `RTCRtpScriptTransform` support is strongest in Chrome/Edge, stabilizing in Firefox, and lagging in Safari — verify current compatibility before committing an architecture to it, and note that adopting this path forecloses server-side recording (the server only ever sees ciphertext).

There's also an optional RFC 8827 **Identity Provider (IdP)** mechanism that can cryptographically bind a real user identity (e.g. an email) to a DTLS fingerprint — going beyond "the channel wasn't tampered with" to "this fingerprint provably belongs to alice@example.com." It's rarely used in practice; most production systems rely on application-level auth plus a trusted signaling server instead.

**Prove it:** Trace the DTLS fingerprint from the SDP to the actual handshake in `webrtc-internals`, then write a threat-model paragraph explaining what an attacker who controls the signaling server can and cannot do, and how fingerprint verification defends the media path.

---

## Level 7 — [Advanced] Mesh vs SFU vs MCU: Why P2P Doesn't Scale

**Capability:** Draw the topology tradeoff table from memory and apply it to a real decision — with actual bandwidth math, not intuition.

**Concept cluster:** Topology as architecture.

### Teaching

Picture a dinner party: two people converse easily, five people means everyone projecting to four others simultaneously while listening to four more, and by ten people the table is pandemonium — not because anyone's individual voice failed, but because the *total* simultaneous load per person scales with the group. That's mesh topology. An SFU is a conference moderator with a PA system: everyone speaks into one microphone, the moderator routes audio to whoever needs it, and your own throat only has to project once regardless of room size. An MCU is a TV studio director who takes every camera feed, cuts them into one composite, and hands every viewer a single channel — cheap for viewers, expensive for the studio doing the mixing.

**Mesh: the combinatorial trap.** In a full mesh of N participants, total connections in the room = N×(N−1)/2 (for N=5: 10 connections; N=50: 1,225). Each peer holds N−1 `RTCPeerConnection`s and, for stream cost B, pays uplink = B×(N−1) and downlink = B×(N−1) — the uplink figure is the killer, since most consumer connections are asymmetric (upload is 5–10× smaller than download). At N=8 and B=800 kbps, uplink per peer alone is 5.6 Mbps — already near or over what many home connections comfortably sustain. CPU is the other constraint: encoding to N−1 simultaneous connections, each maintaining its own RTCP feedback loop, loss-recovery state, and congestion controller, degrades browsers past roughly 4–6 active peer connections on typical laptops (this is a rough rule of thumb, not a hard constant — it depends on device, codec, and resolution; benchmark your own target tier). Signaling and connection-setup load also scale quadratically: the Nth joiner triggers N−1 new DTLS handshakes.

**SFU: upload once, forward many.** A Selective Forwarding Unit receives exactly one inbound stream per participant and forwards RTP packets to subscribers *without decoding* — it operates below the codec layer, reading headers and copying payloads, which is fundamentally cheaper than transcoding. Per-participant uplink becomes **constant**: B regardless of N. Downlink still scales as B×(N−1) in the naive worst case, but simulcast and SVC (level 8) bring this down dramatically in practice. Server bandwidth is the SFU's real cost center — inbound scales as B×N, outbound (worst case, no adaptive forwarding) as B×N×(N−1), which for 50 participants at 1 Mbps each is a genuinely large number (~2.45 Gbps naive) before any optimization. Server CPU, by contrast, is comparatively cheap: because there's no transcoding, a single core can forward hundreds of streams — the SFU is I/O-bound, not compute-bound, which is why horizontal scaling is straightforward. Layout control stays entirely client-side since each subscriber gets independent tracks — full flexibility, at the cost of the client having to decode and render up to N−1 streams itself.

**MCU: composite on the server.** An MCU decodes every stream, mixes audio, composites video into one frame, and re-encodes it per subscriber — each client gets exactly one stream regardless of room size, indistinguishable bandwidth-wise from a 1:1 call. This is the right tradeoff for thin/constrained clients: old hardware, cellular-only mobile, telephony/PSTN gateways, or set-top boxes that can only decode a single stream. The cost is entirely on the server: decode N streams, run a real-time compositor, re-encode — CPU-expensive, and layout changes require re-encoding. Critically, because the MCU must decode to mix, **it structurally cannot support end-to-end encryption** — it is a decrypt-and-re-encrypt hop by definition, no amount of engineering routes around this. If E2EE is a genuine requirement, MCU is off the table from the start.

**The 2025-era selection rule, approximately:** P2P/mesh for 2–4 participants where zero server cost is the priority; SFU for 5 to hundreds of participants — the default for any serious group-calling product; MCU for specialized cases — telephony gateways, broadcast/interactive-TV composites, or genuinely constrained legacy endpoints. Verify current guidance against your target vendor's docs, since these thresholds shift with hardware and codec improvements.

**Disqualifying-constraint checklist**, run in order when making the call: E2EE required → MCU eliminated. Zero server budget → mesh only, accept the participant cap. Thin clients/telephony → MCU's constant-download advantage may justify its cost. Flexible per-user layout required → SFU beats MCU's server-fixed composite. Server-side recording required → SFU or MCU (mesh recording requires one peer to record-and-upload, which is fragile).

**Prove it:** Produce a topology decision matrix and back-of-envelope bandwidth math for 2, 5, and 50 participants under mesh vs. SFU vs. MCU, and defend in writing the participant count at which you'd abandon mesh for an SFU.

---

## Level 8 — [Expert] Codecs, Simulcast, and SVC

**Capability:** Know the codec landscape, reorder codec preferences correctly, configure simulcast on a publisher, understand SVC as the alternative lever, and write the rule an SFU uses to pick which layer to forward per subscriber.

**Concept cluster:** Delivering quality across heterogeneous devices and networks.

### Teaching

Picture a TV broadcast truck capturing one HD feed, which the headend then splits into 1080p for fiber subscribers, 720p for satellite, and 360p for mobile — the truck records once; distribution takes it from there. WebRTC **simulcast** is exactly that, applied to a browser tab: without it, an SFU has to relay one stream to everyone, forcing an impossible choice between insulting your best-connected subscribers or destroying your worst-connected ones. With simulcast, the publisher encodes the same camera feed at several resolutions/bitrates simultaneously and sends all of them as independent RTP streams; the SFU picks, per subscriber, whichever layer fits that subscriber's current bandwidth — two viewers of the same speaker can be on completely different quality tiers without either knowing.

**Audio is basically solved: Opus.** It's the mandated codec (RFC 7587) — nothing to negotiate. It internally switches per-frame between SILK (speech-optimized) and CELT (music/low-latency), dynamically spans roughly 6–510 kbps, supports DTX (suppressing packets during silence, roughly halving bandwidth in typical conversational calls where not everyone talks at once) and in-band FEC (embedding a low-bitrate copy of the previous frame so a single lost packet can be reconstructed). The only audio "decisions" left are parameter tuning — bitrate ceiling, DTX, FEC — not codec choice.

**Video is where the real tradeoffs live.** VP8 is the guaranteed-interoperability floor — every conformant browser supports it, but its compression is the weakest of the group; treat it as fallback, not preference. H.264 Constrained Baseline is mandated alongside VP8 and remains the practical cross-platform baseline, especially wherever a native iOS/macOS endpoint is in the mix — hardware encode is nearly universal on mobile silicon, making it cheap on battery, though it has no usable SVC mode in the WebRTC ecosystem (simulcast or nothing). VP9 delivers roughly 30–40% better compression than VP8 at equal quality and — critically for SFU architecture — has mature, well-specified SVC support; it's the practical default for a modern browser-only deployment. AV1 offers the best compression of the four, was designed with SVC as a first-class feature across all three dimensions (spatial/temporal/quality), but real-time software encode is compute-heavy and Safari's *encoding* support (as opposed to decoding on newer hardware) still lags — verify current tables before treating it as a safe primary choice; offer it as a negotiated preference that degrades gracefully, not a hard requirement.

**Codec negotiation happens in SDP**, with the offerer listing payload types in preference order and the answerer intersecting. You reorder or prune this list with `RTCRtpTransceiver.setCodecPreferences()`, called on the transceiver *before* `createOffer`/`createAnswer` — it can reorder or remove codecs the browser supports, never add ones it doesn't:

```js
const codecs = RTCRtpSender.getCapabilities('video').codecs;
const preferred = [...codecs.filter(c => c.mimeType === 'video/VP9'),
                   ...codecs.filter(c => c.mimeType === 'video/H264')];
transceiver.setCodecPreferences(preferred);
```

**Simulcast is configured at transceiver-creation time**, via `sendEncodings` inside `addTransceiver` — never via plain `addTrack`, which doesn't accept it. Each layer entry needs a unique `rid` (Restriction Identifier) and typically a `maxBitrate` plus a `scaleResolutionDownBy` factor:

```js
pc.addTransceiver(videoTrack, {
  direction: 'sendonly',
  sendEncodings: [
    { rid: 'high',   maxBitrate: 2_000_000, scaleResolutionDownBy: 1 },
    { rid: 'medium', maxBitrate:   800_000, scaleResolutionDownBy: 2 },
    { rid: 'low',    maxBitrate:   200_000, scaleResolutionDownBy: 4 },
  ],
});
```

This produces three independent SSRC streams over the same DTLS-SRTP connection, tagged in SDP with `a=rid` lines and `a=simulcast:send`. The SFU receives all three and forwards only the appropriate one per subscriber — it never mixes or transcodes them. The layer *structure* (how many `rid` entries) is frozen at negotiation time; `RTCRtpSender.setParameters()` can adjust bitrate or toggle a layer active/inactive live, but adding or removing layers requires renegotiation. Always call `getParameters()` fresh immediately before `setParameters()` — the parameters object carries an expiring transaction ID, and reusing a stale copy throws. Verify simulcast is actually working by checking `getStats()` for multiple `outbound-rtp` entries with distinct `rid` values; a `qualityLimitationReason` of `"bandwidth"` or `"cpu"` on any of them tells you why that layer is throttled.

**SVC (Scalable Video Coding)** achieves a similar outcome differently: instead of three independent streams, the encoder embeds spatial/temporal quality layers *inside one stream* via a dependency structure — a base layer is independently decodable, enhancement layers reference it and add fidelity. The SFU reads a dependency-descriptor header extension and can drop enhancement packets to reduce effective bitrate without asking the encoder for anything new. Configured via a `scalabilityMode` string like `'L3T3'` (3 spatial layers, 3 temporal layers) or `'L1T3'` (temporal-only). Tradeoff versus simulcast: SVC uses less publisher uplink and CPU (one encode pass, not three) and can switch temporal layers without a fresh keyframe, but needs codec support the SFU must understand — VP9 has solid SVC support, AV1's is less battle-tested in SFUs, and Safari as of the mid-2020s supports only temporal-only SVC modes, so anything depending on spatial SVC needs a simulcast fallback for Safari subscribers.

**The SFU's layer-selection rule**, concretely: for each subscriber, read their estimated downlink bandwidth (from REMB or TWCC feedback — level 9 covers these mechanisms), and — working from highest quality down — pick the first layer whose actual current bitrate, multiplied by a headroom factor (commonly ~1.2, to avoid oscillation right at the boundary), still fits under that estimate; if none qualify, fall back to the lowest layer rather than starving the subscriber entirely. Switching *up* a layer typically needs a fresh keyframe (the SFU requests one via PLI), while switching *down* can happen immediately since the subscriber just discards the old stream; production SFUs add hysteresis — requiring the bandwidth estimate to hold above threshold for a couple of stable seconds before switching up — specifically to prevent visually jarring alternation between resolutions.

**Prove it:** Enable simulcast on a publisher via `addTransceiver`/`setParameters`, confirm the multiple layers in `getStats`, and write the rule by which an SFU should choose which layer to forward to a given subscriber under network pressure.

---

## Level 9 — [Expert] Bandwidth Estimation and Resilience on Bad Networks

**Capability:** Explain how WebRTC keeps a call alive as the network degrades — the congestion-control signals, the repair toolkit, and how to read `getStats()` to diagnose what's actually happening.

**Concept cluster:** Staying alive when the network fights back.

### Teaching

Picture filling a bathtub through a garden hose someone keeps invisibly pinching: you can't see the kink, only that the tub fills more slowly, and you must infer the pinch, adjust your pour rate, and mop up whatever spills. WebRTC's congestion control is exactly that loop — the receiver feels congestion first (packets late or missing), but only the sender can turn the encoder down, and closing that feedback loop fast enough to matter is the whole engineering problem.

**Google Congestion Control (GCC)** is the default estimator built into libwebrtc (Chrome, Edge, and most production SFUs/mobile SDKs), fusing two signals into one target bitrate. The **delay-based estimator** (the main channel) tracks the gap between how far apart packets were *sent* versus how far apart they *arrived* — a widening gap means a queue is building somewhere in the network. This inter-arrival gradient feeds a Kalman filter classifying the link as underloaded/normal/overloaded; the estimate backs off sharply on overload and creeps up slowly when calm (a deliberate asymmetry — the AIMD, Additive-Increase-Multiplicative-Decrease, shape). The mechanism carrying arrival timestamps back to the sender is **TWCC (Transport-Wide Congestion Control)**: the receiver timestamps every packet across every SSRC with a shared sequence number and reports back roughly every 50 ms, giving a global rather than per-stream view of queue buildup — the reason modern congestion control outperforms the older REMB (Receiver Estimated Maximum Bitrate) approach, which is still seen in older SFUs as a fallback but loses out to TWCC when both are negotiated. The **loss-based estimator** is the backstop: above roughly 10% loss it forces bitrate down hard regardless of the delay signal; below roughly 2% it allows creep-up; in between it holds steady (these thresholds are implementation details that shift across libwebrtc releases — treat as rough guidance).

**The repair toolkit**, four distinct mechanisms for four distinct failure modes. **NACK + RTX**: the receiver detects a sequence-number gap and sends a Negative ACKnowledgement naming the missing packet(s); the sender resends on a dedicated RTX SSRC (separate payload type, so repair and original packets are distinguishable for congestion accounting). Effective for isolated random loss, but costs a full round trip — on a 200 ms RTT link, total repair latency of ~200 ms can arrive too late for a 33 ms video frame deadline, which is why audio (where even a 20 ms gap is jarring) generally prefers FEC over NACK. **PLI/FIR**: when the decoder's reference state is corrupted (not just one missing slice but an unusable chain), the receiver requests a fresh keyframe — PLI is a polite request, FIR a stronger demand; keyframes are expensive (10–30× the size of a typical predicted frame), so a spike in `pliCount`/`firCount` is a strong signal of sustained loss, aggressive bitrate cuts flushing the encoder's reference structure, or simulcast layer switches (which always require a keyframe). **FEC**: proactive redundancy sent *alongside* the original data, trading bandwidth for avoiding the retransmission round trip — Opus in-band FEC embeds a lower-bitrate copy of the previous frame at ~10-20% overhead (default-on in most browsers); RED bundles several previous audio frames for stronger burst-loss protection at higher cost; ULPFEC exists for video but is often outperformed by RTX in practice, and its overhead can actually worsen things under sustained congestion since it consumes bandwidth budget the congestion controller must account for. The mental model: **FEC spends bandwidth to buy time; NACK spends latency to buy time** — favor FEC on high-RTT links, NACK on low-latency loss-prone ones. **The jitter buffer** (NetEQ for audio in libwebrtc; a separate adaptive buffer for video) absorbs arrival-time variance, holding packets and playing them out on a smooth schedule — deeper [truncated]

**How this connects to simulcast (level 8):** when TWCC feedback shows a subscriber's downlink congesting, the SFU can simply switch that subscriber to a lower simulcast layer *without touching the publisher at all* — the subscriber gets lower resolution/framerate instead of a frozen or rebuffering call. This is why you'll see correlated PLI spikes and bitrate drops during network stress in your stats: they aren't independent events, they're the SFU executing a planned degradation (a layer switch always needs a fresh keyframe unless SVC is in play, in which case layers share a base stream and switching is nearly seamless).

**Reading `getStats()` for real diagnosis** — the fields that matter: `packetsLost` on `inbound-rtp` is the actual loss count (don't confuse with `nackCount`, which can exceed real loss since a single lost packet can trigger repeated NACK retries if the retransmit doesn't show up in time); `retransmittedPacketsSent` on `outbound-rtp` shows how many NACK-triggered resends actually went out — a `nackCount` spike without a matching `retransmittedPacketsSent` rise means the sender's RTX buffer already evicted the requested packet; `jitter` and `jitterBufferDelay`/`jitterBufferEmittedCount` (divide the latter pair for average buffer depth) show arrival variance; `qualityLimitationReason` (`none`/`bandwidth`/`cpu`/`other`) tells you *why* the encoder is below its ceiling; `candidate-pair.availableOutgoingBitrate` (Chrome-only) is GCC's own smoothed estimate — treat it as informational, not a hard permission slip, since the actual encoder target sits conservatively below it with headroom, and the estimate is inherently backward-looking. Pull stats from *both* sides and correlate by timestamp — NACK/PLI counts are most meaningful on the generating (receiving) side, and a sender-only view under-reports.

**Prove it:** Use network throttling (browser devtools or a traffic shaper) to induce loss and delay, capture and interpret the `getStats` timeline showing bitrate adaptation, retransmissions, and keyframe requests, and write up the cause-and-effect chain you observed.

---

## Level 10 — [Master] Running WebRTC in Production

**Capability:** Design and operate a real system under load — TURN economics, SFU geo-distribution, recording strategy under a given security model, an observability pipeline, and a defensible build-vs-buy call.

**Concept cluster:** Operational reality at scale.

### Teaching

Think of a WebRTC deployment like a long-haul airline route: the SFU is the aircraft (most visible, least where the money actually goes), TURN servers are the runways (metered, and you cannot opt out for the sessions that need them), and signaling is air-traffic control (cheap). Roughly 15–25% of real-world sessions require TURN relay depending on your audience's mix of mobile carrier-grade NAT and corporate firewalls — and that fraction is not evenly distributed: your enterprise customers and mobile-heavy users, often your most valuable segments, are exactly the ones most likely to need relay. TURN is expensive because it's pure transit — every relayed byte is sent once in, once out, so a 1 Mbps call costs 2 Mbps of relay bandwidth, and a fully-relayed 30-person webinar can mean tens of Mbps sustained through your relay infrastructure. **TURN bandwidth, not signaling compute, is typically the dominant cost line in a WebRTC deployment at any real scale.**

**Self-hosting coturn securely** requires non-obvious hardening: deny relay to RFC 1918 private ranges explicitly (`denied-peer-ip` rules for `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, and their IPv6-mapped equivalents) — without this, your TURN server is a pivot into your own internal network, a documented class of real-world exploit; use short-TTL HMAC-based ephemeral credentials generated server-side per session, never static credentials shipped in client JS (anyone can read those from DevTools and use your relay as a free proxy); expose TLS on port 443 for environments that block all non-443 UDP; disable the web admin interface in production or firewall it off; and patch promptly, since coturn is a C codebase with a real CVE history. Managed TURN providers (Twilio, Xirsys, Cloudflare, Metered, etc.) trade this operational burden for metered per-GB pricing — check current rates, which vary meaningfully by region.

**Geo-distribute SFU nodes; a single-region SFU is a correctness bug, not a performance nit.** Audio above roughly 150 ms one-way delay starts to feel like a walkie-talkie rather than a conversation, and pure light-speed propagation from, say, Sydney to Virginia is already ~180 ms — no amount of SFU code optimization changes that physics. **SFU cascading** solves multi-region calls: each participant connects to their nearest regional SFU node, and the regional nodes forward only the streams that actually need to cross regions to each other, so a Sydney participant's stream crosses the ocean once regardless of how many Virginia participants subscribe to it. Some platforms (LiveKit's cluster mode, Jitsi's "Octo") implement this as an infrastructure-level concern; others (mediasoup) require you to wire the cascade explicitly as a software concern. Sizing rule of thumb: a single well-provisioned SFU node handles hundreds of participants before hitting CPU limits; for moderate rooms (tens of participants) at 720p, you're typically network-egress-bound before you're CPU-bound.

**Recording is a topology- and security-dependent decision with three real strategies.** (1) **SFU-side individual track recording** — the SFU writes each incoming stream to disk separately; most compute-efficient, but requires async post-processing to sync tracks by timestamp and handle gaps. Good for high-volume archival where a live composite isn't needed. (2) **Composite egress via a headless-browser bot** — a hidden Chromium instance joins the room, renders the same grid your users see, and `MediaRecorder`/FFmpeg captures the output as one presentable file. This is the right choice when layout fidelity matters (webinars, courses) but costs real CPU per concurrent recording (a pool of GPU-capable instances at scale). (3) **Client-side `MediaRecorder`** — each participant records and uploads their own stream; zero server cost, but fragile (a crashed tab loses in-flight recording) and produces N separate files rather than one composite. **The E2EE constraint is absolute, not an engineering challenge to solve around:** if you've deployed insertable-streams E2EE, the server only ever sees ciphertext, so server-side recording and composite egress are both categorically impossible — only client-side recording survives, because only the client holds the key. If your product needs both compliance recording (HIPAA, FINRA) and E2EE, that's a genuine product-requirements conflict to resolve before implementation, not an implementation detail.

**Observability means building a real stats pipeline**, not eyeballing `webrtc-internals` in production. The four metrics that matter most: packet loss rate (computed as a delta between samples, not a raw cumulative counter — alerting on any nonzero `packetsLost` will fire on every session); round-trip time from `RTCIceCandidatePairStats.currentRoundTripTime` (sudden spikes flag path changes like Wi-Fi roaming); `qualityLimitationReason` (`bandwidth` sustained over time means the network, not the app, is the bottleneck); and freeze count/duration (the user-visible symptom that confirms something *was* wrong, even if it doesn't say why). The pipeline shape: poll `getStats()` every 2–5 seconds client-side, compute deltas, emit structured events keyed by session ID and participant ID (not just timestamp — you need to pull *this specific user's* full timeline when they report "my call broke at 2:47"), ingest to a time-series store, alert on anomalies. Sensible starting alert thresholds: TURN-relay fraction spiking above ~5% in a 5-minute window (possible STUN outage), session-average packet loss above ~3%, ICE failure rate above ~0.5%, and p95 call-setup time above ~5 seconds. Pre-built SDKs (ObserveRTC/`client-monitor-js`, Peermetrics) can save you from reinventing this instrumentation.

**Build vs. buy is a spectrum, not a binary**, with roughly four tiers: fully-managed CPaaS (Agora, Daily.co, Twilio Video — you manage nothing but app logic); managed SFU with self-run signaling (LiveKit Cloud, 100ms); fully self-hosted open source (LiveKit OSS, mediasoup, Janus — everything but hardware); and raw TURN plus fully custom code. CPaaS wins when your team has no WebRTC infrastructure experience, call volume is low-to-moderate, you need turnkey features (PSTN/SIP/compliance recording), or time-to-market beats unit economics for now. Self-hosting wins once you've crossed a volume threshold where managed per-minute pricing exceeds infra-plus-headcount, when data-residency rules preclude third-party media routing, when you need deep media-path customization, or when the real-time stack itself is your competitive moat rather than a bolt-on. The trap to avoid: the infra cost of self-hosting is the visible line item, but the *engineering* cost — someone who can diagnose ICE failures at 2 AM, patch a coturn CVE promptly, and capacity-plan before a big event — is the invisible one, and a single experienced WebRTC infra engineer's salary can dwarf what favorable infra math seemed to promise. Do the total-cost-of-ownership math, not just the server-bill math.

**Prove it:** Write an architecture-and-cost brief for a named scenario (e.g. "recorded 30-person webinars, US + EU") — choosing topology, sizing TURN and SFU capacity with qualitative cost drivers, specifying a recording approach, and stating the build-vs-buy recommendation with its reasoning.

---

## Glossary

**Answer** — The SDP document a callee generates in response to an offer, describing the subset of the offer's capabilities it accepts. Finalizes negotiation via `setLocalDescription`/`setRemoteDescription`.

**AV1** — Royalty-free video codec (Alliance for Open Media) with the best compression of the mainstream options; encode-side support still maturing on some platforms (verify current tables).

**Bandwidth Estimation** — The ongoing process by which a sender adjusts transmission rate to match available network capacity, using RTCP feedback, observed loss, and delay trends.

**BUNDLE** — SDP extension (RFC 8843) multiplexing all media/data tracks over one transport instead of one DTLS handshake per track.

**Candidate Pair** — One local ICE candidate paired with one remote candidate, tested for connectivity via a STUN Binding Request.

**Codec Negotiation** — The SDP-mediated process by which two peers agree on audio/video codecs; the answerer's list must be a subset of the offer's.

**Connection State (`connectionState`)** — High-level rollup of `RTCPeerConnection` health across ICE/DTLS/SCTP: `new`, `connecting`, `connected`, `disconnected`, `failed`, `closed`.

**coturn** — The most widely deployed open-source TURN/STUN server (RFC 5766/5389), supporting TCP/UDP/TLS.

**CPaaS** — Cloud vendors (Twilio, Daily, Vonage, Agora) exposing real-time communication primitives via API, abstracting away STUN/TURN/SFU/recording infrastructure.

**DTLS** — TLS adapted for UDP (RFC 6347/9147), used by WebRTC to authenticate peers and derive SRTP keying material.

**DTLS Fingerprint** — SHA-256 hash of a peer's DTLS certificate, embedded in SDP (`a=fingerprint:`). The load-bearing binding between signaling identity and the media-layer key exchange.

**DTLS-SRTP** — RFC 5764: DTLS establishes keys; SRTP encrypts media packet-by-packet using them.

**End-to-End Encryption (E2EE)** — Only the endpoints hold decryption keys. True for plain P2P WebRTC; broken by default once an SFU terminates DTLS — restorable via Insertable Streams/SFrame.

**FEC (Forward Error Correction)** — Proactive redundancy (Opus in-band FEC, RED, FlexFEC/ULPFEC) letting a receiver reconstruct a lost packet without a retransmission round trip.

**GCC (Google Congestion Control)** — libwebrtc's bandwidth estimator, fusing a TWCC-driven delay-based estimate with a loss-based estimate into one target bitrate.

**getStats()** — `RTCPeerConnection.getStats()`, returning an `RTCStatsReport` covering ICE, RTP, codec, and transport stats. Primary observability surface.

**getUserMedia()** — `navigator.mediaDevices.getUserMedia(constraints)`, requesting camera/mic access and resolving to a `MediaStream`. Requires a secure context.

**Glare** — Both peers simultaneously sending offers; resolved by perfect negotiation's polite/impolite roles.

**H.264** — Widely hardware-accelerated video codec; the practical interop baseline, especially for Safari and native iOS/macOS.

**Host Candidate** — An ICE candidate taken directly from a local network interface.

**ICE** — RFC 8445: gathers candidates, exchanges them via signaling, runs connectivity checks, selects the best working path.

**ICE Candidate** — A potential transport address for a peer: host, server-reflexive, relay, or peer-reflexive.

**ICE Connection State (`iceConnectionState`)** — `new`, `checking`, `connected`, `completed`, `failed`, `disconnected`, `closed`.

**iceServers** — Config array on `RTCPeerConnection` listing STUN/TURN URLs and credentials.

**Insertable Streams** — API (now `RTCRtpScriptTransform`) exposing encoded frames for application-layer transforms — primary use case is E2EE over an SFU.

**Jitter Buffer** — Receiver-side buffer (NetEQ for audio) absorbing arrival-time variance, trading latency for smoothness.

**Keyframe** — A self-contained video frame decodable without prior frames; requested via PLI/FIR after loss or on layer switches.

**MCU (Multipoint Control Unit)** — Decodes all streams, composites into one, re-encodes per subscriber. Constant client cost, high server cost, structurally E2EE-incompatible.

**MediaStream / MediaStreamTrack** — A container of tracks (from `getUserMedia`, etc.); a track is one audio or video source with `kind`, `label`, `readyState`.

**Mesh Topology** — Every participant connects directly to every other; N(N−1)/2 connections; uplink/CPU scale with N−1 per peer.

**NACK** — RTCP message (RFC 4585) requesting retransmission of specific lost packets.

**NAT** — Router technique mapping private IPs to a shared public IP; the root cause of P2P connectivity difficulty.

**Offer** — The initiating SDP document from `createOffer()`, enumerating codecs, transport params, and ICE credentials.

**Opus** — Mandatory WebRTC audio codec (RFC 7587); adaptive 6–510 kbps, supports in-band FEC and DTX.

**Perfect Negotiation** — Polite/impolite role pattern resolving glare via rollback, letting both peers run identical negotiation code.

**PLI / FIR** — RTCP messages requesting a fresh keyframe from the sender after decoder-breaking loss.

**Relay Candidate** — An ICE candidate from a TURN server; works nearly everywhere, at latency/bandwidth cost.

**Renegotiation** — A new offer/answer cycle triggered by `negotiationneeded` after adding/removing tracks or an ICE restart.

**RTCDataChannel** — Bidirectional arbitrary-data channel over SCTP-over-DTLS; configurable reliable/unreliable.

**RTCPeerConnection** — The central WebRTC object managing ICE, DTLS, codec negotiation, and media/data flow.

**RTCRtpReceiver / RTCRtpSender / RTCRtpTransceiver** — The inbound half, outbound half, and paired wrapper (with `direction`) for one media negotiation slot.

**RTX** — RFC 4588 retransmission mechanism carrying repair packets on a separate SSRC/payload type.

**SCTP** — Transport protocol under `RTCDataChannel`, tunneled inside DTLS; message-boundary-oriented with configurable reliability.

**SDP** — RFC 8866 text format describing a session's media capabilities and transport parameters; generated by the browser, not hand-authored.

**Secure Context** — HTTPS or localhost; required for `getUserMedia`, `RTCPeerConnection`, and Web Crypto.

**Selective Forwarding Unit (SFU)** — Forwards streams/layers per-subscriber without decoding; the dominant modern group-calling architecture.

**Server-Side Recording** — Capturing media on the server via an SFU/MCU-connected recording participant; incompatible with insertable-streams E2EE.

**Server-Reflexive Candidate** — Public IP:port as observed by a STUN server.

**SFU Cascading** — Interconnected regional SFU nodes forwarding only cross-region streams, reducing global-call latency and bandwidth.

**Signaling / Signaling Server** — The out-of-band exchange (and its relay server) of SDP and ICE candidates; WebRTC deliberately specifies no protocol for this.

**Simulcast** — Sender encodes/transmits the same source at multiple resolutions/bitrates on separate SSRCs; the SFU forwards the appropriate layer per subscriber.

**SRTP** — Encrypted RTP (RFC 3711); mandatory for all WebRTC media.

**STUN** — RFC 5389/8489 protocol reflecting a client's public IP:port back to it; insufficient alone for symmetric NAT.

**Symmetric NAT** — Assigns a unique external port per destination, breaking hole-punching and requiring TURN relay.

**Trickle ICE** — RFC 8838 optimization sending candidates to the remote peer as discovered, rather than waiting for full gathering.

**Transport-Wide Congestion Control (TWCC)** — RTCP feedback mechanism reporting per-packet arrival times across all streams, feeding GCC's delay-based estimate.

**TURN** — RFC 5766/8656 relay protocol forwarding media between peers when no direct path exists; requires authentication; the dominant cost line in most production deployments.

**VP8 / VP9** — Royalty-free video codecs; VP8 is the guaranteed-interop floor, VP9 offers ~30–40% better compression and mature SVC support.

**WebRTC** — The overall W3C/IETF standard: `RTCPeerConnection`, `RTCDataChannel`, `getUserMedia()`, mandatory DTLS-SRTP encryption, ICE-based NAT traversal, secure-context requirement.

**WebSocket** — Full-duplex persistent connection (RFC 6455); the dominant signaling transport choice, though not part of WebRTC itself.

**webrtc-internals** — `chrome://webrtc-internals`, a diagnostic page exposing real-time `getStats()` data for every active `RTCPeerConnection`.
