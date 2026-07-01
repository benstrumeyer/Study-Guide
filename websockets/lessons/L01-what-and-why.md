# What a WebSocket Actually Is
> **The phone line left off the hook**: HTTP makes you knock every time; a WebSocket leaves the door open so either side can speak at any moment.

**Tier:** Beginner  ·  **Lesson handle:** Open a browser DevTools console, connect to `wss://echo.websocket.org`, send a message, and read it back — then explain in plain English why polling would have been worse.

---

## Intuition

Picture two people trying to have a conversation through a mail slot in a door.

Every time Person A wants to say something, they write a note, push it through the slot, and wait. Person B reads it, writes a reply, pushes it back. Person A can only hear a response after they've sent a note. If Person B urgently needs to say something — say, the building is on fire — they have to wait until Person A happens to push another note first.

That is HTTP. Every exchange is initiated by the client (Person A). The server (Person B) can only respond; it can never initiate. And each exchange requires the full ritual of opening the slot, passing papers back and forth, and closing it again.

Now imagine instead that A and B pick up a telephone and stay on the line. Either party can speak at any moment. When the fire alarm goes off, B says so immediately, without waiting for A to ask "is everything okay?" The line is open. The channel is symmetric. There is no artificial waiting.

That is a WebSocket.

The WebSocket protocol establishes a persistent, full-duplex communication channel between a client and a server over a single TCP connection. Once open, either end can send data to the other at any time without waiting to be asked. The connection stays alive until one side deliberately closes it — or until the network severs it.

This sounds almost obvious once stated plainly, but it represents a fundamental departure from how HTTP was designed. HTTP was built for the document web: you ask for a page, you get a page. That model is elegant for browsing but deeply awkward for anything that needs real-time, bidirectional data flow.

---

## What's Actually Happening

### HTTP's knock-and-wait model

Every HTTP transaction follows the same pattern:

1. The client opens a TCP connection (or reuses one from a connection pool).
2. The client sends a request: a method, a URL, headers, and optionally a body.
3. The server sends a response: a status code, headers, and a body.
4. The transaction is over. The server forgets about the client.

HTTP/1.1 introduced persistent connections (`Connection: keep-alive`) so the TCP socket could be reused across multiple request/response cycles. HTTP/2 added multiplexing so multiple requests could be in-flight on one connection simultaneously. But the fundamental model is still the same: **the client asks; the server answers**. The server has no mechanism to push data to the client unless the client has first asked for it.

This works beautifully when you're loading a web page. It becomes a liability when you're building a live chat app, a collaborative document editor, or a multiplayer game — anything where the server needs to push state changes to connected clients as they happen.

### The workarounds and why they fall short

Before WebSockets were standardized, developers invented several hacks to simulate server-push over HTTP:

**Short polling.** The client sends a request every N seconds asking "anything new?" The server responds immediately, usually with either new data or an empty body. Simple, but wasteful: most polls return nothing, yet still pay the full HTTP overhead of headers, connection negotiation, and server-side processing. At high polling frequencies, you burn bandwidth and server capacity for noise. At low frequencies, you introduce visible latency.

**Long polling.** The client sends a request, but instead of responding immediately, the server holds the connection open until it has something to say (or until a timeout fires). When an event arrives, the server responds and the client immediately opens another long-poll request. This approaches real-time behavior but creates its own problems: it's complex to implement correctly, each "push" still requires the full HTTP round-trip overhead to restart, and under load you can exhaust your server's connection-handling capacity with threads or file descriptors just sitting idle, waiting.

**HTTP streaming / chunked transfer.** The server sends a chunked response and never closes the body, streaming events as newline-delimited chunks. This is the basis for Server-Sent Events (SSE). It works for server-to-client push, but the channel is still one-directional — the client cannot send data back over the same connection.

None of these approaches give you a genuine two-way pipe. They are all approximations with real costs.

### What a WebSocket actually is at the protocol level

A WebSocket connection begins as a perfectly ordinary HTTP/1.1 request. The client sends a special `Upgrade` header indicating it wants to switch protocols. If the server supports WebSockets, it responds with HTTP `101 Switching Protocols`. From that moment forward, the TCP connection is no longer carrying HTTP traffic — it carries the WebSocket framing protocol instead.

This design choice was intentional and clever: by piggybacking the initial handshake onto HTTP, WebSockets can traverse firewalls and proxies that only open ports 80 and 443. The connection looks like HTTP until the upgrade completes, at which point the wire carries a much lighter framing format.

The WebSocket framing format (specified in RFC 6455, published by the IETF in 2011 and still current) is deliberately minimal. A frame has:

