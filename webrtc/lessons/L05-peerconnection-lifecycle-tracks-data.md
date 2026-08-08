# PeerConnection Lifecycle, Tracks, and Data Channels
> **Own the object, not just the demo**: `RTCPeerConnection` has a full lifecycle you must drive — from construction through renegotiation to clean teardown.

**Tier:** Intermediate  ·  **Lesson handle:** A working two-peer app that streams live video, opens a data channel for chat, performs a mid-call `replaceTrack` (camera ↔ screen), and tears down cleanly with no leaked connections.

---

## Intuition

Picture a phone call from the 1970s where both people had to physically patch cables at a switchboard. The switchboard does not know what you are about to say — it only knows whether the physical connection is live, idle, or broken. If you want to swap handsets mid-call you have to signal the operator. If you want to hang up you have to physically remove both cables.

`RTCPeerConnection` is that switchboard. It manages three orthogonal state machines simultaneously: the **signaling state** (are we in the middle of an offer/answer exchange?), the **ICE connection state** (are the actual network paths alive?), and the **overall connection state** (the aggregate health rolled up into one property). These state machines run in parallel, fire different events, and must all be healthy before you have a working call.

On top of the switchboard you lay two very different kinds of wire. **Tracks** are isochronous streams — they model real-time audio and video the way a vinyl record models sound. Every sample is time-stamped and must arrive within a window; late packets are discarded, not buffered. **Data channels** are message-oriented streams — they model the post. Each message either arrives intact or the delivery service retries until it does (or until you configure it to stop trying). The two wire types share the same DTLS/ICE transport beneath them but are completely different at the application layer.

Most developers copy a demo, get the happy path working, and believe they are done. Then a user's laptop closes and reopens, or they click "share screen," or they join a second room without refreshing — and the app silently leaks connections, fires duplicate events, or plays ghost audio. Understanding the lifecycle is what separates "it works in dev" from "it works in production."

---

## What's Actually Happening

### The Three State Machines

`RTCPeerConnection` exposes three distinct status properties, each updated independently.

**`signalingState`** tracks the offer/answer exchange. The values form a linear sequence for the caller:

```
stable → have-local-offer → have-remote-answer → stable
```

and for the callee:

```
stable → have-remote-offer → have-local-pranswer (optional) → stable
```

When `signalingState` returns to `"stable"`, the negotiation round is complete. Any attempt to call `setLocalDescription` while you are already partway through an exchange will throw — you must handle glare (two simultaneous offers) explicitly, which is what the **perfect negotiation pattern** solves (see below).

**`iceConnectionState`** tracks the ICE layer specifically. The happy path is:

```
new → checking → connected → completed
```

The failure path branches at `disconnected` (temporary, may recover) and `failed` (permanent without ICE restart). `completed` means ICE has found the best candidate pair and stopped looking for better ones; `connected` means at least one working pair was found but the agent may still be probing. In practice, listening on `connected` is sufficient to know you have a working path.

**`connectionState`** (the aggregate) rolls up ICE, DTLS, and SCTP into one value. Its states are:

```
new → connecting → connected → disconnected → failed → closed
```

`closed` is terminal — you cannot reuse a closed `RTCPeerConnection`. Create a new one.

```mermaid
stateDiagram-v2
    [*] --> new
    new --> connecting
    connecting --> connected
    connecting --> failed
    connected --> disconnected
    disconnected --> connected: path recovered
    disconnected --> failed: consent checks time out
    connected --> closed: pc.close()
    failed --> closed: pc.close()
    closed --> [*]
```

*`connectionState` is a single-state machine — a session is never "connected and failed" at once, only one of these at a time.*

The critical operational rule: **listen on `connectionstatechange` for user-facing status; listen on `iceconnectionstatechange` for network diagnostics.** They are not the same and they do not transition in lock-step.

```js
pc.addEventListener('connectionstatechange', () => {
  switch (pc.connectionState) {
    case 'connected':    onCallActive();     break;
    case 'disconnected': onCallUnstable();   break;
    case 'failed':       onCallFailed();     break;
    case 'closed':       onCallEnded();      break;
  }
});
```

### Tracks and Transceivers

