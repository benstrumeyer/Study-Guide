# Backpressure and Flow Control

> **The silent killer**: A server that sends faster than a client can drain will exhaust its own memory — and TCP will never warn you.

**Tier:** Advanced  ·  **Lesson handle:** Reproduce a memory blowup by firing messages at a deliberately slow client, then fix it with a bounded-buffer policy (pause-on-high-watermark or drop-and-coalesce) and demonstrate stable memory under the same load.

---

## Intuition

Picture a busy restaurant kitchen and a single overworked waiter. The kitchen (your server) keeps sliding finished dishes onto the pass-through counter. The waiter (the TCP stack, then the client) can only carry so many plates at a time. If the kitchen ignores how many plates are already stacking up on the counter, the counter eventually collapses. Food ends up on the floor. Everyone loses.

WebSocket backpressure is exactly this problem, translated into bytes.

When you call `ws.send()`, you are not instantly delivering a message to the browser. You are handing the bytes to a chain of buffers: first an application-level send queue inside the WebSocket library, then the kernel's TCP send buffer, then the network itself, and finally the receiving client's TCP receive buffer. Each layer in that chain has a finite capacity. When a client is slow — due to a bad mobile connection, a CPU-saturated browser, or intentional throttling — the chain backs up. Bytes pile up in the application buffer. The application buffer is heap memory. Heap memory is finite. If your server keeps producing faster than the chain drains, it will eventually run out of memory and crash.

The cruel part: this failure mode is silent at low traffic. At ten clients it looks fine. At ten thousand, with just a handful of slow connections, you are minutes from an OOM kill.

The goal of backpressure handling is to let the slow consumer's state propagate back upstream so the producer either slows down, discards non-critical data, or disconnects the lagging client — before the heap is full.

---

## What's actually happening

### The buffer chain

Every WebSocket connection on a Node.js server (using the `ws` library) sits on top of a `net.Socket`. When you call `socket.send(data)`:

1. The `ws` library serializes the data into one or more frames (adding header bytes, applying masking if client-to-server, optionally compressing).
2. The resulting bytes are handed to the underlying `net.Socket` via `.write()`.
3. The `net.Socket` writes into the kernel's TCP send buffer (`SO_SNDBUF`).
4. The kernel attempts to transmit those bytes to the peer.
5. The peer's TCP stack places received bytes into its receive buffer.
6. The browser's JavaScript engine pulls bytes out of the receive buffer and dispatches `message` events.

At each step, the layer downstream can exert backpressure on the layer upstream — but only if the upstream checks.

Node.js's `net.Socket` does expose this signal: `socket.write()` returns `false` when the kernel send buffer is full (i.e., when `socket.writableLength >= socket.writableHighWaterMark`). When that happens, you should stop writing and wait for the `'drain'` event. The `ws` library queues frames internally and calls `socket.write()` for you, which means the signal you need to watch is `ws.bufferedAmount` — the number of bytes queued by `ws.send()` calls that have not yet been handed off to the kernel — or, equivalently, `ws._socket.writableLength` for the kernel-level queue.

### `bufferedAmount`: what it actually means

In the browser's WebSocket API, `WebSocket.bufferedAmount` is a read-only property that returns the number of bytes queued via `send()` but not yet transmitted. It includes framing overhead. When it is zero after a `send()`, the data was handed to the OS immediately. When it grows call-over-call, you are ahead of the network.

In the Node.js `ws` library, `websocket.bufferedAmount` exposes the same concept: bytes queued inside the `ws` library's own send queue (framing bytes included). This is what you poll or check before deciding whether to keep sending.

Neither `bufferedAmount` in the browser nor in `ws` includes bytes already in the kernel's TCP send buffer — those have already left the application layer. The true picture of "how backed up is this connection?" is the sum of both layers, but in practice the application-layer queue is what you can act on most directly.

### How Node.js TCP backpressure surfaces

The underlying `net.Socket` exposes:

- `socket.writableLength`: bytes currently buffered in the stream's write queue (application side of the kernel boundary).
- `socket.writableHighWaterMark`: the threshold above which `socket.write()` returns `false`.
- The `'drain'` event: fires when `writableLength` drops back to zero, signaling it is safe to write again.

The `ws` library does not emit a `'drain'` event itself, but the underlying socket does, and you can listen on `ws._socket` — though accessing `_socket` is touching a private property. The stable, documented signal from `ws` is `ws.bufferedAmount` (poll it) combined with the `ws.send()` callback (which fires when the data has been passed to the OS, not when the peer has received it).

