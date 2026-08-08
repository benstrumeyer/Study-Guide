# Heartbeats, Close Handshakes, and permessage-deflate

> **Maintenance machinery**: Keep long-lived connections honest — detect dead peers TCP can't see, close cleanly with meaning, and decide when compression is a bargain versus a liability.

**Tier:** Intermediate  ·  **Lesson handle:** Add a server-side heartbeat that pings idle clients and terminates those that miss N pongs, then enable permessage-deflate and measure payload size vs CPU on a representative message mix.

---

## Intuition

Imagine you are managing a call center with hundreds of phone lines permanently connected to customers. You cannot hear the customers breathing. Some of them have quietly hung up — their phone is physically on the hook — but you have no dial tone, no busy signal, no indication. The line just sits there, silently occupying a socket descriptor, a thread, a slot in your routing table.

Now imagine a second problem: some of those customers want to end the conversation politely, while others are going to vanish mid-sentence. You need to know the difference, because "polite goodbye" means you can archive the session cleanly, while "vanished mid-sentence" means you may need to hold their place in the queue.

A third problem: the calls themselves are expensive per minute, so you want to compress the audio. But compressing audio that contains passwords read aloud introduces a new risk — an eavesdropper can probe what was said by observing how much the compressed audio shrinks.

All three problems have precise protocol-level solutions:

1. **Ping/pong heartbeats** for dead peer detection
2. **The bidirectional close handshake** with standardized close codes
3. **permessage-deflate** (RFC 7692) with its tradeoffs around context takeover, CPU overhead, and CRIME/BREACH-style side channels

This lesson covers all three. They are the maintenance layer — not glamorous, but the difference between a WebSocket server that stays healthy for weeks and one that quietly rots.

---

## What's actually happening

### Why TCP keepalive does not save you

You might assume that if a connection dies, TCP will tell you. TCP does have a keepalive mechanism, but it has three problems in the WebSocket context:

**Probe delay is massive by default.** TCP keepalive defaults to sending the first probe after the connection has been idle for roughly 2 hours (the `tcp_keepalive_time` kernel parameter on Linux). Most WebSocket servers sit behind a reverse proxy (nginx, HAProxy, an AWS load balancer, Cloudflare). Those intermediaries kill idle connections on their own shorter timers — often between 60 seconds and a few minutes. The proxy kills the connection at the network level, but it sends no FIN or RST to your application. The OS never learns the connection is gone. TCP keepalive never fires because the connection looks alive to it; the proxy simply stops forwarding.

**The resulting state is called a half-open connection.** One side (typically the server) believes the socket is connected. The other side (the proxy or the end client) has discarded its state. Any data you try to send into a half-open connection will eventually fail, but until you write to it, the socket descriptor lingers indefinitely — consuming memory, file descriptors, and routing state.

**TCP keepalive is a kernel concern, not an application concern.** You cannot configure it from JavaScript. Even in server-side code, it operates below the WebSocket protocol layer. It cannot distinguish between "peer is alive but idle" and "peer's network interface died."

The only reliable solution is application-level liveness probing: send a frame, expect a response, and treat silence as death.

### Ping and pong: the protocol's built-in heartbeat

RFC 6455 defines two control frame types explicitly for liveness checking: **ping** (opcode `0x9`) and **pong** (opcode `0xA`).

The rules are:
- Either endpoint (client or server) can send a ping at any time.
- Upon receiving a ping, the receiving endpoint **must** send a pong as its next available opportunity, even if the application layer is busy.
- A pong may carry the same application data payload as the ping it responds to (the spec calls this the "echo" behavior), or it may carry no payload.
- An endpoint may send an **unsolicited pong** — a pong with no prior ping — as a one-way liveness signal. The peer is not required to respond.
- Pong frames can interleave fragmented message sequences. This is intentional: a control frame (opcode `0x8`, `0x9`, or `0xA`) must not be fragmented, and must always fit in a single frame.

The server-side heartbeat pattern, therefore, is:

