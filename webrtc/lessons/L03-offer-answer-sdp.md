# Offer / Answer and the SDP Handshake
> **The negotiation dance**: Two peers swap capability manifests until they agree on a shared session — and you drive every step of it.

**Tier:** Novice  ·  **Lesson handle:** Wire two `RTCPeerConnection` objects through your rung-2 signaling server to complete a full offer/answer exchange, log both SDP blobs, and annotate where the codecs and the connection state transitions appear.

---

## Intuition

Imagine you and a friend are about to have a phone call, but neither of you knows what the other's phone can do. Before the first word is spoken, you both need to agree: which audio codec will we use? Which video format? What IP address and port should packets go to? You could shout all of that information into the void and hope the other person catches it — or you could pass notes.

The SDP offer/answer exchange is the note-passing system. One peer writes a note that says: "Here is everything I'm capable of — every codec I support, every format I can send or receive, every transport parameter my stack understands. Tell me what you can work with." The other peer reads that note and writes back: "Here is the subset of your capabilities I can match, plus my own transport details." Both peers now hold matching session descriptions. The call can start.

The thing that startles people is the note itself. An SDP blob looks like this:

```
v=0
o=- 4611733791959237192 2 IN IP4 127.0.0.1
s=-
t=0 0
a=group:BUNDLE 0 1
a=msid-semantic: WMS
m=audio 9 UDP/TLS/RTP/SAVPF 111 103 104 9 0 8 106 105 13 110 112 113 126
c=IN IP4 0.0.0.0
a=rtcp:9 IN IP4 0.0.0.0
a=ice-ufrag:abc123
a=ice-pwd:alongrandomstringgoeshere
a=fingerprint:sha-256 AA:BB:CC:...
a=setup:actpass
a=mid:0
a=extmap:1 urn:ietf:params:rtp-hdrext:ssrc-audio-level
a=sendrecv
a=rtpmap:111 opus/48000/2
a=rtcp-fb:111 transport-cc
a=fmtp:111 minptime=10;useinbandfec=1
a=rtpmap:103 ISAC/16000
...
```

That wall of text is not a protocol you hand-write. It is a structured document — RFC 4566 Session Description Protocol — that your browser's WebRTC stack generates on your behalf. Your job is to pass it intact from one peer to the other. You almost never need to understand every line. But you do need to know how to trigger its creation, where to put it when you receive it, and what the state machine expects at each step.

---

## What's Actually Happening

### The four API calls that run the world

The entire offer/answer dance reduces to four method calls on `RTCPeerConnection`:

| Step | Caller | Method | What it does |
|------|--------|--------|--------------|
| 1 | Offerer | `createOffer()` | Asks the browser's WebRTC stack to introspect attached tracks, supported codecs, ICE config, and serialize all of it into an SDP offer string |
| 2 | Offerer | `setLocalDescription(offer)` | Stores the offer locally and kicks off ICE candidate gathering |
| 3 | Answerer | `setRemoteDescription(offer)` | Installs the remote peer's offer; now the answerer knows what the offerer wants |
| 4 | Answerer | `createAnswer()` | Produces an SDP answer — a strict subset of the offer's capabilities, intersected with the answerer's own capabilities |
| 5 | Answerer | `setLocalDescription(answer)` | Stores the answer locally |
| 6 | Offerer | `setRemoteDescription(answer)` | Installs the answer; both peers now share a negotiated session description |

After step 6, both `RTCPeerConnection` objects are in the `stable` signaling state and have consistent views of the session. ICE connectivity checks proceed (covered in L04), and once a viable path is found, media flows.

### The signaling state machine

`RTCPeerConnection.signalingState` is a read-only string that tells you where in the negotiation you are. The main states you'll encounter:

- **`stable`** — No negotiation is in progress. This is the starting state and the final state of a healthy, connected session. It also means "renegotiation complete" after you add a track to an existing call.
- **`have-local-offer`** — The offerer has called `setLocalDescription()` with an offer. The browser is waiting to hear back from the remote peer.
- **`have-remote-offer`** — The answerer has called `setRemoteDescription()` with the incoming offer. It now needs to call `createAnswer()` and `setLocalDescription()` to advance.
- **`have-local-pranswer`** / **`have-remote-pranswer`** — Provisional answers; rare in practice, primarily used in complex server-mediated flows.
- **`closed`** — The connection is shut down; no further signaling is possible.

