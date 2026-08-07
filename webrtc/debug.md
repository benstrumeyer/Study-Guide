---
title: "WebRTC — Peer-to-Peer Media and Data: DEBUGGING"
tags: [webrtc, real-time, networking, browser, debugging, study-guide]
---

# WebRTC: Debugging at Staff Level

> Real-time media fails in layers, on networks you can't reach, for users you'll never meet — so debugging it is less about cleverness and more about a disciplined order of operations that localizes the failing layer before you theorize about the cause.

Most WebRTC bugs are not logic bugs. The JavaScript is usually fine; the failure is on the wire, in the negotiation, or in a network condition your machine never sees. That inverts normal debugging instincts. You cannot set a breakpoint on a dropped STUN packet or a symmetric NAT. What you *can* do is work the layers in order — signaling, then connectivity, then security, then media — and refuse to guess about a layer until you've confirmed the one beneath it is healthy. This page is that discipline written down.

It assumes the [concepts ladder](./concepts.md) as background and the [tools page](./tools.md) as your instruments; here we're concerned with *judgment* — the order of moves, the traps, and when to stop.

---

## How this layer fails

WebRTC has a characteristic failure taxonomy, and naming it is half the battle because each family lives at a different layer and demands a different tool:

- **Signaling failures — the call never starts.** An offer or answer never arrives, arrives out of order, or arrives after the peer connection gave up. The two peers never even attempt media because they never exchanged the metadata to try. The connection sits in `have-local-offer` forever. This is your *own* code and transport (usually [WebSockets](../websockets/_index.md)), not WebRTC — but it *presents* as "WebRTC is broken."

- **Connectivity failures — ICE can't find a path.** Candidates gather but no candidate pair succeeds, and the connection goes to `failed`. This is NAT and firewalls: symmetric NAT defeating server-reflexive candidates, a firewall blocking UDP entirely, or missing/unreachable TURN so there's no relay fallback when the direct paths fail.

- **Security failures — DTLS won't complete.** ICE succeeds — you have a working path — but media never flows because the DTLS handshake stalls. Fingerprint mismatch (from SDP getting mangled in transit), a middlebox dropping the handshake, or fragmentation problems. The tell is: connected on ICE, no media.

- **Media-quality degradation — it connects but it's bad.** Freezes, blur, one-way audio, growing latency, echo. The transport is fine; the problem is bandwidth estimation, layer selection, jitter-buffer behavior, keyframe loss, or codec negotiation landing on something the device can't handle well.

- **Lifecycle and resource failures.** Connections that leak because they were never `close()`d, renegotiation races (glare) that leave the two sides with inconsistent state, tracks that were added but never rendered, `replaceTrack` edge cases. These are the ones that pass a single manual test and rot in production.

- **Scale/topology failures — only in multi-party.** The mesh that dies at the fifth participant. The SFU forwarding the wrong simulcast layer. The regional SFU adding latency because media crosses an ocean it didn't need to. These don't exist in your two-tab local test at all, which is exactly why they're dangerous.

The single most useful reflex is to map any symptom to one of these families *first*, because it immediately tells you which layer to instrument and which to ignore.

---

## The triage sequence — the first fifteen minutes

The order below is not arbitrary. It walks the dependency chain from the concepts ladder *bottom-up in causality*: each layer must be healthy for the next to even be attempted, so you confirm the lower layer before suspecting the higher one. Debugging in this order means you never waste twenty minutes on media quality when the real problem was that the answer never arrived.

**1. Confirm signaling delivered — look here first, always.** Before anything WebRTC-specific, verify the offer reached the far peer and the answer came back. Check the signaling-state machine in `webrtc-internals`: a connection stuck in `have-local-offer` means your answer never arrived — that's a signaling transport bug, and no amount of ICE debugging will help. *Why first:* it's the most common real cause, it's entirely your code, and it masquerades convincingly as a WebRTC failure. Rule it out before you touch ICE.

**2. Read the ICE state and the selected candidate pair — second.** Open `webrtc-internals` and find whether a candidate pair was selected. `failed` with no pair → connectivity problem, go to localization. A pair *was* selected → connectivity is fine, the problem is above it; skip straight to security or media. *Why second:* it's the next layer up, it's binary (pair or no pair), and it cleanly forks the whole investigation.

**3. If ICE succeeded but there's no media, check DTLS — third.** Connected on ICE, silent media path means the security handshake. This is where you drop to packet capture and confirm whether DTLS completed. *Why third:* it's the only thing between "we have a path" and "media flows," so if the path exists and media doesn't, it's here or it's the media layer, and DTLS is the cheaper of the two to rule out.

**4. If media flows but is bad, go to stats — fourth.** Now and only now do you read packet loss, jitter, and bitrate from `getStats()`. *Why last:* quality debugging is the most time-consuming, and doing it before confirming the three layers beneath are healthy is how engineers burn afternoons tuning jitter buffers on a call whose real problem was a relay hop.

