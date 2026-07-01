# Bandwidth Estimation and Resilience on Bad Networks

> **Surviving the real world**: Congestion control, the repair toolkit, and reading the stats that tell you which mechanism is firing.

**Tier:** Expert  ·  **Lesson handle:** Use network throttling (DevTools or a traffic shaper) to induce loss and delay, capture a `getStats` timeline, and write up the cause-and-effect chain you observe — bitrate adaptation, retransmissions, and keyframe requests all visible in the numbers.

---

## Intuition

Imagine you are filling a bathtub through a garden hose, but someone keeps pinching the hose without warning you. You cannot see the kink — you only notice that the tub is filling more slowly. Your job is to figure out how hard the hose is pinched, adjust how fast you pour, and, when water spills anyway, clean it up before it ruins the floor.

WebRTC's congestion-control system is that entire loop: estimating the effective pipe width, driving the encoder to match it, and patching the holes that form when packets drop or arrive out of order. The brilliant and counterintuitive part is that the receiver sees the congestion first — it feels packets arriving late or not at all — but the sender is the one who must turn the encoder down. Closing that feedback loop across an unreliable network, fast enough to matter, is the core engineering problem this lesson is about.

Most developers who have shipped a WebRTC demo have never stressed that loop intentionally. They tested on localhost or a fast office Wi-Fi and called it done. The first train commute, hotel conference room, or 4G handoff taught them that "works on my machine" is not a product. This lesson gives you the tools to test the loop on purpose and read what the system is actually doing.

---

## What's Actually Happening

### The congestion-control stack

WebRTC's default congestion controller is **Google Congestion Control (GCC)**. It runs inside the browser's native WebRTC stack (libwebrtc in Chrome and Edge; a compatible implementation in Firefox and Safari) and is not directly configurable by JavaScript — but its inputs and outputs are fully observable through the Stats API.

GCC fuses two independent signals into a single bandwidth estimate:

#### 1. Delay-based estimation (the main channel)

Every RTP packet leaving the sender is timestamped. The receiver records when each packet actually arrived. The difference between the inter-send gap and the inter-arrival gap is the **one-way delay variation**, also called the **inter-arrival gradient**. When packets that were sent 10 ms apart arrive 15 ms apart, queuing is building somewhere in the network — a queue you are helping to fill.

GCC feeds that gradient into a Kalman filter that tracks the state of the link (underloaded, normal, or overloaded). When overload is detected, the sender is instructed to back off. When things are calm, the estimate drifts upward slowly — a deliberate asymmetry, because the cost of accidentally overwhelming the link is higher than the cost of not using a few extra kilobits.

The mechanism that delivers the arrival timestamps back to the sender is **Transport-Wide Congestion Control (TWCC)**, which is a RTCP feedback extension (RFC draft `draft-holmer-rmcat-transport-wide-cc-extensions`). TWCC attaches a transport-sequence-number to every packet regardless of its SSRC, and the receiver sends feedback reports at ~50 ms intervals summarizing arrival times for all packets across all streams. This is the reason congestion control in modern WebRTC is much better than in the early REMB era: the sender sees a contiguous sequence instead of per-stream fragments, so queue buildup is visible before it becomes loss.

> REMB (Receiver Estimated Maximum Bitrate) is the older mechanism, still seen in SDP as `goog-remb`. Modern stacks prefer TWCC. You will still see REMB offered in older SFUs as a fallback; if both are negotiated, TWCC wins.

#### 2. Loss-based estimation (the backstop)

If delay is the early-warning system, loss is the house already on fire. When packet-loss fraction exceeds roughly 10%, GCC's loss-based component forces the bitrate down hard regardless of what the delay model says. Below roughly 2%, the loss component allows the bitrate to creep up. Between 2 and 10%, it holds steady. (These thresholds are implementation-defined and have evolved over libwebrtc releases — treat them as rough guidance, not constants.)

#### The rate controller

The two signals feed a rate controller that outputs a target bitrate. The sender then sets the encoder to encode at or below that target by calling `setParameters` on the `RTCRtpSender`:

```js
const sender = pc.getSenders().find(s => s.track.kind === 'video');
const params = sender.getParameters();
params.encodings[0].maxBitrate = targetBitsPerSecond;
await sender.setParameters(params);
```

