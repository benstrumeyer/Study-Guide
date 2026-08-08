# Scaling Out: Adapters, Redis, and Sticky Sessions

> **The single-server illusion ends here**: horizontal scaling requires two independent pieces — an adapter for cross-node messaging and sticky sessions for the handshake — and neither substitutes for the other.

**Tier:** Expert  ·  **Lesson handle:** Stand up two or more Socket.IO nodes behind a load balancer with sticky sessions and a Redis adapter, prove a broadcast from node A reaches a client on node B, then demonstrate the `{"code":1,"message":"Session ID unknown"}` failure that appears when affinity is removed.

---

## Intuition

Picture a hotel intercom system. Each floor has its own intercom panel that only reaches rooms on that floor. If a guest on floor 3 calls the front desk and the call is routed to floor 2's panel, the front-desk operator has no idea who that guest is — their room isn't registered there. The front desk hangs up with a curt "unknown room."

That's your Socket.IO cluster without sticky sessions.

Now imagine the hotel installs a central switchboard (Redis) that every floor's panel publishes to and subscribes from. When the front desk broadcasts "breakfast is ready," every floor's panel receives it and relays it to all occupied rooms — even rooms the front desk has never spoken with directly. The switchboard doesn't replace the floor panels; it connects them.

That's your adapter.

Two separate problems. Two separate solutions. Both are mandatory. Neither is optional.

The mistake almost every engineer makes the first time is believing that adding a Redis adapter means they no longer need sticky sessions. They are solving different things. The adapter solves **cross-node broadcast**. Sticky sessions solve **handshake coherence**. You need both unless you disable HTTP long-polling entirely (more on that later).

---

## What's actually happening

### Why a single-node model breaks immediately

When you run `socket.io` on a single process, every socket object lives in the same in-memory map. When you call `io.to("room-42").emit("update", data)`, the server walks that map, finds every socket in `room-42`, and writes to each one. Simple.

Spin up a second process. Now each process has its own independent in-memory map. Client A connects to node 1. Client B connects to node 2. When node 1 calls `io.to("room-42").emit(...)`, it only touches its own map. Client B never gets the event. The cluster has silently split into two islands.

This is not a configuration error. It is the fundamental consequence of room state being per-process. The adapter layer exists specifically to bridge those islands.

### The adapter abstraction

Socket.IO defines an `Adapter` interface that sits between the high-level API (`io.emit`, `io.to(room).emit`, etc.) and the actual socket writes. The default `InMemoryAdapter` just does the in-process lookup. A distributed adapter replaces that lookup with a publish-subscribe mechanism that fans out to all nodes.

When you call `io.to("room-42").emit("update", data)` on node 1 with a Redis adapter installed:

1. Node 1 serializes the event and **publishes** it to a Redis channel (e.g., `socket.io#/#room-42#`).
2. Every other node is **subscribed** to that channel (or a wildcard thereof) and receives the message.
3. Each receiving node looks up which of its locally-connected sockets are in `room-42` and delivers the event to them.
4. Node 1 also delivers to its own local sockets in that room.

The result: a message from any node reaches every socket in the room, regardless of which node they connected to.

```mermaid
sequenceDiagram
    participant ClientA
    participant NodeA as Node A
    participant Redis
    participant NodeB as Node B
    participant ClientB
    ClientA->>NodeA: emit "broadcast-to-room"
    NodeA->>Redis: publish to room channel
    Redis-->>NodeA: deliver to locally-connected sockets
    Redis-->>NodeB: deliver to subscribed node
    NodeB->>ClientB: emit "room-message" to local socket
    NodeA->>ClientA: emit "room-message" to local socket
```
*Redis Pub/Sub is the switchboard between the floor panels — neither node needs to know the other's local socket map.*

### The two Redis adapter flavors

