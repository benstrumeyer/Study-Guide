# Signaling: The Part You Have to Build
> **Your job, not the browser's**: WebRTC standardizes media and encryption but deliberately leaves the matchmaking channel to you.

**Tier:** Novice  ·  **Lesson handle:** Build a minimal WebSocket signaling server that relays opaque JSON messages between two named clients in a room, and demonstrate two browser tabs exchanging arbitrary text through it — no media yet.

---

## Intuition

Imagine two strangers who want to meet for lunch. Neither knows the other's phone number or address. To arrange the meeting they need a third party — a mutual friend, a dating app, a receptionist — who can pass a note from one to the other: "I'll be at the corner café at noon." Once they've agreed on a time and place, the mutual friend steps out of the picture. The lunch happens directly between the two strangers; the mutual friend never joins them at the table.

WebRTC signaling is that mutual friend.

Before two browsers can send each other audio, video, or data they must first agree on a lot of things: what codecs each side supports, which IP addresses and ports each side can be reached on, what encryption keys to use. Neither browser knows any of this about the other. The WebRTC APIs can *generate* that information once prompted, but they have no built-in way to *deliver* it across the internet to the other peer. That delivery channel — called the **signaling channel** — is an ordinary web application you build yourself.

The browser builds the messages. Your server carries them. That is the whole job.

Once those messages have been exchanged and each peer has configured itself, the signaling server steps away from the table. The real-time media travels directly between the two browsers, and the signaling server never sees a single frame of video.

This is the single most important thing to internalize in this lesson: **the signaling channel carries control messages, not media**. It could be a WebSocket, an HTTP polling endpoint, a message queue, an email chain, even two people reading SDP blobs over the phone to each other. The transport does not matter. Getting the blobs to the right peer is everything.

---

## What's actually happening

### Why the spec is silent on signaling

The W3C WebRTC specification deliberately omits signaling from the `RTCPeerConnection` API. The spec authors saw that organizations would want to integrate WebRTC with existing systems — SIP PBXes, XMPP servers, proprietary real-time platforms — and that forcing one signaling wire format would create endless incompatibilities. So they standardized the browser-side machinery (the peer connection, the codec negotiation, the encryption handshake) and said: get the session metadata between peers however makes sense for your application.

This is a gift that looks like homework. It means you write more code upfront, but you also get to choose exactly what your signaling wire looks like, where it lives, what authentication it enforces, and what metadata travels alongside it.

### What signaling actually carries

Three categories of messages must be exchanged before media can flow:

**1. SDP offers and answers.** Session Description Protocol (SDP) is a text format that describes a peer's capabilities and intentions: which audio and video codecs it supports, in which order it prefers them, whether it wants to send, receive, or both, and the cryptographic fingerprint of the DTLS certificate it will use for encryption. When peer A wants to start a call, it calls `createOffer()`, which returns an SDP blob. That blob must be transmitted to peer B through your signaling channel. Peer B reads it, calls `createAnswer()`, and sends its own SDP blob back. Each side then stores both blobs in its `RTCPeerConnection` via `setLocalDescription()` and `setRemoteDescription()`. At this point both sides know what codecs they will use and what encryption they are committing to.

**2. ICE candidates.** ICE (Interactive Connectivity Establishment) is the process by which each peer discovers the network addresses it might be reachable at — a local LAN address, a reflexive address as seen from a STUN server on the public internet, or a relay address through a TURN server. As each address is discovered, the browser fires an `icecandidate` event. Each candidate must be sent through your signaling channel to the other peer, which calls `addIceCandidate()` to register it. ICE candidates often continue arriving *after* the offer/answer exchange has completed; signaling must stay open until both sides agree connectivity is established. This incremental delivery is called **trickle ICE**.

**3. Application control messages.** Beyond the WebRTC-defined payloads, your signaling channel needs to handle room presence: who is in the call, when someone joins, when someone leaves. These messages are entirely application-defined. There is no standard format. A simple JSON envelope is common.

### What signaling does NOT carry

