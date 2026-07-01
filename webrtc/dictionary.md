# WebRTC — Peer-to-Peer Media and Data: Dictionary

> Alphabetically sorted glossary of every major term of art in the WebRTC stack.
> Definitions are plain and precise; analogies appear where they help.
> Last verified against MDN, W3C TR/webrtc, and RFC references — June 2026.

---

## A

**Answer**
The SDP document a callee generates in response to an offer, describing the subset of capabilities it accepts. The answer completes the offer/answer exchange and allows both peers to derive a shared understanding of codecs, transport parameters, and ICE credentials. Calling `pc.setLocalDescription(answer)` on the callee and `pc.setRemoteDescription(answer)` on the caller finalises the negotiation.

**AV1**
An open, royalty-free video codec developed by the Alliance for Open Media, offering significantly better compression efficiency than VP9 and H.264 at equivalent visual quality. Browser support has grown steadily and AV1 is increasingly preferred for bandwidth-constrained scenarios; hardware acceleration is still maturing on some platforms (check current browser compatibility tables).

---

## B

**Bandwidth Estimation**
The ongoing process by which a WebRTC sender dynamically adjusts its transmission rate to match available network capacity. Inputs include receiver feedback (RTCP Receiver Reports, TWCC feedback), observed packet loss, and one-way delay trends. The output is a target bitrate fed to the codec's rate controller. See also: Google Congestion Control, TWCC.

**BUNDLE**
An SDP negotiation extension (RFC 8843) that multiplexes all media and data tracks over a single transport (port). Without BUNDLE each track would require its own DTLS handshake and ICE component; with it, all share one. Enabled by default in modern browsers via `bundlePolicy: 'max-bundle'`.

---

## C

**Candidate Pair**
A combination of one local ICE candidate and one remote ICE candidate that ICE attempts to use as a communication path. ICE performs a connectivity check (a STUN Binding Request) on each pair; the pair that succeeds and yields the best priority becomes the nominated pair used for actual media.

**Codec Negotiation**
The process, carried out inside SDP, by which two peers agree on which audio and video codecs to use. Each peer lists its supported codecs with preference order in the SDP offer; the answerer selects from that list. The intersection and ordering in the answer determines the active codec for the session.

**Connection State** (`connectionState`)
A high-level summary of the overall RTCPeerConnection health, exposed as `pc.connectionState`. Values are `new`, `connecting`, `connected`, `disconnected`, `failed`, and `closed`. It aggregates the states of all underlying DTLS transports and differs from the more granular `iceConnectionState`.

**coturn**
The most widely deployed open-source TURN/STUN server implementation. It implements RFC 5766 (TURN) and RFC 5389 (STUN) and supports TCP, UDP, and TLS/DTLS transports. Operators self-host coturn to provide relay services when direct peer-to-peer paths are blocked by NAT or firewalls.

**CPaaS (Communications Platform as a Service)**
A cloud vendor that exposes real-time communication primitives (voice, video, messaging) via APIs, abstracting away the infrastructure complexity of running STUN/TURN servers, SFUs, and recording pipelines. Examples include Twilio, Daily, Vonage, and Agora. CPaaS providers typically charge per participant-minute or per GB of media relayed.

---

## D

**DTLS (Datagram Transport Layer Security)**
A variant of TLS adapted for datagram (UDP) transport, standardised in RFC 6347 (DTLS 1.2) and RFC 9147 (DTLS 1.3). WebRTC mandates DTLS for every ICE transport to authenticate peers and negotiate keying material. The DTLS handshake produces the keys used to encrypt the subsequent SRTP media stream.

**DTLS Fingerprint**
A hash (typically SHA-256) of the peer's DTLS certificate, embedded in the SDP `a=fingerprint:` attribute. Before accepting media, each side verifies that the certificate presented during the DTLS handshake matches the fingerprint exchanged via signalling. This binds the encrypted media channel to the authenticated signalling exchange, preventing MITM attacks.

**DTLS-SRTP**
The combination of DTLS handshake and SRTP media encryption specified in RFC 5764. DTLS is used solely to establish keys; once the handshake completes, those keys are extracted (via RFC 5705 keying material exporters) and loaded into SRTP for the actual packet-by-packet encryption of audio and video. WebRTC mandates DTLS-SRTP; plain SRTP with pre-shared keys is not permitted.