In practice, browsers drive this automatically — you do not have to poll GCC and call `setParameters` yourself in a normal peer connection. But when you use an SFU that runs its own bandwidth estimator and sends REMB or TWCC feedback on behalf of subscribers, the SFU is doing exactly this: translating its downstream estimates into RTCP feedback that the sender's encoder controller interprets.

---

### The repair toolkit

Even with perfect congestion control, packets will drop. Four mechanisms exist to deal with that, each solving a different failure mode:

#### NACK + RTX (retransmit the missing packet)

When the receiver's RTP stack detects a gap in the sequence number stream, it sends a **Negative ACKnowledgement (NACK)** RTCP message naming the missing sequence numbers. The sender looks those packets up in its retransmission buffer and sends them again, typically on a dedicated **RTX** (retransmission) SSRC with its own payload type. The receiver's jitter buffer can then reorder and play out the late-arriving original packet.

NACK+RTX is effective for isolated random loss at low to moderate rates. Its weakness: round-trip time. On a 200 ms RTT link, a NACK for a packet that dropped arrives at the sender ~100 ms after the loss, the retransmission takes another ~100 ms to arrive, and the total repair latency is ~200 ms. For video that is encoding at 30 fps (one frame every 33 ms), a 200 ms repair may arrive too late to be useful before the jitter buffer's playout deadline. For audio, where the perceptual gap from a single 20 ms packet is brief but jarring, NACK is rarely fast enough — FEC (below) is preferred.

Stats to watch: `nackCount` on `inbound-rtp` (receiver is asking for retransmissions) and `retransmittedPacketsSent` on `outbound-rtp` (sender is fulfilling them). A spike in one without the other is a red flag — e.g., NACKs being sent but not fulfilled means the sender's retransmit buffer has already evicted the packet.

#### PLI / FIR (request a fresh keyframe)

When video decoding goes wrong — not just a missing slice but a lost keyframe or a reference frame so corrupted that subsequent P-frames are undecodable — the receiver sends a **Picture Loss Indication (PLI)** or **Full Intra Request (FIR)** RTCP message. Both ask the encoder to produce a new I-frame (keyframe). The difference: PLI is "I've lost the thread, please send a keyframe when convenient"; FIR is a stronger demand used when the receiver cannot continue without one.

Keyframes are expensive — an I-frame for 720p can be 10–30× the size of a typical P-frame. A high `pliCount` or `firCount` in your stats means something upstream is causing repeated decoding failures: probably sustained packet loss, but also possible causes include aggressive bitrate drops that force the encoder to flush its reference structure, simulcast layer switches (which always require a keyframe), or a DTLS renegotiation.

Stats to watch: `pliCount` and `firCount` on both `inbound-rtp` (receiver-side, how many it sent) and `outbound-rtp` (sender-side, how many it received and honored).

#### FEC (send redundancy proactively)

Forward Error Correction sends repair data alongside the original data so the receiver can reconstruct a lost packet without waiting for a retransmission round trip. Two flavors matter in WebRTC:

**Opus in-band FEC** (`useinbandfec=1`): The Opus audio encoder encodes the previous frame at a lower bitrate and embeds it inside the current frame's payload. If the current frame is received but the previous one was lost, the receiver can reconstruct an approximation of the lost frame from the redundant copy. This costs roughly 10–20% additional bitrate and is enabled by default in most browsers. It is transparent — you do not have to negotiate it explicitly, just ensure the SDP parameter is present.

**RED (Redundant Encoding and Decoding) for audio** (`audio/red`): A more explicit wrapper format (RFC 2198) that bundles the current audio frame with one or two previous frames in a single RTP packet. More redundancy than in-band FEC, higher overhead, better protection against burst loss.

**ULPFEC (Uneven Level Protection FEC) for video**: RFC 5109 — the sender transmits repair packets that can reconstruct lost media packets. In practice ULPFEC benefits are limited; libwebrtc tends to prefer RTX over ULPFEC for video. ULPFEC overhead can actually hurt performance under congestion because it adds bandwidth that the congestion controller must account for.

The key mental model for FEC vs NACK: FEC buys you time at the cost of bandwidth, NACK buys you time at the cost of latency. On a high-bandwidth, high-RTT satellite link you favor FEC. On a low-latency, loss-prone LTE link you favor NACK.