The discipline is the payoff: at each step you either localize the fault or eliminate a layer, so within fifteen minutes you know *which* of the failure families you're in, even if you don't yet know the root cause.

---

## Localizing the fault — cutting the search space in half

The bisection strategies here are specific to real-time media because the search space isn't lines of code — it's *layers*, *peers*, and *networks*.

**Bisect by layer (the primary cut).** The triage sequence above *is* a bisection: signaling / connectivity / security / media are four layers stacked in dependency order, and each triage step halves the remaining suspects. The most powerful single question is "did a candidate pair get selected?" — a yes eliminates the bottom two layers, a no eliminates the top two.

**Bisect by peer.** In a two-party call, is the problem the sender or the receiver? The far end's RTCP reports (surfaced in your outbound stats as the remote view of your stream) let you see the *receiver's* experience of *your* upload without instrumenting their machine. If your local outbound looks healthy but the remote-reported loss is high, the problem is downstream of you — the network between you, or their receive side. This cut matters because "the video is bad" tells you nothing about *whose* fault it is until you separate upload from download.

**Bisect across the SFU boundary.** In multi-party, every complaint has two possible homes: the client-to-SFU leg or the SFU-to-other-client leg. Always ask "which side of the server?" and read the SFU's own view before theorizing. A subscriber's frozen stream is meaningless until you confirm the SFU was even *receiving* that publisher's media — which instantly tells you whether to debug the publisher's upload or the subscriber's download.

**Bisect the network by substitution.** When it fails on one network and works on another, you can bisect the network stack by forcing behavior: force relay (TURN-only) and see if the problem vanishes — if it does, the direct path was the issue (symmetric NAT, firewall). Swap in a public STUN/TURN via the Trickle ICE tool to prove the problem is your infrastructure vs. your negotiation code. Each substitution eliminates a whole class of cause.

**Bisect by isolating your app.** The Trickle ICE sample tool runs candidate gathering with *zero* of your application code. If gathering works there but not in your app, the bug is in how your app configures or wires the connection — not in the network, not in the servers.

---

## The hard bugs

These are the classics — the ones that eat days because they don't reproduce on demand, don't reproduce for you, or don't reproduce until scale.

**The glare / renegotiation race.** Both peers call `createOffer` at nearly the same moment (adding a track on each side simultaneously), collide, and end up with inconsistent signaling state — one or both connections wedge. It's a true race: timing-dependent, intermittent, worse across browsers because Chrome and Firefox fire `onnegotiationneeded` at different moments. *How a staff engineer corners it:* stop trying to catch it in the act and instead prove whether you implemented the **perfect negotiation** pattern correctly — one peer designated *polite* (rolls back its local description on collision), one *impolite*. Reproduce deliberately by forcing simultaneous track additions on both sides, then read the signaling-state log in `webrtc-internals` to confirm the polite peer actually rolled back. You corner a race by making it deterministic, not by hoping to observe it.

**The symmetric-NAT / TURN-fallback bug that only hits some users.** Works for everyone on the team, fails for a subset in corporate or certain mobile networks. The cause is symmetric NAT breaking server-reflexive candidates, with either no TURN configured or TURN unreachable on the transport that network allows. It's invisible to you because your network doesn't trigger it. *How a staff engineer corners it:* reason from candidate types, not from live reproduction you can't get. Get a dump from an affected user (that pre-built diagnostics affordance earns its keep here) and read whether their successful sessions all rely on `relay` pairs and their failures show only host/srflx that never connect. Then confirm your TURN answers over the firewall-friendly TLS-over-TCP transport, because that's the exact path those users need and the one a casual UDP test never exercises.

**One-way audio/video.** Media flows perfectly in one direction and not the other. It looks baffling because half the call is fine, which seems to exonerate the transport. The cause is usually asymmetric NAT pinholing or one side that negotiated a receive-only direction it didn't intend. *How a staff engineer corners it:* packet-capture and confirm which direction RTP actually flows on the wire — that instantly separates "the far side never sent" from "the far side sent and it was dropped." Then check the transceiver directions in the SDP, because a `sendonly`/`recvonly` mismatch produces exactly this and is an application bug, not a network one.

**The DTLS-completes-in-dev-fails-in-prod fingerprint bug.** ICE succeeds, DTLS stalls, only in production. The usual root cause is SDP getting mangled somewhere in the signaling path — a proxy, a serializer, a message size limit truncating the offer — so the DTLS fingerprint in the SDP no longer matches the certificate presented in the handshake. *How a staff engineer corners it:* capture the SDP as sent *and* as received (not as generated) and diff them byte-for-byte. The bug lives in the delta introduced by your signaling transport, which is precisely why it's prod-only — dev's signaling path is shorter and doesn't mangle anything. Trace the fingerprint from the received SDP to the handshake in the browser tools to confirm the mismatch.