---

## E

**End-to-End Encryption (E2EE)**
Encryption where only the communicating endpoints hold decryption keys. Standard WebRTC DTLS-SRTP encrypts the hop between each peer and any relay, but an SFU terminates DTLS and can theoretically inspect media. True E2EE requires an additional application-layer encryption pass — typically implemented with the Insertable Streams API — so that the SFU forwards opaque ciphertext it cannot decrypt.

---

## F

**FEC (Forward Error Correction)**
A proactive packet-loss recovery technique in which redundant repair data is sent alongside the primary stream, allowing the receiver to reconstruct lost packets without a retransmission round-trip. WebRTC audio commonly uses Opus in-band FEC and RED (RFC 2198) redundancy. Video FEC uses FlexFEC (RFC 8627) or ULPFEC. Trades bandwidth overhead for lower recovery latency compared to NACK/RTX.

---

## G

**GCC (Google Congestion Control)**
The bandwidth estimation algorithm developed by Google and used in WebRTC implementations (Chrome, libwebrtc). GCC combines a delay-based estimator (tracking inter-packet arrival time trends using a Kalman filter) with a loss-based estimator; the final target bitrate is the minimum of the two estimates. Specified in the IETF draft `draft-ietf-rmcat-gcc`.

**getStats()**
The `RTCPeerConnection.getStats()` method returns a promise resolving to an `RTCStatsReport` — a map of stat objects covering ICE candidates, RTP streams, codecs, network transport, and more. Key fields for debugging include `packetsLost`, `jitter`, `roundTripTime`, `framesPerSecond`, and `availableOutgoingBitrate`. The canonical in-browser tool that consumes this data is `chrome://webrtc-internals`.

**getUserMedia()**
`navigator.mediaDevices.getUserMedia(constraints)` — the browser API that requests access to the user's camera and/or microphone and returns a promise resolving to a `MediaStream`. It must be called from a secure context. The `constraints` object specifies desired properties such as resolution, frame rate, device ID, and echo cancellation. Defined in the Media Capture and Streams specification, separate from the core WebRTC spec.

**Glare**
A signalling collision that occurs when both peers simultaneously send an offer, leaving each in a state where it has a local offer pending while also receiving a remote offer. Without a resolution strategy, both peers can become stuck. Perfect negotiation resolves glare by designating one peer as "polite" (rolls back its local offer) and one as "impolite" (ignores the incoming offer).

**Google Congestion Control**
See **GCC**.

---

## H

**H.264**
A widely supported, patent-encumbered video codec (also called AVC/MPEG-4 Part 10). Hardware encode/decode acceleration is nearly universal on mobile and desktop, making it a practical default for interoperability, especially in environments that require gateway integration with legacy SIP/video systems. Browsers typically include it but may require a license-bearing implementation depending on platform.

**Host Candidate**
An ICE candidate derived directly from one of the local machine's network interfaces (e.g., `192.168.1.42:54321`). Host candidates are gathered first and are the most efficient path when both peers are on the same local network. They expose local IP addresses, which has privacy implications; browsers now often hide them behind mDNS-obfuscated hostnames in public-facing pages.

---

## I

**ICE (Interactive Connectivity Establishment)**
The framework defined in RFC 8445 that WebRTC uses to find a working network path between two peers behind NATs and firewalls. ICE gathers candidate addresses from local interfaces, STUN servers, and TURN relays, then performs connectivity checks on all candidate pairs to find the best usable path. ICE abstracts the complexity of NAT traversal from the application.

**ICE Candidate**
A transport address (IP:port + protocol) proposed by one peer as a potential communication endpoint. Three types exist: host, server-reflexive, and relay (see individual entries). Candidates are signalled to the remote peer and subjected to ICE connectivity checks.

**ICE Connection State** (`iceConnectionState`)
A property of `RTCPeerConnection` reflecting the ICE agent's current status: `new`, `checking`, `connected`, `completed`, `failed`, `disconnected`, or `closed`. `connected` means at least one candidate pair works; `completed` means all checks have finished and the best path is in use. Monitoring this state is essential for detecting mid-call network failures.