1. Set a timer (30 seconds is a common default; adjust for your proxy timeout and scale).
2. When the timer fires, send a ping to every connected client.
3. Expect a pong back within some window (e.g., 10 seconds after the ping).
4. If the pong does not arrive, the peer is considered dead: terminate the connection by calling `close()` or `terminate()`.
5. If the pong does arrive, reset the timer.

The `ws` library in Node.js exposes `ws.ping()` to send a ping, and emits a `'pong'` event when a pong is received. You can attach a flag to each connection to track liveness:

```js
const { WebSocketServer } = require('ws');

const wss = new WebSocketServer({ port: 8080 });

function heartbeat() {
  this.isAlive = true; // called as ws.on('pong', heartbeat)
}

wss.on('connection', function connection(ws) {
  ws.isAlive = true;
  ws.on('error', console.error);
  ws.on('pong', heartbeat);
});

const interval = setInterval(function ping() {
  wss.clients.forEach(function each(ws) {
    if (ws.isAlive === false) {
      // Missed the previous pong — terminate without a close handshake
      return ws.terminate();
    }
    ws.isAlive = false; // assume dead until pong arrives
    ws.ping();
  });
}, 30_000);

wss.on('close', function close() {
  clearInterval(interval);
});
```

A key detail: `ws.terminate()` destroys the socket immediately. `ws.close()` initiates the close handshake (covered next). When a peer has missed a pong, it may be completely unresponsive, so attempting a clean close handshake would just time out. `terminate()` is the right call here.

### Application-level heartbeats versus protocol-level ping/pong

Protocol-level ping/pong is handled transparently by the WebSocket library — the browser's built-in WebSocket API does not expose `send(ping)` nor a way to receive ping events (it handles them automatically). If you need heartbeat logic that the *browser* initiates, or if you want the heartbeat to carry semantic payload (e.g., a JSON `{"type":"ping","ts":1234567890}`), you send it as a normal application message.

The tradeoff:
- **Protocol ping/pong:** zero application overhead, interleaves correctly with fragmented messages, handled by the browser automatically. But you cannot send them from browser JavaScript.
- **Application-level heartbeat:** both sides must implement it explicitly; carries a payload; adds message-level complexity. But it traverses the full stack, so you can include sequence numbers, timestamps, and round-trip latency measurement.

Many production systems use both: protocol pings from the server to detect dead sockets at the transport layer, and application-level keep-alive messages that also carry version negotiation or timestamp sync. Do not conflate them.

### The close handshake

RFC 6455 Section 7 defines a bidirectional close handshake. The exchange works like this:

1. The **initiating** side (either client or server) sends a **close frame** (opcode `0x8`). The close frame optionally carries a 2-byte status code followed by a UTF-8 reason string.
2. The receiving side, upon getting the close frame, must also send a close frame back as soon as it can (after flushing any messages it was already sending).
3. Once the initiating side receives the responding close frame, the TCP connection can be torn down. By convention, the server closes the underlying TCP connection; the client waits for the server to close it.

The reason for the bidirectional design: it ensures that both sides have finished sending. If the server just closed TCP after sending its close frame, any in-flight messages from the client would be lost. The handshake gives both sides a chance to say "I'm done."

```mermaid
sequenceDiagram
    participant Server
    participant Client
    loop every 30s
        Server->>Client: ping (0x9)
        Client-->>Server: pong (0xA)
    end
    Note over Server,Client: pong missed -> ws.terminate()
    Server->>Client: close frame, code 1000
    Client-->>Server: close frame, code 1000
    Note over Server,Client: TCP connection torn down
```
*Ping/pong is the recurring liveness loop; close is the one-time bidirectional goodbye that follows it.*

In code with the `ws` library, a clean close looks like:

```js
// Server initiates close with code 1000 (normal) and an optional reason
ws.close(1000, 'Session complete');

// Detect when the other side has completed the handshake
ws.on('close', (code, reason) => {
  console.log(`Closed: ${code} ${reason}`);
});
```

**Abnormal closes** happen when the TCP connection breaks before the handshake completes. The `CloseEvent` in the browser will have `code 1006` in this case. Code `1006` is a synthetic code — it is never actually sent in a close frame; it exists only so the JavaScript API has a way to signal "no close frame was received."

