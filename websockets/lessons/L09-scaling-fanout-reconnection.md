# L09 — Horizontal Scale: Fan-Out, Sticky Sessions, and Reconnection

> **One box into a fleet**: route messages across nodes via a backplane, decide between sticky sessions and stateless reconnection, and design resync that survives node loss without a reconnection storm.

**Tier:** Expert  ·  **Lesson handle:** Run two server instances behind a load balancer with a pub/sub backplane so a message published on node A reaches a subscriber on node B, then kill a node and show clients reconnect with backoff-plus-jitter and resync missed state.

---

## Intuition

Imagine a hotel with a thousand guest rooms and a single front-desk phone. Every message from staff goes through that one phone. It works fine until the desk is swamped and the phone explodes — at which point you hire more desks. But now guests don't know which desk to call, and a message sent to one desk never reaches the other desks' guests.

WebSocket scale has exactly this problem. Each WebSocket connection is a stateful, long-lived socket held in memory on a specific process. You can't round-robin your way out of it the way you can with stateless HTTP, because a client in the middle of a live session is bound to the process that accepted its upgrade handshake. When you add a second process, that second desk knows nothing about the guests connected to the first.

The solution is a backplane: a shared message bus that all desks subscribe to. When desk A gets a message, it publishes to the bus; all desks — including A — receive it and relay it to whichever guests are sitting in front of them. The desks are now interchangeable relays, not single points of ownership.

Getting this right requires thinking through three distinct problems:

1. **Routing incoming connections** — do clients always land on the same node (sticky sessions), or can any node serve any client (stateless)?
2. **Fan-out** — how does a message authored on one node reach subscribers on every other node?
3. **Reconnection and resync** — when a node dies mid-session, how do clients reconnect without stampeding the cluster and without missing or duplicating messages?

These problems compound each other. A naive sticky-session setup simplifies routing but makes node failure catastrophic. A stateless setup requires externalizing more state but enables graceful failover. Neither choice is free.

---

## What's actually happening

### The fundamental constraint: connections are node-local

A WebSocket connection is a file descriptor on the operating system. The kernel owns it; the process owns the kernel's reference to it. There is no mechanism — not load balancers, not shared memory, not anything short of connection migration at the kernel level (which is not a practical option) — to move a live WebSocket connection from one process to another. Every abstraction that "scales WebSockets" is a work-around for this constraint.

### Sticky sessions: the pragmatic starting point

Sticky sessions (also called session affinity) tell your load balancer to pin each client to the same upstream server for the duration of its session. Two mechanisms exist:

- **IP-hash affinity**: the load balancer hashes the client IP and consistently routes to one upstream. Simple, zero-config on the client. Breaks for clients behind CGNAT (many share one IP) and makes load distribution lopsided.
- **Cookie-based affinity**: on the first response, the load balancer sets a cookie (e.g., `SERVERID`). Every subsequent request from that client, including the WebSocket upgrade, carries the cookie, which the balancer uses to route to the correct upstream. More reliable per-client identity; requires HTTPS to avoid cookie leakage.

Sticky sessions buy you simplicity: all session state stays in the process's memory, no external store required. The cost is fragility: when the pinned node drains or dies, every client it owns loses its session at once, and there is no fallback because no other node has the state.

HAProxy supports both cookie and IP-hash affinity for WebSocket backends. nginx `ip_hash` and `sticky` module provide similar guarantees. AWS ALB and GCP Cloud Load Balancing both offer cookie-based stickiness with configurable durations — check the current docs for exact configuration syntax as it changes across versions.

### Stateless reconnection: externalize everything

The higher-scale and more resilient alternative is to design each server node as a dumb relay: it holds live sockets but trusts no state that isn't also in shared storage. On reconnect after node loss, the client lands on any available node, presents a session token or connection ID, and the new node reconstructs context from the external store (typically Redis, a relational database, or a dedicated session store).

This requires discipline:
- Subscription lists ("this client is in rooms X, Y, Z") live in Redis, not in the process's memory Map.
- User authentication state is re-verified per reconnect, not cached in the socket's closure.
- Sequence numbers and cursors are stored durably, not only in-process.

