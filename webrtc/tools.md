---
title: "WebRTC — Peer-to-Peer Media and Data: TOOLS"
tags: [webrtc, real-time, networking, browser, tooling, study-guide]
---

# WebRTC: Tools

> The staff engineer's instrument panel — what you reach for when a call won't connect, when it connects but looks terrible, and when it works in the lab but fails for one user in a corporate office you'll never see.

WebRTC debugging is unusual because the interesting failures happen on the wire, between two machines you often don't both control, inside an encrypted media path you can't just tail. The tools below exist to make that invisible path visible. None of them is optional at staff level: the difference between someone who *has used* WebRTC and someone who *operates* it is almost entirely whether they instinctively open the right instrument in the first thirty seconds. This page is about building that instinct.

A note on how to read this: the [concepts ladder](./concepts.md) taught you *what* the pieces are — ICE candidates, transceivers, GCC, simulcast layers. This page is about *how you see them* once they're live and misbehaving. Keep the [dictionary](./dictionary.md) open in another tab; the tools speak in the vocabulary those rungs established.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `chrome://webrtc-internals` | "What did the connection actually *do* — which candidate pair won, which state machine stalled, is bitrate adapting?" | First move for any Chromium-based failure. Open it *before* you start the call you want to debug. |
| Firefox `about:webrtc` | Same as above, for Firefox: ICE candidate table, connection log, per-stream stats | When the failing peer is Firefox, or you need to confirm a cross-browser interop bug isn't Chrome-specific |
| `getStats()` (the stats API) | "In production, right now, for *this* session: what is packet loss, jitter, bitrate, keyframe count per stream?" | Your only observability surface once the tab is closed and DevTools isn't attached. Build a pipeline around it. |
| The official Trickle ICE sample tool | "Is my STUN/TURN server actually reachable and returning the candidate types I expect?" | Isolating a TURN/STUN config problem *away* from your app code |
| Packet capture (Wireshark / tcpdump) | "What's on the wire — is the DTLS handshake completing, are STUN checks getting responses, is RTP flowing at all?" | When the browser tools say "failed" but not *why*, and you suspect the network is dropping or rewriting packets |
| A traffic shaper (Network Link Conditioner / `tc netem` / DevTools throttling) | "How does this call behave when the network is bad?" | Reproducing the loss/latency conditions that only happen for real users, on demand, in the lab |
| SFU server logs + its own stats | "Is the media server forwarding what I think, selecting the right simulcast layer, and did *it* see the client's packets?" | Any multi-party (SFU) topology — the browser only sees its own leg |

---

## Core tools, deeply

### `chrome://webrtc-internals`

**What it is.** A built-in Chrome page that instruments every `RTCPeerConnection` in the browser. For each live connection it renders the full event log (every signaling-state and ICE-state transition, every candidate gathered, the SDP offered and answered) plus live time-series graphs built from `getStats()` — bitrate, packet loss, RTT, jitter, framerate, resolution, per SSRC.

**How a staff engineer actually uses it.** The tutorial move is to open it after a failure and squint at graphs. The staff move is the opposite: you open `webrtc-internals` in a separate tab *first*, then start the call in your app tab, because the page only captures connections created after it's open. Then you read it top-down as a story, not a dashboard. You go straight to the ICE candidate section and ask one question: *which candidate pair got selected, and what type is it?* A `relay` candidate on both ends means TURN carried the call — that's a cost and latency signal even when the call "worked." You read the state-transition log as a timeline: a connection that reaches `have-local-offer` and never advances is a signaling delivery problem (your answer never came back), while one that reaches `connected` on ICE but shows no inbound RTP is a media-level problem (DTLS or a firewall eating the media ports). The graphs are for *after* you've localized the layer, not before.

**One power move.** Use the page's dump/download capability to save the entire session — event log plus the raw stats timeline — to a file the moment a bad call happens, then attach it to the bug. A WebRTC dump is the single most useful artifact you can hand another engineer, because it reconstructs the connection's whole life without them needing to reproduce it. Wire a "download diagnostics" affordance into your own app's support flow that captures the same stats, so field failures arrive with evidence attached.

