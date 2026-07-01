# Under the Hood: Engine.IO, Transports, and the Upgrade

> **The layer beneath the layer**: Engine.IO owns the connection — Socket.IO just rides on top of it.

**Tier:** Intermediate  ·  **Lesson handle:** Capture a live connection in browser DevTools, label every phase of the handshake and upgrade, and explain why a connection that never leaves polling still works correctly.

---

## Intuition

Imagine you're a diplomat arriving in a foreign country. You don't know in advance which communication channels will be open to you — phone lines might be blocked, radio might be jammed. So your protocol is: start with the most universally available channel (a letter — slow but it gets through almost everywhere), confirm the other party can receive it, and then *negotiate up* to a faster channel (phone call, then encrypted radio) if both ends support it.

That is Engine.IO's job, almost verbatim.

When a Socket.IO client connects, it doesn't immediately open a WebSocket. It sends an ordinary HTTP request first — the kind that works through every corporate proxy, captive portal, and hostile firewall on the planet. Only after that request succeeds and the server acknowledges it does the client *try* to upgrade to a WebSocket. If the upgrade works, great. If it doesn't — maybe a load balancer strips the `Upgrade` header, maybe the network is HTTP-only — the connection silently stays on long-polling and everything continues to work. The application layer never knows the difference.

Socket.IO is the diplomat's message. Engine.IO is the diplomatic pouch it travels in. The pouch handles how the message gets there; the message doesn't care.

This is the rung where the phrase "Socket.IO is just WebSocket" dies. It is not. Socket.IO is a protocol built on top of Engine.IO, which in turn *may* use WebSocket as one of its transports. Understanding this layering — and being able to read it in network traces — is what separates engineers who debug realtime issues from engineers who file tickets saying "the socket is broken."

---

## What's actually happening

### The two-layer stack

Every Socket.IO connection is actually two protocols stacked:

```
┌─────────────────────────────────────────────┐
│              Socket.IO protocol              │  ← named events, namespaces, acks, binary
├─────────────────────────────────────────────┤
│              Engine.IO protocol              │  ← transport negotiation, heartbeat, framing
├──────────────────────┬──────────────────────┤
│   HTTP long-polling  │     WebSocket        │  ← actual network transports
└──────────────────────┴──────────────────────┘
```

Engine.IO is a separate library (`engine.io` / `engine.io-client`). Socket.IO depends on it and delegates all connection management to it. You can use Engine.IO directly without Socket.IO — it gives you a persistent, transport-agnostic channel — but you lose named events, namespaces, acknowledgements, and reconnection.

### Phase 1: The HTTP handshake

Every connection begins with a GET request to the Engine.IO endpoint:

```
GET /socket.io/?EIO=4&transport=polling&t=<timestamp>
```

The query parameters matter:

- `EIO=4` — Engine.IO protocol version 4 (current as of Socket.IO v4). Servers reject mismatched versions.
- `transport=polling` — the client is starting on HTTP long-polling, not WebSocket.
- `t=<timestamp>` — a cache-busting nonce so proxies don't serve a stale 200.

The server responds with a JSON payload inside an Engine.IO packet frame:

```
0{"sid":"abc123","upgrades":["websocket"],"pingInterval":25000,"pingTimeout":20000,"maxPayload":1000000}
```

Dissecting this:

- **`0`** — the Engine.IO packet type byte for `open`. Every Engine.IO packet starts with a single digit identifying its type.
- **`sid`** — the session identifier. From this point forward, every HTTP request and the eventual WebSocket connection carries this `sid`. It is the thread that ties all transports together as one logical connection.
- **`upgrades`** — the list of transports the server is willing to upgrade to. If the server is behind a load balancer that doesn't support WebSocket, this array will be empty, and the client will stay on polling forever — correctly.
- **`pingInterval`** — how frequently (in milliseconds) the server will send a heartbeat ping.
- **`pingTimeout`** — how long the client has to respond with a pong before the server declares the connection dead.
- **`maxPayload`** — the maximum size of a single Engine.IO packet payload in bytes.

