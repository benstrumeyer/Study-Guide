# Deadlocks & lock-ordering fix

> A deadlock is what happens when two transactions each hold a lock the other needs — they wait for each other forever, so Postgres kills one to break the stalemate. The fix is always the same: make every caller lock the same resources in the same order.

## Intuition

Two people at a dinner table. Alex grabs the salt, then reaches for the pepper. Bri grabs the pepper first, then reaches for the salt. Each is now waiting for the other to let go. Neither will, because they're both waiting. A deadlock. A third person (Postgres) just picks one of them and says "you lose — put it down and try again."

The fix: agree that everyone always picks up **salt first, pepper second**. Now Bri has to wait for Alex to put down the salt before she can grab it — but once Alex puts it down, Bri can grab both in sequence. No cycle, no deadlock, just a brief wait.

## What's actually happening

Postgres uses **row-level locks** for `SELECT … FOR UPDATE`, `UPDATE`, and `DELETE`. A lock is held until the transaction commits or rolls back. When two transactions need the same set of locked rows but acquire them in opposite order, they create a **wait-for cycle**:

- A holds lock on row 1, waits for row 2.
- B holds lock on row 2, waits for row 1.

Neither can proceed. Postgres runs a **deadlock detector** periodically (triggered whenever a backend starts waiting). It looks for cycles in the wait-for graph using a depth-first search. When it finds one it picks a victim — usually the transaction that's cheapest to retry — and raises `ERROR 40P01: deadlock detected`, rolling back that transaction. The surviving transaction's lock request is then granted.

**MVCC (Multi-Version Concurrency Control)** is what lets Postgres give each transaction a snapshot without blocking plain reads. Every row version carries `xmin` (the transaction that created it) and `xmax` (the transaction that deleted/updated it). A reader doesn't take any lock; it just filters row versions by whether `xmin` committed before its snapshot and `xmax` hasn't. Writers still take row-level locks because two writers updating the *same row* must serialize — a reader seeing a stale version is fine; two writers stomping each other is not.

The **lock-ordering fix** is a convention, not a Postgres feature. It works because a cycle requires at least two parties holding complementary locks. If everyone always acquires lock A before lock B, the first party through gets A, and the second waits on A — never forming the cross-hold that creates a cycle.

## Walkthrough

The PoC runs both scenarios against **real Postgres** using three dedicated `pg.Client` connections per scenario (setup, A, B). Pools would muddy which connection owns which transaction.

**Shared setup:** `accounts` table (id, balance) is created if needed, then wiped and seeded with two rows: `(1, 100)` and `(2, 100)`.

**Deadlock scenario (`POST /deadlock`):**
1. A and B both `BEGIN`.
2. A acquires `SELECT … WHERE id=1 FOR UPDATE` — locks row 1.
3. B acquires `SELECT … WHERE id=2 FOR UPDATE` — locks row 2.
4. Both then fire their blocking requests concurrently via `Promise.allSettled`: A tries to lock row 2, B tries to lock row 1. Postgres's deadlock detector fires, aborts one (the rejected `Promise`), and the other's lock is granted.
5. Both are rolled back. The response reports which side was aborted and the full step-by-step trace.

**Fixed scenario (`POST /ordered`):**
1. A and B both `BEGIN`.
2. A acquires row 1, then row 2, does its updates (`-10/+10`), and commits — releasing both locks.
3. B then acquires row 1 (no wait — A is done), then row 2, does its updates (`+5/-5`), commits.
4. Final balances are returned: row 1 = 95, row 2 = 105.

**Lock inspector (`GET /locks`):** queries `pg_locks` joined to `pg_class` and `pg_stat_activity` to show live row-level lock state on the `accounts` relation — useful if you want to open two `psql` sessions and watch contention in real time.

If Postgres isn't up, every route returns `503` with a hint to start the `sql` Docker profile — same graceful degradation pattern as the L06 PoC.

## Tools

- **PostgreSQL** — the real engine; `ERROR 40P01` is a real Postgres error code you will see in production logs. This PoC reproduces it on demand.
- **`pg` (node-postgres)** — the driver; *dedicated `Client` instances* (not a pool) ensure each connection has its own transaction state and lock set. Pooled connections share nothing about transaction context but using a pool here would risk confusing which connection holds which lock.
- **`SELECT … FOR UPDATE`** — the explicit row-level write-lock statement. Takes a lock immediately (blocking if another transaction holds it) without needing to actually update the row yet.
- **`pg_locks`** — system view; shows every lock currently held or waited on. Join to `pg_class` for table names, `pg_stat_activity` for the SQL being run. Use when a query hangs and you suspect lock contention.
- **`pg_stat_activity`** — shows all active backend connections with their state (`idle in transaction`, `active`, `idle`) and the current/last query. The primary tool for finding stuck or long-running transactions.
- **`deadlock_timeout` (GUC)** — how long Postgres waits before checking for a deadlock cycle (default 1 s). Lower it in dev to make cycles surface faster; don't go too low in prod or the detector runs constantly.
- **`psql`** — open two terminal sessions and manually replay the `BEGIN` / `SELECT FOR UPDATE` / `SELECT FOR UPDATE` dance to *feel* the block, then commit one to unblock the other. Nothing beats doing it by hand once.
- **`EXPLAIN ANALYZE`** — the first tool to reach for on a slow query: shows the actual plan, real vs estimated row counts, and where time goes. Not directly used here (this PoC is about locks, not plans) but essential for slow-query tuning in the same cluster.
- **Docker (`npm run up:sql`)** — spins up Postgres; required before any route works (they 503 with a hint otherwise).