**`@socket.io/redis-adapter` (Pub/Sub adapter):** The original. Uses Redis Pub/Sub. Each Socket.IO server publishes to and subscribes from Redis channels. Simple and battle-tested. The weakness: if the Redis connection is severed, in-flight broadcasts are silently dropped. The server does not buffer or retry; it just loses the messages.

**`@socket.io/redis-streams-adapter` (Streams adapter):** Newer. Uses Redis Streams (`XADD`/`XREAD`) instead of Pub/Sub. Because streams are a persistent log, a node that temporarily loses its Redis connection can **resume from its last offset** when it reconnects, recovering any messages it missed. This is materially more durable than the Pub/Sub approach and is the better default for new deployments. It also works with Valkey (the open-source Redis fork).

### Why sticky sessions are still required

Engine.IO (the transport layer underneath Socket.IO) starts every connection with an HTTP long-polling handshake. During that handshake, the server generates a session ID (`sid`) and stores it in its own in-memory Engine.IO session store. That `sid` is returned to the client, which then includes it in every subsequent polling request as a query parameter.

If the next polling request hits a **different node** — one that has no record of that `sid` — Engine.IO responds with HTTP 400 and body `{"code":1,"message":"Session ID unknown"}`. The connection attempt fails.

Sticky sessions (also called session affinity) ensure that every request belonging to a given Engine.IO session is routed to the **same backend node** for the lifetime of that session. The key insight: this is a property of the **transport negotiation phase**, not the high-level Socket.IO API. After the upgrade to WebSocket succeeds, the client and server communicate over a single persistent TCP connection, so the load balancer is mostly out of the picture — but the initial HTTP phase is fragile.

**The clean escape hatch:** if you set `transports: ["websocket"]` on the client (disabling HTTP long-polling entirely), the Engine.IO session is established over the WebSocket connection directly and never touches the polling path. In that case you do not technically need sticky sessions. But you lose the polling fallback and you accept that environments that can't upgrade will simply fail to connect. This is a valid tradeoff for internal tooling but generally unacceptable for public-facing products.

### The cookie mechanism

Socket.IO sets an `io` cookie on the HTTP response during the handshake (e.g., `io=G4J3Ci0cNDWd_Fz-AAAC`). Load balancers that support cookie-based affinity (HAProxy, AWS ALB, nginx via third-party module) can use this cookie to pin subsequent requests to the originating backend. This is the most reliable affinity mechanism because it survives IP changes (mobile clients roaming between networks).

IP-hash-based affinity (`ip_hash` in nginx) is simpler to configure but breaks for clients behind CGNAT, corporate proxies, or mobile networks — all of which change the apparent source IP frequently. Prefer cookie-based affinity in production.

---

## The workflow (copy this)

This walkthrough builds a two-node cluster with sticky sessions (nginx) and a Redis Pub/Sub adapter, demonstrates a cross-node broadcast, then proves the affinity-removed failure.

**Prerequisites:** Node.js, Docker (for Redis and nginx), npm.

### Step 1 — Project scaffold

```bash
mkdir socketio-cluster && cd socketio-cluster
npm init -y
npm install socket.io @socket.io/redis-adapter ioredis
npm install --save-dev concurrently
```

### Step 2 — Server code (`server.js`)