**Its blind spot.** It only sees *this browser's* view of the connection. In an SFU topology it shows your leg to the server and nothing about what the server did with your media or forwarded to anyone else. It also cannot see inside encrypted media — it tells you packets arrived, not whether the frames decoded to something watchable. And it's ephemeral: close the tab and the history is gone unless you dumped it.

### Firefox `about:webrtc`

**What it is.** Firefox's equivalent instrument: a page listing each peer connection with its ICE candidate pairs, the connection log, SDP, and per-stream statistics, plus (separately) audio-processing logging.

**How a staff engineer actually uses it.** You reach for it for one of two reasons. First, the failing peer *is* Firefox and you need its side of the story. Second — the higher-value case — you have a bug that reproduces in Chrome and you want to know whether it's a genuine protocol/interop problem or a Chrome quirk. Reproducing across both engines is how you decide whether to file against your own code, against a browser, or against the spec's ambiguity. Firefox and Chrome make different-but-legal SDP and ICE choices; a bug that vanishes in Firefox is often a Chrome-version regression, and one that reproduces in both is yours.

**One power move.** When you suspect glare or a perfect-negotiation bug, run the *same* signaling flow with a Firefox peer on one side and Chrome on the other. Cross-engine pairs surface renegotiation races that same-engine pairs paper over, because the two implementations differ in exactly when they fire negotiation and how fast they apply descriptions.

**Its blind spot.** Same fundamental limit as `webrtc-internals` — one browser's local view, nothing about a media server, nothing about whether frames were watchable. The two tools also don't present identical fields, so don't expect a one-to-one mapping when you're comparing across engines.

### `getStats()` — the stats API

**What it is.** The programmatic observability surface: `RTCPeerConnection.getStats()` returns a report of typed stat objects — inbound and outbound RTP streams, the selected candidate pair, transport, codec, and remote-inbound reports carrying the far end's view of your stream (loss and RTT derived from RTCP). It is the same data `webrtc-internals` graphs, but you can collect it from real sessions in the field.

**How a staff engineer actually uses it.** The browser tools are for a call happening *in front of you*. `getStats()` is for the ten thousand calls you'll never watch. You sample it on an interval per session (a few seconds is typical), diff successive snapshots to turn cumulative counters into rates, and ship the result to a time-series store. The staff instinct is to treat call quality as a *fleet* property, not a per-call anecdote: you don't ask "was this call bad," you ask "what fraction of sessions this week had inbound packet loss above threshold, and does it correlate with a region, a browser version, or a TURN server?" The individual stat that earns its keep first is the far end's reported loss on your outbound stream — it tells you the receiver's experience of *your* upload, which is the thing your own local stats can't see.

**One power move.** Capture a baseline stats snapshot at connection time and a final one at teardown, and log the delta as a compact per-session quality record even if you can't afford continuous sampling. Two snapshots per call is cheap, survives the tab closing, and is enough to compute average bitrate, total loss, and freeze count — the three numbers that separate "worked" from "worked well."

**Its blind spot.** The stats are per-stream counters, not a labeled diagnosis — they'll tell you loss was 8% but not that it was caused by a symmetric-NAT relay hop saturating. And because the shape of the report evolved across browser versions and is standardized-but-not-uniform, you must code defensively: never assume a given stat field exists on every browser and version, or your telemetry pipeline becomes the thing that breaks.

### The official Trickle ICE sample tool

**What it is.** A standalone browser page (published as an official WebRTC sample) where you paste an `iceServers` configuration — STUN and/or TURN URLs plus credentials — and it runs candidate gathering in isolation, listing every candidate it gets and its type.

**How a staff engineer actually uses it.** When a call fails to connect, the fastest way to cut the problem in half is to answer "is my TURN/STUN infrastructure even working?" *without* your application in the loop. You paste your server config into the Trickle ICE tool. If you get `srflx` (server-reflexive) candidates, STUN is reachable and reflecting your public address. If you get `relay` candidates, TURN is authenticating and allocating. If you get *only* host candidates, your STUN/TURN config is wrong or the servers are unreachable — and now you know the bug is in configuration, not in your negotiation code. This one test routinely saves an hour of staring at SDP.

