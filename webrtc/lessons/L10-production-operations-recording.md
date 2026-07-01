# Running WebRTC in Production
> **The operational reality**: shipping a working demo is 5% of the job; owning the infrastructure that keeps it alive for real users is the other 95%.

**Tier:** Master  ·  **Lesson handle:** Write an architecture-and-cost brief for a named scenario (e.g. "recorded 30-person webinars, US + EU") choosing topology, sizing TURN and SFU capacity with qualitative cost drivers, specifying a recording approach, and stating the build-vs-buy recommendation with its reasoning.

---

## Intuition

Think of your WebRTC system as a long-haul airline route. The aircraft (the SFU), the runways (TURN servers), and the air-traffic control system (signaling) are three entirely separate things with entirely different cost structures. Most newcomers fixate on the aircraft because it is the most visible. But the runway is where the money goes: relay bandwidth is metered per gigabyte, and you cannot opt out of it for any session where NAT blocks a direct path — which is roughly one in five sessions in practice.

The analogy extends to geography. A passenger flying Sydney-to-London needs refueling stops whether the airline likes it or not. A WebRTC participant in Sydney connecting to a room hosted in Virginia will experience 200-300 ms of one-way latency regardless of how fast your SFU code is, because light through fiber simply takes that long. "Deploy closer to users" is not an optimization — it is a correctness requirement for interactive audio.

And unlike an airline, you are also the safety inspector, the baggage handler, and the flight recorder — you are responsible for encryption, for recording when required, for observability when a call goes wrong, and for the "do we lease or build our own planes?" decision. This lesson covers all of it.

---

## What's Actually Happening

### The TURN Economics Problem

DTLS-SRTP (covered in L6) encrypts media between endpoints, but it says nothing about *routing*. The ICE negotiation (L4) first tries direct UDP, then STUN-reflexive addresses, and finally falls back to TURN relay. In typical deployments across a mixed enterprise and consumer audience:

- Roughly **75-80% of sessions** succeed with a direct or STUN-reflexive path and pay no TURN cost.
- Roughly **20-25% of sessions** require TURN relay — corporate firewalls blocking UDP, symmetric NATs, and mobile carrier-grade NAT are the common culprits.

The sessions that require relay are not randomly distributed. Corporate environments (your largest paying customers) and mobile networks (your highest-volume users) have the worst NAT behavior. Expect your TURN percentage to be higher than the industry average if your audience skews either direction.

TURN bandwidth is expensive because it is pure transit: every byte sent by a sender travels to your TURN server and then travels back out to the receiver. For a 1 Mbps video call, 2 Mbps flows through your relay. A 30-person webinar where all participants are relayed could represent 30 × 2 Mbps = 60 Mbps of relay traffic — and that multiplier grows with participant count, not with stream count, since each participant's downlink is separate.

Managed TURN providers bill per-gigabyte of relayed data, and rates vary by region — US/EU tend to be cheaper, APAC and LATAM more expensive. Check current pricing from providers like Twilio Network Traversal Service, Xirsys, and Metered.ca before committing to any cost model. The qualitative principle holds regardless: **TURN bandwidth, not signaling or compute, is typically the dominant cost line for a WebRTC deployment at scale**.

### Deploying and Securing coturn