Transitions only go in the legal directions. If your code tries to call `setLocalDescription()` with an offer while you're already in `have-local-offer`, you get an error. This is the state machine keeping you honest.

### What SDP actually encodes

SDP is a plain-text key-value format. Each line is `<type>=<value>`. A WebRTC SDP blob has three structural layers:

1. **Session-level lines** (`v=`, `o=`, `s=`, `t=`) — Versioning, originator identity, and session timing. In WebRTC, timing is always `t=0 0` (unbounded).

2. **Media sections** (`m=`) — One section per media type (audio, video, data channel). Each `m=` line names the media type, a placeholder port (usually `9`), the transport protocol (`UDP/TLS/RTP/SAVPF`), and a list of payload type numbers.

3. **Attribute lines** (`a=`) inside each media section — The substance. The critical ones:
   - `a=rtpmap:<PT> <codec>/<clock-rate>[/<channels>]` — maps a payload type number to a human-readable codec name. E.g., `a=rtpmap:111 opus/48000/2` means payload type 111 is Opus at 48 kHz, stereo.
   - `a=fmtp:<PT> <params>` — codec-specific parameters. `useinbandfec=1` tells Opus to embed forward error correction.
   - `a=ice-ufrag` / `a=ice-pwd` — ICE credentials this peer will use. Every renegotiation generates fresh credentials.
   - `a=fingerprint:sha-256 ...` — The DTLS certificate fingerprint used to authenticate the DTLS handshake (L06 covers why this matters for security).
   - `a=sendrecv` / `a=sendonly` / `a=recvonly` / `a=inactive` — The directionality of this media stream.
   - `a=mid:<id>` — A media section identifier used for BUNDLE (multiplexing multiple streams over one transport).

The answer's `m=` sections must appear in the same order and with the same `mid` values as the offer. The answer can narrow the codec list — it must only include codecs from the offer — but it cannot invent new ones. This is the "intersection" property that makes negotiation work.

### Why you treat SDP as opaque

Because the browser generated it based on capabilities you cannot fully enumerate, and because tiny edits can produce technically-legal-but-broken sessions. "SDP munging" — manually editing the SDP string — is a real technique used by media servers and advanced applications (forcing a specific codec, tweaking bitrate hints), but it is fragile, browser-specific, and often breaks across versions. The general guidance is: pass it as-is. The lesson artifact will show you exactly what to log, but not what to edit.

### The `negotiationneeded` event

When you add a track to a `PeerConnection` (via `addTrack()`) after the connection is already established — or when a data channel is created — the browser fires `negotiationneeded`. This is your signal to kick off a fresh offer/answer cycle. The pattern is:

```js
pc.onnegotiationneeded = async () => {
  const offer = await pc.createOffer();
  await pc.setLocalDescription(offer);
  signalingChannel.send({ type: 'offer', sdp: pc.localDescription });
};
```

`negotiationneeded` is not fired during the initial setup (you call `createOffer()` manually the first time). It fires for renegotiations triggered by track/stream changes.

### The glare problem and perfect negotiation

"Glare" happens when both peers decide to renegotiate at the same moment. Peer A sends an offer. Peer B, independently, also sends an offer. Both peers are now in `have-local-offer`. If Peer A receives Peer B's offer while in `have-local-offer`, applying it would require going back to `stable` first — a rollback. Without a rule for who yields, both peers can deadlock or break.

**Perfect negotiation** is the pattern the WebRTC spec and MDN endorse for resolving this. It assigns each peer a role:

- **Polite peer** — will roll back its own offer if a collision arrives. It yields.
- **Impolite peer** — will ignore an incoming offer if it has already sent its own. It persists.

The roles must be asymmetric: if both peers yield or both peers persist, you're back to deadlock. A common assignment strategy: whoever initiated the signaling connection is the impolite peer; the recipient is the polite peer. Or exchange a random number at connect time and assign politeness based on who drew higher.