The cost is latency for every state lookup and write. The benefit is that any node can serve any client, load balancers can freely distribute reconnections, and rolling deploys drain nodes without losing sessions.

### The pub/sub backplane

The backplane is the mechanism that makes fan-out work across nodes. When node A needs to deliver a message to a room that has subscribers on node B, it publishes the message to the backplane; node B, subscribed to that room's channel, receives the message and delivers it to its local sockets.

**Redis pub/sub** is the most common first choice. Every server instance maintains a long-running subscriber connection to Redis (separate from the publisher connection — Redis requires this because a subscribed connection enters a mode that only accepts pub/sub commands). When a message arrives from a client, the instance publishes to `channel:roomname`. Every instance subscribed to that channel receives the message and relays it to local sockets in that room.

Key Redis pub/sub properties to internalize:
- **Fire and forget**: Redis does not buffer pub/sub messages. If a subscriber connection is momentarily broken, those messages are gone. This is acceptable for ephemeral state (cursor positions, typing indicators) but not for durable events.
- **No backpressure**: Redis pub/sub does not slow down publishers when subscribers are slow. This can cause memory spikes in slow subscribers — the same backpressure problem from L07 now appears at the infrastructure layer.
- **Separate subscribe and publish connections**: the node-redis and ioredis clients both require dedicated connection objects for subscribe vs. publish. Attempting to publish on a subscribed connection returns an error.

**Redis Streams** (a different Redis data structure) add durability, consumer groups, and replay — at the cost of more application code. They are appropriate when messages cannot be lost, e.g., a collaborative document's operation log.

**NATS** is a purpose-built message broker that is lighter-weight than Kafka and well-suited to WebSocket fan-out. It supports pub/sub, request/reply, and queue groups (for load-balanced message distribution among instances). NATS JetStream adds persistence and replay. NATS's operational simplicity makes it popular for WebSocket backplanes when Redis's pub/sub limitations start biting.

**Apache Kafka** is appropriate when you need guaranteed delivery, ordered partitions, and durable replay over hours or days — e.g., a financial system that replays trade events on client reconnect. Kafka's overhead (ZooKeeper/KRaft, topic management, consumer group protocol) is overkill for most WebSocket fan-out. Prefer Redis Streams or NATS unless you already have Kafka in your stack.

**Managed services** (Ably, Pusher, PubNub, Firebase Realtime Database, AWS API Gateway WebSockets) abstract the backplane entirely. They handle routing, fan-out, and reconnection for you. The trade-off is vendor lock-in, per-message pricing that can become expensive at high volume, and reduced control over delivery semantics. Check current pricing pages — these numbers change frequently.

### Room and channel routing

A backplane is most efficient when each node subscribes only to the channels relevant to its local connections, not every channel in the system. This requires routing logic:

- When a client joins room `game:42`, the server stores `client_id → {socket, rooms: [game:42]}` locally and, if using stateless reconnection, also writes `room:game:42 → {node_id: A, socket_id: ...}` to Redis.
- The node calls `redis.subscribe('room:game:42')` on its subscriber connection.
- When a message arrives for `game:42`, the node publishes to `room:game:42`; all subscribed nodes relay to their local members.
- When the last client leaves a room on a node, the node calls `redis.unsubscribe('room:game:42')` to stop receiving fan-out for a room it no longer serves.

This per-node subscription model keeps backplane traffic O(active rooms on this node), not O(all rooms in the system). At millions of subscriptions, this distinction is the difference between a functioning backplane and one that melts under the weight of irrelevant traffic.

```mermaid
sequenceDiagram
    participant ClientA
    participant NodeA
    participant Redis
    participant NodeB
    participant ClientB
    ClientA->>NodeA: publish message, room game:42
    NodeA->>Redis: PUBLISH room:game:42
    Redis-->>NodeA: pmessage room:game:42
    Redis-->>NodeB: pmessage room:game:42
    NodeA->>ClientA: deliver to local subscribers
    NodeB->>ClientB: deliver to local subscribers
```
*The publishing node gets its own message back from Redis just like every other subscribed node — there is no special-casing of the origin.*