[coturn](https://github.com/coturn/coturn) is the de-facto open-source TURN server. Running it securely requires non-obvious configuration because a misconfigured TURN server becomes a free relay for anyone who can reach your credentials endpoint.

**The critical security constraints:**

1. **Deny relay to RFC 1918 ranges.** Without explicit `denied-peer-ip` rules for `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`, your TURN server becomes a pivot into your internal network. This class of attack has been exploited in the wild (CVE-2020-26262 and related).

2. **Use time-limited credentials.** coturn supports HMAC-based ephemeral credentials: your signaling server generates a credential with a short TTL (typically 24 hours), signs it with a shared secret, and returns it to the browser. The browser cannot reuse the credential after it expires. Never issue long-lived static credentials.

3. **TLS on the control plane, DTLS on the media.** Expose the TURN server on port 443 (disguised as HTTPS) for environments where all non-443 UDP is blocked. coturn supports both TCP and UDP on the same port with TLS termination.

4. **Disable the web admin interface in production**, or firewall it off entirely. CVE-2026-27624 (an IPv4-mapped IPv6 bypass) and earlier auth-inversion bugs have all been fixed in coturn 4.9.0+, but the attack surface shrinks when the admin interface is not reachable.

5. **Keep coturn updated.** It is a C codebase with a history of memory-safety CVEs. Treat it like OpenSSL: patch promptly.

A minimal but production-ready `turnserver.conf` structure:

```
# Bind only your public IP
listening-ip=<PUBLIC_IP>
relay-ip=<PUBLIC_IP>

# Use TLS
cert=/etc/letsencrypt/live/turn.example.com/fullchain.pem
pkey=/etc/letsencrypt/live/turn.example.com/privkey.pem
tls-listening-port=443

# Ephemeral credentials
use-auth-secret
static-auth-secret=<YOUR_HMAC_SECRET>

# Block relay to private ranges
denied-peer-ip=10.0.0.0-10.255.255.255
denied-peer-ip=192.168.0.0-192.168.255.255
denied-peer-ip=172.16.0.0-172.31.255.255
denied-peer-ip=127.0.0.0-127.255.255.255
denied-peer-ip=::1
denied-peer-ip=::ffff:10.0.0.0-::ffff:10.255.255.255

# Restrict to UDP relay only (TCP relay widens attack surface)
no-tcp-relay

# Disable web admin
no-cli
```

Generating ephemeral credentials on your signaling server (Node.js example):

```js
const crypto = require('crypto');

function generateTurnCredentials(sharedSecret, ttlSeconds = 86400) {
  const timestamp = Math.floor(Date.now() / 1000) + ttlSeconds;
  const username = `${timestamp}:user`;
  const hmac = crypto.createHmac('sha1', sharedSecret);
  hmac.update(username);
  const credential = hmac.digest('base64');
  return { username, credential };
}
```

The client receives `{ username, credential }` over your signaling channel and plugs them directly into the `RTCPeerConnection` `iceServers` configuration.

### Geo-Distribution and SFU Cascading

A single SFU instance in one region is a correctness problem, not just a performance one. Audio at 250 ms one-way delay is not video-conferencing — it is walkie-talkie. The threshold where most users perceive audio as "laggy" is around 150 ms of one-way delay, and the propagation time from Sydney to Virginia alone is roughly 180 ms.

The solution is to run SFU nodes near your users. But "near" still requires a way to connect participants across regions without shipping media across the globe.

**SFU cascading** is the mechanism: each participant connects to the nearest regional SFU, and the regional SFUs establish a "cascade" or "router-to-router" link between themselves, forwarding only the streams that need to cross regions. Participants in Sydney get Sydney's local audio; the cascade link carries each Sydney participant's outbound stream to Virginia only once, regardless of how many Virginia participants subscribe to it.

Projects like LiveKit implement this as the default cluster behavior using a Redis coordination layer: any node can accept any participant, and the cluster routes internally. Jitsi calls the same concept "Octo." mediasoup requires you to wire the cascade explicitly. The operational implication: with a managed cluster solution like LiveKit, adding a region is an infra concern (deploy a node there, connect it to Redis); with mediasoup, it is also a software concern.

**Sizing a regional SFU node**: a mediasoup worker running on modern hardware handles roughly 500–1000 participants depending on video resolution and codec. For a 30-person webinar with 720p video, a single instance is more than sufficient; the constraint becomes network egress (30 outbound 1 Mbps streams = 30 Mbps), not CPU. At 500-person scale you will be CPU-limited on transcoding and simulcast selection before you are network-limited.

### Recording Strategies

Recording is the decision where your security model most directly constrains your architecture.

#### Strategy 1: SFU-Side Track Recording (Individual Tracks)

The SFU saves each incoming RTP stream to disk (one file per sender). Post-processing then muxes and syncs the tracks into a composite file. This is the most compute-efficient approach: no additional processes, no headless browsers, no extra network hops. The cost is complexity in post-processing — you must synchronize tracks by wall-clock timestamps and handle gaps from dropped packets.

Best for: high-volume archival where you can afford async post-processing latency, and where you do not need a "live" composite.

#### Strategy 2: Composite Egress (Headless Browser Bot)

The SFU spawns a headless Chromium instance that joins the room as a silent observer. It renders the room's video grid using the same web frontend your users see, and MediaRecorder or FFmpeg captures the output. The result is a composite MP4 with a layout indistinguishable from a screen recording of a real participant's view.

LiveKit's `RoomComposite` egress works this way. The cost is significant: a headless Chromium instance with GPU rendering is expensive per concurrent recording. At scale you need a pool of recording instances, each consuming 2–4 CPU cores.

Best for: user-facing recordings where layout fidelity matters (webinars, presentations, course content).

#### Strategy 3: Client-Side Recording (MediaRecorder API)

Each participant records their own stream using `MediaRecorder` in the browser and uploads chunks to object storage. No server processes media at all.

```js
const recorder = new MediaRecorder(stream, { mimeType: 'video/webm;codecs=vp9,opus' });
const chunks = [];
recorder.ondataavailable = e => chunks.push(e.data);
recorder.onstop = () => {
  const blob = new Blob(chunks, { type: 'video/webm' });
  uploadToStorage(blob);
};
recorder.start(5000); // collect chunks every 5 seconds
```

The advantage is zero server cost. The disadvantage is that browser crashes lose in-flight recordings, upload reliability depends on the client's network, and you end up with N separate files rather than one composite.

Best for: supplementary backup recording, developer tools, or low-budget products where server recording cost is prohibitive.

#### The E2EE Constraint (Non-Negotiable)

If you enable insertable-streams E2EE (L6), the SFU forwards opaque encrypted packets it cannot decode. This means:

- **Server-side recording is impossible.** The SFU has no access to plaintext media.
- **Composite egress is impossible.** The headless browser cannot decrypt content it was not keyed for.
- **Only client-side recording survives.** Each participant's browser holds the key and is the only entity that can record meaningful content.
- **MCU is categorically incompatible.** The MCU must decode to mix; E2EE makes that impossible.

This is not a bug you can engineer around — it is the definition of end-to-end encryption. If your product has compliance recording requirements (FINRA, HIPAA, call centers) and also has an E2EE requirement, those requirements are in direct conflict and need a product decision, not a technical one.

### Observability: What "The Call Broke" Actually Means

`RTCPeerConnection.getStats()` returns a snapshot of the connection's internals. The W3C `webrtc-stats` specification defines a rich set of stat objects — `RTCInboundRtpStreamStats`, `RTCOutboundRtpStreamStats`, `RTCIceCandidatePairStats`, `RTCTransportStats`, and more — each with dozens of fields. The challenge in production is not access to data but pipeline construction.

**The four metrics that matter most:**

1. **Packet loss rate (inbound and outbound)**: Sustained loss above 2-3% degrades audio noticeably; above 5% on video causes visible freezing. Calculate as `(packetsLost / (packetsReceived + packetsLost)) * 100`. This is a differential, not absolute — compute it between two samples.

2. **Round-trip time (RTT)**: Available on `RTCIceCandidatePairStats.currentRoundTripTime`. Anything above 300 ms one-way (600 ms RTT) makes conversation awkward. Sudden RTT spikes indicate path changes (Wi-Fi roaming, mobile handoff).

3. **Available outgoing bandwidth / qualityLimitationReason**: `RTCOutboundRtpStreamStats.qualityLimitationReason` returns `"bandwidth"`, `"cpu"`, or `"none"`. A persistent `"bandwidth"` value means GCC/REMB (L9) is throttling the sender — the network is congested.

4. **Freeze count and total freeze duration (video)**: `RTCInboundRtpStreamStats.freezeCount` and `totalFreezesDuration`. These are the user-visible symptom metrics — they confirm "the call looked bad" rather than suggesting why.

**The pipeline architecture:**

```
Browser getStats() loop (every 2–5s)
  → compute deltas from previous sample
  → emit structured event to stats endpoint (WebSocket or HTTP batch)
  → ingest into time-series store (InfluxDB, Prometheus, CloudWatch)
  → session-level aggregation (p50/p95 packet loss per session)
  → alerting on anomalies (sudden spike in relay sessions, elevated freeze counts)
```

Key principle: stats must be correlated by session ID and participant ID, not just by time. When a user reports "my call broke at 2:47 PM," you need to pull every stat sample for their connection during that window and see what changed.

Tools like ObserveRTC (`client-monitor-js`) and Peermetrics provide pre-built SDKs that instrument `getStats()` polling and emit structured events compatible with your backend. Building from scratch is straightforward but tedious.

**Alert thresholds to configure** (these are starting points; tune to your traffic):
- More than 5% of sessions in a 5-minute window requiring TURN relay (spike may indicate STUN endpoint failure)
- Session-average packet loss above 3%
- ICE connection failure rate above 0.5% (signaling or ICE infrastructure problem)
- P95 call setup time (offer → ice-connected) above 5 seconds

### Build vs. Buy: The Decision Framework

The spectrum from fully-managed CPaaS to bare-metal self-hosted is not a binary choice. There are at least four distinct tiers:

| Tier | What you manage | Representative options |
|------|----------------|----------------------|
| Fully managed CPaaS | Nothing (app logic only) | Agora, Daily.co, Twilio Video |
| Managed SFU + self-signaling | Signaling, rooms, auth | LiveKit Cloud, 100ms |
| Self-hosted open-source | Everything except hardware | LiveKit OSS, mediasoup, Janus |
| Raw TURN + custom SFU | Literally everything | coturn + custom code |

**CPaaS makes sense when:**
- Your team has no WebRTC infrastructure experience.
- Your call volume is low to moderate (roughly, below ~1 million participant-minutes per month, where CPaaS per-minute rates are competitive with infra + engineering labor).
- You need features out of the box: PSTN integration, SIP, AI pipelines, compliance recording.
- You are shipping an MVP and time-to-market matters more than unit economics.

**Self-hosted makes sense when:**
- You have crossed a volume threshold where managed per-minute pricing exceeds self-hosted infra + a headcount allocation to maintain it. At large enough scale, the crossover is meaningful — a well-tuned LiveKit cluster on EC2 can serve 200 simultaneous users for ~$100/month in infra, whereas CPaaS per-minute rates at the same volume could be 10–20x more expensive.
- You have data-residency requirements that preclude sending media through a third-party cloud.
- You need deep customization of the media path (custom codec pipelines, AI processing, proprietary simulcast behavior).
- You are building a real-time product as a core differentiator, not a bolt-on feature — in which case the WebRTC stack is a competitive moat worth owning.

**The hidden cost of self-hosting:** The infra cost is the visible line; the engineering cost is the invisible one. You need people who can diagnose ICE failures at 2 AM, update coturn when a CVE drops, capacity-plan before a major event, and debug packet loss on a carrier path you do not control. A single experienced WebRTC infrastructure engineer costs more per year than most startups spend on managed services. Do not let favorable infra math obscure unfavorable total-cost-of-ownership math.

---

## The Workflow (Copy This)

This is the sequence for standing up a production WebRTC deployment from scratch, assuming an SFU-based topology (the right choice for most multi-party use cases — see L7).

**1. Choose your SFU.**
- Under 50 concurrent users, single-region: LiveKit OSS (easiest ops), mediasoup (most control), Janus (widest protocol support).
- Multi-region or AI agent integration: LiveKit with its cluster mode.
- Max performance, DIY ops: mediasoup workers behind your own orchestration.

**2. Deploy TURN before anything else.**
TURN is infrastructure, not application code. Deploy coturn on a dedicated instance (do not colocate with your SFU — NAT traversal failures are harder to debug when both are on the same host):

```bash
# Ubuntu/Debian
sudo apt install coturn

# Enable and configure
sudo nano /etc/turnserver.conf
# (apply the config from the "What's Actually Happening" section)

sudo systemctl enable coturn
sudo systemctl start coturn

# Verify from a remote host
turnutils_uclient -T -u <username> -w <credential> <YOUR_TURN_IP>
```

**3. Implement ephemeral credential issuance in your signaling server.**
Every `/ice-servers` or equivalent endpoint must generate a fresh HMAC credential. Never embed static TURN credentials in your frontend.

**4. Deploy your SFU in each target region.**
- US-East, EU-West (Frankfurt or Dublin) covers 80%+ of Atlantic traffic with acceptable latency.
- Add APAC (Singapore or Tokyo) if you have users there.
- Wire all nodes to a shared Redis if using LiveKit cluster mode.

**5. Configure your SFU's TURN integration.**
Your SFU needs to know about TURN for its own signaling and for passing ICE candidates to clients. Point each SFU node at its nearest TURN server, not a single global TURN endpoint.

**6. Implement stats collection.**
Add `getStats()` polling to your frontend SDK at a 2–5 second interval. Emit structured events with session ID, participant ID, and computed deltas. Ingest into any time-series store you already operate.

**7. Choose and implement your recording strategy** (if needed):
- No E2EE + composite layout: use SFU egress (LiveKit's `RoomCompositeEgressRequest` or equivalent).
- No E2EE + low cost: implement individual track recording + async post-processing.
- E2EE required: implement client-side `MediaRecorder` with chunked upload.

**8. Load test before launch.**
Simulate your expected peak concurrent sessions. Measure TURN relay percentage under synthetic load. Verify that your SFU's CPU does not saturate before your network does (or vice versa). Use tools like `webrtc-stress-test` or `livekit-cli load-test`.

**9. Set alerts on the four key metrics.**
Wire packet loss, RTT, ICE failure rate, and TURN relay percentage to your existing alerting infrastructure (PagerDuty, OpsGenie). The stat pipeline you built in step 6 feeds this.

---

## Produce the Artifact

Write a one-page architecture and cost brief for the following scenario. Use the template below, filling each section with concrete choices and qualitative cost reasoning.

**Scenario: Recorded 30-person webinars, US + EU audience, HIPAA-adjacent (no E2EE required, but all media must stay within your infrastructure)**

---

### Architecture & Cost Brief Template

**Scenario name:** [Fill in]

**Topology choice:**
- [ ] Mesh / [ ] SFU / [ ] MCU — explain why in one sentence
- SFU software: [name and reason]
- Regions: [list each, explain the latency rationale]

**TURN infrastructure:**
- Software: coturn / managed provider — explain which and why
- Credential strategy: [describe the ephemeral credential flow]
- Expected relay fraction: [rough % based on audience type]
- Dominant cost driver: [what parameter drives TURN spend up or down]

**SFU sizing (qualitative):**
- Session profile: [concurrent users, video resolution, simulcast on/off]
- Instance sizing rationale: [CPU vs. network bound?]
- Cascade needed? [yes/no + reasoning]

**Recording strategy:**
- Approach: [SFU-side tracks / composite egress / client-side / none]
- E2EE compatibility: [explain the constraint]
- Storage destination: [S3 / GCS / self-hosted object store] and retention policy

**Observability:**
- Stats collection: [SDK or custom, polling interval]
- Store: [time-series DB choice]
- Top 3 alerts you would configure: [list them]

**Build vs. buy recommendation:**
- Decision: [build / buy / hybrid]
- Crossover reasoning: [at what scale or condition would you revisit this?]
- Key risk if wrong: [one sentence]

---

**Filled-in example (for the stated scenario):**

**Scenario name:** Recorded 30-person webinars, US + EU, no E2EE, HIPAA-adjacent

**Topology choice:** SFU. Mesh collapses at 30 participants (each would upload 29 streams); MCU is unnecessary complexity for this scale. SFU software: LiveKit OSS — integrated recording egress, active maintenance, cluster mode ready when we need APAC.
Regions: US-East-1 (covers US East + most of US West with <80ms RTT), EU-West-1/Frankfurt (covers EU at <40ms RTT for continental users).

**TURN infrastructure:** Self-hosted coturn on t3.medium (or equivalent) per region. Managed TURN (Xirsys, Twilio NTS) is operationally simpler but routes media through a third-party — incompatible with HIPAA data-residency intent. Ephemeral credentials: signaling server generates HMAC-SHA1 credentials with 24-hour TTL on every session-join request. Expected relay fraction: ~25% (mixed enterprise + consumer audience; corporate VPNs push this up). Dominant cost driver: session duration × relay fraction × average bitrate. A 1-hour webinar with 30% of 30 participants relayed at 500 kbps = ~0.3 GB/session; multiply by session volume for monthly budget.

**SFU sizing:** 30 participants, 720p video, simulcast on (3 layers). A single LiveKit node on a 4-core/8GB instance handles this session with headroom. Network egress: 30 downlinks × ~800 kbps = ~24 Mbps sustained per session. Network-bound before CPU-bound. No cascade needed — US and EU rooms are geographically isolated (US users join US rooms, EU users join EU rooms); no cross-region session routing required.

**Recording strategy:** Composite egress (headless Chromium via LiveKit's `RoomCompositeEgressRequest`). Rationale: webinars require a single presentable MP4 for replay; individual track recording produces 30 separate files requiring manual sync. E2EE: not used, so composite egress is compatible. Storage: S3 in the same region as the SFU, SSE-S3 encryption at rest. Retention: 90 days by default, configurable per customer. Post-processing: automated Lambda triggered on recording completion to generate a signed replay URL.

**Observability:** ObserveRTC `client-monitor-js` polling every 3 seconds, emitting events to a `/stats` endpoint via HTTP. Backend ingests to InfluxDB. Top 3 alerts: (1) ICE failure rate >0.5% in any 5-minute window — indicates TURN or signaling problem; (2) session-average packet loss >3% — network degradation; (3) recording job failure rate >0% — composite egress process crashed.

**Build vs. buy recommendation:** Build (self-hosted). HIPAA data-residency requirement eliminates most CPaaS options without a BAA and explicit media-routing guarantees. LiveKit Cloud offers HIPAA configurations, but at the session volume of a webinar platform (even modest), per-participant-minute pricing quickly exceeds coturn + LiveKit OSS on owned instances. Revisit if: engineering headcount drops and maintenance burden becomes unsustainable, or if session volume drops back to prototype scale. Key risk if wrong: a security incident on the TURN server exposes relayed media; mitigated by coturn's IP-block rules, ephemeral credentials, and patching cadence.

---

## Pitfalls

**Pitfall 1: Static TURN credentials in the frontend.**
Shipping a hardcoded username/password in your JavaScript means anyone who opens DevTools can relay arbitrary traffic through your server. Legitimate TURN usage costs you money; an adversary using your TURN as a proxy costs you much more. Fix: always issue ephemeral HMAC credentials from your signaling server. Time-limit them to the session duration.

**Pitfall 2: Collocating TURN and SFU on the same host.**
When a call fails, you want to know whether the failure was in ICE/TURN or in the SFU media path. If both run on the same box, a resource contention issue (CPU spike, bandwidth saturation) obscures which component caused the failure. Fix: separate instances, or at minimum separate processes with distinct metrics.

**Pitfall 3: Omitting RFC 1918 deny rules on coturn.**
Without `denied-peer-ip` rules, your TURN server is a pivot into your private network. An attacker with valid credentials (which they can obtain from your frontend if you ship static creds — see pitfall 1) can probe any internal IP. This class of SSRF-via-TURN has been publicly documented. Fix: apply the full RFC 1918 deny list, including IPv6 mapped variants.

**Pitfall 4: Assuming TURN cost is negligible.**
For a direct call between two developers on the same Wi-Fi, TURN never fires. In production across enterprise, mobile, and international audiences, 20–25% relay fraction is a baseline. At high video bitrates, this is not a rounding error. Fix: instrument relay fraction in your stats pipeline (it is visible on `RTCIceCandidatePairStats.relayProtocol`) and treat it as a budget line from day one.

**Pitfall 5: Attempting server-side recording under E2EE.**
Teams sometimes enable insertable-streams E2EE for "extra security" without realizing it forecloses their recording pipeline. The SFU only receives opaque ciphertext. No amount of engineering makes the server record what it cannot decrypt. Fix: treat E2EE and server-side recording as mutually exclusive at the product-requirements stage, not the implementation stage.

**Pitfall 6: One SFU region for a multi-continent product.**
Hosting your SFU in Virginia and serving users in Germany is not a latency trade-off — 250+ ms one-way audio delay makes conversations sound like phone calls from the 1980s. Fix: deploy SFU nodes in each continent your users are in. The incremental infra cost (one additional instance per region) is negligible compared to the user experience impact.

**Pitfall 7: Treating `getStats()` snapshots as absolute values.**
`packetsLost` is a cumulative counter. If you alert when it exceeds zero, every session will alert within seconds. Fix: compute deltas between consecutive samples to get a loss rate per interval, then alert on sustained elevated rates.

**Pitfall 8: Skipping load tests before a major event.**
A webinar platform that has never seen 500 concurrent users will discover its SFU bottleneck live in front of those users. Fix: run load tests at 2× expected peak before any high-stakes event. Use `livekit-cli load-test` or equivalent to drive synthetic participants at your target bitrate.

---

## Terms Used

- **TURN (Traversal Using Relays around NAT)**: A protocol that routes media through an intermediary server when no direct path between peers can be established. The TURN server is a full relay — every byte passes through it.

- **coturn**: The most widely deployed open-source TURN/STUN server, written in C. The reference implementation for self-hosted relay infrastructure.

- **Ephemeral TURN credentials**: Short-lived username/password pairs generated per-session using HMAC, preventing long-term credential abuse even if the credentials are exposed in transit.

- **RFC 1918 ranges**: The IP address blocks reserved for private networks (10.x, 172.16–31.x, 192.168.x). A TURN server must explicitly deny relay to these ranges to prevent SSRF attacks.

- **SFU cascading**: A topology where SFU nodes in different regions are linked together, forwarding only the streams that need to cross regions. Reduces the cost and latency of global multi-participant calls.

- **Composite egress**: A recording strategy where a headless browser joins a room as a silent observer, renders the video grid, and captures the output — producing a single MP4 with the same layout users would see.

- **Individual track recording**: A recording strategy where the SFU saves each participant's RTP stream separately. Requires post-processing to mux and synchronize tracks into a single file.

- **MediaRecorder API**: A browser-native API for recording a `MediaStream` in-browser, producing a `Blob` that can be uploaded to storage. The only recording option compatible with insertable-streams E2EE.

- **Insertable Streams**: A browser API (formerly `RTCRtpScriptTransform` / Encoded Transforms) allowing JavaScript to intercept and re-encrypt media frames before they leave the browser, enabling true end-to-end encryption at the application layer above SRTP.

- **CPaaS (Communications Platform as a Service)**: Managed, metered API services for real-time communication. Examples: Agora, Daily.co, Twilio Video, LiveKit Cloud. You pay per minute or per gigabyte and manage none of the infrastructure.

- **getStats()**: The `RTCPeerConnection` method that returns a snapshot of connection statistics. The raw data source for all client-side WebRTC observability.

- **RTCInboundRtpStreamStats / RTCOutboundRtpStreamStats**: W3C stat objects returned by `getStats()` containing per-stream metrics including `packetsLost`, `jitter`, `framesDecoded`, `freezeCount`, and more.

- **RTCIceCandidatePairStats**: W3C stat object for the active ICE candidate pair, containing `currentRoundTripTime`, `bytesReceived`, `bytesSent`, and `relayProtocol` (which reveals whether TURN is active).

- **qualityLimitationReason**: A field on `RTCOutboundRtpStreamStats` that identifies the current bottleneck: `"bandwidth"`, `"cpu"`, `"other"`, or `"none"`. Essential for distinguishing network congestion from device overload.

- **ObserveRTC / client-monitor-js**: An open-source JavaScript library that wraps `getStats()` polling and emits structured events, reducing the boilerplate of building a custom stats pipeline.

- **HIPAA BAA (Business Associate Agreement)**: A contract required by US healthcare law before a service provider may handle protected health information. Relevant to recording strategy and vendor selection in healthcare applications.

---

## Going Deeper

- **coturn documentation and secure configuration templates**: The [Enable Security coturn configuration guide](https://www.enablesecurity.com/blog/coturn-security-configuration-guide/) and [secure-config repository](https://github.com/EnableSecurity/coturn-secure-config) are the most current references for hardened production configs.

- **LiveKit architecture**: The [LiveKit distributed mesh blog post](https://blog.livekit.io/scaling-webrtc-with-distributed-mesh/) explains exactly how SFU cascading is implemented in practice.

- **W3C webrtc-stats specification**: The [living specification](https://www.w3.org/TR/webrtc-stats/) is the authoritative reference for every field returned by `getStats()`. Bookmark it; the field names change across browser versions.

- **WebRTC.ventures blog**: One of the few reliable sources of practitioner-level WebRTC production content. Their posts on [monitoring gaps](https://webrtc.ventures/2025/08/the-webrtc-monitoring-gap-when-dashboards-look-perfect/) and [true cost of building WebRTC](https://webrtc.ventures/2025/10/how-much-does-it-really-cost-to-build-and-run-a-webrtc-application/) are essential reading before making a build-vs-buy decision.

- **bloggeek.me (Tsahi Levent-Levi)**: The most consistently reliable industry perspective on WebRTC infrastructure decisions, vendor comparisons, and economics. Cross-reference any vendor pricing you find elsewhere against his analysis.

This is the capstone of the curriculum. The previous nine rungs gave you the vocabulary, the theory, the security model, the topology choices, and the congestion-control intuition. This rung is where all of it becomes a system you are accountable for. The test is not whether you can make a call work — it is whether you can make it work for the thousandth caller, in the worst network, at 2 AM, without waking anyone up.
