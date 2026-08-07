# Multi-region cache coherence

> Two geographically separated caches must agree on the same value — but they can't talk to each other on every read. This PoC shows two strategies: Last-Write-Wins (versioned, may conflict) and a CRDT G-Counter (never conflicts, always converges).

## Intuition

Picture two whiteboards in different buildings. Two people can each write a number on their local whiteboard at any time. A courier runs between the buildings every few minutes and updates the "behind" board to match the "ahead" one. This is **replication gossip**.

The trouble: while the courier is in transit, both boards can be written — they **diverge**. When the courier arrives, which number wins? Two answers:

1. **Last-Write-Wins (LWW):** whoever wrote the higher version number wins. Fast, simple, but two writes at exactly the same version without the courier present create a *conflict* you have to resolve manually.
2. **CRDT G-Counter:** instead of one shared slot, each building owns *its own slot*. The total is the sum of both slots. You never race over the same slot, so there is nothing to conflict. This is what a Conflict-free Replicated Data Type (CRDT) gives you.

## What's actually happening

**Replication and the CAP tradeoff.** A distributed system can be Consistent (every reader sees the latest write), Available (every request gets a response), and Partition-tolerant (survives network splits). The CAP theorem says pick two. Multi-region caches typically choose AP: they stay available during a partition and accept *eventual consistency* — regions converge *after the fact* rather than blocking writes until all regions agree.

**Last-Write-Wins.** Each region stores `{ value, version, region }`. When region A writes, it increments its local version clock. When the gossip loop fires, it reads both regions, picks the one with the higher version, and writes it everywhere. If both regions had the same version but different values, that's a **conflict** — LWW arbitrarily picks one (here: region A) and discards the other. Data loss is possible if two concurrent writes at the same clock tick hit different regions before gossip runs.

**CRDT G-Counter.** Each region owns exactly one slot in a shared Redis hash. Region A only ever increments `hash[a]`; region B only ever increments `hash[b]`. The merged total is always `max(slotA) + max(slotB)` — in practice, just the current slot values since each region is the sole owner of its slot. There is no gossip required, no conflict possible, and the total *monotonically increases*: a property known as **strong eventual consistency (SEC)**. The G-Counter is the simplest CRDT; the same idea extends to PN-Counters (positive/negative), OR-Sets, and LWW-Element-Sets for richer data types.

**Vector clocks vs scalar versions.** This PoC uses a single integer version clock per region — a simplification of *vector clocks* (one counter per region in a vector). Scalar clocks work for single-writer-per-region; vector clocks are needed when multiple writers can touch the same region and you want to distinguish *causally related* writes from *concurrent* writes precisely.

## Walkthrough

Two Redis namespaces — `poc:caching.L10:lww:{a,b}` and a hash `poc:caching.L10:gc` with fields `a` and `b` — simulate two geographically separate regions backed by the same local Redis instance (in production these would be separate Redis clusters in different datacenters).

**Server (`server.ts`).** Six routes:

- `GET /state` — returns both regions' LWW records, the computed merged view (winner + conflict flag), the G-Counter slots and total, and the last 30 events from a log ring-buffer stored in Redis.
- `POST /lww/write` — writes `{ region, value }` to one region, incrementing that region's version clock.
- `POST /lww/sync` — manually triggers the gossip logic: reads both regions, picks the higher version, writes the winner to both. Also detects and flags a conflict (equal version, different values).
- `POST /gcounter/increment` — calls `HINCRBY` on the caller's slot in the G-Counter hash. No synchronization needed.
- `POST /reset` — clears all keys and re-seeds the demo.
- Background `setInterval` every 2 s — runs the same gossip-sync logic automatically so you can see convergence happen without clicking.

If Redis is unreachable the server returns 503 with a hint to spin up the Docker profile.

**Client (`Demo.tsx`).** Polls `GET /state` every 1.5 s. Two panels side by side:

- **LWW panel** — shows each region's value and version. A green "Converged" badge shows the merged value; a red "Conflict" badge appears if both regions are at the same version with different values. Write different values to A and B (e.g., 150 and 999), then watch the gossip loop converge them automatically — or click "Sync now."
- **G-Counter panel** — shows each slot and the running total. Increment A and B independently; the total always adds up correctly. No sync needed, no conflict ever shown.
- **Event log** — shows every write, sync, and increment with a timestamp, colored by type, so you can trace exactly what happened and when.

**Key interaction to try:** Write 150 to region A and 999 to region B within 2 seconds (before gossip fires). Both panels will briefly diverge. The LWW merged view will show a conflict if the versions matched, or will resolve automatically in the next gossip tick. The G-Counter panel will show the increments independently and sum them with no drama.

## Tools

- **Fastify** — HTTP server; registers all six routes under the `/api/pocs/caching.L10` prefix. Use it to inspect request/response shapes via Fastify's built-in Pino logger.
- **ioredis** — the Redis client; `GET`, `SET`, `HSET`, `HINCRBY`, `LPUSH`, `LTRIM` are the primitives at work here. Use `redis-cli MONITOR` in a terminal to watch every command in real time.
- **Zod** — validates `POST` body shapes at the edge; a malformed write returns a 400 with the exact failing field.
- **redis-cli** — `HGETALL poc:caching.L10:gc` to inspect G-Counter slots; `GET poc:caching.L10:lww:a` to read a raw LWW record as JSON; `LRANGE poc:caching.L10:log 0 -1` to dump the full event log.
- **`redis-cli MONITOR`** — streams every Redis command as it happens; indispensable for watching the gossip loop fire and verifying that `HINCRBY` only ever touches one slot.
- **Chrome DevTools → Network** — set a filter on `/api/pocs/caching.L10` and watch the 1.5 s poll requests; inspect the `state` response to see the live convergence in raw JSON before the UI renders it.
- **Chrome DevTools → Application → Local Storage** — not used here, but the mental model of "each tab is a 'region'" with BroadcastChannel for gossip is a useful analogy for understanding multi-region caches at the browser tier.
- **curl / HTTPie** — fire `POST /lww/write` to both regions back-to-back to create a deliberate divergence, then poll `GET /state` to watch the version and conflict fields update.
- **Docker Compose `--profile cache`** — spins up the Redis container this PoC requires; without it every route returns 503.
