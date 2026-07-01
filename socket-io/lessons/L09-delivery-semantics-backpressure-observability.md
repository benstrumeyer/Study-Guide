# Delivery Semantics, Backpressure, and Observability

> **The production gap**: Socket.IO's defaults are correct for demos and wrong for systems that must not lose messages — this rung names every gap and closes them.

**Tier:** Expert  ·  **Lesson handle:** Design a delivery layer over Socket.IO that achieves effective at-least-once for a critical event via app-level acks plus idempotent replay from your own store, AND instrument a dashboard exposing connection count, transport split, and disconnect reasons.

---

## Intuition

Picture a postal service that operates like this: when you hand a letter to the carrier, they will _try_ to deliver it. If they can't find the recipient, or their truck breaks down, or the recipient moved since yesterday — the letter is gone. No return receipt, no retry, no dead-letter bin. You don't even find out it was lost unless you happen to call the recipient and ask.

That is Socket.IO's default delivery contract in one paragraph.

It is not a flaw. It is a deliberate design choice for a library whose primary use cases — live cursors, chat typing indicators, dashboard tickers — genuinely do not need guaranteed delivery. Losing one frame of a cursor position costs nothing. Losing an invoice generation event or a medical alert costs a great deal.

The expert-level insight is that you can _build_ stronger guarantees on top of a weaker substrate, provided you understand exactly where the substrate's boundaries are. You cannot build what you cannot name. So we start by naming every gap precisely, then close each one methodically.

Backpressure follows the same pattern. Socket.IO has no native flow-control story for slow consumers. The library will buffer, your Node process's memory will grow, and eventually something will fall over. The expert move is to decide in advance: drop, buffer with an explicit ceiling, or disconnect — and to make that decision per-event-type rather than per-process.

Observability is the thread that ties delivery and backpressure together. You cannot tell whether your delivery layer is actually working, whether your backpressure policy is actually firing, or whether a cluster node is quietly shedding connections — unless you have metrics flowing out of the system in real time. Socket.IO exposes almost none of this out of the box. You wire it yourself.

---

## What's actually happening

### The delivery model

Socket.IO emits travel over Engine.IO packets, which travel over a WebSocket frame (or a long-poll response). Once the frame is written to the kernel's TCP send buffer, Socket.IO considers the send done. No application-level receipt is required.

This gives you **at-most-once** delivery: an event fires zero or one time on the receiver. It fires zero times if the connection drops between write and frame delivery (network partition), if the client is in the middle of a reconnect when the emit fires, or if the event was flagged as `volatile` and the write buffer was not ready at the moment of emit.

The library does buffer events during a disconnect — by default, all non-volatile events sent while the client is reconnecting are queued in memory on the client side. When the connection restores, those buffered events flush. This looks like guaranteed delivery but is not: the buffer lives in the client's JavaScript heap. Refresh the tab, kill the mobile app, crash the browser — the buffer is gone.

**Connection State Recovery** (introduced in Socket.IO v4.6, 2023) goes one step further: the _server_ temporarily stores missed events per client (keyed to a session ID) so that a reconnecting client can receive them even if the client itself was rebooted. This is configured with `connectionStateRecovery: { maxDisconnectionDuration: <ms> }` on the server. The adapter (in-memory or Redis-backed) holds the buffered payloads. On reconnection, `socket.recovered` is `true` if the replay succeeded.

CSR is a genuine improvement but it still has hard limits:
- If the disconnect exceeds `maxDisconnectionDuration`, the session expires and the buffer is discarded.
- In-memory adapters don't survive server restart or process crash.
- CSR only buffers events the server tried to send _after_ the disconnect. Events sent before the client first connected — or sent to a different socket while this client was offline — are not covered.
- CSR requires the server to have sent at least one event before the disconnect to initialize the client-side offset.

For events that must not be lost under any circumstance — payment confirmations, order state changes, health alerts — you need something with a durable backing store (a database, a message queue) and application-level acknowledgement logic. CSR is a convenience layer; it is not a substitute for that.

### Volatile events

`socket.volatile.emit('cursor', pos)` is the explicit opt-in to drop-if-not-ready semantics. The library checks whether the underlying transport is currently writable at the moment of the call. If not, the event is silently discarded — not buffered, not retried. This is intentional and correct for position streams, sensor readings, anything where only the latest value matters.