### Why TCP flow control alone doesn't save you

TCP has its own flow control: the receiver advertises a receive window, and the sender's kernel will stop filling the send buffer when that window is zero. This works correctly — but it only halts writing at the kernel level. Your application-level code can still keep calling `ws.send()`, queuing frames in the `ws` library's in-memory queue, which is unbounded by default. The kernel says "stop" to the OS; nothing says "stop" to your JavaScript loop. The ws library's queue just keeps growing.

This is the precise mechanism of the memory blowup: Node.js is blocked from writing to the kernel, so the ws library queues the frames in heap memory, and your event loop keeps calling `send()`.

### The pub/sub amplification problem

A naive pub/sub broadcast loop looks like this:

```js
for (const client of clients) {
  client.send(message);
}
```

Each `send()` call here is fire-and-forget. One slow client does not slow down the loop — the bytes just pile up in that client's ws queue. In a room with 1,000 subscribers and 50 slow clients, those 50 clients each accumulate an ever-growing heap allocation. The 950 fast clients are fine; the 50 slow ones are silently eating RAM. At scale, this is how a single bad mobile connection becomes a denial-of-service on your server.

### The three flow-control policies

There is no universally correct answer. The right policy depends on your application's tolerance for latency versus message loss:

| Policy | What happens to a slow client | Right when |
|---|---|---|
| **Pause / resume** | Producer pauses; messages queue on the producer side until the socket drains. Client eventually catches up. | Low-latency bidirectional protocols where message loss is unacceptable (e.g., a collaborative document editor). |
| **Drop and coalesce** | New messages for a backed-up client are discarded (or only the latest state is kept). The client gets the freshest available snapshot when it catches up. | Real-time feeds where old data is worthless (e.g., live market prices, sensor telemetry, game state). |
| **Disconnect** | A client whose queue exceeds a hard ceiling is terminated. It will reconnect and resync. | Any situation where an unboundedly slow client is worse than a clean reconnect. |

In production, you often combine policies: pause up to a soft limit, drop beyond a hard limit, and disconnect if the queue never drains within a timeout.

### Interaction with Nagle's algorithm

TCP's Nagle algorithm coalesces small writes to reduce segment count. Node.js disables Nagle by default (`socket.setNoDelay(true)`), which `ws` inherits. This means each `send()` tends to result in an immediate kernel write attempt rather than waiting to batch with subsequent writes. That is usually what you want for interactive protocols — but it means your `bufferedAmount` signal is relatively clean: if it is nonzero, there is genuine congestion, not just batching delay.

---

## The workflow (copy this)

Run this end-to-end. It takes about 15 minutes.

### Step 1 — Install dependencies

```bash
mkdir ws-backpressure-demo && cd ws-backpressure-demo
npm init -y
npm install ws
```

### Step 2 — Write the broken server (no backpressure)

```js
// server-broken.js
const { WebSocketServer } = require('ws');

const wss = new WebSocketServer({ port: 8080 });

wss.on('connection', (ws) => {
  console.log('client connected');

  // Fire 200-byte messages as fast as the event loop allows.
  const msg = Buffer.alloc(200, 0x42);
  const interval = setInterval(() => {
    // No backpressure check. bufferedAmount grows without bound.
    ws.send(msg);

    // Log queue depth every 5000 messages.
    if (Math.random() < 0.0002) {
      console.log(`bufferedAmount: ${ws.bufferedAmount} bytes`);
    }
  }, 0);

  ws.on('close', () => clearInterval(interval));
  ws.on('error', (err) => { clearInterval(interval); console.error(err.message); });
});

console.log('Server listening on ws://localhost:8080');
```

### Step 3 — Write a deliberately slow client

```js
// slow-client.js
const WebSocket = require('ws');

const ws = new WebSocket('ws://localhost:8080');

ws.on('open', () => {
  console.log('connected — reading slowly');
});

ws.on('message', () => {
  // Simulate a slow consumer: artificially delay processing.
  // In a real browser this might be a CPU-intensive render or a slow JS event loop.
  const start = Date.now();
  while (Date.now() - start < 5) { /* busy-wait 5ms per message */ }
});

ws.on('close', () => console.log('disconnected'));
ws.on('error', (err) => console.error('client error:', err.message));
```

### Step 4 — Reproduce the memory blowup

In one terminal:
```bash
node --expose-gc server-broken.js
```

In another terminal:
```bash
node slow-client.js
```