Before the transceiver model was standardized, WebRTC had `addStream` (now removed from modern browsers). Today you add individual tracks, and each track is paired with an **`RTCRtpTransceiver`** — a wrapper that owns both an `RTCRtpSender` (outbound) and an `RTCRtpReceiver` (inbound) for a given media type, and exposes a `direction` property (`sendrecv`, `sendonly`, `recvonly`, or `inactive`).

When you call:

```js
const sender = pc.addTrack(track, stream);
```

the browser creates a transceiver (or reuses an inactive one of the same `kind`), sets direction to `sendrecv`, and marks the connection as needing renegotiation — it fires `negotiationneeded`. You must run a fresh offer/answer cycle to make the other peer aware of the new track.

**`replaceTrack`** is the exception to renegotiation. Swapping a camera track for a screen-share track through the same sender usually does not require a new offer/answer, because both are video tracks and the codec/resolution parameters were already negotiated. You call it directly on the sender:

```js
const screenStream = await navigator.mediaDevices.getDisplayMedia({ video: true });
const screenTrack = screenStream.getVideoTracks()[0];
await sender.replaceTrack(screenTrack);
```

Note "usually": if the replacement track has a codec or resolution profile that falls outside the already-negotiated parameters, the browser may require renegotiation anyway (the spec says it "should not" require it but allows implementation latitude). Always test cross-browser.

**Receiving tracks** arrives via the `track` event on the peer connection:

```js
pc.addEventListener('track', (event) => {
  const [remoteStream] = event.streams;
  remoteVideo.srcObject = remoteStream;
});
```

`event.track` is the `MediaStreamTrack`. `event.streams` is the array of `MediaStream` objects that contain it (often just one). This event fires when the transceiver transitions to a state where media can flow — not necessarily when bytes start arriving. Wire up the `srcObject` here and let the browser handle buffering.

### The Perfect Negotiation Pattern

The `negotiationneeded` event fires whenever a local change requires a new offer/answer exchange: you added a track, removed a track, or called `addTransceiver`. The naive approach — immediately create an offer and send it — breaks when both peers independently add tracks at nearly the same time ("glare"). The **perfect negotiation pattern** resolves this by assigning one peer the role of **polite** and the other **impolite**:

- The polite peer will roll back its own pending offer if an offer arrives from the remote.
- The impolite peer will reject incoming offers that arrive while it has a pending local offer.

```js
// Both peers share this negotiationneeded handler
pc.addEventListener('negotiationneeded', async () => {
  try {
    makingOffer = true;
    await pc.setLocalDescription();          // browser auto-creates offer
    signaling.send({ description: pc.localDescription });
  } catch (err) {
    console.error(err);
  } finally {
    makingOffer = false;
  }
});

// Both peers share this message handler
signaling.addEventListener('message', async ({ data: { description, candidate } }) => {
  try {
    if (description) {
      const offerCollision = description.type === 'offer' &&
        (makingOffer || pc.signalingState !== 'stable');

      ignoreOffer = !polite && offerCollision;
      if (ignoreOffer) return;

      await pc.setRemoteDescription(description);
      if (description.type === 'offer') {
        await pc.setLocalDescription();      // auto-creates answer
        signaling.send({ description: pc.localDescription });
      }
    } else if (candidate) {
      try { await pc.addIceCandidate(candidate); } catch (e) {
        if (!ignoreOffer) throw e;
      }
    }
  } catch (err) {
    console.error(err);
  }
});
```

The key detail: `await pc.setLocalDescription()` with no arguments works in modern browsers — the browser generates the correct offer or answer based on the current `signalingState`. This replaces the older pattern of manually calling `createOffer()` / `createAnswer()` and is the idiom to use today.

### RTCDataChannel: SCTP Over DTLS

Data channels do not use RTP at all. They run over **SCTP** (Stream Control Transmission Protocol) which is tunnelled inside the same DTLS connection that protects media. SCTP is a message-boundary protocol — unlike TCP's byte stream, each `send()` call corresponds to one delivery unit on the receiver side.

When you open a data channel before the first offer/answer, the browser negotiates an SCTP transport as part of the initial exchange. You can also add a data channel later; it requires renegotiation unless you use **in-band negotiation** with `negotiated: true` and a shared `id` (both sides open independently, no extra signaling round-trip):

```js
// Caller
const dc = pc.createDataChannel('chat', { ordered: true });

// Callee — receives via event
pc.addEventListener('datachannel', (event) => {
  const dc = event.channel;
  dc.addEventListener('message', (e) => console.log(e.data));
});
```