### Engine.IO packet types

Engine.IO defines seven packet types, each represented by a single digit prefix:

| Type | Digit | Direction | Purpose |
|------|-------|-----------|---------|
| `open` | 0 | Server → Client | Handshake payload (sid, upgrades, timings) |
| `close` | 1 | Both | Request graceful close of transport |
| `ping` | 2 | Server → Client | Heartbeat probe |
| `pong` | 3 | Client → Server | Heartbeat response |
| `message` | 4 | Both | Actual data payload (Socket.IO rides here) |
| `upgrade` | 5 | Client → Server | Signals the switch to the new transport |
| `noop` | 6 | Server → Client | Forces a poll cycle; used during upgrade |

Every piece of data you send via `socket.emit("hello", "world")` becomes an Engine.IO `message` (type `4`) wrapping a Socket.IO `EVENT` (type `2`), producing the frame `42["hello","world"]` — the `4` is Engine.IO, the `2` is Socket.IO. This is why you see `42...` everywhere in WebSocket frame inspectors.

### Phase 2: Long-polling in action

While on the polling transport, the client maintains *two* concurrent HTTP requests at all times:

1. **A long-poll GET** — held open by the server until data arrives (or until `pingTimeout` elapses with nothing). When the server has data, it writes it into this response and closes it, and the client immediately opens a new one.
2. **A POST** — used when the client has data to send to the server. The payload is the Engine.IO packet bytes.

This asymmetry (GET for server→client, POST for client→server) is the defining characteristic of HTTP long-polling. It works through proxies that buffer responses because the server controls when it flushes. It is slower than WebSocket — each message requires a full HTTP round-trip — but it is extraordinarily compatible.

### Phase 3: The upgrade to WebSocket

Once the polling channel is established and the server has advertised WebSocket in the `upgrades` list, the client begins the upgrade sequence. This is a careful, five-step handshake designed to ensure the WebSocket connection is healthy *before* abandoning the working polling channel:

```
CLIENT                                              SERVER
  │                                                   │
  │  GET /socket.io/?EIO=4&transport=websocket&sid=…  │
  │ ─────────────────────────────────────────────────►│
  │◄─────────────────────────────────────────────────┤
  │             HTTP 101 Switching Protocols          │  ← WebSocket upgrade
  │                                                   │
  │  ──── WebSocket frame: "2probe" ────────────────► │  ← Engine.IO ping w/ payload "probe"
  │◄──── WebSocket frame: "3probe" ─────────────────  │  ← Engine.IO pong w/ payload "probe"
  │                                                   │
  │  ──── WebSocket frame: "5" ─────────────────────► │  ← Engine.IO "upgrade" packet
  │                                                   │
  │             [polling transport closed]            │
  │             [WebSocket is now primary]            │
```

Steps in detail:

1. **Open WebSocket alongside polling.** The client opens a new WebSocket connection to the *same endpoint*, passing the existing `sid`. The server sees this as a potential upgrade for an already-established session, not a new connection.

2. **Probe ping/pong.** The client sends a ping packet with the literal payload `probe` — this is `2probe` in wire format (type digit `2` + payload `probe`). The server responds with `3probe`. This round-trip proves the WebSocket channel is bidirectional and passes through any intermediaries cleanly.

3. **Pause polling.** Once the probe succeeds, the client pauses the long-polling transport. It waits for any in-flight poll response to drain, then puts the polling transport in read-only mode. No new POSTs are sent.

4. **Send upgrade packet.** The client sends the Engine.IO `upgrade` packet — just the digit `5` — over WebSocket. This tells the server: "drop the polling transport, we're on WebSocket now."

5. **Server sends noop.** The server sends a `noop` packet (type `6`) over the old polling channel to flush any pending poll. The polling connection closes. WebSocket takes over.

