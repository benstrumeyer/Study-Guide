Webrtc. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/high-level-lesson.md)
5. [What Webrtc Is](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/lessons/L01-what-webrtc-is.md)
6. [Signaling You Build It](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/lessons/L02-signaling-you-build-it.md)
7. [Offer Answer Sdp](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/lessons/L03-offer-answer-sdp.md)
8. [Ice Stun Turn Nat](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/lessons/L04-ice-stun-turn-nat.md)
9. [Peerconnection Lifecycle Tracks Data](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/lessons/L05-peerconnection-lifecycle-tracks-data.md)
10. [Security Dtls Srtp](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/lessons/L06-security-dtls-srtp.md)
11. [Mesh Sfu Mcu Topology](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/lessons/L07-mesh-sfu-mcu-topology.md)
12. [Codecs Simulcast Svc](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/lessons/L08-codecs-simulcast-svc.md)
13. [Bandwidth Estimation Resilience](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/lessons/L09-bandwidth-estimation-resilience.md)
14. [Production Operations Recording](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/lessons/L10-production-operations-recording.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/webrtc/dictionary.md)


Part 1. Index.

WebRTC, Peer to Peer Media & Data.
From "I got two browsers talking" to "I architect real time media and debug the connection path."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: what webrtc is
L02: signaling you build it
L03: offer answer sdp
L04: ice stun turn nat
L05: peerconnection lifecycle tracks data
L06: security dtls srtp
L07: mesh sfu mcu topology
L08: codecs simulcast svc
L09: bandwidth estimation resilience
L10: production operations recording


Part 2. Rubric.

WebRTC, Peer to Peer Media and Data: Self Assessment Rubric.

Rate yourself by what you can do on demand, not what you've heard of, skimmed, or once debugged with a colleague's help. Pick the highest rung where every bullet above it is unreservedly true. Honest self placement here is the point; inflating by two rungs just means you'll hit the wall two rungs later.


Part 3. Concepts.

WebRTC, Peer to Peer Media and Data.

WebRTC is the browser's built in stack for sending audio, video, and arbitrary data directly between peers at real time latency, without a plugin, without a native binary, and (in the pure P2P case) without a media server. It is a collection of standards, not a product: the W3C spec defines the JavaScript APIs, and the IETF defines the wire protocols underneath. Every major browser (Chrome, Firefox, Safari, Edge) ships a full implementation today. The ten rungs below trace the route from "I have a camera" to "I run a reliable global service", each rung depends on the ones beneath it, and each one surfaces the failure mode that the rung above it exists to fix.