**iceServers**
The configuration array passed to `new RTCPeerConnection({ iceServers: [...] })`, listing STUN and TURN server URLs along with credentials. Without at least one STUN server, peers behind NAT cannot discover their public addresses; without a TURN server, connections through symmetric NAT or strict firewalls will fail.

**Insertable Streams**
A browser API (formerly "Encoded Transform API") that intercepts encoded audio/video frames as they flow between the codec and the RTP packetizer, exposing them as `ReadableStream`/`WritableStream` pairs. Applications use `RTCRtpSender.transform` and `RTCRtpReceiver.transform` to insert a `TransformStream` that can encrypt, decrypt, watermark, or inspect each encoded frame. The primary use case is application-layer E2EE over an SFU. Currently most widely supported in Chromium-based browsers.

---

## J

**Jitter Buffer**
A receiver-side buffer that absorbs variation in packet arrival times (jitter) to produce a smooth, evenly-spaced audio or video output. Audio uses an adaptive jitter buffer (NetEQ in libwebrtc) that also performs packet loss concealment (PLC). Video uses a separate jitter buffer that also reorders out-of-order RTP packets before passing frames to the decoder. The buffer trades added latency for reduced glitching.

---

## K

**Keyframe**
A fully self-contained video frame (intra-frame) that can be decoded without reference to any prior frames, unlike predicted (P) or bi-predicted (B) frames. Keyframes are larger than predicted frames and are requested at session start, after packet loss causes decoding errors (via PLI), or when a new receiver joins an SFU session. Excessive keyframe requests degrade quality by consuming bitrate budget.

---

## M

**MCU (Multipoint Control Unit)**
A server architecture where all participants send media to a central server, which decodes every stream, composites them into a single mixed stream, and re-encodes it before sending to each participant. Each participant receives one stream regardless of group size. The trade-off is very high server CPU cost (decode + composite + encode) in exchange for clients receiving a single stream. Largely superseded by SFUs for most use cases.

**MediaStream**
A collection of `MediaStreamTrack` objects representing a coherent set of media (e.g., the audio and video tracks from a single camera/microphone). Returned by `getUserMedia()`, `getDisplayMedia()`, or constructed manually. A stream can be attached to an HTML `<video>` or `<audio>` element via `element.srcObject = stream` or added to an `RTCPeerConnection` via `pc.addTrack()`.

**MediaStreamTrack**
A single audio or video track within a `MediaStream`. Tracks have a `kind` (`"audio"` or `"video"`), a `readyState` (`"live"` or `"ended"`), and can be enabled/disabled without stopping the underlying source. Tracks are the unit that gets added to, or removed from, an `RTCPeerConnection`.

**Mesh Topology**
A peer-to-peer architecture where every participant establishes a direct WebRTC connection to every other participant. Each peer sends its media N−1 times (once per remote peer) and receives N−1 streams. Simplest to implement (no media server required) but upload bandwidth and CPU scale quadratically; practical only for small sessions (roughly 2–4 participants).

---

## N

**NACK (Negative Acknowledgement)**
A feedback mechanism (RTCP NACK, RFC 4585) where the receiver notifies the sender of specific lost RTP packets by sequence number, prompting retransmission. More bandwidth-efficient than full reliability but adds one round-trip latency per loss event. Typically used for video; audio usually prefers FEC because the round-trip delay for NACK is often longer than the audio playout buffer.

**NAT (Network Address Translation)**
A technique used by routers to map multiple private IP addresses (e.g., `192.168.x.x`) to a single public IP, modifying packet headers as they cross the boundary. NAT enables home and corporate networks to share a public IP but prevents incoming unsolicited connections, making direct peer-to-peer communication difficult. ICE, STUN, and TURN exist specifically to work around NAT.

**NAT Traversal**
The collection of techniques — hole-punching, STUN reflexive address discovery, and TURN relay — that allow peers behind NATs to establish direct (or relayed) connections without manual port forwarding. ICE orchestrates the full traversal process.

---

## O

**Offer**
The first SDP document in an exchange, created by the initiating peer via `pc.createOffer()` (or automatically via `pc.setLocalDescription()` in modern browsers). It enumerates the caller's supported codecs, transport parameters, ICE credentials, and media directions. The remote peer consumes it with `setRemoteDescription()` and responds with an answer.