### Close status codes

RFC 6455 Section 7.4.1 defines the range. The important ones to know:

| Code | Name | Meaning |
|------|------|---------|
| 1000 | Normal Closure | The connection fulfilled its purpose. Clean exit. |
| 1001 | Going Away | One end is going down: server restart, browser tab close. |
| 1002 | Protocol Error | A WebSocket protocol rule was violated. |
| 1003 | Unsupported Data | Received a data type the endpoint cannot handle (e.g., binary when only text is expected). |
| 1005 | No Status Received | **Never sent in a close frame.** Synthetic: the JS API uses this when the close frame had no code. |
| 1006 | Abnormal Closure | **Never sent in a close frame.** Synthetic: TCP connection broke, no close frame received at all. |
| 1007 | Invalid Frame Payload Data | Non-UTF-8 text in a text message. |
| 1008 | Policy Violation | Generic: the endpoint is refusing for policy reasons (auth failure, rate limit). |
| 1009 | Message Too Big | The received message exceeds the endpoint's size limit. |
| 1010 | Mandatory Extension | Client expected the server to negotiate an extension it did not. |
| 1011 | Internal Error | Server encountered an unexpected condition. Like HTTP 500. |
| 1015 | TLS Handshake Failure | **Never sent in a close frame.** Synthetic: TLS failed before WebSocket. |
| 3000–3999 | Library / Framework | Reserved for libraries and frameworks. Register with IANA if desired. |
| 4000–4999 | Application | For application-private use. You own this range. |

The codes `1005`, `1006`, and `1015` deserve special attention: they appear in the `CloseEvent.code` property in browser JavaScript, but the RFC explicitly says a peer must **never set these as the code in a close frame**. They exist only as API signals for specific failure conditions the peer could not communicate in-band. If you see `1006` on a connection, you know TCP broke without any close handshake — often the sign of a proxy killing an idle connection, a network path failure, or a server crash. Log it and track its rate; a spike in `1006` events is a reliable signal that something in your infrastructure is terminating connections unexpectedly.

For application-specific close reasons, use the 4000–4999 range. For example, `4001` might mean "authentication token expired, please reauthenticate," and `4002` might mean "you sent a message that failed schema validation." Document your application's close codes the way you would document your HTTP status codes.

### permessage-deflate: compression on the WebSocket layer

RFC 7692 defines the **permessage-deflate** extension — a per-message DEFLATE compression applied inside the WebSocket framing layer, independent of TLS. The name comes from "per-message": compression state is conceptually reset between messages (unless context takeover is enabled).

**How negotiation works**

Compression is negotiated during the HTTP upgrade handshake. The client includes:

```
Sec-WebSocket-Extensions: permessage-deflate; client_max_window_bits
```

The server responds with its own `Sec-WebSocket-Extensions` header, confirming which parameters are accepted. If the server doesn't include the extension in its response, compression is off for that connection. Neither side can unilaterally enable it mid-stream; it is fixed at handshake time.

**The RSV1 bit**

The WebSocket framing spec reserves three bits in the frame header: RSV1, RSV2, RSV3. The permessage-deflate extension claims **RSV1**: a frame with RSV1=1 means its payload is deflate-compressed. Any other use of RSV1 without a negotiated extension is a protocol error (close code 1002).

**Context takeover**

DEFLATE (the algorithm underneath GZIP) works by building a sliding window of recently seen bytes and encoding new bytes as references to earlier matches. The longer and more correlated the history, the better the compression. "Context" refers to this sliding window state.

In permessage-deflate, the default is **context takeover**: the compression context (the sliding window) is preserved across messages. This gives better compression ratios because message N can reference patterns from messages N-1, N-2, etc. But it means both endpoints must maintain the full compression context in memory, one per connection.

The alternatives are:

- **`server_no_context_takeover`**: The server resets its compression context after each message. Each message is compressed independently. Worse ratio, but the server's memory per-connection drops significantly. On a server with 100,000 concurrent connections, the difference is meaningful.
- **`client_no_context_takeover`**: Same, but for the client's outbound compression.
- **`server_max_window_bits` / `client_max_window_bits`**: Limits the size of the sliding window (8–15 bits, where 15 bits = 32 KB of history). Smaller windows reduce memory and limit how much history the compressor can reference, trading memory for compression ratio.

**In the `ws` library (Node.js):**

```js
const { WebSocketServer } = require('ws');

const wss = new WebSocketServer({
  port: 8080,
  perMessageDeflate: {
    // Instruct clients not to carry context across messages
    clientNoContextTakeover: true,
    // Server will not carry context across messages either
    serverNoContextTakeover: true,
    // Limit the sliding window to 10 bits (1 KB) — lower memory, lower ratio
    serverMaxWindowBits: 10,
    // Minimum payload size to compress (bytes). Tiny messages cost more than they save.
    threshold: 1024,
    // Limit concurrent zlib operations to bound CPU spike under burst traffic
    concurrencyLimit: 10,
    zlibDeflateOptions: {
      // Node.js zlib level: 1 (fastest, lowest ratio) to 9 (slowest, best ratio)
      level: 6,
      memLevel: 8,
    },
    zlibInflateOptions: {
      chunkSize: 10 * 1024, // 10 KB inflate chunk
    },
  },
});
```

The `threshold` option is important. Compressing a 50-byte JSON ping message may actually *expand* it by 10–30 bytes once you account for the DEFLATE header overhead. The `ws` library will skip compression for messages below the threshold, sending them uncompressed even with the extension negotiated.

**When compression pays for itself**

Compression yields meaningful gains when:
- Messages are **large** (several KB or more)
- Messages are **textual** (JSON, XML, CSV — high redundancy)
- Messages are **correlated** (each message resembles the previous ones — chat transcripts, event logs)
- The connection's **bandwidth is the bottleneck**, not CPU

Compression is a liability when:
- Messages are already compressed (JPEG, PNG, video, encrypted blobs)
- Messages are **small** (under 1 KB) — overhead exceeds savings
- You have many short-lived connections (compression context warmup cost is wasted)
- You are CPU-bound at the server level — zlib is synchronous in Node.js and adds per-message CPU cost

### The CRIME/BREACH risk with WebSocket compression

CRIME (Compression Ratio Info-leak Made Easy) and BREACH (Browser Reconnaissance and Exfiltration via Adaptive Compression of Hypertext) are attacks that exploit a structural property of stream ciphers combined with compression: **if an attacker can influence part of the compressed plaintext and observe the compressed size, they can infer secret content in the same stream.**

The mechanism in brief: DEFLATE finds repeated substrings and replaces them with shorter references. If a secret token appears in the stream, and an attacker can also inject known text, the attacker can test whether the secret starts with a given prefix by seeing whether the compressed output shrinks (a match was found) or not. By iterating, the attacker recovers the secret byte by byte.

For WebSockets, the risk is concrete under two conditions:
1. The WebSocket messages contain **secrets** (session tokens, CSRF tokens, sensitive user data) in a predictable location.
2. **An attacker can cause the server to include attacker-controlled text in the same compressed stream** — for instance, if the server echoes user input alongside a session token within the same compressed context.

Mitigations:
- **`serverNoContextTakeover` and `clientNoContextTakeover`**: Resetting the context each message means a secret in message N is not in the compression context by message N+1. The attacker cannot probe across message boundaries. This is the primary mitigation.
- **Separate secrets from attacker-influenced content**: Never compress a message that puts a secret token adjacent to user-supplied text in a context where an attacker can vary the user-supplied text and observe the compressed length.
- **Disable compression entirely** on WebSocket endpoints that handle authentication, payment, or session tokens. This is the conservative choice.
- **Rate-limit connections** from single IPs to prevent bulk probing.

This is not a theoretical risk to dismiss; Blazor, for example, issued explicit guidance that WebSocket compression should be carefully considered or disabled for applications that handle sensitive state over SignalR, precisely because of CRIME/BREACH-style exposure.

---

## The workflow (copy this)