```js
const { createServer } = require("http");
const { Server } = require("socket.io");
const { createAdapter } = require("@socket.io/redis-adapter");
const { Redis } = require("ioredis");

const PORT = parseInt(process.env.PORT, 10) || 3001;
const NODE_ID = process.env.NODE_ID || "node-unknown";

const httpServer = createServer((req, res) => {
  // Health check
  if (req.url === "/health") {
    res.writeHead(200);
    res.end(`OK from ${NODE_ID}`);
    return;
  }
  res.writeHead(404);
  res.end();
});

const io = new Server(httpServer, {
  cors: { origin: "*" },
  // Leave transports as default (polling + websocket) to exercise sticky sessions
});

// Two separate Redis clients: one for publish, one for subscribe.
// ioredis clients cannot share the same connection for both because a
// subscribed client is in a mode where it cannot issue arbitrary commands.
const pubClient = new Redis({ host: "localhost", port: 6379 });
const subClient = pubClient.duplicate();

Promise.all([
  pubClient.ping(),
  subClient.ping(),
]).then(() => {
  io.adapter(createAdapter(pubClient, subClient));
  console.log(`[${NODE_ID}] Redis adapter connected`);
});

io.on("connection", (socket) => {
  console.log(`[${NODE_ID}] connect   sid=${socket.id}`);

  socket.on("join-room", (room) => {
    socket.join(room);
    console.log(`[${NODE_ID}] ${socket.id} joined room "${room}"`);
    socket.emit("joined", { room, servedBy: NODE_ID });
  });

  // Any node can trigger this; all nodes will deliver to the room
  socket.on("broadcast-to-room", ({ room, message }) => {
    console.log(`[${NODE_ID}] broadcasting to room "${room}": ${message}`);
    io.to(room).emit("room-message", { message, sentBy: NODE_ID });
  });

  socket.on("disconnect", (reason) => {
    console.log(`[${NODE_ID}] disconnect sid=${socket.id} reason=${reason}`);
  });
});

httpServer.listen(PORT, () => {
  console.log(`[${NODE_ID}] listening on :${PORT}`);
});
```

### Step 3 — Start Redis

```bash
docker run -d --name redis-cluster -p 6379:6379 redis:7-alpine
```

### Step 4 — Start two server nodes

In two separate terminals (or use `concurrently`):

```bash
# Terminal 1
NODE_ID=node-A PORT=3001 node server.js

# Terminal 2
NODE_ID=node-B PORT=3002 node server.js
```

### Step 5 — nginx reverse proxy with sticky sessions (`nginx.conf`)

```nginx
upstream socketio_backends {
    # Cookie-based affinity: the `io` cookie set by Socket.IO is used
    # to pin the client to a backend. Requires nginx sticky module.
    # For vanilla nginx, ip_hash is the simpler (less robust) option:
    ip_hash;

    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
}

server {
    listen 8080;

    location / {
        proxy_pass http://socketio_backends;
        proxy_http_version 1.1;

        # Required for WebSocket upgrade
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        # Must exceed Socket.IO's pingInterval + pingTimeout (default ~45s)
        proxy_read_timeout 90s;

        # Disable buffering for streaming connections
        proxy_buffering off;
    }
}
```

Start nginx pointing at this config:

```bash
docker run -d --name nginx-lb \
  --network host \
  -v $(pwd)/nginx.conf:/etc/nginx/conf.d/default.conf \
  nginx:alpine
```

(On macOS/Linux with `--network host`, nginx can reach `127.0.0.1:3001/3002`. Adjust accordingly for Docker networking on Windows/WSL.)

### Step 6 — Client A connects (sticks to one node) and joins a room

Open `client.html` in a browser:

```html
<!DOCTYPE html>
<html>
<head><title>Cluster Test</title></head>
<body>
<script src="https://cdn.socket.io/4.8.1/socket.io.min.js"></script>
<script>
  const socket = io("http://localhost:8080");

  socket.on("connect", () => {
    console.log("Connected, sid:", socket.id);
    // Join a shared room
    socket.emit("join-room", "shared-room");
  });

  socket.on("joined", (data) => {
    console.log("Joined room, served by:", data.servedBy);
    // After joining, trigger a broadcast from this node
    socket.emit("broadcast-to-room", {
      room: "shared-room",
      message: "hello from the browser"
    });
  });

  socket.on("room-message", (data) => {
    console.log("Room message received:", data);
  });
</script>
</body>
</html>
```

Open it a second time in a different browser profile or incognito window. Watch the server logs: the two clients land on potentially different nodes. When one emits `broadcast-to-room`, both receive `room-message` — including the client on the other node. That is the adapter working.

### Step 7 — Demonstrate the 400 failure

To prove sticky sessions are load-bearing, temporarily change the nginx upstream to `round_robin` (the default, no directive needed — just remove `ip_hash`):