Signaling does not carry audio samples, video frames, screen share pixels, or data channel payloads. None of those ever touch your server (in a pure peer-to-peer setup). The server routes setup instructions; all the heavyweight real-time traffic travels on the direct peer-to-peer connection that those instructions create. This is why a modest signaling server can handle thousands of concurrent calls while consuming trivial bandwidth.

### The chicken-and-egg reality

There is a philosophical puzzle lurking here: you need a pre-existing channel to establish a new channel. The answer is that the signaling channel is an ordinary, pre-existing server connection — a WebSocket you open when the page loads. It is not special. It does not require WebRTC. It is just a web server. The WebRTC peer connection is the *result* of the messages flowing over that ordinary channel, not the channel itself.

Think of it as bootstrapping: your application server is already reachable. Both peers connect to it independently. The server becomes the relay that allows them to talk to each other until they can talk directly.

### The signaling state machine

`RTCPeerConnection` tracks the negotiation with a `signalingState` property. The main values you will encounter:

- `stable` — no negotiation in progress (initial state, and the state after a successful exchange)
- `have-local-offer` — this peer has called `setLocalDescription` with an offer
- `have-remote-offer` — this peer has received an offer and called `setRemoteDescription` with it
- `closed` — the connection has been shut down

Transitions happen as a direct result of calls to `setLocalDescription()` and `setRemoteDescription()`. If you try to call `createOffer()` when `signalingState` is not `stable`, you will get an error. Understanding this state machine is the key to avoiding the "glare" condition (both sides simultaneously sending offers) — a topic covered by the "perfect negotiation" pattern in rung 5.

### Transport options and tradeoffs

| Transport | Latency | Complexity | Notes |
|---|---|---|---|
| WebSocket | Very low | Low | Ideal default. Full-duplex, persistent, works everywhere. |
| HTTP long-polling | Low-ish | Medium | Works through more restrictive proxies. More server load. |
| HTTP short-polling | Higher | Low | Simple but wasteful. Works for demos, not production. |
| Server-Sent Events + HTTP POST | Low | Medium | SSE for server-to-client push, POST for client-to-server. |
| Message queue (Redis pub/sub, etc.) | Very low | Medium-high | Good for horizontally scaled servers. |
| Out-of-band (email, QR code, copy-paste) | Human-speed | N/A | Useful for testing; proves the spec's transport-agnosticism. |

For everything in this curriculum, WebSocket is the right choice. It is low latency, bidirectional, and well-supported in Node.js with the `ws` library.

---

## The workflow (copy this)

This is a complete, runnable build. You need Node.js installed. No bundler, no framework — just a server file and two HTML files you open in different browser tabs.

**Step 1 — Create the project**

```
mkdir webrtc-signaling-demo
cd webrtc-signaling-demo
npm init -y
npm install ws
```

**Step 2 — Write the signaling server (`server.js`)**