**Opus**
The mandatory-to-implement audio codec for WebRTC (RFC 7587). Opus is open, royalty-free, and highly adaptive: it operates from 6 kbps to 510 kbps, covers speech and music, and can dynamically switch between its SILK (speech-optimised) and CELT (low-latency, music-optimised) modes. It supports in-band FEC and discontinuous transmission (DTX).

---

## P

**Perfect Negotiation**
A design pattern (codified in the W3C WebRTC specification and MDN) for handling SDP offer/answer exchanges in a race-free, symmetric way. One peer is designated "polite" and one "impolite". When glare occurs, the polite peer rolls back its pending local description and accepts the incoming offer; the impolite peer ignores the collision and continues. The pattern allows the same code to run on both sides of a call.

**PLI (Picture Loss Indication)**
An RTCP feedback message (RFC 4585) sent by the receiver to the sender requesting a keyframe because the receiver can no longer decode the video stream (due to packet loss or decoder error). Receiving a PLI forces an immediate I-frame insertion, restoring the video at the cost of a temporary bitrate spike.

---

## R

**Relay Candidate**
An ICE candidate obtained from a TURN server; all media travels through the TURN relay rather than directly between peers. Relay candidates are the most reliable fallback — they work in virtually all network configurations including symmetric NAT and enterprise firewalls — but add latency and server bandwidth cost. Also called a "TURN candidate."

**Renegotiation**
The process of modifying an existing WebRTC session — adding or removing tracks, changing codec parameters, performing an ICE restart — after the initial connection is established. Triggered by calling `addTrack()`, `removeTrack()`, or `restartIce()`, which fires `onnegotiationneeded`, prompting a new offer/answer exchange over the existing signalling channel.

**RTCDataChannel**
A bi-directional channel for arbitrary application data (text or binary) over a WebRTC connection, created with `pc.createDataChannel(label, options)`. Built on top of SCTP-over-DTLS, it supports both reliable (like TCP) and unreliable/ordered-configurable modes (like UDP with optional ordering). Useful for file transfer, game state sync, chat, and any non-media application data.

**RTCPeerConnection**
The central WebRTC API object representing a connection between the local peer and one remote peer. It manages ICE negotiation, DTLS handshaking, codec selection, and the sending and receiving of media tracks and data channels. Constructed with `new RTCPeerConnection(configuration)` where `configuration` contains `iceServers`, `bundlePolicy`, and other options.

**RTCRtpReceiver**
The object associated with an incoming media track on an `RTCPeerConnection`. Accessible via `pc.getReceivers()` or the `track` event. Provides `getStats()` for inbound RTP statistics and (in browsers supporting Insertable Streams) a `transform` property for frame-level interception.

**RTCRtpSender**
The object associated with an outgoing media track on an `RTCPeerConnection`, created when `pc.addTrack()` is called. Provides `getStats()` for outbound RTP statistics, `setParameters()` to adjust encoding (bitrate, codec preferences, simulcast layers), and a `transform` property for Insertable Streams.

**RTCRtpTransceiver**
A paired `RTCRtpSender` and `RTCRtpReceiver` representing a single bidirectional media negotiation slot (one m-line in SDP). Created implicitly via `addTrack()` or explicitly via `addTransceiver()`. The `direction` property (`sendrecv`, `sendonly`, `recvonly`, `inactive`) controls whether media flows in each direction.

**RTX (Retransmission)**
A mechanism (RFC 4588) that carries retransmitted RTP packets on a separate SSRC with its own payload type rather than re-sending on the original SSRC. This allows receivers and network elements to distinguish original from repair packets, which is important for congestion control accounting. RTX is negotiated in SDP and works in conjunction with NACK.

---

## S

**Scalable Video Coding (SVC)**
A video encoding technique that produces a single bitstream with embedded quality or spatial/temporal layers, any subset of which can be decoded independently. Unlike simulcast (separate streams), SVC achieves layer selection with a single encoder pass. VP9 SVC and AV1 SVC (via the Dependency Descriptor extension) are supported in some WebRTC implementations; H.264 SVC is less common in WebRTC contexts.