```nginx
upstream socketio_backends {
    # No ip_hash — requests are round-robined
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
}
```

Reload nginx (`nginx -s reload` inside the container). Open the browser console. You will see the polling requests start failing with HTTP 400 responses with body `{"code":1,"message":"Session ID unknown"}`. The WebSocket upgrade never completes. The client gets stuck in a reconnect loop. This is the canonical failure mode for missing affinity.

Restore `ip_hash` and the connections succeed immediately.

### Step 8 — Demonstrate Redis-severed degradation

With both nodes and the adapter running, stop Redis:

```bash
docker stop redis-cluster
```

Existing established WebSocket connections continue to work for clients on the same node (local delivery still functions). But cross-node broadcasts stop silently. If client A (on node 1) emits `broadcast-to-room` to a room that client B (on node 2) is in, B receives nothing. No error on the Socket.IO level — the message is published to a dead Redis connection and disappears. This is the Pub/Sub adapter's failure mode.

With the **Redis Streams adapter** (`@socket.io/redis-streams-adapter`), the behavior is different: the node buffers and retries, and when Redis comes back up, in-flight messages that were queued in the stream are delivered. That durability property is why the streams adapter is preferable for new deployments.

---

## Produce the artifact

### Proof checklist — fill this in as you run the lab

```
[ ] node-A and node-B start and log "Redis adapter connected"
[ ] Client 1 connects via nginx :8080 — confirm which node serves it (check server log)
[ ] Client 2 connects in a second tab/profile — confirm it may land on a different node
[ ] Client 1 joins "shared-room"; server log shows the join on node-A or node-B
[ ] Client 2 joins "shared-room"
[ ] Client 1 triggers broadcast-to-room
[ ] Both clients log "room-message" received (cross-node delivery confirmed)
[ ] Remove ip_hash from nginx upstream, reload nginx
[ ] Client 3 connects fresh — browser shows 400 {"code":1,"message":"Session ID unknown"}
[ ] Restore ip_hash — Client 3 connects successfully
[ ] docker stop redis-cluster
[ ] Cross-node broadcast silently fails (Client 2 does not receive Client 1's message)
[ ] docker start redis-cluster — cross-node broadcasts resume
```

### Architecture decision record template

Use this template when documenting your scaling choice for a team or RFC:

```
## ADR — Socket.IO Horizontal Scaling Strategy

**Status:** [Proposed | Accepted | Superseded]

**Context:**
We need to scale Socket.IO to multiple processes/pods to handle [X] concurrent connections.

**Decision:**
- Adapter: [@socket.io/redis-adapter | @socket.io/redis-streams-adapter | other]
  Reason: [Pub/Sub is simpler; Streams adapter preferred if Redis is shared and durability matters]
- Transports: [polling+websocket (requires sticky sessions) | websocket-only (no sticky needed)]
  Reason: [polling fallback needed for [environment] | internal tool, websocket-only acceptable]
- Affinity mechanism: [cookie-based (preferred) | ip_hash | none (websocket-only)]
  Reason: [...]
- Redis topology: [standalone | sentinel | cluster]
  Reason: [HA requirements, key distribution for sharded adapter]

**Consequences:**
- Cross-node broadcasts are mediated through Redis; Redis becomes a dependency for fan-out
- If Redis is unavailable, broadcasts degrade to node-local delivery (Pub/Sub) or queue (Streams)
- Sticky sessions do NOT mean socket state is restored after node restart —
  that requires Connection State Recovery (L07) or application-level persistence
- Room membership is still per-node; adapter propagates messages but does NOT replicate room lists
  (io.fetchSockets() and io.allSockets() make cross-node calls via the adapter, not local cache)
```

---

## Pitfalls

### 1. "I installed the Redis adapter so I don't need sticky sessions"