#### The jitter buffer (absorb arrival variance)

Packets that were sent evenly do not arrive evenly. Router queue fluctuations, CPU interrupts, and Wi-Fi contention create arrival bursts and gaps. The **jitter buffer** (called NetEQ for audio in libwebrtc) holds arriving packets and plays them out on a smooth schedule, absorbing the variance.

The buffer has an adaptive depth. When jitter increases, it grows to avoid underruns (glitches). When jitter decreases, it shrinks to reduce latency. The tradeoff is direct: a deeper jitter buffer sounds smoother but has higher glass-to-glass latency.

In video, the jitter buffer assembles RTP packets into complete frames before passing them to the decoder. A missing packet that has been NACK'd will be held for in the buffer waiting for the retransmission; if it does not arrive within the playout deadline, the frame is discarded and a PLI may be sent.

Stats to watch: `jitter` on `inbound-rtp` (arrival variance in seconds; multiply by 1000 for ms) and `jitterBufferDelay` / `jitterBufferEmittedCount` on `inbound-rtp` (divide the first by the second to get average buffer depth in seconds).

---

### How simulcast connects to congestion control

Recall from L08 that simulcast sends multiple spatial or temporal encoding layers from the publisher. The SFU selects which layer to forward to each subscriber independently. This is where congestion control and resilience meet at the architecture level:

When the subscriber's downlink is congested — the SFU's transport detects TWCC feedback showing delay building — the SFU can switch to forwarding a lower simulcast layer. This happens without touching the publisher at all. The subscriber receives a lower-resolution or lower-framerate stream but the session does not freeze or rebuffer.

Layer switching always requires a keyframe, because the new layer is a different RTP stream with its own reference structure. The SFU will either request a keyframe from the publisher (PLI) or wait for a natural one, depending on its implementation. This is why you see correlated PLI spikes and bitrate drops in stats during network stress — they are not independent events; the SFU is executing a planned degradation.

SVC (Scalable Video Coding, L08) makes this even smoother: since all temporal and spatial layers share the same base stream, switching between them does not require a keyframe, making adaptation nearly seamless.

---

## The Workflow (Copy This)

This procedure induces controlled network degradation, captures WebRTC stats, and maps the numbers to the mechanisms.

### Prerequisites

- Two browser tabs open on the same machine (or two machines on the same LAN)
- A minimal peer connection with video (the demo from L05 works)
- Chrome DevTools (Network throttling) or an OS-level traffic shaper
- A stats-polling loop (code below)

### Step 1 — Set up the stats poller

Paste this into the sending tab's console after the connection is established:

```js
// Capture a snapshot every 2 seconds, store in window._statsLog
window._statsLog = [];

window._statsPoll = setInterval(async () => {
  const pc = window._pc; // replace with however you hold your RTCPeerConnection
  const report = await pc.getStats();
  const snap = { ts: Date.now(), stats: {} };

  report.forEach(stat => {
    if (['outbound-rtp', 'inbound-rtp', 'candidate-pair'].includes(stat.type)) {
      snap.stats[`${stat.type}:${stat.ssrc ?? stat.id}`] = stat;
    }
  });

  window._statsLog.push(snap);
}, 2000);

console.log('Stats polling started. Stop with clearInterval(window._statsPoll).');
```

On the **receiving** tab, run the same snippet but include `inbound-rtp` only — that is where NACK, PLI, jitter, and keyframe counts live from the receiver's perspective.

### Step 2 — Establish a baseline

Let the call run for 30 seconds on a clean network. Note:

- `outbound-rtp.bytesSent` delta per interval → current send bitrate
- `outbound-rtp.qualityLimitationReason` (should be `none`)
- `inbound-rtp.jitter` (should be very low on localhost)
- `inbound-rtp.packetsLost` (should be zero)
- `candidate-pair.availableOutgoingBitrate` (the CC estimate; Chrome only)

### Step 3 — Induce packet loss

In Chrome DevTools → Network tab → throttle to "Slow 3G" (roughly 400 kbps down, 400 kbps up, 2000 ms latency). Alternatively, on macOS use `pfctl` or the Network Link Conditioner; on Linux use `tc netem`.

