# Replication lag & read-your-writes

> A read replica is never quite up to date — **replication lag** is the gap between what the primary just committed and what the replica has replayed. Read-your-writes (RYW) is the technique that closes that gap for the one person who just wrote something.

## Intuition

Think of a primary database as a whiteboard in a meeting room, and a read replica as a photographer who snaps a photo every few seconds and projects it in the hallway. Most people in the hallway see a slightly old version of the whiteboard — that's lag. But you're the person who just wrote on it. If you immediately run to the hallway you'll see *your own* change missing from the photo. Read-your-writes says: "wait for the photo to update before showing it to the person who just wrote."

The vacuum/bloat story is different but equally physical. Postgres never overwrites a row — it writes a *new* version and marks the old one dead. A deleted row leaves a "ghost" on disk. Vacuum is the janitor that sweeps up the ghosts so the space can be reused.

## What's actually happening

### Streaming replication

Postgres writes every committed change to the **WAL** (write-ahead log) before acknowledging it. A replica connects to the primary, receives WAL segments over a TCP stream, and **replays** them in order. The replica's `pg_last_wal_replay_lsn()` is always ≤ the primary's `pg_current_wal_lsn()` — the gap is lag. Under light load it's typically < 10 ms; under write pressure it can grow to seconds.

### The stale-read hazard

A typical pattern: write to the primary for durability, read from replicas to spread load. If a user posts a comment and is immediately redirected to the comments page — which reads from a replica — their own comment may be missing. The user refreshes; it appears. This "I see it, then I don't" experience is a stale read caused by replication lag.

### Read-your-writes (the fix)

The standard technique:
1. After every write, capture the primary's WAL position (`pg_current_wal_lsn()`).
2. When the same user's next read lands on a replica, check `pg_last_wal_replay_lsn()`.
3. If the replica's LSN ≥ the write's LSN, the replica has replayed that write — safe to read.
4. If not, either wait (poll) or fall back to reading from the primary.

This gives a guarantee only for the *writing session* — other users still get eventual consistency, which is fine.

### MVCC and dead tuple bloat

Postgres's **MVCC** (multi-version concurrency control) never mutates a row in place. An UPDATE writes a new row version and marks the old one dead. A DELETE marks the row dead without removing its bytes. These "dead tuples" accumulate and waste disk space — that's **bloat**. The `pg_stat_user_tables` view exposes `n_live_tup` and `n_dead_tup` per table.

**VACUUM** walks the table, identifies dead tuples, and marks their space reusable. `VACUUM ANALYZE` also updates table statistics so the query planner makes better choices. It does *not* return space to the OS (use `VACUUM FULL` for that, but it takes an exclusive lock). In production, **autovacuum** runs this automatically; you tune `autovacuum_vacuum_scale_factor` and related settings to control how aggressively it fires.

## Walkthrough

The PoC has three panels, all backed by real Postgres (`server.ts`).

### Stale-read panel

Two routes: `POST /write` inserts a row on the "primary" and returns the row id plus the current WAL LSN (`pg_current_wal_lsn()`). `GET /read?lag=<ms>` simulates the replica by sleeping `pg_sleep` before returning the last 10 rows plus the replica's `pg_last_wal_replay_lsn()`. The lag slider (0–2000 ms) lets you feel what a slow replica looks like. In a real system you'd point `REPLICA_URL` at a physical standby — the same routes work without changing anything else.

### Read-your-writes panel

`POST /ryw` ties both sides together: it writes on the primary, captures the write LSN, then polls the replica until `pg_last_wal_replay_lsn()` advances past it (or times out after 4 seconds). The response shows how many polls it took, whether it succeeded, and the final replay LSN. The lag slider controls how long the first poll sleeps — simulating a slow replica. With a real replica the polling loop is identical; the only difference is the replica URL points to a different host.

### Vacuum & bloat panel

`POST /bloat` inserts N rows then deletes a configurable fraction — intentionally creating dead tuples. `GET /bloat-stats` reads `pg_stat_user_tables` live. `POST /vacuum` runs `VACUUM ANALYZE bloat_demo` and returns the after-stats. Watch `dead_tup` drop to near-zero after the vacuum. You can create bloat repeatedly and compare before/after to see the effect clearly.

All routes degrade gracefully: if Postgres isn't reachable they return `503` with a hint to run `npm run up:sql`, so the PoC never hard-crashes.

## Tools

- **PostgreSQL** — the engine; MVCC, WAL-based replication, and autovacuum are all built in. The demo uses a single instance and simulates lag in-process; a production setup uses `REPLICA_URL` pointing at a hot standby.
- **`pg` (node-postgres)** — the driver; dedicated `Client` connections (not a pool) so LSN reads and row reads go to the intended host.
- **`pg_current_wal_lsn()`** — returns the primary's current WAL position as a human-readable LSN (e.g. `0/3A1B2C`). Capture it immediately after a write.
- **`pg_last_wal_replay_lsn()`** — returns the replica's replay position. Compare to the write LSN to decide whether the replica is "caught up enough."
- **`pg_stat_user_tables`** — the system catalog view that shows live/dead tuple counts, last vacuum/analyze time, and index scan counts per table. Essential for spotting bloat without a third-party tool.
- **`VACUUM ANALYZE`** — reclaims dead tuples and updates planner statistics in one pass. Run manually when you need immediate space/plan reclamation; autovacuum handles this in production.
- **`EXPLAIN ANALYZE`** — run on slow queries to see whether stale statistics are misleading the planner (a post-bloat symptom); compare row estimates to actuals.
- **`psql`** — connect directly to primary and replica hosts to inspect `pg_stat_replication` (lag per replica), run `\l` / `\dt`, and manually execute `VACUUM` or `SELECT pg_current_wal_lsn()`.
- **`pg_stat_replication`** — system view on the primary listing every connected standby, its replay LSN, and write/flush/apply lag in bytes and time. Use this to monitor real-world lag in production.
- **Docker (`npm run up:sql`)** — spins up the Postgres instance. Routes return 503 with a hint when it's not running.