Rung 1, Beginner What WebRTC Actually Is (and Isn't).

Concept cluster: The mental model

WebRTC gives you three core browser APIs: getUserMedia (capture camera/mic into a MediaStream), RTCPeerConnection (the connection object that owns codec negotiation, ICE, DTLS, and media transport), and RTCDataChannel (a bidirectional byte channel over the same peer connection). All three require a secure context, HTTPS in production, localhost in development, because the browser gates microphone and camera access on origin security. The phrase "peer to peer" is accurate and load bearing: once a connection is established, media bits travel between browsers without touching your server. That is both the headline feature and the source of every hard problem that follows, because the internet was not designed for two random hosts behind NAT firewalls to dial each other directly.

What WebRTC deliberately does not give you: any mechanism for two strangers to find each other and exchange the metadata needed to connect. That missing piece is called signaling, and you build it yourself. Without signaling there is no call; with only signaling there is still no media. Understanding that boundary, WebRTC owns the media path; you own the rendezvous path, is the single most important mental model on this ladder.

Handle: Capture the local camera and mic with getUserMedia and render the stream in a element on an HTTPS page, then write one paragraph correctly stating which parts of a real call WebRTC does and does not give you for free.

Rung 2, Novice Signaling: The Part You Have to Build.

Concept cluster: Rendezvous before media

Because WebRTC is protocol agnostic about signaling, you are free to use WebSockets (the dominant choice), HTTP long polling, a message queue, XMPP, or even copy paste. The signaling channel carries session metadata, offers, answers, and ICE candidates, not media frames. It must exist and be reachable before any peer connection attempt begins, which creates the classic bootstrapping tension: you need a server connection to set up the serverless connection. A minimal signaling server is just a relay: it accepts connections from named clients, places them into rooms, and forwards opaque JSON messages between them without inspecting content. Room and presence concepts (who is currently in a room, join/leave notifications) are part of signaling even though they feel like application logic. Keep the signaling server as thin as possible early on; its job is message relay, not business logic.

Handle: Build a minimal WebSocket signaling server that relays opaque JSON messages between two named clients in a room, and demonstrate two browser tabs exchanging arbitrary text through it, no media yet.

Rung 3, Novice Offer / Answer and the SDP Handshake.

Concept cluster: Negotiation before connection

Before media can flow, both peers must agree on codecs, media directions, transport parameters, and security fingerprints. This agreement is reached through a structured dance: one peer calls createOffer and passes the result to setLocalDescription, sends the SDP blob over signaling, the remote peer calls setRemoteDescription then createAnswer and mirrors the same sequence back. SDP (Session Description Protocol) is a plain text format that describes media capabilities, codec preferences, clock rates, RTP payload type mappings, DTLS fingerprints, and ICE credentials, but it is not something you author by hand; the browser generates it and you treat it as a mostly opaque artifact you inspect but rarely edit. The signaling state machine transitions through states (stable, ) as descriptions are applied, and handling both sides calling createOffer simultaneously, called "glare", requires the perfect negotiation pattern (one peer is designated "polite" and rolls back its local description if it receives a collision). In practice, modern apps follow perfect negotiation conventions to handle renegotiation cleanly when tracks are added or removed mid call.

Handle: Wire two RTCPeerConnection instances through your rung 2 signaling server to complete a full offer/answer exchange, log both SDP blobs, and annotate where the codecs and the connection state transitions appear.

Rung 4, Intermediate ICE, STUN, TURN, and Why NAT Is the Enemy.

Concept cluster: Connectivity under real network conditions

The central hard problem of P2P is NAT. Most devices do not have a public IP address; they live behind a router that rewrites source addresses on outbound traffic and has no static inbound mapping. Two NATted peers cannot simply dial each other's private IP. ICE (Interactive Connectivity Establishment) is the protocol that solves this by gathering every possible way a peer might be reachable, candidates, and testing all combinations to find the best working path. A host candidate is the device's local interface IP. A server reflexive candidate is the public IP:port observed by a STUN server (STUN's sole job: tell you what you look like from the internet). A relay candidate comes from a TURN server, which accepts your media on your behalf and forwards it to the remote peer when all direct paths fail, TURN is STUN plus a relay. The ICE agent gathers candidates, sends them over signaling as they arrive (trickle ICE, the standard optimization that avoids waiting for full gathering before the handshake starts), pairs them with remote candidates, runs STUN connectivity checks on all pairs simultaneously, and promotes the pair with the lowest priority that actually succeeds. Symmetric NAT, where the router assigns a different public port for each distinct outbound destination, breaks server reflexive candidates entirely because the port STUN observed is only valid for traffic from the STUN server. That is the case that forces relay; expect it on some fraction of real world mobile and corporate networks (the exact proportion varies by deployment; check current industry data for estimates).

Handle: Configure iceServers with a public STUN server, observe candidate gathering and the selected candidate pair in or via the stats API, and produce a decision tree mapping NAT scenarios to host vs. reflexive vs. relay outcomes.

Rung 5, Intermediate PeerConnection Lifecycle, Tracks, and Data Channels.

Concept cluster: Owning the connection object end to end

RTCPeerConnection is not a fire and forget object; it has layered state machines you must monitor and manage. The connection state (new, connecting, connected, disconnected, failed, closed) tracks the overall health of the ICE and DTLS layers; the ICE connection state and signaling state are separate machines that feed into it. Media is added as MediaStreamTrack objects via addTrack, which creates an RTCRtpSender/RTCRtpReceiver pair called a transceiver. The transceiver model gives you explicit control over direction (sendrecv, sendonly, recvonly, inactive) and makes mid call changes, like swapping the camera track for a screen share via replaceTrack, efficient: replaceTrack replaces the encoded source without renegotiation when the new track is compatible. Adding a new track of a different kind (e.g. adding screen video to an audio only call) triggers renegotiation via the onnegotiationneeded event. RTCDataChannel runs over SCTP over DTLS on the same connection: it is configurable as ordered/reliable (like TCP) for use cases where message ordering matters (file transfer, chat) or unordered/unreliable (like UDP) for low latency state updates where a dropped message is better than a stale one. Graceful teardown requires explicitly closing data channels, stopping tracks, and calling to release ICE and DTLS resources, leaking connections is a real operational hazard.

Handle: Ship a working two peer app that streams live video and opens a data channel carrying chat or cursor positions, handles a mid call replaceTrack (camera to screen share), and cleanly tears down on hangup with no leaked connections.

Rung 6, Advanced Security: DTLS SRTP and the Trust Model.

Concept cluster: Mandatory encryption and what it actually protects

WebRTC mandates encryption with no opt out: media travels as SRTP (Secure Real Time Transport Protocol), and the encryption keys are established by a DTLS handshake (Datagram Transport Layer Security, currently transitioning from DTLS 1.2 to DTLS 1.3 in the broader ecosystem, check current browser support for exact rollout status). The binding between signaling identity and media keys is the DTLS certificate fingerprint: each peer includes the SHA 256 hash of its DTLS certificate in the SDP offer/answer, and both sides verify the fingerprint matches the certificate presented during the DTLS handshake. This creates a trust chain from the signaling exchange to the encrypted media path, which means the security of the media path is only as strong as the integrity of the signaling channel. An attacker who can intercept and modify SDP in transit can substitute their own DTLS fingerprint, becoming a man in the middle for the media. Using WSS (WebSocket Secure) for signaling and validating TLS certificates on the signaling server is therefore not optional hygiene, it is what makes the WebRTC trust model hold. In plain P2P between two browsers, media is end to end encrypted between those two devices. The moment a server terminates the media path, as in an SFU or MCU, the server decrypts before forwarding, so "end to end" no longer applies in the cryptographic sense. Insertable Streams (exposed via RTCRtpScriptTransform) restore true end to end encryption through an SFU by letting the sender add an application layer encryption layer that the SFU cannot strip; as of 2025, this API has solid support in Chromium based browsers, is behind flags in Firefox, and is not yet in Safari, verify current support before shipping.

Handle: Trace the DTLS fingerprint from the SDP to the actual handshake in, then write a threat model paragraph explaining what an attacker who controls the signaling server can and cannot do, and how fingerprint verification defends the media path.

Rung 7, Advanced Mesh vs SFU vs MCU: Why P2P Doesn't Scale.

Concept cluster: Topology as architecture

In a mesh, every participant connects to every other participant: N peers require N no (N−1) peer connections and each sender uploads N−1 copies of their stream. Client uplink and CPU grow roughly with the square of participants; in practice mesh becomes painful above roughly 4, 5 participants and breaks down well before 10, though exact limits depend on device capability and network conditions. An SFU (Selective Forwarding Unit) solves the uplink problem: each participant uploads one stream to the SFU, and the SFU forwards streams selectively to each subscriber without decoding. The client's uplink stays constant regardless of participant count; downlink grows with the number of received streams, but the SFU can apply simulcast or SVC layer selection to reduce it. An MCU (Multipoint Conferencing Unit) goes further: the server decodes every incoming stream, composites them into a single mixed frame (audio or video), and each client receives one stream regardless of how many people are in the call, cheap on clients, very expensive on server CPU/GPU, and inflexible for custom layouts. The selection rule in 2025 is approximately: P2P/mesh for 2, 4 participants with zero server media cost as the priority; SFU for 5 to hundreds of participants, which is the default for any serious group calling product; MCU for specialized scenarios like telephony gateway interop, PSTN bridges, or clients so constrained they can only handle one incoming stream. Verify current participant count guidance against your target SFU vendor's documentation, as capabilities shift with server hardware and codec improvements.

Handle: Produce a topology decision matrix and back of envelope bandwidth math for 2, 5, and 50 participants under mesh vs. SFU vs. MCU, and defend in writing the participant count at which you would abandon mesh for an SFU.

Rung 8, Expert Codecs, Simulcast, and SVC.

Concept cluster: Delivering quality across heterogeneous devices and networks

WebRTC negotiates codecs through SDP: the offerer lists its preferences in priority order, and the answerer picks from the intersection. For audio, Opus is the universal baseline, wide codec, variable bitrate, excellent on lossy networks, mandatory in the WebRTC spec. For video, the landscape is: VP8 (widely supported, lower efficiency, reliable simulcast support), H.264 (the hardware accelerated interop baseline, particularly important for Safari which historically favored it), VP9 (better compression than VP8, SVC support, broadly available), and AV1 (best compression, increasingly available but compute intensive on encode, check current browser and device support before choosing it as a default). Codec preference order in SDP can be reordered with, but do not modify SDP strings by hand, it is fragile and the API is the correct surface. Simulcast solves the heterogeneous subscriber problem: the publisher creates multiple encodings in setParameters, typically a high, medium, and low layer, and the SFU selects the appropriate layer per subscriber based on their available downlink. The publisher encodes and transmits all layers; the SFU routes, not transcodes. SVC (Scalable Video Coding) achieves a similar result within a single encoded stream by embedding spatial and temporal layers that can be independently decoded; VP9 and AV1 support SVC and this is the mechanism behind many modern SFU per subscriber quality selections. Chrome gained SVC support starting around version 111; Firefox support is still limited as of 2025, verify current compatibility before relying on it. The rule for layer selection under network pressure: the SFU should track per subscriber available receive bandwidth (derived from RTCP feedback or TWCC reports) and forward the highest simulcast layer or SVC layer subset whose bitrate fits below that estimate with a safety margin.

Handle: Enable simulcast on a publisher via encodings (RTCRtpSender.setParameters), confirm the multiple layers in the stats, and write the rule by which an SFU should choose which layer to forward to a given subscriber under network pressure.

Rung 9, Expert Bandwidth Estimation and Resilience on Bad Networks.

Concept cluster: Staying alive when the network fights back

WebRTC's congestion controller in libwebrtc (the C++ engine inside Chrome, Edge, and most production SFUs and mobile SDKs) is GCC, Google Congestion Control. GCC combines two signals: a delay based estimator that measures the rate of change of one way packet delay (derived from Transport Wide Congestion Control, or TWCC, feedback, the receiver reports arrival timestamps for every packet and the sender reconstructs the delay trend) and a loss based estimator that scales down when sustained packet loss exceeds a threshold. The two signals are combined into a single available bandwidth estimate that drives the encoder target bitrate up or down. The repair toolkit layered on top: NACK (Negative ACKnowledgment) lets the receiver request retransmission of a specific lost RTP packet; RTX is the retransmission format on the sender side. PLI (Picture Loss Indication) and FIR (Full Intra Request) are feedback messages that ask the sender to emit a fresh keyframe when the receiver's decoder state is corrupted, triggered by significant loss. FEC (Forward Error Correction, standardized as FlexFEC per RFC 8854) adds redundancy packets proactively so that a burst loss can be repaired without a round trip retransmission delay. The jitter buffer absorbs arrival time variance before handing frames to the decoder, trading a small fixed delay for smooth playout. These mechanisms interact with simulcast layer switching: when GCC estimates available bandwidth is falling, the SFU drops to a lower simulcast layer and the client avoids a freeze by switching to the lower resolution stream rather than stalling. All of this is observable through, which surfaces per SSRC bitrate, packet loss, retransmission counts, keyframe counts, and jitter, the stats API is your primary observability surface for debugging call quality.

Handle: Use network throttling (browser devtools or a traffic shaper) to induce loss and delay, then capture and interpret the getStats timeline showing bitrate adaptation, retransmissions, and keyframe requests, and write up the cause and effect chain you observed.

Rung 10, Master Running WebRTC in Production.

Concept cluster: Operational reality at scale

Signaling infrastructure is cheap; TURN bandwidth is not. A meaningful fraction of real world sessions require relay, estimates in the industry range widely depending on the user population (mobile vs. desktop, enterprise vs. consumer, geography), but relay is common enough that TURN bandwidth, not signaling, is typically the dominant infrastructure cost in a WebRTC deployment. Self hosting TURN with coturn is viable and well documented, but requires careful attention to authentication (short lived credentials via the TURN REST API or HMAC based time limited tokens to prevent open relay abuse), monitoring, capacity planning, and geo distribution, TURN latency adds to round trip time, so TURN servers should be co located with or close to users. Running TURN in a single region is a correctness risk: a downed TURN server is a downed call for every relayed session. Managed TURN providers and CPaaS platforms (verify current market options against docs) trade operational burden for per GB metered cost; the break even depends on your traffic volume, team size, and SLA requirements. SFU deployment follows similar geo distribution logic: an SFU in a distant region adds latency to every packet. Cascading SFUs (where regional SFU nodes forward a single stream between data centers rather than having every participant's media traverse the full internet) is the production pattern for global services. Recording is a topology dependent decision: server side recording by tapping the SFU/MCU media path is the operationally simplest approach but is foreclosed if you have deployed insertable streams E2EE (the server only sees ciphertext). Client side recording via MediaRecorder is E2EE compatible but requires reliable client side infrastructure and reassembly. Observability in production means building a stats pipeline: collect getStats snapshots periodically per session, ship them to a time series store, alert on high packet loss or ICE failure rates, and build per session call truncated

Handle: Write an architecture and cost brief for a named scenario (e.g., "recorded 30 person webinars, US + EU") choosing topology, sizing TURN and SFU capacity with qualitative cost drivers, specifying a recording approach, and stating the build vs buy recommendation with its reasoning.


Part 4. High Level Lesson.

WebRTC, Peer to Peer Media and Data: The Complete Lesson.

WebRTC is the browser's built in stack for sending audio, video, and arbitrary data directly between peers at real time latency, no plugin, no native binary, and (in the pure peer to peer case) no media server in between. It isn't a single product; it's a collection of standards. The W3C defines the JavaScript APIs (getUserMedia, RTCPeerConnection, RTCDataChannel); the IETF defines the wire protocols underneath (SDP, ICE, DTLS SRTP, SCTP). Every major browser ships a full implementation today.

By the end of level 10 you will be able to: explain exactly what WebRTC gives you for free versus what you must build; stand up a signaling server and drive a full offer/answer handshake; reason about NAT traversal well enough to debug why a call won't connect; own the full lifecycle of a peer connection including tracks, data channels, and teardown; explain the security trust model and its actual boundaries; choose the right multi party topology and defend the choice with numbers; configure simulcast/SVC for heterogeneous networks; read bandwidth estimation stats to diagnose a bad call; and write a real architecture and cost brief for running WebRTC in production.

The ten levels build strictly on each other. Each rung surfaces the failure mode that the next rung exists to fix: level 1 gives you media capture, which is useless without level 2's rendezvous; level 2's rendezvous is useless without level 3's negotiation; level 3's negotiation produces a session neither side can reach without level 4's NAT traversal; and so on up to level 10, where all nine prior concerns collide into one operational system.

How to use this lesson.

Read top to bottom once, the way you'd read a course. Then use it as a reference during voice Q&A, ask "explain the glare problem again" or "why does TURN cost so much" and the answer is self contained in this document; you won't need to look anything up elsewhere. The Glossary at the end is for quick lookups mid conversation.

The 10 Level Map.

Level 1, Beginner What WebRTC Actually Is (and Isn't).

Capability: Explain the mental model without handwaving, WebRTC is a browser native stack for real time P2P audio/video/data, not a product or a drop in "add video" SDK. Know the three core APIs, know the secure context requirement, and articulate the central gap WebRTC leaves for you to fill.

Concept cluster: The mental model.

Teaching.

Think of WebRTC as the telephone, not the phone book. It gives you a device that can capture your voice, transmit it, encrypt it, and play it back on the other end, a genuinely impressive stack of codec pipelines, encrypted transport, jitter buffers, congestion control, and hardware accelerated media, all shipped in the browser with zero plugins. What it does not give you is any way for two strangers to find each other. It cannot tell peer A where peer B is, and it specifies no protocol for exchanging that information. That missing piece, called signaling, is application code you write yourself, using whatever transport you like (WebSocket is dominant, but HTTP polling, message queues, XMPP, even copy paste all work, because the browser never touches it).

This is the single most important boundary in the whole subject: WebRTC owns the media path; you own the rendezvous path. Nearly every beginner confusion, "why can't I just connect two tabs?", traces back to not having drawn this line clearly.

The three browser APIs that compose into the system, prompts for camera/mic permission and resolves to a containing MediaStreamTrack objects (typically one and one ). Constraints (resolution, facing mode, noise suppression) are advisory by default; use the exact keyword to make them mandatory (the promise then rejects if hardware can't comply). This API lives in the separate Media Capture and Streams spec and works entirely standalone, no peer connection required.
RTCPeerConnection, the heart of WebRTC. Manages SDP offer/answer negotiation, ICE candidate gathering and NAT traversal, the mandatory DTLS SRTP encryption layer, and codec encode/decode pipelines. You add local tracks with addTrack; remote tracks arrive via the track event. Its lifecycle is exposed through state properties (connectionState, iceConnectionState, iceGatheringState), covered in depth at level 5.
RTCDataChannel, a bidirectional channel for arbitrary text/binary data over the same peer connection, with no media involved. Configurable at creation as reliable/ordered (TCP like) or unreliable/unordered (UDP like). You can have very many data channels per connection (practical limits vary by browser).

Why a secure context is mandatory: navigator.mediaDevices is only defined in a secure context, HTTPS, or localhost/ for local dev (some browsers also permit, inconsistently, don't rely on it). On plain HTTP, navigator.mediaDevices is undefined, full stop, no graceful degradation. This is deliberate: it prevents silent eavesdropping by malicious iframes or MITM HTTP injection. Every downstream WebRTC API inherits this requirement.

The permission model: the first getUserMedia call on an origin triggers a browser permission prompt. Denial rejects with NotAllowedError; missing hardware rejects with NotFoundError; hardware already in use rejects with NotReadableError. Once you have a stream, mutes in software (hardware and light stay on); releases the hardware permanently and cannot be undone, you must call getUserMedia again to resume. lets you swap the source track on a live connection (e.g., camera becomes screen share), detailed at level 5.

The clean summary table of what's provided vs. what's on you: WebRTC gives media capture, codec negotiation (SDP), NAT traversal (ICE), encryption (DTLS SRTP), P2P data transfer, jitter buffers, and congestion control. It does not give you a way for peer A to find peer B, a signaling protocol or server, a STUN server URL, a TURN server, user identity/authentication, session/room management, or recording infrastructure. Every item in that second list is application code or infrastructure you own, none of it is optional, and getting your own camera on screen is roughly 5% of building a real call. The remaining 95% is coordination.

Prove it: Capture the local camera and mic with getUserMedia, render the stream in a element on an HTTPS (or localhost) page, then write one paragraph correctly stating which parts of a real call WebRTC does and does not give you for free.

Level 2, Novice Signaling: The Part You Have to Build.

Capability: Understand that WebRTC deliberately does not specify signaling; you must build (or closely understand) a channel that carries offers, answers, and ICE candidates before any media flows. Understand room/presence concepts as part of signaling.

Concept cluster: Rendezvous before media.

Teaching.

Picture two strangers meeting for lunch through a mutual friend who passes a note, "meet at the corner café at noon", then steps away from the table entirely once the meeting starts. Signaling is that mutual friend. Before two browsers can exchange audio, video, or data they must agree on codecs, network addresses, and encryption keys. Neither side knows any of this about the other, and the browser can generate the necessary messages but has no built in way to deliver them. That delivery channel, the signaling channel, is ordinary application code you write.

The W3C spec is silent on signaling on purpose: forcing one wire format would break integration with existing systems (SIP PBXes, XMPP, proprietary platforms). So the spec standardizes the browser side machinery and leaves transport entirely up to you. This is a gift disguised as homework, more code upfront, but full control over your wire format, authentication, and metadata.

What signaling carries, precisely three categories: (1) SDP offers and answers, text blobs describing codecs, directions, and DTLS fingerprints, generated by createOffer/createAnswer and installed via setLocalDescription/setRemoteDescription; (2) ICE candidates, network addresses discovered incrementally and relayed via trickle ICE as they arrive, continuing to trickle in even after the offer/answer exchange completes; (3) application control messages, room presence, join/leave events, entirely application defined, no standard format.

What signaling does NOT carry: no audio samples, no video frames, no data channel payloads. None of that touches your server in a pure P2P setup. This is why a modest signaling server can handle thousands of concurrent calls on trivial bandwidth, it moves kilobytes of setup messages, not megabytes per second of media.

The chicken and egg resolution: you need an existing channel to establish a new one. The resolution is that the signaling channel is just an ordinary, pre existing server connection (e.g., a WebSocket opened on page load), it requires no WebRTC machinery itself. The peer connection is the result of messages flowing over that ordinary channel.

The signaling state machine (RTCPeerConnection.signalingState): stable (no negotiation in progress, the starting and healthy ending state), (this peer called setLocalDescription with an offer, awaiting a response), (this peer received and installed an offer, must now answer), closed. Illegal transitions throw, e.g., calling createOffer while not stable. This state machine is the key to avoiding "glare" (both sides sending offers simultaneously), formally resolved by perfect negotiation at level 3.

Transport tradeoffs: WebSocket is the default choice, low latency, full duplex, well supported (Node's ws library is the standard minimal implementation). HTTP long polling and Server Sent Events work through more restrictive proxies at higher server load. Message queues (Redis pub/sub) suit horizontally scaled servers. Out of band exchange (email, QR codes, manual copy paste) works too, proving the spec's transport agnosticism, though it's human speed. For nearly everything you'll build, WebSocket is right.

A minimal signaling server is just a dumb relay: it groups named clients into rooms and forwards opaque JSON between them without inspecting content. Its job is message relay, not business logic, keep it thin.

Prove it: Build a minimal WebSocket signaling server that relays opaque JSON messages between two named clients in a room, and demonstrate two browser tabs exchanging arbitrary text through it, no media yet.

Level 3, Novice Offer/Answer and the SDP Handshake.

Capability: Walk the negotiation dance from memory: createOffer becomes setLocalDescription becomes signal becomes setRemoteDescription becomes createAnswer becomes setLocalDescription becomes signal back becomes setRemoteDescription. Know what SDP is and isn't. Know the signaling state machine and the perfect negotiation glare fix.

Concept cluster: Negotiation before connection.

Teaching.

Before media can flow, two peers exchange capability manifests. SDP (Session Description Protocol, RFC 8866/RFC 4566) is the plain text, line oriented format that describes a session: codecs, clock rates, payload type mappings, directions, transport parameters, DTLS fingerprints, and ICE credentials. It is generated by the browser, not hand authored, you treat it as a mostly opaque artifact you inspect but rarely edit ("SDP munging" is a real technique used by media servers, but it is fragile, browser specific, and breaks across versions; reserve it for well tested advanced cases).

The six step API sequence that runs the whole negotiation: (1) offerer calls createOffer, serializing attached tracks and capabilities into an SDP string; (2) offerer calls, which stores it and kicks off ICE gathering; (3) offer is sent via signaling; answerer calls; (4) answerer calls createAnswer, producing a strict subset of the offer's capabilities intersected with its own; (5) answerer calls; (6) answer travels back; offerer calls. Both peers now sit in with a consistent shared view of the session, codecs and transport parameters agreed. Modern browsers support calling setLocalDescription with no arguments: the browser inspects current signalingState and auto generates the correct offer, answer, or rollback. Use this modern form; it eliminates a whole class of "wrong type" errors.

What SDP structurally contains: session level lines (, with meaning unbounded); one (media) section per media type, each listing payload type numbers; and attribute lines  inside each section carrying the substance, maps a payload type to a codec name (e.g. ), carries codec specific parameters, / are ICE credentials (fresh on every renegotiation), is the DTLS certificate hash (load bearing for security, level 6), /sendonly/recvonly/inactive sets directionality, and tags a media section for BUNDLE multiplexing (RFC 8843, all media/data sharing one transport instead of one DTLS handshake per track). The answer's codec list must be a subset of the offer's, in matching mid order, that intersection property is what makes negotiation converge.

negotiationneeded: fires whenever local state changes in a way that needs a fresh offer/answer, adding a track after initial setup, creating a data channel. It does not fire during the very first setup (you call createOffer manually then). The standard handler pattern calls setLocalDescription with no arguments and sends the result over signaling.

Glare and perfect negotiation. Glare is the collision where both peers send offers at roughly the same instant, leaving both in when a remote offer arrives, without a rule for who yields, this deadlocks or breaks the connection. Perfect negotiation resolves it by assigning roles: the polite peer rolls back its own pending offer (via the no argument setLocalDescription implicit rollback form) and accepts the incoming one; the impolite peer ignores an incoming offer if it already has one pending. Roles must be asymmetric, both polite or both impolite re creates deadlock. A common assignment: whoever initiated the room/connection is impolite; the joiner is polite. The pattern's core logic:

Because both peers can run identical code (only the polite boolean differs), this pattern is the standard modern approach for any app that renegotiates mid call, screen share toggles, adding tracks, etc.

Prove it: Wire two RTCPeerConnection instances through your level 2 signaling server to complete a full offer/answer exchange, log both SDP blobs, and annotate where the codecs and connection state transitions appear.

Level 4, Intermediate ICE, STUN, TURN, and Why NAT Is the Enemy.

Capability: Explain the connectivity problem precisely: most peers sit behind NAT and cannot be dialed directly. Know the three candidate types, STUN vs. TURN's respective jobs, trickle ICE, and why symmetric NAT forces relay.

Concept cluster: Connectivity under real network conditions.

Teaching.

Picture mailing a letter to someone's internal office address, "desk 42, third floor", which means nothing to the postal system outside the building. Most devices have a private IP  invisible from the open internet; a NAT router rewrites addresses on the way out and maintains a mapping table built from outbound traffic only. An unexpected inbound packet, like a remote peer trying to punch through, has no matching entry and gets silently dropped. ICE (Interactive Connectivity Establishment, RFC 8445) is the protocol that solves this: it does not route packets, it discovers every possible address a peer might be reachable at (a candidate), ships that list to the other side, and methodically tests every pairing until one works.

NAT types matter enormously. Full cone and (address/port )restricted cone NATs reuse the same external port for all outbound traffic from a given internal source, so hole punching generally succeeds. Symmetric NAT assigns a unique external port per destination, so the port a STUN server observes is only valid for traffic from that STUN server, not from your actual peer. Hole punching fails categorically; you need a relay. Carrier grade NATs used by mobile networks and many ISPs are almost always symmetric, which is why roughly 15, 20% of real world WebRTC sessions end up relayed even in 2026 (verify against your own population, mobile heavy or enterprise heavy audiences swing this higher).

The three (really four) candidate types, gathered in this priority order roughly: host (the device's actual local interface address, works on the same LAN, always gathered first); server reflexive (srflx) (your public IP:port as observed by a STUN server, via a simple Binding Request/Response, works when at least one side is behind a cone NAT); relay (an address allocated on a TURN server that forwards all traffic on your behalf, works essentially always, at the cost of latency and the TURN operator's bandwidth bill); and peer reflexive (prflx), discovered dynamically mid connectivity check when an unanticipated source address shows up (you don't configure this, it just appears in ).

STUN (RFC 5389/8489) does exactly one thing: echo back the source address of an incoming request, telling a client its own public IP:port. It does not establish a connection and cannot help behind symmetric NAT, a common misconception. TURN (RFC 5766/8656) extends this with allocation: it opens a socket on your behalf, hands back that address as a relay candidate, and forwards every packet between you and the peer. TURN requires authentication (an open relay would be an abuse magnet); production credentials are short TTL, HMAC based, generated server side per session, never hardcoded in client JS. TURN can run over TCP or even TLS on port 443 as a "nuclear fallback" indistinguishable from HTTPS traffic, for firewalls that block UDP outright.

ICE's four phases: (1) Gathering, host candidates emitted immediately, then STUN Binding Requests fired at each configured STUN server for srflx candidates, then TURN allocation for relay candidates; iceGatheringState transitions. (2) Exchange via signaling, each candidate fires the icecandidate event as it's found; with trickle ICE (RFC 8838) you relay each one immediately rather than waiting for full gathering, dramatically cutting setup latency. (3) Connectivity checks, ICE builds a checklist (the Cartesian product of local no remote candidates, a "candidate pair" per combination), fires STUN Binding Requests across all pairs, and the first pair to succeed becomes the selected candidate pair; priority roughly favors host srflx relay. (4) Consent freshening, even after connecting, ICE periodically re checks the path is alive; silent failures (laptop moves networks) trigger failed and can be recovered via.

A crucial operational detail: addIceCandidate throws if called before setRemoteDescription has been set, because the browser needs the ICE credentials from the SDP to validate the candidate. The standard fix is a candidate queue, buffer incoming candidates, flush after setRemoteDescription resolves. This is one of the most common sources of "works sometimes" bugs.

Prove it: Configure iceServers with a public STUN server, observe candidate gathering and the selected candidate pair via getStats or, and produce a decision tree mapping NAT scenarios (your NAT type no peer's NAT type) to host/reflexive/relay outcomes.

Level 5, Intermediate PeerConnection Lifecycle, Tracks, and Data Channels.

Capability: Own RTCPeerConnection over its full lifetime, interpret its overlapping state machines, add/replace/remove tracks correctly, choose the right data channel reliability mode, and tear down cleanly with no leaked resources.

Concept cluster: Owning the connection object end to end.

Teaching.

RTCPeerConnection is not fire and forget; it's a switchboard running three independent state machines simultaneously, each firing its own events. signalingState tracks the offer/answer exchange (stable, closed, etc., see level 3). iceConnectionState tracks ICE specifically: happy path; failure branches to disconnected (often transient, may self heal) or failed (permanent without an ICE restart). connectionState is the aggregate rollup of ICE + DTLS + SCTP health, and closed is terminal, you cannot reuse a closed connection, only construct a new one. The operational rule that separates working apps from flaky ones: watch connectionState for user facing status; watch iceConnectionState only for diagnostics, the ICE layer can transiently blip to disconnected and recover without the call actually failing, and surfacing that to users as "call dropped" is a common, avoidable UX bug.

Tracks and transceivers. Every track you add via addTrack gets paired into an RTCRtpTransceiver, a wrapper owning one RTCRtpSender (outbound) and one RTCRtpReceiver (inbound), exposing a direction (sendrecv, sendonly, recvonly, inactive). addTrack triggers negotiationneeded because the remote side must learn about the new m line. The important exception is replaceTrack, called directly on a sender: swapping a camera track for a screen share track through the same sender usually requires no renegotiation, because both are video and the already negotiated codec/resolution envelope still applies, though the spec allows browsers latitude to renegotiate anyway if parameters fall outside that envelope, so test cross browser. Receiving remote tracks happens via the track event, whose event.streams array gives you the MediaStream to attach to a element.

RTCDataChannel runs over SCTP, tunneled inside the same DTLS association as media, not RTP at all. SCTP is message boundary oriented (one send = one delivery unit, unlike TCP's byte stream). Reliability is configured at creation and is permanent for the channel's life: default behaves like TCP (good for chat, file transfer); is fire and forget (good for cursor positions or fast changing game state, where a late update is worse than a dropped one); discards after N ms. maxRetransmits and maxPacketLifeTime are mutually exclusive, passing both throws. Watch message size: keep individual sends comfortably under roughly 16 KB, since SCTP fragmentation behavior differs across browsers and oversized messages have historically closed channels silently in Chromium; chunk large payloads (like file transfers) at the application layer.

Graceful teardown matters because leaked connections cause real damage: the ICE agent keeps sending keepalives, camera/mic hardware and its indicator light stay live, and the remote peer may never learn the call ended (there's no TCP FIN equivalent in ICE, its remote side iceConnectionState degrades only after keepalives silently stop arriving). Correct sequence: stop all local tracks (, releases hardware immediately), close data channels, call, then null your reference. Send an explicit "hangup" message over signaling first if you want the remote to know immediately rather than waiting for consent freshening timeouts to notice.

Prove it: Ship a working two peer app that streams live video, opens a data channel carrying chat or cursor positions, handles a mid call replaceTrack (camera to screen share), and cleanly tears down on hangup with no leaked connections.

Level 6, Advanced Security: DTLS SRTP and the Trust Model.

Capability: Understand that WebRTC encryption is mandatory with no opt out, and precisely where that guarantee's boundary sits: the signaling channel's integrity, not the DTLS handshake itself.

Concept cluster: Mandatory encryption and what it actually protects.

Teaching.

Picture a secure courier: the package is genuinely encrypted in transit, unbreakable on the road, but if an imposter runs the front desk where you hand off the package, they can open it, reseal it, and send it on. The delivery is perfectly honest; you were compromised at the desk. That is WebRTC's exact trust model.

The mandatory stack: every byte of media travels as SRTP (Secure RTP, RFC 3711), confidentiality plus authentication plus replay protection; plain RTP is never permitted. Keys for SRTP are established by a DTLS (Datagram TLS) handshake, TLS adapted for unreliable UDP delivery, adding its own retransmission/sequencing. The combination is DTLS SRTP (RFC 5764): DTLS's sole job is exchanging keying material; media itself flows over SRTP, not DTLS. Data channels, by contrast, run SCTP directly inside DTLS, no SRTP layer for them at all. As of the mid 2020s browsers have migrated to DTLS 1.3 (RFC 9147), cutting the handshake to one round trip and mandating ephemeral key exchange for Perfect Forward Secrecy; deprecated DTLS 1.0/1.1 are rejected outright by modern browsers.

WebRTC endpoints use self signed certificates, there is no CA chain. Trust is instead anchored entirely on the fingerprint: every RTCPeerConnection generates a certificate on creation, and the SHA 256 hash of that certificate is embedded in SDP as. When the DTLS handshake completes, each peer computes the SHA 256 of the certificate actually presented on the wire and compares it against the fingerprint it received via SDP earlier. Match becomes trust established; mismatch becomes the connection aborts. This is the entire identity mechanism, no CA, no other anchor.

This means the signaling channel is the trust anchor, full stop. An attacker who controls signaling can intercept Alice's offer, strip her fingerprint, substitute their own, forward the doctored SDP to Bob, who then completes a "successful" DTLS handshake with the attacker, believing it's Alice. Do the same in the other direction and the attacker sits in the middle, decrypting and re encrypting both streams, while both DTLS handshakes report success on both ends. Neither peer detects anything wrong; the encryption worked, the trust establishment was poisoned. The fix is simple and non negotiable: always run signaling over WSS/HTTPS. TLS on signaling means an attacker cannot tamper with the SDP in transit, so fingerprint substitution isn't possible. localhost is a genuine exception, there's no network path to attack there, but the moment signaling has a real hostname, even on a LAN, the threat model is live.

"End to end encrypted" has a precise scope. Plain P2P WebRTC genuinely is end to end, only the two browsers ever see plaintext. The instant a media server (SFU, MCU, recording bot) sits in the path, it must terminate DTLS to do its job, so it sees plaintext frames even though DTLS SRTP is intact on both legs. This is not a flaw, it's required for routing, mixing, or recording server side, but it means "we use WebRTC, so we're encrypted" is not sufficient compliance language whenever the server operator must also sit outside your trust boundary (healthcare, legal, financial contexts).

True E2EE through an SFU requires an additional application layer encryption pass the server cannot strip. The browser API is RTCRtpScriptTransform (the stabilized successor to the experimental Insertable Streams API), which exposes encoded frames, after codec compression, before SRTP, as a transform stream you can hook. SFrame (RFC 9143) is the purpose built protocol for this: it adds a small header and encrypts the frame payload with AES 256 GCM using a key shared only among participants, never the server; the SFU still forwards the (now doubly wrapped) frame and can still do congestion control and simulcast layer selection from unencrypted RTP metadata, it just can't read content. Key distribution for SFrame is a separate hard problem, typically solved with an MLS (Messaging Layer Security, RFC 9420) group key protocol. As of the mid 2020s, RTCRtpScriptTransform support is strongest in Chrome/Edge, stabilizing in Firefox, and lagging in Safari, verify current compatibility before committing an architecture to it, and note that adopting this path forecloses server side recording (the server only ever sees ciphertext).

There's also an optional RFC 8827 Identity Provider (IdP) mechanism that can cryptographically bind a real user identity (e.g. an email) to a DTLS fingerprint, going beyond "the channel wasn't tampered with" to "this fingerprint provably belongs to alice@example.com." It's rarely used in practice; most production systems rely on application level auth plus a trusted signaling server instead.

Prove it: Trace the DTLS fingerprint from the SDP to the actual handshake in, then write a threat model paragraph explaining what an attacker who controls the signaling server can and cannot do, and how fingerprint verification defends the media path.

Level 7, Advanced Mesh vs SFU vs MCU: Why P2P Doesn't Scale.

Capability: Draw the topology tradeoff table from memory and apply it to a real decision, with actual bandwidth math, not intuition.

Concept cluster: Topology as architecture.

Teaching.

Picture a dinner party: two people converse easily, five people means everyone projecting to four others simultaneously while listening to four more, and by ten people the table is pandemonium, not because anyone's individual voice failed, but because the total simultaneous load per person scales with the group. That's mesh topology. An SFU is a conference moderator with a PA system: everyone speaks into one microphone, the moderator routes audio to whoever needs it, and your own throat only has to project once regardless of room size. An MCU is a TV studio director who takes every camera feed, cuts them into one composite, and hands every viewer a single channel, cheap for viewers, expensive for the studio doing the mixing.

Mesh: the combinatorial trap. In a full mesh of N participants, total connections in the room = N no (N−1)/2 (for N=5: 10 connections; N=50: 1,225). Each peer holds N−1 RTCPeerConnections and, for stream cost B, pays uplink = B no (N−1) and downlink = B no (N−1), the uplink figure is the killer, since most consumer connections are asymmetric (upload is 5, 10 no smaller than download). At N=8 and B=800 kbps, uplink per peer alone is 5.6 Mbps, already near or over what many home connections comfortably sustain. CPU is the other constraint: encoding to N−1 simultaneous connections, each maintaining its own RTCP feedback loop, loss recovery state, and congestion controller, degrades browsers past roughly 4, 6 active peer connections on typical laptops (this is a rough rule of thumb, not a hard constant, it depends on device, codec, and resolution; benchmark your own target tier). Signaling and connection setup load also scale quadratically: the Nth joiner triggers N−1 new DTLS handshakes.

SFU: upload once, forward many. A Selective Forwarding Unit receives exactly one inbound stream per participant and forwards RTP packets to subscribers without decoding, it operates below the codec layer, reading headers and copying payloads, which is fundamentally cheaper than transcoding. Per participant uplink becomes constant: B regardless of N. Downlink still scales as B no (N−1) in the naive worst case, but simulcast and SVC (level 8) bring this down dramatically in practice. Server bandwidth is the SFU's real cost center, inbound scales as B no N, outbound (worst case, no adaptive forwarding) as B no N no (N−1), which for 50 participants at 1 Mbps each is a genuinely large number ( 2.45 Gbps naive) before any optimization. Server CPU, by contrast, is comparatively cheap: because there's no transcoding, a single core can forward hundreds of streams, the SFU is I/O bound, not compute bound, which is why horizontal scaling is straightforward. Layout control stays entirely client side since each subscriber gets independent tracks, full flexibility, at the cost of the client having to decode and render up to N−1 streams itself.

MCU: composite on the server. An MCU decodes every stream, mixes audio, composites video into one frame, and re encodes it per subscriber, each client gets exactly one stream regardless of room size, indistinguishable bandwidth wise from a 1:1 call. This is the right tradeoff for thin/constrained clients: old hardware, cellular only mobile, telephony/PSTN gateways, or set top boxes that can only decode a single stream. The cost is entirely on the server: decode N streams, run a real time compositor, re encode, CPU expensive, and layout changes require re encoding. Critically, because the MCU must decode to mix, it structurally cannot support end to end encryption, it is a decrypt and re encrypt hop by definition, no amount of engineering routes around this. If E2EE is a genuine requirement, MCU is off the table from the start.

The 2025 era selection rule, approximately: P2P/mesh for 2, 4 participants where zero server cost is the priority; SFU for 5 to hundreds of participants, the default for any serious group calling product; MCU for specialized cases, telephony gateways, broadcast/interactive TV composites, or genuinely constrained legacy endpoints. Verify current guidance against your target vendor's docs, since these thresholds shift with hardware and codec improvements.

Disqualifying constraint checklist, run in order when making the call: E2EE required becomes MCU eliminated. Zero server budget becomes mesh only, accept the participant cap. Thin clients/telephony becomes MCU's constant download advantage may justify its cost. Flexible per user layout required becomes SFU beats MCU's server fixed composite. Server side recording required becomes SFU or MCU (mesh recording requires one peer to record and upload, which is fragile).

Prove it: Produce a topology decision matrix and back of envelope bandwidth math for 2, 5, and 50 participants under mesh vs. SFU vs. MCU, and defend in writing the participant count at which you'd abandon mesh for an SFU.

Level 8, Expert Codecs, Simulcast, and SVC.

Capability: Know the codec landscape, reorder codec preferences correctly, configure simulcast on a publisher, understand SVC as the alternative lever, and write the rule an SFU uses to pick which layer to forward per subscriber.

Concept cluster: Delivering quality across heterogeneous devices and networks.

Teaching.

Picture a TV broadcast truck capturing one HD feed, which the headend then splits into 1080p for fiber subscribers, 720p for satellite, and 360p for mobile, the truck records once; distribution takes it from there. WebRTC simulcast is exactly that, applied to a browser tab: without it, an SFU has to relay one stream to everyone, forcing an impossible choice between insulting your best connected subscribers or destroying your worst connected ones. With simulcast, the publisher encodes the same camera feed at several resolutions/bitrates simultaneously and sends all of them as independent RTP streams; the SFU picks, per subscriber, whichever layer fits that subscriber's current bandwidth, two viewers of the same speaker can be on completely different quality tiers without either knowing.

Audio is basically solved: Opus. It's the mandated codec (RFC 7587), nothing to negotiate. It internally switches per frame between SILK (speech optimized) and CELT (music/low latency), dynamically spans roughly 6, 510 kbps, supports DTX (suppressing packets during silence, roughly halving bandwidth in typical conversational calls where not everyone talks at once) and in band FEC (embedding a low bitrate copy of the previous frame so a single lost packet can be reconstructed). The only audio "decisions" left are parameter tuning, bitrate ceiling, DTX, FEC, not codec choice.

Video is where the real tradeoffs live. VP8 is the guaranteed interoperability floor, every conformant browser supports it, but its compression is the weakest of the group; treat it as fallback, not preference. H.264 Constrained Baseline is mandated alongside VP8 and remains the practical cross platform baseline, especially wherever a native iOS/macOS endpoint is in the mix, hardware encode is nearly universal on mobile silicon, making it cheap on battery, though it has no usable SVC mode in the WebRTC ecosystem (simulcast or nothing). VP9 delivers roughly 30, 40% better compression than VP8 at equal quality and, critically for SFU architecture, has mature, well specified SVC support; it's the practical default for a modern browser only deployment. AV1 offers the best compression of the four, was designed with SVC as a first class feature across all three dimensions (spatial/temporal/quality), but real time software encode is compute heavy and Safari's encoding support (as opposed to decoding on newer hardware) still lags, verify current tables before treating it as a safe primary choice; offer it as a negotiated preference that degrades gracefully, not a hard requirement.

Codec negotiation happens in SDP, with the offerer listing payload types in preference order and the answerer intersecting. You reorder or prune this list with, called on the transceiver before createOffer/createAnswer, it can reorder or remove codecs the browser supports, never add ones it doesn't:

Simulcast is configured at transceiver creation time, via sendEncodings inside addTransceiver, never via plain addTrack, which doesn't accept it. Each layer entry needs a unique rid (Restriction Identifier) and typically a maxBitrate plus a scaleResolutionDownBy factor:

This produces three independent SSRC streams over the same DTLS SRTP connection, tagged in SDP with lines and. The SFU receives all three and forwards only the appropriate one per subscriber, it never mixes or transcodes them. The layer structure (how many rid entries) is frozen at negotiation time; can adjust bitrate or toggle a layer active/inactive live, but adding or removing layers requires renegotiation. Always call getParameters fresh immediately before setParameters, the parameters object carries an expiring transaction ID, and reusing a stale copy throws. Verify simulcast is actually working by checking getStats for multiple entries with distinct rid values; a qualityLimitationReason of or on any of them tells you why that layer is throttled.

SVC (Scalable Video Coding) achieves a similar outcome differently: instead of three independent streams, the encoder embeds spatial/temporal quality layers inside one stream via a dependency structure, a base layer is independently decodable, enhancement layers reference it and add fidelity. The SFU reads a dependency descriptor header extension and can drop enhancement packets to reduce effective bitrate without asking the encoder for anything new. Configured via a scalabilityMode string like (3 spatial layers, 3 temporal layers) or (temporal only). Tradeoff versus simulcast: SVC uses less publisher uplink and CPU (one encode pass, not three) and can switch temporal layers without a fresh keyframe, but needs codec support the SFU must understand, VP9 has solid SVC support, AV1's is less battle tested in SFUs, and Safari as of the mid 2020s supports only temporal only SVC modes, so anything depending on spatial SVC needs a simulcast fallback for Safari subscribers.

The SFU's layer selection rule, concretely: for each subscriber, read their estimated downlink bandwidth (from REMB or TWCC feedback, level 9 covers these mechanisms), and, working from highest quality down, pick the first layer whose actual current bitrate, multiplied by a headroom factor (commonly 1.2, to avoid oscillation right at the boundary), still fits under that estimate; if none qualify, fall back to the lowest layer rather than starving the subscriber entirely. Switching up a layer typically needs a fresh keyframe (the SFU requests one via PLI), while switching down can happen immediately since the subscriber just discards the old stream; production SFUs add hysteresis, requiring the bandwidth estimate to hold above threshold for a couple of stable seconds before switching up, specifically to prevent visually jarring alternation between resolutions.

Prove it: Enable simulcast on a publisher via addTransceiver/setParameters, confirm the multiple layers in getStats, and write the rule by which an SFU should choose which layer to forward to a given subscriber under network pressure.

Level 9, Expert Bandwidth Estimation and Resilience on Bad Networks.

Capability: Explain how WebRTC keeps a call alive as the network degrades, the congestion control signals, the repair toolkit, and how to read getStats to diagnose what's actually happening.

Concept cluster: Staying alive when the network fights back.

Teaching.

Picture filling a bathtub through a garden hose someone keeps invisibly pinching: you can't see the kink, only that the tub fills more slowly, and you must infer the pinch, adjust your pour rate, and mop up whatever spills. WebRTC's congestion control is exactly that loop, the receiver feels congestion first (packets late or missing), but only the sender can turn the encoder down, and closing that feedback loop fast enough to matter is the whole engineering problem.

Google Congestion Control (GCC) is the default estimator built into libwebrtc (Chrome, Edge, and most production SFUs/mobile SDKs), fusing two signals into one target bitrate. The delay based estimator (the main channel) tracks the gap between how far apart packets were sent versus how far apart they arrived, a widening gap means a queue is building somewhere in the network. This inter arrival gradient feeds a Kalman filter classifying the link as underloaded/normal/overloaded; the estimate backs off sharply on overload and creeps up slowly when calm (a deliberate asymmetry, the AIMD, Additive Increase Multiplicative Decrease, shape). The mechanism carrying arrival timestamps back to the sender is TWCC (Transport Wide Congestion Control): the receiver timestamps every packet across every SSRC with a shared sequence number and reports back roughly every 50 ms, giving a global rather than per stream view of queue buildup, the reason modern congestion control outperforms the older REMB (Receiver Estimated Maximum Bitrate) approach, which is still seen in older SFUs as a fallback but loses out to TWCC when both are negotiated. The loss based estimator is the backstop: above roughly 10% loss it forces bitrate down hard regardless of the delay signal; below roughly 2% it allows creep up; in between it holds steady (these thresholds are implementation details that shift across libwebrtc releases, treat as rough guidance).

The repair toolkit, four distinct mechanisms for four distinct failure modes. NACK + RTX: the receiver detects a sequence number gap and sends a Negative ACKnowledgement naming the missing packet(s); the sender resends on a dedicated RTX SSRC (separate payload type, so repair and original packets are distinguishable for congestion accounting). Effective for isolated random loss, but costs a full round trip, on a 200 ms RTT link, total repair latency of 200 ms can arrive too late for a 33 ms video frame deadline, which is why audio (where even a 20 ms gap is jarring) generally prefers FEC over NACK. PLI/FIR: when the decoder's reference state is corrupted (not just one missing slice but an unusable chain), the receiver requests a fresh keyframe, PLI is a polite request, FIR a stronger demand; keyframes are expensive (10, 30 no the size of a typical predicted frame), so a spike in pliCount/firCount is a strong signal of sustained loss, aggressive bitrate cuts flushing the encoder's reference structure, or simulcast layer switches (which always require a keyframe). FEC: proactive redundancy sent alongside the original data, trading bandwidth for avoiding the retransmission round trip, Opus in band FEC embeds a lower bitrate copy of the previous frame at 10 20% overhead (default on in most browsers); RED bundles several previous audio frames for stronger burst loss protection at higher cost; ULPFEC exists for video but is often outperformed by RTX in practice, and its overhead can actually worsen things under sustained congestion since it consumes bandwidth budget the congestion controller must account for. The mental model: FEC spends bandwidth to buy time; NACK spends latency to buy time, favor FEC on high RTT links, NACK on low latency loss prone ones. The jitter buffer (NetEQ for audio in libwebrtc; a separate adaptive buffer for video) absorbs arrival time variance, holding packets and playing them out on a smooth schedule, deeper truncated

How this connects to simulcast (level 8): when TWCC feedback shows a subscriber's downlink congesting, the SFU can simply switch that subscriber to a lower simulcast layer without touching the publisher at all, the subscriber gets lower resolution/framerate instead of a frozen or rebuffering call. This is why you'll see correlated PLI spikes and bitrate drops during network stress in your stats: they aren't independent events, they're the SFU executing a planned degradation (a layer switch always needs a fresh keyframe unless SVC is in play, in which case layers share a base stream and switching is nearly seamless).

Reading getStats for real diagnosis, the fields that matter: packetsLost on is the actual loss count (don't confuse with nackCount, which can exceed real loss since a single lost packet can trigger repeated NACK retries if the retransmit doesn't show up in time); retransmittedPacketsSent on shows how many NACK triggered resends actually went out, a nackCount spike without a matching retransmittedPacketsSent rise means the sender's RTX buffer already evicted the requested packet; jitter and jitterBufferDelay/jitterBufferEmittedCount (divide the latter pair for average buffer depth) show arrival variance; qualityLimitationReason (none/bandwidth/cpu/other) tells you why the encoder is below its ceiling; (Chrome only) is GCC's own smoothed estimate, treat it as informational, not a hard permission slip, since the actual encoder target sits conservatively below it with headroom, and the estimate is inherently backward looking. Pull stats from both sides and correlate by timestamp, NACK/PLI counts are most meaningful on the generating (receiving) side, and a sender only view under reports.

Prove it: Use network throttling (browser devtools or a traffic shaper) to induce loss and delay, capture and interpret the getStats timeline showing bitrate adaptation, retransmissions, and keyframe requests, and write up the cause and effect chain you observed.

Level 10, Master Running WebRTC in Production.

Capability: Design and operate a real system under load, TURN economics, SFU geo distribution, recording strategy under a given security model, an observability pipeline, and a defensible build vs buy call.

Concept cluster: Operational reality at scale.

Teaching.

Think of a WebRTC deployment like a long haul airline route: the SFU is the aircraft (most visible, least where the money actually goes), TURN servers are the runways (metered, and you cannot opt out for the sessions that need them), and signaling is air traffic control (cheap). Roughly 15, 25% of real world sessions require TURN relay depending on your audience's mix of mobile carrier grade NAT and corporate firewalls, and that fraction is not evenly distributed: your enterprise customers and mobile heavy users, often your most valuable segments, are exactly the ones most likely to need relay. TURN is expensive because it's pure transit, every relayed byte is sent once in, once out, so a 1 Mbps call costs 2 Mbps of relay bandwidth, and a fully relayed 30 person webinar can mean tens of Mbps sustained through your relay infrastructure. TURN bandwidth, not signaling compute, is typically the dominant cost line in a WebRTC deployment at any real scale.

Self hosting coturn securely requires non obvious hardening: deny relay to RFC 1918 private ranges explicitly ( rules for, and their IPv6 mapped equivalents), without this, your TURN server is a pivot into your own internal network, a documented class of real world exploit; use short TTL HMAC based ephemeral credentials generated server side per session, never static credentials shipped in client JS (anyone can read those from DevTools and use your relay as a free proxy); expose TLS on port 443 for environments that block all non 443 UDP; disable the web admin interface in production or firewall it off; and patch promptly, since coturn is a C codebase with a real CVE history. Managed TURN providers (Twilio, Xirsys, Cloudflare, Metered, etc.) trade this operational burden for metered per GB pricing, check current rates, which vary meaningfully by region.

Geo distribute SFU nodes; a single region SFU is a correctness bug, not a performance nit. Audio above roughly 150 ms one way delay starts to feel like a walkie talkie rather than a conversation, and pure light speed propagation from, say, Sydney to Virginia is already 180 ms, no amount of SFU code optimization changes that physics. SFU cascading solves multi region calls: each participant connects to their nearest regional SFU node, and the regional nodes forward only the streams that actually need to cross regions to each other, so a Sydney participant's stream crosses the ocean once regardless of how many Virginia participants subscribe to it. Some platforms (LiveKit's cluster mode, Jitsi's "Octo") implement this as an infrastructure level concern; others (mediasoup) require you to wire the cascade explicitly as a software concern. Sizing rule of thumb: a single well provisioned SFU node handles hundreds of participants before hitting CPU limits; for moderate rooms (tens of participants) at 720p, you're typically network egress bound before you're CPU bound.

Recording is a topology and security dependent decision with three real strategies. (1) SFU side individual track recording, the SFU writes each incoming stream to disk separately; most compute efficient, but requires async post processing to sync tracks by timestamp and handle gaps. Good for high volume archival where a live composite isn't needed. (2) Composite egress via a headless browser bot, a hidden Chromium instance joins the room, renders the same grid your users see, and MediaRecorder/FFmpeg captures the output as one presentable file. This is the right choice when layout fidelity matters (webinars, courses) but costs real CPU per concurrent recording (a pool of GPU capable instances at scale). (3) Client side MediaRecorder, each participant records and uploads their own stream; zero server cost, but fragile (a crashed tab loses in flight recording) and produces N separate files rather than one composite. The E2EE constraint is absolute, not an engineering challenge to solve around: if you've deployed insertable streams E2EE, the server only ever sees ciphertext, so server side recording and composite egress are both categorically impossible, only client side recording survives, because only the client holds the key. If your product needs both compliance recording (HIPAA, FINRA) and E2EE, that's a genuine product requirements conflict to resolve before implementation, not an implementation detail.

Observability means building a real stats pipeline, not eyeballing in production. The four metrics that matter most: packet loss rate (computed as a delta between samples, not a raw cumulative counter, alerting on any nonzero packetsLost will fire on every session); round trip time from (sudden spikes flag path changes like Wi Fi roaming); qualityLimitationReason (bandwidth sustained over time means the network, not the app, is the bottleneck); and freeze count/duration (the user visible symptom that confirms something was wrong, even if it doesn't say why). The pipeline shape: poll getStats every 2, 5 seconds client side, compute deltas, emit structured events keyed by session ID and participant ID (not just timestamp, you need to pull this specific user's full timeline when they report "my call broke at 2:47"), ingest to a time series store, alert on anomalies. Sensible starting alert thresholds: TURN relay fraction spiking above 5% in a 5 minute window (possible STUN outage), session average packet loss above 3%, ICE failure rate above 0.5%, and p95 call setup time above 5 seconds. Pre built SDKs (ObserveRTC/, Peermetrics) can save you from reinventing this instrumentation.

Build vs. buy is a spectrum, not a binary, with roughly four tiers: fully managed CPaaS (Agora, Daily.co, Twilio Video, you manage nothing but app logic); managed SFU with self run signaling (LiveKit Cloud, 100ms); fully self hosted open source (LiveKit OSS, mediasoup, Janus, everything but hardware); and raw TURN plus fully custom code. CPaaS wins when your team has no WebRTC infrastructure experience, call volume is low to moderate, you need turnkey features (PSTN/SIP/compliance recording), or time to market beats unit economics for now. Self hosting wins once you've crossed a volume threshold where managed per minute pricing exceeds infra plus headcount, when data residency rules preclude third party media routing, when you need deep media path customization, or when the real time stack itself is your competitive moat rather than a bolt on. The trap to avoid: the infra cost of self hosting is the visible line item, but the engineering cost, someone who can diagnose ICE failures at 2 AM, patch a coturn CVE promptly, and capacity plan before a big event, is the invisible one, and a single experienced WebRTC infra engineer's salary can dwarf what favorable infra math seemed to promise. Do the total cost of ownership math, not just the server bill math.

Prove it: Write an architecture and cost brief for a named scenario (e.g. "recorded 30 person webinars, US + EU"), choosing topology, sizing TURN and SFU capacity with qualitative cost drivers, specifying a recording approach, and stating the build vs buy recommendation with its reasoning.

Glossary.

Answer, The SDP document a callee generates in response to an offer, describing the subset of the offer's capabilities it accepts. Finalizes negotiation via setLocalDescription/setRemoteDescription.

AV1, Royalty free video codec (Alliance for Open Media) with the best compression of the mainstream options; encode side support still maturing on some platforms (verify current tables).

Bandwidth Estimation, The ongoing process by which a sender adjusts transmission rate to match available network capacity, using RTCP feedback, observed loss, and delay trends.

BUNDLE, SDP extension (RFC 8843) multiplexing all media/data tracks over one transport instead of one DTLS handshake per track.

Candidate Pair, One local ICE candidate paired with one remote candidate, tested for connectivity via a STUN Binding Request.

Codec Negotiation, The SDP mediated process by which two peers agree on audio/video codecs; the answerer's list must be a subset of the offer's.

Connection State (connectionState), High level rollup of RTCPeerConnection health across ICE/DTLS/SCTP: new, connecting, connected, disconnected, failed, closed.

coturn, The most widely deployed open source TURN/STUN server (RFC 5766/5389), supporting TCP/UDP/TLS.

CPaaS, Cloud vendors (Twilio, Daily, Vonage, Agora) exposing real time communication primitives via API, abstracting away STUN/TURN/SFU/recording infrastructure.

DTLS, TLS adapted for UDP (RFC 6347/9147), used by WebRTC to authenticate peers and derive SRTP keying material.

DTLS Fingerprint, SHA 256 hash of a peer's DTLS certificate, embedded in SDP. The load bearing binding between signaling identity and the media layer key exchange.

DTLS SRTP, RFC 5764: DTLS establishes keys; SRTP encrypts media packet by packet using them.

End to End Encryption (E2EE), Only the endpoints hold decryption keys. True for plain P2P WebRTC; broken by default once an SFU terminates DTLS, restorable via Insertable Streams/SFrame.

FEC (Forward Error Correction), Proactive redundancy (Opus in band FEC, RED, FlexFEC/ULPFEC) letting a receiver reconstruct a lost packet without a retransmission round trip.

GCC (Google Congestion Control), libwebrtc's bandwidth estimator, fusing a TWCC driven delay based estimate with a loss based estimate into one target bitrate.

getStats, returning an RTCStatsReport covering ICE, RTP, codec, and transport stats. Primary observability surface.

getUserMedia, requesting camera/mic access and resolving to a MediaStream. Requires a secure context.

Glare, Both peers simultaneously sending offers; resolved by perfect negotiation's polite/impolite roles.

H.264, Widely hardware accelerated video codec; the practical interop baseline, especially for Safari and native iOS/macOS.

Host Candidate, An ICE candidate taken directly from a local network interface.

ICE, RFC 8445: gathers candidates, exchanges them via signaling, runs connectivity checks, selects the best working path.

ICE Candidate, A potential transport address for a peer: host, server reflexive, relay, or peer reflexive.

ICE Connection State (iceConnectionState), new, checking, connected, completed, failed, disconnected, closed.

iceServers, Config array on RTCPeerConnection listing STUN/TURN URLs and credentials.

Insertable Streams, API (now RTCRtpScriptTransform) exposing encoded frames for application layer transforms, primary use case is E2EE over an SFU.

Jitter Buffer, Receiver side buffer (NetEQ for audio) absorbing arrival time variance, trading latency for smoothness.

Keyframe, A self contained video frame decodable without prior frames; requested via PLI/FIR after loss or on layer switches.

MCU (Multipoint Control Unit), Decodes all streams, composites into one, re encodes per subscriber. Constant client cost, high server cost, structurally E2EE incompatible.

MediaStream / MediaStreamTrack, A container of tracks (from getUserMedia, etc.); a track is one audio or video source with kind, label, readyState.

Mesh Topology, Every participant connects directly to every other; N(N−1)/2 connections; uplink/CPU scale with N−1 per peer.

NACK, RTCP message (RFC 4585) requesting retransmission of specific lost packets.

NAT, Router technique mapping private IPs to a shared public IP; the root cause of P2P connectivity difficulty.

Offer, The initiating SDP document from createOffer, enumerating codecs, transport params, and ICE credentials.

Opus, Mandatory WebRTC audio codec (RFC 7587); adaptive 6, 510 kbps, supports in band FEC and DTX.

Perfect Negotiation, Polite/impolite role pattern resolving glare via rollback, letting both peers run identical negotiation code.

PLI / FIR, RTCP messages requesting a fresh keyframe from the sender after decoder breaking loss.

Relay Candidate, An ICE candidate from a TURN server; works nearly everywhere, at latency/bandwidth cost.

Renegotiation, A new offer/answer cycle triggered by negotiationneeded after adding/removing tracks or an ICE restart.

RTCDataChannel, Bidirectional arbitrary data channel over SCTP over DTLS; configurable reliable/unreliable.

RTCPeerConnection, The central WebRTC object managing ICE, DTLS, codec negotiation, and media/data flow.

RTCRtpReceiver / RTCRtpSender / RTCRtpTransceiver, The inbound half, outbound half, and paired wrapper (with direction) for one media negotiation slot.

RTX, RFC 4588 retransmission mechanism carrying repair packets on a separate SSRC/payload type.

SCTP, Transport protocol under RTCDataChannel, tunneled inside DTLS; message boundary oriented with configurable reliability.

SDP, RFC 8866 text format describing a session's media capabilities and transport parameters; generated by the browser, not hand authored.

Secure Context, HTTPS or localhost; required for getUserMedia, RTCPeerConnection, and Web Crypto.

Selective Forwarding Unit (SFU), Forwards streams/layers per subscriber without decoding; the dominant modern group calling architecture.

Server Side Recording, Capturing media on the server via an SFU/MCU connected recording participant; incompatible with insertable streams E2EE.

Server Reflexive Candidate, Public IP:port as observed by a STUN server.

SFU Cascading, Interconnected regional SFU nodes forwarding only cross region streams, reducing global call latency and bandwidth.

Signaling / Signaling Server, The out of band exchange (and its relay server) of SDP and ICE candidates; WebRTC deliberately specifies no protocol for this.

Simulcast, Sender encodes/transmits the same source at multiple resolutions/bitrates on separate SSRCs; the SFU forwards the appropriate layer per subscriber.

SRTP, Encrypted RTP (RFC 3711); mandatory for all WebRTC media.

STUN, RFC 5389/8489 protocol reflecting a client's public IP:port back to it; insufficient alone for symmetric NAT.

Symmetric NAT, Assigns a unique external port per destination, breaking hole punching and requiring TURN relay.

Trickle ICE, RFC 8838 optimization sending candidates to the remote peer as discovered, rather than waiting for full gathering.

Transport Wide Congestion Control (TWCC), RTCP feedback mechanism reporting per packet arrival times across all streams, feeding GCC's delay based estimate.

TURN, RFC 5766/8656 relay protocol forwarding media between peers when no direct path exists; requires authentication; the dominant cost line in most production deployments.

VP8 / VP9, Royalty free video codecs; VP8 is the guaranteed interop floor, VP9 offers 30, 40% better compression and mature SVC support.

WebRTC, The overall W3C/IETF standard: RTCPeerConnection, RTCDataChannel, getUserMedia, mandatory DTLS SRTP encryption, ICE based NAT traversal, secure context requirement.

WebSocket, Full duplex persistent connection (RFC 6455); the dominant signaling transport choice, though not part of WebRTC itself.

webrtc internals, a diagnostic page exposing real time getStats data for every active RTCPeerConnection.


Part 5. What Webrtc Is.

What WebRTC Actually Is (and Isn't).
The easy 5%: The browser gives you media capture and encrypted transport for free, everything that connects two strangers is your job.

Tier: Beginner Lesson handle: Capture the local camera and mic with getUserMedia, render the stream in a element on an HTTPS page, then write one paragraph correctly stating which parts of a real call WebRTC does and does not give you for free.

Intuition.

Imagine you want to have a phone call with a stranger. Before the call can happen, two things must occur that are completely separate problems:
You need a working telephone, a device that can pick up your voice, transmit audio, and play sound in your ear.
You need a way to find each other and agree to connect, a phone number, a directory, a mutual contact who says "hey, call this number."

WebRTC is the telephone. It is a collection of browser native APIs that handle audio capture, video capture, encoding, encryption, and transmission over a peer to peer network path. It is genuinely impressive, a codec pipeline, an encrypted transport layer, jitter buffers, congestion control, and hardware accelerated media processing, all shipped inside the browser with no plugins required.

But WebRTC is not the phone book. It has no idea how to find another person. It cannot tell peer A where peer B is. It cannot route an initial connection request. All of that, which the WebRTC specification calls signaling, is application code you write yourself. The spec doesn't even specify a protocol for it. You can use WebSockets, HTTP polling, a message queue, carrier pigeon encoded in QR codes, the browser doesn't care, because the browser never touches it.

This distinction is the single most important mental model in WebRTC. Every piece of confusion beginners experience, every "but why can't I just connect two tabs?" question, every surprised look when someone first discovers they need a server, it all traces back to not having this boundary clearly drawn.

So draw it clearly: WebRTC gives you the call. You give WebRTC the rendezvous.

What's actually happening.

The three browser APIs.

WebRTC as exposed in the browser is not one API. It is three distinct APIs that compose into a real time communication system.

This is the entry point for capturing local media. It prompts the user for permission to access the camera and/or microphone, and, if permission is granted, returns a. A MediaStream is a container holding one or more MediaStreamTrack objects. A typical call for video chat produces two tracks: one and one.

The constraints argument lets you express requirements: which resolution you want, whether you want front or rear camera, whether audio noise suppression should be enabled, and more. Constraints are advisory by default (the browser satisfies them as best it can) but can be made mandatory using the exact keyword, in which case the promise rejects if the hardware cannot satisfy them.

getUserMedia is defined in the Media Capture and Streams specification, which is separate from the core WebRTC spec. You can, and in this lesson, will, use it entirely standalone, without any peer connection.

RTCPeerConnection

This is the heart of WebRTC. An RTCPeerConnection instance represents one end of a peer to peer connection. It manages:
The SDP offer/answer handshake, a capability negotiation that tells both peers which codecs, formats, and network parameters they will use.
ICE (Interactive Connectivity Establishment), the process of discovering candidate network paths between peers and selecting the best one, including traversal of NAT and firewalls.
DTLS SRTP, the encryption layer, mandatory for all WebRTC media. Every byte of audio and video is encrypted before it leaves the browser.
Codec pipelines, encoding your raw camera frames into VP8, VP9, H.264, AV1, or other negotiated codecs, and decoding the remote peer's stream back into renderable video.

You add local media tracks to the connection with addTrack. When a remote peer's tracks arrive, they fire on the track event. The connection's lifecycle is observable through a set of state properties and events (connectionState, iceConnectionState, iceGatheringState, etc.).

RTCPeerConnection is powerful but demanding. It requires you to coordinate the handshake and ferry SDP blobs and ICE candidates through your own signaling layer before the connection can be established. We will examine this in detail starting in L02.

RTCDataChannel

An RTCDataChannel lets you send arbitrary binary or text data over the same peer to peer path, without involving media tracks at all. You can have up to a theoretical maximum of 65,534 data channels per peer connection (practical limits depend on the browser and underlying SCTP configuration, check current browser docs for real world limits). Channels support both reliable (TCP like, in order) and unreliable (UDP like, unordered) delivery modes, configurable at creation time.

Data channels are used for everything from chat messages to file transfer to game state synchronization. They are created before the peer connection is established (so the negotiation can include them) or added afterward (requiring a renegotiation).

Why a secure context is mandatory.

navigator.mediaDevices is only defined in a secure context. A secure context is:
A page served over HTTPS
A page served from localhost (any port), which is exempted for local development
A page served via in some browsers (behavior varies, don't rely on it)

In an insecure context (plain HTTP on a non localhost origin), navigator.mediaDevices is undefined. There is no graceful degradation. The camera API simply does not exist. This is not a browser bug or an overzealous security restriction, it is a deliberate design decision to prevent silent, undetectable eavesdropping by malicious third party iframes or man in the middle HTTP injection.

For local development, and are treated as secure. You do not need to set up TLS just to test on your own machine.

The permission model.

When getUserMedia is called for the first time on an origin, the browser shows a permission prompt. If the user grants it, the browser may (depending on configuration) remember the grant for that origin. If denied, the promise rejects with a NotAllowedError. If the requested hardware is unavailable or already in use by another application, the promise rejects with NotFoundError or NotReadableError respectively.

After you receive a MediaStream, individual tracks can be:
Muted/unmuted by toggling track.enabled (this stops sending frames but keeps the track open)
Stopped permanently with (releases the hardware; the camera light goes off)
Replaced on a live peer connection using, useful for switching cameras or sharing a screen mid call

What WebRTC does NOT include.

To be precise about the boundary:

Every item in the right column is application code or infrastructure you own. None of it is magic. None of it is optional. The rest of this curriculum is largely about building, understanding, and operating the items in that right column.

The workflow (copy this).

This workflow gets your own camera feed on screen. It is deliberately minimal, no peer connection, no server, no signaling. The goal is to verify that getUserMedia works in your environment and to internalize the stream to video element pipeline.

Prerequisites:
A browser (Chrome, Firefox, Edge, or Safari, all support this)
A local development server. The simplest options:
(Node.js)
VS Code Live Server extension
Any static file server bound to localhost
A camera and microphone attached to your machine

Step 1, Create the HTML file

Create a file called index.html in an empty directory. The content is in the next section.

Step 2, Start your local server

From the directory containing index.html, run your server. Navigate to (or whatever port your server uses) in your browser. Confirm the address bar shows localhost, not a file:// URL.

Step 3, Open the page and click "Start camera"

The browser will show a permission prompt. Grant it. Your face should appear in the video element within a second or two.

Step 4, Open DevTools and inspect the stream

In the browser console, the page logs the MediaStream object. Expand it. Find the getTracks array. Observe the two MediaStreamTrack objects: one with and one with. Note the label field, it contains the hardware name of your camera or microphone as reported by the OS.

Step 5, Test muting and stopping

The page includes a mute button and a stop button. Click mute: the audio track's enabled property flips to false, the video continues, audio is silenced. Click stop: is called on both tracks. The video freezes (or goes black), the camera light turns off, and the hardware is released.

Step 6, Test the secure context requirement

If you're curious, try opening the file directly with instead of through localhost. Behavior varies: some browsers permit it, others don't. Then try serving the page over plain HTTP on a non localhost hostname (e.g., a VM or remote server over HTTP). navigator.mediaDevices will be undefined and the "Start camera" button will report the API is unavailable.

Step 7, Write the reflection paragraph

Before moving to L02, write one paragraph (in a comment in the HTML, or in a separate text file) answering: "What does this page demonstrate about what WebRTC gives you? What is missing before two people could have a call?" This is the lesson artifact. Be specific, name the APIs that are absent.

Produce the artifact.

Below is the complete HTML for steps 1, 6. Copy it verbatim, save it as index.html, and serve it from localhost.

Expected outcome: Your camera feed appears in the video element. The is muted (the muted attribute suppresses local audio playback to prevent feedback, this is normal and correct for local preview). The microphone is still captured and would be transmitted in a real peer connection. DevTools shows the MediaStream with two tracks.

The reflection paragraph (model answer, write your own before reading)
This page demonstrates MediaDevices.getUserMedia, the browser API that captures local camera and microphone output and packages them as a MediaStream of MediaStreamTrack objects. What it does not include is everything needed for a real call: there is no RTCPeerConnection to encode and transmit media to another browser; no signaling channel through which the two peers would exchange SDP offers and answers; no ICE mechanism to discover and negotiate a network path through NAT; no STUN or TURN servers to assist with NAT traversal; and no mechanism to identify, locate, or authenticate a remote peer. Getting your own video on screen is roughly 5% of the problem. The remaining 95% is coordination, not media.

Pitfalls.

Pitfall 1, Serving over file:// and expecting consistent behavior

is not a reliable secure context for getUserMedia. Some browsers allow it, others don't, and behavior has changed across versions. Always use a local HTTP server bound to localhost during development. One command:

Pitfall 2, Using to attach to a video element

Older tutorials show. This API was removed from modern browsers. Use instead. If you copy paste old code and the video element shows nothing, this is the first thing to check.

Pitfall 3, Forgetting autoplay and playsinline on the video element

Without autoplay, the video element waits for the user to press play. Without playsinline on mobile (especially iOS Safari), the video may play in fullscreen instead of inline. Both attributes are needed for a working local preview.

Pitfall 4, Not setting muted on the local preview video

If you render your own microphone capture into a video element without muted, the browser plays your own voice back to you through the speakers, creating instant feedback. The muted attribute suppresses local playback, the audio is still captured and would still be sent over a peer connection. This trips up virtually everyone on their first attempt.

Pitfall 5, Assuming releases the hardware

Setting mutes the track in software, no data is sent, but the microphone and camera hardware remain open. The camera light stays on. To actually release the hardware, call. You cannot restart a stopped track; to get media again, call getUserMedia again. This matters for user facing privacy: if you want the camera light to actually turn off, you must call stop.

Pitfall 6, Assuming getUserMedia succeeds on the second call without re prompting

Once a user has granted permission, most browsers remember the grant for the origin and will not show the prompt again on subsequent calls. However, this behavior is not guaranteed, the user can revoke permission in browser settings, and some browsers show the prompt every session. Your error handler must always be in place. Never assume getUserMedia will succeed.

Pitfall 7, Confusing MediaStream.active with track readiness

A MediaStream is active as long as at least one of its tracks has a readyState of. Once you stop all tracks, the stream becomes inactive. Some code tries to reuse an inactive stream by re attaching it; this doesn't work. Check stream.active before attempting to reuse a stream reference.

Pitfall 8, Requesting video and audio simultaneously on hardware that can't do both

On some mobile devices and embedded platforms, requesting can fail even if each works individually, due to hardware or OS level resource contention. If your getUserMedia promise rejects with NotReadableError on mobile, try requesting them separately and combining the tracks manually.

Pitfall 9, Not handling the case where navigator.mediaDevices is undefined

In an insecure context, navigator.mediaDevices is undefined. Any code that chains directly off it, will throw a. Always guard with a null check before calling, especially if your page might be loaded in unexpected contexts.

Terms used.
WebRTC, Web Real Time Communication. A W3C/IETF standard implemented natively in all major browsers, defining APIs and protocols for peer to peer audio, video, and data transfer., The browser API that requests permission to access the camera, microphone, or screen, and returns a containing the captured media.
MediaStream, A container object holding one or more MediaStreamTrack objects. Represents a single stream of synchronized media (e.g., a camera plus its microphone).
MediaStreamTrack, A single media track within a stream, representing one source: one camera feed, one microphone channel, or one screen capture. Has a kind ("audio" or "video"), a label (hardware name), and a readyState ("live" or "ended").
Constraints, The argument to getUserMedia specifying what media you want and under what conditions (resolution, frame rate, facing mode, noise suppression, etc.). Can be advisory (the browser does its best) or mandatory (using exact; the promise rejects if unmet).
Secure context, A browser execution environment where the page was delivered in a way that guarantees it hasn't been tampered with in transit. In practice: HTTPS or localhost. Required for getUserMedia and RTCPeerConnection.
RTCPeerConnection, The core WebRTC API representing one end of a peer to peer connection. Manages SDP negotiation, ICE candidate gathering, DTLS SRTP encryption, and codec pipelines for sending and receiving media.
RTCDataChannel, An API for sending arbitrary binary or text data over a peer to peer connection, without media tracks. Supports reliable (ordered) and unreliable (unordered/unsequenced) delivery modes.
Signaling, The out of band process of exchanging SDP offers/answers and ICE candidates between peers so that a RTCPeerConnection can be established. WebRTC intentionally does not define a signaling protocol, you build it yourself.
SDP (Session Description Protocol), A text format that describes a media session: supported codecs, network addresses, encryption fingerprints, and more. Two peers exchange SDPs during the WebRTC handshake to negotiate compatible parameters. (Covered in depth in L03.)
ICE (Interactive Connectivity Establishment), The protocol that discovers candidate network paths between peers and negotiates a working connection, including traversal of NAT and firewalls. (Covered in depth in L04.)
STUN (Session Traversal Utilities for NAT), A server that helps a peer discover its public IP address and port as seen from outside its NAT.
TURN (Traversal Using Relays around NAT), A relay server that proxies media when a direct peer to peer path cannot be established through NAT or firewall.
DTLS SRTP, The mandatory encryption layer for WebRTC media. DTLS negotiates keys; SRTP encrypts the actual audio/video packets. No unencrypted media can flow over an RTCPeerConnection.
track.enabled, A boolean on MediaStreamTrack that suppresses the track's output in software without releasing hardware. Setting it to false is the correct way to implement a mute button., Permanently ends a MediaStreamTrack and releases the underlying hardware. Cannot be undone; the track transitions to.

Going deeper.

Practice extensions for this rung:
Modify the constraints to request a specific resolution (e.g., ) and observe in DevTools whether the browser honored it. Check the actual resolution by logging.
Add getDisplayMedia, the screen sharing API, as an alternative source. It uses the same MediaStream model but has its own method. Notice the different permission UX.
Use to change the camera resolution dynamically after the stream has started, without stopping and restarting.

What to read:
MDN: MediaDevices.getUserMedia, authoritative reference including all constraint options and error types.
MDN: RTCPeerConnection, skim the property and event list to build a map of the lifecycle you will implement in L03, L05.
webrtc.org getting started, the canonical hello world for peer connections, which you will dissect in L02, L03.

Bridge to L02:

You now know how to get media out of the hardware and into a MediaStream. The next question is: how does that stream reach another browser? The answer requires a signaling channel, a side channel you build that ferries two blobs of SDP text between the peers before the browser can open a media path. L02 builds that channel from scratch and makes the architecture explicit: WebRTC is the call, signaling is the rendezvous, and the two are entirely separate concerns.


Part 6. Signaling You Build It.

Signaling: The Part You Have to Build.
Your job, not the browser's: WebRTC standardizes media and encryption but deliberately leaves the matchmaking channel to you.

Tier: Novice Lesson handle: Build a minimal WebSocket signaling server that relays opaque JSON messages between two named clients in a room, and demonstrate two browser tabs exchanging arbitrary text through it, no media yet.

Intuition.

Imagine two strangers who want to meet for lunch. Neither knows the other's phone number or address. To arrange the meeting they need a third party, a mutual friend, a dating app, a receptionist, who can pass a note from one to the other: "I'll be at the corner café at noon." Once they've agreed on a time and place, the mutual friend steps out of the picture. The lunch happens directly between the two strangers; the mutual friend never joins them at the table.

WebRTC signaling is that mutual friend.

Before two browsers can send each other audio, video, or data they must first agree on a lot of things: what codecs each side supports, which IP addresses and ports each side can be reached on, what encryption keys to use. Neither browser knows any of this about the other. The WebRTC APIs can generate that information once prompted, but they have no built in way to deliver it across the internet to the other peer. That delivery channel, called the signaling channel, is an ordinary web application you build yourself.

The browser builds the messages. Your server carries them. That is the whole job.

Once those messages have been exchanged and each peer has configured itself, the signaling server steps away from the table. The real time media travels directly between the two browsers, and the signaling server never sees a single frame of video.

This is the single most important thing to internalize in this lesson: the signaling channel carries control messages, not media. It could be a WebSocket, an HTTP polling endpoint, a message queue, an email chain, even two people reading SDP blobs over the phone to each other. The transport does not matter. Getting the blobs to the right peer is everything.

What's actually happening.

Why the spec is silent on signaling.

The W3C WebRTC specification deliberately omits signaling from the RTCPeerConnection API. The spec authors saw that organizations would want to integrate WebRTC with existing systems, SIP PBXes, XMPP servers, proprietary real time platforms, and that forcing one signaling wire format would create endless incompatibilities. So they standardized the browser side machinery (the peer connection, the codec negotiation, the encryption handshake) and said: get the session metadata between peers however makes sense for your application.

This is a gift that looks like homework. It means you write more code upfront, but you also get to choose exactly what your signaling wire looks like, where it lives, what authentication it enforces, and what metadata travels alongside it.

What signaling actually carries.

Three categories of messages must be exchanged before media can flow:

1. SDP offers and answers. Session Description Protocol (SDP) is a text format that describes a peer's capabilities and intentions: which audio and video codecs it supports, in which order it prefers them, whether it wants to send, receive, or both, and the cryptographic fingerprint of the DTLS certificate it will use for encryption. When peer A wants to start a call, it calls createOffer, which returns an SDP blob. That blob must be transmitted to peer B through your signaling channel. Peer B reads it, calls createAnswer, and sends its own SDP blob back. Each side then stores both blobs in its RTCPeerConnection via setLocalDescription and setRemoteDescription. At this point both sides know what codecs they will use and what encryption they are committing to.

2. ICE candidates. ICE (Interactive Connectivity Establishment) is the process by which each peer discovers the network addresses it might be reachable at, a local LAN address, a reflexive address as seen from a STUN server on the public internet, or a relay address through a TURN server. As each address is discovered, the browser fires an icecandidate event. Each candidate must be sent through your signaling channel to the other peer, which calls addIceCandidate to register it. ICE candidates often continue arriving after the offer/answer exchange has completed; signaling must stay open until both sides agree connectivity is established. This incremental delivery is called trickle ICE.

3. Application control messages. Beyond the WebRTC defined payloads, your signaling channel needs to handle room presence: who is in the call, when someone joins, when someone leaves. These messages are entirely application defined. There is no standard format. A simple JSON envelope is common.

What signaling does NOT carry.

Signaling does not carry audio samples, video frames, screen share pixels, or data channel payloads. None of those ever touch your server (in a pure peer to peer setup). The server routes setup instructions; all the heavyweight real time traffic travels on the direct peer to peer connection that those instructions create. This is why a modest signaling server can handle thousands of concurrent calls while consuming trivial bandwidth.

The chicken and egg reality.

There is a philosophical puzzle lurking here: you need a pre existing channel to establish a new channel. The answer is that the signaling channel is an ordinary, pre existing server connection, a WebSocket you open when the page loads. It is not special. It does not require WebRTC. It is just a web server. The WebRTC peer connection is the result of the messages flowing over that ordinary channel, not the channel itself.

Think of it as bootstrapping: your application server is already reachable. Both peers connect to it independently. The server becomes the relay that allows them to talk to each other until they can talk directly.

The signaling state machine.

RTCPeerConnection tracks the negotiation with a signalingState property. The main values you will encounter:
stable, no negotiation in progress (initial state, and the state after a successful exchange), this peer has called setLocalDescription with an offer, this peer has received an offer and called setRemoteDescription with it
closed, the connection has been shut down

Transitions happen as a direct result of calls to setLocalDescription and setRemoteDescription. If you try to call createOffer when signalingState is not stable, you will get an error. Understanding this state machine is the key to avoiding the "glare" condition (both sides simultaneously sending offers), a topic covered by the "perfect negotiation" pattern in rung 5.

Transport options and tradeoffs.

For everything in this curriculum, WebSocket is the right choice. It is low latency, bidirectional, and well supported in Node.js with the ws library.

The workflow (copy this).

This is a complete, runnable build. You need Node.js installed. No bundler, no framework, just a server file and two HTML files you open in different browser tabs.

Step 1, Create the project

Step 2, Write the signaling server (server.js)

Step 3, Write the browser client (client.html)

Step 4, Run and test

Open client.html in two separate browser tabs (or two different browsers). Type the same room name in both and click Join. Send a message from one tab. It should appear in the other tab within milliseconds.

You have just built the signaling layer that will underpin the rest of this curriculum. The "chat" messages are stand ins for offers, answers, and ICE candidates, the structure is identical. In rung 3 you will replace with and, and the server will not need to change at all.

Produce the artifact.

The deliverable for this rung is the above server + client pair, verified to work. Before moving on, confirm you can check every box:

If all seven pass, your signaling relay is working correctly and you are ready for rung 3.

As an extension that proves transport agnosticism: stop the WebSocket server and implement the same room join and relay using plain HTTP endpoints. The browser client changes; the concept, opaque JSON blobs ferried between two named peers, does not. This exercise makes it viscerally clear that the protocol choice is irrelevant to WebRTC itself.

Pitfalls.

Pitfall 1: Adding ICE candidates before setRemoteDescription

In later rungs you will receive ICE candidates from the remote peer via your signaling channel. A common mistake is to call addIceCandidate immediately on receipt, but if the remote description has not yet been set the browser will reject the candidate with a InvalidStateError. The fix is to buffer all received candidates in an array and flush them only after setRemoteDescription resolves. The RTCPeerConnection spec requires this ordering.

Pitfall 2: Broadcasting to all clients instead of relaying only to others in the room

If your relay loop does not exclude the sender, every message bounces back to the peer that sent it. For SDP offers this causes the browser to receive its own offer and try to use it as a remote description, producing confusing failures. Always exclude the sender from the relay fan out.

Pitfall 3: Closing the signaling channel too early

Many tutorials close the WebSocket after the offer/answer exchange. But ICE candidates continue trickling in for seconds after that. If your signaling channel is gone, those candidates are dropped and connectivity fails on any network that requires them (i.e., most real networks). Keep the signaling channel open at least until both peers' iceConnectionState reaches connected or completed.

Pitfall 4: No room size enforcement

A WebRTC peer to peer call is between exactly two peers. If your signaling server allows three browsers to join the same room and you blindly relay offers to all of them, each peer receives two offers and does not know which to answer. For now, enforce a maximum of two peers per room. In production, rung 7 covers the topology question of how you handle more than two.

Pitfall 5: Assuming the signaling channel is encrypted

is fine for local development. In production, your signaling must run over (TLS). Signaling messages contain the DTLS fingerprint that establishes the media encryption chain of trust, if an attacker can tamper with signaling, they can potentially substitute their own certificate fingerprint and intercept the call. This is covered in detail in rung 6, but the habit of using TLS starts now.

Pitfall 6: Not handling JSON parse failures

Network gremlins, browser extensions, and bugs will eventually send malformed messages to your server. Always wrap JSON.parse in a try/catch and return a clean error. An unhandled exception in the message handler will crash the Node.js process or silently drop the client, and neither failure is obvious to debug.

Pitfall 7: Conflating the signaling transport with the data channel

Newcomers sometimes wonder: "Why not just use the WebSocket for the actual call? Why go through all this?" The answer is latency, bandwidth, and architecture. A WebSocket call routes all your media through your server (every frame, every second, for every concurrent call). WebRTC's peer to peer media path routes nothing through your server once established. At scale, server routed media is expensive; peer to peer media is nearly free. The signaling channel carries kilobytes of setup messages. The media channel carries megabytes per second. These are different concerns solved by different tools.

Terms used.
Signaling, The process of exchanging session metadata (SDP, ICE candidates, presence events) between two peers before a WebRTC connection can be established. Signaling is not specified by WebRTC; any transport that can carry a text message will work.
Signaling channel, The communication pathway used to deliver signaling messages. Typically a WebSocket connection to an application server you control.
Signaling server, The server side component that relays signaling messages between peers. In a minimal design it is a dumb relay: it does not interpret the content of messages, just forwards them to the right room members.
Room, An application level concept, not part of the WebRTC spec. A named grouping of peers who want to connect to each other. Your signaling server defines and manages rooms.
Offer, An SDP blob generated by the initiating peer via createOffer. It describes what media and codecs the peer can send or receive. Must be transmitted to the remote peer through the signaling channel.
Answer, An SDP blob generated by the responding peer via createAnswer, in response to receiving an offer. Confirms which codecs and parameters both peers agreed to.
ICE candidate, A network address (IP + port + protocol) at which a peer might be reachable. Generated locally by the browser's ICE agent and fired via the icecandidate event. Must be relayed to the remote peer via signaling.
Trickle ICE, The practice of sending each ICE candidate to the remote peer as soon as it is discovered, rather than waiting for the full candidate list to be gathered. Reduces call setup latency significantly.
SDP (Session Description Protocol), The text format that describes a peer's media capabilities and session parameters. Looks intimidating as raw text but is just a structured capabilities manifest. Covered in depth in rung 3.
setLocalDescription, The RTCPeerConnection method that stores the locally generated SDP (offer or answer) and triggers ICE candidate gathering.
setRemoteDescription, The RTCPeerConnection method that stores the SDP received from the remote peer via the signaling channel.
addIceCandidate, The RTCPeerConnection method that registers a remote ICE candidate received through the signaling channel.
signalingState, A read only property of RTCPeerConnection that reflects where the offer/answer exchange currently stands. Key values: stable.
Out of band, Happening on a channel separate from the one being set up. Signaling is inherently out of band with respect to the WebRTC media connection.
ws (npm package), A minimal, RFC 6455 compliant WebSocket server library for Node.js. No abstractions on top of the raw protocol; ideal for a signaling relay where you control the message format entirely.

Going deeper.

Read: The MDN guide "Signaling and video calling" at developer.mozilla.org/en US/docs/Web/API/WebRTC API/Signaling and video calling walks through a complete offer/answer + ICE exchange in code. It is the most complete single page treatment of signaling from a browser API perspective.

Read: "WebRTC for the Curious" (webrtcforthecurious.com) chapter 1 covers the what and why at a protocol level, including a clear explanation of the out of band exchange and what SDP is actually encoding. Free and open source.

Practice: Swap your WebSocket transport for plain HTTP polling. Implement and with a simple in memory message queue. Confirm your existing client still works (with minimal changes). This drill permanently removes any confusion between "the transport" and "the content."

Practice: Add a name field to the join message and thread it through the relay so each peer knows who sent each message. In a real system this slot is where authentication tokens live.

Bridge to rung 3: Your signaling server is now a working relay for arbitrary JSON blobs. In rung 3 you will give those blobs meaning, the SDP offer and answer, and wire them into RTCPeerConnection for the first time. The server code does not change. The client code gains createOffer, createAnswer, setLocalDescription, and setRemoteDescription, and suddenly those blobs become the foundation of a real call.


Part 7. Offer Answer Sdp.

Offer / Answer and the SDP Handshake.
The negotiation dance: Two peers swap capability manifests until they agree on a shared session, and you drive every step of it.

Tier: Novice Lesson handle: Wire two RTCPeerConnection objects through your rung 2 signaling server to complete a full offer/answer exchange, log both SDP blobs, and annotate where the codecs and the connection state transitions appear.

Intuition.

Imagine you and a friend are about to have a phone call, but neither of you knows what the other's phone can do. Before the first word is spoken, you both need to agree: which audio codec will we use? Which video format? What IP address and port should packets go to? You could shout all of that information into the void and hope the other person catches it, or you could pass notes.

The SDP offer/answer exchange is the note passing system. One peer writes a note that says: "Here is everything I'm capable of, every codec I support, every format I can send or receive, every transport parameter my stack understands. Tell me what you can work with." The other peer reads that note and writes back: "Here is the subset of your capabilities I can match, plus my own transport details." Both peers now hold matching session descriptions. The call can start.

The thing that startles people is the note itself. An SDP blob looks like this:

That wall of text is not a protocol you hand write. It is a structured document, RFC 4566 Session Description Protocol, that your browser's WebRTC stack generates on your behalf. Your job is to pass it intact from one peer to the other. You almost never need to understand every line. But you do need to know how to trigger its creation, where to put it when you receive it, and what the state machine expects at each step.

What's Actually Happening.

The four API calls that run the world.

The entire offer/answer dance reduces to four method calls on RTCPeerConnection:

After step 6, both RTCPeerConnection objects are in the stable signaling state and have consistent views of the session. ICE connectivity checks proceed (covered in L04), and once a viable path is found, media flows.

The signaling state machine.

RTCPeerConnection.signalingState is a read only string that tells you where in the negotiation you are. The main states you'll encounter:
stable, No negotiation is in progress. This is the starting state and the final state of a healthy, connected session. It also means "renegotiation complete" after you add a track to an existing call., The offerer has called setLocalDescription with an offer. The browser is waiting to hear back from the remote peer., The answerer has called setRemoteDescription with the incoming offer. It now needs to call createAnswer and setLocalDescription to advance.
/, Provisional answers; rare in practice, primarily used in complex server mediated flows.
closed, The connection is shut down; no further signaling is possible.

Transitions only go in the legal directions. If your code tries to call setLocalDescription with an offer while you're already in, you get an error. This is the state machine keeping you honest.

What SDP actually encodes.

SDP is a plain text key value format. Each line is. A WebRTC SDP blob has three structural layers:
Session level lines (, ), Versioning, originator identity, and session timing. In WebRTC, timing is always (unbounded).
Media sections, One section per media type (audio, video, data channel). Each line names the media type, a placeholder port (usually ), the transport protocol, and a list of payload type numbers.
Attribute lines  inside each media section, The substance. The critical ones, maps a payload type number to a human readable codec name. E.g., means payload type 111 is Opus at 48 kHz, stereo., codec specific parameters. tells Opus to embed forward error correction.
/, ICE credentials this peer will use. Every renegotiation generates fresh credentials., The DTLS certificate fingerprint used to authenticate the DTLS handshake (L06 covers why this matters for security).
/ / /, The directionality of this media stream., A media section identifier used for BUNDLE (multiplexing multiple streams over one transport).

The answer's sections must appear in the same order and with the same mid values as the offer. The answer can narrow the codec list, it must only include codecs from the offer, but it cannot invent new ones. This is the "intersection" property that makes negotiation work.

Why you treat SDP as opaque.

Because the browser generated it based on capabilities you cannot fully enumerate, and because tiny edits can produce technically legal but broken sessions. "SDP munging", manually editing the SDP string, is a real technique used by media servers and advanced applications (forcing a specific codec, tweaking bitrate hints), but it is fragile, browser specific, and often breaks across versions. The general guidance is: pass it as is. The lesson artifact will show you exactly what to log, but not what to edit.

The negotiationneeded event.

When you add a track to a PeerConnection (via addTrack) after the connection is already established, or when a data channel is created, the browser fires negotiationneeded. This is your signal to kick off a fresh offer/answer cycle. The pattern is:

negotiationneeded is not fired during the initial setup (you call createOffer manually the first time). It fires for renegotiations triggered by track/stream changes.

The glare problem and perfect negotiation.

"Glare" happens when both peers decide to renegotiate at the same moment. Peer A sends an offer. Peer B, independently, also sends an offer. Both peers are now in. If Peer A receives Peer B's offer while in, applying it would require going back to stable first, a rollback. Without a rule for who yields, both peers can deadlock or break.

Perfect negotiation is the pattern the WebRTC spec and MDN endorse for resolving this. It assigns each peer a role:
Polite peer, will roll back its own offer if a collision arrives. It yields.
Impolite peer, will ignore an incoming offer if it has already sent its own. It persists.

The roles must be asymmetric: if both peers yield or both peers persist, you're back to deadlock. A common assignment strategy: whoever initiated the signaling connection is the impolite peer; the recipient is the polite peer. Or exchange a random number at connect time and assign politeness based on who drew higher.

The key API that makes polite peer rollback possible is setLocalDescription called without arguments (the "implicit description" form introduced in modern browsers). When called with no argument in after receiving a remote offer, the browser automatically generates a rollback. The full perfect negotiation implementation is shown in the workflow section below.

Perfect negotiation resolves simultaneous offers: the polite peer rolls back, the impolite peer persists.

The Workflow (copy this).

This workflow assumes you have a working signaling channel from L02, a signalingChannel object with and an callback. Both peers run the same code; only the polite flag differs.

Step 1, Set up both PeerConnections.

Step 2, Handle negotiationneeded (perfect negotiation pattern).

Step 3, Handle incoming signaling messages.

Step 4, Forward ICE candidates.

Step 5, Observe state transitions.

Step 6, Receive remote tracks.

What you should see in the console.

On the offering side:

On the answering side:

Both peers reach stable becomes connected. That is a successful handshake.

Produce the Artifact.

Your deliverable for this rung is a logged + annotated SDP pair. Here is the procedure:
Log both SDP blobs.

Add this immediately after each setLocalDescription call:

And on the answerer's side, log after the auto answer:
Annotate the SDP in your notes.

Copy each SDP blob into a text file. Find and label the following (use comments like ):
Record the state transitions.

Keep a table like this (fill in the actual timestamps from your console):

When your table is complete and both SDP blobs are annotated with at least the codec lines and the fingerprint line, you have finished this rung.

Pitfalls.
Calling createOffer before adding any tracks.

Symptom: The SDP has no sections (or sections with ). Remote peer receives nothing.

Cause: createOffer serializes whatever is currently attached. An empty PeerConnection produces an offer with no media.

Fix: Always call addTrack (or addTransceiver) before triggering the offer. If you need a video only or audio only session, only add the tracks you intend to use.
Calling and then calling again.

Symptom:

Cause: You are in and you called setLocalDescription a second time with the same type.

Fix: Use setLocalDescription without arguments (the modern form). The browser decides what to produce based on signalingState. It will never try to set an offer when you already have one pending.
setRemoteDescription fails with "remote offer type not compatible".

Symptom: Error thrown on the answerer when calling setRemoteDescription.

Cause: You passed the RTCSessionDescription object itself (e.g., the result of JSON.stringify becomes JSON.parse) but the reconstructed object is a plain JS object, not an RTCSessionDescription instance. Some browsers accept plain objects; some do not.

Fix: Pass through your signaling channel as a plain object. When calling setRemoteDescription, the spec accepts a plain RTCSessionDescriptionInit dictionary:

This is safe and explicit.
ICE candidates arriving before setRemoteDescription.

Symptom: addIceCandidate throws or candidates are silently dropped; the call never connects despite a successful SDP exchange.

Cause: The remote description is required before ICE candidates can be installed, the browser uses the ICE credentials from the SDP to validate candidates. If your signaling channel is fast (e.g., local WebSocket), candidates can arrive before the answer is processed.

Fix: Queue received candidates and flush the queue after setRemoteDescription completes:
Editing the SDP string by hand.

Symptom: Works in Chrome, breaks in Firefox or Safari. Or: works this week, breaks after a browser update.

Cause: SDP is generated by the browser's codec negotiation engine. The payload type numbers, the attribute ordering, and the specific fmtp parameters are internal details that vary across browsers and versions.

Fix: Do not edit SDP unless you have a specific, well understood reason (e.g., you are building a media server and need to force a codec). If you do munge, test across all target browsers on every update cycle, and treat your munge as owned complexity you must maintain.
Forgetting that onnegotiationneeded fires for every addTrack.

Symptom: You add an audio track, then add a video track, and the call drops or enters a weird state because two renegotiations race each other.

Cause: Each addTrack can fire negotiationneeded, but you cannot overlap offer/answer cycles. The second negotiationneeded while you are in the middle of the first cycle causes a collision.

Fix: The perfect negotiation pattern handles this correctly because makingOffer gates entry into the offerer logic. Do not roll your own sequencing; use the pattern from the workflow section.
Mismatched polite/impolite assignment.

Symptom: Glare: both peers become impolite (or both become polite). Impolite+impolite leads to both dropping each other's offers forever. Polite+polite leads to both rolling back forever.

Fix: Assign roles via your signaling channel at connect time. A simple approach: the peer that receives a "peer joined" event is the polite peer; the one who was already in the room is impolite. Make the assignment once and never change it for the lifetime of the connection.

Terms Used.
SDP (Session Description Protocol), A plain text, line oriented format (RFC 4566) that describes a multimedia session: what media types, which codecs, in which direction, over which transport. In WebRTC, the browser generates and parses SDP for you.
Offer, An SDP document created by one peer announcing its full capabilities. The first step in negotiation.
Answer, An SDP document created by the other peer in response to an offer. The answer must be a valid subset of the offer's capabilities.
createOffer, The RTCPeerConnection method that asks the browser's WebRTC stack to generate an SDP offer reflecting all attached tracks and current browser capabilities.
createAnswer, The RTCPeerConnection method that generates an SDP answer after a remote offer has been installed via setRemoteDescription.
setLocalDescription, Installs an SDP document as this peer's local description and begins ICE candidate gathering. Called with no arguments in the modern form; the browser decides offer vs. answer vs. rollback based on current signalingState.
setRemoteDescription, Installs the remote peer's SDP (offer or answer) into the local RTCPeerConnection. After this call, the browser knows the remote peer's capabilities.
signalingState, A read only string on RTCPeerConnection that tracks where you are in the offer/answer state machine. Values: stable, closed.
line (media section), A line in an SDP blob that begins a media section. Each line names a media type (audio, video, application) and lists payload type numbers., An SDP attribute line that maps a payload type number to a codec name and clock rate (e.g., )., An SDP attribute line carrying codec specific format parameters (e.g., for Opus).
Payload type (PT), A small integer in the RTP stream identifying which codec a packet uses, mapped by rtpmap.
BUNDLE, An SDP attribute  that tells both peers to multiplex all media sections onto a single transport connection, reducing the number of ICE/DTLS handshakes needed.
negotiationneeded event, An event fired by RTCPeerConnection when the state of attached tracks requires a new offer/answer cycle.
Glare, A collision condition where both peers simultaneously send offers. Without a resolution strategy, both state machines get stuck.
Perfect negotiation, A symmetrical pattern for handling glare, where one peer is designated "polite" (yields on collision via rollback) and the other "impolite" (ignores the incoming offer on collision). Both peers run identical code; only the polite boolean differs.
Polite peer, In perfect negotiation, the peer that rolls back its own offer when it receives a colliding offer from the remote side.
Impolite peer, In perfect negotiation, the peer that ignores an incoming offer when it has already sent one.
Rollback, The act of reverting a PeerConnection from back to stable, discarding the in flight local offer. Triggered by calling setLocalDescription without arguments (or with ) in modern browsers.
SDP munging, Manually editing the SDP string before passing it to setLocalDescription or setRemoteDescription. Generally fragile; reserved for advanced use cases with full test coverage across browser targets.

Going Deeper.

Practice: Open two browser tabs on the same machine. Wire them through your L02 signaling server. Run the workflow code with console logging. Copy both SDP blobs into a side by side diff tool, notice that the answer's codec list is a subset of the offer's, and that the / values appear in both (they match within a session, but rotate on renegotiation).

Read: MDN's Establishing a connection: the WebRTC perfect negotiation pattern is the canonical reference and extends the examples here. Mozilla's original perfect negotiation post by Jan Ivar Bruaroey explains the reasoning behind the design.

The next rung: You now know how two peers agree on session parameters. But agreeing on parameters does not mean packets can actually travel between them, most peers are behind NAT, which hides their real IP addresses. L04 (ICE, STUN, TURN, and Why NAT Is the Enemy) explains why "just connect the two browsers" is physically hard, what ICE candidates are, and when your traffic has to be relayed through a TURN server instead of flowing directly.


Part 8. Ice Stun Turn Nat.

ICE, STUN, TURN, and Why NAT Is the Enemy.
The connectivity problem: Browsers behind NAT/firewalls cannot simply dial each other's IP, ICE is the protocol that figures out if and how a direct path exists, and falls back to a relay when it doesn't.

Tier: Intermediate Lesson handle: Configure iceServers with a public STUN server, observe candidate gathering and the selected candidate pair via getStats or, and produce a decision tree mapping NAT scenarios to host vs. reflexive vs. relay outcomes.

Intuition.

Imagine you're trying to mail a letter to someone, but you only know their internal company address, "desk 42, third floor." That address is meaningless to the postal system. The envelope needs a street address visible from the outside world.

That's exactly the problem browsers have. Every device behind a home router or corporate firewall has a private IP address (, ) that is invisible and unreachable from the open internet. When Peer A wants to send media packets to Peer B, it needs B's public facing address, but B itself doesn't always know what that address is. And even when both peers know their own public addresses, the firewall may silently drop incoming packets it didn't expect.

ICE (Interactive Connectivity Establishment) is the protocol that solves this. It exhaustively gathers every possible address by which a peer might be reachable, ships that list to the other side, and then methodically tests every combination until it finds one that actually works. STUN and TURN are the two helper services ICE uses during that process.

The key mental model: ICE does not route packets; it discovers addresses and chooses the best working path. The actual media flows over DTLS/SRTP once a path is chosen.

What's Actually Happening.
NAT and Why It's the Enemy.

Network Address Translation (NAT) was invented to solve IPv4 address exhaustion. A router assigns private IPs to every device on the LAN, and presents a single public IP to the internet. Outbound packets are rewritten with the public IP; replies are rewritten back and routed to the right internal device based on a mapping table the router maintains.

The trouble: that table is built from outbound traffic. If an unexpected packet arrives from the outside, say, a browser on the other side of the world trying to punch through and send media, the router has no mapping for it. It drops the packet silently.

NAT routers implement this table in several ways, and the behavior matters enormously for WebRTC:

The critical row is Symmetric NAT. When your device sends a STUN request to, the router creates a mapping like specifically for that destination. When a different peer then tries to use to reach you, the router does not recognize the destination and drops it, because the mapping was created for stun.example.com, not for this peer. Hole punching fails. You need a relay.

Carrier grade NATs (CGNs) used by mobile networks and many ISPs are almost always symmetric. This is why roughly 15, 20% of real world WebRTC connections end up going through TURN, even in 2026.
Candidates: The Three Addresses ICE Gathers.

An ICE candidate is a potential transport address for a peer. Each candidate has a type:

Host candidate
The device's actual local network address, gathered directly from the OS. Example:

Works when both peers are on the same LAN (rare in production) or when firewalls are wide open. Always gathered first, always present.

Server Reflexive candidate
The device's public facing IP and port, as seen by a STUN server on the open internet. The ICE agent sends a STUN Binding Request to the STUN server; the server echoes back the source address it received the packet from. That reflected address is the srflx candidate. Example:

Works when at least one peer's NAT is cone type (full/address restricted/port restricted) and when the firewall allows outbound UDP.

Relay candidate
An address on a TURN server that will forward all media on the peer's behalf. The ICE agent authenticates with a TURN server, which allocates a port and hands back that address as the relay candidate. Example:

Works always (as long as the TURN server is reachable). The penalty: all media passes through the TURN server's CPU and bandwidth, which is why TURN servers cost money.

There is a fourth type, peer reflexive, which is discovered dynamically during connectivity checks rather than during gathering. If peer A's first connectivity check reaches peer B through a NAT mapping that neither ICE agent anticipated (because trickle ICE sent candidates before all local candidates were collected), B observes A's source address and creates a prflx candidate for it. You'll see prflx candidates in but you don't configure them; they arise automatically.
STUN: Discovering Your Public Address.

STUN (Session Traversal Utilities for NAT), specified in RFC 5389 / RFC 8489, is a simple request response protocol. The client sends a STUN Binding Request over UDP to the STUN server. The server responds with a Binding Response containing the source IP and port it received the request from. That's it.

STUN servers are cheap to run, they do nothing but echo back source addresses. This is why Google, Cloudflare, and others offer free public STUN endpoints. However, STUN alone cannot help when you're behind a symmetric NAT, because the public port the STUN server sees is different from the port your peer will try to reach you on.

A common misconception: STUN establishes a connection. It does not. STUN only tells you your public address. ICE uses that address when constructing the srflx candidate; whether that candidate actually reaches the other peer is determined by the connectivity checks.
TURN: The Relay of Last Resort.

TURN (Traversal Using Relays around NAT), RFC 5766 / RFC 8656, extends STUN with allocation semantics. Instead of just reflecting an address, the TURN server:
Allocates a public UDP (or TCP/TLS) socket on your behalf
Returns that socket's address as the relay candidate
Forwards every packet between you and the other peer

TURN servers require authentication (a username + credential pair), because an open TURN relay is a significant bandwidth resource that would be immediately abused. Credentials are typically generated with short TTLs (check current docs for common HMAC SHA1 credential schemes). Most production teams use a managed TURN service (Twilio, Metered, Cloudflare Calls, etc.) rather than self hosting, because TURN bandwidth is the primary operating cost in a WebRTC deployment.

TURN over TCP and TLS: When firewalls block UDP entirely (common in corporate environments), TURN can operate over TCP and even over TLS on port 443, making it indistinguishable from HTTPS traffic. This is the nuclear fallback, expensive in latency but it gets through almost everything. Specify this with prefix in your server URL.
ICE: The Conductor.

ICE (RFC 8445) runs on top of STUN and TURN. Here is the exact sequence:

Phase 1, Gathering
When RTCPeerConnection is created (or when setLocalDescription is called), the ICE agent begins gathering candidates:
It immediately emits all host candidates from the OS's network interfaces
It sends STUN Binding Requests to each configured STUN server and emits the resulting srflx candidates
It authenticates with each configured TURN server and emits relay candidates

The iceGatheringState property on the RTCPeerConnection transitions: new becomes gathering becomes complete. The icegatheringstatechange event fires on each transition.

Phase 2, Exchange (via Signaling)
As each candidate is gathered, the icecandidate event fires on RTCPeerConnection. With trickle ICE (discussed below), you relay each candidate to the remote peer immediately via your signaling channel. The remote side adds them with.

Phase 3, Connectivity Checks
Once both sides have candidates, ICE builds a checklist: the Cartesian product of local and remote candidates, ordered by priority. Each entry is a candidate pair. The ICE agent sends a STUN Binding Request from the local candidate to the remote candidate. If the remote ICE agent receives it, it responds with a success response, and the pair becomes valid.

ICE prioritizes candidate pairs roughly as: host srflx relay. Within each type, IPv6 is preferred over IPv4 (when present). The first valid pair that succeeds is nominated as the selected candidate pair, and media starts flowing.

Phase 4, Consent Freshening
Once connected, ICE does not stop checking. It periodically sends consent checks (STUN Binding Requests) to confirm the path is still alive. If these go unanswered, the ICE agent declares the connection failed and triggers renegotiation or reconnection. This is why WebRTC connections recover when a laptop moves from Wi Fi to Ethernet, ICE detects the path failure and re gathers.
Trickle ICE.

The naive approach, wait for gathering to complete, then include all candidates in the SDP offer/answer, adds seconds of latency, because STUN and TURN queries take round trip time, and you're blocking the whole handshake on the slowest server response.

Trickle ICE (RFC 8838) decouples candidate gathering from the offer/answer exchange. The SDP is exchanged first (with no candidates embedded), and candidates are relayed to the remote peer as they arrive. This means connectivity checks for host candidates can begin before srflx candidates have even been gathered.

In code:

The remote peer adds each candidate as it arrives:

The event.candidate object you send over signaling is not the raw SDP line, it is a structured RTCIceCandidate with the SDP line as one field among several that tell the remote side which media section this candidate belongs to:

sdpMid and sdpMLineIndex tell addIceCandidate which section (audio, video, or data) the candidate applies to, this matters once a connection has more than one media section, since candidates for the audio transport must not be added against the video transport.

One practical detail: if the remote RTCPeerConnection has not yet called setRemoteDescription, addIceCandidate will fail. The standard pattern is to queue received candidates and flush the queue after setRemoteDescription resolves. Many ICE failure bugs trace back to a missing or incorrect candidate queue.

The Workflow (Copy This).

This procedure lets you observe ICE gathering and the selected candidate pair in a real browser session.

Prerequisites: A browser (Chrome preferred for ), a text editor, a local HTTP server (e.g., or VS Code Live Server), and access to a public STUN server (Google's works for experimentation, do not use it in production without their terms review).

Step 1, Create a minimal RTCPeerConnection with STUN.

Step 2, Serve and open the page.

Step 3, Click "Gather Candidates" and read the output.

You will see output like:

If you see both host and srflx candidates: your STUN server is reachable and you have a cone type NAT. If you only see host candidates: either the STUN server is unreachable or something on your network is blocking UDP to port 3478. If you see no srflx but have relay candidates: your TURN server is running and STUN is blocked.

Step 4, Add TURN credentials to see relay candidates.

If you have a TURN server (e.g., from Metered, Twilio, or a self hosted coturn instance):

You will now also see relay candidates in the output.

Step 5, Inspect the selected candidate pair via getStats.

In a full two peer connection (not just gathering), you can identify the selected pair:

Step 6, Use chrome://webrtc internals for a richer view.
Open in a separate tab before starting your call
Run your WebRTC page and establish a connection
In webrtc internals, expand the RTCPeerConnection entry
Under "ICE candidate grid", look at the Stats Graphs section, specifically the selectedCandidatePair row
Under the "Event Log" tab, you can replay the exact sequence of ICE state transitions

The candidate grid shows each candidate pair as a row, with checkmarks on the pair that was nominated (selected).

Produce the Artifact.

Fill in this decision tree for your specific network scenario. Use the workflow above to determine your candidate types, then trace the path.

Example filled in entry:

Pitfalls.

Pitfall 1: Using a public STUN server in production
Google's is widely used in demos, but it is not offered with any SLA or usage terms for production applications. Under load, public STUN servers may throttle or block your requests. For production, run your own STUN server (coturn is the standard open source implementation) or use a managed service.

Fix: Point iceServers at your own infrastructure in production. STUN is cheap to self host.

Pitfall 2: No TURN server, then wondering why calls fail on mobile
The single most common ICE failure pattern in production: the app works fine in development (both peers on the developer's home/office LAN) but fails for a meaningful fraction of real users on mobile networks. Those networks are behind carrier grade NAT, which is almost always symmetric.

Fix: Always configure at least one TURN server in production. Treat it as mandatory infrastructure, not optional fallback.

Pitfall 3: Forgetting to queue ICE candidates
addIceCandidate throws if called before setRemoteDescription. With trickle ICE, the remote side may send candidates before you've processed the offer. Silently swallowing this error (or worse, calling setRemoteDescription and addIceCandidate in non awaited parallel) is a common source of "works sometimes" bugs.

Fix:

Pitfall 4: Treating as final
ICE can and does transition from connected back to disconnected or failed, when a Wi Fi network changes, when a VPN is toggled, or when consent refreshes time out. Many applications handle the connected event and then do nothing on disconnection, leaving users with a frozen call.

Fix: Listen to iceconnectionstatechange. On disconnected, give it a few seconds (ICE may recover automatically). On failed, trigger (available in modern browsers) or tear down and renegotiate.

Pitfall 5: Confusing STUN gathering success with connection success
Seeing srflx candidates in your gather log does not mean the call will succeed. It means your STUN query worked. The connectivity check, whether the other peer can actually reach that address, is a separate step. You can have srflx candidates and still end up on a relay path because the peer's NAT is symmetric.

Fix: Always read the selected candidate pair from getStats, not just the gathered candidates, to determine the actual path in use.

Pitfall 6: Hardcoding TURN credentials
TURN credentials embedded in client code are extractable by anyone who opens DevTools. They can use your relay server as an open proxy.

Fix: Generate short lived TURN credentials server side on demand (the HMAC SHA1 "time limited" credential scheme described in RFC 8656 Appendix B is the standard approach, check your TURN server's docs for exact implementation). Issue credentials at call setup time with a TTL of minutes to hours, not days.

Pitfall 7: IPv6 host candidates causing unexpected behavior
If both peers have IPv6 addresses (common on modern OSes even at home), ICE will prefer IPv6 host to host paths, which may bypass NAT entirely, or may fail silently if IPv6 routing is misconfigured. This can produce confusing results in testing.

Fix: Be aware of IPv6 in your test environment. In production, ICE handles this automatically. If you see unexpected connectivity failures in test, check whether an IPv6 host candidate is being selected but is on a broken IPv6 path.

Terms Used.
NAT (Network Address Translation): A router technique that maps private IP addresses to a shared public IP, maintaining a port mapping table to route replies back to the right internal device.
Symmetric NAT: A NAT that creates a unique external port mapping for each distinct destination. Makes hole punching impossible; requires TURN relay.
Cone NAT (Full / Address Restricted / Port Restricted): NAT variants that reuse the same external port for all outbound traffic from a given internal source. Hole punching succeeds with varying degrees of constraint.
Carrier Grade NAT (CGN): NAT operated by an ISP or mobile carrier, sitting between customers and the internet. Almost always symmetric; a common reason calls require TURN.
ICE (Interactive Connectivity Establishment): The protocol (RFC 8445) that gathers candidates, exchanges them between peers, runs connectivity checks, and selects the best working path.
ICE candidate: A potential transport address for a peer. Has a type (host, srflx, prflx, relay), IP address, port, and protocol (UDP or TCP).
Host candidate: A candidate derived directly from the device's network interface. Usable on the same LAN; unreachable from the internet when behind NAT.
Server Reflexive candidate: The device's public facing IP/port as observed by a STUN server. Usable across the internet when the NAT is cone type.
Relay candidate: An address on a TURN server that forwards all traffic on the peer's behalf. Always usable; carries bandwidth and latency costs.
Peer Reflexive candidate: A candidate discovered dynamically during connectivity checks, when a peer observes an unexpected source address in an incoming STUN packet.
STUN (Session Traversal Utilities for NAT): A lightweight request response protocol (RFC 5389 / RFC 8489) whose Binding Request/Response tells a client its own public IP and port.
TURN (Traversal Using Relays around NAT): An extension of STUN (RFC 8656) that allocates a relay port on a server, enabling media forwarding when direct paths fail.
ICE checklist: The ordered set of candidate pairs (local no remote) that ICE will test for connectivity, sorted by priority.
Candidate pair: One local candidate combined with one remote candidate, the unit of ICE connectivity testing.
Selected candidate pair: The candidate pair nominated by ICE as the active media path.
Connectivity check: A STUN Binding Request sent from a local candidate to a remote candidate to test reachability.
Trickle ICE (RFC 8838): An optimization where candidates are sent to the remote peer as they are gathered, rather than waiting for gathering to complete, reducing connection setup latency.
ICE gathering state: The phase of candidate collection, new, gathering, or complete. Observable via RTCPeerConnection.iceGatheringState and the icegatheringstatechange event.
ICE connection state: The state of the chosen path, new, checking, connected, completed, failed, disconnected, closed. Observable via RTCPeerConnection.iceConnectionState.
coturn: The most widely deployed open source STUN/TURN server implementation.
iceTransportPolicy: An RTCPeerConnection configuration option. Set to to force all traffic through TURN (useful for privacy or testing); defaults to (try all candidate types).

Going Deeper.

To verify your understanding: Take the decision tree you filled in and test it against a real scenario, open two browser tabs and connect them using a signaling channel (from L02), then read the selected candidate pair. Are the types what you predicted?

RFC reading: RFC 8445 (ICE) and RFC 8656 (TURN) are dense but the introduction sections of each are worth reading, they describe the exact problem the protocol solves in a way that makes the protocol's complexity feel justified rather than arbitrary.

Self hosting TURN: The coturn project has good documentation on the HMAC SHA1 time limited credential scheme. Understanding how credential generation works is prerequisite to understanding the cost model, you pay per relay minute, so limiting credential TTL directly limits abuse exposure.

What comes next, L05: PeerConnection Lifecycle, Tracks, and Data Channels
Now that you understand how two browsers find each other, the next rung focuses on what they do once connected: how tracks (audio/video) and data channels are added to a RTCPeerConnection, how to add or remove them on a live session via RTCRtpSender / RTCRtpReceiver, and the reliability and ordering knobs that make data channels behave like TCP or like UDP depending on your use case.


Part 9. Peerconnection Lifecycle Tracks Data.

PeerConnection Lifecycle, Tracks, and Data Channels.
Own the object, not just the demo: RTCPeerConnection has a full lifecycle you must drive, from construction through renegotiation to clean teardown.

Tier: Intermediate Lesson handle: A working two peer app that streams live video, opens a data channel for chat, performs a mid call replaceTrack (camera and screen), and tears down cleanly with no leaked connections.

Intuition.

Picture a phone call from the 1970s where both people had to physically patch cables at a switchboard. The switchboard does not know what you are about to say, it only knows whether the physical connection is live, idle, or broken. If you want to swap handsets mid call you have to signal the operator. If you want to hang up you have to physically remove both cables.

RTCPeerConnection is that switchboard. It manages three orthogonal state machines simultaneously: the signaling state (are we in the middle of an offer/answer exchange?), the ICE connection state (are the actual network paths alive?), and the overall connection state (the aggregate health rolled up into one property). These state machines run in parallel, fire different events, and must all be healthy before you have a working call.

On top of the switchboard you lay two very different kinds of wire. Tracks are isochronous streams, they model real time audio and video the way a vinyl record models sound. Every sample is time stamped and must arrive within a window; late packets are discarded, not buffered. Data channels are message oriented streams, they model the post. Each message either arrives intact or the delivery service retries until it does (or until you configure it to stop trying). The two wire types share the same DTLS/ICE transport beneath them but are completely different at the application layer.

Most developers copy a demo, get the happy path working, and believe they are done. Then a user's laptop closes and reopens, or they click "share screen," or they join a second room without refreshing, and the app silently leaks connections, fires duplicate events, or plays ghost audio. Understanding the lifecycle is what separates "it works in dev" from "it works in production."

What's Actually Happening.

The Three State Machines.

RTCPeerConnection exposes three distinct status properties, each updated independently.

signalingState tracks the offer/answer exchange. The values form a linear sequence for the caller:

and for the callee:

When signalingState returns to, the negotiation round is complete. Any attempt to call setLocalDescription while you are already partway through an exchange will throw, you must handle glare (two simultaneous offers) explicitly, which is what the perfect negotiation pattern solves (see below).

iceConnectionState tracks the ICE layer specifically. The happy path is:

The failure path branches at disconnected (temporary, may recover) and failed (permanent without ICE restart). completed means ICE has found the best candidate pair and stopped looking for better ones; connected means at least one working pair was found but the agent may still be probing. In practice, listening on connected is sufficient to know you have a working path.

connectionState (the aggregate) rolls up ICE, DTLS, and SCTP into one value. Its states are:

closed is terminal, you cannot reuse a closed RTCPeerConnection. Create a new one.

connectionState is a single state machine, a session is never "connected and failed" at once, only one of these at a time.

The critical operational rule: listen on connectionstatechange for user facing status; listen on iceconnectionstatechange for network diagnostics. They are not the same and they do not transition in lock step.

Tracks and Transceivers.

Before the transceiver model was standardized, WebRTC had addStream (now removed from modern browsers). Today you add individual tracks, and each track is paired with an RTCRtpTransceiver, a wrapper that owns both an RTCRtpSender (outbound) and an RTCRtpReceiver (inbound) for a given media type, and exposes a direction property (sendrecv, sendonly, recvonly, or inactive).

When you call:

the browser creates a transceiver (or reuses an inactive one of the same kind), sets direction to sendrecv, and marks the connection as needing renegotiation, it fires negotiationneeded. You must run a fresh offer/answer cycle to make the other peer aware of the new track.

replaceTrack is the exception to renegotiation. Swapping a camera track for a screen share track through the same sender usually does not require a new offer/answer, because both are video tracks and the codec/resolution parameters were already negotiated. You call it directly on the sender:

Note "usually": if the replacement track has a codec or resolution profile that falls outside the already negotiated parameters, the browser may require renegotiation anyway (the spec says it "should not" require it but allows implementation latitude). Always test cross browser.

Receiving tracks arrives via the track event on the peer connection:

event.track is the MediaStreamTrack. event.streams is the array of MediaStream objects that contain it (often just one). This event fires when the transceiver transitions to a state where media can flow, not necessarily when bytes start arriving. Wire up the srcObject here and let the browser handle buffering.

The Perfect Negotiation Pattern.

The negotiationneeded event fires whenever a local change requires a new offer/answer exchange: you added a track, removed a track, or called addTransceiver. The naive approach, immediately create an offer and send it, breaks when both peers independently add tracks at nearly the same time ("glare"). The perfect negotiation pattern resolves this by assigning one peer the role of polite and the other impolite:
The polite peer will roll back its own pending offer if an offer arrives from the remote.
The impolite peer will reject incoming offers that arrive while it has a pending local offer.

The key detail: with no arguments works in modern browsers, the browser generates the correct offer or answer based on the current signalingState. This replaces the older pattern of manually calling createOffer / createAnswer and is the idiom to use today.

RTCDataChannel: SCTP Over DTLS.

Data channels do not use RTP at all. They run over SCTP (Stream Control Transmission Protocol) which is tunnelled inside the same DTLS connection that protects media. SCTP is a message boundary protocol, unlike TCP's byte stream, each send call corresponds to one delivery unit on the receiver side.

When you open a data channel before the first offer/answer, the browser negotiates an SCTP transport as part of the initial exchange. You can also add a data channel later; it requires renegotiation unless you use in band negotiation with and a shared id (both sides open independently, no extra signaling round trip):

The delivery semantics you choose at creation time are permanent for the channel's lifetime:

maxRetransmits and maxPacketLifeTime are mutually exclusive, setting both throws. Setting either one moves the channel from reliable to partially reliable.

Message size matters. The SCTP layer underneath has a maximum message size exposed via pc.sctp.maxMessageSize. In practice, keep individual messages well under 16 KB to avoid cross browser issues, current implementations differ in how they fragment large messages and Chromium has historically closed the channel silently on oversized sends. For file transfer, chunk manually at the application layer (16 KB chunks are a safe baseline; check current docs for the exact figure your target browsers report).

Data channels have their own readiness state in readyState: connecting, open, closing, closed. Always check or wait for open before sending:

Track vs Data Channel: The Mental Model.

When your data is inherently isochronous, your application is hurt more by a late sample than a missing one, use a track. When your data is event based messages and ordering or reliability matters more than latency, use a data channel.

Graceful Teardown.

Leaving connections open after a user hangs up causes several real problems: the ICE agent keeps sending keepalive packets, any camera/mic permission the browser granted stays active (the light stays on), and the remote peer may not know the call ended.

Correct teardown sequence:
Stop all local tracks so the device lights go out immediately.
Close all data channels explicitly.
Call.
Null out your reference to the RTCPeerConnection.

Do not rely on the browser to garbage collect these resources. Browsers differ in when they stop sending keepalives after a RTCPeerConnection is dereferenced without explicit close. Always call close explicitly.

After, connectionState becomes and the object is inert. The remote peer's iceConnectionState will eventually transition to disconnected and then failed as keepalives stop arriving, there is no TCP FIN equivalent in ICE. If you want the remote to know immediately, send a hangup message over your signaling channel before closing.

The Workflow (copy this).

This is a complete, runnable procedure. Open two browser tabs for the "two peers."

Prerequisites: A local signaling relay from Lesson 2 (any transport), or a simple server sent events server will do. The code below labels the two sides alice and bob and assumes each has a signaling object with and.

Step 1, Set up media and peer connections.

Step 2, Wire up perfect negotiation.

Step 3, Open a data channel.

Step 4, Add replaceTrack for screen share.

Step 5, Monitor connection state.

Step 6, Hang up cleanly.

Produce the Artifact.

Here is the complete integration skeleton. Fill in the signaling transport (WebSocket, SSE, or the relay from Lesson 2) and the HTML boilerplate (, a chat input, and a hang up button).

Run this in two browser tabs. Open the browser console to observe state transitions. Verify:
Both videos appear.
Chat messages arrive in the other tab.
Clicking "Share Screen" replaces the video without renegotiation (no new offer/answer in the console).
Clicking "Hang Up" turns off the camera light and transitions both peers to closed.

Pitfalls.

Pitfall 1: Reusing a closed RTCPeerConnection.
After, the object is inert. Any subsequent call (including addIceCandidate) throws or silently no ops depending on the browser. Fix: always null out pc after closing and construct a fresh one for the next call.

Pitfall 2: Listening on iceConnectionState for user facing status.
iceConnectionState can transiently hit disconnected during a network hiccup and recover without the call dropping. Surfacing that as "call failed" confuses users. Fix: listen on connectionState for user facing UI; use iceConnectionState only for diagnostics.

Pitfall 3: Not waiting for the data channel to open before sending.
If you call while readyState is still, the call throws. Fix: gate sends behind the open event, or check before every send.

Pitfall 4: Sending large messages over a data channel.
SCTP fragmentation behavior differs across browsers and a very large message can close the channel entirely in Chromium. Fix: chunk large payloads at the application layer (safe baseline: stay well under 16 KB per message) and reassemble on the receiver.

Pitfall 5: Creating an offer inside negotiationneeded without glare protection.
Two peers independently adding a track triggers negotiationneeded on both sides simultaneously. Without the perfect negotiation pattern, both create offers, both call setRemoteDescription with the wrong type, and the exchange breaks. Fix: implement perfect negotiation with polite/impolite roles.

Pitfall 6: Forgetting to stop local tracks on hangup.
Calling stops ICE but does not release the microphone or camera. The browser will keep the permission indicator lit and the device hardware active. Fix: always call on every local track before or after.

Pitfall 7: replaceTrack on the wrong sender.
A connection can have multiple senders (audio + video, or multiple video tracks). getSenders returns all of them. Failing to filter by before replaceTrack will swap the wrong track. Fix: filter explicitly by kind or keep a reference to the video sender at addTrack time.

Pitfall 8: Setting both maxRetransmits and maxPacketLifeTime on a data channel.
These options are mutually exclusive in the SCTP specification. Passing both throws a TypeError at channel creation. Fix: pick one or the other depending on whether you want retry count semantics or time bounded semantics.

Pitfall 9: Not handling the track's ended event on a screen share track.
When the user clicks "Stop sharing" in the browser's built in UI, the screen track fires ended, but your application does not automatically revert to the camera. Fix: listen on and call replaceTrack with the camera track inside that handler.

Pitfall 10: Assuming replaceTrack never needs renegotiation.
The spec says replacing a track with one of the same type "should not" require negotiation, but leaves room for browsers to require it when codec parameters change (resolution profile, number of audio channels). Fix: treat replaceTrack as usually no renegotiation, but test cross browser and be prepared for negotiationneeded to fire anyway.

Terms Used.
RTCPeerConnection, The central browser API object. Manages media, ICE, and signaling state for one peer to peer session. Each call leg gets one instance.
signalingState, Tracks where the connection is in the offer/answer exchange. Values: stable, closed.
iceConnectionState, Tracks ICE layer health specifically. Values: new, checking, connected, completed, disconnected, failed, closed.
connectionState, Aggregate health of the full connection (ICE + DTLS + SCTP). Values: new, connecting, connected, disconnected, failed, closed. This is the right property to watch for user facing status.
RTCRtpTransceiver, Represents one m= section in SDP. Owns both an RTCRtpSender and an RTCRtpReceiver and exposes a direction property. Created by addTrack or addTransceiver.
RTCRtpSender, The outbound half of a transceiver. Exposes replaceTrack for swapping the source track without renegotiation.
RTCRtpReceiver, The inbound half of a transceiver. Carries the remote track that arrives via the track event., Adds a local MediaStreamTrack to the connection. Triggers negotiationneeded if the state machine is in stable., Swaps the source track on a sender without requiring a new offer/answer exchange, in most cases. Returns a Promise., Stops the sender from sending. Does not remove the transceiver from the SDP. Marks the connection needing renegotiation.
negotiationneeded, Event fired on RTCPeerConnection when the local state has changed in a way that requires a new offer/answer exchange.
Perfect negotiation, A pattern for handling negotiationneeded and incoming descriptions that eliminates glare (two simultaneous offers) by assigning peers polite/impolite roles with ICE rollback.
Polite peer, In perfect negotiation, the peer that will roll back its own pending offer when an offer arrives from the remote side.
Impolite peer, In perfect negotiation, the peer that rejects incoming offers when it has a pending outgoing offer.
RTCDataChannel, A message oriented bidirectional channel running over SCTP/DTLS. Created by createDataChannel on the caller; received via the datachannel event on the callee.
SCTP (Stream Control Transmission Protocol), The transport protocol underneath data channels. Provides message boundaries, configurable reliability, and multi streaming. Tunnelled inside the same DTLS association as media.
ordered, Data channel option. When true (default), messages are delivered in the order sent. When false, they may arrive out of order.
maxRetransmits, Data channel option. Sets the maximum number of times the SCTP layer will retry a lost message before dropping it. Mutually exclusive with maxPacketLifeTime.
maxPacketLifeTime, Data channel option. Sets the maximum time (ms) the SCTP layer will keep retrying before dropping a message. Mutually exclusive with maxRetransmits.
readyState, Current state of a data channel: connecting, open, closing, closed.
pc.sctp.maxMessageSize, The maximum size in bytes of a single message that can be sent on any data channel for this connection. Exposed via the RTCSctpTransport object.
ICE restart, Re triggering the ICE candidate gathering process for an existing connection, used to recover from failed ICE state when the network path changes. Initiated by creating a new offer with.
Glare, The condition where both peers simultaneously initiate an offer/answer exchange, causing a collision in the signaling state machines.

Going Deeper.

Practice exercises:
Add a cursor position data channel  alongside the chat channel. Observe in DevTools that cursor updates do not block chat messages.
Trigger an ICE restart: connect on WiFi, switch to cellular (or disconnect your network adapter briefly), and call to recover without hanging up.
Add a second video track (PiP of a second camera) mid call and observe that negotiationneeded fires and a new offer/answer exchange completes. Contrast with replaceTrack which does not fire negotiationneeded.

What to read next:
MDN: WebRTC perfect negotiation, the canonical write up with working code.
MDN: RTCDataChannel, full API reference for channel configuration options.
MDN: RTCRtpSender.replaceTrack, spec language on when renegotiation may still be required.
Mozilla: Exploring RTCRtpTransceiver, deep dive into the transceiver model.
Demystifying WebRTC's Data Channel Message Size Limitations (Lennart Grahl), essential reading before building any file transfer feature.

Bridge to Lesson 6, Security: DTLS SRTP and the Trust Model:
You have now driven a live connection through all of its lifecycle stages. The next question a senior engineer must ask is: what exactly is that DTLS handshake protecting, and who validates the certificate? Lesson 6 answers that, closing the gap between "WebRTC is encrypted" (true) and "your users' media is private end to end" (not automatically true, and dependent on your architecture).


Part 10. Security Dtls Srtp.

Security: DTLS SRTP and the Trust Model.
"WebRTC is encrypted" is not the same as "you are safe": the encryption chain is only as strong as the signaling channel that carries its keys.

Tier: Advanced Lesson handle: Trace the DTLS fingerprint from the SDP to the actual handshake in, then write a threat model paragraph explaining what an attacker who controls the signaling server can and cannot do, and how fingerprint verification defends the media path.

Intuition.

Picture a secure courier service. You want to send a confidential letter. The courier company encrypts the package, meaning nobody on the road can open it, but you, the sender, hand the package to the courier at the front desk. If an imposter runs the front desk and accepts your package first, they can open it, read it, re seal it in a new encrypted envelope, and send it along. The delivery driver is perfectly honest. The encryption in transit is unbroken. But you were compromised at the desk.

That is almost exactly the trust model of WebRTC.

The media on the wire is always encrypted. No unencrypted RTP packet is ever sent. This is not optional, configurable, or a best practice, it is enforced by the browser at the protocol level. An eavesdropper on your network cannot read your audio or video frames. That part is genuinely strong.

The weakness lives in the handshake setup, not the encryption itself. Before two peers encrypt anything, they need to agree on keys. They do that through the DTLS handshake. And the DTLS handshake is bootstrapped by a fingerprint that was exchanged over your signaling channel during the offer/answer process covered in Lesson 3. If someone controls that signaling channel, they control whose fingerprint each peer trusts, and they can substitute their own.

Understanding this distinction, robust encryption on the wire, brittle trust in the bootstrap, is the entire lesson.

What's actually happening.

The mandatory encryption stack.

WebRTC mandates two protocols working in concert: DTLS (Datagram TLS) and SRTP (Secure RTP). These are combined through the mechanism defined in RFC 5764, called DTLS SRTP.
SRTP is the encrypted transport for audio and video RTP packets. It provides confidentiality, message authentication, and replay protection for media. You cannot send bare RTP in a WebRTC session, the browser refuses.
DTLS is TLS adapted to run over UDP (because WebRTC runs over UDP, not TCP). Standard TLS assumes reliable, ordered delivery; DTLS adds retransmission and sequencing logic to make TLS work on an unreliable transport.
DTLS SRTP is the combination: a DTLS handshake is run over the UDP path to negotiate and exchange the keying material (master key and salt) that both peers then use to initialize SRTP. The DTLS channel itself is used for the key exchange only; actual media does not flow over DTLS, it flows over SRTP using the negotiated keys.

For data channels, the framing is different: SCTP (the data channel protocol from Lesson 5) runs inside DTLS, so data channel packets are directly DTLS encrypted, not SRTP encrypted.

The DTLS handshake in one paragraph.

When an ICE connection (Lesson 4) becomes ready, the browser immediately begins a DTLS handshake on that UDP path. Like TLS, this handshake negotiates cipher suites, exchanges certificates, and proves possession of the private key corresponding to the certificate. Unlike traditional PKI backed TLS, WebRTC endpoints use self signed certificates. There is no CA chain to verify. Instead, trust is established through the fingerprint mechanism described next. As of 2025, 2026, browsers have migrated to DTLS 1.3 (RFC 9147) by default, which reduces the handshake from two round trips to one and mandates ephemeral key exchange (giving Perfect Forward Secrecy). DTLS 1.0 and 1.1 are deprecated and rejected by modern browsers.

The fingerprint: the load bearing piece.

Every RTCPeerConnection generates a self signed X.509 certificate when it is created. The SHA 256 hash of that certificate, the fingerprint, is embedded in the SDP that the peer sends during the offer/answer exchange. Concretely, you will see a line like this in an SDP body:

When the DTLS handshake completes on the media path, each peer does the following:
Receives the remote peer's DTLS certificate during the handshake.
Computes SHA 256 over that certificate.
Compares the result to the value it received in the remote peer's SDP.
If they match, the identity is verified. If they do not match, the connection is aborted.

This binding, "the certificate that appeared on the wire must match what was announced in SDP", is the entire identity mechanism. There is no other CA, no certificate authority, no out of band trust anchor. The signaling channel is the trust anchor.

Why signaling integrity is therefore load bearing.

Because the fingerprint arrives over the signaling channel, the security of the media path is exactly as strong as the confidentiality and integrity of signaling.

Consider what a man in the middle on signaling can do:
Alice sends her SDP offer (containing her DTLS fingerprint) to the signaling server.
The attacker intercepts it, removes Alice's fingerprint, substitutes their own (Mallory's fingerprint).
The modified SDP is forwarded to Bob, who believes it came from Alice.
Bob connects to Mallory's DTLS endpoint, whose certificate matches the fingerprint in the SDP he saw, so verification passes.
Mallory, having also intercepted Bob's SDP and replaced his fingerprint, does the same toward Alice.
Mallory now sits between Alice and Bob, decrypting both streams and re encrypting toward each party. Alice and Bob each see a valid DTLS handshake. Neither detects anything wrong.

Both DTLS handshakes succeed. The break happened earlier, in an unauthenticated signaling channel.

This is a classical MITM. The encryption worked perfectly; the trust establishment was poisoned.

The defense is simple and non negotiable: always use WSS (WebSocket Secure) or HTTPS for signaling. TLS on the signaling channel means an attacker on the network cannot modify the SDP in transit. Your signaling server must present a valid certificate. This is not belt and suspenders security, it is the load bearing structure.

The WebRTC identity provider (IdP): an advanced option.

RFC 8827 describes an additional mechanism: a third party Identity Provider that can cryptographically vouch for the binding between a user identity (e.g., an email address) and a DTLS fingerprint. This goes beyond "the channel was not intercepted" to "I can prove this fingerprint belongs to alice@example.com." In practice, IdP integration is rarely used in production systems today, most applications rely on application level authentication (the user logs in, the server knows who they are, the server is trusted not to substitute fingerprints). But you should know it exists for contexts where the signaling server itself must be untrusted.

P2P encryption versus server terminated encryption.

When Alice and Bob connect peer to peer, the DTLS handshake runs between their two browsers. Mallory's server is never in the picture. The encryption is genuinely end to end: only Alice's and Bob's browsers ever see unencrypted media.

The moment you introduce a media server, an SFU, MCU, or recording server (covered in Lessons 7 and 10), this property is lost. The server terminates the DTLS SRTP session. Alice's browser encrypts media toward the server's DTLS endpoint. The server decrypts it, then re encrypts it toward Bob's DTLS endpoint. The server sees plaintext audio and video frames. DTLS SRTP is intact in both legs, but the call is not end to end encrypted: the server is a trusted decryption point.

This is not a flaw. It is the necessary design for a system that needs to route, mix, record, or adapt media server side. But it is critical that you understand it, because "we use WebRTC, which is encrypted" is not sufficient assurance in contexts where the server operator must also be outside the trust boundary, healthcare, legal, financial, or other confidential scenarios.

True E2EE through an SFU: Insertable Streams and SFrame.

If you need end to end encryption that survives a media server, you need an additional encryption layer that the server cannot touch.

The browser API for this is RTCRtpScriptTransform (the stable successor to the original experimental Insertable Streams API, now supported in Chrome, Edge, and with Firefox catching up, check current browser compatibility tables). It gives you a transform stream that intercepts encoded media frames, after they have been compressed by the codec but before SRTP encryption, and lets you apply arbitrary transforms.

SFrame (RFC 9143, published 2022) is the purpose built standard for this layer. It adds a small header to the encoded frame, then encrypts the frame payload with AES 256 GCM using a key shared only among call participants (never held by the server). The encrypted SFrame payload is handed to SRTP as opaque data; SRTP wraps it in its normal transport encryption. On the receive side, SRTP is stripped, then SFrame is decrypted using the shared key.

The SFU forwards the frames without ever being able to decrypt the SFrame payload. It can still perform congestion control, jitter buffering, and simulcast layer selection based on the SFrame header and unencrypted RTP metadata, it just cannot see the content.

Key distribution for SFrame (deciding how participants securely share a per call key without the server learning it) is a separate problem, typically solved with a Messaging Layer Security (MLS) group key protocol, which is outside the scope of this lesson but worth knowing exists.

The practical situation as of 2026: RTCRtpScriptTransform is production ready in Chrome and Edge; Firefox support is stabilizing; Safari support lags. AES 256 GCM is hardware accelerated (AES NI) on most modern CPUs, keeping overhead low. The primary deployment cost is key management, not encryption performance.

The workflow (copy this).

This procedure lets you trace the fingerprint from SDP through the DTLS handshake with real browser tooling.

What you need: Chrome or Edge, a working two peer WebRTC session (your own demo from Lessons 2, 5, or any WebRTC site you control with browser DevTools access).
Open in a new tab before initiating the call. This page captures all RTCPeerConnection activity in real time.
Initiate the call in another tab. As soon as the offer is created, will show an entry for the PeerConnection.
Click on the PeerConnection entry and find the "setLocalDescription" call in the event log. Click "SDP" to expand it. Locate the line and copy the hex value.
Find the "setRemoteDescription" call and copy the remote peer's fingerprint from that SDP as well.
Scroll to the "Stats" section in. Look for a RTCTransport stats row. It will report:
dtlsState: should be connected
dtlsRole: either client or server (whichever role this peer took)
localCertificateId and remoteCertificateId
Click the remoteCertificateId link (if your Chrome version exposes it) to see the certificate details including the fingerprint. Compare it byte by byte against the fingerprint you captured from the remote SDP in step 4. They must be identical.
If you have Wireshark with a DTLS dissector, you can also capture the UDP packets and observe the DTLS Certificate message in the handshake, confirming the same DER encoded certificate appears on the wire.
(Optional) Force a mismatch for learning. In your JavaScript, after creating the RTCPeerConnection but before calling setRemoteDescription, manually modify the remote SDP string to corrupt one character of the fingerprint hex. Observe that the DTLS handshake fails and dtlsState transitions to failed. The browser logs a security error.

Produce the artifact.

Fill in this threat model template. Write it as a paragraph you could include in a security design document.

Threat model: WebRTC call security (P2P with signaling server)

Context: Two browser clients, Alice and Bob, conduct a video call. Signaling is handled by your server technology, e.g., a WebSocket relay you operate. No media server; traffic flows peer to peer after ICE completes.

What the attacker can do if signaling runs over plain WebSocket (ws://):
An attacker with access to the network path between Alice and the signaling server can intercept Alice's SDP offer, replace her attribute with a fingerprint for a certificate the attacker controls, and forward the modified SDP to Bob. Bob, receiving a fingerprint that matches the attacker's DTLS endpoint, will successfully complete a DTLS handshake with the attacker rather than Alice. The attacker performs the same substitution on Bob's answer toward Alice. Both DTLS handshakes complete without error from each peer's perspective. The attacker decrypts and re encrypts all media. Neither Alice nor Bob observes a connection failure.

What the attacker cannot do once signaling runs over WSS (HTTPS/TLS):
An attacker on the network path can observe that a connection is occurring and can record the encrypted SDP blobs, but cannot modify them without the TLS session key. Alice and Bob's fingerprints arrive at each peer as sent. When the DTLS handshake completes, each side's locally computed certificate hash matches the fingerprint from SDP, and the connection proceeds. The attacker cannot inject substitute fingerprints, so a DTLS MITM is not feasible. Media is encrypted peer to peer; the server operator never sees unencrypted frames.

Residual trust boundary:
The signaling server operator is trusted to forward SDP without modification. If the server operator is also the attacker (i.e., the threat model requires the server to be untrusted), WSS is not sufficient. In that case, true end to end encryption via RTCRtpScriptTransform / SFrame is required, with keys established through a mechanism independent of the server (e.g., a pre shared key, out of band verification, or MLS group key agreement).

Fill in the bracketed fields, and add a line noting whether your signaling server is operated by you, a third party, or is multi tenant. That single sentence defines the residual threat boundary.

Pitfalls.

Pitfall 1: "We use WebRTC, so we're encrypted" in a compliance context

The fix: Encrypt ≠ end to end encrypted when a media server is involved. WebRTC mandates DTLS SRTP on each hop, but the server at the hop boundary decrypts and re encrypts. Explicitly name who your trusted decryption points are in any compliance document. For a recording server, the server must decrypt; that is unavoidable and must be documented.

Pitfall 2: Running signaling over plain WebSocket in development and shipping it

The fix: Use WSS from day one, not just in production but in staging and any environment where the signaling server is reachable over a network (i.e., not localhost). The habit of in development normalizes insecure signaling. A production push that forgets to flip the scheme is a real class of incident.

Pitfall 3: Assuming means security is intact

The fix: dtlsState tells you the DTLS handshake completed. It does not tell you whose certificate was used. If fingerprints were swapped by a MITM before reaching the browser, DTLS will still complete successfully, against the wrong peer. Fingerprint integrity is guaranteed by the signaling channel's TLS, not by the DTLS handshake itself.

Pitfall 4: Treating localhost as safe for fingerprint integrity

The fix: localhost is genuinely safe for fingerprint integrity because there is no network path to attack. But as soon as the signaling URL is a hostname or IP (even on a LAN), the threat model changes. The development to staging boundary is where this bites most teams.

Pitfall 5: Believing SFrame / Insertable Streams is universally supported

The fix: As of mid 2026, RTCRtpScriptTransform is fully supported in Chrome and Edge, stabilizing in Firefox, and limited in Safari. Always check current MDN compatibility tables before committing to an E2EE architecture that depends on it. For a Safari inclusive deployment, evaluate fallback strategies or accept the limitation explicitly.

Pitfall 6: Conflating data channel security with media security

The fix: Media (audio/video) is encrypted with SRTP keyed by DTLS. Data channels run SCTP inside DTLS directly, there is no SRTP layer. Both are secure. The distinction matters when you are reading stats or debugging connection failures: a media transport failure and a data channel failure have different diagnostic paths even though both use DTLS.

Pitfall 7: Ignoring DTLS version negotiation with media servers

The fix: Your media server must negotiate DTLS 1.3 with clients that support it, and must not silently fall back to deprecated DTLS 1.0/1.1. Browsers now reject deprecated versions. If your media server's WebRTC library is old, it may offer only DTLS 1.2 or lower, causing handshake failures or, worse, negotiating a weaker version than the client would prefer. Keep your server side libwebrtc or equivalent up to date.

Terms used.
DTLS (Datagram TLS): TLS adapted for UDP, adding retransmission and sequencing. WebRTC uses it to exchange keying material for SRTP and to encrypt data channels directly.
SRTP (Secure RTP): The encrypted transport for WebRTC audio and video. Provides confidentiality, authentication, and replay protection. Cannot be disabled in browser WebRTC.
DTLS SRTP: The protocol defined in RFC 5764 that uses a DTLS handshake to establish the master key and salt used to initialize SRTP.
Self signed certificate: An X.509 certificate signed by its own private key, with no CA chain. WebRTC endpoints use these because identity is established via fingerprints, not a CA hierarchy.
Fingerprint: The SHA 256 hash of a peer's DTLS certificate. Embedded in SDP as. The binding between signaling identity and the media layer key.
MITM (man in the middle): An attacker who sits between two communicating parties, intercepting and potentially modifying messages. The primary threat that signaling TLS and fingerprint verification are designed to prevent.
End to end encryption (E2EE): A property where only the communicating endpoints can decrypt the content. Satisfied by plain P2P WebRTC. Broken when a media server terminates and re initiates DTLS SRTP.
RTCRtpScriptTransform: The W3C API (stable successor to experimental Insertable Streams) that gives JavaScript access to encoded media frames before SRTP encryption, enabling application layer E2EE.
SFrame (RFC 9143): A standardized per frame encryption protocol designed to be applied before SRTP, enabling E2EE through SFUs. Encrypts the encoded frame payload with AES 256 GCM.
IdP (Identity Provider): An optional third party service (RFC 8827) that can cryptographically bind a user identity to a DTLS fingerprint, enabling verified identity assertions beyond signaling channel trust.
Perfect Forward Secrecy (PFS): A property of key exchange protocols where compromise of a long term key does not expose past session keys. DTLS 1.3 mandates ephemeral key exchange, providing PFS.
dtlsState: An RTCTransport attribute and stats field reporting the current state of the DTLS handshake: new, connecting, connected, closed, or failed.
SCTP (Stream Control Transmission Protocol): The transport protocol underlying WebRTC data channels. Tunneled inside DTLS, providing reliability options and multi stream delivery.
MLS (Messaging Layer Security): An IETF protocol (RFC 9420) for scalable end to end group key distribution. Relevant to WebRTC E2EE as the key management layer that SFrame itself does not define.

Going deeper.

Read:
RFC 8827 (WebRTC Security Architecture), the canonical statement of the trust model. Sections 5, 7 are directly relevant to this lesson.
RFC 5764, the DTLS SRTP protocol definition.
RFC 9143, the SFrame specification.
"WebRTC for the Curious," Chapter 4 (Securing), free online, written by libwebrtc contributors, technically precise.
The W3C RTCRtpScriptTransform specification, for current API shape and browser status.

Practice:
Instrument your Lesson 5 demo to log the from both SDPs and verify they match what reports for remoteCertificateId. Write the threat model paragraph using the template above.
Try the fingerprint corruption exercise from The Workflow step 8 to observe DTLS failure directly.
Read the RTCTransport stats object in JavaScript using and print dtlsState, localCertificateId, and remoteCertificateId.

Bridge to the next rung: Now that you understand why P2P encryption is strong but bounded by the signaling trust model, you are ready to ask the scaling question. Two peers exchanging N tracks works, but what happens when N peers each need to receive from every other peer? Lesson 7, Mesh vs SFU vs MCU, examines exactly that collapse, and the SFU topology that solves it. The media server terminates DTLS trade off you just learned is the reason SFU E2EE requires SFrame rather than the underlying WebRTC encryption layer.


Part 11. Mesh Sfu Mcu Topology.

Mesh vs SFU vs MCU: Why P2P Doesn't Scale.
The architect's pivot point: Computing why mesh collapses, how an SFU's "upload once, forward many" model fixes it, and where MCU earns its CPU bill, so you arrive at a topology choice you can defend instead of one you cargo culted.

Tier: Advanced Lesson handle: Produce a topology decision matrix and back of envelope bandwidth math for 2, 5, and 50 participants under mesh vs SFU vs MCU, and defend in writing the participant count at which you would abandon mesh for an SFU.

Intuition.

Imagine you're at a dinner party and everyone at the table wants to talk to everyone else simultaneously. With two people it's simple: you face each other and converse. Add a third person and you manage three bilateral conversations. Add a fifth person, and suddenly everyone is shouting across the table directly at every other person at the same time, at full volume, sustaining four separate conversations concurrently. By the time you reach ten people, the table is pandemonium, not because any one person's voice is louder, but because every single person must project to nine others simultaneously while also listening to nine separate voices. Your throat gives out. Your ears give out. The party collapses.

That is mesh topology in a video call. Every participant maintains a direct peer connection to every other participant, sending their camera and microphone stream over each one. It is the purest expression of WebRTC's peer to peer design, and it is exactly why that design does not survive a group larger than a dinner party sidebar.

The SFU is the arrival of a professional conference moderator with a PA system: everyone talks into one microphone, the moderator routes audio to whoever needs to hear it, and your throat only has to project once regardless of room size. The MCU is a TV studio director who takes everyone's feeds, cuts them together into a single composite frame, and hands every viewer one channel, cheap on the viewer's end, but the studio burns serious CPU mixing and encoding in real time.

Understanding these three topologies at a mechanical level, not just their names, but the exact resource consumption they generate at each participant count, is the skill that separates engineers who copy a conference demo from architects who can say, with numbers behind them, when to change the structure of a system.

Mesh's edge count grows with the square of participants; SFU and MCU both collapse every peer down to one connection, but only MCU collapses the stream count too.

What's actually happening.

Mesh: the combinatorial trap.

In a full mesh, every peer holds RTCPeerConnection instances, where N is the total participant count. Each connection carries at minimum one video track and one audio track in each direction.

Connections count:

For N = 2: 1 connection. For N = 5: 10 connections. For N = 10: 45 connections. For N = 50: 1,225 connections.

Per participant bandwidth:

Each peer must upload its stream to every other participant, and download a stream from every other participant. If a single stream costs B bandwidth (combined audio + video):

The uplink figure is the killer. Most consumer internet connections are asymmetric: download capacity is 5, 10 no higher than upload capacity. A participant on a 10 Mbps upload connection sending 1 Mbps video per stream hits the ceiling at N = 11. Even at 500 kbps per stream they cap out around N = 21, and that assumes their CPU can handle encoding to that many simultaneous connections, which it cannot comfortably do past 4, 6.

CPU at the sender:

WebRTC uses software (or hardware accelerated) codec pipelines. Encoding one stream is cheap. Encoding the same media into N 1 simultaneous connections is not linear, the browser still has to manage N 1 separate RTCP feedback loops, loss recovery states, and congestion control algorithms. In practice, Chrome and Firefox begin to exhibit frame drop and quality degradation past 4, 5 active peer connections on a typical laptop.

CPU at the receiver:

Each received stream requires a decode pipeline. Ten streams means ten simultaneous software decoders. Even if hardware decoding is available, the browser has to manage layout, compositor pipeline, and display refresh for ten separate video elements simultaneously. The receiving end degrades at roughly the same participant count as the sending end.

Connections are not free:

Every RTCPeerConnection requires ICE, DTLS, and SRTP setup (covered in L04 and L06). In a 10 person mesh, each new joiner must complete 9 DTLS handshakes. Reconnection events cascade: if a peer's IP changes, all N 1 connections for that peer restart ICE simultaneously. The signaling load scales quadratically too: adding the 10th participant requires broadcasting 9 new offer/answer exchanges.

SFU: upload once, forward many.

A Selective Forwarding Unit is a media server that receives exactly one inbound stream per participant and forwards packet copies to all other participants. The key word is forwards: the SFU operates at the RTP packet level, below the codec. It does not decode or re encode. It reads the RTP header, decides which subscriber should receive this packet, copies the payload, and sends it. This is a fundamentally cheaper operation than transcoding.

Per participant bandwidth:

The uplink is now constant. Upload bandwidth pressure is eliminated. A participant on a 1 Mbps upload sends 1 Mbps whether the room has 5 people or 500. Downlink still scales with N, but download capacity is generally much larger and can be managed with simulcast and adaptive bitrate (more on that in L08).

Server bandwidth:

The SFU now bears the forwarding cost. For N participants each uploading at B:

For 50 participants at 1 Mbps each: SFU inbound = 50 Mbps, SFU outbound = 50 no 49 = 2,450 Mbps in the naïve case. In practice, SFUs use subscriber aware forwarding, a participant paused, a tile minimized, or a browser with bandwidth constraints won't receive the full quality stream, and the real outbound is much lower. But the order of magnitude makes clear that server egress bandwidth is the SFU's cost center.

Server CPU:

Because the SFU does not transcode, it handles streams as opaque byte sequences after header inspection. CPU usage is dominated by I/O, not compute. A single modern server core can forward hundreds of streams simultaneously. This is why SFU instances are comparatively cheap: they are I/O bound, not CPU bound, and horizontal scaling is straightforward.

Layout control stays at the client:

Because each participant's stream arrives as a separate track, every subscriber can independently decide which streams to render, in what size, in what layout. The client owns the grid. This is both a feature (full flexibility) and a cost (client CPU must decode and render N 1 streams).

MCU: composite on the server.

A Multipoint Control Unit receives all participant streams, decodes them, mixes the audio and composites the video into a single output frame, then re encodes and sends that composite to each subscriber. Every subscriber receives exactly one stream, one video track, one mixed audio track, regardless of how many people are in the room.

Per participant bandwidth:

From the client's perspective, an MCU is indistinguishable from a 1:1 call in terms of bandwidth and CPU. Download is constant. This makes MCU uniquely valuable for thin or constrained clients: old hardware, mobile devices on cellular, set top boxes, or telephony endpoints that speak only a single codec.

Server CPU:

The MCU pays for the client savings in full. It must decode every participant's video and audio stream, run a compositor (choosing whose video occupies which tile, cropping, scaling), encode the composite at potentially multiple output resolutions, and send it. Decoding is the cheaper half; encoding a composite in real time at 30fps is expensive. Add more participants and you add more decode pipelines; the compositor and encoder workload also grows. CPU cost per concurrent room scales roughly with the number of active speakers times the output resolution.

This is why MCU infrastructure is expensive to run and why commercial MCU services charge a premium. A room of 10 people with an MCU requires roughly the CPU of encoding 10 simultaneous video streams plus mixing, where an SFU for the same room requires the CPU of routing 90 RTP packet streams.

What the server controls:

Because the MCU decodes and re encodes, the server author decides the layout. The canonical experience is a "Hollywood Squares" grid or an "active speaker large + thumbnails" layout baked into the composite. Clients cannot individually reorder the grid unless the MCU provides a per user layout configuration API. This is a constraint in general purpose meeting software and an asset in narrow use cases like interactive TV, live production mixing, or telephony bridging where you want every endpoint to see exactly the same thing.

MCU and end to end encryption:

Because the MCU decodes and re encodes, it must hold the encryption keys and see plaintext media. This is an important security implication. An SFU forwards encrypted RTP packets opaquely, with the right key management, clients can maintain end to end encryption even through an SFU (as with MLS based keying). With an MCU, end to end encryption is structurally broken: the server is a decrypt and re encrypt hop. If your threat model includes the media server as an untrusted party, MCU is off the table. (The security chain was covered in L06.)

The workflow (copy this).

This procedure walks you through auditing a topology choice for a new feature or product decision.

1. Fix your participant range.

Before evaluating topologies, lock in three numbers: the minimum useful room size (often 2), the expected common case (e.g., 5, 15 for a team standup), and the maximum you must support (e.g., 50 for a webinar). You cannot evaluate tradeoffs without these.

2. Compute mesh bandwidth per participant.

Using your expected common case N and a per stream bandwidth estimate B (a typical video call uses roughly 300, 800 kbps for video + audio combined; check your target codec and resolution):

If uplink per participant exceeds 1.5 Mbps for your common case, mesh will fail a meaningful fraction of users on typical residential or cellular connections. If N = 5 at typical quality settings, this threshold is crossed.

3. Identify your CPU constraint.

For mesh: look up how many simultaneous RTCPeerConnections a modern browser handles before frame drop is observed in your target device tier. Current practical guidance puts this at 4, 6 for mid range laptops and fewer on mobile. (Search current browser bug trackers and WebRTC benchmarks for up to date numbers, this shifts with browser versions.)

For SFU: identify how many simultaneous video tracks a client must decode and render. If the room has 50 people but only 9 are visible in the active viewport, the SFU can send only 9 streams. Client decode load is bounded by what's rendered, not by room size.

For MCU: client CPU is constant regardless of N; only server CPU scales.

4. Map the choice to the matrix.

Fill in the topology decision matrix (see "Produce the artifact" below) using the numbers from steps 2 and 3 for your specific scenario.

5. Identify disqualifying constraints.

Run through these filters in order:
End to end encryption required? MCU is out. Consider SFU with per frame AEAD.
Thin clients (old hardware, mobile only, telephony)? MCU's constant download advantage may justify its cost.
Zero server budget? Mesh only, accepting the participant cap.
Flexible per user layout required? MCU's server composite layout is inflexible. SFU wins.
Recording required? Both SFU and MCU can record server side; mesh requires one peer to record and upload, which is fragile.

6. State your inflection point in writing.

Write one or two sentences of the form: "We will use mesh for rooms up to N participants, because bandwidth/CPU reasoning. Above N participants we will transition to SFU because specific threshold and reason." This is your architecture decision record for the topology choice.

Produce the artifact.

Back of envelope bandwidth math.

Assumptions for this table:
Per stream bandwidth B = 800 kbps (one participant's combined audio + video, typical 720p H.264 at medium quality)
SFU downlink savings: all N 1 streams received (no simulcast/adaptive optimization, worst case)
MCU: client always sends and receives exactly B regardless of N
"Server BW" for SFU is inbound + outbound in the worst case; real deployments use adaptive forwarding to reduce outbound significantly

Reading the table:
At N = 2, all three topologies have roughly equal client side cost. Mesh is strictly better because there is no server cost. This is why 1:1 calls should always be direct P2P.
At N = 5, mesh uplink per participant (3.2 Mbps) already exceeds what many home upload connections can sustain at quality. An SFU cuts uplink to 800 kbps constant.
At N = 50, mesh uplink of 39 Mbps per participant is unreachable for any normal user. Mesh has effectively collapsed. SFU downlink of 39 Mbps is also large, but this is the worst case, simulcast (L08) and subscriber controlled stream selection bring this down dramatically. MCU holds the client cost to one stream, but the server is now decoding 50 streams and re encoding composites in real time.

Topology decision matrix.

Use this as your architecture decision template:

Worked example: a team standup tool.

Scenario: teams of up to 8 people, target 720p at 800 kbps, standard home broadband, flexible grid layout required, no E2E encryption mandate yet but desired later.

Mesh at N = 8:
Uplink per peer: 800 kbps no 7 = 5.6 Mbps. Most home connections have 5, 20 Mbps upload; this is close to or exceeds the ceiling, especially with other household traffic.
Peer connections per client: 7. This is at the edge of what a browser handles without frame drop.
Verdict: marginal at best, will fail a meaningful fraction of users.

SFU at N = 8:
Uplink per peer: 800 kbps constant. Comfortable.
Downlink per peer: 800 kbps no 7 = 5.6 Mbps. Easily within download headroom.
Client decodes 7 simultaneous streams, manageable on a laptop, requires careful optimization on mobile.
Verdict: viable and preferred.

MCU at N = 8:
Client sees 1 stream in each direction. CPU and bandwidth trivial.
Server decodes 8 streams + composes + encodes. Expensive server side.
Layout is server controlled; implementing "spotlight" or dynamic grid requires MCU API support.
E2E encryption architecturally incompatible without client side decryption shim.
Verdict: over engineered and over expensive for this use case. Does not align with the flexible layout requirement.

Decision: Use SFU above N = 3. Below N = 3 (i.e., 1:1 calls), fall back to direct P2P mesh to eliminate server hop latency and cost.

Pitfalls.

Pitfall 1: "WebRTC is P2P so we'll keep it P2P as we scale."

The definition of WebRTC includes support for media servers. RTCPeerConnection was designed to connect to anything that speaks ICE/DTLS/SRTP, including a server side SFU process. Using an SFU is not "breaking" WebRTC; it is the standard production deployment pattern for any room larger than 2, 3 participants. The P2P demo you built with two browser tabs is not a product.

Fix: Architect for SFU from the moment you know rooms will have more than 3 participants. The signaling server you built in L02 already does the hard part; an SFU just becomes the far end of each peer's RTCPeerConnection.

Pitfall 2: Confusing SFU "upload once" with "server cost is zero."

The SFU dramatically reduces client uplink and CPU, but it concentrates egress cost on the server. Egress bandwidth from cloud providers (AWS, GCP, Azure) is priced per gigabyte and can dominate your infrastructure bill in a large deployment. A 50 person room each receiving 50 streams at 800 kbps each is 2 Gbps of server egress, before simulcast optimization. Check current provider pricing; egress cost is the primary operational expense of an SFU deployment.

Fix: Budget egress bandwidth explicitly. Use simulcast and subscriber side stream selection to reduce forwarded data. Self hosted SFUs in colocation may have flatter egress pricing than cloud; evaluate both.

Pitfall 3: Choosing MCU because "the client CPU problem goes away."

Yes, MCU has constant client cost. But for typical group calls, the client CPU savings are not worth the tradeoffs: expensive server infrastructure, server controlled layout, E2E encryption incompatibility, and higher latency from the decode mix encode pipeline. MCU makes sense for specific constrained use cases; it is not a general cost free upgrade from SFU.

Fix: MCU is for: telephony bridge to a SIP/PSTN endpoint that speaks only a single codec, interactive TV or broadcast where all viewers see the same composite, or very constrained legacy hardware that cannot decode more than one stream. For team video, SFU is almost always the right answer.

Pitfall 4: Treating the "mesh is fine up to N = 4, 6" rule as precise.

This is a rule of thumb and a rough one. The actual limit depends on: the user's upload bandwidth (highly variable), the user's device (CPU, hardware codec support), the target resolution and frame rate, the codec in use (VP8, VP9, H.264, AV1 have very different CPU profiles), and the browser version. Someone on a 2019 MacBook Pro on WiFi at 720p will hit a different ceiling than someone on a 2024 gaming PC on gigabit ethernet.

Fix: Run your own benchmarks on your target device tier and target quality settings. Do not copy paste a participant count from a blog post, including this one. Observe CPU and uplink utilization in your own app under load.

Pitfall 5: Forgetting that SFU downlink still scales with N.

The SFU fixes uplink and server CPU but does not make downlink free. In a 50 person all video room, each subscriber still needs to download up to 49 streams. Their browser still needs to decode and render up to 49 video elements. Without simulcast, adaptive quality, or a "show only N tiles" UI strategy, SFU alone does not solve the receive side scaling problem.

Fix: Combine SFU with simulcast (L08). The SFU forwards only the resolution layer appropriate for a given subscriber's bandwidth and tile size. A thumbnail can receive a 100 kbps layer; the dominant speaker tile gets the full 800 kbps layer. This is how production group calls stay smooth on a constrained device.

Pitfall 6: Using an MCU and claiming end to end encryption.

If the MCU decodes and re encodes, it holds plaintext media, regardless of what the transport layer encrypts. DTLS SRTP (L06) encrypts the hop, not the content across hops. An MCU reading your media frames is definitionally not end to end encrypted.

Fix: If E2E encryption is a genuine requirement, use an SFU with a client side keying scheme (e.g., WebRTC Insertable Streams with a key management protocol like MLS). Document this constraint in your architecture decision record. Do not promise E2E encryption to users of an MCU based system.

Terms used.
Mesh (full mesh): A topology where every participant maintains a direct RTCPeerConnection to every other participant. Connection count scales as N(N 1)/2; uplink and CPU scale as N 1 per participant.
SFU (Selective Forwarding Unit): A media server that receives one inbound stream per participant and forwards RTP packet copies to subscribers without decoding or re encoding. Fixes the uplink scaling problem; client downlink and server egress remain proportional to N.
MCU (Multipoint Control Unit): A media server that decodes all participant streams, mixes audio and composites video into a single stream per participant, and re encodes before forwarding. Client bandwidth and CPU are constant (one stream per direction) regardless of N; server CPU is the cost center.
Peer connection count: In a mesh of N participants, the total unique bidirectional connections is N(N 1)/2. Each participant holds N 1 RTCPeerConnection objects.
Uplink: The bandwidth a participant sends outward. In mesh, this scales as B(N 1). In SFU and MCU, this is a constant B.
Downlink: The bandwidth a participant receives. In mesh and SFU (worst case), this scales as B(N 1). In MCU, this is a constant B.
Transcoding: The decode then re encode pipeline that an MCU performs. CPU expensive; required for codec translation and composite layout. Absent in SFU.
Packet forwarding: The SFU's mechanism: read the RTP header, copy the payload, route to subscribers. Operates below the codec layer; does not require decoding.
Composite stream: The single mixed audio and composited video stream that an MCU sends to each subscriber. Contains all participants' media in a server determined layout.
Simulcast: A technique where a sender encodes and sends the same stream at multiple quality levels simultaneously. The SFU selects which layer to forward to each subscriber. Covered in L08.
Egress bandwidth: The data sent out of a server. The SFU's primary operational cost; charged per GB by most cloud providers.
Inflection point: The participant count N at which a lower complexity topology (mesh) becomes unacceptably expensive and the system should switch to the next topology tier (SFU).
Architecture decision record (ADR): A written document capturing a significant architectural choice, its context, the options considered, the decision made, and the rationale. The topology choice is a classic candidate for an ADR.

Going deeper.

Read next:
The bloggeek.me series on WebRTC architecture (search "bloggeek.me webrtc p2p mesh") is one of the most technically grounded public resources on this exact topic. Tsahi Levent Levi has maintained it for over a decade and regularly updates the participant count guidance as hardware and codecs evolve.
The LiveKit documentation  explains the internals of a production SFU and is a concrete reference for how forwarding, simulcast layers, and subscriber management work in code.
The mediasoup documentation and architecture overview  goes deep on the RTP router model and is useful if you plan to operate a self hosted SFU.
For open source SFU comparison (mediasoup, Janus, LiveKit, Jitsi Videobridge, Pion), webrtc.ventures publishes a regularly updated comparison that tracks current production capabilities, search for their 2026 edition.

Practice:

Run the topology decision matrix for two real products you use: a 1:1 call app (likely mesh), and a team video tool with rooms up to 50 people (likely SFU). Try to identify from their public architecture documentation or job postings which topology they actually use. Note whether their answer matches what the bandwidth math predicts.

Bridge to L08:

You now know why you need an SFU for groups larger than a handful of participants. But knowing the SFU fixes your uplink is only half the story, the receive side still degrades if every subscriber downloads full quality streams from all N 1 peers. L08 (Codecs, Simulcast, and SVC) explains the codec level mechanism that makes the SFU genuinely useful for mixed device, mixed network rooms: the sender uploads once at multiple quality tiers, and the SFU routes the right tier to each subscriber independently. That is the feature that makes group calls actually good, not just structurally functional.


Part 12. Codecs Simulcast Svc.

Codecs, Simulcast, and SVC.
Where naive group video becomes good group video: one publisher feed, every subscriber quality.

Tier: Expert Lesson handle: Enable simulcast on a publisher via addTransceiver / setParameters, confirm the multiple layers in getStats, and write the rule by which an SFU should choose which layer to forward to a given subscriber under network pressure.

Intuition.

Imagine a TV broadcast truck at a stadium. The truck captures one high definition feed. At the headend, engineers split that feed into three outputs: full 1080p for cable subscribers on a fiber connection, 720p for satellite customers with middling link margins, and 360p for mobile viewers on 3G. The broadcaster does not send a separate camera crew for each subscriber tier. The truck records once; the distribution infrastructure takes it from there.

WebRTC simulcast is exactly that truck and headend arrangement, applied to a browser tab.

Without simulcast, a publisher in a group call must upload one video stream, and every subscriber, whether they are on gigabit fiber or a hotel Wi Fi, receives that same stream. If you drop the quality to protect the worst connection, you insult the best one. If you hold quality for the best connection, you destroy the worst one. There is no way out.

With simulcast, the publisher encodes the same camera feed at multiple spatial resolutions simultaneously (say, 1280 no 720, 640 no 360, and 320 no 180) and sends all three as independent RTP streams to the SFU. The SFU receives all three streams. For each subscriber, the SFU reads that subscriber's downstream bandwidth estimate and forwards only the layer that fits. Two subscribers watching the same speaker at the same moment may be receiving completely different quality levels, and neither one knows. This is the "upload once, download many" insight from rung 7, made concrete.

SVC (Scalable Video Coding) is a different lever for the same problem. Instead of three independent RTP streams, the encoder embeds spatial and temporal quality layers inside a single stream using a dependency structure. A base layer is decodable alone; enhancement layers reference the base layer and add fidelity. The SFU can drop enhancement packets before forwarding without asking the encoder for anything new. SVC is more bandwidth efficient on the uplink (one stream, not three) at the cost of requiring codec support, VP9 and AV1 expose it; H.264 does not in any form that mainstream SFUs exploit.

Codecs are the prerequisite for all of this. You cannot use VP9 SVC if the endpoint does not support VP9. You cannot prefer AV1 if Safari does not have a hardware encoder on the device in front of it. Understanding the codec landscape is what lets you make a principled decision about which lever is available to pull in a given deployment.

What's actually happening.

The audio side: Opus.

Opus is the mandated audio codec for WebRTC browsers (RFC 7251 / RFC 7874). Every WebRTC browser endpoint supports it; there is nothing to negotiate. The implementation is worth understanding anyway:
Opus is a hybrid codec that internally chooses between a SILK mode (optimized for speech, descends from Skype's codec) and a CELT mode (optimized for music and low latency), or a hybrid of both, on a per frame basis as input characteristics change. You do not control this; the encoder decides each 20 ms frame.
Bitrate is dynamic. For voice calls, the encoder can run as low as around 6 kbps. Stereo music quality can run to 128 kbps or more. Most conferencing stacks let it float between roughly 20 and 64 kbps depending on network conditions.
DTX (Discontinuous Transmission) is available. When is set in SDP, the encoder suppresses packets during silence, roughly halving average audio bandwidth in a call where participants are not all speaking. DTX only engages in SILK/Hybrid mode; if the content is classified as music, CELT runs continuously.
FEC (Forward Error Correction) is built in. Opus can embed a low bitrate copy of the previous frame in the current packet. If the previous packet is lost, the receiver can conceal it from the embedded copy. This adds a small bandwidth overhead but significantly improves perceptual quality on lossy links.
G.711 (PCMA/PCMU) is still present in the codec list because PSTN gateways require it. For browser to browser calls it is irrelevant; it should be deprioritized or removed via setCodecPreferences.

There is no meaningful audio codec decision to make for browser WebRTC. The decision is in the parameters: bitrate ceiling, DTX, and FEC.

The video side: the codec landscape.

VP8

VP8 is specified as the mandatory video codec for browsers in RFC 7742. Every conformant WebRTC browser supports it. That is VP8's main virtue: guaranteed interoperability. Its compression efficiency is well below what VP9, H.264 High Profile, or AV1 achieves at the same visual quality. For new deployments, VP8 is the fallback floor, not the preferred choice. Its simulcast story is mature; it is the codec that most SFU implementations target first because ubiquity.

H.264 (AVC)

RFC 7742 also mandates that browsers support H.264 Constrained Baseline Profile (level 1.2 minimum, level 1.3 Constrained High recommended). Safari has supported H.264 for much longer than it has supported VP9 or AV1, so H.264 remains the practical interop baseline when you are uncertain what the remote endpoint supports, particularly when one side is a native iOS or macOS application.

The tradeoffs: H.264 hardware encoders are ubiquitous on mobile silicon, so it is the cheapest codec to encode on battery powered devices. Licensing through the MPEG LA patent pool applies if you are transcoding or storing H.264 content on a server (browser to browser exchange is covered by a royalty free browser license). H.264 does not have a usable SVC mode in the WebRTC ecosystem; you get simulcast or you get nothing for adaptive quality.

VP9

VP9 is Google's successor to VP8, open source and royalty free. It delivers roughly 30, 40% better compression than VP8 at the same visual quality. Chrome, Firefox, Edge, and Safari (15+) all support it. As of 2026, VP9 is the default codec in Google Meet and Jitsi for most browser pairs.

The critical advantage for SFU architecture: VP9 supports SVC natively, with a well specified dependency structure that SFUs can exploit. You can configure a VP9 encoder to produce one stream with multiple spatial and temporal layers using the scalabilityMode parameter described below.

AV1

AV1 is the Alliance for Open Media's royalty free next generation codec. It achieves notably better compression than VP9, relevant for high resolution or high frame rate streams, and was designed with SVC as a first class feature across all three dimensions (spatial, temporal, quality). Chrome, Firefox, and Edge support AV1 encoding in WebRTC. Safari decodes AV1 on hardware capable devices (iPhone 15 Pro and newer, M3 Mac and newer as of 2026) but the encoding side in Safari WebRTC is still experimental. For deployments requiring universal browser support without a server side transcoding fallback, AV1 is not yet the safe primary choice; it should be offered as a preference and allowed to negotiate down. Check current compatibility tables before committing AV1 as a hard requirement.

AV1 real time encoding at high resolutions is also computationally expensive. Software AV1 encode at 1080p30 is feasible on a modern desktop but punishing on a mid range laptop or phone without hardware encode acceleration. Verify that your target device fleet can sustain the encoder load before mandating AV1.

Practical codec priority for a 2026 deployment

For a group video conferencing product targeting modern browsers with no mobile native requirement: prefer VP9 first (efficiency, SVC, near universal browser support), VP8 second (guaranteed fallback), H.264 third (Safari interop if needed), AV1 only for subscribers fingerprinted as capable.

For a product with native iOS / macOS clients in the picture: H.264 Constrained Baseline as the safe baseline for cross platform sessions; VP9 or AV1 as an upgrade path for browser to browser pairs.

Always verify current browser support against MDN, caniuse, or the browser release notes before a production decision. The AV1 story in Safari is evolving and may have changed since this was written.

Codec negotiation in SDP.

When createOffer runs, the browser generates an SDP block like this for the video section:

The payload types are listed in the line in preference order: the first number wins if the remote accepts it. The remote's answer will contain a pruned list of only the codecs it accepts, also in preference order.

setCodecPreferences lets you reorder or prune this list before createOffer or createAnswer. You call it on the transceiver, not the connection:

setCodecPreferences must be called before createOffer or createAnswer. It cannot be used to add codecs the browser does not support, only to reorder or remove from the supported set.

Simulcast: three streams from one camera.

Simulcast is configured at the time of transceiver creation by populating the sendEncodings array inside addTransceiver. Each entry in that array corresponds to one RTP encoding layer; it must include a rid (Restriction Identifier) string that uniquely names the layer:

The order matters: layers must be specified from highest to lowest quality (or lowest to highest, depending on browser implementation, but convention is highest first when indexing by rid). The SDP that createOffer generates will include lines for each encoding and an line:

Three separate SSRC streams travel from the publisher to the SFU over the same DTLS SRTP connection. The SFU receives three distinct RTP streams identified by their RID extension header. Each has its own SSRC, its own sequence number space, and its own bitrate. The SFU does not mix or transcode them; it selects and forwards.

A key constraint: you cannot change the number of encoding layers after the offer/answer negotiation completes. setParameters can adjust bitrate, framerate, or active/inactive state of an existing layer, but the structure (number of rid entries) is frozen at negotiation time. To add or remove layers, you must renegotiate.

setParameters for live adjustment:

Always read parameters with getParameters immediately before calling setParameters, and never mutate a stale copy. The spec's validation requires the parameters object to be fresh (it includes a transactionId that expires).

The object getParameters hands back mirrors the sendEncodings array you configured, plus fields the browser fills in itself:

encodings is what you mutate (toggling active, adjusting maxBitrate); transactionId is what the browser checks to reject a stale write.

Verifying simulcast layers in getStats.

When simulcast is active, returns one RTCOutboundRtpStreamStats entry per RTP stream. Each entry has a rid property that maps it back to the encoding name you configured. Look for the bytesSent, framesSent, framesPerSecond, and qualityLimitationReason fields on each:

If simulcast is working you will see three entries for video with distinct rid values. If you only see one, the offer did not successfully include the simulcast lines, usually because the transceiver was created via addTrack (which does not support simulcast) instead of addTransceiver, or because the remote SDP was modified in a way that dropped the line.

The qualityLimitationReason field tells you why a layer is being scaled back: means the encoder is hitting the bitrate ceiling, means the encoder cannot keep up with the frame rate, means no limitation. This is a first order diagnostic for whether your bitrate ceilings are correctly calibrated.

SVC: one stream, layered internally.

Scalable Video Coding embeds the quality hierarchy inside a single encoded stream using codec level dependencies. A VP9 SVC stream with two spatial layers and three temporal layers (denoted S2T3 in the scalability mode nomenclature) is still one SSRC, one sequence number space. The SFU reads the dependency descriptor (a header extension) and can drop packets belonging to higher layers, specifically, it can safely discard any packet that is not in the base spatial layer's keyframe chain, without causing a decoder error at the subscriber.

SVC modes are configured via the scalabilityMode field on each encoding:

Common mode names (defined in the W3C WebRTC SVC spec):
L1T3, 1 spatial layer, 3 temporal layers. Good for temporal only adaptation without resolution change.
L2T3, 2 spatial layers, 3 temporal layers.
L3T3, 3 spatial layers, 3 temporal layers. Full SVC.
S2T1, S3T1, Simulcast modes (the "S" prefix denotes spatially independent streams, i.e. not real SVC).

VP9 supports SVC in Chrome, Firefox, and Edge as of this writing. AV1 has deeper SVC support in the codec itself but browser WebRTC implementations are catching up; check current support before relying on AV1 SVC in production. Safari has limited SVC support, primarily temporal only modes, as of 2026; verify against MDN before including Safari in any SVC dependent quality adaptation path.

SVC vs. simulcast tradeoff in brief:
Simulcast: three independent streams, publisher CPU encodes all three; SFU can switch layers at any time without waiting for a keyframe (because each layer is independently decodable); universal codec support.
SVC: one stream, less publisher uplink bandwidth, lower publisher CPU if the codec's hardware path supports it; the SFU needs to understand the dependency structure to forward sub layers; less consistent browser support, especially in Safari.

For maximum compatibility, deploy simulcast with VP8 or VP9. Offer SVC as an optimization for VP9/AV1 on Chrome/Firefox where support is well established.

The SFU layer selection rule.

The SFU must decide, per subscriber, per keyframe interval, which simulcast layer to forward. The rule has three inputs:
Subscriber available downlink bandwidth, estimated from REMB (Receiver Estimated Maximum Bitrate) feedback and/or TWCC (Transport Wide Congestion Control) probing. The subscriber's receiver sends these RTCP messages back to the SFU; the SFU extracts the estimate.
Actual bitrate of each available layer, measured by the SFU from the incoming RTP streams. A layer sending 800 kbps is only useful to a subscriber whose link can absorb it with headroom.
Layer activity, a layer that the publisher has set to inactive (or that is being throttled to zero by CPU limitation) is not available regardless of subscriber bandwidth.

The forwarding rule, stated as an algorithm:

In practice:
The headroom factor prevents oscillation. Without it, an estimate of exactly 800 kbps causes the SFU to select the medium layer, the medium layer pushes the link to 800 kbps, the estimate dips to 780 kbps, the SFU drops to low, the estimate recovers, and the cycle repeats.
Layer switches require a keyframe at the receiver unless the codec's depacketizer can splice in mid stream (SVC can; simulcast generally cannot). For simulcast, the SFU either requests a keyframe from the publisher (PLI / FIR RTCP message) or waits for the next natural keyframe before committing the switch. Modern SFUs (LiveKit, mediasoup) request a PLI only on up switches; they allow down switches immediately since the subscriber can discard the old layer and start rendering the new lower quality stream from the next intra coded frame.
The SFU maintains per subscriber state: the current forwarded layer, the timestamp of the last switch, and the trend direction of the bandwidth estimate. A hysteresis window (e.g., do not switch up unless the estimate has been stable above the threshold for 2, 3 seconds) prevents thrashing from transient measurements.

The workflow (copy this).

This procedure establishes a simulcast sender, confirms the layers are active in stats, and validates the layer selection rule with a manual bandwidth override. You need a running peer connection with a working signaling channel (built in rungs 2, 3).

Step 1, Replace addTrack with addTransceiver

Do this before calling createOffer.

Step 2, Optionally set codec preference to VP9

Step 3, Complete offer/answer as normal

The SDP your createOffer generates will include and lines. Verify by logging offer.sdp and checking for these lines in the section.

Step 4, Wait for ICE and DTLS to complete, then poll stats

You should see three rows in the table with distinct rid values. If only one row appears, simulcast negotiation failed.

Step 5, Test setParameters layer toggling

Disable the high layer and confirm in getStats that its bytesSent stops climbing.

Step 6, Validate SFU layer selection (if you control the SFU)

Log the REMB/TWCC estimates the SFU receives from each subscriber. Throttle a test subscriber connection (e.g. Chrome DevTools network throttling to 500 kbps) and confirm the SFU switches to the low layer for that subscriber while the other subscriber remains on high.

Produce the artifact.

Artifact A, Simulcast sender initialization (fill in).

Artifact B, Layer selection rule (fill in).

Fill in the headroom check and the fallback expression. The rule should never return null, a subscriber always gets the lowest layer rather than nothing.

Artifact C, Decision table: simulcast vs. SVC.

Pitfalls.

Pitfall 1, Using addTrack instead of addTransceiver

addTrack does not accept sendEncodings. Simulcast must be configured at transceiver creation via addTransceiver. If you call addTrack and then try to add RIDs via setParameters, the browser will reject the parameter change because it cannot change the number of encoding entries after negotiation.

Fix: audit your sender setup and switch to addTransceiver anywhere simulcast is required.

Pitfall 2, Negotiating simulcast against a plain browser peer (not an SFU)

Most consumer WebRTC browser implementations do not forward simulcast; they receive all layers but decode only one. If you set up simulcast between two browsers directly (no SFU), both layers will arrive at the remote peer and the remote will typically decode only the first one it encounters. This wastes publisher uplink and remote CPU.

Fix: simulcast is meaningful only when the receiving end is an SFU that understands multi stream forwarding. In browser to browser calls without an SFU, send a single encoding.

Pitfall 3, Minimum resolution for three layers

The browser's encoder will not downscale below a minimum useful size. For three simulcast layers where the lowest layer is scaled by 4 no, the source resolution must be at least around 640 no 360 for the lowest layer (160 no 90) to be feasible, or at minimum 960 no 540 for the lowest layer to stay at 240 no 135. If the source is 480 no 270, the third layer at 4 no becomes 120 no 67, which many encoders reject or silently disable. As a practical rule, enable three layers only when the source resolution is at least 720p; use two layers for 480p sources.

Fix: check scaleResolutionDownBy values against your actual capture resolution, and consider reducing to two encodings for lower resolution sources.

Pitfall 4, Stale getParameters / setParameters transaction

The spec requires that setParameters be called with the exact object returned by the most recent getParameters call, because the parameters object carries a transactionId that expires. If you save a reference to a parameters object, modify it later, and call setParameters, the call will fail with an InvalidStateError.

Fix: always call getParameters immediately before setParameters, in the same synchronous block:

Pitfall 5, Assuming SVC works in Safari

As of 2026, Safari's WebRTC SVC support is limited to temporal only modes (L1T2, L1T3). Spatial SVC layers (L2T3, L3T3) may be ignored or incorrectly negotiated. Any product feature that depends on spatial SVC must have a simulcast fallback path for Safari subscribers.

Fix: detect Safari (or, better, test for scalabilityMode support on the relevant codec) and use simulcast when SVC is unavailable.

Pitfall 6, Layer thrashing

If the SFU's layer selection algorithm switches layers every second because the bandwidth estimate is hovering near a layer boundary, subscribers see a jarring alternation between 720p and 360p. This is worse perceptually than sticking with 360p.

Fix: introduce hysteresis. Require that the bandwidth estimate be above the layer threshold for at least 2, 3 consecutive seconds before switching up. Allow immediate down switches. This asymmetric hysteresis trades slower quality recovery for a smoother experience during marginal network conditions.

Pitfall 7, Forgetting for H.264 negotiation

H.264 SDP includes a parameter that encodes the profile (Baseline vs. High) and level. A Constrained High Profile offer will not be accepted by a Baseline only decoder, even though both are "H.264." Mismatched values in offer and answer cause the negotiation to either fall back to a lower profile or fail entirely.

Fix: when filtering H.264 codecs via setCodecPreferences, include only the specific profile level id entries you know the remote supports, or leave H.264 in the full codec list and let the browser negotiate it automatically.

Terms used.
Simulcast, A configuration where one WebRTC sender encodes and transmits multiple independent RTP streams of the same source at different resolutions and bitrates, allowing an SFU to forward the most appropriate one to each subscriber.
RID (Restriction Identifier), A per encoding string label  that identifies a simulcast layer in both the SDP and the RTP header extension, enabling the SFU to route each layer independently.
scaleResolutionDownBy, An encoding parameter that tells the browser's encoder to divide the source width and height by the given factor before encoding. A value of 2 produces half width, half height output.
sendEncodings, The array of RTCRtpEncodingParameters objects passed to addTransceiver to configure simulcast (or a single encoding). Each element corresponds to one outgoing RTP stream.
setParameters / getParameters, The RTCRtpSender methods for reading and modifying live encoding parameters (bitrate, active/inactive, framerate cap). Cannot change the structure of the encoding array; only the values within existing entries.
setCodecPreferences, An RTCRtpTransceiver method for reordering or pruning the codec list before offer/answer generation. Must be called before createOffer or createAnswer.
SVC (Scalable Video Coding), A codec level encoding strategy where a single stream contains a base layer decodable alone, plus optional enhancement layers that add fidelity. An SFU can drop enhancement packets to reduce the effective bitrate without requesting a new encode from the publisher.
scalabilityMode, An encoding parameter string (e.g. ) that specifies the SVC configuration: L = number of spatial layers, T = number of temporal layers.
Temporal layer, A frame rate subdivision within an encoded stream. A 30 fps stream with 3 temporal layers can be decoded at 30, 15, or 7.5 fps by discarding progressively more temporal layers.
Spatial layer, A resolution subdivision. A spatial layer stack of allows the SFU to serve subscribers at any of the three resolutions from one publisher stream.
REMB (Receiver Estimated Maximum Bitrate), An RTCP feedback mechanism by which a receiver reports its estimated available downlink bandwidth to the sender (or, in an SFU, to the SFU so it can select the appropriate layer).
TWCC (Transport Wide Congestion Control), A more precise congestion estimation mechanism where the receiver reports per packet arrival timestamps, allowing the sender side algorithm (GCC / SCReAM) to estimate bandwidth and packet loss with higher fidelity than REMB.
PLI (Picture Loss Indication), An RTCP message sent by a receiver (or SFU) requesting that the sender transmit a keyframe immediately. Used when switching simulcast layers to allow the receiver to start decoding the new layer without a full IDR frame in its buffer.
Keyframe (IDR frame), A fully self contained video frame that does not depend on any previously decoded frames. Required as the starting point when switching to a new simulcast layer or recovering from loss.
RTCOutboundRtpStreamStats, The stats entry type that describes one outgoing RTP stream. When simulcast is active, one per RID.
qualityLimitationReason, A field on RTCOutboundRtpStreamStats indicating why the encoder is constrained, or.
DTX (Discontinuous Transmission), An Opus feature that suppresses audio packets during silence to reduce bandwidth.
FEC (Forward Error Correction), A redundancy mechanism (used in Opus audio and optionally in RED for video) where recovery data for a previous packet is embedded in the current one, allowing the receiver to reconstruct a lost packet without a retransmit.

Going deeper.

Read next:
W3C WebRTC SVC Extension, the authoritative reference for scalabilityMode strings, the dependency descriptor header extension, and which codec/mode combinations are valid.
RFC 7742, WebRTC Video Processing and Codec Requirements; the normative source for VP8 and H.264 mandates.
MDN: RTCRtpSender.setParameters, authoritative reference for parameter mutation semantics, transaction ID behavior, and which fields are mutable.
LiveKit blog: An introduction to WebRTC Simulcast, a production oriented walkthrough of simulcast in a real SFU, with layer selection details.
BlogGeek.me: Making sense of getStats, deep dive into WebRTC stats, indispensable for diagnosing simulcast and codec issues in the field.

Practice:
Build a minimal three party page: two publisher tabs (one on a throttled connection) and one subscriber tab. Observe the SFU switching layers in real time from the stats panel.
Compare getStats output for the same video stream with VP8 vs. VP9 codecs. Note the difference in bytesSent over the same 10 second window at the same visual quality, this is your compression efficiency proof.
Implement the hysteresis rule: measure how many layer switches per minute you get before and after adding the 2 second stability window on up switches.

Bridge to rung 9:

You now know how to give every subscriber the quality layer that fits their bandwidth. Rung 9 closes the loop: how does the system know what bandwidth is available, and what happens when that estimate is wrong? Bandwidth estimation (GCC, SCReAM, TWCC), packet loss concealment, FEC, RTX retransmission, and the full congestion control feedback loop are the mechanisms that make the layer selection rule above work on real, variable networks rather than just in a controlled lab.


Part 13. Bandwidth Estimation Resilience.

Bandwidth Estimation and Resilience on Bad Networks.
Surviving the real world: Congestion control, the repair toolkit, and reading the stats that tell you which mechanism is firing.

Tier: Expert Lesson handle: Use network throttling (DevTools or a traffic shaper) to induce loss and delay, capture a getStats timeline, and write up the cause and effect chain you observe, bitrate adaptation, retransmissions, and keyframe requests all visible in the numbers.

Intuition.

Imagine you are filling a bathtub through a garden hose, but someone keeps pinching the hose without warning you. You cannot see the kink, you only notice that the tub is filling more slowly. Your job is to figure out how hard the hose is pinched, adjust how fast you pour, and, when water spills anyway, clean it up before it ruins the floor.

WebRTC's congestion control system is that entire loop: estimating the effective pipe width, driving the encoder to match it, and patching the holes that form when packets drop or arrive out of order. The brilliant and counterintuitive part is that the receiver sees the congestion first, it feels packets arriving late or not at all, but the sender is the one who must turn the encoder down. Closing that feedback loop across an unreliable network, fast enough to matter, is the core engineering problem this lesson is about.

Most developers who have shipped a WebRTC demo have never stressed that loop intentionally. They tested on localhost or a fast office Wi Fi and called it done. The first train commute, hotel conference room, or 4G handoff taught them that "works on my machine" is not a product. This lesson gives you the tools to test the loop on purpose and read what the system is actually doing.

What's Actually Happening.

The congestion control stack.

WebRTC's default congestion controller is Google Congestion Control (GCC). It runs inside the browser's native WebRTC stack (libwebrtc in Chrome and Edge; a compatible implementation in Firefox and Safari) and is not directly configurable by JavaScript, but its inputs and outputs are fully observable through the Stats API.

GCC fuses two independent signals into a single bandwidth estimate:
Delay based estimation (the main channel).

Every RTP packet leaving the sender is timestamped. The receiver records when each packet actually arrived. The difference between the inter send gap and the inter arrival gap is the one way delay variation, also called the inter arrival gradient. When packets that were sent 10 ms apart arrive 15 ms apart, queuing is building somewhere in the network, a queue you are helping to fill.

GCC feeds that gradient into a Kalman filter that tracks the state of the link (underloaded, normal, or overloaded). When overload is detected, the sender is instructed to back off. When things are calm, the estimate drifts upward slowly, a deliberate asymmetry, because the cost of accidentally overwhelming the link is higher than the cost of not using a few extra kilobits.

The mechanism that delivers the arrival timestamps back to the sender is Transport Wide Congestion Control (TWCC), which is a RTCP feedback extension (RFC draft ). TWCC attaches a transport sequence number to every packet regardless of its SSRC, and the receiver sends feedback reports at 50 ms intervals summarizing arrival times for all packets across all streams. This is the reason congestion control in modern WebRTC is much better than in the early REMB era: the sender sees a contiguous sequence instead of per stream fragments, so queue buildup is visible before it becomes loss.
REMB (Receiver Estimated Maximum Bitrate) is the older mechanism, still seen in SDP as. Modern stacks prefer TWCC. You will still see REMB offered in older SFUs as a fallback; if both are negotiated, TWCC wins.
Loss based estimation (the backstop).

If delay is the early warning system, loss is the house already on fire. When packet loss fraction exceeds roughly 10%, GCC's loss based component forces the bitrate down hard regardless of what the delay model says. Below roughly 2%, the loss component allows the bitrate to creep up. Between 2 and 10%, it holds steady. (These thresholds are implementation defined and have evolved over libwebrtc releases, treat them as rough guidance, not constants.)

The rate controller.

The two signals feed a rate controller that outputs a target bitrate. The sender then sets the encoder to encode at or below that target by calling setParameters on the RTCRtpSender:

In practice, browsers drive this automatically, you do not have to poll GCC and call setParameters yourself in a normal peer connection. But when you use an SFU that runs its own bandwidth estimator and sends REMB or TWCC feedback on behalf of subscribers, the SFU is doing exactly this: translating its downstream estimates into RTCP feedback that the sender's encoder controller interprets.

The repair toolkit.

Even with perfect congestion control, packets will drop. Four mechanisms exist to deal with that, each solving a different failure mode:

NACK + RTX (retransmit the missing packet).

When the receiver's RTP stack detects a gap in the sequence number stream, it sends a Negative ACKnowledgement (NACK) RTCP message naming the missing sequence numbers. The sender looks those packets up in its retransmission buffer and sends them again, typically on a dedicated RTX (retransmission) SSRC with its own payload type. The receiver's jitter buffer can then reorder and play out the late arriving original packet.

NACK+RTX is effective for isolated random loss at low to moderate rates. Its weakness: round trip time. On a 200 ms RTT link, a NACK for a packet that dropped arrives at the sender 100 ms after the loss, the retransmission takes another 100 ms to arrive, and the total repair latency is 200 ms. For video that is encoding at 30 fps (one frame every 33 ms), a 200 ms repair may arrive too late to be useful before the jitter buffer's playout deadline. For audio, where the perceptual gap from a single 20 ms packet is brief but jarring, NACK is rarely fast enough, FEC (below) is preferred.

Stats to watch: nackCount on (receiver is asking for retransmissions) and retransmittedPacketsSent on (sender is fulfilling them). A spike in one without the other is a red flag, e.g., NACKs being sent but not fulfilled means the sender's retransmit buffer has already evicted the packet.

PLI / FIR (request a fresh keyframe).

When video decoding goes wrong, not just a missing slice but a lost keyframe or a reference frame so corrupted that subsequent P frames are undecodable, the receiver sends a Picture Loss Indication (PLI) or Full Intra Request (FIR) RTCP message. Both ask the encoder to produce a new I frame (keyframe). The difference: PLI is "I've lost the thread, please send a keyframe when convenient"; FIR is a stronger demand used when the receiver cannot continue without one.

Keyframes are expensive, an I frame for 720p can be 10, 30 no the size of a typical P frame. A high pliCount or firCount in your stats means something upstream is causing repeated decoding failures: probably sustained packet loss, but also possible causes include aggressive bitrate drops that force the encoder to flush its reference structure, simulcast layer switches (which always require a keyframe), or a DTLS renegotiation.

Stats to watch: pliCount and firCount on both (receiver side, how many it sent) and (sender side, how many it received and honored).

FEC (send redundancy proactively).

Forward Error Correction sends repair data alongside the original data so the receiver can reconstruct a lost packet without waiting for a retransmission round trip. Two flavors matter in WebRTC:

Opus in band FEC: The Opus audio encoder encodes the previous frame at a lower bitrate and embeds it inside the current frame's payload. If the current frame is received but the previous one was lost, the receiver can reconstruct an approximation of the lost frame from the redundant copy. This costs roughly 10, 20% additional bitrate and is enabled by default in most browsers. It is transparent, you do not have to negotiate it explicitly, just ensure the SDP parameter is present.

RED (Redundant Encoding and Decoding) for audio: A more explicit wrapper format (RFC 2198) that bundles the current audio frame with one or two previous frames in a single RTP packet. More redundancy than in band FEC, higher overhead, better protection against burst loss.

ULPFEC (Uneven Level Protection FEC) for video: RFC 5109, the sender transmits repair packets that can reconstruct lost media packets. In practice ULPFEC benefits are limited; libwebrtc tends to prefer RTX over ULPFEC for video. ULPFEC overhead can actually hurt performance under congestion because it adds bandwidth that the congestion controller must account for.

The key mental model for FEC vs NACK: FEC buys you time at the cost of bandwidth, NACK buys you time at the cost of latency. On a high bandwidth, high RTT satellite link you favor FEC. On a low latency, loss prone LTE link you favor NACK.

The jitter buffer (absorb arrival variance).

Packets that were sent evenly do not arrive evenly. Router queue fluctuations, CPU interrupts, and Wi Fi contention create arrival bursts and gaps. The jitter buffer (called NetEQ for audio in libwebrtc) holds arriving packets and plays them out on a smooth schedule, absorbing the variance.

The buffer has an adaptive depth. When jitter increases, it grows to avoid underruns (glitches). When jitter decreases, it shrinks to reduce latency. The tradeoff is direct: a deeper jitter buffer sounds smoother but has higher glass to glass latency.

In video, the jitter buffer assembles RTP packets into complete frames before passing them to the decoder. A missing packet that has been NACK'd will be held for in the buffer waiting for the retransmission; if it does not arrive within the playout deadline, the frame is discarded and a PLI may be sent.

Stats to watch: jitter on (arrival variance in seconds; multiply by 1000 for ms) and jitterBufferDelay / jitterBufferEmittedCount on (divide the first by the second to get average buffer depth in seconds).

How simulcast connects to congestion control.

Recall from L08 that simulcast sends multiple spatial or temporal encoding layers from the publisher. The SFU selects which layer to forward to each subscriber independently. This is where congestion control and resilience meet at the architecture level:

When the subscriber's downlink is congested, the SFU's transport detects TWCC feedback showing delay building, the SFU can switch to forwarding a lower simulcast layer. This happens without touching the publisher at all. The subscriber receives a lower resolution or lower framerate stream but the session does not freeze or rebuffer.

Layer switching always requires a keyframe, because the new layer is a different RTP stream with its own reference structure. The SFU will either request a keyframe from the publisher (PLI) or wait for a natural one, depending on its implementation. This is why you see correlated PLI spikes and bitrate drops in stats during network stress, they are not independent events; the SFU is executing a planned degradation.

SVC (Scalable Video Coding, L08) makes this even smoother: since all temporal and spatial layers share the same base stream, switching between them does not require a keyframe, making adaptation nearly seamless.

The Workflow (Copy This).

This procedure induces controlled network degradation, captures WebRTC stats, and maps the numbers to the mechanisms.

Prerequisites.
Two browser tabs open on the same machine (or two machines on the same LAN)
A minimal peer connection with video (the demo from L05 works)
Chrome DevTools (Network throttling) or an OS level traffic shaper
A stats polling loop (code below)

Step 1, Set up the stats poller.

Paste this into the sending tab's console after the connection is established:

On the receiving tab, run the same snippet but include only, that is where NACK, PLI, jitter, and keyframe counts live from the receiver's perspective.

Step 2, Establish a baseline.

Let the call run for 30 seconds on a clean network. Note:
delta per interval becomes current send bitrate
(should be none)
(should be very low on localhost)
(should be zero)
(the CC estimate; Chrome only)

Step 3, Induce packet loss.

In Chrome DevTools becomes Network tab becomes throttle to "Slow 3G" (roughly 400 kbps down, 400 kbps up, 2000 ms latency). Alternatively, on macOS use pfctl or the Network Link Conditioner; on Linux use.

Wait 10, 15 seconds. Then add random packet drop:

Chrome DevTools (as of 2025): DevTools throttling does not expose per packet loss rate directly. Use the Network Link Conditioner preference pane (macOS) or (Linux) for loss injection:

Step 4, Observe adaptation.

Watch the stats log. You should see within 5, 10 seconds:
rate drop (GCC backing off)
flipping to bandwidth
increasing (RTX firing)
increasing on the receiver (it is asking for retransmits)
increasing if loss is severe enough to break the decoder
rising

Step 5, Restore and observe recovery.

Remove the throttle / tc rule. Watch the stats log. GCC's delay based estimator should begin probing upward: you will see bytesSent rate rise in a staircase pattern, the characteristic shape of GCC's AIMD (Additive Increase, Multiplicative Decrease) recovery.

Step 6, Dump and analyze.

Produce the Artifact.

After running the workflow above, fill in this cause and effect template. This is the deliverable that proves you own the congestion control feedback loop:

WebRTC Congestion Experiment Report

Date / environment:

Baseline (first 30 s, clean network):

Degradation phase (throttle / loss applied):

Cause and effect chain I observed:
Example: "When I applied 10% loss and 100ms delay, TWCC feedback began showing increasing inter arrival delay gradients. Within 6 seconds, the outbound bitrate dropped from 1.2 Mbps to 380 kbps (qualityLimitationReason becomes bandwidth). During the same window, nackCount rose by 47, the receiver detected 47 lost packets and requested retransmission. retransmittedPacketsSent rose by 39, meaning 8 requests went unfulfilled (likely packets already evicted from the RTX buffer). Three PLI events fired when the decoder lost a reference frame, each visible as a brief resolution drop before the encoder produced a keyframe. After removing throttle, bitrate recovered to 900 kbps over the next 40 seconds in a staircase pattern consistent with AIMD probe up."

Recovery timeline (seconds from throttle removal to bitrate plateau):

Which mechanism did the most work in your run?
NACK+RTX (isolated loss, low RTT)
PLI/FIR (decoder failure, reference frame loss)
FEC (audio protected without retransmit round trip)
Layer switching (simulcast degradation, only if SFU was present)
GCC rate reduction (sustained congestion, encoder backed off)

Pitfalls.
Testing only on localhost and calling it done.

Mistake: The peer connection works perfectly on 127.0.0.1 because the "network" is a kernel buffer with no queue, no loss, and sub millisecond RTT. GCC's delay based estimator sees zero gradient and never exercises the congestion path.

Fix: Always test with the Network Link Conditioner or adding at minimum 50, 100 ms of artificial RTT and 1, 3% random loss. That mimics a reasonable LTE connection. Test at 300 kbps to simulate weak 3G.
Confusing NACK count with packet loss count.

Mistake: Developers see nackCount rising and think it directly equals packets lost. A single lost packet can trigger multiple NACKs (the receiver retries the request if the retransmission does not arrive within a timeout), so nackCount packetsLost is normal and expected.

Fix: Use packetsLost on for the actual loss count. Use nackCount as a signal of recovery pressure. Compare nackCount to retransmittedPacketsSent to see how many requests were fulfilled.
Treating availableOutgoingBitrate as authoritative.

Mistake: (Chrome only) is GCC's smoothed estimate of the available bandwidth on the selected candidate pair. Developers sometimes read it and wonder why the encoder bitrate is far below it.

Fix: availableOutgoingBitrate is an estimate, not a permission slip. The encoder target will always be set conservatively below the estimate with headroom. There is also a minimum lag: GCC is backward looking, so it reflects what the network was able to carry, not what it can carry right now.
High PLI rate after adding an SFU.

Mistake: You add an SFU between peers and pliCount spikes even on a clean network. You suspect a bug in your signaling.

Fix: Every simulcast layer switch requires a fresh keyframe. If the SFU is aggressively switching layers (common during startup while it calibrates subscriber bandwidth), you will see frequent PLIs. Check whether the SFU has a minimum hold time before switching layers, and whether it is sending unnecessary PLIs on natural keyframe intervals.
Expecting FEC to help under sustained congestion.

Mistake: You enable ULPFEC for video and expect fewer PLIs under network stress, but the call quality actually gets worse.

Fix: FEC adds overhead. Under severe congestion, that overhead makes things worse, you are spending congestion budget on repair packets that might themselves get lost. FEC is most valuable for moderate, random loss at a rate where you have spare bandwidth. Under GCC induced bitrate reduction, the system has already determined there is no spare bandwidth, so additional FEC overhead is counter productive.
Reading stats on one side only.

Mistake: You poll getStats on the sending peer and report "no NACKs, no PLIs." Everything looks fine.

Fix: NACK and PLI counts are most meaningful on the receiving side (where they are generated). On the sending side, nackCount on is the number of NACKs the sender received and acted on, which is a lagging indicator. Pull stats from both sides and correlate by timestamp.
Missing the AIMD probe up after recovery.

Mistake: You remove the throttle, the call recovers, and you declare success. In reality the encoder is still running at the floor bitrate GCC parked it at, and the room of 100 ms jitter GCC added to its estimate will keep it down for longer than the real network requires.

Fix: Wait the full recovery period (often 20, 60 seconds depending on the estimate's floor and the probe step size) before concluding that the bitrate has normalized. Plot the full time series from your stats log.

Terms Used.
GCC (Google Congestion Control): The algorithm built into libwebrtc that fuses delay based and loss based signals to estimate available bandwidth and drive the encoder bitrate.
TWCC (Transport Wide Congestion Control): An RTCP feedback extension that reports arrival times for all packets on a transport (across all SSRCs) back to the sender, giving GCC a global view of queue buildup.
REMB (Receiver Estimated Maximum Bitrate): An older RTCP feedback extension where the receiver computed a bitrate estimate and sent it to the sender. Superseded by TWCC in modern stacks but still seen in older SFUs.
One way delay variation / inter arrival gradient: The difference between the gap at which packets were sent and the gap at which they arrived. A positive trend means a queue is building somewhere, the primary signal for delay based congestion detection.
AIMD (Additive Increase, Multiplicative Decrease): The rate control shape used by GCC: bitrate increases slowly (additive probe up) but decreases sharply on congestion (multiplicative back off).
NACK (Negative ACKnowledgement): An RTCP message from receiver to sender naming sequence numbers of lost packets and requesting retransmission.
RTX (Retransmission): A dedicated SSRC and payload type used to carry retransmitted packets without confusing the primary stream's sequence numbers.
PLI (Picture Loss Indication): An RTCP feedback message asking the sender to produce a new keyframe because the receiver has lost the decoding context.
FIR (Full Intra Request): A stronger keyframe request used when the receiver cannot continue decoding at all without a full I frame.
FEC (Forward Error Correction): Proactive redundancy: sending repair data alongside original data so the receiver can recover a lost packet without a retransmit round trip.
RED (Redundant Encoding and Decoding): RFC 2198 wrapper format that bundles the current audio frame with previous frames for loss resilience.
Opus in band FEC: A feature of the Opus codec  that embeds a compressed copy of the previous audio frame inside the current packet.
ULPFEC (Uneven Level Protection FEC): RFC 5109 video FEC mechanism; in practice often less useful than RTX for video due to overhead under congestion.
Jitter buffer: A receiver side queue (NetEQ for audio; frame assembler for video) that holds arriving packets and plays them out smoothly, absorbing arrival time variance.
NetEQ: Google's adaptive jitter buffer for audio in libwebrtc; can expand, accelerate, or pitch shift audio to maintain smooth playout during network fluctuation.
qualityLimitationReason: A string property on stats (none, bandwidth, cpu, other) indicating why the encoder bitrate is being held below its maximum.
availableOutgoingBitrate: A Chrome specific property on stats reporting GCC's current smoothed bandwidth estimate for the selected candidate pair.
nackCount: On: number of NACKs the receiver has sent. On: number of NACKs the sender has received. Not a direct count of lost packets.
retransmittedPacketsSent: On: cumulative packets the sender has retransmitted via RTX in response to NACKs.
pliCount / firCount: Keyframe request counts. High values indicate repeated decoder failures, a signal of sustained loss or reference structure disruption.
Simulcast layer switching: An SFU action that forwards a different spatial/temporal encoding layer to a subscriber, typically triggered by downstream congestion; always requires a keyframe on the new layer.

Going Deeper.

Read next:
The IETF GCC draft  and the TWCC header extension spec to understand exactly what bits travel in the feedback packets and what the Kalman filter is estimating.
The libwebrtc video stats documentation at, this is the ground truth for what each stat field means in Chromium's implementation.
BlogGeek.me's "Making sense of getStats" for a practical field guide to the full report structure, including how to join the, and reports to get a complete picture.
The Meetecho blog post on bandwidth estimation in Janus for an SFU operator's perspective on running your own downstream bandwidth estimator.

Practice: Run the workflow above on a real mobile device over cellular with the browser's Remote Debugging attached. The numbers you see there, especially the PLI spikes during a handoff, will be qualitatively different from anything you get in a desktop test.

Bridge to L10, Running WebRTC in Production: You now understand the call from the inside: how bandwidth is estimated, how loss is repaired, and how to read the stats that expose what is happening. The final rung zooms out to the operational picture: standing up the TURN relay and SFU that make all of this work at scale, choosing a recording strategy compatible with your security model, and making a defensible build vs buy call for each component of the infrastructure.


Part 14. Production Operations Recording.

Running WebRTC in Production.
The operational reality: shipping a working demo is 5% of the job; owning the infrastructure that keeps it alive for real users is the other 95%.

Tier: Master Lesson handle: Write an architecture and cost brief for a named scenario (e.g. "recorded 30 person webinars, US + EU") choosing topology, sizing TURN and SFU capacity with qualitative cost drivers, specifying a recording approach, and stating the build vs buy recommendation with its reasoning.

Intuition.

Think of your WebRTC system as a long haul airline route. The aircraft (the SFU), the runways (TURN servers), and the air traffic control system (signaling) are three entirely separate things with entirely different cost structures. Most newcomers fixate on the aircraft because it is the most visible. But the runway is where the money goes: relay bandwidth is metered per gigabyte, and you cannot opt out of it for any session where NAT blocks a direct path, which is roughly one in five sessions in practice.

The analogy extends to geography. A passenger flying Sydney to London needs refueling stops whether the airline likes it or not. A WebRTC participant in Sydney connecting to a room hosted in Virginia will experience 200 300 ms of one way latency regardless of how fast your SFU code is, because light through fiber simply takes that long. "Deploy closer to users" is not an optimization, it is a correctness requirement for interactive audio.

And unlike an airline, you are also the safety inspector, the baggage handler, and the flight recorder, you are responsible for encryption, for recording when required, for observability when a call goes wrong, and for the "do we lease or build our own planes?" decision. This lesson covers all of it.

What's Actually Happening.

The TURN Economics Problem.

DTLS SRTP (covered in L6) encrypts media between endpoints, but it says nothing about routing. The ICE negotiation (L4) first tries direct UDP, then STUN reflexive addresses, and finally falls back to TURN relay. In typical deployments across a mixed enterprise and consumer audience:
Roughly 75 80% of sessions succeed with a direct or STUN reflexive path and pay no TURN cost.
Roughly 20 25% of sessions require TURN relay, corporate firewalls blocking UDP, symmetric NATs, and mobile carrier grade NAT are the common culprits.

The sessions that require relay are not randomly distributed. Corporate environments (your largest paying customers) and mobile networks (your highest volume users) have the worst NAT behavior. Expect your TURN percentage to be higher than the industry average if your audience skews either direction.

TURN bandwidth is expensive because it is pure transit: every byte sent by a sender travels to your TURN server and then travels back out to the receiver. For a 1 Mbps video call, 2 Mbps flows through your relay. A 30 person webinar where all participants are relayed could represent 30 no 2 Mbps = 60 Mbps of relay traffic, and that multiplier grows with participant count, not with stream count, since each participant's downlink is separate.

Managed TURN providers bill per gigabyte of relayed data, and rates vary by region, US/EU tend to be cheaper, APAC and LATAM more expensive. Check current pricing from providers like Twilio Network Traversal Service, Xirsys, and Metered.ca before committing to any cost model. The qualitative principle holds regardless: TURN bandwidth, not signaling or compute, is typically the dominant cost line for a WebRTC deployment at scale.

Deploying and Securing coturn.

coturn is the de facto open source TURN server. Running it securely requires non obvious configuration because a misconfigured TURN server becomes a free relay for anyone who can reach your credentials endpoint.

The critical security constraints:
Deny relay to RFC 1918 ranges. Without explicit rules for, and, your TURN server becomes a pivot into your internal network. This class of attack has been exploited in the wild (CVE 2020 26262 and related).
Use time limited credentials. coturn supports HMAC based ephemeral credentials: your signaling server generates a credential with a short TTL (typically 24 hours), signs it with a shared secret, and returns it to the browser. The browser cannot reuse the credential after it expires. Never issue long lived static credentials.
TLS on the control plane, DTLS on the media. Expose the TURN server on port 443 (disguised as HTTPS) for environments where all non 443 UDP is blocked. coturn supports both TCP and UDP on the same port with TLS termination.
Disable the web admin interface in production, or firewall it off entirely. CVE 2026 27624 (an IPv4 mapped IPv6 bypass) and earlier auth inversion bugs have all been fixed in coturn 4.9.0+, but the attack surface shrinks when the admin interface is not reachable.
Keep coturn updated. It is a C codebase with a history of memory safety CVEs. Treat it like OpenSSL: patch promptly.

A minimal but production ready turnserver.conf structure:

Generating ephemeral credentials on your signaling server (Node.js example):

The client receives over your signaling channel and plugs them directly into the RTCPeerConnection iceServers configuration.

Geo Distribution and SFU Cascading.

A single SFU instance in one region is a correctness problem, not just a performance one. Audio at 250 ms one way delay is not video conferencing, it is walkie talkie. The threshold where most users perceive audio as "laggy" is around 150 ms of one way delay, and the propagation time from Sydney to Virginia alone is roughly 180 ms.

The solution is to run SFU nodes near your users. But "near" still requires a way to connect participants across regions without shipping media across the globe.

SFU cascading is the mechanism: each participant connects to the nearest regional SFU, and the regional SFUs establish a "cascade" or "router to router" link between themselves, forwarding only the streams that need to cross regions. Participants in Sydney get Sydney's local audio; the cascade link carries each Sydney participant's outbound stream to Virginia only once, regardless of how many Virginia participants subscribe to it.

Projects like LiveKit implement this as the default cluster behavior using a Redis coordination layer: any node can accept any participant, and the cluster routes internally. Jitsi calls the same concept "Octo." mediasoup requires you to wire the cascade explicitly. The operational implication: with a managed cluster solution like LiveKit, adding a region is an infra concern (deploy a node there, connect it to Redis); with mediasoup, it is also a software concern.

Sizing a regional SFU node: a mediasoup worker running on modern hardware handles roughly 500, 1000 participants depending on video resolution and codec. For a 30 person webinar with 720p video, a single instance is more than sufficient; the constraint becomes network egress (30 outbound 1 Mbps streams = 30 Mbps), not CPU. At 500 person scale you will be CPU limited on transcoding and simulcast selection before you are network limited.

Recording Strategies.

Recording is the decision where your security model most directly constrains your architecture.

Strategy 1: SFU Side Track Recording (Individual Tracks).

The SFU saves each incoming RTP stream to disk (one file per sender). Post processing then muxes and syncs the tracks into a composite file. This is the most compute efficient approach: no additional processes, no headless browsers, no extra network hops. The cost is complexity in post processing, you must synchronize tracks by wall clock timestamps and handle gaps from dropped packets.

Best for: high volume archival where you can afford async post processing latency, and where you do not need a "live" composite.

Strategy 2: Composite Egress (Headless Browser Bot).

The SFU spawns a headless Chromium instance that joins the room as a silent observer. It renders the room's video grid using the same web frontend your users see, and MediaRecorder or FFmpeg captures the output. The result is a composite MP4 with a layout indistinguishable from a screen recording of a real participant's view.

LiveKit's RoomComposite egress works this way. The cost is significant: a headless Chromium instance with GPU rendering is expensive per concurrent recording. At scale you need a pool of recording instances, each consuming 2, 4 CPU cores.

Best for: user facing recordings where layout fidelity matters (webinars, presentations, course content).

Strategy 3: Client Side Recording (MediaRecorder API).

Each participant records their own stream using MediaRecorder in the browser and uploads chunks to object storage. No server processes media at all.

The advantage is zero server cost. The disadvantage is that browser crashes lose in flight recordings, upload reliability depends on the client's network, and you end up with N separate files rather than one composite.

Best for: supplementary backup recording, developer tools, or low budget products where server recording cost is prohibitive.

The E2EE Constraint (Non Negotiable).

If you enable insertable streams E2EE (L6), the SFU forwards opaque encrypted packets it cannot decode. This means:
Server side recording is impossible. The SFU has no access to plaintext media.
Composite egress is impossible. The headless browser cannot decrypt content it was not keyed for.
Only client side recording survives. Each participant's browser holds the key and is the only entity that can record meaningful content.
MCU is categorically incompatible. The MCU must decode to mix; E2EE makes that impossible.

This is not a bug you can engineer around, it is the definition of end to end encryption. If your product has compliance recording requirements (FINRA, HIPAA, call centers) and also has an E2EE requirement, those requirements are in direct conflict and need a product decision, not a technical one.

Observability: What "The Call Broke" Actually Means.

returns a snapshot of the connection's internals. The W3C specification defines a rich set of stat objects, RTCInboundRtpStreamStats, RTCOutboundRtpStreamStats, RTCIceCandidatePairStats, RTCTransportStats, and more, each with dozens of fields. The challenge in production is not access to data but pipeline construction.

The four metrics that matter most:
Packet loss rate (inbound and outbound): Sustained loss above 2 3% degrades audio noticeably; above 5% on video causes visible freezing. Calculate as. This is a differential, not absolute, compute it between two samples.
Round trip time (RTT): Available on. Anything above 300 ms one way (600 ms RTT) makes conversation awkward. Sudden RTT spikes indicate path changes (Wi Fi roaming, mobile handoff).
Available outgoing bandwidth / qualityLimitationReason: returns, or. A persistent value means GCC/REMB (L9) is throttling the sender, the network is congested.
Freeze count and total freeze duration (video): RTCInboundRtpStreamStats.freezeCount and totalFreezesDuration. These are the user visible symptom metrics, they confirm "the call looked bad" rather than suggesting why.

The pipeline architecture:

Key principle: stats must be correlated by session ID and participant ID, not just by time. When a user reports "my call broke at 2:47 PM," you need to pull every stat sample for their connection during that window and see what changed.

Tools like ObserveRTC  and Peermetrics provide pre built SDKs that instrument getStats polling and emit structured events compatible with your backend. Building from scratch is straightforward but tedious.

Alert thresholds to configure (these are starting points; tune to your traffic):
More than 5% of sessions in a 5 minute window requiring TURN relay (spike may indicate STUN endpoint failure)
Session average packet loss above 3%
ICE connection failure rate above 0.5% (signaling or ICE infrastructure problem)
P95 call setup time (offer becomes ice connected) above 5 seconds

Build vs. Buy: The Decision Framework.

The spectrum from fully managed CPaaS to bare metal self hosted is not a binary choice. There are at least four distinct tiers:

CPaaS makes sense when:
Your team has no WebRTC infrastructure experience.
Your call volume is low to moderate (roughly, below 1 million participant minutes per month, where CPaaS per minute rates are competitive with infra + engineering labor).
You need features out of the box: PSTN integration, SIP, AI pipelines, compliance recording.
You are shipping an MVP and time to market matters more than unit economics.

Self hosted makes sense when:
You have crossed a volume threshold where managed per minute pricing exceeds self hosted infra + a headcount allocation to maintain it. At large enough scale, the crossover is meaningful, a well tuned LiveKit cluster on EC2 can serve 200 simultaneous users for $100/month in infra, whereas CPaaS per minute rates at the same volume could be 10, 20x more expensive.
You have data residency requirements that preclude sending media through a third party cloud.
You need deep customization of the media path (custom codec pipelines, AI processing, proprietary simulcast behavior).
You are building a real time product as a core differentiator, not a bolt on feature, in which case the WebRTC stack is a competitive moat worth owning.

The hidden cost of self hosting: The infra cost is the visible line; the engineering cost is the invisible one. You need people who can diagnose ICE failures at 2 AM, update coturn when a CVE drops, capacity plan before a major event, and debug packet loss on a carrier path you do not control. A single experienced WebRTC infrastructure engineer costs more per year than most startups spend on managed services. Do not let favorable infra math obscure unfavorable total cost of ownership math.

The Workflow (Copy This).

This is the sequence for standing up a production WebRTC deployment from scratch, assuming an SFU based topology (the right choice for most multi party use cases, see L7).

1. Choose your SFU.
Under 50 concurrent users, single region: LiveKit OSS (easiest ops), mediasoup (most control), Janus (widest protocol support).
Multi region or AI agent integration: LiveKit with its cluster mode.
Max performance, DIY ops: mediasoup workers behind your own orchestration.

2. Deploy TURN before anything else.
TURN is infrastructure, not application code. Deploy coturn on a dedicated instance (do not colocate with your SFU, NAT traversal failures are harder to debug when both are on the same host):

3. Implement ephemeral credential issuance in your signaling server.
Every or equivalent endpoint must generate a fresh HMAC credential. Never embed static TURN credentials in your frontend.

4. Deploy your SFU in each target region.
US East, EU West (Frankfurt or Dublin) covers 80%+ of Atlantic traffic with acceptable latency.
Add APAC (Singapore or Tokyo) if you have users there.
Wire all nodes to a shared Redis if using LiveKit cluster mode.

5. Configure your SFU's TURN integration.
Your SFU needs to know about TURN for its own signaling and for passing ICE candidates to clients. Point each SFU node at its nearest TURN server, not a single global TURN endpoint.

6. Implement stats collection.
Add getStats polling to your frontend SDK at a 2, 5 second interval. Emit structured events with session ID, participant ID, and computed deltas. Ingest into any time series store you already operate.

7. Choose and implement your recording strategy (if needed):
No E2EE + composite layout: use SFU egress (LiveKit's RoomCompositeEgressRequest or equivalent).
No E2EE + low cost: implement individual track recording + async post processing.
E2EE required: implement client side MediaRecorder with chunked upload.

8. Load test before launch.
Simulate your expected peak concurrent sessions. Measure TURN relay percentage under synthetic load. Verify that your SFU's CPU does not saturate before your network does (or vice versa). Use tools like or.

9. Set alerts on the four key metrics.
Wire packet loss, RTT, ICE failure rate, and TURN relay percentage to your existing alerting infrastructure (PagerDuty, OpsGenie). The stat pipeline you built in step 6 feeds this.

Produce the Artifact.

Write a one page architecture and cost brief for the following scenario. Use the template below, filling each section with concrete choices and qualitative cost reasoning.

Scenario: Recorded 30 person webinars, US + EU audience, HIPAA adjacent (no E2EE required, but all media must stay within your infrastructure)

Architecture & Cost Brief Template.

Scenario name: Fill in

Topology choice:
Mesh / SFU / MCU, explain why in one sentence
SFU software: name and reason
Regions: list each, explain the latency rationale

TURN infrastructure:
Software: coturn / managed provider, explain which and why
Credential strategy: describe the ephemeral credential flow
Expected relay fraction: rough % based on audience type
Dominant cost driver: what parameter drives TURN spend up or down

SFU sizing (qualitative):
Session profile: concurrent users, video resolution, simulcast on/off
Instance sizing rationale: CPU vs. network bound?
Cascade needed? yes/no + reasoning

Recording strategy:
Approach: SFU side tracks / composite egress / client side / none
E2EE compatibility: explain the constraint
Storage destination: S3 / GCS / self hosted object store and retention policy

Observability:
Stats collection: SDK or custom, polling interval
Store: time series DB choice
Top 3 alerts you would configure: list them

Build vs. buy recommendation:
Decision: build / buy / hybrid
Crossover reasoning: at what scale or condition would you revisit this?
Key risk if wrong: one sentence

Filled in example (for the stated scenario):

Scenario name: Recorded 30 person webinars, US + EU, no E2EE, HIPAA adjacent

Topology choice: SFU. Mesh collapses at 30 participants (each would upload 29 streams); MCU is unnecessary complexity for this scale. SFU software: LiveKit OSS, integrated recording egress, active maintenance, cluster mode ready when we need APAC.
Regions: US East 1 (covers US East + most of US West with 80ms RTT), EU West 1/Frankfurt (covers EU at 40ms RTT for continental users).

TURN infrastructure: Self hosted coturn on t3.medium (or equivalent) per region. Managed TURN (Xirsys, Twilio NTS) is operationally simpler but routes media through a third party, incompatible with HIPAA data residency intent. Ephemeral credentials: signaling server generates HMAC SHA1 credentials with 24 hour TTL on every session join request. Expected relay fraction: 25% (mixed enterprise + consumer audience; corporate VPNs push this up). Dominant cost driver: session duration no relay fraction no average bitrate. A 1 hour webinar with 30% of 30 participants relayed at 500 kbps = 0.3 GB/session; multiply by session volume for monthly budget.

SFU sizing: 30 participants, 720p video, simulcast on (3 layers). A single LiveKit node on a 4 core/8GB instance handles this session with headroom. Network egress: 30 downlinks no 800 kbps = 24 Mbps sustained per session. Network bound before CPU bound. No cascade needed, US and EU rooms are geographically isolated (US users join US rooms, EU users join EU rooms); no cross region session routing required.

Recording strategy: Composite egress (headless Chromium via LiveKit's RoomCompositeEgressRequest). Rationale: webinars require a single presentable MP4 for replay; individual track recording produces 30 separate files requiring manual sync. E2EE: not used, so composite egress is compatible. Storage: S3 in the same region as the SFU, SSE S3 encryption at rest. Retention: 90 days by default, configurable per customer. Post processing: automated Lambda triggered on recording completion to generate a signed replay URL.

Observability: ObserveRTC polling every 3 seconds, emitting events to a endpoint via HTTP. Backend ingests to InfluxDB. Top 3 alerts: (1) ICE failure rate 0.5% in any 5 minute window, indicates TURN or signaling problem; (2) session average packet loss 3%, network degradation; (3) recording job failure rate 0%, composite egress process crashed.

Build vs. buy recommendation: Build (self hosted). HIPAA data residency requirement eliminates most CPaaS options without a BAA and explicit media routing guarantees. LiveKit Cloud offers HIPAA configurations, but at the session volume of a webinar platform (even modest), per participant minute pricing quickly exceeds coturn + LiveKit OSS on owned instances. Revisit if: engineering headcount drops and maintenance burden becomes unsustainable, or if session volume drops back to prototype scale. Key risk if wrong: a security incident on the TURN server exposes relayed media; mitigated by coturn's IP block rules, ephemeral credentials, and patching cadence.

Pitfalls.

Pitfall 1: Static TURN credentials in the frontend.
Shipping a hardcoded username/password in your JavaScript means anyone who opens DevTools can relay arbitrary traffic through your server. Legitimate TURN usage costs you money; an adversary using your TURN as a proxy costs you much more. Fix: always issue ephemeral HMAC credentials from your signaling server. Time limit them to the session duration.

Pitfall 2: Collocating TURN and SFU on the same host.
When a call fails, you want to know whether the failure was in ICE/TURN or in the SFU media path. If both run on the same box, a resource contention issue (CPU spike, bandwidth saturation) obscures which component caused the failure. Fix: separate instances, or at minimum separate processes with distinct metrics.

Pitfall 3: Omitting RFC 1918 deny rules on coturn.
Without rules, your TURN server is a pivot into your private network. An attacker with valid credentials (which they can obtain from your frontend if you ship static creds, see pitfall 1) can probe any internal IP. This class of SSRF via TURN has been publicly documented. Fix: apply the full RFC 1918 deny list, including IPv6 mapped variants.

Pitfall 4: Assuming TURN cost is negligible.
For a direct call between two developers on the same Wi Fi, TURN never fires. In production across enterprise, mobile, and international audiences, 20, 25% relay fraction is a baseline. At high video bitrates, this is not a rounding error. Fix: instrument relay fraction in your stats pipeline (it is visible on RTCIceCandidatePairStats.relayProtocol) and treat it as a budget line from day one.

Pitfall 5: Attempting server side recording under E2EE.
Teams sometimes enable insertable streams E2EE for "extra security" without realizing it forecloses their recording pipeline. The SFU only receives opaque ciphertext. No amount of engineering makes the server record what it cannot decrypt. Fix: treat E2EE and server side recording as mutually exclusive at the product requirements stage, not the implementation stage.

Pitfall 6: One SFU region for a multi continent product.
Hosting your SFU in Virginia and serving users in Germany is not a latency trade off, 250+ ms one way audio delay makes conversations sound like phone calls from the 1980s. Fix: deploy SFU nodes in each continent your users are in. The incremental infra cost (one additional instance per region) is negligible compared to the user experience impact.

Pitfall 7: Treating getStats snapshots as absolute values.
packetsLost is a cumulative counter. If you alert when it exceeds zero, every session will alert within seconds. Fix: compute deltas between consecutive samples to get a loss rate per interval, then alert on sustained elevated rates.

Pitfall 8: Skipping load tests before a major event.
A webinar platform that has never seen 500 concurrent users will discover its SFU bottleneck live in front of those users. Fix: run load tests at 2 no expected peak before any high stakes event. Use or equivalent to drive synthetic participants at your target bitrate.

Terms Used.
TURN (Traversal Using Relays around NAT): A protocol that routes media through an intermediary server when no direct path between peers can be established. The TURN server is a full relay, every byte passes through it.
coturn: The most widely deployed open source TURN/STUN server, written in C. The reference implementation for self hosted relay infrastructure.
Ephemeral TURN credentials: Short lived username/password pairs generated per session using HMAC, preventing long term credential abuse even if the credentials are exposed in transit.
RFC 1918 ranges: The IP address blocks reserved for private networks (10.x, 172.16, 31.x, 192.168.x). A TURN server must explicitly deny relay to these ranges to prevent SSRF attacks.
SFU cascading: A topology where SFU nodes in different regions are linked together, forwarding only the streams that need to cross regions. Reduces the cost and latency of global multi participant calls.
Composite egress: A recording strategy where a headless browser joins a room as a silent observer, renders the video grid, and captures the output, producing a single MP4 with the same layout users would see.
Individual track recording: A recording strategy where the SFU saves each participant's RTP stream separately. Requires post processing to mux and synchronize tracks into a single file.
MediaRecorder API: A browser native API for recording a MediaStream in browser, producing a Blob that can be uploaded to storage. The only recording option compatible with insertable streams E2EE.
Insertable Streams: A browser API (formerly RTCRtpScriptTransform / Encoded Transforms) allowing JavaScript to intercept and re encrypt media frames before they leave the browser, enabling true end to end encryption at the application layer above SRTP.
CPaaS (Communications Platform as a Service): Managed, metered API services for real time communication. Examples: Agora, Daily.co, Twilio Video, LiveKit Cloud. You pay per minute or per gigabyte and manage none of the infrastructure.
getStats: The RTCPeerConnection method that returns a snapshot of connection statistics. The raw data source for all client side WebRTC observability.
RTCInboundRtpStreamStats / RTCOutboundRtpStreamStats: W3C stat objects returned by getStats containing per stream metrics including packetsLost, jitter, framesDecoded, freezeCount, and more.
RTCIceCandidatePairStats: W3C stat object for the active ICE candidate pair, containing currentRoundTripTime, bytesReceived, bytesSent, and relayProtocol (which reveals whether TURN is active).
qualityLimitationReason: A field on RTCOutboundRtpStreamStats that identifies the current bottleneck, or. Essential for distinguishing network congestion from device overload.
ObserveRTC / client monitor js: An open source JavaScript library that wraps getStats polling and emits structured events, reducing the boilerplate of building a custom stats pipeline.
HIPAA BAA (Business Associate Agreement): A contract required by US healthcare law before a service provider may handle protected health information. Relevant to recording strategy and vendor selection in healthcare applications.

Going Deeper.
coturn documentation and secure configuration templates: The Enable Security coturn configuration guide and secure config repository are the most current references for hardened production configs.
LiveKit architecture: The LiveKit distributed mesh blog post explains exactly how SFU cascading is implemented in practice.
W3C webrtc stats specification: The living specification is the authoritative reference for every field returned by getStats. Bookmark it; the field names change across browser versions.
WebRTC.ventures blog: One of the few reliable sources of practitioner level WebRTC production content. Their posts on monitoring gaps and true cost of building WebRTC are essential reading before making a build vs buy decision.
bloggeek.me (Tsahi Levent Levi): The most consistently reliable industry perspective on WebRTC infrastructure decisions, vendor comparisons, and economics. Cross reference any vendor pricing you find elsewhere against his analysis.

This is the capstone of the curriculum. The previous nine rungs gave you the vocabulary, the theory, the security model, the topology choices, and the congestion control intuition. This rung is where all of it becomes a system you are accountable for. The test is not whether you can make a call work, it is whether you can make it work for the thousandth caller, in the worst network, at 2 AM, without waking anyone up.


Part 15. Debug.

WebRTC: Debugging at Staff Level.
Real time media fails in layers, on networks you can't reach, for users you'll never meet, so debugging it is less about cleverness and more about a disciplined order of operations that localizes the failing layer before you theorize about the cause.

Most WebRTC bugs are not logic bugs. The JavaScript is usually fine; the failure is on the wire, in the negotiation, or in a network condition your machine never sees. That inverts normal debugging instincts. You cannot set a breakpoint on a dropped STUN packet or a symmetric NAT. What you can do is work the layers in order, signaling, then connectivity, then security, then media, and refuse to guess about a layer until you've confirmed the one beneath it is healthy. This page is that discipline written down.

It assumes the concepts ladder as background and the tools page as your instruments; here we're concerned with judgment, the order of moves, the traps, and when to stop.

How this layer fails.

WebRTC has a characteristic failure taxonomy, and naming it is half the battle because each family lives at a different layer and demands a different tool:
Signaling failures, the call never starts. An offer or answer never arrives, arrives out of order, or arrives after the peer connection gave up. The two peers never even attempt media because they never exchanged the metadata to try. The connection sits in forever. This is your own code and transport (usually WebSockets), not WebRTC, but it presents as "WebRTC is broken."
Connectivity failures, ICE can't find a path. Candidates gather but no candidate pair succeeds, and the connection goes to failed. This is NAT and firewalls: symmetric NAT defeating server reflexive candidates, a firewall blocking UDP entirely, or missing/unreachable TURN so there's no relay fallback when the direct paths fail.
Security failures, DTLS won't complete. ICE succeeds, you have a working path, but media never flows because the DTLS handshake stalls. Fingerprint mismatch (from SDP getting mangled in transit), a middlebox dropping the handshake, or fragmentation problems. The tell is: connected on ICE, no media.
Media quality degradation, it connects but it's bad. Freezes, blur, one way audio, growing latency, echo. The transport is fine; the problem is bandwidth estimation, layer selection, jitter buffer behavior, keyframe loss, or codec negotiation landing on something the device can't handle well.
Lifecycle and resource failures. Connections that leak because they were never closed, renegotiation races (glare) that leave the two sides with inconsistent state, tracks that were added but never rendered, replaceTrack edge cases. These are the ones that pass a single manual test and rot in production.
Scale/topology failures, only in multi party. The mesh that dies at the fifth participant. The SFU forwarding the wrong simulcast layer. The regional SFU adding latency because media crosses an ocean it didn't need to. These don't exist in your two tab local test at all, which is exactly why they're dangerous.

The single most useful reflex is to map any symptom to one of these families first, because it immediately tells you which layer to instrument and which to ignore.

The triage sequence, the first fifteen minutes.

The order below is not arbitrary. It walks the dependency chain from the concepts ladder bottom up in causality: each layer must be healthy for the next to even be attempted, so you confirm the lower layer before suspecting the higher one. Debugging in this order means you never waste twenty minutes on media quality when the real problem was that the answer never arrived.

1. Confirm signaling delivered, look here first, always. Before anything WebRTC specific, verify the offer reached the far peer and the answer came back. Check the signaling state machine in: a connection stuck in means your answer never arrived, that's a signaling transport bug, and no amount of ICE debugging will help. Why first: it's the most common real cause, it's entirely your code, and it masquerades convincingly as a WebRTC failure. Rule it out before you touch ICE.

2. Read the ICE state and the selected candidate pair, second. Open and find whether a candidate pair was selected. failed with no pair becomes connectivity problem, go to localization. A pair was selected becomes connectivity is fine, the problem is above it; skip straight to security or media. Why second: it's the next layer up, it's binary (pair or no pair), and it cleanly forks the whole investigation.

3. If ICE succeeded but there's no media, check DTLS, third. Connected on ICE, silent media path means the security handshake. This is where you drop to packet capture and confirm whether DTLS completed. Why third: it's the only thing between "we have a path" and "media flows," so if the path exists and media doesn't, it's here or it's the media layer, and DTLS is the cheaper of the two to rule out.

4. If media flows but is bad, go to stats, fourth. Now and only now do you read packet loss, jitter, and bitrate from getStats. Why last: quality debugging is the most time consuming, and doing it before confirming the three layers beneath are healthy is how engineers burn afternoons tuning jitter buffers on a call whose real problem was a relay hop.

The discipline is the payoff: at each step you either localize the fault or eliminate a layer, so within fifteen minutes you know which of the failure families you're in, even if you don't yet know the root cause.

Localizing the fault, cutting the search space in half.

The bisection strategies here are specific to real time media because the search space isn't lines of code, it's layers, peers, and networks.

Bisect by layer (the primary cut). The triage sequence above is a bisection: signaling / connectivity / security / media are four layers stacked in dependency order, and each triage step halves the remaining suspects. The most powerful single question is "did a candidate pair get selected?", a yes eliminates the bottom two layers, a no eliminates the top two.

Bisect by peer. In a two party call, is the problem the sender or the receiver? The far end's RTCP reports (surfaced in your outbound stats as the remote view of your stream) let you see the receiver's experience of your upload without instrumenting their machine. If your local outbound looks healthy but the remote reported loss is high, the problem is downstream of you, the network between you, or their receive side. This cut matters because "the video is bad" tells you nothing about whose fault it is until you separate upload from download.

Bisect across the SFU boundary. In multi party, every complaint has two possible homes: the client to SFU leg or the SFU to other client leg. Always ask "which side of the server?" and read the SFU's own view before theorizing. A subscriber's frozen stream is meaningless until you confirm the SFU was even receiving that publisher's media, which instantly tells you whether to debug the publisher's upload or the subscriber's download.

Bisect the network by substitution. When it fails on one network and works on another, you can bisect the network stack by forcing behavior: force relay (TURN only) and see if the problem vanishes, if it does, the direct path was the issue (symmetric NAT, firewall). Swap in a public STUN/TURN via the Trickle ICE tool to prove the problem is your infrastructure vs. your negotiation code. Each substitution eliminates a whole class of cause.

Bisect by isolating your app. The Trickle ICE sample tool runs candidate gathering with zero of your application code. If gathering works there but not in your app, the bug is in how your app configures or wires the connection, not in the network, not in the servers.

The hard bugs.

These are the classics, the ones that eat days because they don't reproduce on demand, don't reproduce for you, or don't reproduce until scale.

The glare / renegotiation race. Both peers call createOffer at nearly the same moment (adding a track on each side simultaneously), collide, and end up with inconsistent signaling state, one or both connections wedge. It's a true race: timing dependent, intermittent, worse across browsers because Chrome and Firefox fire onnegotiationneeded at different moments. How a staff engineer corners it: stop trying to catch it in the act and instead prove whether you implemented the perfect negotiation pattern correctly, one peer designated polite (rolls back its local description on collision), one impolite. Reproduce deliberately by forcing simultaneous track additions on both sides, then read the signaling state log in to confirm the polite peer actually rolled back. You corner a race by making it deterministic, not by hoping to observe it.

The symmetric NAT / TURN fallback bug that only hits some users. Works for everyone on the team, fails for a subset in corporate or certain mobile networks. The cause is symmetric NAT breaking server reflexive candidates, with either no TURN configured or TURN unreachable on the transport that network allows. It's invisible to you because your network doesn't trigger it. How a staff engineer corners it: reason from candidate types, not from live reproduction you can't get. Get a dump from an affected user (that pre built diagnostics affordance earns its keep here) and read whether their successful sessions all rely on relay pairs and their failures show only host/srflx that never connect. Then confirm your TURN answers over the firewall friendly TLS over TCP transport, because that's the exact path those users need and the one a casual UDP test never exercises.

One way audio/video. Media flows perfectly in one direction and not the other. It looks baffling because half the call is fine, which seems to exonerate the transport. The cause is usually asymmetric NAT pinholing or one side that negotiated a receive only direction it didn't intend. How a staff engineer corners it: packet capture and confirm which direction RTP actually flows on the wire, that instantly separates "the far side never sent" from "the far side sent and it was dropped." Then check the transceiver directions in the SDP, because a sendonly/recvonly mismatch produces exactly this and is an application bug, not a network one.

The DTLS completes in dev fails in prod fingerprint bug. ICE succeeds, DTLS stalls, only in production. The usual root cause is SDP getting mangled somewhere in the signaling path, a proxy, a serializer, a message size limit truncating the offer, so the DTLS fingerprint in the SDP no longer matches the certificate presented in the handshake. How a staff engineer corners it: capture the SDP as sent and as received (not as generated) and diff them byte for byte. The bug lives in the delta introduced by your signaling transport, which is precisely why it's prod only, dev's signaling path is shorter and doesn't mangle anything. Trace the fingerprint from the received SDP to the handshake in the browser tools to confirm the mismatch.

The connection leak that only shows under load. Each call leaves an RTCPeerConnection, data channel, or media track un closed; a single call is fine, but a server or a long lived tab accumulates them until resources exhaust. It passes every manual test because manual tests don't run a thousand calls. How a staff engineer corners it: don't chase the symptom (the eventual crash), audit teardown directly. Confirm every path that ends a call explicitly stops tracks, closes data channels, and calls, and prove it by watching the live connection count in return to zero after hangup. A count that ratchets upward across calls is the leak, made visible without waiting for the crash.

False trails.

These symptoms reliably point people at the wrong cause. Knowing them saves the afternoon they'd otherwise cost.
"WebRTC is broken" when the real problem is signaling. A call that never connects feels like a media stack failure, so people dive into ICE and codecs. Nine times out of ten in early development the offer or answer simply never arrived. Always clear signaling first; the connection stuck in is the tell that you're chasing the wrong layer.
Blaming the codec for what is a bandwidth problem. Blurry or frozen video makes people suspect codec negotiation or a "bad codec." Usually the codec is fine and GCC correctly dropped the bitrate (or the SFU correctly forwarded a low simulcast layer) because the network was constrained. The stats, falling available bandwidth, rising loss, tell the true story. Chasing the codec means tuning the wrong knob.
read as a fatal error. disconnected is often transient, a brief connectivity blip ICE may recover from on its own, not the terminal failed. Engineers tear down and rebuild connections on disconnected and cause the very drops they were trying to prevent. Distinguish the recoverable state from the terminal one before acting.
Blaming TURN for a problem that lives elsewhere. Because TURN is the mysterious, expensive part, it gets blamed for connection failures that are actually a mangled SDP or a firewall rule. Prove TURN with the Trickle ICE tool in isolation before you accuse it; usually it's fine and the fault is upstream in your own config.
The green/garbled video that isn't a network problem. Corrupted frames look like packet loss, but if the stats show low loss the real cause is often a lost keyframe the decoder never recovered from (a PLI/FIR that didn't get honored) or a hardware decode bug on a specific device. Loss stats being clean is the signal to stop blaming the network.
"It's slow" blamed on WebRTC when it's geography. Added latency in a multi party call is frequently just an SFU in the wrong region, not anything in the media stack. The fix is topology (cascading/regional SFUs), not encoder tuning.

When to stop debugging.

Real time media is a live, user facing system: while you root cause, real people are on broken calls. The staff judgment is knowing when to stop investigating and stabilize, and how to do that without destroying the evidence you'll need to actually fix it later.

Mitigate first triggers. Stop root causing and stabilize immediately when: connection failure rate (not quality) spikes across the fleet, because that's users who can't call at all; when a TURN or SFU node is down and a whole region's relayed calls are failing; or when a recent deploy correlates with the regression. In all three, the fastest mitigation is usually not a code fix, it's rollback (if a deploy caused it) or failover (route to a healthy TURN/SFU region, take the bad node out of rotation). A downed relay is a downed call for every relayed user; you do not debug that live, you fail over and then debug.

Keep root causing when the problem is quality degradation for a subset rather than outright failure, it's stable rather than spreading, and no recent change correlates, that's a real bug worth cornering properly, and mitigation would just paper over it.

Preserve evidence while you stabilize. This is the part people skip and regret. Before you roll back or fail over, capture what the incident state can tell you, because it evaporates the moment you fix it: pull dumps from any reproducing session you have, snapshot the getStats telemetry window around the spike from your time series store (this is why you built that pipeline, it survives the rollback), grab the SFU/TURN logs for the affected window before rotation recycles them, and note the exact deploy or infra change and its timestamp. Then mitigate. The discipline is: stabilize the users, but not before you've frozen a copy of the crime scene. An incident you mitigated without preserving evidence is an incident you'll have again, because you traded the root cause for a few minutes of speed. Route the whole judgment through your incident response process so the mitigate/preserve/root cause steps are a habit, not an improvisation under pressure.

See also.
Tools, the instrument panel this playbook drives
Concepts ladder, the ten rungs whose layers you bisect
ICE, STUN, TURN, and NAT, the connectivity layer where most hard bugs live
PeerConnection lifecycle, tracks, and data, the source of leak and renegotiation bugs
WebSockets, your signaling transport; suspect it first when calls never start
Incident response, the mitigate first / preserve evidence discipline in full


Part 16. Tools.

WebRTC: Tools.
The staff engineer's instrument panel, what you reach for when a call won't connect, when it connects but looks terrible, and when it works in the lab but fails for one user in a corporate office you'll never see.

WebRTC debugging is unusual because the interesting failures happen on the wire, between two machines you often don't both control, inside an encrypted media path you can't just tail. The tools below exist to make that invisible path visible. None of them is optional at staff level: the difference between someone who has used WebRTC and someone who operates it is almost entirely whether they instinctively open the right instrument in the first thirty seconds. This page is about building that instinct.

A note on how to read this: the concepts ladder taught you what the pieces are, ICE candidates, transceivers, GCC, simulcast layers. This page is about how you see them once they're live and misbehaving. Keep the dictionary open in another tab; the tools speak in the vocabulary those rungs established.

The toolbox at a glance.

Core tools, deeply.

What it is. A built in Chrome page that instruments every RTCPeerConnection in the browser. For each live connection it renders the full event log (every signaling state and ICE state transition, every candidate gathered, the SDP offered and answered) plus live time series graphs built from getStats, bitrate, packet loss, RTT, jitter, framerate, resolution, per SSRC.

How a staff engineer actually uses it. The tutorial move is to open it after a failure and squint at graphs. The staff move is the opposite: you open in a separate tab first, then start the call in your app tab, because the page only captures connections created after it's open. Then you read it top down as a story, not a dashboard. You go straight to the ICE candidate section and ask one question: which candidate pair got selected, and what type is it? A relay candidate on both ends means TURN carried the call, that's a cost and latency signal even when the call "worked." You read the state transition log as a timeline: a connection that reaches and never advances is a signaling delivery problem (your answer never came back), while one that reaches connected on ICE but shows no inbound RTP is a media level problem (DTLS or a firewall eating the media ports). The graphs are for after you've localized the layer, not before.

One power move. Use the page's dump/download capability to save the entire session, event log plus the raw stats timeline, to a file the moment a bad call happens, then attach it to the bug. A WebRTC dump is the single most useful artifact you can hand another engineer, because it reconstructs the connection's whole life without them needing to reproduce it. Wire a "download diagnostics" affordance into your own app's support flow that captures the same stats, so field failures arrive with evidence attached.

Its blind spot. It only sees this browser's view of the connection. In an SFU topology it shows your leg to the server and nothing about what the server did with your media or forwarded to anyone else. It also cannot see inside encrypted media, it tells you packets arrived, not whether the frames decoded to something watchable. And it's ephemeral: close the tab and the history is gone unless you dumped it.

Firefox.

What it is. Firefox's equivalent instrument: a page listing each peer connection with its ICE candidate pairs, the connection log, SDP, and per stream statistics, plus (separately) audio processing logging.

How a staff engineer actually uses it. You reach for it for one of two reasons. First, the failing peer is Firefox and you need its side of the story. Second, the higher value case, you have a bug that reproduces in Chrome and you want to know whether it's a genuine protocol/interop problem or a Chrome quirk. Reproducing across both engines is how you decide whether to file against your own code, against a browser, or against the spec's ambiguity. Firefox and Chrome make different but legal SDP and ICE choices; a bug that vanishes in Firefox is often a Chrome version regression, and one that reproduces in both is yours.

One power move. When you suspect glare or a perfect negotiation bug, run the same signaling flow with a Firefox peer on one side and Chrome on the other. Cross engine pairs surface renegotiation races that same engine pairs paper over, because the two implementations differ in exactly when they fire negotiation and how fast they apply descriptions.

Its blind spot. Same fundamental limit as, one browser's local view, nothing about a media server, nothing about whether frames were watchable. The two tools also don't present identical fields, so don't expect a one to one mapping when you're comparing across engines.

getStats, the stats API.

What it is. The programmatic observability surface: returns a report of typed stat objects, inbound and outbound RTP streams, the selected candidate pair, transport, codec, and remote inbound reports carrying the far end's view of your stream (loss and RTT derived from RTCP). It is the same data graphs, but you can collect it from real sessions in the field.

How a staff engineer actually uses it. The browser tools are for a call happening in front of you. getStats is for the ten thousand calls you'll never watch. You sample it on an interval per session (a few seconds is typical), diff successive snapshots to turn cumulative counters into rates, and ship the result to a time series store. The staff instinct is to treat call quality as a fleet property, not a per call anecdote: you don't ask "was this call bad," you ask "what fraction of sessions this week had inbound packet loss above threshold, and does it correlate with a region, a browser version, or a TURN server?" The individual stat that earns its keep first is the far end's reported loss on your outbound stream, it tells you the receiver's experience of your upload, which is the thing your own local stats can't see.

One power move. Capture a baseline stats snapshot at connection time and a final one at teardown, and log the delta as a compact per session quality record even if you can't afford continuous sampling. Two snapshots per call is cheap, survives the tab closing, and is enough to compute average bitrate, total loss, and freeze count, the three numbers that separate "worked" from "worked well."

Its blind spot. The stats are per stream counters, not a labeled diagnosis, they'll tell you loss was 8% but not that it was caused by a symmetric NAT relay hop saturating. And because the shape of the report evolved across browser versions and is standardized but not uniform, you must code defensively: never assume a given stat field exists on every browser and version, or your telemetry pipeline becomes the thing that breaks.

The official Trickle ICE sample tool.

What it is. A standalone browser page (published as an official WebRTC sample) where you paste an iceServers configuration, STUN and/or TURN URLs plus credentials, and it runs candidate gathering in isolation, listing every candidate it gets and its type.

How a staff engineer actually uses it. When a call fails to connect, the fastest way to cut the problem in half is to answer "is my TURN/STUN infrastructure even working?" without your application in the loop. You paste your server config into the Trickle ICE tool. If you get srflx (server reflexive) candidates, STUN is reachable and reflecting your public address. If you get relay candidates, TURN is authenticating and allocating. If you get only host candidates, your STUN/TURN config is wrong or the servers are unreachable, and now you know the bug is in configuration, not in your negotiation code. This one test routinely saves an hour of staring at SDP.

One power move. Test your TURN config specifically for the case that matters: force relay and confirm you get a relay candidate over the TURN transport your users will actually hit (including the TLS over TCP path that punches through restrictive corporate firewalls). A TURN server that works over UDP but not its firewall friendly transport will pass a casual test and fail exactly the users who needed relay most.

Its blind spot. It validates gathering, not connectivity. It confirms your server hands out candidates; it can't confirm that two specific peers on two specific networks will find a working pair between them. Symmetric NAT on the far side can still defeat a config that gathers perfectly here.

Packet capture, Wireshark / tcpdump.

What it is. General purpose wire inspection. Wireshark understands STUN, DTLS, and RTP/RTCP, so it can show you the connectivity checks, the security handshake, and the media flow as discrete events rather than opaque UDP.

How a staff engineer actually uses it. This is the tool you drop to when the browser says failed and you don't believe it, or when nothing in the browser explains a one way audio bug. You capture on the machine or the server and look for a specific, ordered story: STUN binding requests going out and responses coming back (connectivity), then the DTLS handshake completing (security/keys), then RTP flowing (media). Whichever step is the last one you see is the layer that broke. Outbound STUN with no response is a firewall dropping your checks. A stalled DTLS handshake after ICE succeeded is a middlebox eating the handshake or an MTU/fragmentation problem. RTP in one direction only is a one way NAT pinhole or a receiver that never sent its media ports. You cannot read the contents of the media, it's encrypted, but you don't need to; the presence and timing of packets localizes the fault precisely.

One power move. Capture on both ends simultaneously when you can, and line up the STUN transaction IDs. Seeing a binding request leave one host and never arrive at the other, versus arriving and getting no response, is the difference between "the network dropped it" and "the far host refused it," and that distinction points at completely different fixes.

Its blind spot. Encryption is a hard wall: DTLS SRTP means you see that media flows and how much, never what it contains, so it's useless for "why does the video look green." Capture is also volume heavy and after the fact, it tells you what happened on the wire, nothing about decoder state or application logic above it.

A traffic shaper, Network Link Conditioner / / DevTools throttling.

What it is. A way to deliberately degrade the network: inject packet loss, add latency and jitter, cap bandwidth. macOS ships Network Link Conditioner; Linux has netem via the tc subsystem; Chrome DevTools can throttle a profile.

How a staff engineer actually uses it. Your worst bugs live on networks you can't visit, the subway, the hotel wifi, the mobile handoff between towers. A traffic shaper brings those conditions into the lab on demand. The staff move is to make degradation a repeatable test, not a one off experiment: define a small set of named network profiles (mild loss, heavy loss, high latency, constrained bandwidth) and run every real time feature through all of them before shipping. This is how you catch that your reconnection logic thrashes at 5% loss, or that your simulcast layer switching freezes instead of stepping down, before a user does.

One power move. Shape the network mid call, not just at start, and watch GCC react in in real time, cap the bandwidth partway through and confirm the encoder target bitrate drops and (in an SFU) the forwarded simulcast layer steps down rather than the video freezing. A resilient call degrades; a fragile one stalls. That live cause and effect is the clearest way to prove your adaptation actually works.

Its blind spot. Synthetic impairment is uniform and stationary; real networks are bursty, correlated, and change with mobility in ways a shaper approximates but doesn't reproduce. Passing every lab profile is necessary, not sufficient, it raises your floor, it doesn't guarantee the field.

SFU server logs and its own stats.

What it is. In any SFU topology, the media server sits in the middle and has its own view, which participants it received media from, which layers it's forwarding to whom, its own bandwidth estimates per subscriber, and its connection state to each client.

How a staff engineer actually uses it. The browser tools only ever show one leg: client to server. The moment you're multi party, half of every bug lives on the server side of that leg, and the client literally cannot see it. So you correlate: a subscriber reporting a frozen stream is meaningless until you check whether the SFU was receiving that publisher's media at all, and whether it chose to forward the layer the subscriber could afford. The staff habit is to always ask "which side of the SFU is this?" and go read the server's view before theorizing about the client's.

One power move. Log the SFU's per subscriber layer selection decisions against its per subscriber bandwidth estimate. When someone complains their video was blurry, that log tells you instantly whether the SFU chose to send them a low layer (correct, they were bandwidth constrained) or failed to send a higher one it should have, two very different bugs that look identical from the client.

Its blind spot. The SFU sees its own two legs to each client but not the client's local capture, render, or decode, a publisher sending a black frame because their camera failed looks, to the SFU, like perfectly healthy media. And with insertable streams end to end encryption in play, the SFU forwards ciphertext it can't inspect at all.

Choosing under pressure.

"The call won't connect at all." Open (or ) first and read the ICE state and the selected candidate pair. No pair selected becomes connectivity problem: jump to the Trickle ICE tool to prove your STUN/TURN works, then packet capture the STUN checks if it does. Pair selected but no media becomes drop to packet capture and find whether DTLS completed. This ordering, browser tool to localize the layer, then the specialized tool for that layer, is the whole game.

"It connects but the media is bad (freezes, blur, lag)." Go straight to stats, getStats live in. Read packet loss, jitter, and bitrate first; they tell you whether the network is the cause. If it's multi party, immediately cross check the SFU's layer selection log, because "blurry" is usually a correct layer choice under constraint, not a bug. Reach for packet capture only if the stats say the network looks fine but the picture doesn't, that points at decoder or codec negotiation issues, not transport.

"It works for me, fails for one class of users." This is almost always NAT/firewall, and the tool is the Trickle ICE test from a machine on that network if you can get one, or reasoning from candidate types in a dump the user sends you. If their working sessions all show relay pairs, they're a population that needs TURN and your TURN capacity or reachability is the story.

"It works in the lab, we're not sure it survives real networks." This is the traffic shaper's job, proactively, before the incident. Named profiles, every feature, watch GCC adapt in.

Setup that pays rent.

The staff move is that the incident is not the time to add logging. Real time media fails intermittently, for specific users, on networks you can't reach, which is precisely the failure profile that's unreproducible after the fact. If you haven't instrumented ahead of time, a field failure is just a shrug. Configure these before you need them:
A getStats pipeline from day one. Sample per session, ship to a time series store, and keep enough per session detail to answer "was this user's call bad and why" weeks later. This is the single highest leverage investment; everything else is reactive by comparison. Alert on fleet level ICE failure rate and high loss session fraction, not individual calls.
A user triggerable diagnostics dump. Bake a "download call diagnostics" affordance into your support flow that captures the same stats would. Field failures that arrive with a dump attached are debuggable; ones that arrive as "the video froze" are not.
TURN reachability monitoring, including the firewall friendly transport. Synthetically run the Trickle ICE check against your TURN servers on a schedule and alert when relay candidates stop appearing, a silently dead TURN server is a silently dead call for every relayed user, and those users are exactly the ones who can't fall back to a direct path.
Named network impairment profiles wired into CI or a pre release checklist. So "does it survive 5% loss" is a test that runs, not a question someone remembers to ask.
Correlated logging across the SFU boundary. Give each session an ID that appears in both client telemetry and SFU logs, so you can stitch the two legs into one story instead of debugging half a call.

Do this work while the system is healthy and calm. The engineer who instrumented in the quiet is the one who, during the incident, opens a dashboard and sees the answer while everyone else is still trying to reproduce.

See also.
Debugging at Staff Level, the playbook that puts these instruments to work
Concepts ladder, the ten rungs these tools observe
Dictionary, every term the instruments report in
WebSockets, your signaling channel; when the call never starts, suspect this first
TCP, TLS, QUIC, the transport and handshake concepts under DTLS SRTP
Incident response, the wrapper around the "when to stop debugging" judgment


Part 17. Dictionary.

WebRTC, Peer to Peer Media and Data: Dictionary.
Alphabetically sorted glossary of every major term of art in the WebRTC stack.
Definitions are plain and precise; analogies appear where they help.
Last verified against MDN, W3C TR/webrtc, and RFC references, June 2026.

A.

Answer
The SDP document a callee generates in response to an offer, describing the subset of capabilities it accepts. The answer completes the offer/answer exchange and allows both peers to derive a shared understanding of codecs, transport parameters, and ICE credentials. Calling on the callee and on the caller finalises the negotiation.

AV1
An open, royalty free video codec developed by the Alliance for Open Media, offering significantly better compression efficiency than VP9 and H.264 at equivalent visual quality. Browser support has grown steadily and AV1 is increasingly preferred for bandwidth constrained scenarios; hardware acceleration is still maturing on some platforms (check current browser compatibility tables).

B.

Bandwidth Estimation
The ongoing process by which a WebRTC sender dynamically adjusts its transmission rate to match available network capacity. Inputs include receiver feedback (RTCP Receiver Reports, TWCC feedback), observed packet loss, and one way delay trends. The output is a target bitrate fed to the codec's rate controller. See also: Google Congestion Control, TWCC.

BUNDLE
An SDP negotiation extension (RFC 8843) that multiplexes all media and data tracks over a single transport (port). Without BUNDLE each track would require its own DTLS handshake and ICE component; with it, all share one. Enabled by default in modern browsers via.

C.

Candidate Pair
A combination of one local ICE candidate and one remote ICE candidate that ICE attempts to use as a communication path. ICE performs a connectivity check (a STUN Binding Request) on each pair; the pair that succeeds and yields the best priority becomes the nominated pair used for actual media.

Codec Negotiation
The process, carried out inside SDP, by which two peers agree on which audio and video codecs to use. Each peer lists its supported codecs with preference order in the SDP offer; the answerer selects from that list. The intersection and ordering in the answer determines the active codec for the session.

Connection State (connectionState)
A high level summary of the overall RTCPeerConnection health, exposed as pc.connectionState. Values are new, connecting, connected, disconnected, failed, and closed. It aggregates the states of all underlying DTLS transports and differs from the more granular iceConnectionState.

coturn
The most widely deployed open source TURN/STUN server implementation. It implements RFC 5766 (TURN) and RFC 5389 (STUN) and supports TCP, UDP, and TLS/DTLS transports. Operators self host coturn to provide relay services when direct peer to peer paths are blocked by NAT or firewalls.

CPaaS (Communications Platform as a Service)
A cloud vendor that exposes real time communication primitives (voice, video, messaging) via APIs, abstracting away the infrastructure complexity of running STUN/TURN servers, SFUs, and recording pipelines. Examples include Twilio, Daily, Vonage, and Agora. CPaaS providers typically charge per participant minute or per GB of media relayed.

D.

DTLS (Datagram Transport Layer Security)
A variant of TLS adapted for datagram (UDP) transport, standardised in RFC 6347 (DTLS 1.2) and RFC 9147 (DTLS 1.3). WebRTC mandates DTLS for every ICE transport to authenticate peers and negotiate keying material. The DTLS handshake produces the keys used to encrypt the subsequent SRTP media stream.

DTLS Fingerprint
A hash (typically SHA 256) of the peer's DTLS certificate, embedded in the SDP attribute. Before accepting media, each side verifies that the certificate presented during the DTLS handshake matches the fingerprint exchanged via signalling. This binds the encrypted media channel to the authenticated signalling exchange, preventing MITM attacks.

DTLS SRTP
The combination of DTLS handshake and SRTP media encryption specified in RFC 5764. DTLS is used solely to establish keys; once the handshake completes, those keys are extracted (via RFC 5705 keying material exporters) and loaded into SRTP for the actual packet by packet encryption of audio and video. WebRTC mandates DTLS SRTP; plain SRTP with pre shared keys is not permitted.

E.

End to End Encryption (E2EE)
Encryption where only the communicating endpoints hold decryption keys. Standard WebRTC DTLS SRTP encrypts the hop between each peer and any relay, but an SFU terminates DTLS and can theoretically inspect media. True E2EE requires an additional application layer encryption pass, typically implemented with the Insertable Streams API, so that the SFU forwards opaque ciphertext it cannot decrypt.

F.

FEC (Forward Error Correction)
A proactive packet loss recovery technique in which redundant repair data is sent alongside the primary stream, allowing the receiver to reconstruct lost packets without a retransmission round trip. WebRTC audio commonly uses Opus in band FEC and RED (RFC 2198) redundancy. Video FEC uses FlexFEC (RFC 8627) or ULPFEC. Trades bandwidth overhead for lower recovery latency compared to NACK/RTX.

G.

GCC (Google Congestion Control)
The bandwidth estimation algorithm developed by Google and used in WebRTC implementations (Chrome, libwebrtc). GCC combines a delay based estimator (tracking inter packet arrival time trends using a Kalman filter) with a loss based estimator; the final target bitrate is the minimum of the two estimates. Specified in the IETF draft.

getStats
The method returns a promise resolving to an RTCStatsReport, a map of stat objects covering ICE candidates, RTP streams, codecs, network transport, and more. Key fields for debugging include packetsLost, jitter, roundTripTime, framesPerSecond, and availableOutgoingBitrate. The canonical in browser tool that consumes this data is.

getUserMedia, the browser API that requests access to the user's camera and/or microphone and returns a promise resolving to a MediaStream. It must be called from a secure context. The constraints object specifies desired properties such as resolution, frame rate, device ID, and echo cancellation. Defined in the Media Capture and Streams specification, separate from the core WebRTC spec.

Glare
A signalling collision that occurs when both peers simultaneously send an offer, leaving each in a state where it has a local offer pending while also receiving a remote offer. Without a resolution strategy, both peers can become stuck. Perfect negotiation resolves glare by designating one peer as "polite" (rolls back its local offer) and one as "impolite" (ignores the incoming offer).

Google Congestion Control
See GCC.

H.

H.264
A widely supported, patent encumbered video codec (also called AVC/MPEG 4 Part 10). Hardware encode/decode acceleration is nearly universal on mobile and desktop, making it a practical default for interoperability, especially in environments that require gateway integration with legacy SIP/video systems. Browsers typically include it but may require a license bearing implementation depending on platform.

Host Candidate
An ICE candidate derived directly from one of the local machine's network interfaces (e.g., ). Host candidates are gathered first and are the most efficient path when both peers are on the same local network. They expose local IP addresses, which has privacy implications; browsers now often hide them behind mDNS obfuscated hostnames in public facing pages.

I.

ICE (Interactive Connectivity Establishment)
The framework defined in RFC 8445 that WebRTC uses to find a working network path between two peers behind NATs and firewalls. ICE gathers candidate addresses from local interfaces, STUN servers, and TURN relays, then performs connectivity checks on all candidate pairs to find the best usable path. ICE abstracts the complexity of NAT traversal from the application.

ICE Candidate
A transport address (IP:port + protocol) proposed by one peer as a potential communication endpoint. Three types exist: host, server reflexive, and relay (see individual entries). Candidates are signalled to the remote peer and subjected to ICE connectivity checks.

ICE Connection State (iceConnectionState)
A property of RTCPeerConnection reflecting the ICE agent's current status: new, checking, connected, completed, failed, disconnected, or closed. connected means at least one candidate pair works; completed means all checks have finished and the best path is in use. Monitoring this state is essential for detecting mid call network failures.

iceServers
The configuration array passed to, listing STUN and TURN server URLs along with credentials. Without at least one STUN server, peers behind NAT cannot discover their public addresses; without a TURN server, connections through symmetric NAT or strict firewalls will fail.

Insertable Streams
A browser API (formerly "Encoded Transform API") that intercepts encoded audio/video frames as they flow between the codec and the RTP packetizer, exposing them as ReadableStream/WritableStream pairs. Applications use RTCRtpSender.transform and RTCRtpReceiver.transform to insert a TransformStream that can encrypt, decrypt, watermark, or inspect each encoded frame. The primary use case is application layer E2EE over an SFU. Currently most widely supported in Chromium based browsers.

J.

Jitter Buffer
A receiver side buffer that absorbs variation in packet arrival times (jitter) to produce a smooth, evenly spaced audio or video output. Audio uses an adaptive jitter buffer (NetEQ in libwebrtc) that also performs packet loss concealment (PLC). Video uses a separate jitter buffer that also reorders out of order RTP packets before passing frames to the decoder. The buffer trades added latency for reduced glitching.

K.

Keyframe
A fully self contained video frame (intra frame) that can be decoded without reference to any prior frames, unlike predicted (P) or bi predicted (B) frames. Keyframes are larger than predicted frames and are requested at session start, after packet loss causes decoding errors (via PLI), or when a new receiver joins an SFU session. Excessive keyframe requests degrade quality by consuming bitrate budget.

M.

MCU (Multipoint Control Unit)
A server architecture where all participants send media to a central server, which decodes every stream, composites them into a single mixed stream, and re encodes it before sending to each participant. Each participant receives one stream regardless of group size. The trade off is very high server CPU cost (decode + composite + encode) in exchange for clients receiving a single stream. Largely superseded by SFUs for most use cases.

MediaStream
A collection of MediaStreamTrack objects representing a coherent set of media (e.g., the audio and video tracks from a single camera/microphone). Returned by getUserMedia, getDisplayMedia, or constructed manually. A stream can be attached to an HTML or element via or added to an RTCPeerConnection via.

MediaStreamTrack
A single audio or video track within a MediaStream. Tracks have a kind ( or ), a readyState ( or ), and can be enabled/disabled without stopping the underlying source. Tracks are the unit that gets added to, or removed from, an RTCPeerConnection.

Mesh Topology
A peer to peer architecture where every participant establishes a direct WebRTC connection to every other participant. Each peer sends its media N−1 times (once per remote peer) and receives N−1 streams. Simplest to implement (no media server required) but upload bandwidth and CPU scale quadratically; practical only for small sessions (roughly 2, 4 participants).

N.

NACK (Negative Acknowledgement)
A feedback mechanism (RTCP NACK, RFC 4585) where the receiver notifies the sender of specific lost RTP packets by sequence number, prompting retransmission. More bandwidth efficient than full reliability but adds one round trip latency per loss event. Typically used for video; audio usually prefers FEC because the round trip delay for NACK is often longer than the audio playout buffer.

NAT (Network Address Translation)
A technique used by routers to map multiple private IP addresses (e.g., ) to a single public IP, modifying packet headers as they cross the boundary. NAT enables home and corporate networks to share a public IP but prevents incoming unsolicited connections, making direct peer to peer communication difficult. ICE, STUN, and TURN exist specifically to work around NAT.

NAT Traversal
The collection of techniques, hole punching, STUN reflexive address discovery, and TURN relay, that allow peers behind NATs to establish direct (or relayed) connections without manual port forwarding. ICE orchestrates the full traversal process.

O.

Offer
The first SDP document in an exchange, created by the initiating peer via (or automatically via in modern browsers). It enumerates the caller's supported codecs, transport parameters, ICE credentials, and media directions. The remote peer consumes it with setRemoteDescription and responds with an answer.

Opus
The mandatory to implement audio codec for WebRTC (RFC 7587). Opus is open, royalty free, and highly adaptive: it operates from 6 kbps to 510 kbps, covers speech and music, and can dynamically switch between its SILK (speech optimised) and CELT (low latency, music optimised) modes. It supports in band FEC and discontinuous transmission (DTX).

P.

Perfect Negotiation
A design pattern (codified in the W3C WebRTC specification and MDN) for handling SDP offer/answer exchanges in a race free, symmetric way. One peer is designated "polite" and one "impolite". When glare occurs, the polite peer rolls back its pending local description and accepts the incoming offer; the impolite peer ignores the collision and continues. The pattern allows the same code to run on both sides of a call.

PLI (Picture Loss Indication)
An RTCP feedback message (RFC 4585) sent by the receiver to the sender requesting a keyframe because the receiver can no longer decode the video stream (due to packet loss or decoder error). Receiving a PLI forces an immediate I frame insertion, restoring the video at the cost of a temporary bitrate spike.

R.

Relay Candidate
An ICE candidate obtained from a TURN server; all media travels through the TURN relay rather than directly between peers. Relay candidates are the most reliable fallback, they work in virtually all network configurations including symmetric NAT and enterprise firewalls, but add latency and server bandwidth cost. Also called a "TURN candidate."

Renegotiation
The process of modifying an existing WebRTC session, adding or removing tracks, changing codec parameters, performing an ICE restart, after the initial connection is established. Triggered by calling addTrack, removeTrack, or restartIce, which fires onnegotiationneeded, prompting a new offer/answer exchange over the existing signalling channel.

RTCDataChannel
A bi directional channel for arbitrary application data (text or binary) over a WebRTC connection, created with. Built on top of SCTP over DTLS, it supports both reliable (like TCP) and unreliable/ordered configurable modes (like UDP with optional ordering). Useful for file transfer, game state sync, chat, and any non media application data.

RTCPeerConnection
The central WebRTC API object representing a connection between the local peer and one remote peer. It manages ICE negotiation, DTLS handshaking, codec selection, and the sending and receiving of media tracks and data channels. Constructed with where configuration contains iceServers, bundlePolicy, and other options.

RTCRtpReceiver
The object associated with an incoming media track on an RTCPeerConnection. Accessible via or the track event. Provides getStats for inbound RTP statistics and (in browsers supporting Insertable Streams) a transform property for frame level interception.

RTCRtpSender
The object associated with an outgoing media track on an RTCPeerConnection, created when is called. Provides getStats for outbound RTP statistics, setParameters to adjust encoding (bitrate, codec preferences, simulcast layers), and a transform property for Insertable Streams.

RTCRtpTransceiver
A paired RTCRtpSender and RTCRtpReceiver representing a single bidirectional media negotiation slot (one m line in SDP). Created implicitly via addTrack or explicitly via addTransceiver. The direction property (sendrecv, sendonly, recvonly, inactive) controls whether media flows in each direction.

RTX (Retransmission)
A mechanism (RFC 4588) that carries retransmitted RTP packets on a separate SSRC with its own payload type rather than re sending on the original SSRC. This allows receivers and network elements to distinguish original from repair packets, which is important for congestion control accounting. RTX is negotiated in SDP and works in conjunction with NACK.

S.

Scalable Video Coding (SVC)
A video encoding technique that produces a single bitstream with embedded quality or spatial/temporal layers, any subset of which can be decoded independently. Unlike simulcast (separate streams), SVC achieves layer selection with a single encoder pass. VP9 SVC and AV1 SVC (via the Dependency Descriptor extension) are supported in some WebRTC implementations; H.264 SVC is less common in WebRTC contexts.

SCTP (Stream Control Transmission Protocol)
The transport protocol underlying RTCDataChannel. WebRTC encapsulates SCTP inside DTLS (over UDP/ICE), giving it encryption and NAT traversal for free. SCTP natively supports multiple independent streams (data channels), configurable reliability (reliable, unreliable, partially reliable with max retransmissions or max lifetime), and message framing.

SDP (Session Description Protocol)
A text based format (RFC 8866) used in WebRTC to describe the media capabilities, transport parameters, and ICE credentials of a session. An SDP document consists of session level and per media section (m line) attributes. Despite its name, SDP is not a protocol, it does not specify how to transport the description, which is left to the signalling mechanism.

Secure Context
A browser execution environment (HTTPS origin or localhost) in which security sensitive APIs like getUserMedia, RTCPeerConnection, and the Web Crypto API are available. Browsers block camera/microphone access on plain HTTP origins to prevent eavesdropping. Always deploy WebRTC applications over HTTPS.

Selective Forwarding Unit (SFU)
A media server architecture where each participant sends their media to the server, which forwards individual streams (or spatial/temporal layers) selectively to each receiver, without decoding or compositing. Because there is no transcoding, SFUs are far less CPU intensive than MCUs and can scale to many participants. The SFU terminates DTLS, which means standard SRTP is not truly end to end; Insertable Streams can restore E2EE on top of an SFU.

Server Side Recording
Capturing a WebRTC session's media on a server rather than at a client endpoint. Typically implemented by connecting a recording bot as a participant to an SFU, or by the SFU internally recording the individual or mixed streams. Requires the server to participate in ICE/DTLS, so it cannot trivially be done on a plain RTP tap without the cooperation of the WebRTC stack.

Server Reflexive Candidate
An ICE candidate that represents the peer's public IP:port as observed by a STUN server on the internet. Discovered by sending a STUN Binding Request to a STUN server, which reflects the packet's source address in the response. Allows two peers behind different NATs to attempt a direct connection using hole punching.

Session Description
The complete SDP blob attached to RTCSessionDescription, encapsulating the type (offer or answer) and the SDP string. Passed to setLocalDescription and setRemoteDescription. In modern browsers, calling setLocalDescription with no argument auto generates the appropriate session description based on the current connection state.

SFU Cascading
An architecture in which multiple SFU nodes are interconnected, each serving a geographic region or subset of participants, and forwarding selected streams between nodes. Cascading reduces the distance media must travel for large or globally distributed sessions and avoids single server bandwidth bottlenecks. Requires custom signalling or a distributed media plane protocol to coordinate routing.

Signaling
The out of band process of exchanging session descriptions (SDP offers and answers) and ICE candidates between peers before and during a WebRTC connection. WebRTC deliberately does not specify a signalling protocol, applications are free to use WebSocket, HTTP long polling, SSE, XMPP, or any other channel. Signalling carries only control messages; actual media flows over the peer to peer ICE/DTLS path.

Signaling Server
A server that relays signalling messages (SDP and ICE candidates) between peers who do not yet have a direct connection. It has no involvement in the media path once the WebRTC connection is established. Often implemented with WebSocket for low latency, bidirectional message delivery. Can be as simple as a Node.js process with the ws library.

Simulcast
A technique where the sender encodes and transmits the same video source at multiple resolutions and/or bitrates simultaneously on separate RTP SSRCs. An SFU can then forward different layers to different receivers based on their bandwidth and display size, without re encoding. Negotiated in SDP using the and attributes. Enabled per sender via with multiple encodings.

SRTP (Secure Real time Transport Protocol)
The encrypted form of RTP (RFC 3711). SRTP uses symmetric keys (derived from DTLS in WebRTC) to provide confidentiality (AES CTR or AES GCM encryption) and message authentication for media packets, preventing eavesdropping and tampering. All WebRTC media is transmitted as SRTP; plain RTP is not permitted.

STUN (Session Traversal Utilities for NAT)
A lightweight protocol (RFC 5389) that allows a peer to discover its public IP address and port by querying a STUN server on the internet. The server echoes the source address of the incoming request back to the peer. STUN alone is sufficient for NAT traversal when both peers are behind "cone" NATs that allow unsolicited incoming packets to punch through; it is insufficient for symmetric NAT.

Symmetric NAT
A NAT type that maps each unique (internal IP, internal port, external IP, external port) tuple to a distinct external port, meaning the public port seen by a STUN server differs from the port that would be used when sending directly to a peer. Because the mapping is destination dependent, hole punching fails and a TURN relay is required for connectivity.

T.

Trickle ICE
An optimisation (RFC 8838) where ICE candidates are sent to the remote peer incrementally as they are discovered (via onicecandidate), rather than waiting for all gathering to complete before sending the offer. This dramatically reduces connection setup time because connectivity checks can begin while slower candidates (e.g., TURN relay candidates) are still being gathered.

Transport Wide Congestion Control (TWCC)
An RTP header extension and RTCP feedback mechanism (IETF RFC 8888, ) where the receiver timestamps every incoming packet with a common sequence number and reports arrival times back to the sender. The sender uses these reports as input to GCC to compute precise per packet one way delay gradients for bandwidth estimation. TWCC is more accurate than per stream RTCP RR because it sees all packets on a shared transport.

TURN (Traversal Using Relays around NAT)
A protocol (RFC 5766) that provides a cloud relay for WebRTC media when direct peer to peer connectivity cannot be established. Both peers connect to the TURN server, which forwards packets between them. TURN always works but adds round trip latency proportional to server distance and consumes server bandwidth equal to the full media bitrate for every relayed session. Credentials (username + password or time limited tokens) are required to prevent abuse.

V.

VP8
An open, royalty free video codec developed by Google and donated to the WebRTC project. VP8 was the original mandatory to implement video codec in early WebRTC and remains widely supported, though VP9 and AV1 offer better compression at equivalent quality.

VP9
Google's successor to VP8, offering significantly better compression efficiency (roughly 30, 50% bitrate reduction at the same quality) and supporting SVC spatial and temporal scalability. VP9 is widely implemented in WebRTC stacks and is a common default choice for video conferencing over SFUs that need layer selection.

W.

WebRTC (Web Real Time Communication)
A collection of browser APIs and network protocols standardised by the W3C (JavaScript API) and IETF (underlying protocols) that enable real time audio, video, and data communication directly between browsers and devices, without plugins. Core APIs include RTCPeerConnection, RTCDataChannel, getUserMedia, and getDisplayMedia. WebRTC mandates encryption (DTLS SRTP), NAT traversal (ICE), and secure contexts.

WebSocket
A full duplex, persistent TCP connection between browser and server, established via an HTTP upgrade request (RFC 6455). Frequently chosen as the transport for a WebRTC signalling server because it provides low latency, bidirectional message delivery that suits the real time exchange of SDP and ICE candidates. Not part of WebRTC itself, any transport capable of delivering ordered messages can serve as a signalling channel.

webrtc internals
A diagnostic page built into Chromium based browsers  that displays real time graphs and raw dumps of getStats data for every active RTCPeerConnection on the machine. Essential for debugging issues with bandwidth estimation, packet loss, ICE failures, codec parameters, and DTLS negotiation without writing any application code.

Sources consulted: MDN Web Docs (June 2025 revision), W3C TR/webrtc, RFC 8445 (ICE), RFC 5389 (STUN), RFC 5766 (TURN), RFC 8838 (Trickle ICE), RFC 5764 (DTLS SRTP), RFC 3711 (SRTP), RFC 4588 (RTX), RFC 4585 (NACK/PLI), RFC 7587 (Opus), RFC 8866 (SDP), IETF draft ietf rmcat gcc, IETF draft holmer rmcat transport wide cc extensions, webrtcHacks, webrtc.org, MDN perfect negotiation guide.