This procedure builds a Node.js WebSocket server with server-side heartbeat and permessage-deflate, measures compression effectiveness, and validates the close handshake. You need Node.js 18+ and the `ws` package.

**Step 1: Install dependencies**

```bash
mkdir ws-heartbeat-demo && cd ws-heartbeat-demo
npm init -y
npm install ws
```

**Step 2: Write the server with heartbeat**

Create `server.js`:

```js
const { WebSocketServer } = require('ws');

const PING_INTERVAL_MS = 10_000;  // 10 seconds
const MISSED_PONGS_BEFORE_TERMINATE = 1; // terminate after 1 missed pong

const wss = new WebSocketServer({
  port: 8080,
  perMessageDeflate: {
    serverNoContextTakeover: true,
    clientNoContextTakeover: true,
    serverMaxWindowBits: 12,
    threshold: 256,         // only compress payloads > 256 bytes
    concurrencyLimit: 10,
    zlibDeflateOptions: { level: 6 },
  },
});

let totalConnections = 0;
let terminatedByHeartbeat = 0;

function heartbeatPong() {
  this.isAlive = true;
}

wss.on('connection', function onConnect(ws, req) {
  const id = ++totalConnections;
  ws.isAlive = true;
  ws.missedPongs = 0;
  ws.id = id;

  console.log(`[+] Client ${id} connected. Total: ${wss.clients.size}`);

  ws.on('error', (err) => console.error(`Client ${id} error:`, err.message));
  ws.on('pong', heartbeatPong);

  ws.on('message', (data, isBinary) => {
    const raw = isBinary ? `<binary ${data.byteLength}B>` : data.toString();
    console.log(`[${id}] message:`, raw.slice(0, 80));
    // Echo back
    ws.send(data, { binary: isBinary });
  });

  ws.on('close', (code, reason) => {
    console.log(`[-] Client ${id} closed: ${code} "${reason}"`);
  });
});

// Heartbeat interval
const interval = setInterval(() => {
  let alive = 0, dead = 0;

  wss.clients.forEach((ws) => {
    if (!ws.isAlive) {
      dead++;
      terminatedByHeartbeat++;
      console.warn(`[!] Client ${ws.id} missed pong — terminating`);
      ws.terminate();
      return;
    }
    alive++;
    ws.isAlive = false;  // reset; must be set to true by next pong
    ws.ping();
  });

  if (dead > 0 || alive > 0) {
    console.log(`[heartbeat] alive=${alive}, terminated=${dead}, total_terminated=${terminatedByHeartbeat}`);
  }
}, PING_INTERVAL_MS);

wss.on('close', () => clearInterval(interval));

console.log('WebSocket server listening on ws://localhost:8080');
```

**Step 3: Write a client that measures compression**

Create `client.js`:

```js
const WebSocket = require('ws');

const ws = new WebSocket('ws://localhost:8080', {
  perMessageDeflate: {
    clientNoContextTakeover: true,
    serverNoContextTakeover: true,
  },
});

// A representative JSON message with high redundancy (good compression target)
function buildMessage(n) {
  return JSON.stringify({
    type: 'event',
    sequence: n,
    timestamp: Date.now(),
    user: { id: 'user_42', name: 'Alice', role: 'editor' },
    payload: {
      action: 'cursor_move',
      x: Math.floor(Math.random() * 1920),
      y: Math.floor(Math.random() * 1080),
      document: 'report-2026-q1.docx',
      revision: n,
    },
    meta: { version: '1.2.3', env: 'production', datacenter: 'us-east-1' },
  });
}

ws.on('open', () => {
  console.log('Connected. Sending 20 messages and measuring...');

  let sent = 0;
  let received = 0;
  const start = Date.now();

  for (let i = 0; i < 20; i++) {
    const msg = buildMessage(i);
    const rawBytes = Buffer.byteLength(msg, 'utf8');
    ws.send(msg);
    console.log(`Sent msg ${i}: ${rawBytes} bytes uncompressed`);
    sent++;
  }

  ws.on('message', (data) => {
    received++;
    if (received === sent) {
      console.log(`\nAll ${sent} messages echoed in ${Date.now() - start}ms`);
      // Initiate a clean close
      ws.close(1000, 'benchmark complete');
    }
  });
});

ws.on('close', (code, reason) => {
  console.log(`\nClosed with code ${code}: "${reason}"`);
  console.log('Note: check server logs for terminated-by-heartbeat count.');
});

ws.on('error', (err) => console.error('Error:', err.message));
```