The delivery semantics you choose at creation time are permanent for the channel's lifetime:

| Use case | Config |
|---|---|
| Chat, file transfer | `{ ordered: true }` (default) — TCP-like, ordered, retransmitted |
| Game state / cursor positions | `{ ordered: false, maxRetransmits: 0 }` — fire and forget |
| Time-bounded commands | `{ ordered: false, maxPacketLifeTime: 100 }` — discard after 100 ms |

`maxRetransmits` and `maxPacketLifeTime` are mutually exclusive — setting both throws. Setting either one moves the channel from reliable to partially-reliable.

**Message size matters.** The SCTP layer underneath has a maximum message size exposed via `pc.sctp.maxMessageSize`. In practice, keep individual messages well under 16 KB to avoid cross-browser issues — current implementations differ in how they fragment large messages and Chromium has historically closed the channel silently on oversized sends. For file transfer, chunk manually at the application layer (16 KB chunks are a safe baseline; check current docs for the exact figure your target browsers report).

Data channels have their own readiness state in `readyState`: `connecting`, `open`, `closing`, `closed`. Always check or wait for `open` before sending:

```js
dc.addEventListener('open', () => {
  dc.send(JSON.stringify({ type: 'hello' }));
});
```

### Track vs Data Channel: The Mental Model

| Property | Media Track | Data Channel |
|---|---|---|
| Transport | RTP/RTCP over DTLS/ICE | SCTP over DTLS/ICE |
| Delivery | Lossy, jitter-buffered, real-time | Configurable: reliable or unreliable |
| Message boundary | None (streaming) | Yes — one send = one receive |
| Ordering | Sequence-numbered, late = discarded | Configurable |
| Use case | Audio, video | Chat, game state, file transfer, signaling |
| Congestion control | REMB/TWCC, codec adaptation | SCTP's built-in flow control |

When your data is inherently isochronous — your application is hurt more by a late sample than a missing one — use a track. When your data is event-based messages and ordering or reliability matters more than latency, use a data channel.

### Graceful Teardown

Leaving connections open after a user hangs up causes several real problems: the ICE agent keeps sending keepalive packets, any camera/mic permission the browser granted stays active (the light stays on), and the remote peer may not know the call ended.

Correct teardown sequence:

1. Stop all local tracks so the device lights go out immediately.
2. Close all data channels explicitly.
3. Call `pc.close()`.
4. Null out your reference to the `RTCPeerConnection`.

```js
function hangup(pc, localStream) {
  // 1. Stop local media
  localStream.getTracks().forEach(track => track.stop());

  // 2. Close data channels
  pc.getSenders().forEach(sender => {
    if (sender.track) sender.track.stop();
  });

  // 3. Close the connection
  pc.close();

  // 4. Null out references
  pc = null;
}
```

Do not rely on the browser to garbage-collect these resources. Browsers differ in when they stop sending keepalives after a `RTCPeerConnection` is dereferenced without explicit `close()`. Always call `close()` explicitly.

After `pc.close()`, `connectionState` becomes `"closed"` and the object is inert. The remote peer's `iceConnectionState` will eventually transition to `disconnected` and then `failed` as keepalives stop arriving — there is no TCP-FIN equivalent in ICE. If you want the remote to know immediately, send a hangup message over your signaling channel before closing.

---

## The Workflow (copy this)

This is a complete, runnable procedure. Open two browser tabs for the "two peers."

**Prerequisites:** A local signaling relay from Lesson 2 (any transport), or a simple server-sent-events server will do. The code below labels the two sides `alice` and `bob` and assumes each has a `signaling` object with `.send()` and `.onmessage`.

### Step 1 — Set up media and peer connections

```js
// shared setup, run in each tab
const config = { iceServers: [{ urls: 'stun:stun.l.google.com:19302' }] };

async function createPeerSession(polite) {
  const localStream = await navigator.mediaDevices.getUserMedia({ video: true, audio: true });
  document.getElementById('local').srcObject = localStream;

  const pc = new RTCPeerConnection(config);

  // Add tracks — fires negotiationneeded after first addTrack
  localStream.getTracks().forEach(track => pc.addTrack(track, localStream));

  // Receive remote tracks
  pc.addEventListener('track', (e) => {
    document.getElementById('remote').srcObject = e.streams[0];
  });

  return { pc, localStream, polite };
}
```