### Reconnection: exponential backoff with jitter

When a node dies or a network partition severs connections, every affected client attempts to reconnect. Without coordination, all of them hammer the cluster at the same moment — the thundering herd.

The canonical solution is exponential backoff with full jitter:

```
attempt = 0
cap = 30_000       // ms; never wait longer than this
base = 500         // ms; initial backoff

function delay():
    return random_between(0, min(cap, base * 2^attempt))

loop:
    attempt++
    wait(delay())
    try to connect
    if connected: attempt = 0
```

The key insight: `random_between(0, cap)` ("full jitter") spreads reconnections uniformly across the time window. "Equal jitter" (half the backoff deterministic, half random) is also acceptable. Avoid no jitter and avoid "decorrelated jitter" (which can grow unboundedly) unless you have a specific reason. The AWS architecture blog post "Exponential Backoff and Jitter" (2015, still the canonical reference) names the patterns precisely.

Properties to configure:
- **Base interval**: 500ms–1s is typical. Too low means clients retry before the server is ready; too high means perceived responsiveness suffers.
- **Cap**: 30s is a common ceiling. Beyond that, users think the app is broken.
- **Max attempts**: either a hard limit (give up after N attempts and show an error) or indefinite with escalating backoff. Indefinite is appropriate for background data services; definitive failure messages are better for interactive UIs.
- **Jitter scope**: full jitter (0 to cap) provides the most spread. Apply it to the entire computed delay, not just a small fraction, or the spread is insufficient.

### State resynchronization

When a client reconnects after a gap — whether seconds or minutes — it has missed messages. The correct resync strategy depends on what you need to preserve.

**Option 1 — Snapshot on connect.** On (re)connect, the server pushes the full current state. The client discards its stale local state and replaces it. Simple to implement. Expensive for large state. Appropriate for small documents, presence lists, leaderboards.

**Option 2 — Sequence numbers + replay.** Every message from the server carries a monotonically increasing sequence number scoped to a room or stream. The client tracks the last-seen sequence. On reconnect, it sends: `{ type: "resume", last_seq: 4217 }`. The server replays everything after 4217. Requires the server to buffer a window of recent messages (e.g., the last 60 seconds or last 1000 events). If the client is too far behind the buffer, fall back to a full snapshot. This pattern appears verbatim in systems like Figma's multiplayer protocol.

**Option 3 — Cursor-based resumption.** More general than sequence numbers: the client holds an opaque cursor (an encoded timestamp, a Kafka offset, a Redis Streams ID). On reconnect it sends the cursor; the server seeks to that position in the event log. This works naturally with Redis Streams, Kafka, and NATS JetStream, which all have built-in seek semantics.

**Option 4 — Last-write-wins / CRDT.** For collaborative state where the document itself encodes history (Yjs, Automerge), the resync is just merging the client's local state with the server's current state. No message log needed. This is the most sophisticated approach but requires using a CRDT-aware data model throughout.

**Idempotency.** Whatever resync strategy you use, messages replayed during resync may be delivered again to a client that already received them before the disconnect. Every message should carry a stable ID. The client deduplicates against a seen-IDs set (bounded in size; evict old entries). This prevents a missed 10-message gap from being re-processed as 10 new events. At-least-once delivery plus client-side deduplication gives you effective exactly-once semantics without requiring the server to maintain per-client ack state.

---

## The workflow (copy this)

This procedure runs two Node.js WebSocket server instances behind a local reverse proxy, with Redis as the pub/sub backplane, and demonstrates cross-node fan-out and reconnect-with-resync.

### Prerequisites

- Node.js 18+
- Redis running locally (`redis-server`), or Docker: `docker run -p 6379:6379 redis`
- `npm install ws ioredis`
- A simple reverse proxy — use `nginx` locally, or just test both ports directly

### Step 1 — The server node

Create `server.js`. Each instance is identical; distinguish them by `PORT` environment variable.