The key API that makes polite-peer rollback possible is `setLocalDescription()` called without arguments (the "implicit description" form introduced in modern browsers). When called with no argument in `have-local-offer` after receiving a remote offer, the browser automatically generates a rollback. The full perfect-negotiation implementation is shown in the workflow section below.

```mermaid
sequenceDiagram
    participant Alice as Alice (impolite)
    participant Bob as Bob (polite)

    Alice->>Alice: addTrack fires negotiationneeded
    Bob->>Bob: addTrack fires negotiationneeded
    Alice->>Bob: offer, sent via signaling
    Bob->>Alice: offer, sent via signaling
    Note over Bob: Bob detects an offer collision.<br/>He is polite, so he yields.
    Bob->>Bob: setLocalDescription() with no args, rolls back
    Bob->>Bob: setRemoteDescription(Alice's offer)
    Bob->>Alice: answer, sent via signaling
    Note over Alice: Alice detects the collision too,<br/>but she is impolite, so she keeps her offer<br/>and ignores Bob's earlier offer
    Alice->>Alice: setRemoteDescription(Bob's answer)
    Note over Alice,Bob: Both sides reach signalingState "stable"
```

*Perfect negotiation resolves simultaneous offers: the polite peer rolls back, the impolite peer persists.*

---

## The Workflow (copy this)

This workflow assumes you have a working signaling channel from L02 — a `signalingChannel` object with `.send(message)` and an `.onmessage` callback. Both peers run the same code; only the `polite` flag differs.

### Step 1 — Set up both PeerConnections

```js
// Run this on both tabs/windows/peers.
// Set polite = true on one peer, false on the other.
const polite = /* true or false, assigned via your signaling channel */;

const pc = new RTCPeerConnection({
  iceServers: [{ urls: 'stun:stun.l.google.com:19302' }]
});

// Attach a local audio/video track so SDP has something to negotiate.
// (From L01 — getUserMedia gives you a MediaStream)
const stream = await navigator.mediaDevices.getUserMedia({ audio: true, video: true });
for (const track of stream.getTracks()) {
  pc.addTrack(track, stream);
}
```

### Step 2 — Handle negotiationneeded (perfect negotiation pattern)

```js
let makingOffer = false;

pc.onnegotiationneeded = async () => {
  try {
    makingOffer = true;
    // setLocalDescription() with no argument: browser picks offer or answer automatically.
    await pc.setLocalDescription();
    signalingChannel.send({ description: pc.localDescription });
  } catch (err) {
    console.error('negotiationneeded error:', err);
  } finally {
    makingOffer = false;
  }
};
```

### Step 3 — Handle incoming signaling messages

```js
let ignoreOffer = false;

signalingChannel.onmessage = async ({ data }) => {
  const { description, candidate } = data;

  if (description) {
    // Is this a collision? We have a local offer and receive a remote offer.
    const offerCollision =
      description.type === 'offer' &&
      (makingOffer || pc.signalingState !== 'stable');

    ignoreOffer = !polite && offerCollision;
    if (ignoreOffer) {
      // Impolite peer: drop the incoming offer, keep our own.
      return;
    }

    // Polite peer (or no collision): accept whatever came in.
    // setLocalDescription() with no argument handles rollback automatically
    // if we were in have-local-offer.
    await pc.setRemoteDescription(description);

    if (description.type === 'offer') {
      await pc.setLocalDescription(); // auto-generates an answer
      signalingChannel.send({ description: pc.localDescription });
    }
  } else if (candidate) {
    // ICE candidates are covered in L04, but you need to wire this now.
    try {
      await pc.addIceCandidate(candidate);
    } catch (err) {
      if (!ignoreOffer) throw err; // suppress errors from ignored offers
    }
  }
};
```

### Step 4 — Forward ICE candidates

```js
pc.onicecandidate = ({ candidate }) => {
  if (candidate) {
    signalingChannel.send({ candidate });
  }
};
```

### Step 5 — Observe state transitions

```js
pc.onsignalingstatechange = () => {
  console.log('[signalingState]', pc.signalingState);
};

pc.onconnectionstatechange = () => {
  console.log('[connectionState]', pc.connectionState);
};

pc.oniceconnectionstatechange = () => {
  console.log('[iceConnectionState]', pc.iceConnectionState);
};
```

### Step 6 — Receive remote tracks

