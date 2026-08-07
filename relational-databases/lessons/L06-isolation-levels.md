# Isolation levels & phantom reads

> A transaction's isolation level decides how much the rest of the database is allowed to "leak in" while it runs. Loosen it and you trade consistency for concurrency; a **phantom read** is one specific way that trade bites you.

## Intuition

You're counting cars in a parking lot for a report. **Eyes-open counting** (READ COMMITTED): a car drives in halfway through, your second tally is higher than your first, and your own report contradicts itself. **Photo-first counting** (REPEATABLE READ / SERIALIZABLE): you snap a photo and count from it — cars come and go in reality, but your snapshot is frozen, so both counts agree. The isolation level is just *which of these two counting styles* the transaction uses.

## What's actually happening

A transaction groups statements so they commit or roll back as a unit. **Isolation** (the I in ACID) controls visibility of *other* transactions' committed changes mid-flight. The SQL standard defines anomalies and the levels that forbid them:

- **Dirty read** — seeing another transaction's *uncommitted* data. (Postgres never allows this, even at its loosest.)
- **Non-repeatable read** — re-reading the *same row* and getting a different value because someone committed an update between your reads.
- **Phantom read** — re-running the *same `WHERE`* and getting a different *set of rows* because someone committed an `INSERT`/`DELETE` matching your predicate.

Levels, loosest to strictest: READ UNCOMMITTED → READ COMMITTED → REPEATABLE READ → SERIALIZABLE, each forbidding more anomalies. Postgres implements this with **MVCC** (multi-version concurrency control): every row version is tagged with transaction visibility info, so a reader sees a consistent *snapshot* without blocking writers. At READ COMMITTED each statement gets a fresh snapshot; at REPEATABLE READ the snapshot is fixed at the transaction's first read — which is why phantoms vanish. (Notably, Postgres's REPEATABLE READ already blocks phantoms, stricter than the standard strictly requires.)

## Walkthrough

The PoC runs the anomaly against **real Postgres** using three separate client connections so the isolation is unambiguous (`server.ts`).

Setup per run: create `widgets` if needed, `TRUNCATE … RESTART IDENTITY`, insert exactly **3 red** rows — a clean baseline.

Then the choreography, with two distinct connections A and B:
1. **A** `BEGIN ISOLATION LEVEL <chosen>` and `SELECT count(*) WHERE color='red'` → **3**. This first read also fixes A's snapshot under REPEATABLE READ / SERIALIZABLE.
2. **B** (a separate connection) `INSERT` one more red row — and because it autocommits, that row is now committed and visible to anyone *not* holding an earlier snapshot.
3. **A** runs the *identical* count again.
4. A `COMMIT`s; the response reports `first`, `second`, and `phantom: first !== second`.

The client lets you run each level and shows the verdict:
- **READ COMMITTED** → 3 then **4**: the phantom appears (A's second statement took a fresh snapshot that includes B's insert).
- **REPEATABLE READ / SERIALIZABLE** → 3 then **3**: A counts from its frozen snapshot; B's row is invisible to it.

If Postgres isn't running, every route degrades gracefully — `503` with a hint to start the `sql` Docker profile — so the PoC never hard-crashes; it just tells you what's missing. (Requires `npm run up:sql`; Docker must be running.)

## Tools

- **PostgreSQL** — the real engine; the whole point is to watch MVCC actually hold a snapshot, not simulate it.
- **`pg` (node-postgres)** — the driver; uses *dedicated `Client` connections* (not a pool) because isolation is per-connection-per-transaction — a pooled connection would muddy which transaction sees what.
- **`BEGIN ISOLATION LEVEL …`** — sets the level explicitly per transaction; this is the knob the whole PoC turns.
- **`SHOW transaction_isolation`** — confirms what level the server *actually* applied (catches typos/defaults).
- **`EXPLAIN ANALYZE`** — the day-to-day SQL debug tool: run it on a slow query to see the real plan, row estimates vs actuals, and where time goes.
- **`psql`** — open two terminal sessions and run the `BEGIN`/`INSERT`/`COMMIT` dance by hand to *feel* the anomaly without the app.
- **`pg_locks` / `pg_stat_activity`** — system views to inspect who holds what lock and which transactions are waiting; use when a query hangs or you suspect contention/deadlock.
- **Docker (`npm run up:sql`)** — spins up the Postgres instance; required before the routes work (they 503 with a hint otherwise).

Choosing a level in real systems is exactly this trade — too loose and you get heisenbugs under load, too strict and you pay in serialization failures and lock contention.