Importantly, volatile send also applies when the socket's write buffer is backed up — i.e., the transport is writable in principle but has a pending backlog. This is the backpressure signal: when non-volatile sends start behaving like volatile ones because the buffer is overwhelmed, something has gone wrong.

### The backpressure problem

Node's net.Socket (the raw TCP socket under Engine.IO's WebSocket) has a write buffer. When you call `socket.emit(...)` faster than the network can drain frames to the client, data accumulates in that buffer. You can observe the current depth via `socket.conn.transport.socket.writableLength` (for a WebSocket transport). There is no equivalent built-in high-water mark in Socket.IO that will pause or drop sends automatically.

What happens when you ignore this:

1. The buffer grows.
2. Node's process heap grows with it.
3. GC pressure increases. Latency spikes.
4. Eventually the process OOMs, or the kernel's TCP send buffer fills and all writes start blocking.

The three legitimate responses are:

**Drop policy**: Before sending, check the buffer depth. If it exceeds your threshold, skip this emit (treat it as volatile). Best for telemetry, position streams, live dashboards — where freshness beats completeness.

**Bounded buffer policy**: Accept a finite queue of pending sends per socket. If the queue is full, discard the oldest. Keeps memory bounded. Appropriate for event streams where clients can tolerate skipping old items but need recent ones.

**Disconnect policy**: If a consumer is so slow that its buffer has been above the threshold for a sustained period, disconnect it. It is better to force a clean reconnect than to hold a giant buffer indefinitely. Appropriate for aggressive slow consumers in fan-out scenarios.

None of these is universally correct. The right answer is per-event-type. Your "price tick" stream should drop; your "order confirmed" event should never drop; your telemetry fan-out to dashboard consumers should disconnect slow stragglers.

### The observability vacuum

Socket.IO does not expose a Prometheus endpoint, does not emit structured logs for connect/disconnect lifecycle events, and does not record which transport clients are using. You get:

- `io.engine.clientsCount` — a live integer, not a time-series.
- The `connection` and `disconnect` events on `io` — you wire up your own counters.
- `socket.conn.transport.name` — readable on a per-socket basis.
- `socket.conn.once('upgrade', ...)` — fires when the transport upgrades from polling to WebSocket.

Disconnect reasons (the second argument to the `disconnect` event handler) are documented but not aggregated anywhere. They include: `"transport error"`, `"transport close"`, `"forced close"`, `"ping timeout"`, `"parse error"`, `"server shutting down"`, `"forced server close"`, `"client namespace disconnect"`, `"server namespace disconnect"`. The split between these tells you a great deal about your infrastructure: a spike in `"ping timeout"` points to network instability or overloaded workers; a spike in `"transport close"` often means clients are navigating away or mobile apps are backgrounding.

---

## The workflow (copy this)

This workflow builds two things in sequence: the delivery layer first, then the observability layer. Run each step, verify it before proceeding.

### Phase 1: Understand your current delivery posture

**Step 1 — Emit a critical event and force a disconnect mid-send.**

```js
// server.js
io.on('connection', (socket) => {
  // Emit a "critical" event, then immediately sever the transport
  socket.emit('order:confirmed', { orderId: 'abc-123', amount: 99.00 });
  socket.conn.close(); // force-close the Engine.IO transport
});
```

```js
// client.js
socket.on('order:confirmed', (data) => {
  console.log('received', data); // Does this fire?
});
```

Run it. Observe whether the client receives the event. Repeat with `socket.disconnect()` instead of `socket.conn.close()`. You will see the gap — sometimes the event arrives, sometimes it doesn't. The behavior is nondeterministic depending on kernel buffer timing. That nondeterminism is the problem you are solving.

**Step 2 — Enable Connection State Recovery and repeat.**

```js
// server.js
const io = new Server(httpServer, {
  connectionStateRecovery: {
    maxDisconnectionDuration: 2 * 60 * 1000, // 2 minutes
    skipMiddlewares: true,
  }
});

io.on('connection', (socket) => {
  console.log('recovered:', socket.recovered); // true if replay succeeded
  socket.emit('order:confirmed', { orderId: 'abc-123' });
  setTimeout(() => socket.conn.close(), 50);
});
```

Observe `socket.recovered` on reconnection. Note when it is `false` (the window elapsed, server restarted, etc.). CSR helps — it is not enough for critical events.

