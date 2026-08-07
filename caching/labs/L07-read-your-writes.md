# Read-your-writes consistency

> After you save something, you should always see your own change — but a cache sitting in front of a replica can hand you back the old version, erasing your write from your perspective.

## Intuition

Imagine editing a Google Doc on your laptop, then immediately opening it on your phone and seeing yesterday's version. You *know* you hit Save. What happened? Your write went to Google's primary data center. Your phone read from a nearby replica that hadn't synced yet. The replica is "eventual" — it will catch up — but in that half-second window you got a lie.

That's a **read-your-writes violation**: a user can't see their own mutation because their subsequent read landed on a stale copy. It feels like a bug even when everything is technically working.

## What's actually happening

Modern systems scale reads by adding replicas. A **primary** accepts all writes. One or more **replicas** stream those writes asynchronously — with a small lag (anywhere from a few milliseconds to a few seconds under load). A cache in front of the replica makes this worse: the cache key is stale, and every read hits the cache before anyone notices the replica hasn't caught up.

The core asymmetry:

| Path | Goes to | Freshness |
|---|---|---|
| Write | Primary | Always latest |
| Read (default) | Replica + cache | May be stale by up to `lag + TTL` |

**Read-your-writes** is one of four consistency levels you can choose:
- **Eventual**: writes eventually appear everywhere, no timing guarantee.
- **Read-your-writes (session consistency)**: you always see your own writes; other users' writes may still lag.
- **Monotonic reads**: you never see a version *older* than one you've already seen.
- **Strong**: every read reflects every prior write, regardless of who wrote it.

The standard fix for read-your-writes is **session pinning**: when you write, record the fact in a session token. While the token is live, route that session's reads to the primary. Once enough time has passed (replica catch-up window), reads revert to the replica and the token expires.

Alternative fixes: use a DB **replication lag metric** and stall the read until the replica is current (PostgreSQL's `pg_last_wal_receive_lsn`); or, on supported databases, use a **read-after-write LSN**: pass the write's log sequence number to the replica and have the replica wait until it has applied it before serving the read.

## Walkthrough

The server (`server.ts`) simulates a primary (Postgres) + a replica modelled by a Redis cache with a configurable TTL — the TTL *is* the replication lag. When Docker services are down, both fall back to in-memory maps so the demo still runs.

**The violation path** (`mode=replica`):
1. Client writes `bio="new bio"` to `POST /write`. Server writes to primary and **deletes** the cache key (`DEL ryw:profile:user_X`).
2. Client immediately reads `GET /read?mode=replica`. Server checks the cache — it's a miss (we just deleted it), so it re-fetches from primary, but stores the result with TTL = `replicaLagMs`. Reads now hit the cached stale snapshot for the duration of that TTL.
3. If the client fires the read *while the old key is still in cache* (write didn't delete it in time, or a concurrent reader refreshed it), they see `version:1` even though the write created `version:2`. That's the violation.

In practice the violation is more pronounced when many clients share the cache: one client's stale read *repopulates* the cache key with old data, meaning the next read by the writer also sees the stale version.

**The fix path** (`mode=pinned` + `pinAfterWrite:true`):
1. Client writes with `pinAfterWrite: true`. After the DB write, the server calls `pinSession(sessionId, 3000)` — recording `sessionId → expiry` in a `Map`.
2. Client reads with `mode=pinned&sessionId=...`. Server calls `isPinned(sessionId)`: if the pin is active, it bypasses the replica/cache entirely and goes straight to `readPrimary()`. The profile is always at the latest version.
3. After 3 seconds the pin expires automatically. Future reads revert to the replica — by that point the replica has almost certainly applied the write.

**The lag slider** lets you exaggerate the window (try 2000ms) to make the violation obvious without race conditions. Set it high, click "Write → Read (broken)", and watch the log show `replica(cache-hit)` returning a lower version number immediately after a write.

**The event log** color-codes each entry:
- Violet = write operation.
- Sky/amber = read from replica or cache — **amber means stale is possible**.
- Emerald = read from primary — always fresh.
- `pinned` badge = the session pin was active for this read.

## Tools

- **Fastify** — HTTP server; each route (`/write`, `/read`, `/lag`, `/reset`, `/status`) is a thin handler that delegates to `readPrimary` / `readReplica` / `writeProfile`.
- **ioredis** — Redis client used as the replica proxy; `GET` / `SET … PX` / `DEL` are the three operations that model cache freshness.
- **pg (node-postgres)** — Postgres client for the primary; `Pool.query` with an `ON CONFLICT … DO UPDATE` upsert keeps the demo stateless across resets.
- **Zod** — validates request bodies and query strings; the type narrowing means handlers never touch unvalidated input.
- **Redis CLI (`redis-cli`)** — inspect live cache state: `TTL ryw:profile:user_X` tells you exactly how many milliseconds of staleness remain; `GET ryw:profile:user_X` shows the cached JSON blob.
- **psql** — query the primary directly: `SELECT * FROM ryw_profiles;` confirms the authoritative version while the replica is still stale.
- **Chrome DevTools → Network** — compare the `source` field in `/read` responses before and after the pin expires; you can watch the transition from `"primary"` back to `"replica(cache-hit)"` in real time.
- **curl / HTTPie** — reproduce the violation in one terminal: write with `curl -X POST … /write`, then immediately `curl … /read?mode=replica`; the `version` field tells you whether you saw your own write.