```js
// server.js — minimal WebRTC signaling relay
const { WebSocketServer } = require('ws');

const PORT = 8080;
const wss = new WebSocketServer({ port: PORT });

// rooms: Map<roomId, Set<WebSocket>>
const rooms = new Map();

wss.on('connection', (ws) => {
  let currentRoom = null;

  ws.on('message', (raw) => {
    let msg;
    try {
      msg = JSON.parse(raw);
    } catch {
      ws.send(JSON.stringify({ type: 'error', message: 'invalid JSON' }));
      return;
    }

    if (msg.type === 'join') {
      // Leave any prior room
      if (currentRoom) {
        const prev = rooms.get(currentRoom);
        if (prev) prev.delete(ws);
      }

      currentRoom = msg.room;
      if (!rooms.has(currentRoom)) rooms.set(currentRoom, new Set());
      rooms.get(currentRoom).add(ws);

      // Tell this peer how many others are already here
      ws.send(JSON.stringify({
        type: 'joined',
        room: currentRoom,
        peers: rooms.get(currentRoom).size - 1,
      }));

      // Notify the others that someone arrived
      relay(currentRoom, ws, { type: 'peer-joined' });
      return;
    }

    // All other message types are forwarded opaquely to everyone else in the room
    if (currentRoom) {
      relay(currentRoom, ws, msg);
    }
  });

  ws.on('close', () => {
    if (currentRoom) {
      const room = rooms.get(currentRoom);
      if (room) {
        room.delete(ws);
        relay(currentRoom, ws, { type: 'peer-left' });
        if (room.size === 0) rooms.delete(currentRoom);
      }
    }
  });
});

function relay(roomId, sender, msg) {
  const room = rooms.get(roomId);
  if (!room) return;
  const payload = JSON.stringify(msg);
  for (const client of room) {
    if (client !== sender && client.readyState === 1 /* OPEN */) {
      client.send(payload);
    }
  }
}

console.log(`Signaling server listening on ws://localhost:${PORT}`);
```

**Step 3 — Write the browser client (`client.html`)**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Signaling Demo</title>
  <style>
    body { font-family: monospace; padding: 1rem; }
    #log { border: 1px solid #ccc; padding: 0.5rem; height: 300px;
           overflow-y: auto; background: #f9f9f9; }
    input, button { margin-top: 0.5rem; }
  </style>
</head>
<body>
  <h2>WebRTC Signaling Demo (no media)</h2>
  <div>
    <label>Room: <input id="room" value="demo-room" /></label>
    <button id="joinBtn">Join</button>
  </div>
  <div>
    <label>Message: <input id="msgInput" placeholder="type something" /></label>
    <button id="sendBtn" disabled>Send</button>
  </div>
  <div id="log"></div>

  <script>
    const log = (text) => {
      const p = document.createElement('p');
      p.style.margin = '2px 0';
      p.textContent = `${new Date().toISOString().slice(11,19)} ${text}`;
      document.getElementById('log').prepend(p);
    };

    let ws = null;

    document.getElementById('joinBtn').addEventListener('click', () => {
      const room = document.getElementById('room').value.trim();
      if (!room) return;

      ws = new WebSocket('ws://localhost:8080');

      ws.addEventListener('open', () => {
        log('Connected to signaling server.');
        ws.send(JSON.stringify({ type: 'join', room }));
      });

      ws.addEventListener('message', (event) => {
        const msg = JSON.parse(event.data);
        if (msg.type === 'joined') {
          log(`Joined room "${msg.room}". Peers already here: ${msg.peers}`);
          document.getElementById('sendBtn').disabled = false;
        } else if (msg.type === 'peer-joined') {
          log('Another peer joined the room.');
        } else if (msg.type === 'peer-left') {
          log('A peer left the room.');
        } else if (msg.type === 'chat') {
          log(`[them] ${msg.text}`);
        } else {
          log(`[raw] ${event.data}`);
        }
      });

      ws.addEventListener('close', () => {
        log('Disconnected.');
        document.getElementById('sendBtn').disabled = true;
      });
    });

    document.getElementById('sendBtn').addEventListener('click', () => {
      const text = document.getElementById('msgInput').value.trim();
      if (!text || !ws) return;
      ws.send(JSON.stringify({ type: 'chat', text }));
      log(`[you] ${text}`);
      document.getElementById('msgInput').value = '';
    });
  </script>
</body>
</html>
```

**Step 4 — Run and test**

```
node server.js
```

Open `client.html` in two separate browser tabs (or two different browsers). Type the same room name in both and click Join. Send a message from one tab. It should appear in the other tab within milliseconds.

You have just built the signaling layer that will underpin the rest of this curriculum. The "chat" messages are stand-ins for offers, answers, and ICE candidates — the structure is identical. In rung 3 you will replace `{ type: 'chat', text }` with `{ type: 'offer', sdp }` and `{ type: 'ice-candidate', candidate }`, and the server will not need to change at all.

---

## Produce the artifact

The deliverable for this rung is the above server + client pair, verified to work. Before moving on, confirm you can check every box:

```
[ ] node server.js starts without errors
[ ] Tab A joins room "demo-room" and sees "Peers already here: 0"
[ ] Tab B joins the same room; Tab A sees "Another peer joined the room"
[ ] Tab A sends a message; Tab B receives it
[ ] Tab B sends a message; Tab A receives it
[ ] Tab A closes; Tab B sees "A peer left the room"
[ ] The server prints no errors through all of the above
```

If all seven pass, your signaling relay is working correctly and you are ready for rung 3.

As an extension that proves transport-agnosticism: stop the WebSocket server and implement the same room join and relay using plain HTTP endpoints (`POST /join`, `GET /poll?room=&since=`). The browser client changes; the *concept* — opaque JSON blobs ferried between two named peers — does not. This exercise makes it viscerally clear that the protocol choice is irrelevant to WebRTC itself.

---

## Pitfalls

**Pitfall 1: Adding ICE candidates before `setRemoteDescription`**

In later rungs you will receive ICE candidates from the remote peer via your signaling channel. A common mistake is to call `addIceCandidate()` immediately on receipt, but if the remote description has not yet been set the browser will reject the candidate with a `InvalidStateError`. The fix is to buffer all received candidates in an array and flush them only after `setRemoteDescription` resolves. The `RTCPeerConnection` spec requires this ordering.

```js
// Correct pattern
const candidateQueue = [];

async function handleRemoteCandidate(candidate) {
  if (pc.remoteDescription) {
    await pc.addIceCandidate(candidate);
  } else {
    candidateQueue.push(candidate); // buffer it
  }
}

async function handleRemoteDescription(desc) {
  await pc.setRemoteDescription(desc);
  // Flush any buffered candidates
  for (const c of candidateQueue) {
    await pc.addIceCandidate(c);
  }
  candidateQueue.length = 0;
}
```

**Pitfall 2: Broadcasting to all clients instead of relaying only to others in the room**

If your relay loop does not exclude the sender (`client !== sender`), every message bounces back to the peer that sent it. For SDP offers this causes the browser to receive its own offer and try to use it as a remote description — producing confusing failures. Always exclude the sender from the relay fan-out.

**Pitfall 3: Closing the signaling channel too early**

Many tutorials close the WebSocket after the offer/answer exchange. But ICE candidates continue trickling in for seconds after that. If your signaling channel is gone, those candidates are dropped and connectivity fails on any network that requires them (i.e., most real networks). Keep the signaling channel open at least until both peers' `iceConnectionState` reaches `connected` or `completed`.

**Pitfall 4: No room-size enforcement**

A WebRTC peer-to-peer call is between exactly two peers. If your signaling server allows three browsers to join the same room and you blindly relay offers to all of them, each peer receives two offers and does not know which to answer. For now, enforce a maximum of two peers per room. In production, rung 7 covers the topology question of how you handle more than two.

```js
if (msg.type === 'join') {
  const room = rooms.get(msg.room) ?? new Set();
  if (room.size >= 2) {
    ws.send(JSON.stringify({ type: 'error', message: 'room full' }));
    return;
  }
  // ... rest of join logic
}
```

**Pitfall 5: Assuming the signaling channel is encrypted**

`ws://localhost:8080` is fine for local development. In production, your signaling must run over `wss://` (TLS). Signaling messages contain the DTLS fingerprint that establishes the media encryption chain of trust — if an attacker can tamper with signaling, they can potentially substitute their own certificate fingerprint and intercept the call. This is covered in detail in rung 6, but the habit of using TLS starts now.

**Pitfall 6: Not handling JSON parse failures**

Network gremlins, browser extensions, and bugs will eventually send malformed messages to your server. Always wrap `JSON.parse` in a try/catch and return a clean error. An unhandled exception in the `message` handler will crash the Node.js process or silently drop the client, and neither failure is obvious to debug.

**Pitfall 7: Conflating the signaling transport with the data channel**