### Phase 2: Build the app-level at-least-once layer

**Step 3 — Add a durable outbox on the server.**

```js
// outbox.js — minimal in-memory implementation (swap for DB in production)
const outbox = new Map(); // eventId -> { payload, ackedBy: Set }

function enqueue(eventId, payload) {
  outbox.set(eventId, { payload, ackedBy: new Set(), createdAt: Date.now() });
}

function ack(eventId, socketId) {
  const entry = outbox.get(eventId);
  if (entry) entry.ackedBy.add(socketId);
}

function getPendingFor(socketId) {
  return [...outbox.entries()]
    .filter(([, v]) => !v.ackedBy.has(socketId))
    .map(([id, v]) => ({ eventId: id, ...v.payload }));
}

module.exports = { enqueue, ack, getPendingFor };
```

**Step 4 — Emit with an app-level ack, replay on reconnect.**

```js
// server.js
const { enqueue, ack, getPendingFor } = require('./outbox');
const { v4: uuidv4 } = require('uuid');

function sendCritical(socket, eventName, payload) {
  const eventId = uuidv4();
  enqueue(eventId, { eventName, ...payload });

  socket.emit(eventName, { ...payload, _eventId: eventId }, (clientAck) => {
    if (clientAck?.ok) {
      ack(eventId, socket.id);
    }
  });
}

io.on('connection', (socket) => {
  // Replay any un-acked events for this identity
  // (In production: look up by userId from auth, not socket.id)
  const pending = getPendingFor(socket.id);
  pending.forEach(({ eventId, eventName, ...payload }) => {
    socket.emit(eventName, { ...payload, _eventId: eventId }, (clientAck) => {
      if (clientAck?.ok) ack(eventId, socket.id);
    });
  });
});
```

**Step 5 — Handle acks and dedup on the client.**

```js
// client.js
const processed = new Set(); // survives as long as the page session

socket.on('order:confirmed', (data, callback) => {
  if (processed.has(data._eventId)) {
    // Already handled — ack again so server stops replaying, then ignore
    if (callback) callback({ ok: true });
    return;
  }
  processed.add(data._eventId);

  // Do the real work
  renderOrderConfirmation(data);

  // Acknowledge
  if (callback) callback({ ok: true });
});
```

The combination of server-side outbox + client-side dedup achieves **effective at-least-once**: the server will retry until it receives an ack, and the client will ignore duplicates it has already processed. The `processed` Set makes the handler idempotent — the fundamental requirement for safe replay.

**Step 6 — Test the full path.**

```bash
# In one terminal, run the server
node server.js

# In another, run a test client that disconnects before acking
# Then reconnect and verify the event arrives exactly once
```

Force various failure modes: kill the server mid-send, close the browser tab, disconnect and wait longer than CSR's window. Verify the outbox delivers on reconnect in all cases.

### Phase 3: Implement a backpressure policy

**Step 7 — Instrument write buffer depth.**

```js
function getBufferDepth(socket) {
  // WebSocket transport exposes the underlying net.Socket
  const transport = socket.conn.transport;
  if (transport.name === 'websocket' && transport.socket) {
    return transport.socket.writableLength;
  }
  return 0;
}
```

**Step 8 — Apply a drop policy for non-critical events.**

```js
const BUFFER_HIGH_WATER = 1024 * 64; // 64 KB

function emitIfReady(socket, event, data) {
  if (getBufferDepth(socket) > BUFFER_HIGH_WATER) {
    metrics.increment('emit.dropped', { event, reason: 'backpressure' });
    return; // silently drop
  }
  socket.emit(event, data);
}
```

**Step 9 — Apply a disconnect policy for pathologically slow consumers.**

```js
// Track high-water breaches per socket
const slowStrikes = new Map();

setInterval(() => {
  for (const [id, socket] of io.sockets.sockets) {
    if (getBufferDepth(socket) > BUFFER_HIGH_WATER) {
      const strikes = (slowStrikes.get(id) || 0) + 1;
      slowStrikes.set(id, strikes);
      if (strikes >= 3) {
        metrics.increment('socket.disconnected', { reason: 'slow_consumer' });
        socket.disconnect(true);
        slowStrikes.delete(id);
      }
    } else {
      slowStrikes.delete(id);
    }
  }
}, 5000); // check every 5 seconds
```

### Phase 4: Wire the observability dashboard