```js
pc.ontrack = ({ track, streams }) => {
  const remoteVideo = document.querySelector('#remote-video');
  if (remoteVideo.srcObject !== streams[0]) {
    remoteVideo.srcObject = streams[0];
  }
};
```

### What you should see in the console

On the offering side:
```
[signalingState] have-local-offer
[signalingState] stable
[connectionState] connecting
[iceConnectionState] checking
[iceConnectionState] connected
[connectionState] connected
```

On the answering side:
```
[signalingState] have-remote-offer
[signalingState] stable
[connectionState] connecting
[iceConnectionState] checking
[iceConnectionState] connected
[connectionState] connected
```

Both peers reach `stable` → `connected`. That is a successful handshake.

---

## Produce the Artifact

Your deliverable for this rung is a logged + annotated SDP pair. Here is the procedure:

### 1. Log both SDP blobs

Add this immediately after each `setLocalDescription()` call:

```js
pc.onnegotiationneeded = async () => {
  try {
    makingOffer = true;
    await pc.setLocalDescription();
    const sdp = pc.localDescription.sdp;
    console.group(`[SDP ${pc.localDescription.type.toUpperCase()}]`);
    console.log(sdp);
    console.groupEnd();
    signalingChannel.send({ description: pc.localDescription });
  } finally {
    makingOffer = false;
  }
};
```

And on the answerer's side, log after the auto-answer:

```js
if (description.type === 'offer') {
  await pc.setLocalDescription();
  const sdp = pc.localDescription.sdp;
  console.group('[SDP ANSWER]');
  console.log(sdp);
  console.groupEnd();
  signalingChannel.send({ description: pc.localDescription });
}
```

### 2. Annotate the SDP in your notes

Copy each SDP blob into a text file. Find and label the following (use comments like `# <-- NOTE:`):

```
# OFFER SDP

v=0
o=- 4611733791959237192 2 IN IP4 127.0.0.1    # <-- session origin, version counter
s=-
t=0 0                                          # <-- session is unbounded
a=group:BUNDLE 0 1                             # <-- audio (mid:0) and video (mid:1) share one transport

m=audio 9 UDP/TLS/RTP/SAVPF 111 63 9 0 8 ...  # <-- audio media section; 111,63,9... are payload types
a=rtpmap:111 opus/48000/2                      # <-- payload type 111 = Opus codec, 48kHz, 2 channels
a=fmtp:111 minptime=10;useinbandfec=1          # <-- Opus-specific: minimum packet time, inband FEC on
a=rtpmap:9 G722/8000                           # <-- payload type 9 = G.722 fallback
a=sendrecv                                     # <-- this peer sends and receives audio
a=ice-ufrag:xxxx                               # <-- ICE username fragment for this session
a=ice-pwd:xxxxxxxxxxxxxxxxxxxx                 # <-- ICE password (keeps candidates private)
a=fingerprint:sha-256 AA:BB:...                # <-- DTLS certificate fingerprint (security — L06)

m=video 9 UDP/TLS/RTP/SAVPF 96 97 102 ...     # <-- video media section
a=rtpmap:96 VP8/90000                          # <-- payload type 96 = VP8 at 90kHz clock
a=rtpmap:102 H264/90000                        # <-- payload type 102 = H.264
a=fmtp:102 level-asymmetry-allowed=1;...       # <-- H.264 profile/level constraints
a=sendrecv
```

### 3. Record the state transitions

Keep a table like this (fill in the actual timestamps from your console):

| Time | Peer | Event | signalingState |
|------|------|-------|----------------|
| T+0ms | A | `createOffer` + `setLocalDescription` | `stable` → `have-local-offer` |
| T+15ms | B | `setRemoteDescription(offer)` | `stable` → `have-remote-offer` |
| T+20ms | B | `setLocalDescription(answer)` | `have-remote-offer` → `stable` |
| T+35ms | A | `setRemoteDescription(answer)` | `have-local-offer` → `stable` |

When your table is complete and both SDP blobs are annotated with at least the codec lines and the fingerprint line, you have finished this rung.

---

## Pitfalls

### 1. Calling `createOffer()` before adding any tracks

**Symptom:** The SDP has no `m=` sections (or sections with `a=inactive`). Remote peer receives nothing.