**Wrong.** The adapter handles cross-node broadcast. Sticky sessions handle Engine.IO handshake coherence. They solve different problems. Without sticky sessions and with polling enabled, you get HTTP 400 `Session ID unknown` on every non-affine request.

**Fix:** Keep sticky sessions unless you have disabled HTTP long-polling on the client with `transports: ["websocket"]`. Even then, evaluate whether your client environments truly support raw WebSocket.

### 2. Using a single Redis connection for both pub and sub

The `createAdapter` call requires **two separate Redis client instances** — one for publishing, one for subscribing. A Redis client that has issued `SUBSCRIBE` enters subscriber mode and cannot issue general commands. Passing the same instance for both will fail.

**Fix:**
```js
const pubClient = new Redis();
const subClient = pubClient.duplicate(); // creates an independent connection
io.adapter(createAdapter(pubClient, subClient));
```

### 3. Not handling Redis reconnection

If the Redis clients disconnect and reconnect without notifying the adapter, the adapter may miss messages published during the gap or fail to re-subscribe.

**Fix:** With the Pub/Sub adapter, ioredis handles reconnection automatically and re-issues `SUBSCRIBE` on reconnect. Monitor for the `reconnect` event and log it. Consider the Streams adapter for stronger guarantees.

### 4. `proxy_read_timeout` too short in nginx

Nginx's default `proxy_read_timeout` is 60 seconds. Socket.IO's default `pingInterval + pingTimeout` is roughly 25s + 20s = 45s. In most configurations this is fine, but if you've tuned ping intervals upward (e.g., for low-power mobile clients), the nginx timeout may fire before the heartbeat does, silently closing connections.

**Fix:** Set `proxy_read_timeout` to a value meaningfully larger than your `pingInterval + pingTimeout`.

### 5. Confusing sticky sessions with connection state recovery

Sticky sessions ensure the **same node** handles all requests for a session during its lifetime. Connection State Recovery (L07) allows a client to **resume a session after reconnecting** — possibly to a different node. These are complementary, not redundant. Sticky sessions can't help you after a node crash; Connection State Recovery can't help you if the initial handshake hits the wrong node.

### 6. `io.fetchSockets()` and `io.allSockets()` across nodes

When you call `io.in("room-42").fetchSockets()`, the default `InMemoryAdapter` returns only local sockets. With a distributed adapter, this call is forwarded to all nodes and aggregated. This is a cross-process network call: it's slower, it can partially fail, and it blocks on every node responding. Do not call it in a hot path.

**Fix:** Use sparingly, outside of per-event handlers. For presence tracking at scale, maintain a separate presence layer in Redis rather than querying socket room membership dynamically.

### 7. Broadcasting to large rooms is O(nodes × room_size)

Every broadcast to a room causes the adapter to publish to Redis, which fans out to every subscribed node. Each node then walks its local socket list for that room. As the number of nodes grows, the Redis fan-out grows linearly. For very large rooms with very high broadcast frequency, Redis Pub/Sub can become a bottleneck.

**Fix:** Consider the Redis Streams adapter with `streamCount` > 1 to split load across multiple streams. For extremely high-throughput use cases, evaluate whether a different architecture (e.g., a dedicated message bus) is more appropriate — this is previewed in L10.

### 8. Forgetting to handle CORS preflight requests with affinity

Some load balancers route `OPTIONS` preflight requests without affinity cookies (because the browser sends the preflight without them). This can cause the OPTIONS to hit a different node than the subsequent POST, which confuses Engine.IO.

**Fix:** Configure your load balancer to also apply affinity to `OPTIONS` requests, or ensure CORS is handled at the load balancer level so preflight requests never reach the Socket.IO nodes.

---

## Terms used

- **Adapter**: The Socket.IO layer that mediates all room operations and broadcasts. The default is `InMemoryAdapter` (single-process only). Replacing it with a distributed adapter enables cross-node delivery.

- **Redis Pub/Sub adapter (`@socket.io/redis-adapter`)**: A Socket.IO adapter that uses Redis Publish/Subscribe to relay broadcasts between nodes. Simple and widely used; messages published during a Redis outage are lost.