- A small fixed header (as few as 2 bytes for tiny frames)
- An opcode indicating the frame type (text, binary, ping, pong, close)
- A length field
- An optional masking key (required for frames sent from client to server, explained in Rung 4)
- The payload

Compare that to an HTTP request, which always carries hundreds of bytes of headers even for a tiny payload. For applications that send many small messages frequently — a game sending player positions 30 times per second, a chat app delivering keystrokes — this overhead difference is real and significant.

### URI schemes: ws:// and wss://

WebSocket connections use their own URI schemes:

- `ws://` — unencrypted WebSocket over plain TCP, analogous to `http://`
- `wss://` — WebSocket over TLS, analogous to `https://`

In practice, **always use `wss://`** for anything that leaves your local machine. Browsers increasingly refuse to allow `ws://` connections from pages loaded over `https://` (mixed content restrictions). More importantly, `ws://` traffic is readable by anyone on the network path. Credentials, messages, and any application data are all in the clear.

A `wss://` URL on the standard HTTPS port (443) is indistinguishable from regular TLS traffic to any firewall or proxy that does not do deep packet inspection. This is one reason WebSockets survive in most corporate network environments where exotic protocols get blocked.

### The four vocabulary terms that matter

**Client.** The party that initiates the connection. In a browser context this is JavaScript running in a tab; in a server-to-server context it is the connecting process. The client is always the one that sends the HTTP upgrade request.

**Server.** The party that accepts the connection. It listens for incoming upgrade requests, validates them, and if it accepts, maintains state for each open connection. A single server can hold thousands of simultaneous WebSocket connections.

**Frame.** The smallest unit of data transmission in the WebSocket protocol. A single message may be split across multiple frames (fragmentation), or it may fit in one. You generally do not deal with frames directly when using a browser or a high-level library — those handle fragmentation for you.

**Message.** The logical unit of data your application code works with. A message is one or more frames assembled into a complete unit. When your `onmessage` event fires in the browser, you receive a complete message, not a raw frame. Messages can carry either UTF-8 text or raw binary data (ArrayBuffer or Blob in the browser).

---

## The Workflow (copy this)

The following steps require only a modern browser — no installation, no server to run. The public echo server at `wss://echo.websocket.org` (maintained by Ably) will reflect every message you send straight back to you.

**1. Open DevTools.**  
In Chrome, Firefox, or Edge: press `F12` (or `Cmd+Option+I` on macOS). Click the **Console** tab. You have a full JavaScript REPL.

**2. Open a connection.**

```javascript
const ws = new WebSocket('wss://echo.websocket.org');
```

The `WebSocket` constructor is built into every modern browser. No import needed. This line immediately initiates the HTTP upgrade handshake. The connection is not open yet — that happens asynchronously.

**3. Register event handlers before the connection opens.**

```javascript
ws.onopen = (event) => {
  console.log('Connection open. readyState:', ws.readyState);
  // readyState 1 === OPEN
};

ws.onmessage = (event) => {
  console.log('Message received:', event.data);
};

ws.onerror = (event) => {
  console.error('WebSocket error:', event);
};

ws.onclose = (event) => {
  console.log('Connection closed. Code:', event.code, 'Reason:', event.reason, 'Clean:', event.wasClean);
};
```

Register these before the connection opens to avoid a race condition. The `onopen` callback fires once the upgrade handshake completes and the connection is in the OPEN state.

**4. Send a message.**  
Type this in the console after `onopen` fires (or paste everything at once and watch `onopen` fire then send automatically):

```javascript
ws.onopen = (event) => {
  console.log('Connection open. readyState:', ws.readyState);
  ws.send('Hello, WebSocket!');
};
```

`ws.send()` accepts a string, an `ArrayBuffer`, a `Blob`, or an `ArrayBufferView`. Here we send a plain string.

**5. Observe the echo.**  
The `onmessage` handler fires and prints:

```
Message received: Hello, WebSocket!
```

The server received your message and sent it straight back. The round-trip happened over the already-open connection — no new HTTP request, no headers sent with the message, no waiting.

**6. Inspect the Network tab.**  
In DevTools, switch to the **Network** tab. Filter by "WS" (the WebSocket filter). Click the connection to `echo.websocket.org`. You'll see:

- The initial HTTP request with status `101 Switching Protocols`
- A **Messages** sub-tab showing each frame sent and received, timestamped to the millisecond, with arrows indicating direction

This view is your primary debugging tool for WebSocket traffic in the browser. Spend a moment here — it demystifies the protocol considerably.