If the WebSocket probe fails — say, the server is reachable but a reverse proxy drops the `Upgrade` header — the client simply discards the WebSocket attempt, the polling transport resumes, and the application continues working. The fallback is automatic and silent.

### Phase 4: Heartbeats on WebSocket

Once on WebSocket, the heartbeat mechanism changes slightly. In Engine.IO v4 (used by Socket.IO v4), the server sends a ping (type `2`, no payload) at every `pingInterval`. The client must respond with a pong (type `3`) within `pingTimeout` milliseconds. If the server receives no pong, it closes the connection. If the client sends no ping receipt within `pingInterval + pingTimeout`, it closes from its end too.

You will see these heartbeat frames in your DevTools WebSocket inspector as single-digit frames: `2` and `3`, arriving roughly every 25 seconds by default. They are Engine.IO frames, not application data.

### Why the framing makes Socket.IO incompatible with bare WebSocket

A raw `ws://` server expects standard WebSocket frames containing whatever you put in them — typically JSON or binary, with your own meaning. A Socket.IO client connecting to a raw WebSocket server will first send `2probe` (an Engine.IO ping probe) as its first WebSocket frame. A raw server has no idea what to do with this and will either ignore it or close the connection.

Conversely, pointing a raw WebSocket client at a Socket.IO server will confuse the server because it expects the handshake + probe sequence that proves Engine.IO compliance.

The practical consequence: you cannot mix Socket.IO clients with raw WebSocket servers, or vice versa, even if you disable the polling fallback (`transports: ["websocket"]`). The framing mismatch is at the protocol level, not the transport level. The official docs are explicit: "Socket.IO is NOT a WebSocket implementation."

