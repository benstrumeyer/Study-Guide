# Codecs, Simulcast, and SVC
> **Where naive group video becomes good group video**: one publisher feed, every subscriber quality.

**Tier:** Expert  ·  **Lesson handle:** Enable simulcast on a publisher via `addTransceiver` / `setParameters`, confirm the multiple layers in `getStats`, and write the rule by which an SFU should choose which layer to forward to a given subscriber under network pressure.

---

## Intuition

Imagine a TV broadcast truck at a stadium. The truck captures one high-definition feed. At the headend, engineers split that feed into three outputs: full 1080p for cable subscribers on a fiber connection, 720p for satellite customers with middling link margins, and 360p for mobile viewers on 3G. The broadcaster does not send a separate camera crew for each subscriber tier. The truck records once; the distribution infrastructure takes it from there.

WebRTC simulcast is exactly that truck and headend arrangement, applied to a browser tab.

Without simulcast, a publisher in a group call must upload one video stream, and every subscriber — whether they are on gigabit fiber or a hotel Wi-Fi — receives that same stream. If you drop the quality to protect the worst connection, you insult the best one. If you hold quality for the best connection, you destroy the worst one. There is no way out.

With simulcast, the publisher encodes the same camera feed at multiple spatial resolutions simultaneously (say, 1280×720, 640×360, and 320×180) and sends all three as independent RTP streams to the SFU. The SFU receives all three streams. For each subscriber, the SFU reads that subscriber's downstream bandwidth estimate and forwards only the layer that fits. Two subscribers watching the same speaker at the same moment may be receiving completely different quality levels — and neither one knows. This is the "upload once, download many" insight from rung 7, made concrete.

SVC (Scalable Video Coding) is a different lever for the same problem. Instead of three independent RTP streams, the encoder embeds spatial and temporal quality layers inside a single stream using a dependency structure. A base layer is decodable alone; enhancement layers reference the base layer and add fidelity. The SFU can drop enhancement packets before forwarding without asking the encoder for anything new. SVC is more bandwidth-efficient on the uplink (one stream, not three) at the cost of requiring codec support — VP9 and AV1 expose it; H.264 does not in any form that mainstream SFUs exploit.

Codecs are the prerequisite for all of this. You cannot use VP9 SVC if the endpoint does not support VP9. You cannot prefer AV1 if Safari does not have a hardware encoder on the device in front of it. Understanding the codec landscape is what lets you make a principled decision about which lever is available to pull in a given deployment.

---

## What's actually happening

### The audio side: Opus

Opus is the mandated audio codec for WebRTC browsers (RFC 7251 / RFC 7874). Every WebRTC browser endpoint supports it; there is nothing to negotiate. The implementation is worth understanding anyway:

- Opus is a hybrid codec that internally chooses between a SILK mode (optimized for speech, descends from Skype's codec) and a CELT mode (optimized for music and low latency), or a hybrid of both, on a per-frame basis as input characteristics change. You do not control this; the encoder decides each 20 ms frame.
- Bitrate is dynamic. For voice calls, the encoder can run as low as around 6 kbps. Stereo music quality can run to 128 kbps or more. Most conferencing stacks let it float between roughly 20 and 64 kbps depending on network conditions.
- DTX (Discontinuous Transmission) is available. When `usedtx=1` is set in SDP, the encoder suppresses packets during silence, roughly halving average audio bandwidth in a call where participants are not all speaking. DTX only engages in SILK/Hybrid mode; if the content is classified as music, CELT runs continuously.
- FEC (Forward Error Correction) is built in. Opus can embed a low-bitrate copy of the previous frame in the current packet. If the previous packet is lost, the receiver can conceal it from the embedded copy. This adds a small bandwidth overhead but significantly improves perceptual quality on lossy links.
- G.711 (PCMA/PCMU) is still present in the codec list because PSTN gateways require it. For browser-to-browser calls it is irrelevant; it should be deprioritized or removed via `setCodecPreferences`.

There is no meaningful audio codec decision to make for browser WebRTC. The decision is in the parameters: bitrate ceiling, DTX, and FEC.

### The video side: the codec landscape

**VP8**

VP8 is specified as the mandatory video codec for browsers in RFC 7742. Every conformant WebRTC browser supports it. That is VP8's main virtue: guaranteed interoperability. Its compression efficiency is well below what VP9, H.264 High Profile, or AV1 achieves at the same visual quality. For new deployments, VP8 is the fallback floor, not the preferred choice. Its simulcast story is mature; it is the codec that most SFU implementations target first because ubiquity.

**H.264 (AVC)**

RFC 7742 also mandates that browsers support H.264 Constrained Baseline Profile (level 1.2 minimum, level 1.3 Constrained High recommended). Safari has supported H.264 for much longer than it has supported VP9 or AV1, so H.264 remains the practical interop baseline when you are uncertain what the remote endpoint supports — particularly when one side is a native iOS or macOS application.

The tradeoffs: H.264 hardware encoders are ubiquitous on mobile silicon, so it is the cheapest codec to encode on battery-powered devices. Licensing through the MPEG-LA patent pool applies if you are transcoding or storing H.264 content on a server (browser-to-browser exchange is covered by a royalty-free browser license). H.264 does not have a usable SVC mode in the WebRTC ecosystem; you get simulcast or you get nothing for adaptive quality.

**VP9**

VP9 is Google's successor to VP8, open source and royalty-free. It delivers roughly 30–40% better compression than VP8 at the same visual quality. Chrome, Firefox, Edge, and Safari (15+) all support it. As of 2026, VP9 is the default codec in Google Meet and Jitsi for most browser pairs.

The critical advantage for SFU architecture: VP9 supports SVC natively, with a well-specified dependency structure that SFUs can exploit. You can configure a VP9 encoder to produce one stream with multiple spatial and temporal layers using the `scalabilityMode` parameter described below.

**AV1**

AV1 is the Alliance for Open Media's royalty-free next-generation codec. It achieves notably better compression than VP9 — relevant for high-resolution or high-frame-rate streams — and was designed with SVC as a first-class feature across all three dimensions (spatial, temporal, quality). Chrome, Firefox, and Edge support AV1 encoding in WebRTC. Safari decodes AV1 on hardware-capable devices (iPhone 15 Pro and newer, M3 Mac and newer as of 2026) but the encoding side in Safari WebRTC is still experimental. For deployments requiring universal browser support without a server-side transcoding fallback, AV1 is not yet the safe primary choice; it should be offered as a preference and allowed to negotiate down. Check current compatibility tables before committing AV1 as a hard requirement.

AV1 real-time encoding at high resolutions is also computationally expensive. Software AV1 encode at 1080p30 is feasible on a modern desktop but punishing on a mid-range laptop or phone without hardware encode acceleration. Verify that your target device fleet can sustain the encoder load before mandating AV1.

**Practical codec priority for a 2026 deployment**

For a group video conferencing product targeting modern browsers with no mobile-native requirement: prefer VP9 first (efficiency, SVC, near-universal browser support), VP8 second (guaranteed fallback), H.264 third (Safari interop if needed), AV1 only for subscribers fingerprinted as capable.

For a product with native iOS / macOS clients in the picture: H.264 Constrained Baseline as the safe baseline for cross-platform sessions; VP9 or AV1 as an upgrade path for browser-to-browser pairs.

Always verify current browser support against MDN, caniuse, or the browser release notes before a production decision. The AV1 story in Safari is evolving and may have changed since this was written.

### Codec negotiation in SDP

When `createOffer` runs, the browser generates an SDP block like this for the video section:

```
m=video 9 UDP/TLS/RTP/SAVPF 96 97 98 99 100 101
...
a=rtpmap:96 VP8/90000
a=rtpmap:97 rtx/90000
a=fmtp:97 apt=96
a=rtpmap:98 VP9/90000
a=rtpmap:99 rtx/90000
a=fmtp:99 apt=98
a=rtpmap:100 H264/90000
a=fmtp:100 level-asymmetry-allowed=1;packetization-mode=1;profile-level-id=42e01f
...
```

The payload types are listed in the `m=` line in preference order: the first number wins if the remote accepts it. The remote's answer will contain a pruned list of only the codecs it accepts, also in preference order.

**`setCodecPreferences`** lets you reorder or prune this list before `createOffer` or `createAnswer`. You call it on the transceiver, not the connection:

```js
const [pc] = [new RTCPeerConnection()];
const transceiver = pc.addTransceiver(videoTrack, { direction: 'sendrecv' });

// Get the codecs this browser can use
const codecs = RTCRtpSender.getCapabilities('video').codecs;

// Reorder: prefer VP9, then H.264, drop VP8
const preferred = [
  ...codecs.filter(c => c.mimeType === 'video/VP9'),
  ...codecs.filter(c => c.mimeType === 'video/H264'),
  ...codecs.filter(c => c.mimeType === 'video/VP8'),
];

transceiver.setCodecPreferences(preferred);
// Now createOffer() will list VP9 first
```

`setCodecPreferences` must be called before `createOffer` or `createAnswer`. It cannot be used to add codecs the browser does not support — only to reorder or remove from the supported set.

### Simulcast: three streams from one camera

Simulcast is configured at the time of transceiver creation by populating the `sendEncodings` array inside `addTransceiver`. Each entry in that array corresponds to one RTP encoding layer; it must include a `rid` (Restriction Identifier) string that uniquely names the layer:

```js
const transceiver = pc.addTransceiver(videoTrack, {
  direction: 'sendonly',
  sendEncodings: [
    {
      rid: 'high',
      maxBitrate: 2_000_000,       // 2 Mbps ceiling
      scaleResolutionDownBy: 1,    // full resolution (e.g. 1280x720)
    },
    {
      rid: 'medium',
      maxBitrate: 800_000,
      scaleResolutionDownBy: 2,    // half linear (640x360)
    },
    {
      rid: 'low',
      maxBitrate: 200_000,
      scaleResolutionDownBy: 4,    // quarter linear (320x180)
    },
  ],
});
```

The order matters: layers must be specified from highest to lowest quality (or lowest to highest, depending on browser implementation — but convention is highest first when indexing by rid). The SDP that `createOffer` generates will include `a=rid` lines for each encoding and an `a=simulcast:send` line:

```
a=rid:high send
a=rid:medium send
a=rid:low send
a=simulcast:send high;medium;low
```

Three separate SSRC streams travel from the publisher to the SFU over the same DTLS-SRTP connection. The SFU receives three distinct RTP streams identified by their RID extension header. Each has its own SSRC, its own sequence number space, and its own bitrate. The SFU does not mix or transcode them; it selects and forwards.

**A key constraint**: you cannot change the number of encoding layers after the offer/answer negotiation completes. `setParameters` can adjust bitrate, framerate, or active/inactive state of an existing layer, but the structure (number of `rid` entries) is frozen at negotiation time. To add or remove layers, you must renegotiate.

**`setParameters` for live adjustment**:

```js
const sender = transceiver.sender;
const params = sender.getParameters();

// Temporarily disable the high layer under CPU pressure
params.encodings.find(e => e.rid === 'high').active = false;
await sender.setParameters(params);

// Later, restore it
params.encodings.find(e => e.rid === 'high').active = true;
await sender.setParameters(params);
```

Always read parameters with `getParameters()` immediately before calling `setParameters()`, and never mutate a stale copy. The spec's validation requires the parameters object to be fresh (it includes a `transactionId` that expires).

The object `getParameters()` hands back mirrors the `sendEncodings` array you configured, plus fields the browser fills in itself:

```json
{
  "transactionId": "a1b2c3d4",
  "encodings": [
    { "rid": "high",   "active": true, "maxBitrate": 2000000, "scaleResolutionDownBy": 1 },
    { "rid": "medium", "active": true, "maxBitrate": 800000,  "scaleResolutionDownBy": 2 },
    { "rid": "low",    "active": true, "maxBitrate": 200000,  "scaleResolutionDownBy": 4 }
  ],
  "codecs": [ { "mimeType": "video/VP9", "clockRate": 90000, "payloadType": 98 } ]
}
```

`encodings` is what you mutate (toggling `active`, adjusting `maxBitrate`); `transactionId` is what the browser checks to reject a stale write.

### Verifying simulcast layers in `getStats`

When simulcast is active, `RTCPeerConnection.getStats()` returns one `RTCOutboundRtpStreamStats` entry per RTP stream. Each entry has a `rid` property that maps it back to the encoding name you configured. Look for the `bytesSent`, `framesSent`, `framesPerSecond`, and `qualityLimitationReason` fields on each:

```js
const report = await pc.getStats();
for (const [, stat] of report) {
  if (stat.type === 'outbound-rtp' && stat.kind === 'video') {
    console.log(
      `rid=${stat.rid}`,
      `bytes=${stat.bytesSent}`,
      `fps=${stat.framesPerSecond}`,
      `limited=${stat.qualityLimitationReason}`,
    );
  }
}
```

If simulcast is working you will see three `outbound-rtp` entries for video with distinct `rid` values. If you only see one, the offer did not successfully include the simulcast lines — usually because the transceiver was created via `addTrack` (which does not support simulcast) instead of `addTransceiver`, or because the remote SDP was modified in a way that dropped the `a=simulcast` line.

The `qualityLimitationReason` field tells you why a layer is being scaled back: `"bandwidth"` means the encoder is hitting the bitrate ceiling, `"cpu"` means the encoder cannot keep up with the frame rate, `"none"` means no limitation. This is a first-order diagnostic for whether your bitrate ceilings are correctly calibrated.

### SVC: one stream, layered internally

Scalable Video Coding embeds the quality hierarchy inside a single encoded stream using codec-level dependencies. A VP9 SVC stream with two spatial layers and three temporal layers (denoted `S2T3` in the scalability mode nomenclature) is still one SSRC, one sequence number space. The SFU reads the dependency descriptor (a header extension) and can drop packets belonging to higher layers — specifically, it can safely discard any packet that is not in the base spatial layer's keyframe chain — without causing a decoder error at the subscriber.

SVC modes are configured via the `scalabilityMode` field on each encoding:

```js
const transceiver = pc.addTransceiver(videoTrack, {
  direction: 'sendonly',
  sendEncodings: [
    {
      rid: 'video',
      maxBitrate: 2_000_000,
      scalabilityMode: 'L3T3',   // 3 spatial, 3 temporal layers
    },
  ],
});
```

Common mode names (defined in the W3C WebRTC SVC spec):
- `L1T3` — 1 spatial layer, 3 temporal layers. Good for temporal-only adaptation without resolution change.
- `L2T3` — 2 spatial layers, 3 temporal layers.
- `L3T3` — 3 spatial layers, 3 temporal layers. Full SVC.
- `S2T1`, `S3T1` — Simulcast modes (the "S" prefix denotes spatially independent streams, i.e. not real SVC).

VP9 supports SVC in Chrome, Firefox, and Edge as of this writing. AV1 has deeper SVC support in the codec itself but browser WebRTC implementations are catching up; check current support before relying on AV1 SVC in production. Safari has limited SVC support — primarily temporal-only modes — as of 2026; verify against MDN before including Safari in any SVC-dependent quality adaptation path.

SVC vs. simulcast tradeoff in brief:
- Simulcast: three independent streams, publisher CPU encodes all three; SFU can switch layers at any time without waiting for a keyframe (because each layer is independently decodable); universal codec support.
- SVC: one stream, less publisher uplink bandwidth, lower publisher CPU if the codec's hardware path supports it; the SFU needs to understand the dependency structure to forward sub-layers; less consistent browser support, especially in Safari.

For maximum compatibility, deploy simulcast with VP8 or VP9. Offer SVC as an optimization for VP9/AV1 on Chrome/Firefox where support is well-established.

### The SFU layer selection rule

The SFU must decide, per subscriber, per keyframe interval, which simulcast layer to forward. The rule has three inputs:

1. **Subscriber available downlink bandwidth** — estimated from REMB (Receiver Estimated Maximum Bitrate) feedback and/or TWCC (Transport-Wide Congestion Control) probing. The subscriber's receiver sends these RTCP messages back to the SFU; the SFU extracts the estimate.

2. **Actual bitrate of each available layer** — measured by the SFU from the incoming RTP streams. A layer sending 800 kbps is only useful to a subscriber whose link can absorb it with headroom.

3. **Layer activity** — a layer that the publisher has set to inactive (or that is being throttled to zero by CPU limitation) is not available regardless of subscriber bandwidth.

The forwarding rule, stated as an algorithm:

```
For subscriber S:
  bandwidth_estimate = S.remb_or_twcc_estimate_bps
  HEADROOM = 1.2   // only select a layer if the link can carry 120% of its bitrate
                   // (avoids thrashing on marginal bandwidth)

  best_layer = null
  for layer in [high, medium, low]:   // highest first
    if layer.active and layer.current_bitrate_bps * HEADROOM <= bandwidth_estimate:
      best_layer = layer
      break

  if best_layer is null:
    best_layer = low   // always forward the lowest layer; never starve the subscriber

  forward best_layer to S
```

In practice:
- The headroom factor prevents oscillation. Without it, an estimate of exactly 800 kbps causes the SFU to select the medium layer, the medium layer pushes the link to 800 kbps, the estimate dips to 780 kbps, the SFU drops to low, the estimate recovers, and the cycle repeats.
- Layer switches require a keyframe at the receiver unless the codec's depacketizer can splice in mid-stream (SVC can; simulcast generally cannot). For simulcast, the SFU either requests a keyframe from the publisher (`PLI` / `FIR` RTCP message) or waits for the next natural keyframe before committing the switch. Modern SFUs (LiveKit, mediasoup) request a PLI only on up-switches; they allow down-switches immediately since the subscriber can discard the old layer and start rendering the new lower-quality stream from the next intra-coded frame.
- The SFU maintains per-subscriber state: the current forwarded layer, the timestamp of the last switch, and the trend direction of the bandwidth estimate. A hysteresis window (e.g., do not switch up unless the estimate has been stable above the threshold for 2–3 seconds) prevents thrashing from transient measurements.

---

## The workflow (copy this)

This procedure establishes a simulcast sender, confirms the layers are active in stats, and validates the layer selection rule with a manual bandwidth override. You need a running peer connection with a working signaling channel (built in rungs 2–3).

**Step 1 — Replace `addTrack` with `addTransceiver`**

```js
// Before (no simulcast):
// pc.addTrack(videoTrack, stream);

// After (simulcast):
const transceiver = pc.addTransceiver(videoTrack, {
  direction: 'sendonly',  // or 'sendrecv'
  sendEncodings: [
    { rid: 'high',   maxBitrate: 2_000_000, scaleResolutionDownBy: 1 },
    { rid: 'medium', maxBitrate:   800_000, scaleResolutionDownBy: 2 },
    { rid: 'low',    maxBitrate:   200_000, scaleResolutionDownBy: 4 },
  ],
});
```

Do this before calling `createOffer`.

**Step 2 — Optionally set codec preference to VP9**

```js
const caps = RTCRtpSender.getCapabilities('video');
const vp9 = caps.codecs.filter(c => c.mimeType === 'video/VP9');
const rest = caps.codecs.filter(c => c.mimeType !== 'video/VP9');
transceiver.setCodecPreferences([...vp9, ...rest]);
```

**Step 3 — Complete offer/answer as normal**

The SDP your `createOffer` generates will include `a=rid` and `a=simulcast` lines. Verify by logging `offer.sdp` and checking for these lines in the `m=video` section.

**Step 4 — Wait for ICE and DTLS to complete, then poll stats**

```js
function pollSimulcastStats(pc) {
  setInterval(async () => {
    const report = await pc.getStats();
    const layers = [];
    for (const [, s] of report) {
      if (s.type === 'outbound-rtp' && s.kind === 'video') {
        layers.push({
          rid: s.rid,
          kbps: Math.round(s.bytesSent * 8 / 1000),   // rough cumulative; use a delta for rate
          fps: s.framesPerSecond,
          limited: s.qualityLimitationReason,
        });
      }
    }
    console.table(layers);
  }, 2000);
}
```

You should see three rows in the table with distinct `rid` values. If only one row appears, simulcast negotiation failed.

**Step 5 — Test `setParameters` layer toggling**

```js
async function disableLayer(transceiver, rid) {
  const params = transceiver.sender.getParameters();
  const enc = params.encodings.find(e => e.rid === rid);
  if (enc) enc.active = false;
  await transceiver.sender.setParameters(params);
  console.log(`Layer ${rid} disabled`);
}

async function setLayerBitrate(transceiver, rid, maxBitrate) {
  const params = transceiver.sender.getParameters();
  const enc = params.encodings.find(e => e.rid === rid);
  if (enc) enc.maxBitrate = maxBitrate;
  await transceiver.sender.setParameters(params);
  console.log(`Layer ${rid} capped at ${maxBitrate / 1000} kbps`);
}
```

Disable the `high` layer and confirm in `getStats` that its `bytesSent` stops climbing.

**Step 6 — Validate SFU layer selection (if you control the SFU)**

Log the REMB/TWCC estimates the SFU receives from each subscriber. Throttle a test subscriber connection (e.g. Chrome DevTools network throttling to 500 kbps) and confirm the SFU switches to the `low` layer for that subscriber while the other subscriber remains on `high`.

---

## Produce the artifact

### Artifact A — Simulcast sender initialization (fill in)

```js
// simulcast-sender.js
// Replace <YOUR_TRACK> with your MediaStreamTrack from getUserMedia

async function createSimulcastSender(pc, videoTrack) {
  const transceiver = pc.addTransceiver(videoTrack, {
    direction: 'sendonly',
    sendEncodings: [
      {
        rid: 'high',
        maxBitrate: /* fill: max bitrate for full resolution layer in bps */,
        scaleResolutionDownBy: 1,
      },
      {
        rid: 'medium',
        maxBitrate: /* fill: ~40% of high */,
        scaleResolutionDownBy: 2,
      },
      {
        rid: 'low',
        maxBitrate: /* fill: ~10% of high */,
        scaleResolutionDownBy: 4,
      },
    ],
  });

  // Prefer VP9 if available
  const caps = RTCRtpSender.getCapabilities('video');
  const ordered = [
    ...caps.codecs.filter(c => c.mimeType === 'video/VP9'),
    ...caps.codecs.filter(c => c.mimeType !== 'video/VP9'),
  ];
  transceiver.setCodecPreferences(ordered);

  return transceiver;
}
```

### Artifact B — Layer selection rule (fill in)

```js
// sfu-layer-selector.js
// Called on every REMB/TWCC update for subscriberState

const HEADROOM_FACTOR = 1.2;

function selectLayer(subscriberBandwidthBps, layers) {
  // layers is an array of { rid, currentBitrateBps, active }
  // sorted highest to lowest quality

  for (const layer of layers) {
    if (
      layer.active &&
      /* fill: headroom check */
    ) {
      return layer.rid;
    }
  }

  // Fallback: always return the lowest active layer
  const fallback = /* fill: find last active layer */;
  return fallback?.rid ?? layers[layers.length - 1].rid;
}
```

Fill in the headroom check and the fallback expression. The rule should never return `null` — a subscriber always gets the lowest layer rather than nothing.

### Artifact C — Decision table: simulcast vs. SVC

| Dimension | Simulcast | VP9 SVC | AV1 SVC |
|---|---|---|---|
| Publisher uplink cost | 3× streams (3× encode + bandwidth) | 1 stream (one encode) | 1 stream |
| Publisher CPU | Higher (encodes 3 resolutions) | Lower (one encode with layers) | Higher (AV1 is compute-heavy) |
| SFU complexity | Low — forward one of three independent streams | Medium — read dependency descriptor, drop enhancement packets | Medium–High — AV1 dep. descriptor newer, less battle-tested in SFUs |
| Layer switch latency | Needs keyframe (PLI request, ~100–500 ms) | Can switch temporal layers immediately; spatial switch still needs keyframe | Same as VP9 in practice |
| Safari support (2026) | VP8/H.264 simulcast: yes. VP9 simulcast: yes | Temporal SVC only, verify before relying on spatial | Decode-only on new hardware; encode not ready for production |
| Recommended use | Default for any mixed-browser deployment | Chrome/Firefox deployments, known-capable device fleets | Watch this space; not a safe primary choice yet |

---

## Pitfalls

**Pitfall 1 — Using `addTrack` instead of `addTransceiver`**

`addTrack` does not accept `sendEncodings`. Simulcast must be configured at transceiver creation via `addTransceiver`. If you call `addTrack` and then try to add RIDs via `setParameters`, the browser will reject the parameter change because it cannot change the number of encoding entries after negotiation.

Fix: audit your sender setup and switch to `addTransceiver` anywhere simulcast is required.

**Pitfall 2 — Negotiating simulcast against a plain browser peer (not an SFU)**

Most consumer WebRTC browser implementations do not forward simulcast; they receive all layers but decode only one. If you set up simulcast between two browsers directly (no SFU), both layers will arrive at the remote peer and the remote will typically decode only the first one it encounters. This wastes publisher uplink and remote CPU.

Fix: simulcast is meaningful only when the receiving end is an SFU that understands multi-stream forwarding. In browser-to-browser calls without an SFU, send a single encoding.

**Pitfall 3 — Minimum resolution for three layers**

The browser's encoder will not downscale below a minimum useful size. For three simulcast layers where the lowest layer is scaled by 4×, the source resolution must be at least around 640×360 for the lowest layer (160×90) to be feasible, or at minimum 960×540 for the lowest layer to stay at 240×135. If the source is 480×270, the third layer at 4× becomes 120×67, which many encoders reject or silently disable. As a practical rule, enable three layers only when the source resolution is at least 720p; use two layers for 480p sources.

Fix: check `scaleResolutionDownBy` values against your actual capture resolution, and consider reducing to two encodings for lower-resolution sources.

**Pitfall 4 — Stale `getParameters` / `setParameters` transaction**

The spec requires that `setParameters` be called with the exact object returned by the most recent `getParameters` call, because the parameters object carries a `transactionId` that expires. If you save a reference to a parameters object, modify it later, and call `setParameters`, the call will fail with an `InvalidStateError`.

Fix: always call `getParameters()` immediately before `setParameters()`, in the same synchronous block:
```js
// Correct
const p = sender.getParameters();
p.encodings[0].active = false;
await sender.setParameters(p);

// Wrong: p was captured earlier, transactionId is stale
await sender.setParameters(oldP);
```

**Pitfall 5 — Assuming SVC works in Safari**

As of 2026, Safari's WebRTC SVC support is limited to temporal-only modes (`L1T2`, `L1T3`). Spatial SVC layers (`L2T3`, `L3T3`) may be ignored or incorrectly negotiated. Any product feature that depends on spatial SVC must have a simulcast fallback path for Safari subscribers.

Fix: detect Safari (or, better, test `RTCRtpSender.getCapabilities('video')` for `scalabilityMode` support on the relevant codec) and use simulcast when SVC is unavailable.

**Pitfall 6 — Layer thrashing**

If the SFU's layer selection algorithm switches layers every second because the bandwidth estimate is hovering near a layer boundary, subscribers see a jarring alternation between 720p and 360p. This is worse perceptually than sticking with 360p.

Fix: introduce hysteresis. Require that the bandwidth estimate be above the layer threshold for at least 2–3 consecutive seconds before switching up. Allow immediate down-switches. This asymmetric hysteresis trades slower quality recovery for a smoother experience during marginal network conditions.

**Pitfall 7 — Forgetting `profile-level-id` for H.264 negotiation**

H.264 SDP includes a `profile-level-id` parameter that encodes the profile (Baseline vs. High) and level. A Constrained High Profile offer will not be accepted by a Baseline-only decoder, even though both are "H.264." Mismatched `profile-level-id` values in offer and answer cause the negotiation to either fall back to a lower profile or fail entirely.

Fix: when filtering H.264 codecs via `setCodecPreferences`, include only the specific profile-level-id entries you know the remote supports, or leave H.264 in the full codec list and let the browser negotiate it automatically.

---

## Terms used

- **Simulcast** — A configuration where one WebRTC sender encodes and transmits multiple independent RTP streams of the same source at different resolutions and bitrates, allowing an SFU to forward the most appropriate one to each subscriber.
- **RID (Restriction Identifier)** — A per-encoding string label (`rid: 'high'`) that identifies a simulcast layer in both the SDP and the RTP header extension, enabling the SFU to route each layer independently.
- **`scaleResolutionDownBy`** — An encoding parameter that tells the browser's encoder to divide the source width and height by the given factor before encoding. A value of 2 produces half-width, half-height output.
- **`sendEncodings`** — The array of `RTCRtpEncodingParameters` objects passed to `addTransceiver` to configure simulcast (or a single encoding). Each element corresponds to one outgoing RTP stream.
- **`setParameters` / `getParameters`** — The RTCRtpSender methods for reading and modifying live encoding parameters (bitrate, active/inactive, framerate cap). Cannot change the structure of the encoding array; only the values within existing entries.
- **`setCodecPreferences`** — An `RTCRtpTransceiver` method for reordering or pruning the codec list before offer/answer generation. Must be called before `createOffer` or `createAnswer`.
- **SVC (Scalable Video Coding)** — A codec-level encoding strategy where a single stream contains a base layer decodable alone, plus optional enhancement layers that add fidelity. An SFU can drop enhancement packets to reduce the effective bitrate without requesting a new encode from the publisher.
- **`scalabilityMode`** — An encoding parameter string (e.g. `'L3T3'`) that specifies the SVC configuration: `L` = number of spatial layers, `T` = number of temporal layers.
- **Temporal layer** — A frame-rate subdivision within an encoded stream. A 30 fps stream with 3 temporal layers can be decoded at 30, 15, or 7.5 fps by discarding progressively more temporal layers.
- **Spatial layer** — A resolution subdivision. A spatial layer stack of `[720p, 360p, 180p]` allows the SFU to serve subscribers at any of the three resolutions from one publisher stream.
- **REMB (Receiver Estimated Maximum Bitrate)** — An RTCP feedback mechanism by which a receiver reports its estimated available downlink bandwidth to the sender (or, in an SFU, to the SFU so it can select the appropriate layer).
- **TWCC (Transport-Wide Congestion Control)** — A more precise congestion estimation mechanism where the receiver reports per-packet arrival timestamps, allowing the sender-side algorithm (GCC / SCReAM) to estimate bandwidth and packet loss with higher fidelity than REMB.
- **PLI (Picture Loss Indication)** — An RTCP message sent by a receiver (or SFU) requesting that the sender transmit a keyframe immediately. Used when switching simulcast layers to allow the receiver to start decoding the new layer without a full IDR frame in its buffer.
- **Keyframe (IDR frame)** — A fully self-contained video frame that does not depend on any previously decoded frames. Required as the starting point when switching to a new simulcast layer or recovering from loss.
- **`RTCOutboundRtpStreamStats`** — The stats entry type that describes one outgoing RTP stream. When simulcast is active, one per RID.
- **`qualityLimitationReason`** — A field on `RTCOutboundRtpStreamStats` indicating why the encoder is constrained: `'none'`, `'bandwidth'`, `'cpu'`, or `'other'`.
- **DTX (Discontinuous Transmission)** — An Opus feature that suppresses audio packets during silence to reduce bandwidth.
- **FEC (Forward Error Correction)** — A redundancy mechanism (used in Opus audio and optionally in RED for video) where recovery data for a previous packet is embedded in the current one, allowing the receiver to reconstruct a lost packet without a retransmit.

---

## Going deeper

**Read next:**

- [W3C WebRTC SVC Extension](https://www.w3.org/TR/webrtc-svc/) — the authoritative reference for `scalabilityMode` strings, the dependency-descriptor header extension, and which codec/mode combinations are valid.
- [RFC 7742](https://datatracker.ietf.org/doc/html/rfc7742) — WebRTC Video Processing and Codec Requirements; the normative source for VP8 and H.264 mandates.
- [MDN: RTCRtpSender.setParameters()](https://developer.mozilla.org/en-US/docs/Web/API/RTCRtpSender/setParameters) — authoritative reference for parameter mutation semantics, transaction ID behavior, and which fields are mutable.
- [LiveKit blog: An introduction to WebRTC Simulcast](https://blog.livekit.io/an-introduction-to-webrtc-simulcast-6c5f1f6402eb/) — a production-oriented walkthrough of simulcast in a real SFU, with layer selection details.
- [BlogGeek.me: Making sense of getStats](https://bloggeek.me/getstats/) — deep dive into WebRTC stats, indispensable for diagnosing simulcast and codec issues in the field.

**Practice:**

1. Build a minimal three-party page: two publisher tabs (one on a throttled connection) and one subscriber tab. Observe the SFU switching layers in real time from the stats panel.
2. Compare `getStats` output for the same video stream with VP8 vs. VP9 codecs. Note the difference in `bytesSent` over the same 10-second window at the same visual quality — this is your compression efficiency proof.
3. Implement the hysteresis rule: measure how many layer switches per minute you get before and after adding the 2-second stability window on up-switches.

**Bridge to rung 9:**

You now know how to give every subscriber the quality layer that fits their bandwidth. Rung 9 closes the loop: how does the system *know* what bandwidth is available, and what happens when that estimate is wrong? Bandwidth estimation (GCC, SCReAM, TWCC), packet loss concealment, FEC, RTX retransmission, and the full congestion control feedback loop are the mechanisms that make the layer selection rule above work on real, variable networks rather than just in a controlled lab.
