# Per-store consistency models

> Every distributed data store makes a promise about how fresh your reads are — and that promise differs wildly between Redis, Cassandra, DynamoDB, and Postgres. Knowing which model a store gives you (and why) is what separates an engineer who uses distributed systems from one who designs them.

## Intuition

Imagine a shared whiteboard in two conference rooms connected by a one-way pneumatic tube. You write something on board A. Sometime later — seconds, minutes — it shows up on board B. If someone in room B reads before the tube delivers, they see stale data. That's **eventual consistency**: both boards *will* agree eventually, but there's no guarantee of *when*.

Now imagine a different setup: before your write is confirmed, an attendant physically walks to room B and copies it. Now any read from B is always fresh. That's **strong consistency** — but the attendant trip makes every write slower.

The four models are four points on that spectrum. **Eventual** is the fastest and most available. **Strong (linearizable)** is the slowest but always correct. **Session** is a middle ground: *you* always see your own writes, but another person in room B might still be behind. **Causal** adds ordering: if write Y causally follows write X (you only wrote Y *because* you saw X), every reader sees X before Y — even if they haven't seen everything.

## What's actually happening

A distributed store replicates writes to multiple nodes so that one node dying doesn't lose data. The question is: when does the write count as "done"?

- **Eventual consistency**: the write is ACKed as soon as the primary records it. Replicas catch up asynchronously. Redis Cluster, Cassandra (at W=1, R=1), and DynamoDB (standard reads) all work this way. Reads from a lagging replica return stale data — the store doesn't hide that gap from you.

- **Strong / linearizable**: the write is only ACKed after a quorum of replicas confirms it. Reads also go through quorum. Postgres (synchronous replication), etcd, ZooKeeper, and DynamoDB strongly-consistent reads (`ConsistentRead: true`) work this way. Every read reflects the latest completed write globally. The cost is latency: you wait for the slowest quorum member on every op.

- **Session consistency**: a weaker, practical guarantee used by many systems. The store tracks your session token (or routes you to the same replica). *You* always read your own writes. Other sessions may still lag. DynamoDB's global tables default to this; Redis Sentinel uses it by pinning reads to the same primary within a client connection.

- **Causal consistency**: if operation B was issued *after* the client observed operation A, every other reader sees A before B. This requires vector clocks or similar mechanisms. MongoDB's causal sessions (4.0+) and some Cassandra deployments implement this.

**Read-repair** is a concrete mechanism used by Cassandra and Riak to converge eventually-consistent replicas. When a coordinator reads from multiple replicas and finds they disagree, it picks the newest value (by timestamp or version vector) and writes it back to the stale replicas — *during the read path*. No background job required.

## Walkthrough

The server (`server.ts`) simulates two replicas using a Fastify backend with ioredis backing replica-A and an in-process `Map` for replica-B.

**Replica-A** is the primary. Writes go here first. If Redis is available, it is persisted there; if not, it falls back to an in-process `Map` and surfaces a warning in the UI — the consistency demo works either way. The `POST /write` route records the value on A and marks the key as *dirty* (i.e., B has not received it yet).

**Replica-B** is the lagging replica. It is always in-process. After a write to A, B still holds its previous value (or null). This gap — replica-A at `"alice"`, replica-B at `"bob"` — is eventual consistency made tangible. The `GET /state` route returns all keys with both values side-by-side so the demo can render the divergence.

**`POST /repair/:key`** is the read-repair: it reads the latest value from A, writes it back to B, and removes the key from the dirty set. The UI shows the before/after inline. **`POST /repair-all`** does this in bulk — one click to converge everything.

**The demo flow:**
1. Type a key (`username`) and a value (`alice`). Click **Write**. Replica-A shows `alice`; replica-B shows the old value or `—`. The row turns amber and is tagged **stale**.
2. Write a second time with a new value (`bob`). Replica-B is now two versions behind.
3. Click **read-repair →** on any stale row. B converges to A's value. The row turns emerald and is tagged **in sync**.
4. Click **Repair all** to converge everything at once.
5. The event log records each write and repair with before/after values, making the propagation timeline visible.

The right-side panel explains all four consistency models and clarifies what "read-repair" means in this context, so the demo functions as a reference card for interviews.

**Edge cases handled:**
- Redis unavailable: amber banner, in-proc fallback, demo still fully interactive.
- Key not on replica-A: `POST /repair/:key` returns 404 — can't repair what was never written.
- Multiple writes to the same key before repair: B stays stale at its last value; A advances. Repair always pulls the *current* A value, so you always converge to the latest.

## Tools

- **ioredis** — the Redis client for Node.js; use it to back replica-A with `GET`/`SET` commands. The `lazyConnect: true` option lets you initialize the client without blocking startup, enabling the graceful-degrade pattern.
- **Fastify** — the HTTP server; provides the `/write`, `/read/:key`, `/repair/:key`, `/repair-all`, `/state`, and `/reset` routes. Fast schema-first JSON handling.
- **Zod** — validates write payloads (`{ key, value }`) at the edge so handlers only see clean data.
- **Redis CLI (`redis-cli`)** — connect directly (`redis-cli -p 6379`) to inspect what's in replica-A: `KEYS poc:nosql.L07:*` and `GET poc:nosql.L07:username`. Use this to verify server-side state independently of the UI.
- **Chrome DevTools → Network tab** — watch each `/write` and `/repair` call; inspect the JSON payloads to see `replicaA` vs `replicaB` values diverging and then converging.
- **curl / HTTPie** — fire writes and repairs from the terminal: `curl -X POST http://localhost:5173/api/pocs/nosql-stores.L07/write -H 'content-type: application/json' -d '{"key":"x","value":"1"}'`. Good for scripting a series of writes to set up a stale state before demoing repair.
- **Docker Compose (cache profile)** — `docker compose --profile cache up -d` spins up Redis on port 6379. Check `docker compose ps` to confirm the container is running.
- **React DevTools** — inspect the component tree to see `state`, `log`, and `animKey` updating in real time as writes and repairs arrive.
