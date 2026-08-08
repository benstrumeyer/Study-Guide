# Relational Databases: Tools

> The staff engineer's instrument panel for a production Postgres system — what each tool actually answers, the one power move per tool, and the blind spot it will never show you.

This guide assumes the vocabulary from the [10-level course](./high-level-lesson.md): EXPLAIN, MVCC, WAL, LSN, isolation levels, vacuum, replication slots. The course teaches you what these things *are*. This guide is about which instrument you reach for when something is on fire, and — the real staff skill — what you wire up *before* the fire so you have data to look at when it starts.

The unifying idea: Postgres is unusually introspectable. Almost every internal decision — which plan it chose, which locks are held, how far a replica has replayed, how many dead tuples a table carries — is exposed through a system view or a function you can query with ordinary SQL. Most database debugging is not clever; it is knowing that the answer is already sitting in a `pg_stat_*` view and asking for it.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| `EXPLAIN` / `EXPLAIN (ANALYZE, BUFFERS)` | Why is *this one query* slow — what plan did the planner pick and did it match reality? | A single query is slower than you expect, or you're validating a new index (L5). |
| `pg_stat_statements` | Which query *shapes* dominate total load across the whole workload? | "The database is slow" with no single culprit named; hunting N+1 (L3). |
| `pg_stat_user_indexes` | Which indexes are actually being read vs. pure write overhead? | Index audit; deciding what's safe to drop. |
| `pg_stat_user_tables` | How much dead-tuple bloat has a table accumulated; is autovacuum keeping up? | Table mysteriously growing or slowing; post-bulk-delete (L8). |
| `pg_stat_activity` | What is every connection doing *right now* — who's stuck, who's idle in transaction? | A query hangs; connections pile up; something won't commit (L7). |
| `pg_locks` | Which locks are held and which are waited on — who is blocking whom? | Two things are contending and you need the wait graph (L7). |
| `pg_stat_replication` / LSN functions | How far behind is each replica in bytes and time? | Stale-read complaints; before routing reads to replicas (L8). |
| `pg_replication_slots` | Is a logical/physical slot draining, and how much WAL is it retaining? | Disk filling; CDC consumer offline (L10). |
| `ANALYZE` (the command) | Are the planner's row estimates stale? | Estimated-vs-actual rows diverge wildly in EXPLAIN. |
| ORM query log | What SQL is my application *actually* emitting per request? | N+1 hunting in dev; "I didn't know it ran that" (L3). |

## Core tools, deeply

### `EXPLAIN` and `EXPLAIN (ANALYZE, BUFFERS)`

**What it is.** The window into the planner. Plain `EXPLAIN` prints the plan the planner *would* run with its cost estimates but executes nothing. `EXPLAIN ANALYZE` actually runs the query and annotates every node with real timing, real row counts, and loop counts. Add `BUFFERS` and it also reports how many 8 kB pages each node touched — the single most honest measure of work done, because it's immune to cache-warmth noise in a way wall-clock time isn't.

**How a staff engineer actually uses it.** The tutorial teaches you to read the top line. The staff move is to read the plan *bottom-up and inside-out* — execution starts at the leaf nodes — and to hunt for two specific tells. First, the **estimate-vs-actual row gap**: a node that says `rows=10` but `actual rows=48000` means the planner is flying blind and every decision above that node is built on a lie; that's a statistics problem (`ANALYZE` the table), not a query problem. Second, **`loops=N` on an inner node**: that node's cost is *per loop*, so a cheap-looking `0.05ms` node with `loops=50000` is 2.5 seconds of real work — this is exactly how an N+1 hides inside a single query plan as a nested-loop join. You always run it as `EXPLAIN (ANALYZE, BUFFERS)` — never the bare form — because buffers is what distinguishes "slow because it read the whole heap" from "slow because it sorted in memory."

**Power move.** Wrap the statement in a transaction and roll it back: `BEGIN; EXPLAIN (ANALYZE, BUFFERS) UPDATE …; ROLLBACK;`. `ANALYZE` on a mutating statement *executes it for real* — this is how you get a true plan for a write without leaving the write behind.

**Blind spot.** It only sees the query you handed it, in isolation, right now. It cannot tell you that this query is fired 50,000 times a second, that it's fast alone but self-contends under concurrency, or that it's blameless and your latency comes from a different query entirely. A plan is a portrait of one query; it is not a picture of your workload.

### `pg_stat_statements`

**What it is.** An extension that aggregates every executed query into normalized *shapes* (literals stripped, so `WHERE id = 1` and `WHERE id = 2` fold into one row) and tracks per-shape total calls, total and mean execution time, rows returned, and cache-hit ratios.