**7. Close cleanly.**

```javascript
ws.close(1000, 'Done experimenting');
```

The `close()` method initiates the WebSocket closing handshake. Code `1000` means normal closure. The `onclose` handler fires with `event.wasClean === true`.

---

## Produce the Artifact

After completing the workflow above, write a short explanation (3–5 sentences) in plain English answering: **"Why would polling have been worse here?"**

Use this template and fill in the blanks from your own observations:

---

**My Echo Test — Why Polling Would Have Been Worse**

When I sent `"Hello, WebSocket!"` over `wss://echo.websocket.org`, the reply arrived in approximately **___ms** (check the DevTools timestamp delta between your sent frame and the received echo).

If I had used polling instead, my client would have needed to send an HTTP GET request to a hypothetical `/check-for-messages` endpoint on some interval — say, every **___ms**. The server would respond with either new data or an empty body. Each such request would carry approximately **___bytes** of HTTP headers even for an empty response (open the Network tab on a regular HTTP request to see this — it is typically 300–800 bytes of headers before any payload).

With polling at a 500ms interval, I would have introduced up to **500ms of latency** on any server-initiated message (the worst case being a message arriving just after a poll). With WebSockets, messages arrive as soon as the server sends them — latency is bounded only by network round-trip time.

Additionally, polling at 500ms means **120 HTTP requests per minute per client** regardless of whether anything has changed. With WebSockets, the server sends data only when there is data to send — idle connections consume almost no bandwidth and minimal server CPU.

**Conclusion:** Polling trades simplicity of implementation for higher latency, higher bandwidth overhead, and higher server load. WebSockets are the correct tool when you need low-latency bidirectional communication or server-initiated push.

---

## Pitfalls

### 1. Sending before the connection is open

**Mistake:**
```javascript
const ws = new WebSocket('wss://echo.websocket.org');
ws.send('immediate message'); // throws InvalidStateError
```

The constructor returns immediately but the connection is not open until `onopen` fires. Calling `send()` before that throws `InvalidStateError: Still in CONNECTING state`.

**Fix:** Always put your initial `send()` calls inside the `onopen` handler, or check `ws.readyState === WebSocket.OPEN` before sending.

---

### 2. Ignoring `onerror` and `onclose`

**Mistake:** Registering only `onmessage` and assuming the connection will stay up forever.

**Fix:** Always register both `onerror` and `onclose`. The `onclose` event's `event.code` and `event.wasClean` tell you whether the connection ended normally or was severed unexpectedly. You need this information to decide whether to reconnect. We cover reconnection strategy in Rung 9.

---

### 3. Using `ws://` in production (or over HTTPS pages)

**Mistake:** Connecting to an unencrypted `ws://` endpoint from a page served over `https://`.

**Fix:** Use `wss://` everywhere except `localhost` development. Browsers will block mixed-content WebSocket connections. Beyond the browser enforcement, `ws://` exposes all traffic on the network in plaintext.

---

### 4. Treating WebSocket as the answer to every real-time problem

**Mistake:** Reaching for WebSockets because "I need real-time updates."

**Fix:** Ask first: does the server need to push to the client, or does the client only need to receive a stream of server-initiated events? If it's purely server-to-client (a stock ticker, a log tail, a notification feed), Server-Sent Events (SSE) may be simpler, more resilient to proxy/firewall issues, and natively reconnectable. WebSockets make the most sense when you genuinely need bidirectional communication — the client sends data back to the server frequently over the same connection. We examine this tradeoff in depth in Rung 6.

---

### 5. Assuming `onmessage` delivers atomic application-level messages only

**Mistake:** Assuming every `onmessage` event is exactly one JSON object / one command.

**Fix:** At the browser API level, `onmessage` does fire once per complete WebSocket message, and the browser handles frame reassembly for you. But your application protocol is your responsibility. If your server sometimes sends multiple logical commands concatenated in one message, or splits a large payload across multiple messages, you need to handle that in your application layer. Define a message envelope (e.g., `{ "type": "...", "payload": {...} }`) and parse it explicitly.

---

### 6. Forgetting that WebSocket connections are stateful and per-node

**Mistake:** Assuming a WebSocket server is as horizontally scalable as a stateless HTTP API.

**Fix:** Each WebSocket connection is a persistent, stateful socket on a specific server process. If you add a second server node, a client connected to node A cannot receive a message pushed from node B without a backplane or shared state layer. This is a real architectural constraint. It is not a reason to avoid WebSockets — it is a reason to plan for it. Rungs 9 and 10 cover this in detail.

---

## Terms Used

