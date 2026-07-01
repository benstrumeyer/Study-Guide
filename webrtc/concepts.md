---
title: "WebRTC — Peer-to-Peer Media and Data: CONCEPTS Ladder"
tags: [webrtc, real-time, networking, browser, study-guide]
---

# WebRTC — Peer-to-Peer Media and Data

WebRTC is the browser's built-in stack for sending audio, video, and arbitrary data directly between peers at real-time latency — without a plugin, without a native binary, and (in the pure P2P case) without a media server. It is a collection of standards, not a product: the W3C spec defines the JavaScript APIs, and the IETF defines the wire protocols underneath. Every major browser (Chrome, Firefox, Safari, Edge) ships a full implementation today. The ten rungs below trace the route from "I have a camera" to "I run a reliable global service" — each rung depends on the ones beneath it, and each one surfaces the failure mode that the rung above it exists to fix.

---

## Rung 1 — [Beginner] What WebRTC Actually Is (and Isn't)

**Concept cluster:** The mental model

WebRTC gives you three core browser APIs: `getUserMedia` (capture camera/mic into a `MediaStream`), `RTCPeerConnection` (the connection object that owns codec negotiation, ICE, DTLS, and media transport), and `RTCDataChannel` (a bidirectional byte channel over the same peer connection). All three require a *secure context* — HTTPS in production, `localhost` in development — because the browser gates microphone and camera access on origin security. The phrase "peer-to-peer" is accurate and load-bearing: once a connection is established, media bits travel between browsers without touching your server. That is both the headline feature and the source of every hard problem that follows, because the internet was not designed for two random hosts behind NAT firewalls to dial each other directly.

What WebRTC deliberately does *not* give you: any mechanism for two strangers to find each other and exchange the metadata needed to connect. That missing piece is called signaling, and you build it yourself. Without signaling there is no call; with only signaling there is still no media. Understanding that boundary — WebRTC owns the media path; you own the rendezvous path — is the single most important mental model on this ladder.

**Handle:** Capture the local camera and mic with `getUserMedia` and render the stream in a `<video>` element on an HTTPS page, then write one paragraph correctly stating which parts of a real call WebRTC does and does not give you for free.

---

## Rung 2 — [Novice] Signaling: The Part You Have to Build

**Concept cluster:** Rendezvous before media

Because WebRTC is protocol-agnostic about signaling, you are free to use WebSockets (the dominant choice), HTTP long-polling, a message queue, XMPP, or even copy-paste. The signaling channel carries *session metadata* — offers, answers, and ICE candidates — not media frames. It must exist and be reachable before any peer connection attempt begins, which creates the classic bootstrapping tension: you need a server connection to set up the serverless connection. A minimal signaling server is just a relay: it accepts connections from named clients, places them into rooms, and forwards opaque JSON messages between them without inspecting content. Room and presence concepts (who is currently in a room, join/leave notifications) are part of signaling even though they feel like application logic. Keep the signaling server as thin as possible early on; its job is message relay, not business logic.

**Handle:** Build a minimal WebSocket signaling server that relays opaque JSON messages between two named clients in a room, and demonstrate two browser tabs exchanging arbitrary text through it — no media yet.

---

## Rung 3 — [Novice] Offer / Answer and the SDP Handshake

**Concept cluster:** Negotiation before connection

Before media can flow, both peers must agree on codecs, media directions, transport parameters, and security fingerprints. This agreement is reached through a structured dance: one peer calls `createOffer()` and passes the result to `setLocalDescription()`, sends the SDP blob over signaling, the remote peer calls `setRemoteDescription()` then `createAnswer()` and mirrors the same sequence back. SDP (Session Description Protocol) is a plain-text format that describes media capabilities — codec preferences, clock rates, RTP payload type mappings, DTLS fingerprints, and ICE credentials — but it is not something you author by hand; the browser generates it and you treat it as a mostly-opaque artifact you inspect but rarely edit. The signaling state machine transitions through states (`stable`, `have-local-offer`, `have-remote-offer`) as descriptions are applied, and handling both sides calling `createOffer` simultaneously — called "glare" — requires the *perfect negotiation* pattern (one peer is designated "polite" and rolls back its local description if it receives a collision). In practice, modern apps follow perfect negotiation conventions to handle renegotiation cleanly when tracks are added or removed mid-call.