**How a staff engineer actually uses it.** This is where you start when the complaint is "the database is slow" and no one can name the query. You don't sort by mean time — the slowest-per-call query might run twice a day and cost nothing. You sort by **total time** (calls × mean), because that surfaces the query eating the most database wall-clock across the whole workload, which is almost always something moderately fast run absurdly often. That same view is your N+1 detector from L3: a shape with a very high `calls` count and a tiny `mean_exec_time` is the fingerprint of a loop firing the same query per parent row.

**Power move.** Snapshot the view, wait through one representative traffic window, snapshot again, and diff the two — or reset the stats at the start of the window. Cumulative-since-boot numbers blur incidents together; the delta over a known window is what isolates "what changed during the 2pm spike."

**Blind spot.** It aggregates away the specifics. It tells you a shape is expensive but not *why* — it holds no plans and no individual parameter values. It's the "which query" tool; the instant it points at one, you hand that query to `EXPLAIN` for the "why."

### `pg_stat_user_indexes` and `pg_stat_user_tables`

**What they are.** Per-object counters. `pg_stat_user_indexes` records how many times each index has been scanned (`idx_scan`). `pg_stat_user_tables` records sequential vs. index scans per table, and — critically for L8 — `n_live_tup` and `n_dead_tup`, the live and dead row-version counts, plus the last (auto)vacuum and (auto)analyze timestamps.

**How a staff engineer actually uses it.** Two recurring jobs. For an **index audit**, an index with `idx_scan = 0` after a full traffic cycle is read by nothing — it's pure write-amplification and bloat with zero query benefit, and it's a safe drop candidate (confirm across a representative window, not a quiet Sunday). For **bloat triage**, a table where `n_dead_tup` rivals or exceeds `n_live_tup`, with an old `last_autovacuum`, explains slowness that no query change will fix: the heap is mostly tombstones the scans still have to wade through. The last-vacuum timestamp tells you whether autovacuum is keeping up or falling behind on that specific table.

**Power move.** Cross-reference a high-`seq_scan` table in `pg_stat_user_tables` against your query patterns — a large table taking sequential scans on a hot path is a missing-index flare you can see without touching a single query plan.

**Blind spot.** `idx_scan` counts *scans*, not usefulness — an index scanned constantly but returning huge row sets may still be a bad index. And these counters reset on crash/restart and can be reset manually, so a zero can mean "unused" or "recently reset." Read the numbers against a known uptime.

### `pg_stat_activity` and `pg_locks`

**What they are.** The real-time pair. `pg_stat_activity` has one row per connection: its `state` (`active`, `idle`, `idle in transaction`), the query it's running or last ran, how long it's been in that state, and what it's waiting on. `pg_locks` has one row per lock held or requested, which you join to `pg_class` for table names and back to `pg_stat_activity` for the offending SQL.

**How a staff engineer actually uses it.** When something *hangs*, this is the first place you look, and the single most valuable thing you're hunting for is a connection stuck in **`idle in transaction`** — a session that ran a statement, never committed or rolled back, and is now holding locks and pinning an old MVCC snapshot indefinitely. That one state is behind a huge share of "why is everything blocked" and "why is vacuum not reclaiming anything" incidents (a long-open transaction holds back the vacuum horizon, so dead tuples can't be cleaned even while autovacuum runs). For a genuine deadlock (L7), Postgres has already aborted one side and logged `40P01` — you don't need these views for that. You need them for the *lock waits that don't resolve*: `pg_locks` gives you the wait graph, `pg_stat_activity` names the blocker.

**Power move.** Filter `pg_stat_activity` for `state = 'idle in transaction'` ordered by how long they've been in that state, and you've found your snapshot-pinning, lock-hoarding culprit in one query before you even look at `pg_locks`.

**Blind spot.** It's a *snapshot of now*. A deadlock that fires and resolves in 40ms, or a lock storm that already passed, leaves no trace here — the row is gone the instant the connection moves on. For anything transient you need logging (see Setup), not live views.

### The replication and slot views (`pg_stat_replication`, `pg_replication_slots`, LSN functions)

**What they are.** The lag instruments from L8 and L10. On the primary, `pg_stat_replication` shows each connected replica and its reported replay position; `pg_current_wal_lsn()` gives the primary's current WAL position and `pg_last_wal_replay_lsn()` (run on the replica) gives the replica's replay position — subtract to get lag in bytes. `pg_replication_slots` shows every slot and, crucially, how much WAL it's forcing the primary to retain.