```js
// server.js
const WebSocket = require('ws');
const Redis = require('ioredis');

const PORT = parseInt(process.env.PORT || '8080', 10);
const NODE_ID = `node-${PORT}`;

// Separate connections: one for subscribing, one for publishing.
const sub = new Redis();  // stays in subscribe mode
const pub = new Redis();  // used for PUBLISH and other commands

// Local registry: roomName -> Set of WebSocket objects on THIS node
const rooms = new Map();

// Subscribe to all room channels at startup.
// In production, subscribe/unsubscribe dynamically as clients join/leave.
sub.psubscribe('room:*', (err) => {
  if (err) throw err;
  console.log(`[${NODE_ID}] subscribed to room:* backplane`);
});

// When a message arrives on the backplane, fan it out to local sockets.
sub.on('pmessage', (_pattern, channel, rawMessage) => {
  const roomName = channel.replace('room:', '');
  const members = rooms.get(roomName);
  if (!members) return;
  for (const ws of members) {
    if (ws.readyState === WebSocket.OPEN) {
      ws.send(rawMessage);
    }
  }
});

const wss = new WebSocket.Server({ port: PORT });

wss.on('connection', (ws, req) => {
  console.log(`[${NODE_ID}] client connected`);
  ws.currentRoom = null;
  ws.lastSeq = 0;

  ws.on('message', (data) => {
    let msg;
    try { msg = JSON.parse(data); } catch { return; }

    if (msg.type === 'join') {
      // Client joins a room, optionally with a last-seen sequence.
      const { room, lastSeq } = msg;
      ws.currentRoom = room;
      ws.lastSeq = lastSeq || 0;

      if (!rooms.has(room)) rooms.set(room, new Set());
      rooms.get(room).add(ws);

      console.log(`[${NODE_ID}] joined room=${room} lastSeq=${ws.lastSeq}`);

      // Resync: replay any buffered messages after lastSeq.
      // (Requires a server-side message buffer; simplified here.)
      replayMissed(ws, room, ws.lastSeq);

    } else if (msg.type === 'publish') {
      const { room, text } = msg;
      const envelope = JSON.stringify({
        seq: nextSeq(room),
        from: NODE_ID,
        text,
      });
      // Publish to the backplane; ALL nodes (including this one) fan out.
      pub.publish(`room:${room}`, envelope);
    }
  });

  ws.on('close', () => {
    if (ws.currentRoom && rooms.has(ws.currentRoom)) {
      rooms.get(ws.currentRoom).delete(ws);
    }
  });
});

// Sequence counter and simple in-memory buffer per room.
const seqCounters = new Map();
const messageBuffers = new Map();  // room -> [{seq, envelope}], max 200

function nextSeq(room) {
  const n = (seqCounters.get(room) || 0) + 1;
  seqCounters.set(room, n);
  return n;
}

function replayMissed(ws, room, afterSeq) {
  const buffer = messageBuffers.get(room) || [];
  const missed = buffer.filter(e => e.seq > afterSeq);
  for (const { envelope } of missed) {
    if (ws.readyState === WebSocket.OPEN) ws.send(envelope);
  }
}

// Hook into pmessage to also buffer messages for replay.
sub.on('pmessage', (_pattern, channel, rawMessage) => {
  const roomName = channel.replace('room:', '');
  const parsed = JSON.parse(rawMessage);
  if (!messageBuffers.has(roomName)) messageBuffers.set(roomName, []);
  const buf = messageBuffers.get(roomName);
  buf.push({ seq: parsed.seq, envelope: rawMessage });
  if (buf.length > 200) buf.shift();  // rolling window
});

console.log(`[${NODE_ID}] WebSocket server listening on :${PORT}`);
```

### Step 2 — Run two nodes

```bash
PORT=8080 node server.js &
PORT=8081 node server.js &
```

### Step 3 — The client with backoff-plus-jitter reconnection

Create `client.js`:

