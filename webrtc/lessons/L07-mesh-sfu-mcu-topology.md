# Mesh vs SFU vs MCU: Why P2P Doesn't Scale

> **The architect's pivot point**: Computing why mesh collapses, how an SFU's "upload once, forward many" model fixes it, and where MCU earns its CPU bill — so you arrive at a topology choice you can defend instead of one you cargo-culted.

**Tier:** Advanced  ·  **Lesson handle:** Produce a topology decision matrix and back-of-envelope bandwidth math for 2, 5, and 50 participants under mesh vs SFU vs MCU, and defend in writing the participant count at which you would abandon mesh for an SFU.

---

## Intuition

Imagine you're at a dinner party and everyone at the table wants to talk to everyone else simultaneously. With two people it's simple: you face each other and converse. Add a third person and you manage three bilateral conversations. Add a fifth person, and suddenly everyone is shouting across the table directly at every other person at the same time, at full volume, sustaining four separate conversations concurrently. By the time you reach ten people, the table is pandemonium — not because any one person's voice is louder, but because every single person must project to nine others simultaneously while also listening to nine separate voices. Your throat gives out. Your ears give out. The party collapses.

That is mesh topology in a video call. Every participant maintains a direct peer connection to every other participant, sending their camera and microphone stream over each one. It is the purest expression of WebRTC's peer-to-peer design, and it is exactly why that design does not survive a group larger than a dinner-party sidebar.

The SFU is the arrival of a professional conference moderator with a PA system: everyone talks into one microphone, the moderator routes audio to whoever needs to hear it, and your throat only has to project once regardless of room size. The MCU is a TV studio director who takes everyone's feeds, cuts them together into a single composite frame, and hands every viewer one channel — cheap on the viewer's end, but the studio burns serious CPU mixing and encoding in real time.

Understanding these three topologies at a mechanical level — not just their names, but the exact resource consumption they generate at each participant count — is the skill that separates engineers who copy a conference demo from architects who can say, with numbers behind them, *when* to change the structure of a system.

```mermaid
flowchart TD
    subgraph Mesh["Mesh — every peer connects to every peer"]
        A1((A)) --- B1((B))
        A1 --- C1((C))
        A1 --- D1((D))
        B1 --- C1
        B1 --- D1
        C1 --- D1
    end

    subgraph SFU_["SFU — one upload each, server forwards"]
        A2((A)) --> S1[SFU]
        B2((B)) --> S1
        C2((C)) --> S1
        D2((D)) --> S1
        S1 --> A2
        S1 --> B2
        S1 --> C2
        S1 --> D2
    end

    subgraph MCU_["MCU — server decodes, mixes, re-encodes"]
        A3((A)) --> M1[MCU]
        B3((B)) --> M1
        C3((C)) --> M1
        D3((D)) --> M1
        M1 -->|one composite stream| A3
        M1 -->|one composite stream| B3
        M1 -->|one composite stream| C3
        M1 -->|one composite stream| D3
    end
```

*Mesh's edge count grows with the square of participants; SFU and MCU both collapse every peer down to one connection, but only MCU collapses the stream count too.*

---

## What's actually happening

### Mesh: the combinatorial trap

In a full mesh, every peer holds `N - 1` RTCPeerConnection instances, where N is the total participant count. Each connection carries at minimum one video track and one audio track in each direction.

**Connections count:**

```
Total peer connections in the room = N × (N - 1) / 2
```

For N = 2: 1 connection. For N = 5: 10 connections. For N = 10: 45 connections. For N = 50: 1,225 connections.

**Per-participant bandwidth:**

Each peer must upload its stream to every other participant, and download a stream from every other participant. If a single stream costs `B` bandwidth (combined audio + video):

```
Per-peer uplink   = B × (N - 1)
Per-peer downlink = B × (N - 1)
Per-peer total    = 2B × (N - 1)
```

The uplink figure is the killer. Most consumer internet connections are asymmetric: download capacity is 5–10× higher than upload capacity. A participant on a 10 Mbps upload connection sending 1 Mbps video per stream hits the ceiling at N = 11. Even at 500 kbps per stream they cap out around N = 21 — and that assumes their CPU can handle encoding to that many simultaneous connections, which it cannot comfortably do past 4–6.

**CPU at the sender:**