**How a staff engineer actually uses it.** Before you ever route reads to a replica, you check typical and peak lag here — that number is the width of your stale-read window and it dictates whether you need the read-your-writes LSN gate from L8. For CDC (L10), `pg_replication_slots` is a standing disk-safety monitor: an `active = false` slot that no consumer is draining pins WAL forever and will eventually fill the disk and take the primary down. That's the classic 3am CDC page.

**Power move.** Alert on *slot retention bytes*, not just consumer liveness. A consumer process can be "up" and heartbeating while silently failing to advance its slot; the retained-WAL number is the ground truth that catches a wedged-but-alive consumer before the disk does.

**Blind spot.** Lag is reported from the replica's last checkpoint of progress — a replica that has *stopped replying entirely* can show deceptively frozen numbers rather than exploding ones. Absence of increasing lag is not the same as healthy; confirm the replica is actually connected.

## Choosing under pressure

**"A specific endpoint got slow."** Start at the ORM query log or `pg_stat_statements` to see *what SQL* that endpoint emits — you're first ruling out N+1 (many calls) before assuming one slow query. Once you have the offending statement, `EXPLAIN (ANALYZE, BUFFERS)` it. Don't reach for plans first; you might be optimizing a query that runs 200 times when the fix is to make it run once.

**"The whole database is slow, no single query named."** `pg_stat_statements` sorted by total time, over a fresh window. It ranks the entire workload by real cost and hands you the top offender to drill into. This is the "where do I even start" tool.

**"A query is hanging / connections are piling up."** `pg_stat_activity` first — look for `idle in transaction` and long-`active` sessions. If it's a mutual block, join through `pg_locks` for the wait graph. You're looking for a *stuck* session, and the answer is almost always a transaction someone forgot to close.

**"Users see stale data right after writing."** This is replication lag (L8), not a bug in the write. Check `pg_stat_replication` / LSN delta to confirm the replica is behind, then decide whether the fix is a read-your-writes LSN gate or routing that user's next read to the primary.

## Setup that pays rent

The staff move is that the incident is never the time to *add* instrumentation — by then the evidence has already scrolled past. You wire these up cold, so the data is waiting when you need it:

- **Install `pg_stat_statements` now, in every environment.** It's a shared-library extension that must be loaded at server start, so retrofitting it during an incident means a restart you can't afford. Loaded ahead of time, it's already been accumulating the workload history you'll want the moment latency spikes.
- **Set `log_min_duration_statement` to a sane threshold.** This logs the full text (and parameters) of any statement slower than the threshold — a persistent record of individual slow queries, which is exactly what the live views can't give you after the fact. Start conservative so you don't drown the log, then tighten.
- **Enable `auto_explain` for slow statements.** The `auto_explain` contrib module captures the actual execution plan of queries that cross a duration threshold, automatically, in the log. This is the difference between "we saw it was slow" and "here is the exact plan it ran when it was slow" — you cannot reproduce a bad plan after the statistics have shifted, so you have to capture it when it happens.
- **Turn on `log_lock_waits`.** It logs whenever a session waits longer than `deadlock_timeout` for a lock, giving you a durable trail of contention events that `pg_locks` can only show while they're live. Pair it with logging of deadlocks (`40P01`) so every lock incident leaves a footprint.
- **Enable `track_io_timing`.** Without it, `EXPLAIN (ANALYZE, BUFFERS)` reports pages touched but not the *time* spent on I/O — turning it on lets your plans distinguish CPU-bound from I/O-bound work, which changes the fix entirely.
- **Stand up replication-lag and slot-retention alerts before you route a single read to a replica or attach a single CDC consumer.** The disk-fill-from-an-undrained-slot failure (L10) and the stale-read hazard (L8) are both entirely predictable and entirely preventable with a threshold alarm you set up on day zero.

## See also

- [./debug.md](./debug.md) — the staff-level debugging playbook that puts these instruments to work.
- [./high-level-lesson.md](./high-level-lesson.md) — the 10-level course these tools serve; the concept ground truth.
- [./L05-index-types.md](./lessons/L05-index-types.md) — reading EXPLAIN ANALYZE and choosing index shapes in depth.
- [./L07-deadlock-mvcc.md](./lessons/L07-deadlock-mvcc.md) — `pg_locks` / `pg_stat_activity` in the deadlock context.
- [./L08-replication-lag-ryw.md](./lessons/L08-replication-lag-ryw.md) — LSN comparison, vacuum, and the replication views.
- [../postgresql/_index.md](../postgresql/_index.md) — Postgres-specific operational depth.
- [../query-optimization/_index.md](../query-optimization/_index.md) — going deeper on planning and index tuning.