**Step 10 — Collect the three core metrics.**

```js
// metrics.js — thin wrapper; swap the body for prom-client, statsd, etc.
const counters = {};
const gauges = {};

const metrics = {
  increment(name, tags = {}) {
    const key = name + JSON.stringify(tags);
    counters[key] = (counters[key] || 0) + 1;
  },
  gauge(name, value, tags = {}) {
    const key = name + JSON.stringify(tags);
    gauges[key] = value;
  },
  snapshot() {
    return { counters: { ...counters }, gauges: { ...gauges } };
  }
};

module.exports = metrics;
```

```js
// instrument.js — call once after io is created
function instrumentIO(io) {
  const transportCounts = { websocket: 0, polling: 0 };
  const disconnectReasons = {};

  io.on('connection', (socket) => {
    // Connection count
    metrics.gauge('sockets.connected', io.engine.clientsCount);

    // Transport at connection time
    const initialTransport = socket.conn.transport.name;
    transportCounts[initialTransport] = (transportCounts[initialTransport] || 0) + 1;
    metrics.gauge('transport.websocket', transportCounts.websocket);
    metrics.gauge('transport.polling', transportCounts.polling);

    // Track upgrade
    socket.conn.once('upgrade', () => {
      // Client upgraded from polling to WebSocket
      if (transportCounts.polling > 0) transportCounts.polling--;
      transportCounts.websocket++;
      metrics.gauge('transport.websocket', transportCounts.websocket);
      metrics.gauge('transport.polling', transportCounts.polling);
    });

    // Disconnect reasons
    socket.on('disconnect', (reason) => {
      disconnectReasons[reason] = (disconnectReasons[reason] || 0) + 1;
      metrics.gauge('sockets.connected', io.engine.clientsCount);
      metrics.increment('socket.disconnected', { reason });

      if (transportCounts[socket.conn.transport.name] > 0) {
        transportCounts[socket.conn.transport.name]--;
      }
      metrics.gauge('transport.websocket', transportCounts.websocket);
      metrics.gauge('transport.polling', transportCounts.polling);
    });
  });
}
```

**Step 11 — Expose as a metrics endpoint.**

```js
// In your Express/HTTP server
app.get('/metrics', (req, res) => {
  res.json(metrics.snapshot());
});
```

**Step 12 — Build the dashboard (or wire to Prometheus/Grafana).**

The three panels you need at minimum:

| Panel | Metric | Why |
|---|---|---|
| Live connection count | `sockets.connected` | Are clients connecting normally? |
| Transport split | `transport.websocket` / `transport.polling` | Polling clients cost 10× more CPU than WebSocket — a high polling % means your upgrade path is broken (often: a proxy stripping `Upgrade` headers) |
| Disconnect reasons | `socket.disconnected{reason}` by label | `ping timeout` spikes = worker overload or network. `transport close` spikes = client-side navigations, normal churn. `forced server close` = your code disconnecting deliberately. |

---

## Produce the artifact

The deliverable for this rung is a working Node.js server (single file or split into modules as below) that satisfies both requirements:

**Part A — Delivery layer** (`delivery-layer.js`)