### Step 2 — Wire up perfect negotiation

```js
function wireNegotiation({ pc, polite }) {
  let makingOffer = false;
  let ignoreOffer = false;

  pc.addEventListener('negotiationneeded', async () => {
    try {
      makingOffer = true;
      await pc.setLocalDescription();
      signaling.send({ description: pc.localDescription });
    } finally {
      makingOffer = false;
    }
  });

  pc.addEventListener('icecandidate', ({ candidate }) => {
    signaling.send({ candidate });
  });

  signaling.onmessage = async ({ description, candidate }) => {
    if (description) {
      const collision = description.type === 'offer' &&
        (makingOffer || pc.signalingState !== 'stable');
      ignoreOffer = !polite && collision;
      if (ignoreOffer) return;

      await pc.setRemoteDescription(description);
      if (description.type === 'offer') {
        await pc.setLocalDescription();
        signaling.send({ description: pc.localDescription });
      }
    } else if (candidate) {
      try { await pc.addIceCandidate(candidate); }
      catch (e) { if (!ignoreOffer) throw e; }
    }
  };
}
```

### Step 3 — Open a data channel

```js
function addDataChannel(pc) {
  // Caller creates; callee receives via event
  const dc = pc.createDataChannel('chat', { ordered: true });

  function wireChannel(channel) {
    channel.addEventListener('open', () => console.log('data channel open'));
    channel.addEventListener('message', (e) => {
      const msg = JSON.parse(e.data);
      appendChat(msg.text);
    });
  }

  wireChannel(dc);

  // For the callee side:
  pc.addEventListener('datachannel', (e) => wireChannel(e.channel));

  return dc;
}

// To send a chat message:
// dc.send(JSON.stringify({ text: 'hello' }));
```

### Step 4 — Add replaceTrack for screen share

```js
let videoSender = null;

function initReplace(pc, localStream) {
  videoSender = pc.getSenders().find(s => s.track?.kind === 'video');
}

async function toggleScreenShare() {
  if (!videoSender) return;

  if (videoSender.track.label.includes('screen')) {
    // Back to camera
    const cam = await navigator.mediaDevices.getUserMedia({ video: true });
    await videoSender.replaceTrack(cam.getVideoTracks()[0]);
  } else {
    // To screen
    const screen = await navigator.mediaDevices.getDisplayMedia({ video: true });
    const screenTrack = screen.getVideoTracks()[0];
    // Stop the track when the user ends screen share from the browser UI
    screenTrack.addEventListener('ended', () => toggleScreenShare());
    await videoSender.replaceTrack(screenTrack);
  }
}
```

### Step 5 — Monitor connection state

```js
function monitorConnection(pc) {
  pc.addEventListener('connectionstatechange', () => {
    const state = pc.connectionState;
    document.getElementById('status').textContent = state;
    if (state === 'failed') {
      console.warn('Connection failed — consider ICE restart');
    }
    if (state === 'closed') {
      cleanup();
    }
  });

  pc.addEventListener('iceconnectionstatechange', () => {
    console.log('ICE state:', pc.iceConnectionState);
  });
}
```

### Step 6 — Hang up cleanly

```js
function hangup({ pc, localStream }) {
  signaling.send({ hangup: true }); // tell remote before closing
  localStream.getTracks().forEach(t => t.stop());
  pc.close();
  document.getElementById('local').srcObject = null;
  document.getElementById('remote').srcObject = null;
}
```

---

## Produce the Artifact

Here is the complete integration skeleton. Fill in the signaling transport (WebSocket, SSE, or the relay from Lesson 2) and the HTML boilerplate (`<video id="local">`, `<video id="remote">`, `<div id="status">`, a chat input, and a hang-up button).

```html
<!-- index.html (boilerplate) -->
<video id="local" autoplay muted playsinline></video>
<video id="remote" autoplay playsinline></video>
<div id="status">new</div>
<input id="chat-input" placeholder="Chat message" />
<button id="send-btn">Send</button>
<button id="screen-btn">Share Screen</button>
<button id="hangup-btn">Hang Up</button>
```