**Step 4: Run and observe**

In one terminal:
```bash
node server.js
```

In another:
```bash
node client.js
```

You should see:
- Server logs each connection and message
- Client sends 20 messages and logs uncompressed sizes
- Client closes cleanly with code 1000
- Server logs the close event with the code and reason

**Step 5: Simulate a dead client to test heartbeat**

Add a third file `zombie-client.js`:

```js
const WebSocket = require('ws');
const ws = new WebSocket('ws://localhost:8080');

ws.on('open', () => {
  console.log('Zombie connected. Ignoring all pings (not using ws — raw net).');
  // We abuse the ws library's internal socket to freeze it:
  // The ws library auto-responds to pings, so to simulate a dead client
  // we immediately pause reading after connecting.
  ws._socket.pause();
  console.log('Socket paused — no pongs will be sent. Wait for server to terminate.');
});

ws.on('close', (code) => {
  console.log(`Zombie closed with code ${code} (should never see this — TCP terminated)`);
});
```

Run it alongside the server. After `PING_INTERVAL_MS` (10 seconds), the server should log that the zombie client missed a pong and was terminated. This confirms the heartbeat machinery is working.

**Step 6: Measure compression ratio**

To see actual wire sizes, you can inspect the WebSocket frames with Wireshark (filter: `tcp.port == 8080`) or with `ws`'s built-in event. The `ws` library emits a `ping` event on the server for incoming pings and a `message` event that gives the decompressed data. To see compressed sizes, you would need to intercept at the socket level. A pragmatic alternative: disable `perMessageDeflate` on the server, run the benchmark, and compare message throughput and latency. On a LAN, CPU-bound behavior will manifest faster; on a constrained link, bandwidth differences are visible.

---

## Produce the artifact

The artifact for this rung has two parts: the server with heartbeat, and a decision record on compression settings.

### Part A: Server with heartbeat (from the workflow above)

The key variables to tune and document for your deployment:

```
PING_INTERVAL_MS = ?       # Should be less than your proxy's idle timeout
                           # Typical values: 20–30 seconds for consumer-facing,
                           # 45–55 seconds if behind an infra proxy with 60s timeout
MISSED_PONGS = ?           # 1 is aggressive (fast cleanup); 2–3 is lenient (tolerates
                           # transient packet loss). Match your latency profile.
```

### Part B: Compression decision record

Fill in this template for your application:

```
permessage-deflate decision record
===================================
Application: ___________________________

Message profile:
  Typical message size:        _____ bytes
  Message type:                [ ] JSON  [ ] binary  [ ] mixed
  Message repetitiveness:      [ ] high (similar structure)  [ ] low (varied)
  Already compressed content:  [ ] yes (skip compression)  [ ] no

Security profile:
  Messages contain secrets:    [ ] yes  [ ] no
  Attacker-influenced content  [ ] yes  [ ] no
  in same compressed stream:
  Verdict on CRIME/BREACH:     [ ] risk present — disable OR use no_context_takeover
                               [ ] risk absent  — context takeover acceptable

Settings chosen:
  serverNoContextTakeover:     [ ] true  [ ] false
  clientNoContextTakeover:     [ ] true  [ ] false
  serverMaxWindowBits:         _____  (8–15; start at 12 and tune)
  threshold:                   _____ bytes  (rule of thumb: 128–1024)
  zlibDeflateOptions.level:    _____  (6 is a sensible default; 1 for CPU-sensitive)

Measurement results (before/after compression enabled):
  Avg message wire size before: _____ bytes
  Avg message wire size after:  _____ bytes
  Compression ratio:            _____x
  Server CPU at peak load:      before: _____%, after: _____%
  Decision:                     [ ] enable  [ ] disable  [ ] enable with no_context_takeover
```