```js
// client.js — reconnects with full-jitter exponential backoff
const WebSocket = require('ws');

const SERVER_URL = process.env.SERVER || 'ws://localhost:8080';
const ROOM = 'demo-room';

let attempt = 0;
const BASE_MS = 500;
const CAP_MS = 30_000;
let lastSeq = 0;  // tracks last received sequence for resync

function jitteredDelay() {
  const exp = Math.min(CAP_MS, BASE_MS * Math.pow(2, attempt));
  return Math.random() * exp;  // full jitter: uniform [0, exp)
}

function connect() {
  const ws = new WebSocket(SERVER_URL);

  ws.on('open', () => {
    attempt = 0;  // reset on success
    console.log(`[client] connected to ${SERVER_URL}`);
    ws.send(JSON.stringify({ type: 'join', room: ROOM, lastSeq }));
  });

  ws.on('message', (data) => {
    const msg = JSON.parse(data);
    if (msg.seq && msg.seq > lastSeq) {
      lastSeq = msg.seq;
    }
    console.log(`[client] seq=${msg.seq} from=${msg.from}: ${msg.text}`);
  });

  ws.on('close', (code, reason) => {
    attempt++;
    const delay = jitteredDelay();
    console.log(`[client] disconnected (${code}). Retry #${attempt} in ${Math.round(delay)}ms`);
    setTimeout(connect, delay);
  });

  ws.on('error', () => {});  // 'error' always precedes 'close'; handle in 'close'
}

connect();
```

### Step 4 — Publish from node A, receive on node B

Open a third terminal and send a publish command directly to node A:

```js
// publish.js — send one message to node A
const WebSocket = require('ws');
const ws = new WebSocket('ws://localhost:8080');
ws.on('open', () => {
  ws.send(JSON.stringify({ type: 'join', room: 'demo-room' }));
  setTimeout(() => {
    ws.send(JSON.stringify({ type: 'publish', room: 'demo-room', text: 'hello from node A' }));
    ws.close();
  }, 100);
});
```

Run `client.js` against `ws://localhost:8081` (node B). Publish via `publish.js` to node A. You should see the message arrive on the client connected to node B — proving fan-out crossed nodes via Redis.

### Step 5 — Kill node A, observe backoff-plus-jitter resync

1. Start `client.js` against node A (`SERVER=ws://localhost:8080 node client.js`).
2. Let a few messages accumulate so `lastSeq > 0`.
3. Kill node A: `kill <pid-of-node-A>`.
4. Watch the client log: it should print successive retry attempts with different delays (jitter in action). Because the delays are random, the retries won't be synchronized across multiple clients.
5. Start node A again (`PORT=8080 node server.js`). The client reconnects and sends `{ type: 'join', lastSeq: N }`. The server replays missed messages from its buffer.

---

## Produce the artifact

Fill in this decision template whenever you are scaling a WebSocket service horizontally. Answer each question before writing a line of infrastructure code.

```
WebSocket Scale Decision Template
==================================

1. Connection affinity
   [ ] Sticky sessions (cookie or IP hash)
       - Load balancer: _______________
       - Affinity mechanism: [ ] cookie [ ] IP hash
       - Drain strategy on deploy: _______________
       - Acceptable on node failure: yes / no / acceptable-with-fast-reconnect
   [ ] Stateless (any node can serve any client)
       - Session store: [ ] Redis [ ] relational DB [ ] _______________
       - Subscription list externalized: yes / no
       - Auth re-verification on reconnect: yes / no

2. Backplane choice
   [ ] Redis pub/sub
       - Fire-and-forget acceptable: yes / no
       - Subscriber connection per node: yes (required)
       - Channel naming convention: _______________
   [ ] Redis Streams
       - Consumer group per node: yes / no
       - Replay window: ___ seconds / ___ events
   [ ] NATS (core pub/sub or JetStream)
   [ ] Apache Kafka
   [ ] Managed (Ably / Pusher / AWS API GW / _____)
       - Per-message cost at peak volume: acceptable / check-current-pricing
   Reason for choice: _______________

3. Room/channel routing
   - Subscribe dynamically (per room join) or statically (all channels): ___
   - Unsubscribe when last local member leaves: yes / no
   - Max rooms per node estimate: _______________

4. Reconnection parameters
   - Base delay: ___ ms
   - Cap: ___ ms (recommended ≤ 30 000)
   - Jitter type: [ ] full jitter [ ] equal jitter
   - Max attempts: [ ] unlimited [ ] hard limit of ___
   - Error displayed to user after ___ failed attempts

5. State resync on reconnect
   - Resync strategy: [ ] full snapshot [ ] seq-number replay [ ] cursor/offset [ ] CRDT merge
   - Message buffer size: ___ events or ___ seconds
   - Buffer overflow fallback: _______________
   - Client deduplication: [ ] seen-IDs set [ ] idempotent receiver [ ] not required
   - Idempotency key: _______________

6. Observability
   - Metric: active connections per node (gauge)
   - Metric: backplane publish latency (histogram)
   - Metric: reconnect attempts per second (counter)
   - Metric: resync replay depth (histogram: messages replayed per reconnect)
   - Alert: node connection count diverges > X% across fleet
```