Newcomers sometimes wonder: "Why not just use the WebSocket for the actual call? Why go through all this?" The answer is latency, bandwidth, and architecture. A WebSocket call routes all your media through your server (every frame, every second, for every concurrent call). WebRTC's peer-to-peer media path routes nothing through your server once established. At scale, server-routed media is expensive; peer-to-peer media is nearly free. The signaling channel carries kilobytes of setup messages. The media channel carries megabytes per second. These are different concerns solved by different tools.

---

## Terms used

- **Signaling** — The process of exchanging session metadata (SDP, ICE candidates, presence events) between two peers *before* a WebRTC connection can be established. Signaling is not specified by WebRTC; any transport that can carry a text message will work.

- **Signaling channel** — The communication pathway used to deliver signaling messages. Typically a WebSocket connection to an application server you control.

- **Signaling server** — The server-side component that relays signaling messages between peers. In a minimal design it is a dumb relay: it does not interpret the content of messages, just forwards them to the right room members.

- **Room** — An application-level concept, not part of the WebRTC spec. A named grouping of peers who want to connect to each other. Your signaling server defines and manages rooms.

- **Offer** — An SDP blob generated by the initiating peer via `createOffer()`. It describes what media and codecs the peer can send or receive. Must be transmitted to the remote peer through the signaling channel.

- **Answer** — An SDP blob generated by the responding peer via `createAnswer()`, in response to receiving an offer. Confirms which codecs and parameters both peers agreed to.

- **ICE candidate** — A network address (IP + port + protocol) at which a peer *might* be reachable. Generated locally by the browser's ICE agent and fired via the `icecandidate` event. Must be relayed to the remote peer via signaling.

- **Trickle ICE** — The practice of sending each ICE candidate to the remote peer as soon as it is discovered, rather than waiting for the full candidate list to be gathered. Reduces call setup latency significantly.

- **SDP (Session Description Protocol)** — The text format that describes a peer's media capabilities and session parameters. Looks intimidating as raw text but is just a structured capabilities manifest. Covered in depth in rung 3.

- **`setLocalDescription()`** — The `RTCPeerConnection` method that stores the locally-generated SDP (offer or answer) and triggers ICE candidate gathering.

- **`setRemoteDescription()`** — The `RTCPeerConnection` method that stores the SDP received from the remote peer via the signaling channel.

- **`addIceCandidate()`** — The `RTCPeerConnection` method that registers a remote ICE candidate received through the signaling channel.

- **`signalingState`** — A read-only property of `RTCPeerConnection` that reflects where the offer/answer exchange currently stands. Key values: `stable`, `have-local-offer`, `have-remote-offer`.

- **Out-of-band** — Happening on a channel separate from the one being set up. Signaling is inherently out-of-band with respect to the WebRTC media connection.

- **`ws` (npm package)** — A minimal, RFC 6455-compliant WebSocket server library for Node.js. No abstractions on top of the raw protocol; ideal for a signaling relay where you control the message format entirely.

---

## Going deeper

**Read:** The MDN guide "Signaling and video calling" at developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Signaling_and_video_calling walks through a complete offer/answer + ICE exchange in code. It is the most complete single-page treatment of signaling from a browser-API perspective.

**Read:** "WebRTC for the Curious" (webrtcforthecurious.com) chapter 1 covers the what-and-why at a protocol level, including a clear explanation of the out-of-band exchange and what SDP is actually encoding. Free and open source.

**Practice:** Swap your WebSocket transport for plain HTTP polling. Implement `POST /signal?room=X` and `GET /poll?room=X&since=N` with a simple in-memory message queue. Confirm your existing client still works (with minimal changes). This drill permanently removes any confusion between "the transport" and "the content."

**Practice:** Add a `name` field to the join message and thread it through the relay so each peer knows who sent each message. In a real system this slot is where authentication tokens live.

**Bridge to rung 3:** Your signaling server is now a working relay for arbitrary JSON blobs. In rung 3 you will give those blobs meaning — the SDP offer and answer — and wire them into `RTCPeerConnection` for the first time. The server code does not change. The client code gains `createOffer`, `createAnswer`, `setLocalDescription`, and `setRemoteDescription`, and suddenly those blobs become the foundation of a real call.