Watch the `bufferedAmount` log lines. They will grow monotonically. After 30–60 seconds, check the server process memory:

```bash
# macOS / Linux
ps aux | grep server-broken

# Or use process.memoryUsage() inside the server:
setInterval(() => {
  const mb = process.memoryUsage().heapUsed / 1024 / 1024;
  console.log(`heap: ${mb.toFixed(1)} MB`);
}, 2000);
```

You will observe heap growing without bound. On a slow machine or with a very slow client it will OOM. This is the bug.

### Step 5 — Write the fixed server (bounded-buffer policy)

```js
// server-fixed.js
const { WebSocketServer } = require('ws');

const HIGH_WATERMARK = 1 * 1024 * 1024;  // 1 MB: pause producing above this
const HARD_LIMIT     = 4 * 1024 * 1024;  // 4 MB: disconnect the client above this

const wss = new WebSocketServer({ port: 8080 });

wss.on('connection', (ws) => {
  console.log('client connected');

  const msg = Buffer.alloc(200, 0x42);
  let paused = false;

  function trySend() {
    if (ws.readyState !== ws.OPEN) return;

    const buffered = ws.bufferedAmount;

    // Hard limit: the client is hopelessly slow. Disconnect.
    if (buffered > HARD_LIMIT) {
      console.warn(`client too slow (${buffered} bytes buffered) — terminating`);
      ws.terminate();
      return;
    }

    // Soft limit: pause producing and wait for the buffer to drain.
    if (buffered > HIGH_WATERMARK) {
      if (!paused) {
        paused = true;
        console.log(`pausing — buffered: ${buffered} bytes`);
      }
      // Check again after a short delay rather than spinning.
      setTimeout(trySend, 50);
      return;
    }

    if (paused) {
      paused = false;
      console.log(`resuming — buffered: ${buffered} bytes`);
    }

    ws.send(msg);
    setImmediate(trySend);  // yield to event loop, then continue
  }

  trySend();

  ws.on('close', () => console.log('client disconnected'));
  ws.on('error', (err) => console.error('ws error:', err.message));
});

// Log heap every 3 seconds.
setInterval(() => {
  const mb = process.memoryUsage().heapUsed / 1024 / 1024;
  process.stdout.write(`\rheap: ${mb.toFixed(1)} MB   `);
}, 3000);

console.log('Server listening on ws://localhost:8080');
```

### Step 6 — Verify stable memory

Restart with the fixed server and the same slow client. Observe:

- `bufferedAmount` climbs toward HIGH_WATERMARK and then plateaus.
- Heap usage stays flat or grows only slightly.
- If the client is truly pathological, you see the termination message and the server frees all resources for that connection.

This is the correct behavior. The fast producer has been tamed.

### Step 7 — Alternative: the send-callback pattern

Instead of polling `bufferedAmount`, you can use the callback-based "credit" approach — only send the next message once the current one has been written to the OS:

```js
// credit-based sender: one message in flight at a time
function sendNext(ws, msg) {
  if (ws.readyState !== ws.OPEN) return;
  ws.send(msg, (err) => {
    if (err) return;  // connection closed or errored
    // The callback fires when ws has handed the bytes to the OS (not when peer received).
    // This is a strong guarantee: never more than one message queued at a time.
    setImmediate(() => sendNext(ws, msg));
  });
}
```