---

## Pitfalls

### Forgetting that Redis pub/sub drops messages on subscriber downtime

If a node loses its connection to Redis — even briefly — it misses every message published in that window. There is no Redis-side buffer for pub/sub. The fix: use Redis Streams or NATS JetStream if durability matters; ensure your reconnect logic to Redis itself is aggressive (ioredis has built-in retries, tune them); log dropped-subscriber events so you know when it happens.

### Publishing on a subscribed connection

Redis raises an error if you call `PUBLISH` on a connection that is in subscriber mode. Every ioredis and node-redis example that does this wrong will fail silently or throw at runtime. Always maintain two separate Redis client instances: one dedicated to `subscribe`/`psubscribe`, and one for everything else.

### Synchronized backoff (thundering herd)

The anti-pattern: `delay = BASE * 2^attempt` with no jitter. Ten thousand clients, all disconnected simultaneously, all retry at exactly 500ms, then 1000ms, then 2000ms. The server receives tsunami waves instead of steady drizzle. The fix: add full jitter as shown in the workflow. This is not optional — it is the difference between a cluster that recovers and one that amplifies the outage.

### Sticky sessions masking the need for a backplane

Teams often add sticky sessions, find everything works, and ship. Six months later they hit a problem — a node dies, a rolling deploy disconnects a third of their users, or the hot-shard IP-hash effect pins 40% of traffic to one node. Sticky sessions are a starting point, not an architecture. Plan the backplane migration before you need it.

### Not unsubscribing from empty rooms

If your nodes subscribe to Redis channels per room and never unsubscribe when rooms become empty, each node accumulates a growing set of active subscriptions. Over time, every fan-out message traverses every subscription, and the per-message cost grows with the number of rooms ever seen, not rooms currently active. Unsubscribe when the last local member leaves a room. This requires reference counting local members per room per node.

### Replay creating duplicates

If the client tracks `lastSeq` but the client's local state already includes some messages that will be replayed (because the client processed them before the disconnect), replaying will duplicate them. The fix is client-side deduplication: maintain a small bounded set of recently seen message IDs, and skip processing any message whose ID is already in the set.

### Buffer overflow forcing full snapshot more than intended

If a client was offline for 5 minutes but your server-side buffer only holds 60 seconds of messages, the client will always receive a full snapshot rather than a delta, even for short outages. Size your buffer for your 99th-percentile reconnect duration, not the average. This is application-specific: a collaborative document editor needs a longer buffer than a live sports score ticker.

### Sequence numbers that are not globally ordered per room

Sequence numbers only help if they are monotonically increasing within a room's stream. If two node instances are each maintaining their own `seqCounter` for the same room, you get interleaved sequences (node A emits 1, 3, 5; node B emits 2, 4, 6) and the client cannot determine what it missed. Fix: sequence numbers must be assigned by a single authority — either the backplane itself (Redis Streams auto-generates IDs; Kafka partitions are ordered), or a single atomic Redis counter incremented via INCR before each publish.

---

## Terms used