Wait 10–15 seconds. Then add random packet drop:

**Chrome DevTools (as of 2025):** DevTools throttling does not expose per-packet loss rate directly. Use the Network Link Conditioner preference pane (macOS) or `tc netem` (Linux) for loss injection:

```bash
# Linux: add 10% random loss and 100ms delay on loopback
sudo tc qdisc add dev lo root netem loss 10% delay 100ms
# Remove it later:
sudo tc qdisc del dev lo root
```

### Step 4 — Observe adaptation

Watch the stats log. You should see within 5–10 seconds:

- `outbound-rtp.bytesSent` rate drop (GCC backing off)
- `outbound-rtp.qualityLimitationReason` flipping to `bandwidth`
- `outbound-rtp.retransmittedPacketsSent` increasing (RTX firing)
- `inbound-rtp.nackCount` increasing on the receiver (it is asking for retransmits)
- `inbound-rtp.pliCount` increasing if loss is severe enough to break the decoder
- `inbound-rtp.jitter` rising

### Step 5 — Restore and observe recovery

Remove the throttle / `tc` rule. Watch the stats log. GCC's delay-based estimator should begin probing upward: you will see `bytesSent` rate rise in a staircase pattern — the characteristic shape of GCC's AIMD (Additive Increase, Multiplicative Decrease) recovery.

### Step 6 — Dump and analyze

```js
clearInterval(window._statsPoll);
// Print a CSV-ish table for the outbound stream
const ssrcKey = Object.keys(window._statsLog[0].stats)
  .find(k => k.startsWith('outbound-rtp'));

window._statsLog.forEach((snap, i) => {
  const s = snap.stats[ssrcKey];
  if (!s) return;
  const prev = i > 0 ? window._statsLog[i-1].stats[ssrcKey] : null;
  const bytesDelta = prev ? s.bytesSent - prev.bytesSent : 0;
  const bps = Math.round((bytesDelta * 8) / 2); // 2-second interval
  console.log(
    new Date(snap.ts).toISOString(),
    'bitrate:', bps, 'bps',
    'qualityLimit:', s.qualityLimitationReason,
    'rtx:', s.retransmittedPacketsSent,
    'pli:', s.pliCount,
    'nack:', s.nackCount
  );
});
```

---

## Produce the Artifact

After running the workflow above, fill in this cause-and-effect template. This is the deliverable that proves you own the congestion-control feedback loop:

---

**WebRTC Congestion Experiment Report**

**Date / environment:** _________

**Baseline (first 30 s — clean network):**

| Metric | Value |
|---|---|
| Send bitrate | ___ kbps |
| `availableOutgoingBitrate` | ___ kbps |
| `jitter` (inbound-rtp) | ___ ms |
| `packetsLost` | 0 |
| `qualityLimitationReason` | none |

**Degradation phase (throttle / loss applied):**

| Metric | Baseline | Peak degradation | Delta |
|---|---|---|---|
| Send bitrate | | | |
| `packetsLost` | | | |
| `nackCount` (receiver) | | | |
| `retransmittedPacketsSent` (sender) | | | |
| `pliCount` | | | |
| `jitter` | | | |
| `qualityLimitationReason` | | | |

**Cause-and-effect chain I observed:**

> Example: "When I applied 10% loss and 100ms delay, TWCC feedback began showing increasing inter-arrival delay gradients. Within 6 seconds, the outbound bitrate dropped from 1.2 Mbps to 380 kbps (`qualityLimitationReason` → `bandwidth`). During the same window, `nackCount` rose by 47 — the receiver detected 47 lost packets and requested retransmission. `retransmittedPacketsSent` rose by 39, meaning 8 requests went unfulfilled (likely packets already evicted from the RTX buffer). Three PLI events fired when the decoder lost a reference frame, each visible as a brief resolution drop before the encoder produced a keyframe. After removing throttle, bitrate recovered to ~900 kbps over the next 40 seconds in a staircase pattern consistent with AIMD probe-up."

**Recovery timeline (seconds from throttle removal to bitrate plateau):** ___

**Which mechanism did the most work in your run?**
- [ ] NACK+RTX (isolated loss, low RTT)
- [ ] PLI/FIR (decoder failure, reference frame loss)
- [ ] FEC (audio protected without retransmit round trip)
- [ ] Layer switching (simulcast degradation — only if SFU was present)
- [ ] GCC rate reduction (sustained congestion, encoder backed off)