**Cause:** `createOffer()` serializes whatever is currently attached. An empty `PeerConnection` produces an offer with no media.

**Fix:** Always call `addTrack()` (or `addTransceiver()`) before triggering the offer. If you need a video-only or audio-only session, only add the tracks you intend to use.

---

### 2. Calling `setLocalDescription(offer)` and then calling `setLocalDescription(offer)` again

**Symptom:** `InvalidStateError: Failed to execute 'setLocalDescription'`

**Cause:** You are in `have-local-offer` and you called `setLocalDescription` a second time with the same type.

**Fix:** Use `setLocalDescription()` without arguments (the modern form). The browser decides what to produce based on `signalingState`. It will never try to set an offer when you already have one pending.

---

### 3. `setRemoteDescription` fails with "remote offer type not compatible"

**Symptom:** Error thrown on the answerer when calling `setRemoteDescription`.

**Cause:** You passed the `RTCSessionDescription` object itself (e.g., the result of `JSON.stringify` → `JSON.parse`) but the reconstructed object is a plain JS object, not an `RTCSessionDescription` instance. Some browsers accept plain objects; some do not.

**Fix:** Pass through your signaling channel as a plain object (`{ type, sdp }`). When calling `setRemoteDescription`, the spec accepts a plain `RTCSessionDescriptionInit` dictionary:
```js
await pc.setRemoteDescription({ type: msg.type, sdp: msg.sdp });
```
This is safe and explicit.

---

### 4. ICE candidates arriving before `setRemoteDescription`

**Symptom:** `addIceCandidate` throws or candidates are silently dropped; the call never connects despite a successful SDP exchange.

**Cause:** The remote description is required before ICE candidates can be installed — the browser uses the ICE credentials from the SDP to validate candidates. If your signaling channel is fast (e.g., local WebSocket), candidates can arrive before the answer is processed.

**Fix:** Queue received candidates and flush the queue after `setRemoteDescription` completes:
```js
const pendingCandidates = [];

signalingChannel.onmessage = async ({ data }) => {
  const { description, candidate } = data;

  if (description) {
    await pc.setRemoteDescription(description);
    for (const c of pendingCandidates) {
      await pc.addIceCandidate(c);
    }
    pendingCandidates.length = 0;
    // ... answer logic
  } else if (candidate) {
    if (pc.remoteDescription) {
      await pc.addIceCandidate(candidate);
    } else {
      pendingCandidates.push(candidate);
    }
  }
};
```

---

### 5. Editing the SDP string by hand

**Symptom:** Works in Chrome, breaks in Firefox or Safari. Or: works this week, breaks after a browser update.

**Cause:** SDP is generated by the browser's codec negotiation engine. The payload type numbers, the attribute ordering, and the specific fmtp parameters are internal details that vary across browsers and versions.

**Fix:** Do not edit SDP unless you have a specific, well-understood reason (e.g., you are building a media server and need to force a codec). If you do munge, test across all target browsers on every update cycle, and treat your munge as owned complexity you must maintain.

---

### 6. Forgetting that `onnegotiationneeded` fires for every addTrack

**Symptom:** You add an audio track, then add a video track, and the call drops or enters a weird state because two renegotiations race each other.

**Cause:** Each `addTrack()` can fire `negotiationneeded`, but you cannot overlap offer/answer cycles. The second `negotiationneeded` while you are in the middle of the first cycle causes a collision.

**Fix:** The perfect negotiation pattern handles this correctly because `makingOffer` gates entry into the offerer logic. Do not roll your own sequencing; use the pattern from the workflow section.

---

### 7. Mismatched polite/impolite assignment

**Symptom:** Glare: both peers become impolite (or both become polite). Impolite+impolite leads to both dropping each other's offers forever. Polite+polite leads to both rolling back forever.

**Fix:** Assign roles via your signaling channel at connect time. A simple approach: the peer that receives a "peer joined" event is the polite peer; the one who was already in the room is impolite. Make the assignment once and never change it for the lifetime of the connection.

---

## Terms Used

- **SDP (Session Description Protocol)** — A plain-text, line-oriented format (RFC 4566) that describes a multimedia session: what media types, which codecs, in which direction, over which transport. In WebRTC, the browser generates and parses SDP for you.