```js
// app.js — complete two-peer session

const ICE_CONFIG = { iceServers: [{ urls: 'stun:stun.l.google.com:19302' }] };

// Set polite=true in one tab, polite=false in the other
// (in a real app, derive this from a server-assigned role)
const POLITE = location.hash === '#polite';

let pc, localStream, dc, videoSender;
let makingOffer = false;
let ignoreOffer = false;

// --- Signaling transport (replace with your implementation) ---
// signaling.send(obj)  →  sends JSON to the other peer
// signaling.onmessage = fn(obj)  →  receives JSON from the other peer

async function start() {
  localStream = await navigator.mediaDevices.getUserMedia({ video: true, audio: true });
  document.getElementById('local').srcObject = localStream;

  pc = new RTCPeerConnection(ICE_CONFIG);

  // Tracks
  localStream.getTracks().forEach(track => pc.addTrack(track, localStream));

  pc.addEventListener('track', (e) => {
    document.getElementById('remote').srcObject = e.streams[0];
  });

  // Data channel
  dc = pc.createDataChannel('chat', { ordered: true });
  wireDataChannel(dc);
  pc.addEventListener('datachannel', (e) => wireDataChannel(e.channel));

  // Perfect negotiation
  pc.addEventListener('negotiationneeded', async () => {
    try {
      makingOffer = true;
      await pc.setLocalDescription();
      signaling.send({ description: pc.localDescription });
    } catch (e) { console.error(e); }
    finally { makingOffer = false; }
  });

  pc.addEventListener('icecandidate', ({ candidate }) => {
    signaling.send({ candidate });
  });

  signaling.onmessage = async ({ description, candidate, hangup }) => {
    if (hangup) { doHangup(); return; }
    try {
      if (description) {
        const collision = description.type === 'offer' &&
          (makingOffer || pc.signalingState !== 'stable');
        ignoreOffer = !POLITE && collision;
        if (ignoreOffer) return;

        await pc.setRemoteDescription(description);
        if (description.type === 'offer') {
          await pc.setLocalDescription();
          signaling.send({ description: pc.localDescription });
        }
      } else if (candidate) {
        try { await pc.addIceCandidate(candidate); }
        catch (e) { if (!ignoreOffer) throw e; }
      }
    } catch (e) { console.error(e); }
  };

  // Connection state
  pc.addEventListener('connectionstatechange', () => {
    document.getElementById('status').textContent = pc.connectionState;
    if (pc.connectionState === 'failed') warnFailed();
  });

  // Video sender reference for replaceTrack
  videoSender = pc.getSenders().find(s => s.track?.kind === 'video');
}

function wireDataChannel(channel) {
  channel.addEventListener('open', () => console.log('DC open'));
  channel.addEventListener('message', (e) => {
    const { text } = JSON.parse(e.data);
    appendToChat('remote', text);
  });
}

document.getElementById('send-btn').addEventListener('click', () => {
  const text = document.getElementById('chat-input').value;
  if (dc?.readyState === 'open') {
    dc.send(JSON.stringify({ text }));
    appendToChat('local', text);
  }
});

document.getElementById('screen-btn').addEventListener('click', async () => {
  if (!videoSender) return;
  const currentTrack = videoSender.track;
  if (currentTrack?.label?.includes('screen')) {
    const cam = await navigator.mediaDevices.getUserMedia({ video: true });
    await videoSender.replaceTrack(cam.getVideoTracks()[0]);
  } else {
    const screen = await navigator.mediaDevices.getDisplayMedia({ video: true });
    const st = screen.getVideoTracks()[0];
    st.addEventListener('ended', async () => {
      const cam = await navigator.mediaDevices.getUserMedia({ video: true });
      await videoSender.replaceTrack(cam.getVideoTracks()[0]);
    });
    await videoSender.replaceTrack(st);
  }
});

document.getElementById('hangup-btn').addEventListener('click', () => {
  signaling.send({ hangup: true });
  doHangup();
});

function doHangup() {
  if (!pc) return;
  localStream?.getTracks().forEach(t => t.stop());
  pc.close();
  pc = null;
  document.getElementById('local').srcObject = null;
  document.getElementById('remote').srcObject = null;
  document.getElementById('status').textContent = 'closed';
}

function appendToChat(who, text) {
  console.log(`[${who}] ${text}`);
  // Update UI as appropriate
}

function warnFailed() {
  console.warn('Connection failed. An ICE restart may recover it.');
}

start();
```

Run this in two browser tabs. Open the browser console to observe state transitions. Verify:

1. Both videos appear.
2. Chat messages arrive in the other tab.
3. Clicking "Share Screen" replaces the video without renegotiation (no new offer/answer in the console).
4. Clicking "Hang Up" turns off the camera light and transitions both peers to `closed`.

---

## Pitfalls

**Pitfall 1: Reusing a closed RTCPeerConnection.**
After `pc.close()`, the object is inert. Any subsequent call (including `addIceCandidate`) throws or silently no-ops depending on the browser. Fix: always null out `pc` after closing and construct a fresh one for the next call.

**Pitfall 2: Listening on iceConnectionState for user-facing status.**
`iceConnectionState` can transiently hit `disconnected` during a network hiccup and recover without the call dropping. Surfacing that as "call failed" confuses users. Fix: listen on `connectionState` for user-facing UI; use `iceConnectionState` only for diagnostics.

**Pitfall 3: Not waiting for the data channel to open before sending.**
If you call `dc.send()` while `readyState` is still `"connecting"`, the call throws. Fix: gate sends behind the `open` event, or check `dc.readyState === 'open'` before every send.

**Pitfall 4: Sending large messages over a data channel.**
SCTP fragmentation behavior differs across browsers and a very large message can close the channel entirely in Chromium. Fix: chunk large payloads at the application layer (safe baseline: stay well under 16 KB per message) and reassemble on the receiver.

**Pitfall 5: Creating an offer inside negotiationneeded without glare protection.**
Two peers independently adding a track triggers `negotiationneeded` on both sides simultaneously. Without the perfect negotiation pattern, both create offers, both call `setRemoteDescription` with the wrong type, and the exchange breaks. Fix: implement perfect negotiation with polite/impolite roles.

**Pitfall 6: Forgetting to stop local tracks on hangup.**
Calling `pc.close()` stops ICE but does not release the microphone or camera. The browser will keep the permission indicator lit and the device hardware active. Fix: always call `track.stop()` on every local track before or after `pc.close()`.

**Pitfall 7: replaceTrack on the wrong sender.**
A connection can have multiple senders (audio + video, or multiple video tracks). `getSenders()` returns all of them. Failing to filter by `track.kind === 'video'` before `replaceTrack` will swap the wrong track. Fix: filter explicitly by `kind` or keep a reference to the video sender at addTrack time.

**Pitfall 8: Setting both maxRetransmits and maxPacketLifeTime on a data channel.**
These options are mutually exclusive in the SCTP specification. Passing both throws a `TypeError` at channel creation. Fix: pick one or the other depending on whether you want retry-count semantics or time-bounded semantics.

**Pitfall 9: Not handling the track's `ended` event on a screen-share track.**
When the user clicks "Stop sharing" in the browser's built-in UI, the screen track fires `ended` — but your application does not automatically revert to the camera. Fix: listen on `screenTrack.addEventListener('ended', ...)` and call `replaceTrack` with the camera track inside that handler.

**Pitfall 10: Assuming replaceTrack never needs renegotiation.**
The spec says replacing a track with one of the same type "should not" require negotiation, but leaves room for browsers to require it when codec parameters change (resolution profile, number of audio channels). Fix: treat `replaceTrack` as usually-no-renegotiation, but test cross-browser and be prepared for `negotiationneeded` to fire anyway.

---

## Terms Used