**SCTP (Stream Control Transmission Protocol)**
The transport protocol underlying `RTCDataChannel`. WebRTC encapsulates SCTP inside DTLS (over UDP/ICE), giving it encryption and NAT traversal for free. SCTP natively supports multiple independent streams (data channels), configurable reliability (reliable, unreliable, partially reliable with max retransmissions or max lifetime), and message framing.

**SDP (Session Description Protocol)**
A text-based format (RFC 8866) used in WebRTC to describe the media capabilities, transport parameters, and ICE credentials of a session. An SDP document consists of session-level and per-media-section (m-line) attributes. Despite its name, SDP is not a protocol — it does not specify how to transport the description, which is left to the signalling mechanism.

**Secure Context**
A browser execution environment (HTTPS origin or `localhost`) in which security-sensitive APIs like `getUserMedia()`, `RTCPeerConnection`, and the Web Crypto API are available. Browsers block camera/microphone access on plain HTTP origins to prevent eavesdropping. Always deploy WebRTC applications over HTTPS.

**Selective Forwarding Unit (SFU)**
A media server architecture where each participant sends their media to the server, which forwards individual streams (or spatial/temporal layers) selectively to each receiver — without decoding or compositing. Because there is no transcoding, SFUs are far less CPU-intensive than MCUs and can scale to many participants. The SFU terminates DTLS, which means standard SRTP is not truly end-to-end; Insertable Streams can restore E2EE on top of an SFU.

**Server-Side Recording**
Capturing a WebRTC session's media on a server rather than at a client endpoint. Typically implemented by connecting a recording bot as a participant to an SFU, or by the SFU internally recording the individual or mixed streams. Requires the server to participate in ICE/DTLS, so it cannot trivially be done on a plain RTP tap without the cooperation of the WebRTC stack.

**Server-Reflexive Candidate**
An ICE candidate that represents the peer's public IP:port as observed by a STUN server on the internet. Discovered by sending a STUN Binding Request to a STUN server, which reflects the packet's source address in the response. Allows two peers behind different NATs to attempt a direct connection using hole-punching.

**Session Description**
The complete SDP blob attached to `RTCSessionDescription`, encapsulating the type (`offer` or `answer`) and the SDP string. Passed to `setLocalDescription()` and `setRemoteDescription()`. In modern browsers, calling `setLocalDescription()` with no argument auto-generates the appropriate session description based on the current connection state.

**SFU Cascading**
An architecture in which multiple SFU nodes are interconnected, each serving a geographic region or subset of participants, and forwarding selected streams between nodes. Cascading reduces the distance media must travel for large or globally distributed sessions and avoids single-server bandwidth bottlenecks. Requires custom signalling or a distributed media plane protocol to coordinate routing.

**Signaling**
The out-of-band process of exchanging session descriptions (SDP offers and answers) and ICE candidates between peers before and during a WebRTC connection. WebRTC deliberately does not specify a signalling protocol — applications are free to use WebSocket, HTTP long-polling, SSE, XMPP, or any other channel. Signalling carries only control messages; actual media flows over the peer-to-peer ICE/DTLS path.

**Signaling Server**
A server that relays signalling messages (SDP and ICE candidates) between peers who do not yet have a direct connection. It has no involvement in the media path once the WebRTC connection is established. Often implemented with WebSocket for low-latency, bidirectional message delivery. Can be as simple as a Node.js process with the `ws` library.

**Simulcast**
A technique where the sender encodes and transmits the same video source at multiple resolutions and/or bitrates simultaneously on separate RTP SSRCs. An SFU can then forward different layers to different receivers based on their bandwidth and display size, without re-encoding. Negotiated in SDP using the `a=rid` and `a=simulcast` attributes. Enabled per-sender via `RTCRtpSender.setParameters()` with multiple `encodings`.

**SRTP (Secure Real-time Transport Protocol)**
The encrypted form of RTP (RFC 3711). SRTP uses symmetric keys (derived from DTLS in WebRTC) to provide confidentiality (AES-CTR or AES-GCM encryption) and message authentication for media packets, preventing eavesdropping and tampering. All WebRTC media is transmitted as SRTP; plain RTP is not permitted.