WebRTC uses software (or hardware-accelerated) codec pipelines. Encoding one stream is cheap. Encoding the same media into N - 1 simultaneous connections is not linear — the browser still has to manage N - 1 separate RTCP feedback loops, loss recovery states, and congestion-control algorithms. In practice, Chrome and Firefox begin to exhibit frame-drop and quality degradation past 4–5 active peer connections on a typical laptop.

**CPU at the receiver:**

Each received stream requires a decode pipeline. Ten streams means ten simultaneous software decoders. Even if hardware decoding is available, the browser has to manage layout, compositor pipeline, and display refresh for ten separate video elements simultaneously. The receiving end degrades at roughly the same participant count as the sending end.

**Connections are not free:**

Every RTCPeerConnection requires ICE, DTLS, and SRTP setup (covered in L04 and L06). In a 10-person mesh, each new joiner must complete 9 DTLS handshakes. Reconnection events cascade: if a peer's IP changes, all N - 1 connections for that peer restart ICE simultaneously. The signaling load scales quadratically too: adding the 10th participant requires broadcasting 9 new offer/answer exchanges.

### SFU: upload once, forward many

A Selective Forwarding Unit is a media server that receives exactly one inbound stream per participant and forwards packet copies to all other participants. The key word is *forwards*: the SFU operates at the RTP packet level, below the codec. It does not decode or re-encode. It reads the RTP header, decides which subscriber should receive this packet, copies the payload, and sends it. This is a fundamentally cheaper operation than transcoding.

**Per-participant bandwidth:**

```
Per-peer uplink   = B          (one copy to the SFU, regardless of N)
Per-peer downlink = B × (N - 1) (one stream from each other participant)
```

The uplink is now constant. Upload bandwidth pressure is eliminated. A participant on a 1 Mbps upload sends 1 Mbps whether the room has 5 people or 500. Downlink still scales with N, but download capacity is generally much larger and can be managed with simulcast and adaptive bitrate (more on that in L08).

**Server bandwidth:**

The SFU now bears the forwarding cost. For N participants each uploading at B:

```
SFU inbound  = B × N
SFU outbound = B × N × (N - 1)    ← this is large
```

For 50 participants at 1 Mbps each: SFU inbound = 50 Mbps, SFU outbound = 50 × 49 = 2,450 Mbps in the naïve case. In practice, SFUs use subscriber-aware forwarding — a participant paused, a tile minimized, or a browser with bandwidth constraints won't receive the full-quality stream — and the real outbound is much lower. But the order of magnitude makes clear that server egress bandwidth is the SFU's cost center.

**Server CPU:**

Because the SFU does not transcode, it handles streams as opaque byte sequences after header inspection. CPU usage is dominated by I/O, not compute. A single modern server core can forward hundreds of streams simultaneously. This is why SFU instances are comparatively cheap: they are I/O-bound, not CPU-bound, and horizontal scaling is straightforward.

**Layout control stays at the client:**

Because each participant's stream arrives as a separate track, every subscriber can independently decide which streams to render, in what size, in what layout. The client owns the grid. This is both a feature (full flexibility) and a cost (client CPU must decode and render N - 1 streams).

### MCU: composite on the server

A Multipoint Control Unit receives all participant streams, decodes them, mixes the audio and composites the video into a single output frame, then re-encodes and sends that composite to each subscriber. Every subscriber receives exactly one stream — one video track, one mixed audio track — regardless of how many people are in the room.

**Per-participant bandwidth:**

```
Per-peer uplink   = B    (one stream to the MCU)
Per-peer downlink = B    (one composite stream, constant regardless of N)
```

From the client's perspective, an MCU is indistinguishable from a 1:1 call in terms of bandwidth and CPU. Download is constant. This makes MCU uniquely valuable for thin or constrained clients: old hardware, mobile devices on cellular, set-top boxes, or telephony endpoints that speak only a single codec.

**Server CPU:**

The MCU pays for the client savings in full. It must decode every participant's video and audio stream, run a compositor (choosing whose video occupies which tile, cropping, scaling), encode the composite at potentially multiple output resolutions, and send it. Decoding is the cheaper half; encoding a composite in real time at 30fps is expensive. Add more participants and you add more decode pipelines; the compositor and encoder workload also grows. CPU cost per concurrent room scales roughly with the number of active speakers times the output resolution.