---

## Pitfalls

**Pitfall 1: Relying on TCP keepalive instead of application-level pings**

The fix: always implement a server-side ping interval. Even if TCP keepalive is enabled, it won't fire before a proxy kills the connection. Your heartbeat timer must be shorter than your shortest proxy timeout.

**Pitfall 2: Calling `ws.close()` on a dead connection instead of `ws.terminate()`**

`ws.close()` initiates the WebSocket close handshake — it sends a close frame and waits for the peer to respond. If the peer is dead (half-open connection), this wait will hang until your close timeout expires, leaking the socket. For any connection you believe is dead (missed pong), call `ws.terminate()` directly. This destroys the underlying TCP socket immediately.

**Pitfall 3: Not clearing the heartbeat interval when the server closes**

The `setInterval` keeps running even after `wss.close()`. If you are doing graceful shutdown, the interval will fire on an empty client set, but it will also prevent the Node.js process from exiting. Always clear the interval in the `wss.on('close', ...)` handler.

**Pitfall 4: Sending pings from browser JavaScript**

The browser's built-in `WebSocket` API does not expose `send(ping)`. You cannot send a WebSocket protocol-level ping from the browser. If you need the browser to initiate liveness detection, implement it at the application level (send a JSON `{"type":"ping"}` message, expect a JSON `{"type":"pong"}` message back). The browser does automatically respond to server-sent pings with pongs — you just cannot send protocol pings yourself.

**Pitfall 5: Using close code 1006 in `ws.close(1006, ...)`**

Codes `1005`, `1006`, and `1015` must never be set in a close frame. The `ws` library will throw if you try. If you want to signal an abnormal close, use code `1011` (internal error) or a custom code in the `4000–4999` range.

**Pitfall 6: Enabling permessage-deflate on binary/already-compressed messages**

Image data, audio, video, encrypted blobs — these are already compressed or appear random to a compressor. Enabling permessage-deflate on them wastes CPU and may even expand the payload. Use the `threshold` option to skip small messages, and consider disabling compression per-message or negotiating it off entirely for binary-heavy endpoints.

**Pitfall 7: Ignoring the CRIME/BREACH risk when secrets are in the stream**