This is the most conservative form of flow control. Throughput is naturally capped at what the peer can absorb. Use it for streams where latency matters more than throughput (e.g., a screen share stream driven by the viewer's readiness).

---

## Produce the artifact

Fill in this decision template for your application:

```
APPLICATION: ___________________________

1. PRODUCER TYPE
   [ ] Interval timer (fixed rate)
   [ ] Event-driven (external source: database changes, pub/sub, etc.)
   [ ] Stream (piping a readable into the socket)

2. MESSAGE IMPORTANCE
   [ ] Every message must arrive (loss = data corruption)
   [ ] Latest state is sufficient (old data can be dropped)
   [ ] Prioritized: critical control + best-effort data

3. CHOSEN POLICY
   [ ] Pause/resume  →  soft watermark: _____ bytes
   [ ] Drop latest   →  max queue depth: _____ messages
   [ ] Drop oldest   →  ring buffer size: _____ messages
   [ ] Disconnect    →  hard limit: _____ bytes or _____ seconds stalled
   [ ] Combined: pause at _____ / drop at _____ / disconnect at _____

4. SIGNAL USED
   [ ] ws.bufferedAmount (poll interval: _____ ms)
   [ ] ws.send() callback (credit-based, max in-flight: _____)
   [ ] ws._socket.writableLength + 'drain' event (advanced)

5. OBSERVABILITY
   [ ] Per-connection bufferedAmount logged/metriced
   [ ] Count of connections paused
   [ ] Count of drops per second
   [ ] Count of forced disconnects

MEMORY TARGET: heap stays below _____ MB under worst-case slow-client load
```

---

## Pitfalls

### Pitfall 1: Checking `bufferedAmount` once, then forgetting it

**Mistake:** Checking the queue depth before a burst of `send()` calls, then firing the whole burst unconditionally.

```js
// WRONG
if (ws.bufferedAmount < HIGH_WATERMARK) {
  for (const msg of messages) {
    ws.send(msg);  // Each send adds to bufferedAmount — you just bypassed the check
  }
}
```

**Fix:** Check before every send, or use the credit-based callback approach to serialize sends.

---

### Pitfall 2: Mistaking `ws.send()` callback timing for delivery confirmation

**Mistake:** Treating the `ws.send(data, callback)` callback as confirmation that the peer received the message.

The callback fires when `ws` has handed the bytes to the OS (i.e., when `socket.write()` has accepted them). The bytes are now in the kernel TCP send buffer — still not at the peer. For delivery confirmation, you need an application-level acknowledgement (the peer sends a message back).

---

### Pitfall 3: The broadcast loop that ignores per-client state

**Mistake:**

```js
function broadcast(message) {
  for (const client of wss.clients) {
    if (client.readyState === WebSocket.OPEN) {
      client.send(message);  // Slow clients silently accumulate heap
    }
  }
}
```

**Fix:** Check `client.bufferedAmount` before each send in the loop and apply your policy (skip/drop/disconnect) per client:

```js
function broadcast(message) {
  for (const client of wss.clients) {
    if (client.readyState !== WebSocket.OPEN) continue;
    if (client.bufferedAmount > HIGH_WATERMARK) {
      // Policy decision: drop this message for this slow client.
      droppedCount++;
      continue;
    }
    client.send(message);
  }
}
```

---

### Pitfall 4: Using `setInterval` as the send loop

**Mistake:** Using a fixed-rate `setInterval` to push data. If the consumer is slower than the interval, the queue grows. If you use `setImmediate` or `process.nextTick` inside `setInterval`, you can saturate the event loop.

**Fix:** Use a self-scheduling function that yields to the event loop (`setImmediate`) and checks `bufferedAmount` before each iteration. This ensures the event loop can service I/O between sends, which is when `bufferedAmount` actually drains.

---

### Pitfall 5: Ignoring backpressure in the upstream source

**Mistake:** Fixing the WebSocket send side but ignoring where the data comes from. If you are reading from a Redis subscription, a database cursor, or an in-process event emitter, and you pause sending to the WebSocket, data will now pile up in the upstream buffer instead.

**Fix:** Pause the upstream source when you pause the WebSocket. The `ws.pause()` method pauses the WebSocket's *incoming* message stream (preventing new `message` events from being emitted). For outgoing backpressure, you need to pause whatever is feeding data to you:

```js
// If the upstream is a Node.js Readable stream:
function onBackpressure(readable, ws) {
  readable.pause();  // stop the readable from emitting 'data' events

  // Resume when the socket drains
  ws._socket.once('drain', () => {
    readable.resume();
  });
}
```

For a Redis pub/sub channel, you unsubscribe and resubscribe. For an in-process EventEmitter, you stop attaching listeners. Every producer needs to be pausable, or you have only moved the queue, not eliminated it.

---

### Pitfall 6: Treating `bufferedAmount` as real-time

**Mistake:** Assuming `bufferedAmount` updates synchronously between two lines of synchronous JavaScript.

Node.js is single-threaded. The value of `bufferedAmount` only changes when the event loop yields to I/O — which means between ticks, not between two consecutive lines in a for-loop. If you spin in a tight synchronous loop calling `ws.send()`, `bufferedAmount` will read the same value the entire time.

**Fix:** Always yield to the event loop (via `setImmediate` or callbacks) between send iterations so that I/O can flush and `bufferedAmount` can reflect reality.

---

### Pitfall 7: Confusing browser `bufferedAmount` with server `bufferedAmount`

In the browser, `WebSocket.bufferedAmount` reflects bytes queued in the *browser's* send queue — useful when the *server* is a slow consumer and your client is the producer. It tells you nothing about how many bytes the *server* is queued to send *to you*. There is no equivalent `incomingBufferedAmount` in browsers. Backpressure from server to browser is handled server-side (by the patterns above), not client-side.

---

## Terms used

- **Backpressure**: The mechanism by which a slow consumer signals to a fast producer to slow down. Without it, the producer's send buffer grows without bound.

- **`bufferedAmount`**: In both browser WebSocket API and the Node.js `ws` library, the number of bytes queued for transmission by `send()` calls but not yet handed to the OS. Includes frame header bytes. Zero means the OS accepted all data immediately.

- **`writableLength`**: A property of a Node.js `net.Socket` (and any Writable stream) reporting how many bytes are currently waiting in the stream's internal write queue, i.e., handed to Node.js but not yet accepted by the kernel.

- **`writableHighWaterMark`**: The threshold on a Node.js Writable stream above which `write()` returns `false`, signaling that the consumer cannot keep up. Default is typically 16 KB for binary streams; configurable.

- **`drain` event**: Emitted by a Node.js Writable stream (including `net.Socket`) when its write queue has fully emptied and it is safe to resume writing.

- **High-watermark**: An application-defined threshold for `bufferedAmount` (or queue depth) above which the producer switches to a backpressure or drop policy.

- **Hard limit**: An application-defined ceiling above which the server terminates the connection rather than continuing to buffer.

- **Drop policy**: Discarding messages for a slow consumer rather than queuing them. Old-drop discards the oldest queued message; new-drop discards the incoming message.

- **Coalesce / latest-value-only**: A drop strategy where the queue holds only the most recent value for a given topic or key, collapsing multiple updates into one. Appropriate for real-time state (e.g., sensor readings, stock prices).

- **Credit-based flow control**: A pattern where the producer sends one unit of data and waits for an explicit callback (or acknowledgement) before sending the next. Ensures at most N messages are in-flight at any time.

- **TCP send buffer (`SO_SNDBUF`)**: The kernel-managed buffer holding bytes that have been accepted from the application but not yet acknowledged by the peer. This is below the `ws`/Node.js layer and is not directly visible as `bufferedAmount`.

- **Nagle's algorithm**: A TCP optimization that coalesces small writes. Node.js disables it by default (`socket.setNoDelay(true)`), so WebSocket sends tend to produce immediate kernel writes.

- **Fan-out**: Broadcasting one message to many connected clients. Each client has its own send buffer, so a single slow client affects only its own buffer — but at scale, many slow clients add up.

- **`ws.terminate()`**: Immediately destroys the underlying TCP socket without sending a close frame. Appropriate for clients that are hopelessly slow or unresponsive. Contrast with `ws.close()`, which initiates the clean closing handshake.

- **`ws.pause()` / `ws.resume()`**: Pause/resume the WebSocket's *incoming* message delivery (the `message` event). Useful for applying backpressure to a fast-sending peer, not for controlling outgoing sends.

---

## Going deeper

**Practice:** Extend the fixed server to track per-connection drop counts and expose them as a `/metrics` endpoint (plain text or JSON). Add a histogram of `bufferedAmount` values sampled every 100 ms. This is the observability foundation for operating a real WebSocket fleet.

**Read:**
- The Node.js official guide on backpressuring in streams: [https://nodejs.org/learn/modules/backpressuring-in-streams](https://nodejs.org/learn/modules/backpressuring-in-streams) — the principles apply directly to the socket layer under `ws`.
- The `ws` library API documentation for `bufferedAmount`, `pause()`, `resume()`, and the `send()` callback: [https://github.com/websockets/ws/blob/master/doc/ws.md](https://github.com/websockets/ws/blob/master/doc/ws.md).
- The Python `websockets` library's broadcast documentation has a well-reasoned discussion of per-connection queuing strategies: [https://websockets.readthedocs.io/en/stable/topics/broadcast.html](https://websockets.readthedocs.io/en/stable/topics/broadcast.html).

**Bridge to L08:** You have now hardened a single connection against slow consumers. But once your server is running across multiple nodes — with a shared pub/sub backplane routing messages between them — authentication becomes the first gate that determines who gets a connection at all, and credential freshness becomes a problem on connections that live for hours. Rung 8 covers authenticating WebSocket connections without leaking tokens, keeping credentials fresh, and surviving the intermediary gauntlet of proxies and load balancers that lie between your clients and your servers.