- **Redis Streams adapter (`@socket.io/redis-streams-adapter`)**: A Socket.IO adapter using Redis Streams (`XADD`/`XREAD`). More durable than Pub/Sub; nodes can resume from their last stream offset after a temporary Redis disconnection. Compatible with Valkey.

- **Sticky sessions (session affinity)**: A load-balancer behavior that routes all requests from a given client session to the same backend node. Required for the Engine.IO HTTP long-polling handshake phase.

- **`ip_hash`**: An nginx load-balancing directive that routes requests from the same source IP to the same upstream server. A simple form of sticky sessions; less reliable than cookie-based affinity.

- **Cookie-based affinity**: Sticky sessions implemented by reading a cookie (e.g., the `io` cookie set by Socket.IO) to pin requests to a backend. More robust than IP-hash because it survives IP changes.

- **`Session ID unknown` (HTTP 400 code 1)**: The Engine.IO error returned when a polling request arrives at a node that has no record of the `sid` in the request. The canonical symptom of missing or broken sticky sessions.

- **`io` cookie**: The HTTP cookie set by Engine.IO during the handshake, containing the session ID. Can be used as the affinity key by a load balancer.

- **`pubClient` / `subClient`**: The two separate ioredis connection instances required by the Redis Pub/Sub adapter — one dedicated to publishing messages, one to subscribing, because a subscribed Redis connection cannot issue general commands.

- **`createAdapter`**: The factory function exported by both Redis adapter packages. Called with the Redis client(s) and passed to `new Server({ adapter: createAdapter(...) })`.

- **Cross-node broadcast**: An event emission that must reach sockets connected to nodes other than the one emitting — the core problem solved by distributed adapters.

- **`io.fetchSockets()`**: A Socket.IO API that returns socket objects from all nodes (with a distributed adapter). Unlike direct room delivery, this is a cross-process aggregation call and should not be used on hot paths.

- **Valkey**: An open-source fork of Redis (post-license-change). The Redis Streams adapter is compatible with it.

- **`streamCount`**: A configuration option on the Redis Streams adapter that controls how many Redis Streams are used. Increasing it distributes write load across multiple streams (and potentially multiple Redis shards).

---

## Going deeper

**Read next:**

- [Socket.IO official docs — Using multiple nodes](https://socket.io/docs/v4/using-multiple-nodes/) — the canonical reference for sticky session configuration examples across nginx, HAProxy, Apache, and AWS ALB.
- [Socket.IO docs — Redis adapter](https://socket.io/docs/v4/redis-adapter/) — full `createAdapter` options, including `requestsTimeout`, `publishOnSpecificResponseChannel`, and `parser`.
- [Socket.IO docs — Redis Streams adapter](https://socket.io/docs/v4/redis-streams-adapter/) — `streamCount`, `maxLen`, `blockTimeInMs`, and durability behavior.
- [ioredis documentation](https://github.com/redis/ioredis) — connection pooling, retry strategies, and cluster configuration for the Redis clients you pass to the adapter.

**Practice:**

- Swap the Pub/Sub adapter for the Streams adapter and repeat the Redis-severed test. Observe that previously-missed messages are recovered when Redis comes back.
- Configure HAProxy with cookie-based affinity instead of nginx `ip_hash`. Verify that a mobile client that changes IP address (simulate by forcing a different network) still maintains its session.
- Run a third node and confirm broadcasts scale to three nodes correctly.
- Call `io.fetchSockets()` with and without the adapter and measure latency difference.

**Bridge to L09 — Delivery Semantics, Backpressure, and Observability:**

The adapter gets your message across nodes, but it does not guarantee the client actually received it or persisted it. Socket.IO's delivery model is at-most-once at the application level. L09 confronts this directly: what "delivered" actually means, what happens when a slow client can't keep up, and how to build observability into a system that the library itself treats as a black box.