**One power move.** Test your TURN config specifically for the case that matters: force relay and confirm you get a `relay` candidate over the TURN transport your users will actually hit (including the TLS-over-TCP path that punches through restrictive corporate firewalls). A TURN server that works over UDP but not its firewall-friendly transport will pass a casual test and fail exactly the users who needed relay most.

**Its blind spot.** It validates *gathering*, not *connectivity*. It confirms your server hands out candidates; it can't confirm that two specific peers on two specific networks will find a working pair between them. Symmetric NAT on the far side can still defeat a config that gathers perfectly here.

### Packet capture — Wireshark / tcpdump

**What it is.** General-purpose wire inspection. Wireshark understands STUN, DTLS, and RTP/RTCP, so it can show you the connectivity checks, the security handshake, and the media flow as discrete events rather than opaque UDP.

**How a staff engineer actually uses it.** This is the tool you drop to when the browser says `failed` and you don't believe it, or when nothing in the browser explains a one-way-audio bug. You capture on the machine or the server and look for a specific, ordered story: STUN binding requests going out and responses coming back (connectivity), then the DTLS handshake completing (security/keys), then RTP flowing (media). Whichever step is the *last* one you see is the layer that broke. Outbound STUN with no response is a firewall dropping your checks. A stalled DTLS handshake after ICE succeeded is a middlebox eating the handshake or an MTU/fragmentation problem. RTP in one direction only is a one-way NAT pinhole or a receiver that never sent its media ports. You cannot read the *contents* of the media — it's encrypted — but you don't need to; the *presence and timing* of packets localizes the fault precisely.

**One power move.** Capture on both ends simultaneously when you can, and line up the STUN transaction IDs. Seeing a binding request leave one host and never arrive at the other — versus arriving and getting no response — is the difference between "the network dropped it" and "the far host refused it," and that distinction points at completely different fixes.

**Its blind spot.** Encryption is a hard wall: DTLS-SRTP means you see that media flows and how much, never what it contains, so it's useless for "why does the video look green." Capture is also volume-heavy and after-the-fact — it tells you what happened on the wire, nothing about decoder state or application logic above it.

### A traffic shaper — Network Link Conditioner / `tc netem` / DevTools throttling

**What it is.** A way to deliberately degrade the network: inject packet loss, add latency and jitter, cap bandwidth. macOS ships Network Link Conditioner; Linux has `netem` via the `tc` subsystem; Chrome DevTools can throttle a profile.

**How a staff engineer actually uses it.** Your worst bugs live on networks you can't visit — the subway, the hotel wifi, the mobile handoff between towers. A traffic shaper brings those conditions into the lab on demand. The staff move is to make degradation a *repeatable test*, not a one-off experiment: define a small set of named network profiles (mild loss, heavy loss, high latency, constrained bandwidth) and run every real-time feature through all of them before shipping. This is how you catch that your reconnection logic thrashes at 5% loss, or that your simulcast layer-switching freezes instead of stepping down, *before* a user does.

**One power move.** Shape the network *mid-call*, not just at start, and watch GCC react in `webrtc-internals` in real time — cap the bandwidth partway through and confirm the encoder target bitrate drops and (in an SFU) the forwarded simulcast layer steps down rather than the video freezing. A resilient call *degrades*; a fragile one *stalls*. That live cause-and-effect is the clearest way to prove your adaptation actually works.

**Its blind spot.** Synthetic impairment is uniform and stationary; real networks are bursty, correlated, and change with mobility in ways a shaper approximates but doesn't reproduce. Passing every lab profile is necessary, not sufficient — it raises your floor, it doesn't guarantee the field.

### SFU server logs and its own stats

**What it is.** In any [SFU topology](./lessons/L07-mesh-sfu-mcu-topology.md), the media server sits in the middle and has its own view — which participants it received media from, which layers it's forwarding to whom, its own bandwidth estimates per subscriber, and its connection state to each client.

**How a staff engineer actually uses it.** The browser tools only ever show one leg: client-to-server. The moment you're multi-party, half of every bug lives on the server side of that leg, and the client literally cannot see it. So you correlate: a subscriber reporting a frozen stream is meaningless until you check whether the SFU was *receiving* that publisher's media at all, and whether it *chose* to forward the layer the subscriber could afford. The staff habit is to always ask "which side of the SFU is this?" and go read the server's view before theorizing about the client's.