**Handle:** Wire two `RTCPeerConnection` instances through your rung-2 signaling server to complete a full offer/answer exchange, log both SDP blobs, and annotate where the codecs and the connection state transitions appear.

---

## Rung 4 — [Intermediate] ICE, STUN, TURN, and Why NAT Is the Enemy

**Concept cluster:** Connectivity under real network conditions

The central hard problem of P2P is NAT. Most devices do not have a public IP address; they live behind a router that rewrites source addresses on outbound traffic and has no static inbound mapping. Two NATted peers cannot simply dial each other's private IP. ICE (Interactive Connectivity Establishment) is the protocol that solves this by gathering every possible way a peer might be reachable — *candidates* — and testing all combinations to find the best working path. A *host candidate* is the device's local interface IP. A *server-reflexive candidate* is the public IP:port observed by a STUN server (STUN's sole job: tell you what you look like from the internet). A *relay candidate* comes from a TURN server, which accepts your media on your behalf and forwards it to the remote peer when all direct paths fail — TURN is STUN plus a relay. The ICE agent gathers candidates, sends them over signaling as they arrive (*trickle ICE*, the standard optimization that avoids waiting for full gathering before the handshake starts), pairs them with remote candidates, runs STUN connectivity checks on all pairs simultaneously, and promotes the pair with the lowest priority that actually succeeds. *Symmetric NAT* — where the router assigns a different public port for each distinct outbound destination — breaks server-reflexive candidates entirely because the port STUN observed is only valid for traffic from the STUN server. That is the case that forces relay; expect it on some fraction of real-world mobile and corporate networks (the exact proportion varies by deployment; check current industry data for estimates).

**Handle:** Configure `iceServers` with a public STUN server, observe candidate gathering and the selected candidate pair in `chrome://webrtc-internals` or via the stats API, and produce a decision tree mapping NAT scenarios to host vs. reflexive vs. relay outcomes.

---

## Rung 5 — [Intermediate] PeerConnection Lifecycle, Tracks, and Data Channels

**Concept cluster:** Owning the connection object end-to-end

`RTCPeerConnection` is not a fire-and-forget object; it has layered state machines you must monitor and manage. The *connection state* (`new`, `connecting`, `connected`, `disconnected`, `failed`, `closed`) tracks the overall health of the ICE and DTLS layers; the *ICE connection state* and *signaling state* are separate machines that feed into it. Media is added as `MediaStreamTrack` objects via `addTrack()`, which creates an `RTCRtpSender`/`RTCRtpReceiver` pair called a *transceiver*. The transceiver model gives you explicit control over direction (`sendrecv`, `sendonly`, `recvonly`, `inactive`) and makes mid-call changes — like swapping the camera track for a screen-share via `replaceTrack()` — efficient: `replaceTrack` replaces the encoded source without renegotiation when the new track is compatible. Adding a new track of a different kind (e.g. adding screen video to an audio-only call) triggers renegotiation via the `onnegotiationneeded` event. `RTCDataChannel` runs over SCTP-over-DTLS on the same connection: it is configurable as ordered/reliable (like TCP) for use cases where message ordering matters (file transfer, chat) or unordered/unreliable (like UDP) for low-latency state updates where a dropped message is better than a stale one. Graceful teardown requires explicitly closing data channels, stopping tracks, and calling `peerConnection.close()` to release ICE and DTLS resources — leaking connections is a real operational hazard.

**Handle:** Ship a working two-peer app that streams live video and opens a data channel carrying chat or cursor positions, handles a mid-call `replaceTrack` (camera to screen-share), and cleanly tears down on hangup with no leaked connections.

---

## Rung 6 — [Advanced] Security: DTLS-SRTP and the Trust Model

**Concept cluster:** Mandatory encryption and what it actually protects

WebRTC mandates encryption with no opt-out: media travels as SRTP (Secure Real-Time Transport Protocol), and the encryption keys are established by a DTLS handshake (Datagram Transport Layer Security, currently transitioning from DTLS 1.2 to DTLS 1.3 in the broader ecosystem — check current browser support for exact rollout status). The binding between signaling identity and media keys is the DTLS certificate fingerprint: each peer includes the SHA-256 hash of its DTLS certificate in the SDP offer/answer, and both sides verify the fingerprint matches the certificate presented during the DTLS handshake. This creates a trust chain from the signaling exchange to the encrypted media path — which means the security of the media path is only as strong as the integrity of the signaling channel. An attacker who can intercept and modify SDP in transit can substitute their own DTLS fingerprint, becoming a man-in-the-middle for the media. Using WSS (WebSocket Secure) for signaling and validating TLS certificates on the signaling server is therefore not optional hygiene — it is what makes the WebRTC trust model hold. In plain P2P between two browsers, media is end-to-end encrypted between those two devices. The moment a server terminates the media path — as in an SFU or MCU — the server decrypts before forwarding, so "end-to-end" no longer applies in the cryptographic sense. *Insertable Streams* (exposed via `RTCRtpScriptTransform`) restore true end-to-end encryption through an SFU by letting the sender add an application-layer encryption layer that the SFU cannot strip; as of 2025, this API has solid support in Chromium-based browsers, is behind flags in Firefox, and is not yet in Safari — verify current support before shipping.

**Handle:** Trace the DTLS fingerprint from the SDP to the actual handshake in `webrtc-internals`, then write a threat model paragraph explaining what an attacker who controls the signaling server can and cannot do, and how fingerprint verification defends the media path.

---

## Rung 7 — [Advanced] Mesh vs SFU vs MCU: Why P2P Doesn't Scale

**Concept cluster:** Topology as architecture

In a mesh, every participant connects to every other participant: N peers require N×(N−1) peer connections and each sender uploads N−1 copies of their stream. Client uplink and CPU grow roughly with the square of participants; in practice mesh becomes painful above roughly 4–5 participants and breaks down well before 10, though exact limits depend on device capability and network conditions. An *SFU (Selective Forwarding Unit)* solves the uplink problem: each participant uploads one stream to the SFU, and the SFU forwards streams selectively to each subscriber without decoding. The client's uplink stays constant regardless of participant count; downlink grows with the number of received streams, but the SFU can apply simulcast or SVC layer selection to reduce it. An *MCU (Multipoint Conferencing Unit)* goes further: the server decodes every incoming stream, composites them into a single mixed frame (audio or video), and each client receives one stream regardless of how many people are in the call — cheap on clients, very expensive on server CPU/GPU, and inflexible for custom layouts. The selection rule in 2025 is approximately: P2P/mesh for 2–4 participants with zero server media cost as the priority; SFU for 5 to hundreds of participants, which is the default for any serious group calling product; MCU for specialized scenarios like telephony gateway interop, PSTN bridges, or clients so constrained they can only handle one incoming stream. Verify current participant-count guidance against your target SFU vendor's documentation, as capabilities shift with server hardware and codec improvements.

**Handle:** Produce a topology decision matrix and back-of-envelope bandwidth math for 2, 5, and 50 participants under mesh vs. SFU vs. MCU, and defend in writing the participant count at which you would abandon mesh for an SFU.

---

## Rung 8 — [Expert] Codecs, Simulcast, and SVC

**Concept cluster:** Delivering quality across heterogeneous devices and networks

WebRTC negotiates codecs through SDP: the offerer lists its preferences in priority order, and the answerer picks from the intersection. For audio, Opus is the universal baseline — wide codec, variable bitrate, excellent on lossy networks, mandatory in the WebRTC spec. For video, the landscape is: VP8 (widely supported, lower efficiency, reliable simulcast support), H.264 (the hardware-accelerated interop baseline, particularly important for Safari which historically favored it), VP9 (better compression than VP8, SVC support, broadly available), and AV1 (best compression, increasingly available but compute-intensive on encode — check current browser and device support before choosing it as a default). Codec preference order in SDP can be reordered with `RTCRtpSender.setParameters()`, but do not modify SDP strings by hand — it is fragile and the API is the correct surface. *Simulcast* solves the heterogeneous subscriber problem: the publisher creates multiple `encodings` in `setParameters()` — typically a high, medium, and low layer — and the SFU selects the appropriate layer per subscriber based on their available downlink. The publisher encodes and transmits all layers; the SFU routes, not transcodes. *SVC (Scalable Video Coding)* achieves a similar result within a single encoded stream by embedding spatial and temporal layers that can be independently decoded; VP9 and AV1 support SVC and this is the mechanism behind many modern SFU per-subscriber quality selections. Chrome gained SVC support starting around version 111; Firefox support is still limited as of 2025 — verify current compatibility before relying on it. The rule for layer selection under network pressure: the SFU should track per-subscriber available receive bandwidth (derived from RTCP feedback or TWCC reports) and forward the highest simulcast layer or SVC layer subset whose bitrate fits below that estimate with a safety margin.

**Handle:** Enable simulcast on a publisher via `encodings` (`RTCRtpSender.setParameters`), confirm the multiple layers in the stats, and write the rule by which an SFU should choose which layer to forward to a given subscriber under network pressure.

---

## Rung 9 — [Expert] Bandwidth Estimation and Resilience on Bad Networks

**Concept cluster:** Staying alive when the network fights back

WebRTC's congestion controller in libwebrtc (the C++ engine inside Chrome, Edge, and most production SFUs and mobile SDKs) is GCC — Google Congestion Control. GCC combines two signals: a *delay-based estimator* that measures the rate of change of one-way packet delay (derived from Transport-Wide Congestion Control, or TWCC, feedback — the receiver reports arrival timestamps for every packet and the sender reconstructs the delay trend) and a *loss-based estimator* that scales down when sustained packet loss exceeds a threshold. The two signals are combined into a single available-bandwidth estimate that drives the encoder target bitrate up or down. The repair toolkit layered on top: *NACK* (Negative ACKnowledgment) lets the receiver request retransmission of a specific lost RTP packet; *RTX* is the retransmission format on the sender side. *PLI* (Picture Loss Indication) and *FIR* (Full Intra Request) are feedback messages that ask the sender to emit a fresh keyframe when the receiver's decoder state is corrupted — triggered by significant loss. *FEC* (Forward Error Correction, standardized as FlexFEC per RFC 8854) adds redundancy packets proactively so that a burst loss can be repaired without a round-trip retransmission delay. The jitter buffer absorbs arrival-time variance before handing frames to the decoder, trading a small fixed delay for smooth playout. These mechanisms interact with simulcast layer-switching: when GCC estimates available bandwidth is falling, the SFU drops to a lower simulcast layer and the client avoids a freeze by switching to the lower-resolution stream rather than stalling. All of this is observable through `RTCPeerConnection.getStats()`, which surfaces per-SSRC bitrate, packet loss, retransmission counts, keyframe counts, and jitter — the stats API is your primary observability surface for debugging call quality.

**Handle:** Use network throttling (browser devtools or a traffic shaper) to induce loss and delay, then capture and interpret the `getStats` timeline showing bitrate adaptation, retransmissions, and keyframe requests, and write up the cause-and-effect chain you observed.

---

## Rung 10 — [Master] Running WebRTC in Production

**Concept cluster:** Operational reality at scale

Signaling infrastructure is cheap; TURN bandwidth is not. A meaningful fraction of real-world sessions require relay — estimates in the industry range widely depending on the user population (mobile vs. desktop, enterprise vs. consumer, geography), but relay is common enough that TURN bandwidth, not signaling, is typically the dominant infrastructure cost in a WebRTC deployment. Self-hosting TURN with coturn is viable and well-documented, but requires careful attention to authentication (short-lived credentials via the TURN REST API or HMAC-based time-limited tokens to prevent open relay abuse), monitoring, capacity planning, and geo-distribution — TURN latency adds to round-trip time, so TURN servers should be co-located with or close to users. Running TURN in a single region is a correctness risk: a downed TURN server is a downed call for every relayed session. Managed TURN providers and CPaaS platforms (verify current market options against docs) trade operational burden for per-GB metered cost; the break-even depends on your traffic volume, team size, and SLA requirements. SFU deployment follows similar geo-distribution logic: an SFU in a distant region adds latency to every packet. Cascading SFUs (where regional SFU nodes forward a single stream between data centers rather than having every participant's media traverse the full internet) is the production pattern for global services. Recording is a topology-dependent decision: server-side recording by tapping the SFU/MCU media path is the operationally simplest approach but is foreclosed if you have deployed insertable-streams E2EE (the server only sees ciphertext). Client-side recording via `MediaRecorder` is E2EE-compatible but requires reliable client-side infrastructure and reassembly. Observability in production means building a stats pipeline: collect `getStats` snapshots periodically per session, ship them to a time-series store, alert on high packet loss or ICE failure rates, and build per-session call-[truncated]

**Handle:** Write an architecture-and-cost brief for a named scenario (e.g., "recorded 30-person webinars, US + EU") choosing topology, sizing TURN and SFU capacity with qualitative cost drivers, specifying a recording approach, and stating the build-vs-buy recommendation with its reasoning.