- **HTTP request/response cycle** — The fundamental HTTP transaction: client sends a request, server sends exactly one response, transaction ends. The server cannot initiate communication.

- **Full-duplex** — A communication channel where both parties can send data simultaneously and independently, in both directions at the same time. Contrast with half-duplex (walkie-talkie: one side at a time) or simplex (one direction only).

- **TCP connection** — A reliable, ordered, byte-stream connection between two endpoints at the transport layer. WebSockets ride on top of TCP. TCP guarantees delivery and ordering; WebSockets inherit these properties.

- **WebSocket** — A protocol (RFC 6455) and browser API providing a persistent, full-duplex communication channel initiated via an HTTP upgrade handshake.

- **HTTP Upgrade** — An HTTP/1.1 mechanism (`Upgrade: websocket` request header, `101 Switching Protocols` response) that hands a TCP connection off from HTTP to another protocol — in this case, WebSocket framing.

- **`ws://`** — The URI scheme for unencrypted WebSocket connections. Analogous to `http://`. Avoid in production.

- **`wss://`** — The URI scheme for WebSocket connections over TLS. Analogous to `https://`. Use everywhere except local development.

- **Client** — The party that initiates the WebSocket connection by sending the HTTP upgrade request. In a browser, this is JavaScript code.

- **Server** — The party that accepts and holds the WebSocket connection. Responsible for routing messages, maintaining per-connection state, and sending push events.

- **Frame** — The smallest unit of data on the WebSocket wire. The protocol defines several frame types: text data, binary data, ping, pong, and close. Your application code typically works at the message level, not the frame level.

- **Message** — The logical unit your application code sees. One message is one or more frames assembled together. The browser's `WebSocket` API delivers complete messages in `onmessage` events.

- **`readyState`** — A property on the browser `WebSocket` object indicating the connection's current state: `0` = CONNECTING, `1` = OPEN, `2` = CLOSING, `3` = CLOSED.

- **Short polling** — A client repeatedly sends HTTP requests on a fixed timer to check for new data. Simple but wasteful.

- **Long polling** — The client sends an HTTP request; the server holds it open until data is available, then responds and the client immediately re-polls. Approaches real-time but at high operational cost.

- **Server-Sent Events (SSE)** — A browser API for receiving a server-initiated stream of events over a persistent HTTP connection. One-directional (server to client only). A viable alternative to WebSockets for push-only use cases.

- **Echo server** — A server that sends back whatever you send it, unchanged. Useful for testing client code in isolation without implementing server logic.

- **`onopen`** — The `WebSocket` event that fires when the connection transitions to the OPEN state and is ready to send and receive messages.

- **`onmessage`** — The `WebSocket` event that fires when a complete message has been received from the server. `event.data` contains the message payload (string, ArrayBuffer, or Blob).

- **`onclose`** — The `WebSocket` event that fires when the connection closes. `event.code` is a numeric close code (1000 = normal, others indicate errors). `event.wasClean` is `true` if the closing handshake completed properly.

- **`onerror`** — The `WebSocket` event that fires when a connection error occurs. Always followed by `onclose`.

---

## Going Deeper

**What to read next:**

- [RFC 6455 — The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455): Skim Section 1 (Introduction) and Section 5 (Data Framing) to see exactly what the spec says. You don't need to internalize the full RFC at this point — reading the Introduction alone will solidify your mental model considerably.

- [MDN — Writing WebSocket client applications](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_client_applications): The canonical reference for the browser `WebSocket` API. Bookmark this; you will return to it.

- [Ably's echo server](https://websocket.org/tools/websocket-echo-server/): The public echo server you used above. Ably publishes good content on WebSocket operational concerns — worth browsing.

**Practice exercise:** Modify your DevTools experiment to send ten messages in a loop inside `onopen`, then log each echo with its index. Notice that they arrive in order — WebSocket over TCP guarantees ordered delivery. Then try sending a JavaScript object: `ws.send({key: 'value'})` — what happens? Why? (Hint: `send()` calls `.toString()` on non-string, non-binary arguments.) This foreshadows why you will always `JSON.stringify()` before sending.

**Bridge to Rung 2:** You have now seen the `WebSocket` object fire four events (`onopen`, `onmessage`, `onerror`, `onclose`) and transition through four states (CONNECTING → OPEN → CLOSING → CLOSED). In **Rung 2 — Driving the Client API and Connection Lifecycle**, you will own that state machine completely: handling reconnection after abnormal closes, distinguishing clean closes from network failures, and building the lifecycle wrapper that every real application needs beneath its feature code.