```js
/**
 * Delivery layer artifact for Socket.IO L09.
 *
 * Guarantees:
 *   - Critical events are enqueued in an outbox with a UUID.
 *   - Server retries until client acks.
 *   - Client deduplicates via processed-Set.
 *   - Outbox survives reconnects within the same server process.
 *
 * Limitations (acknowledged):
 *   - Outbox is in-memory; dies on server restart. Production: use Redis + Sorted Set or Postgres.
 *   - Client dedup Set dies on tab refresh. Production: use localStorage or IndexedDB keyed by userId.
 *   - Identity is socket.id; production maps to authenticated userId via middleware from L06.
 */

const { Server } = require('socket.io');
const { createServer } = require('http');
const { v4: uuidv4 } = require('uuid');

const httpServer = createServer();
const io = new Server(httpServer, {
  connectionStateRecovery: { maxDisconnectionDuration: 120_000 },
});

// --- Outbox ---
const outbox = new Map(); // eventId -> { eventName, payload, ackedBy: Set<socketId> }

function enqueue(eventId, eventName, payload) {
  outbox.set(eventId, { eventName, payload, ackedBy: new Set(), ts: Date.now() });
}

function markAcked(eventId, socketId) {
  outbox.get(eventId)?.ackedBy.add(socketId);
}

function pendingFor(socketId) {
  return [...outbox.entries()]
    .filter(([, v]) => !v.ackedBy.has(socketId))
    .map(([id, v]) => ({ eventId: id, eventName: v.eventName, ...v.payload }));
}

// --- Critical send ---
function sendCritical(socket, eventName, payload) {
  const eventId = uuidv4();
  enqueue(eventId, eventName, payload);
  const withId = { ...payload, _eventId: eventId };

  socket.emit(eventName, withId, (ack) => {
    if (ack?.ok) markAcked(eventId, socket.id);
  });
}

// --- Connection handler ---
io.on('connection', (socket) => {
  console.log(`[connect] ${socket.id} recovered=${socket.recovered}`);

  // Replay un-acked events
  const pending = pendingFor(socket.id);
  console.log(`[replay] ${pending.length} events queued for ${socket.id}`);
  pending.forEach(({ eventId, eventName, ...payload }) => {
    socket.emit(eventName, { ...payload, _eventId: eventId }, (ack) => {
      if (ack?.ok) markAcked(eventId, socket.id);
    });
  });

  // Demo: send a critical event 2s after connect
  setTimeout(() => {
    sendCritical(socket, 'order:confirmed', { orderId: uuidv4(), amount: 49.99 });
  }, 2000);
});

httpServer.listen(3000, () => console.log('Delivery layer running on :3000'));
```

**Part B — Client-side dedup** (`public/client.js`)

```js
const socket = io();
const processed = new Set();

socket.on('order:confirmed', (data, callback) => {
  if (processed.has(data._eventId)) {
    console.log(`[dedup] skipping duplicate ${data._eventId}`);
    if (callback) callback({ ok: true });
    return;
  }
  processed.add(data._eventId);
  console.log('[order:confirmed]', data);
  // … real business logic here …
  if (callback) callback({ ok: true });
});
```

**Part C — Observability layer** (`observe.js`)

```js
/**
 * Observability artifact for Socket.IO L09.
 * Tracks: connection count, transport split (websocket vs polling), disconnect reasons.
 * Exposes /metrics as JSON; swap body for prom-client for Prometheus scraping.
 */

function attachObservability(io, app) {
  const state = {
    connected: 0,
    transport: { websocket: 0, polling: 0 },
    disconnectReasons: {},
    emitDropped: 0,
  };

  io.on('connection', (socket) => {
    state.connected = io.engine.clientsCount;
    const t = socket.conn.transport.name; // 'polling' or 'websocket'
    state.transport[t] = (state.transport[t] || 0) + 1;

    socket.conn.once('upgrade', () => {
      state.transport.polling = Math.max(0, state.transport.polling - 1);
      state.transport.websocket++;
    });

    socket.on('disconnect', (reason) => {
      state.connected = io.engine.clientsCount;
      state.disconnectReasons[reason] = (state.disconnectReasons[reason] || 0) + 1;
      const finalTransport = socket.conn.transport.name;
      state.transport[finalTransport] = Math.max(0, (state.transport[finalTransport] || 0) - 1);
    });
  });

  app.get('/metrics', (_req, res) => res.json(state));
}

module.exports = { attachObservability };
```

**Proof checklist:**

- [ ] Kill the server mid-emit, restart it — client reconnects and receives the event exactly once.
- [ ] Emit the same event twice with the same `_eventId` — the client processes it once.
- [ ] Connect a WebSocket client and a polling client; hit `/metrics` — transport split reflects reality.
- [ ] Call `socket.disconnect()` from server code; `/metrics` shows `"server namespace disconnect": 1`.
- [ ] Simulate a slow consumer (artificial delay in the client handler); observe `emitDropped` increment after the high-water threshold is breached.

---

## Pitfalls

**Pitfall 1: Treating Connection State Recovery as guaranteed delivery.**

CSR is a time-bounded in-process buffer. It covers the easy case (brief hiccup on a stable server). It does not cover: server restart, horizontal scale-out without a shared adapter, disconnects longer than `maxDisconnectionDuration`, or a client that never established an offset. Use CSR as an optimization layer on top of your outbox, not instead of it.

**Fix:** Always implement the outbox for critical events. Use CSR to reduce the number of retries the outbox needs to handle.

---