---

## Pitfalls

### 1. Testing only on localhost and calling it done

**Mistake:** The peer connection works perfectly on 127.0.0.1 because the "network" is a kernel buffer with no queue, no loss, and sub-millisecond RTT. GCC's delay-based estimator sees zero gradient and never exercises the congestion path.

**Fix:** Always test with the Network Link Conditioner or `tc netem` adding at minimum 50–100 ms of artificial RTT and 1–3% random loss. That mimics a reasonable LTE connection. Test at 300 kbps to simulate weak 3G.

### 2. Confusing NACK count with packet loss count

**Mistake:** Developers see `nackCount` rising and think it directly equals packets lost. A single lost packet can trigger multiple NACKs (the receiver retries the request if the retransmission does not arrive within a timeout), so `nackCount` > `packetsLost` is normal and expected.

**Fix:** Use `packetsLost` on `inbound-rtp` for the actual loss count. Use `nackCount` as a signal of recovery pressure. Compare `nackCount` to `retransmittedPacketsSent` to see how many requests were fulfilled.

### 3. Treating `availableOutgoingBitrate` as authoritative

**Mistake:** `candidate-pair.availableOutgoingBitrate` (Chrome only) is GCC's smoothed estimate of the available bandwidth on the selected candidate pair. Developers sometimes read it and wonder why the encoder bitrate is far below it.

**Fix:** `availableOutgoingBitrate` is an estimate, not a permission slip. The encoder target will always be set conservatively below the estimate with headroom. There is also a minimum lag: GCC is backward-looking, so it reflects what the network *was* able to carry, not what it can carry right now.

### 4. High PLI rate after adding an SFU

**Mistake:** You add an SFU between peers and `pliCount` spikes even on a clean network. You suspect a bug in your signaling.

**Fix:** Every simulcast layer switch requires a fresh keyframe. If the SFU is aggressively switching layers (common during startup while it calibrates subscriber bandwidth), you will see frequent PLIs. Check whether the SFU has a minimum hold-time before switching layers, and whether it is sending unnecessary PLIs on natural keyframe intervals.

### 5. Expecting FEC to help under sustained congestion

**Mistake:** You enable ULPFEC for video and expect fewer PLIs under network stress, but the call quality actually gets worse.

**Fix:** FEC adds overhead. Under severe congestion, that overhead makes things worse — you are spending congestion budget on repair packets that might themselves get lost. FEC is most valuable for moderate, random loss at a rate where you have spare bandwidth. Under GCC-induced bitrate reduction, the system has already determined there is no spare bandwidth, so additional FEC overhead is counter-productive.

### 6. Reading stats on one side only

**Mistake:** You poll `getStats` on the sending peer and report "no NACKs, no PLIs." Everything looks fine.

**Fix:** NACK and PLI counts are most meaningful on the **receiving** side (where they are generated). On the sending side, `nackCount` on `outbound-rtp` is the number of NACKs the sender received and acted on, which is a lagging indicator. Pull stats from both sides and correlate by timestamp.

### 7. Missing the AIMD probe-up after recovery

**Mistake:** You remove the throttle, the call recovers, and you declare success. In reality the encoder is still running at the floor bitrate GCC parked it at, and the room of 100-ms jitter GCC added to its estimate will keep it down for longer than the real network requires.