The `EIO=4` query parameter is the signal. A Socket.IO server that sees a connection without `EIO=4` (or with a version it doesn't recognize) will reject it with a 400 response.

---

## The workflow (copy this)

You need a running Socket.IO server and client to do this. The minimal setup is two files.

**Step 1 — Install dependencies**

```bash
mkdir eio-trace && cd eio-trace
npm init -y
npm install socket.io express
```

**Step 2 — Create `server.js`**

```javascript
const express = require("express");
const { createServer } = require("http");
const { Server } = require("socket.io");

const app = express();
const httpServer = createServer(app);
const io = new Server(httpServer, {
  // Leave transports at default ["polling", "websocket"]
  // so we can watch the upgrade happen
});

app.get("/", (req, res) => {
  res.sendFile(__dirname + "/client.html");
});

io.on("connection", (socket) => {
  const initialTransport = socket.conn.transport.name;
  console.log(`[connect] sid=${socket.id} transport=${initialTransport}`);

  socket.conn.once("upgrade", () => {
    const upgradedTransport = socket.conn.transport.name;
    console.log(`[upgrade] sid=${socket.id} transport=${upgradedTransport}`);
  });

  socket.conn.on("packet", ({ type, data }) => {
    // Log Engine.IO packet events (not Socket.IO events)
    // type will be "ping", "pong", "message", etc.
    if (type !== "message") {
      console.log(`[eio-packet] type=${type} data=${data ?? ""}`);
    }
  });

  socket.on("hello", (msg) => {
    console.log(`[event] hello: ${msg}`);
    socket.emit("reply", `echo: ${msg}`);
  });

  socket.on("disconnect", (reason) => {
    console.log(`[disconnect] sid=${socket.id} reason=${reason}`);
  });
});

httpServer.listen(3000, () => {
  console.log("Server running at http://localhost:3000");
});
```

**Step 3 — Create `client.html`**

```html
<!DOCTYPE html>
<html>
<head><title>EIO Trace</title></head>
<body>
<script src="/socket.io/socket.io.js"></script>
<script>
  const socket = io();

  socket.on("connect", () => {
    console.log("[connect] transport:", socket.io.engine.transport.name);
    socket.emit("hello", "world");
  });

  socket.io.engine.on("upgrade", (transport) => {
    console.log("[upgrade] transport:", transport.name);
  });

  socket.on("reply", (msg) => {
    console.log("[reply]", msg);
  });
</script>
</body>
</html>
```

**Step 4 — Run and open DevTools**

```bash
node server.js
```

Open `http://localhost:3000` in Chrome or Firefox. Open DevTools → **Network** tab.

**Step 5 — Filter and read the polling requests**

In the Network filter bar, type `socket.io`. You will see HTTP requests. Click the first one — it is the handshake `GET` request with `transport=polling`. Look at:

- **Request URL**: note `EIO=4&transport=polling&t=...`
- **Response body**: should be `0{"sid":"...","upgrades":["websocket"],...}` — that leading `0` is the Engine.IO `open` packet type.

Look for subsequent short-lived GETs (the long polls) and POSTs (client→server data).

**Step 6 — Find and read the WebSocket frames**

In the Network tab, switch the filter type to **WS** (WebSocket). You should see one WebSocket connection appear. Click it, then click the **Messages** (Chrome) or **Frames** (Firefox) tab.

You should see, in order:

| Frame | Direction | Meaning |
|-------|-----------|---------|
| `2probe` | ↑ Client sends | Engine.IO ping probe |
| `3probe` | ↓ Server sends | Engine.IO pong probe (upgrade confirmed) |
| `5` | ↑ Client sends | Engine.IO upgrade packet (switch complete) |
| `40` | ↓ Server sends | Socket.IO CONNECT for default namespace |
| `42["hello","world"]` | ↑ Client sends | Socket.IO EVENT |
| `42["reply","echo: world"]` | ↓ Server sends | Socket.IO EVENT |
| `2` | ↓ Server sends | Engine.IO ping heartbeat |
| `3` | ↑ Client sends | Engine.IO pong response |

**Step 7 — Verify server logs**

Your server console should print:

```
[connect] sid=<id> transport=polling
[upgrade] sid=<id> transport=websocket
[eio-packet] type=ping data=
[eio-packet] type=pong data=
```

The `[connect]` line logging `polling` before the `[upgrade]` line proves the polling-first sequence.

**Step 8 — Observe a polling-only connection (optional)**

To watch a connection that never upgrades, change the client script to:

```javascript
const socket = io({ transports: ["polling"] });
```

Reload. The WS tab in DevTools will be empty. All traffic flows through the HTTP requests. Events still work. This is the fallback path working correctly.

---

## Produce the artifact

Fill in this trace template from your own DevTools capture. This is the deliverable for this rung — being able to read and label a real trace, not a diagram someone else drew.

```
=== Engine.IO Trace: [DATE] [URL] ===

--- Phase 1: HTTP Handshake ---
Request:  GET /socket.io/?EIO=4&transport=polling&t=_____
Response: 0{"sid":"_____","upgrades":[_____],"pingInterval":_____,"pingTimeout":_____}
          │
          └─ Packet type "0" = open
             sid assigned: _____
             upgrade options: _____
             heartbeat interval: _____ ms
             heartbeat timeout: _____ ms

--- Phase 2: Long-polling active ---
GET  /socket.io/?EIO=4&transport=polling&sid=_____   ← held open waiting for server data
POST /socket.io/?EIO=4&transport=polling&sid=_____   ← client→server data (if any)

Number of polling round-trips before upgrade: _____

--- Phase 3: WebSocket upgrade sequence ---
WS OPEN: GET /socket.io/?EIO=4&transport=websocket&sid=_____
         HTTP 101 Switching Protocols

Frame 1: direction=↑  content="2probe"   meaning: Engine.IO ping probe
Frame 2: direction=↓  content="3probe"   meaning: Engine.IO pong probe (upgrade confirmed)
Frame 3: direction=↑  content="5"        meaning: Engine.IO upgrade packet

--- Phase 4: WebSocket in use ---
First application frame after upgrade:
  direction=___  content=_____  decoded meaning: _____

First heartbeat observed:
  direction=↓  content="2"   meaning: Engine.IO ping
  direction=↑  content="3"   meaning: Engine.IO pong
  Approximate interval between pings: _____ seconds

--- Analysis ---
Did the upgrade succeed?  YES / NO
If NO, what evidence in the trace shows why?  _____

Could this app function on polling alone?  YES / NO
Why?  _____

What would a bare ws:// client see if it connected to this server?
_____
```

---

## Pitfalls

### "My connection stays on polling forever and I don't know why"

This is almost always a proxy or load balancer issue. The HTTP `Upgrade` header required to switch to WebSocket is stripped or rejected. Check:

- Nginx config: you need `proxy_http_version 1.1; proxy_set_header Upgrade $http_upgrade; proxy_set_header Connection "upgrade";`
- AWS ALB: WebSocket support requires the listener to be configured for it.
- Corporate proxies: many inspect traffic and drop upgrade headers.

The fix for your application is: don't panic. Polling works. If you need WebSocket for latency reasons, fix the infrastructure. If you just need realtime, polling suffices.

**How to diagnose it:** If the WS tab in DevTools is empty and the HTTP requests keep firing, you're on polling. Check the `upgrades` field in the handshake response — if it's `[]`, the server has already decided WebSocket won't work.

---

### "Socket.IO client won't connect to my existing WebSocket server"

You cannot point a Socket.IO client at a plain WebSocket server. The client sends `2probe` as its first WebSocket frame; a non-Engine.IO server won't understand it and will close or ignore the connection.

You have two options:
1. Run a Socket.IO server alongside your WebSocket server on a different path.
2. Use a raw WebSocket client (`new WebSocket(url)`) if you control the protocol on both ends.

---

### "The connection drops every 25 seconds"

You're seeing heartbeat timeouts. The server is sending ping frames (type `2`) and not getting pong responses back. Common causes:

- A proxy is buffering WebSocket frames and the pong arrives too late.
- The client tab was backgrounded and the browser throttled JavaScript timers, delaying the pong.
- The `pingTimeout` is set too short for a high-latency network.

Fix by increasing `pingTimeout` on the server:

```javascript
const io = new Server(httpServer, {
  pingInterval: 25000,
  pingTimeout: 30000, // give clients more time to respond
});
```

For backgrounded tabs, this is expected browser behavior. The connection will reconnect (covered in L07).

---

### "I see `42[...]` in the frames — what is `42`?"

Two digits, two protocol layers:

- `4` = Engine.IO packet type `message` (this frame carries application data)
- `2` = Socket.IO packet type `EVENT`

So `42["hello","world"]` means: "Engine.IO message containing a Socket.IO EVENT with arguments `["hello","world"]`." Once you see this, the layering becomes obvious in every trace.

---

### "I disabled polling with `transports: ['websocket']` — is that better?"

Depends on what you optimize for. Skipping polling means:

- **Faster connection establishment** — no polling handshake round-trip first.
- **Lower compatibility** — if WebSocket fails (proxy, firewall), the connection fails completely. No fallback.
- **Sticky session complexity** — skipping polling eliminates one reason to need sticky sessions, but WebSocket still requires them in a multi-node cluster (see L08).

For public-facing apps where you can't control every network path, keep the default. For internal apps behind a known WebSocket-friendly infrastructure, disabling polling is a reasonable tradeoff.

---

### "Engine.IO protocol version mismatch"

If you see a 400 response to the handshake with the body `{"code":5,"message":"Unsupported protocol version"}`, a client is connecting with a different `EIO=` version than the server expects. Socket.IO v4 uses Engine.IO v4 (`EIO=4`). Socket.IO v2/v3 used Engine.IO v3 (`EIO=3`). You cannot mix them. Check that client and server Socket.IO versions are compatible — consult the [official compatibility table](https://socket.io/docs/v4/migrating-from-3-x-to-4-0/) when migrating.

---

## Terms used

- **Engine.IO** — The transport abstraction library underneath Socket.IO. It owns the connection lifecycle: handshake, transport negotiation, upgrade, heartbeat, and framing. Socket.IO is built on top of it.

- **Transport** — A concrete network mechanism that Engine.IO can use to carry packets. Current transports: `polling` (HTTP long-polling) and `websocket`. `webtransport` is an experimental third option in newer versions.

- **HTTP long-polling** — A request pattern where the client sends a GET request and the server holds it open until it has data to send (or a timeout occurs), then responds, and the client immediately opens a new request. Simulates server push using standard HTTP.

- **Session ID (sid)** — A server-assigned identifier returned in the `open` handshake packet. All subsequent HTTP requests and the WebSocket connection include this `sid` so the server can correlate them as one logical session.

- **EIO** — The Engine.IO protocol version query parameter (e.g., `EIO=4`). Server and client must agree on this value or the handshake is rejected.

- **open packet (type 0)** — The first packet sent by the server after a connection is initiated. Contains `sid`, `upgrades`, `pingInterval`, `pingTimeout`, and `maxPayload`.

- **ping packet (type 2)** — Sent by the server periodically to verify the connection is still alive. The client must respond with a pong within `pingTimeout` ms.

- **pong packet (type 3)** — Sent by the client in response to a server ping, and also as the response to `2probe` during the upgrade sequence.

- **message packet (type 4)** — Carries actual application data. Everything you send via `socket.emit()` becomes the payload of a type-4 packet.

- **upgrade packet (type 5)** — Sent by the client over the new (WebSocket) transport to signal that the old (polling) transport should be dropped. Completes the transport switch.

- **noop packet (type 6)** — A no-operation packet sent by the server over the old transport during upgrade to flush any pending long poll and allow the transport to close cleanly.

- **Upgrade probe** — The `2probe` / `3probe` exchange that validates the new WebSocket channel before committing to it. If the probe fails, the client falls back to polling silently.

- **pingInterval** — Milliseconds between server-initiated heartbeat pings. Default is 25000 ms (25 seconds); check current defaults in the docs as they can change.

- **pingTimeout** — Milliseconds the server waits for a pong after sending a ping before declaring the connection dead. Default is 20000 ms; check current docs.

- **HTTP 101 Switching Protocols** — The HTTP response code that confirms a successful WebSocket upgrade. The connection transitions from HTTP to the WebSocket protocol at this point.

- **Socket.IO protocol** — The protocol layer above Engine.IO that adds named events, namespace multiplexing, and acknowledgements. A Socket.IO `EVENT` packet is type `2` inside Socket.IO — distinct from the Engine.IO type `2` (ping).

- **`42[...]` frame** — The most common WebSocket frame in a Socket.IO connection: `4` = Engine.IO message, `2` = Socket.IO EVENT, followed by a JSON array of the event name and arguments.

---

## Going deeper

**Read next:**
- [The Engine.IO protocol spec](https://socket.io/docs/v4/engine-io-protocol/) — the canonical reference for every packet type and transport transition rule. Read it once with a DevTools trace open beside it and everything clicks.
- [The Socket.IO protocol spec](https://socket.io/docs/v4/socket-io-protocol/) — the layer above: how named events, namespaces, and acks are encoded inside Engine.IO message packets.

**Practice:**
- Capture a polling-only trace (force `transports: ["polling"]`) and a WebSocket trace side by side. Count how many HTTP round-trips the polling trace needs for the same number of messages as the WebSocket trace. Feel the cost of polling concretely.
- Find a WebSocket connection that never upgraded (use `transports: ["polling"]` permanently) and confirm that events work correctly end-to-end. Internalize the fallback guarantee.

**Bridge to L05:**

Now that you've seen what Engine.IO buys — polling fallback, transport negotiation, heartbeat, framing — you're ready to ask a harder question: *is it worth it?* L05 forces you to price the abstraction by reimplementing what Socket.IO gives you on a raw WebSocket, and making a defensible judgment about when to use each. The Engine.IO handshake you just traced is exactly what you'd have to build yourself if you chose raw WebSocket — and that cost is the core of the tradeoff.