This is why MCU infrastructure is expensive to run and why commercial MCU services charge a premium. A room of 10 people with an MCU requires roughly the CPU of encoding 10 simultaneous video streams plus mixing, where an SFU for the same room requires the CPU of routing 90 RTP packet streams.

**What the server controls:**

Because the MCU decodes and re-encodes, the server author decides the layout. The canonical experience is a "Hollywood Squares" grid or an "active speaker large + thumbnails" layout baked into the composite. Clients cannot individually reorder the grid unless the MCU provides a per-user layout configuration API. This is a constraint in general-purpose meeting software and an asset in narrow use cases like interactive TV, live production mixing, or telephony bridging where you want every endpoint to see exactly the same thing.

**MCU and end-to-end encryption:**

Because the MCU decodes and re-encodes, it must hold the encryption keys and see plaintext media. This is an important security implication. An SFU forwards encrypted RTP packets opaquely — with the right key management, clients can maintain end-to-end encryption even through an SFU (as with MLS-based keying). With an MCU, end-to-end encryption is structurally broken: the server is a decrypt-and-re-encrypt hop. If your threat model includes the media server as an untrusted party, MCU is off the table. (The security chain was covered in L06.)

---

## The workflow (copy this)

This procedure walks you through auditing a topology choice for a new feature or product decision.

**1. Fix your participant range.**

Before evaluating topologies, lock in three numbers: the minimum useful room size (often 2), the expected common case (e.g., 5–15 for a team standup), and the maximum you must support (e.g., 50 for a webinar). You cannot evaluate tradeoffs without these.

**2. Compute mesh bandwidth per participant.**

Using your expected common-case N and a per-stream bandwidth estimate B (a typical video call uses roughly 300–800 kbps for video + audio combined; check your target codec and resolution):

```
Uplink per participant in mesh  = B × (N - 1)
Downlink per participant in mesh = B × (N - 1)
```

If uplink per participant exceeds ~1.5 Mbps for your common case, mesh will fail a meaningful fraction of users on typical residential or cellular connections. If N >= 5 at typical quality settings, this threshold is crossed.

**3. Identify your CPU constraint.**

For mesh: look up how many simultaneous RTCPeerConnections a modern browser handles before frame-drop is observed in your target device tier. Current practical guidance puts this at 4–6 for mid-range laptops and fewer on mobile. (Search current browser bug trackers and WebRTC benchmarks for up-to-date numbers — this shifts with browser versions.)

For SFU: identify how many simultaneous video tracks a client must decode and render. If the room has 50 people but only 9 are visible in the active viewport, the SFU can send only 9 streams. Client decode load is bounded by what's rendered, not by room size.

For MCU: client CPU is constant regardless of N; only server CPU scales.

**4. Map the choice to the matrix.**

Fill in the topology decision matrix (see "Produce the artifact" below) using the numbers from steps 2 and 3 for your specific scenario.

**5. Identify disqualifying constraints.**

Run through these filters in order:

- **End-to-end encryption required?** MCU is out. Consider SFU with per-frame AEAD.
- **Thin clients (old hardware, mobile only, telephony)?** MCU's constant-download advantage may justify its cost.
- **Zero server budget?** Mesh only, accepting the participant cap.
- **Flexible per-user layout required?** MCU's server-composite layout is inflexible. SFU wins.
- **Recording required?** Both SFU and MCU can record server-side; mesh requires one peer to record and upload, which is fragile.

**6. State your inflection point in writing.**

Write one or two sentences of the form: "We will use mesh for rooms up to N participants, because [bandwidth/CPU reasoning]. Above N participants we will transition to SFU because [specific threshold and reason]." This is your architecture decision record for the topology choice.

---

## Produce the artifact

### Back-of-envelope bandwidth math