If your WebSocket messages carry session tokens, CSRF tokens, or other secrets alongside content the user can influence (e.g., a collaborative editor where the user's text and a session token are both in the same compressed message), context takeover compression is a genuine risk. Mitigation: enable `serverNoContextTakeover` and `clientNoContextTakeover`. For high-security endpoints (auth, payment), disable compression entirely.

**Pitfall 8: Setting `threshold` too low**

Compressing a 50-byte JSON object adds DEFLATE framing overhead that can make the payload larger. The default in `ws` is 1024 bytes. Going lower than 128 bytes rarely helps and often hurts. Measure before tuning this down.

**Pitfall 9: Forgetting that `perMessageDeflate` is disabled by default on the `ws` server**

The `ws` library disables compression on the server side by default, because of its CPU and memory cost. Clients (including browser clients) will advertise compression support, but the server will ignore it unless you explicitly pass `perMessageDeflate: true` or a configuration object. If you expect compression and aren't seeing it, check your server initialization code.

**Pitfall 10: Not measuring before enabling compression**

Compression sounds like a free win. It is not. On a bursty WebSocket server, enabling DEFLATE can cause CPU spikes that tank your latency percentiles (p95, p99). Measure in staging with a production-representative message mix and traffic pattern before shipping. The `concurrencyLimit` option on `ws`'s permessage-deflate implementation exists specifically because zlib operations can saturate the event loop under burst load.

---

## Terms used

- **Half-open connection**: A TCP socket where one side believes the connection is active but the other side has discarded state. Reads succeed (no error yet), but the disconnected side will never receive or send data. The connected side does not know this until it tries to write.
- **Ping frame**: A WebSocket control frame with opcode `0x9`. Sent to elicit a pong response from the peer. Used for liveness detection.
- **Pong frame**: A WebSocket control frame with opcode `0xA`. Sent in response to a ping. May also be sent unsolicited as a one-way liveness signal.
- **Unsolicited pong**: A pong sent without a prior ping. Valid per the spec; the peer is not required to respond.
- **Heartbeat interval**: An application-level timer that periodically sends pings to detect dead peers. Should be shorter than the shortest proxy idle timeout in the path.
- **`ws.terminate()`**: Destroys the underlying TCP socket immediately without a WebSocket close handshake. Appropriate when the peer is believed dead.
- **`ws.close(code, reason)`**: Initiates the bidirectional WebSocket close handshake by sending a close frame. Waits for the peer's responding close frame before tearing down TCP.
- **Close frame**: A WebSocket control frame with opcode `0x8`. Carries an optional 2-byte status code and a UTF-8 reason string. Initiates the close handshake.
- **Close code 1000**: Normal closure — the connection completed its purpose.
- **Close code 1001**: Going away — the server is shutting down or the browser navigated away.
- **Close code 1006**: Abnormal closure — synthetic code that means no close frame was received (TCP broke). Never sent in a close frame.
- **Close codes 4000–4999**: Application-reserved range. Define your own codes here for app-specific close semantics.
- **permessage-deflate**: A WebSocket extension (RFC 7692) that compresses each message using the DEFLATE algorithm. Negotiated during the HTTP upgrade handshake. Identified by RSV1=1 in the frame header.
- **Context takeover**: The behavior where the DEFLATE sliding window (compression history) is preserved across WebSocket messages. Improves compression ratio but increases per-connection memory use.
- **`serverNoContextTakeover`**: permessage-deflate parameter. When true, the server resets its compression context after each message, trading compression ratio for lower memory.
- **`serverMaxWindowBits`**: permessage-deflate parameter. Limits the DEFLATE sliding window size (8–15 bits). Smaller windows use less memory and have lower compression ratios.
- **RSV1 bit**: A reserved bit in the WebSocket frame header. Claimed by permessage-deflate to signal that a frame's payload is deflate-compressed.
- **CRIME (Compression Ratio Info-leak Made Easy)**: An attack that exploits the correlation between plaintext content and compressed ciphertext size to infer secrets, when compression and encryption share the same stream.
- **BREACH**: A variant of CRIME that exploits HTTP-level compression to recover secrets from TLS-encrypted HTTP responses. The same structural risk applies to WebSocket permessage-deflate when secrets and attacker-influenced content share a compressed context.
- **Threshold (permessage-deflate)**: Minimum payload size below which compression is skipped. Protects against cases where DEFLATE overhead would exceed the savings on small messages.
- **`concurrencyLimit` (ws library)**: Maximum number of concurrent zlib operations. Prevents CPU saturation under burst message traffic.

---

## Going deeper

**For heartbeats:** The `ws` library's README has the canonical heartbeat example. For production deployments behind nginx, read nginx's `proxy_read_timeout` and `proxy_send_timeout` documentation — these are the numbers your ping interval must stay under.

**For close codes:** The authoritative source is the IANA WebSocket Close Code Number Registry (linked from RFC 6455), which is the only place where codes 3000–3999 are officially registered by library authors.

**For permessage-deflate mechanics:** RFC 7692 is the specification. The Python `websockets` library's compression documentation is particularly clear about the memory model for context takeover and is worth reading even if you work in another language.

**For the CRIME/BREACH risk:** The original CRIME paper (Rizzo and Duong, 2012) and the BREACH paper (Gluck, Harris, and Prado, 2013) explain the statistical mechanics. The Blazor/ASP.NET Core issue thread on WebSocket compression security (GitHub issue #53640 in dotnet/aspnetcore) is a good worked example of how a framework grapples with this tradeoff in practice.

**Rung 6 preview:** Now that you know *how* to keep a WebSocket connection alive and how to close it cleanly, the next lesson steps back and asks: *should you have used a WebSocket at all?* Rung 6 maps the transport decision space — WebSocket vs SSE vs long-polling vs HTTP/2 push vs WebTransport — so you can choose the right tool before writing a line of connection-lifecycle code.