- **`RTCPeerConnection`** — The central browser API object. Manages media, ICE, and signaling state for one peer-to-peer session. Each call leg gets one instance.
- **`signalingState`** — Tracks where the connection is in the offer/answer exchange. Values: `stable`, `have-local-offer`, `have-remote-offer`, `have-local-pranswer`, `have-remote-pranswer`, `closed`.
- **`iceConnectionState`** — Tracks ICE-layer health specifically. Values: `new`, `checking`, `connected`, `completed`, `disconnected`, `failed`, `closed`.
- **`connectionState`** — Aggregate health of the full connection (ICE + DTLS + SCTP). Values: `new`, `connecting`, `connected`, `disconnected`, `failed`, `closed`. This is the right property to watch for user-facing status.
- **`RTCRtpTransceiver`** — Represents one m= section in SDP. Owns both an `RTCRtpSender` and an `RTCRtpReceiver` and exposes a `direction` property. Created by `addTrack` or `addTransceiver`.
- **`RTCRtpSender`** — The outbound half of a transceiver. Exposes `replaceTrack()` for swapping the source track without renegotiation.
- **`RTCRtpReceiver`** — The inbound half of a transceiver. Carries the remote track that arrives via the `track` event.
- **`addTrack(track, stream)`** — Adds a local `MediaStreamTrack` to the connection. Triggers `negotiationneeded` if the state machine is in `stable`.
- **`replaceTrack(newTrack)`** — Swaps the source track on a sender without requiring a new offer/answer exchange, in most cases. Returns a Promise.
- **`removeTrack(sender)`** — Stops the sender from sending. Does not remove the transceiver from the SDP. Marks the connection needing renegotiation.
- **`negotiationneeded`** — Event fired on `RTCPeerConnection` when the local state has changed in a way that requires a new offer/answer exchange.
- **Perfect negotiation** — A pattern for handling `negotiationneeded` and incoming descriptions that eliminates glare (two simultaneous offers) by assigning peers polite/impolite roles with ICE rollback.
- **Polite peer** — In perfect negotiation, the peer that will roll back its own pending offer when an offer arrives from the remote side.
- **Impolite peer** — In perfect negotiation, the peer that rejects incoming offers when it has a pending outgoing offer.
- **`RTCDataChannel`** — A message-oriented bidirectional channel running over SCTP/DTLS. Created by `createDataChannel()` on the caller; received via the `datachannel` event on the callee.
- **SCTP (Stream Control Transmission Protocol)** — The transport protocol underneath data channels. Provides message boundaries, configurable reliability, and multi-streaming. Tunnelled inside the same DTLS association as media.
- **`ordered`** — Data channel option. When `true` (default), messages are delivered in the order sent. When `false`, they may arrive out of order.
- **`maxRetransmits`** — Data channel option. Sets the maximum number of times the SCTP layer will retry a lost message before dropping it. Mutually exclusive with `maxPacketLifeTime`.
- **`maxPacketLifeTime`** — Data channel option. Sets the maximum time (ms) the SCTP layer will keep retrying before dropping a message. Mutually exclusive with `maxRetransmits`.
- **`readyState`** — Current state of a data channel: `connecting`, `open`, `closing`, `closed`.
- **`pc.sctp.maxMessageSize`** — The maximum size in bytes of a single message that can be sent on any data channel for this connection. Exposed via the `RTCSctpTransport` object.
- **ICE restart** — Re-triggering the ICE candidate gathering process for an existing connection, used to recover from `failed` ICE state when the network path changes. Initiated by creating a new offer with `iceRestart: true`.
- **Glare** — The condition where both peers simultaneously initiate an offer/answer exchange, causing a collision in the signaling state machines.

---

## Going Deeper

**Practice exercises:**

1. Add a cursor-position data channel (`ordered: false, maxRetransmits: 0`) alongside the chat channel. Observe in DevTools that cursor updates do not block chat messages.
2. Trigger an ICE restart: connect on WiFi, switch to cellular (or disconnect your network adapter briefly), and call `pc.restartIce()` to recover without hanging up.
3. Add a second video track (PiP of a second camera) mid-call and observe that `negotiationneeded` fires and a new offer/answer exchange completes. Contrast with `replaceTrack` which does not fire `negotiationneeded`.

**What to read next:**

- [MDN: WebRTC perfect negotiation](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Perfect_negotiation) — the canonical write-up with working code.
- [MDN: RTCDataChannel](https://developer.mozilla.org/en-US/docs/Web/API/RTCDataChannel) — full API reference for channel configuration options.
- [MDN: RTCRtpSender.replaceTrack](https://developer.mozilla.org/en-US/docs/Web/API/RTCRtpSender/replaceTrack) — spec language on when renegotiation may still be required.
- [Mozilla: Exploring RTCRtpTransceiver](https://blog.mozilla.org/webrtc/rtcrtptransceiver-explored/) — deep dive into the transceiver model.
- Demystifying WebRTC's Data Channel Message Size Limitations (Lennart Grahl) — essential reading before building any file-transfer feature.

**Bridge to Lesson 6 — Security: DTLS-SRTP and the Trust Model:**
You have now driven a live connection through all of its lifecycle stages. The next question a senior engineer must ask is: what exactly is that DTLS handshake protecting, and who validates the certificate? Lesson 6 answers that, closing the gap between "WebRTC is encrypted" (true) and "your users' media is private end-to-end" (not automatically true, and dependent on your architecture).