Assumptions for this table:
- Per-stream bandwidth `B` = 800 kbps (one participant's combined audio + video, typical 720p H.264 at medium quality)
- SFU downlink savings: all N - 1 streams received (no simulcast/adaptive optimization, worst case)
- MCU: client always sends and receives exactly B regardless of N
- "Server BW" for SFU is inbound + outbound in the worst case; real deployments use adaptive forwarding to reduce outbound significantly

| Participants (N) | Topology | Uplink/peer | Downlink/peer | Total room BW (all peers) | Server role |
|-----------------|----------|------------|--------------|--------------------------|-------------|
| 2 | Mesh | 800 kbps | 800 kbps | 3.2 Mbps | None |
| 2 | SFU | 800 kbps | 800 kbps | 3.2 Mbps + server overhead | Relay |
| 2 | MCU | 800 kbps | 800 kbps | 3.2 Mbps + server overhead | Decode+mix+encode |
| 5 | Mesh | 3.2 Mbps | 3.2 Mbps | 32 Mbps | None |
| 5 | SFU | 800 kbps | 3.2 Mbps | 20 Mbps client-side + server fwd | Forward only |
| 5 | MCU | 800 kbps | 800 kbps | 8 Mbps client-side + server CPU | Decode+mix+encode |
| 50 | Mesh | 39.2 Mbps | 39.2 Mbps | ~3.9 Gbps | None — collapses |
| 50 | SFU | 800 kbps | 39.2 Mbps | ~2 Gbps client-side + server fwd | Forward only |
| 50 | MCU | 800 kbps | 800 kbps | 80 Mbps client-side + heavy server CPU | Decode+mix+encode |

**Reading the table:**

- At N = 2, all three topologies have roughly equal client-side cost. Mesh is strictly better because there is no server cost. This is why 1:1 calls should always be direct P2P.
- At N = 5, mesh uplink per participant (3.2 Mbps) already exceeds what many home upload connections can sustain at quality. An SFU cuts uplink to 800 kbps constant.
- At N = 50, mesh uplink of ~39 Mbps per participant is unreachable for any normal user. Mesh has effectively collapsed. SFU downlink of ~39 Mbps is also large, but this is the worst case — simulcast (L08) and subscriber-controlled stream selection bring this down dramatically. MCU holds the client cost to one stream, but the server is now decoding 50 streams and re-encoding composites in real time.

### Topology decision matrix

Use this as your architecture decision template:

```
TOPOLOGY DECISION RECORD
========================
Project: _______________
Date: __________________

Participant range
  Minimum useful room: ____
  Expected common case: ____
  Maximum supported: ____

Per-stream bandwidth estimate: ____ kbps
  (basis: codec=____, resolution=____, framerate=____)

Mesh analysis
  Uplink per participant at common case: ____ kbps
  Exceeds typical upload cap (1.5 Mbps)? Y / N
  Peer connections per participant at max: ____
  Exceeds browser practical limit (~4-6)? Y / N
  Verdict: Viable / Not viable above N = ____

SFU analysis
  Uplink per participant: ____ kbps (constant)
  Downlink per participant at common case: ____ kbps
  Client decode streams needed (viewport limit): ____
  Server egress at common case: ____ Mbps
  Server egress at max: ____ Mbps
  Verdict: Viable / Preferred above N = ____

MCU analysis
  Client uplink: ____ kbps (constant)
  Client downlink: ____ kbps (constant, 1 composite stream)
  Server CPU profile: heavy (decode all + encode composite per participant)
  E2E encryption compatible? Y / N
  Layout controlled by: Server (fixed) / Client (via API)
  Use case fit: _________________________
  Verdict: Viable / Not applicable

Disqualifying constraints
  [ ] E2E encryption required → MCU eliminated
  [ ] Zero server budget → Mesh only, cap at N ≤ ____
  [ ] Thin clients / telephony → MCU advantage relevant
  [ ] Per-user flexible layout → SFU preferred over MCU
  [ ] Server-side recording required → SFU or MCU required

DECISION
Topology: _______________
Inflection point: Switch from mesh to SFU above N = ____ because _______________
Rationale summary:
_______________________________________________________________
_______________________________________________________________
```

### Worked example: a team standup tool

Scenario: teams of up to 8 people, target 720p at 800 kbps, standard home broadband, flexible grid layout required, no E2E encryption mandate yet but desired later.

**Mesh at N = 8:**
- Uplink per peer: 800 kbps × 7 = 5.6 Mbps. Most home connections have 5–20 Mbps upload; this is close to or exceeds the ceiling, especially with other household traffic.
- Peer connections per client: 7. This is at the edge of what a browser handles without frame-drop.
- Verdict: marginal at best, will fail a meaningful fraction of users.

**SFU at N = 8:**
- Uplink per peer: 800 kbps constant. Comfortable.
- Downlink per peer: 800 kbps × 7 = 5.6 Mbps. Easily within download headroom.
- Client decodes 7 simultaneous streams — manageable on a laptop, requires careful optimization on mobile.
- Verdict: viable and preferred.

**MCU at N = 8:**
- Client sees 1 stream in each direction. CPU and bandwidth trivial.
- Server decodes 8 streams + composes + encodes. Expensive server-side.
- Layout is server-controlled; implementing "spotlight" or dynamic grid requires MCU API support.
- E2E encryption architecturally incompatible without client-side decryption shim.
- Verdict: over-engineered and over-expensive for this use case. Does not align with the flexible-layout requirement.

**Decision:** Use SFU above N = 3. Below N = 3 (i.e., 1:1 calls), fall back to direct P2P mesh to eliminate server hop latency and cost.

---

## Pitfalls

**Pitfall 1: "WebRTC is P2P so we'll keep it P2P as we scale."**

The definition of WebRTC includes support for media servers. RTCPeerConnection was designed to connect to anything that speaks ICE/DTLS/SRTP, including a server-side SFU process. Using an SFU is not "breaking" WebRTC; it is the standard production deployment pattern for any room larger than 2–3 participants. The P2P demo you built with two browser tabs is not a product.

*Fix:* Architect for SFU from the moment you know rooms will have more than 3 participants. The signaling server you built in L02 already does the hard part; an SFU just becomes the far end of each peer's RTCPeerConnection.

**Pitfall 2: Confusing SFU "upload once" with "server cost is zero."**

The SFU dramatically reduces client uplink and CPU, but it concentrates egress cost on the server. Egress bandwidth from cloud providers (AWS, GCP, Azure) is priced per gigabyte and can dominate your infrastructure bill in a large deployment. A 50-person room each receiving 50 streams at 800 kbps each is ~2 Gbps of server egress — before simulcast optimization. Check current provider pricing; egress cost is the primary operational expense of an SFU deployment.

*Fix:* Budget egress bandwidth explicitly. Use simulcast and subscriber-side stream selection to reduce forwarded data. Self-hosted SFUs in colocation may have flatter egress pricing than cloud; evaluate both.

**Pitfall 3: Choosing MCU because "the client CPU problem goes away."**

Yes, MCU has constant client cost. But for typical group calls, the client CPU savings are not worth the tradeoffs: expensive server infrastructure, server-controlled layout, E2E encryption incompatibility, and higher latency from the decode-mix-encode pipeline. MCU makes sense for specific constrained use cases; it is not a general cost-free upgrade from SFU.

*Fix:* MCU is for: telephony bridge to a SIP/PSTN endpoint that speaks only a single codec, interactive TV or broadcast where all viewers see the same composite, or very constrained legacy hardware that cannot decode more than one stream. For team video, SFU is almost always the right answer.

**Pitfall 4: Treating the "mesh is fine up to N = 4–6" rule as precise.**

This is a rule of thumb and a rough one. The actual limit depends on: the user's upload bandwidth (highly variable), the user's device (CPU, hardware codec support), the target resolution and frame rate, the codec in use (VP8, VP9, H.264, AV1 have very different CPU profiles), and the browser version. Someone on a 2019 MacBook Pro on WiFi at 720p will hit a different ceiling than someone on a 2024 gaming PC on gigabit ethernet.

*Fix:* Run your own benchmarks on your target device tier and target quality settings. Do not copy-paste a participant count from a blog post — including this one. Observe CPU and uplink utilization in your own app under load.

**Pitfall 5: Forgetting that SFU downlink still scales with N.**

The SFU fixes uplink and server CPU but does not make downlink free. In a 50-person all-video room, each subscriber still needs to download up to 49 streams. Their browser still needs to decode and render up to 49 video elements. Without simulcast, adaptive quality, or a "show only N tiles" UI strategy, SFU alone does not solve the receive-side scaling problem.

*Fix:* Combine SFU with simulcast (L08). The SFU forwards only the resolution layer appropriate for a given subscriber's bandwidth and tile size. A thumbnail can receive a 100 kbps layer; the dominant speaker tile gets the full 800 kbps layer. This is how production group calls stay smooth on a constrained device.

**Pitfall 6: Using an MCU and claiming end-to-end encryption.**

If the MCU decodes and re-encodes, it holds plaintext media, regardless of what the transport layer encrypts. DTLS-SRTP (L06) encrypts the hop, not the content across hops. An MCU reading your media frames is definitionally not end-to-end encrypted.

*Fix:* If E2E encryption is a genuine requirement, use an SFU with a client-side keying scheme (e.g., WebRTC Insertable Streams with a key management protocol like MLS). Document this constraint in your architecture decision record. Do not promise E2E encryption to users of an MCU-based system.

---

## Terms used

- **Mesh (full mesh):** A topology where every participant maintains a direct RTCPeerConnection to every other participant. Connection count scales as N(N-1)/2; uplink and CPU scale as N-1 per participant.

- **SFU (Selective Forwarding Unit):** A media server that receives one inbound stream per participant and forwards RTP packet copies to subscribers without decoding or re-encoding. Fixes the uplink-scaling problem; client downlink and server egress remain proportional to N.

- **MCU (Multipoint Control Unit):** A media server that decodes all participant streams, mixes audio and composites video into a single stream per participant, and re-encodes before forwarding. Client bandwidth and CPU are constant (one stream per direction) regardless of N; server CPU is the cost center.

- **Peer connection count:** In a mesh of N participants, the total unique bidirectional connections is N(N-1)/2. Each participant holds N-1 RTCPeerConnection objects.

- **Uplink:** The bandwidth a participant sends outward. In mesh, this scales as B(N-1). In SFU and MCU, this is a constant B.

- **Downlink:** The bandwidth a participant receives. In mesh and SFU (worst case), this scales as B(N-1). In MCU, this is a constant B.

- **Transcoding:** The decode-then-re-encode pipeline that an MCU performs. CPU-expensive; required for codec translation and composite layout. Absent in SFU.

- **Packet forwarding:** The SFU's mechanism: read the RTP header, copy the payload, route to subscribers. Operates below the codec layer; does not require decoding.

- **Composite stream:** The single mixed audio and composited video stream that an MCU sends to each subscriber. Contains all participants' media in a server-determined layout.

- **Simulcast:** A technique where a sender encodes and sends the same stream at multiple quality levels simultaneously. The SFU selects which layer to forward to each subscriber. Covered in L08.

- **Egress bandwidth:** The data sent *out* of a server. The SFU's primary operational cost; charged per GB by most cloud providers.

- **Inflection point:** The participant count N at which a lower-complexity topology (mesh) becomes unacceptably expensive and the system should switch to the next topology tier (SFU).

- **Architecture decision record (ADR):** A written document capturing a significant architectural choice, its context, the options considered, the decision made, and the rationale. The topology choice is a classic candidate for an ADR.

---

## Going deeper

**Read next:**

- The bloggeek.me series on WebRTC architecture (search "bloggeek.me webrtc p2p mesh") is one of the most technically grounded public resources on this exact topic. Tsahi Levent-Levi has maintained it for over a decade and regularly updates the participant-count guidance as hardware and codecs evolve.

- The LiveKit documentation (<https://docs.livekit.io>) explains the internals of a production SFU and is a concrete reference for how forwarding, simulcast layers, and subscriber management work in code.

- The mediasoup documentation and architecture overview (<https://mediasoup.org>) goes deep on the RTP router model and is useful if you plan to operate a self-hosted SFU.

- For open-source SFU comparison (mediasoup, Janus, LiveKit, Jitsi Videobridge, Pion), webrtc.ventures publishes a regularly updated comparison that tracks current production capabilities — search for their 2026 edition.

**Practice:**

Run the topology decision matrix for two real products you use: a 1:1 call app (likely mesh), and a team video tool with rooms up to ~50 people (likely SFU). Try to identify from their public architecture documentation or job postings which topology they actually use. Note whether their answer matches what the bandwidth math predicts.

**Bridge to L08:**

You now know *why* you need an SFU for groups larger than a handful of participants. But knowing the SFU fixes your uplink is only half the story — the receive side still degrades if every subscriber downloads full-quality streams from all N - 1 peers. L08 (Codecs, Simulcast, and SVC) explains the codec-level mechanism that makes the SFU genuinely useful for mixed-device, mixed-network rooms: the sender uploads once at multiple quality tiers, and the SFU routes the right tier to each subscriber independently. That is the feature that makes group calls actually good, not just structurally functional.