- **Offer** — An SDP document created by one peer announcing its full capabilities. The first step in negotiation.

- **Answer** — An SDP document created by the other peer in response to an offer. The answer must be a valid subset of the offer's capabilities.

- **`createOffer()`** — The `RTCPeerConnection` method that asks the browser's WebRTC stack to generate an SDP offer reflecting all attached tracks and current browser capabilities.

- **`createAnswer()`** — The `RTCPeerConnection` method that generates an SDP answer after a remote offer has been installed via `setRemoteDescription`.

- **`setLocalDescription()`** — Installs an SDP document as this peer's local description and begins ICE candidate gathering. Called with no arguments in the modern form; the browser decides offer vs. answer vs. rollback based on current `signalingState`.

- **`setRemoteDescription()`** — Installs the remote peer's SDP (offer or answer) into the local `RTCPeerConnection`. After this call, the browser knows the remote peer's capabilities.

- **`signalingState`** — A read-only string on `RTCPeerConnection` that tracks where you are in the offer/answer state machine. Values: `stable`, `have-local-offer`, `have-remote-offer`, `have-local-pranswer`, `have-remote-pranswer`, `closed`.

- **`m=` line (media section)** — A line in an SDP blob that begins a media section. Each `m=` line names a media type (audio, video, application) and lists payload type numbers.

- **`a=rtpmap`** — An SDP attribute line that maps a payload type number to a codec name and clock rate (e.g., `a=rtpmap:111 opus/48000/2`).

- **`a=fmtp`** — An SDP attribute line carrying codec-specific format parameters (e.g., `useinbandfec=1` for Opus).

- **Payload type (PT)** — A small integer in the RTP stream identifying which codec a packet uses, mapped by `rtpmap`.

- **BUNDLE** — An SDP attribute (`a=group:BUNDLE`) that tells both peers to multiplex all media sections onto a single transport connection, reducing the number of ICE/DTLS handshakes needed.

- **`negotiationneeded` event** — An event fired by `RTCPeerConnection` when the state of attached tracks requires a new offer/answer cycle.

- **Glare** — A collision condition where both peers simultaneously send offers. Without a resolution strategy, both state machines get stuck.

- **Perfect negotiation** — A symmetrical pattern for handling glare, where one peer is designated "polite" (yields on collision via rollback) and the other "impolite" (ignores the incoming offer on collision). Both peers run identical code; only the `polite` boolean differs.

- **Polite peer** — In perfect negotiation, the peer that rolls back its own offer when it receives a colliding offer from the remote side.

- **Impolite peer** — In perfect negotiation, the peer that ignores an incoming offer when it has already sent one.

- **Rollback** — The act of reverting a `PeerConnection` from `have-local-offer` back to `stable`, discarding the in-flight local offer. Triggered by calling `setLocalDescription()` without arguments (or with `{ type: 'rollback' }`) in modern browsers.

- **SDP munging** — Manually editing the SDP string before passing it to `setLocalDescription` or `setRemoteDescription`. Generally fragile; reserved for advanced use cases with full test coverage across browser targets.

---

## Going Deeper

**Practice:** Open two browser tabs on the same machine. Wire them through your L02 signaling server. Run the workflow code with console logging. Copy both SDP blobs into a side-by-side diff tool — notice that the answer's codec list is a subset of the offer's, and that the `ice-ufrag` / `ice-pwd` values appear in both (they match within a session, but rotate on renegotiation).

**Read:** MDN's [Establishing a connection: the WebRTC perfect negotiation pattern](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Perfect_negotiation) is the canonical reference and extends the examples here. Mozilla's [original perfect negotiation post](https://blog.mozilla.org/webrtc/perfect-negotiation-in-webrtc/) by Jan-Ivar Bruaroey explains the reasoning behind the design.

**The next rung:** You now know how two peers agree on session parameters. But agreeing on parameters does not mean packets can actually travel between them — most peers are behind NAT, which hides their real IP addresses. L04 (ICE, STUN, TURN, and Why NAT Is the Enemy) explains why "just connect the two browsers" is physically hard, what ICE candidates are, and when your traffic has to be relayed through a TURN server instead of flowing directly.