**Fix:** Wait the full recovery period (often 20–60 seconds depending on the estimate's floor and the probe step size) before concluding that the bitrate has normalized. Plot the full time series from your stats log.

---

## Terms Used

- **GCC (Google Congestion Control):** The algorithm built into libwebrtc that fuses delay-based and loss-based signals to estimate available bandwidth and drive the encoder bitrate.
- **TWCC (Transport-Wide Congestion Control):** An RTCP feedback extension that reports arrival times for all packets on a transport (across all SSRCs) back to the sender, giving GCC a global view of queue buildup.
- **REMB (Receiver Estimated Maximum Bitrate):** An older RTCP feedback extension where the receiver computed a bitrate estimate and sent it to the sender. Superseded by TWCC in modern stacks but still seen in older SFUs.
- **One-way delay variation / inter-arrival gradient:** The difference between the gap at which packets were sent and the gap at which they arrived. A positive trend means a queue is building somewhere — the primary signal for delay-based congestion detection.
- **AIMD (Additive Increase, Multiplicative Decrease):** The rate-control shape used by GCC: bitrate increases slowly (additive probe-up) but decreases sharply on congestion (multiplicative back-off).
- **NACK (Negative ACKnowledgement):** An RTCP message from receiver to sender naming sequence numbers of lost packets and requesting retransmission.
- **RTX (Retransmission):** A dedicated SSRC and payload type used to carry retransmitted packets without confusing the primary stream's sequence numbers.
- **PLI (Picture Loss Indication):** An RTCP feedback message asking the sender to produce a new keyframe because the receiver has lost the decoding context.
- **FIR (Full Intra Request):** A stronger keyframe request used when the receiver cannot continue decoding at all without a full I-frame.
- **FEC (Forward Error Correction):** Proactive redundancy: sending repair data alongside original data so the receiver can recover a lost packet without a retransmit round trip.
- **RED (Redundant Encoding and Decoding):** RFC 2198 wrapper format that bundles the current audio frame with previous frames for loss resilience.
- **Opus in-band FEC:** A feature of the Opus codec (`useinbandfec=1`) that embeds a compressed copy of the previous audio frame inside the current packet.
- **ULPFEC (Uneven Level Protection FEC):** RFC 5109 video FEC mechanism; in practice often less useful than RTX for video due to overhead under congestion.
- **Jitter buffer:** A receiver-side queue (NetEQ for audio; frame assembler for video) that holds arriving packets and plays them out smoothly, absorbing arrival-time variance.
- **NetEQ:** Google's adaptive jitter buffer for audio in libwebrtc; can expand, accelerate, or pitch-shift audio to maintain smooth playout during network fluctuation.
- **`qualityLimitationReason`:** A string property on `outbound-rtp` stats (`none`, `bandwidth`, `cpu`, `other`) indicating why the encoder bitrate is being held below its maximum.
- **`availableOutgoingBitrate`:** A Chrome-specific property on `candidate-pair` stats reporting GCC's current smoothed bandwidth estimate for the selected candidate pair.
- **`nackCount`:** On `inbound-rtp`: number of NACKs the receiver has sent. On `outbound-rtp`: number of NACKs the sender has received. Not a direct count of lost packets.
- **`retransmittedPacketsSent`:** On `outbound-rtp`: cumulative packets the sender has retransmitted via RTX in response to NACKs.
- **`pliCount` / `firCount`:** Keyframe-request counts. High values indicate repeated decoder failures — a signal of sustained loss or reference-structure disruption.
- **Simulcast layer switching:** An SFU action that forwards a different spatial/temporal encoding layer to a subscriber, typically triggered by downstream congestion; always requires a keyframe on the new layer.

---

## Going Deeper

**Read next:**
- The IETF GCC draft (`draft-ietf-rmcat-gcc`) and the TWCC header-extension spec to understand exactly what bits travel in the feedback packets and what the Kalman filter is estimating.
- The libwebrtc video stats documentation at `webrtc.googlesource.com/src/+/HEAD/video/g3doc/stats.md` — this is the ground truth for what each stat field means in Chromium's implementation.
- BlogGeek.me's "Making sense of getStats" for a practical field guide to the full report structure, including how to join the `inbound-rtp`, `outbound-rtp`, `remote-inbound-rtp`, and `candidate-pair` reports to get a complete picture.
- The Meetecho blog post on bandwidth estimation in Janus for an SFU operator's perspective on running your own downstream bandwidth estimator.

**Practice:** Run the workflow above on a real mobile device over cellular with the browser's Remote Debugging attached. The numbers you see there — especially the PLI spikes during a handoff — will be qualitatively different from anything you get in a desktop test.

**Bridge to L10 — Running WebRTC in Production:** You now understand the call from the inside: how bandwidth is estimated, how loss is repaired, and how to read the stats that expose what is happening. The final rung zooms out to the operational picture: standing up the TURN relay and SFU that make all of this work at scale, choosing a recording strategy compatible with your security model, and making a defensible build-vs-buy call for each component of the infrastructure.