**Pitfall 2: Using socket.id as the durable identity key in the outbox.**

`socket.id` changes on every reconnect. If you key the outbox by `socket.id`, reconnects start with an empty slate and every pending event is orphaned.

**Fix:** After authentication (L06), attach `socket.data.userId` and use that as the outbox key. Map `userId → Set<eventId>` for the acked set.

---

**Pitfall 3: Growing the outbox forever.**

Without a TTL or explicit cleanup, the outbox accumulates entries for clients that have permanently disconnected (tab closed, user churned). In production, memory will grow unboundedly.

**Fix:** Add a TTL sweep:
```js
setInterval(() => {
  const cutoff = Date.now() - 24 * 60 * 60 * 1000; // 24 hours
  for (const [id, entry] of outbox) {
    if (entry.ts < cutoff) outbox.delete(id);
  }
}, 60_000);
```
In production, use a database with a TTL index (e.g., MongoDB's `expireAfterSeconds`, Redis `EXPIRE`).

---

**Pitfall 4: Checking `socket.conn.transport.socket.writableLength` on a polling transport.**

Polling transports do not have a persistent underlying TCP socket in the same way. `transport.socket` may be null between poll requests. Accessing it naively will throw.

**Fix:** Guard the transport type before reading writableLength:
```js
function getBufferDepth(socket) {
  if (socket.conn.transport.name === 'websocket') {
    return socket.conn.transport.socket?.writableLength ?? 0;
  }
  return 0; // polling: no persistent buffer to measure
}
```

---

**Pitfall 5: Emitting to slow consumers in a broadcast loop without backpressure.**

A common pattern: `io.to(room).emit('live-data', bigPayload)` fires once per second. One client on a 2G mobile connection is processing these at 0.1/second. The server doesn't know or care — it keeps emitting. Within minutes that client's buffer is gigabytes deep and your server is in memory trouble.

**Fix:** Use per-socket volatile sends for high-frequency fan-out:
```js
for (const [id, socket] of io.in(room).sockets) {
  if (getBufferDepth(socket) < BUFFER_HIGH_WATER) {
    socket.emit('live-data', bigPayload);
  } else {
    metrics.increment('emit.dropped', { reason: 'backpressure', room });
  }
}
```
Broadcasting to a room is convenient; it is also coarse-grained. Fan-out loops with per-socket checks are more code and the right answer for high-frequency data.

---

**Pitfall 6: Logging disconnect events without distinguishing their origin.**

Treating all `disconnect` events as errors will flood your error tracker with `"transport close"` events from clients who simply closed a tab. This is normal churn, not an error.

**Fix:** Build a classification map:

```js
const EXPECTED_REASONS = new Set([
  'client namespace disconnect',  // socket.disconnect() called on client
  'server namespace disconnect',  // socket.disconnect() called on server
  'transport close',              // tab closed, app backgrounded
]);

socket.on('disconnect', (reason) => {
  if (!EXPECTED_REASONS.has(reason)) {
    logger.error('unexpected disconnect', { socketId: socket.id, reason });
    metrics.increment('socket.error_disconnect', { reason });
  } else {
    metrics.increment('socket.normal_disconnect', { reason });
  }
});
```

---

**Pitfall 7: Counting `io.engine.clientsCount` as your connection metric.**

`clientsCount` is the number of Engine.IO connections, which includes sockets in the process of upgrading and sockets that are connected to a namespace. In a multi-namespace setup it may not map 1:1 to your application-level "active users" count.

**Fix:** Maintain your own application-level counter using `connection` and `disconnect` events on a specific namespace. For multi-node deployments, aggregate per-node counts via your adapter's metric hooks or via a shared Redis counter.

---

## Terms used

- **At-most-once delivery**: The guarantee that an event is delivered zero or one times, but never more than once. Socket.IO's default. Events can be lost; they are never duplicated.
- **At-least-once delivery**: The guarantee that an event is delivered one or more times. No events are lost; duplicates may occur. Requires acknowledgement + retry logic.
- **Exactly-once delivery**: The guarantee that an event is delivered exactly one time — no loss, no duplicates. Achieved by combining at-least-once delivery with idempotent processing (dedup) at the consumer.
- **Volatile event**: An event sent with `.volatile.emit(...)`. Silently dropped if the connection is not currently writable. Used for high-frequency data where only the latest value matters (positions, sensor readings).
- **Outbox pattern**: A server-side durable store of events that have been generated but not yet acknowledged by the recipient. Events are retried from the outbox until the recipient acks them.
- **Idempotent handler**: An event handler that produces the same outcome regardless of how many times it processes the same input. Required for safe replay in at-least-once systems.
- **Dedup set**: A client-side record of event IDs that have already been processed. Used to discard duplicates from replay without re-executing side effects.
- **Connection State Recovery (CSR)**: A Socket.IO v4.6+ feature that briefly buffers missed events on the server so a reconnecting client can receive them without an application-level outbox. Time-bounded; not durable across restarts.
- **Backpressure**: The condition where a consumer cannot process data as fast as the producer is generating it, causing buffers to grow. Without active management, leads to memory exhaustion.
- **`writableLength`**: A Node.js property on writable streams (including `net.Socket`) indicating the number of bytes currently buffered waiting to be flushed to the kernel. A proxy for backpressure depth.
- **High-water mark**: A threshold on buffer depth above which a producer should slow down, drop, or disconnect. Socket.IO has no built-in high-water mark; you define and enforce it.
- **Drop policy**: Backpressure response: silently skip emitting an event when the buffer exceeds the high-water mark. Best for non-critical high-frequency data.
- **Disconnect policy**: Backpressure response: forcibly disconnect a client whose buffer has been above the high-water mark for a sustained period. Best for chronic slow consumers in fan-out scenarios.
- **Transport split**: The ratio of clients using WebSocket transport vs. HTTP long-polling. A high polling ratio indicates a network or infrastructure problem (e.g., a proxy stripping `Upgrade` headers). Polling clients are significantly more expensive to serve.
- **Disconnect reason**: The string second argument to Socket.IO's `disconnect` event handler. Identifies whether the disconnect was client-initiated, server-initiated, a timeout, or a transport error. Essential for distinguishing normal churn from infrastructure problems.
- **`io.engine.clientsCount`**: The live count of Engine.IO connections on the current node. Not aggregated across cluster nodes. Not a substitute for application-level user counting.

---

## Going deeper

**Socket.IO delivery guarantees:** The official [Delivery Guarantees docs](https://socket.io/docs/v4/delivery-guarantees) and [Tutorial step 8](https://socket.io/docs/v4/tutorial/step-8) are concise and accurate.

**Connection State Recovery:** [Official docs](https://socket.io/docs/v4/connection-state-recovery) plus the v4.6.0 changelog for the implementation notes. Read the open GitHub issues around CSR failure modes — they are instructive.

**Backpressure in Node streams:** The Node.js stream documentation's section on backpressure is the authoritative source. The Socket.IO GitHub issue [#3158](https://github.com/socketio/socket.io/issues/3158) tracks the long-open request for first-class drain/backpressure support and is worth reading for the design discussion it contains.

**OpenTelemetry for Socket.IO:** Instrumenting with OpenTelemetry (traces + spans for each emit/receive) provides much richer observability than manual counters alone. The [OneUptime blog post on OpenTelemetry + Socket.IO](https://oneuptime.com/blog/post/2026-02-06-instrument-socketio-websockets-opentelemetry/view) shows a practical integration.

**Prometheus + Grafana:** Replace the JSON metrics endpoint from the artifact with [prom-client](https://github.com/siimon/prom-client) counters and gauges, and scrape with Prometheus. This gives you time-series dashboards, alerting, and the ability to correlate Socket.IO metrics with Node.js heap/GC metrics from the same scrape.

**Practice tasks:**
1. Replace the in-memory outbox with a Redis Sorted Set (score = timestamp, member = eventId + payload). Verify it survives server restart.
2. Add a `socket.data.userId` lookup (from L06 auth middleware) and use userId as the outbox key. Verify a user reconnecting from a new browser receives pending events.
3. Build a Grafana dashboard with three panels: connection count over time, transport split over time, disconnect reason breakdown as a table. Alert when `ping timeout` disconnects exceed 5% of total disconnects.

**Bridge to L10:** You have now hardened Socket.IO from the inside — delivery, backpressure, observability. The final rung asks a harder question: should you be using Socket.IO at all? The architect's move is knowing when every technique in this guide is the right answer, and when the right answer is something entirely different — a different protocol, a different topology, or deliberately no persistent connections. That is Rung 10.