**STUN (Session Traversal Utilities for NAT)**
A lightweight protocol (RFC 5389) that allows a peer to discover its public IP address and port by querying a STUN server on the internet. The server echoes the source address of the incoming request back to the peer. STUN alone is sufficient for NAT traversal when both peers are behind "cone" NATs that allow unsolicited incoming packets to punch through; it is insufficient for symmetric NAT.

**Symmetric NAT**
A NAT type that maps each unique (internal IP, internal port, external IP, external port) tuple to a distinct external port, meaning the public port seen by a STUN server differs from the port that would be used when sending directly to a peer. Because the mapping is destination-dependent, hole-punching fails and a TURN relay is required for connectivity.

---

## T

**Trickle ICE**
An optimisation (RFC 8838) where ICE candidates are sent to the remote peer incrementally as they are discovered (via `onicecandidate`), rather than waiting for all gathering to complete before sending the offer. This dramatically reduces connection setup time because connectivity checks can begin while slower candidates (e.g., TURN relay candidates) are still being gathered.

**Transport-Wide Congestion Control (TWCC)**
An RTP header extension and RTCP feedback mechanism (IETF RFC 8888, `draft-holmer-rmcat-transport-wide-cc-extensions`) where the receiver timestamps every incoming packet with a common sequence number and reports arrival times back to the sender. The sender uses these reports as input to GCC to compute precise per-packet one-way delay gradients for bandwidth estimation. TWCC is more accurate than per-stream RTCP RR because it sees all packets on a shared transport.

**TURN (Traversal Using Relays around NAT)**
A protocol (RFC 5766) that provides a cloud relay for WebRTC media when direct peer-to-peer connectivity cannot be established. Both peers connect to the TURN server, which forwards packets between them. TURN always works but adds round-trip latency proportional to server distance and consumes server bandwidth equal to the full media bitrate for every relayed session. Credentials (username + password or time-limited tokens) are required to prevent abuse.

---

## V

**VP8**
An open, royalty-free video codec developed by Google and donated to the WebRTC project. VP8 was the original mandatory-to-implement video codec in early WebRTC and remains widely supported, though VP9 and AV1 offer better compression at equivalent quality.

**VP9**
Google's successor to VP8, offering significantly better compression efficiency (roughly 30–50% bitrate reduction at the same quality) and supporting SVC spatial and temporal scalability. VP9 is widely implemented in WebRTC stacks and is a common default choice for video conferencing over SFUs that need layer selection.

---

## W

**WebRTC (Web Real-Time Communication)**
A collection of browser APIs and network protocols standardised by the W3C (JavaScript API) and IETF (underlying protocols) that enable real-time audio, video, and data communication directly between browsers and devices, without plugins. Core APIs include `RTCPeerConnection`, `RTCDataChannel`, `getUserMedia()`, and `getDisplayMedia()`. WebRTC mandates encryption (DTLS-SRTP), NAT traversal (ICE), and secure contexts.

**WebSocket**
A full-duplex, persistent TCP connection between browser and server, established via an HTTP upgrade request (RFC 6455). Frequently chosen as the transport for a WebRTC signalling server because it provides low-latency, bidirectional message delivery that suits the real-time exchange of SDP and ICE candidates. Not part of WebRTC itself — any transport capable of delivering ordered messages can serve as a signalling channel.

**webrtc-internals**
A diagnostic page built into Chromium-based browsers (`chrome://webrtc-internals`) that displays real-time graphs and raw dumps of `getStats()` data for every active `RTCPeerConnection` on the machine. Essential for debugging issues with bandwidth estimation, packet loss, ICE failures, codec parameters, and DTLS negotiation without writing any application code.

---

*Sources consulted: MDN Web Docs (June 2025 revision), W3C TR/webrtc, RFC 8445 (ICE), RFC 5389 (STUN), RFC 5766 (TURN), RFC 8838 (Trickle ICE), RFC 5764 (DTLS-SRTP), RFC 3711 (SRTP), RFC 4588 (RTX), RFC 4585 (NACK/PLI), RFC 7587 (Opus), RFC 8866 (SDP), IETF draft-ietf-rmcat-gcc, IETF draft-holmer-rmcat-transport-wide-cc-extensions, webrtcHacks, webrtc.org, MDN perfect negotiation guide.*