**The connection leak that only shows under load.** Each call leaves an `RTCPeerConnection`, data channel, or media track un-closed; a single call is fine, but a server or a long-lived tab accumulates them until resources exhaust. It passes every manual test because manual tests don't run a thousand calls. *How a staff engineer corners it:* don't chase the symptom (the eventual crash) — audit teardown directly. Confirm every path that ends a call explicitly stops tracks, closes data channels, and calls `peerConnection.close()`, and prove it by watching the live-connection count in `webrtc-internals` return to zero after hangup. A count that ratchets upward across calls is the leak, made visible without waiting for the crash.

---

## False trails

These symptoms reliably point people at the wrong cause. Knowing them saves the afternoon they'd otherwise cost.

- **"WebRTC is broken" when the real problem is signaling.** A call that never connects *feels* like a media-stack failure, so people dive into ICE and codecs. Nine times out of ten in early development the offer or answer simply never arrived. Always clear signaling first; the connection stuck in `have-local-offer` is the tell that you're chasing the wrong layer.

- **Blaming the codec for what is a bandwidth problem.** Blurry or frozen video makes people suspect codec negotiation or a "bad codec." Usually the codec is fine and GCC correctly dropped the bitrate (or the SFU correctly forwarded a low simulcast layer) because the network was constrained. The stats — falling available bandwidth, rising loss — tell the true story. Chasing the codec means tuning the wrong knob.

- **`iceConnectionState: disconnected` read as a fatal error.** `disconnected` is often *transient* — a brief connectivity blip ICE may recover from on its own — not the terminal `failed`. Engineers tear down and rebuild connections on `disconnected` and cause the very drops they were trying to prevent. Distinguish the recoverable state from the terminal one before acting.

- **Blaming TURN for a problem that lives elsewhere.** Because TURN is the mysterious, expensive part, it gets blamed for connection failures that are actually a mangled SDP or a firewall rule. Prove TURN with the Trickle ICE tool *in isolation* before you accuse it; usually it's fine and the fault is upstream in your own config.

- **The green/garbled video that isn't a network problem.** Corrupted frames look like packet loss, but if the stats show low loss the real cause is often a lost keyframe the decoder never recovered from (a PLI/FIR that didn't get honored) or a hardware-decode bug on a specific device. Loss stats being clean is the signal to stop blaming the network.

- **"It's slow" blamed on WebRTC when it's geography.** Added latency in a multi-party call is frequently just an SFU in the wrong region, not anything in the media stack. The fix is topology (cascading/regional SFUs), not encoder tuning.

---

## When to stop debugging

Real-time media is a live, user-facing system: while you root-cause, real people are on broken calls. The staff judgment is knowing when to **stop investigating and stabilize**, and how to do that without destroying the evidence you'll need to actually fix it later.

**Mitigate-first triggers.** Stop root-causing and stabilize immediately when: connection *failure rate* (not quality) spikes across the fleet, because that's users who can't call at all; when a TURN or SFU node is down and a whole region's relayed calls are failing; or when a recent deploy correlates with the regression. In all three, the fastest mitigation is usually not a code fix — it's **rollback** (if a deploy caused it) or **failover** (route to a healthy TURN/SFU region, take the bad node out of rotation). A downed relay is a downed call for every relayed user; you do not debug that live, you fail over and *then* debug.

**Keep root-causing when** the problem is quality degradation for a subset rather than outright failure, it's stable rather than spreading, and no recent change correlates — that's a real bug worth cornering properly, and mitigation would just paper over it.

**Preserve evidence while you stabilize.** This is the part people skip and regret. Before you roll back or fail over, capture what the incident state can tell you, because it evaporates the moment you fix it: pull `webrtc-internals` dumps from any reproducing session you have, snapshot the `getStats()` telemetry window around the spike from your time-series store (this is why you built that pipeline — it survives the rollback), grab the SFU/TURN logs for the affected window before rotation recycles them, and note the exact deploy or infra change and its timestamp. Then mitigate. The discipline is: **stabilize the users, but not before you've frozen a copy of the crime scene.** An incident you mitigated without preserving evidence is an incident you'll have again, because you traded the root cause for a few minutes of speed. Route the whole judgment through your [incident-response](../incident-response/_index.md) process so the mitigate/preserve/root-cause steps are a habit, not an improvisation under pressure.

---

## See also

- [Tools](./tools.md) — the instrument panel this playbook drives
- [Concepts ladder](./concepts.md) — the ten rungs whose layers you bisect
- [ICE, STUN, TURN, and NAT](./lessons/L04-ice-stun-turn-nat.md) — the connectivity layer where most hard bugs live
- [PeerConnection lifecycle, tracks, and data](./lessons/L05-peerconnection-lifecycle-tracks-data.md) — the source of leak and renegotiation bugs
- [WebSockets](../websockets/_index.md) — your signaling transport; suspect it first when calls never start
- [Incident response](../incident-response/_index.md) — the mitigate-first / preserve-evidence discipline in full