- **Sticky session (session affinity)**: a load balancer policy that routes all requests from a given client to the same upstream server, implemented via cookie or IP hash.
- **Backplane**: a shared message bus (Redis, NATS, Kafka, etc.) that all server nodes publish to and subscribe from, enabling cross-node fan-out without direct server-to-server connections.
- **Fan-out**: the act of delivering one message to every subscriber of a room or channel, potentially spread across many nodes.
- **Pub/sub**: publish/subscribe messaging pattern. Publishers emit to a channel without knowledge of subscribers; the broker delivers to all current subscribers.
- **Redis pub/sub**: Redis's built-in publish/subscribe primitive. Fire-and-forget; no persistence; requires separate subscriber and publisher connections.
- **Redis Streams**: a Redis data structure supporting durable, ordered, consumer-group-capable event logs; a step up from pub/sub when message persistence or replay is required.
- **NATS**: a lightweight, cloud-native message broker supporting pub/sub, request/reply, and JetStream (durable streams). Lower operational overhead than Kafka; commonly chosen as a WebSocket backplane.
- **Thundering herd**: the failure mode where many clients reconnect simultaneously after an outage, overloading the server with handshake traffic before it can serve messages.
- **Exponential backoff**: a reconnection delay strategy that doubles the wait time after each failed attempt, giving the server progressively more time to recover.
- **Full jitter**: a variant of exponential backoff where the actual delay is chosen uniformly at random between zero and the computed backoff cap. Spreads reconnection attempts across time to prevent thundering herd.
- **Sequence number**: a monotonically increasing integer attached to each message in a stream, enabling clients to detect and request replay of any gap.
- **Cursor / offset**: a generalization of sequence number: an opaque token that encodes a position in an event log (a Kafka offset, a Redis Streams ID, a timestamp), used by the server to seek to the client's last-known position on reconnect.
- **Snapshot-plus-delta**: a resync strategy where the server sends the full current state on connect (snapshot) and then delivers incremental changes (deltas) thereafter. On reconnect after a short gap, only deltas are sent; after a long gap or buffer overflow, a fresh snapshot is sent.
- **Idempotency**: the property of an operation that can be applied multiple times without changing the result beyond the first application. A message handler is idempotent if processing the same message twice produces the same outcome as processing it once.
- **At-least-once delivery**: a delivery guarantee where the system ensures a message is delivered one or more times but never zero times. Requires the receiver to deduplicate.
- **Rolling window buffer**: a fixed-size FIFO queue on the server that stores the last N messages (or last T seconds), enabling replay to reconnecting clients without unbounded memory growth.
- **Room routing**: the practice of organizing WebSocket subscriptions into named groups (rooms, channels, topics) so that a message published to a room is delivered only to subscribers of that room, not to every connected client.
- **CRDT (Conflict-free Replicated Data Type)**: a data structure designed to be merged from multiple sources without conflict, enabling stateful resync without a canonical log. Used in collaborative editing systems like Yjs and Automerge.

---

## Going deeper

**Read next:**
- The AWS Architecture Blog post "Exponential Backoff and Jitter" (2015) is the canonical treatment of backoff strategies with rigorous analysis of each variant.
- The Redis documentation on Pub/Sub versus Streams explains the durability and consumer-group differences between the two primitives — important before choosing which to use as your backplane.
- The NATS documentation on JetStream covers durable consumers, replay, and ack semantics — the pieces that Redis Streams also provides, but with a different operational model.
- Socket.IO's `@socket.io/redis-adapter` source is worth reading as a production-grade reference for how rooms, namespace routing, and cross-node delivery are implemented on top of Redis pub/sub.
- The Figma blog post "How Figma's multiplayer technology works" describes sequence-number-based resync in a production system at scale.

**Practice next:** Add a connection-count gauge metric (exported to Prometheus or logged) and a backplane-publish-latency histogram to the server in the workflow above. Observe how connection counts diverge across nodes without sticky sessions, and how they equalize after a restart. This sets the observability foundation for the final rung.

**Bridge to L10:** You now know how to route messages across a fleet and how to reconnect clients gracefully. The final lesson asks what happens when the fleet is under attack or partial failure — hostile clients, proxy quirks, per-node capacity limits, security, and the deploy strategy that keeps a stateful connection fleet healthy without ever dropping a session.