**One power move.** Log the SFU's per-subscriber layer-selection decisions against its per-subscriber bandwidth estimate. When someone complains their video was blurry, that log tells you instantly whether the SFU *chose* to send them a low layer (correct, they were bandwidth-constrained) or *failed* to send a higher one it should have — two very different bugs that look identical from the client.

**Its blind spot.** The SFU sees its own two legs to each client but not the client's local capture, render, or decode — a publisher sending a black frame because their camera failed looks, to the SFU, like perfectly healthy media. And with insertable-streams end-to-end encryption in play, the SFU forwards ciphertext it can't inspect at all.

---

## Choosing under pressure

**"The call won't connect at all."** Open `webrtc-internals` (or `about:webrtc`) first and read the ICE state and the selected candidate pair. No pair selected → connectivity problem: jump to the Trickle ICE tool to prove your STUN/TURN works, then packet-capture the STUN checks if it does. Pair selected but no media → drop to packet capture and find whether DTLS completed. This ordering — browser tool to localize the *layer*, then the specialized tool for that layer — is the whole game.

**"It connects but the media is bad (freezes, blur, lag)."** Go straight to stats — `getStats()` live in `webrtc-internals`. Read packet loss, jitter, and bitrate first; they tell you whether the network is the cause. If it's multi-party, immediately cross-check the SFU's layer-selection log, because "blurry" is usually a *correct* layer choice under constraint, not a bug. Reach for packet capture only if the stats say the network looks fine but the picture doesn't — that points at decoder or codec-negotiation issues, not transport.

**"It works for me, fails for one class of users."** This is almost always NAT/firewall, and the tool is the Trickle ICE test *from a machine on that network* if you can get one — or reasoning from candidate types in a dump the user sends you. If their working sessions all show `relay` pairs, they're a population that needs TURN and your TURN capacity or reachability is the story.

**"It works in the lab, we're not sure it survives real networks."** This is the traffic shaper's job, proactively, before the incident. Named profiles, every feature, watch GCC adapt in `webrtc-internals`.

---

## Setup that pays rent

The staff move is that **the incident is not the time to add logging.** Real-time media fails intermittently, for specific users, on networks you can't reach — which is precisely the failure profile that's unreproducible after the fact. If you haven't instrumented ahead of time, a field failure is just a shrug. Configure these *before* you need them:

- **A `getStats()` pipeline from day one.** Sample per session, ship to a time-series store, and keep enough per-session detail to answer "was *this* user's call bad and why" weeks later. This is the single highest-leverage investment; everything else is reactive by comparison. Alert on fleet-level ICE-failure rate and high-loss session fraction, not individual calls.

- **A user-triggerable diagnostics dump.** Bake a "download call diagnostics" affordance into your support flow that captures the same stats `webrtc-internals` would. Field failures that arrive *with a dump attached* are debuggable; ones that arrive as "the video froze" are not.

- **TURN reachability monitoring, including the firewall-friendly transport.** Synthetically run the Trickle ICE check against your TURN servers on a schedule and alert when relay candidates stop appearing — a silently-dead TURN server is a silently-dead call for every relayed user, and those users are exactly the ones who can't fall back to a direct path.

- **Named network-impairment profiles wired into CI or a pre-release checklist.** So "does it survive 5% loss" is a test that runs, not a question someone remembers to ask.

- **Correlated logging across the SFU boundary.** Give each session an ID that appears in both client telemetry and SFU logs, so you can stitch the two legs into one story instead of debugging half a call.

Do this work while the system is healthy and calm. The engineer who instrumented in the quiet is the one who, during the incident, opens a dashboard and *sees* the answer while everyone else is still trying to reproduce.

---

## See also

- [Debugging at Staff Level](./debug.md) — the playbook that puts these instruments to work
- [Concepts ladder](./concepts.md) — the ten rungs these tools observe
- [Dictionary](./dictionary.md) — every term the instruments report in
- [WebSockets](../websockets/_index.md) — your signaling channel; when the call never starts, suspect this first
- [TCP, TLS, QUIC](../tcp-tls-quic/_index.md) — the transport and handshake concepts under DTLS-SRTP
- [Incident response](../incident-response/_index.md) — the wrapper around the "when to stop debugging" judgment
