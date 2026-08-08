# MVCC, Vacuum, and Bloat
> **The database is slow and growing**: understand why dead tuples accumulate, how autovacuum reclaims them, and why wraparound is an existential threat.

**Tier:** Advanced  ·  **Lesson handle:** Reproduce table bloat by running a churn workload, observe dead tuples and bloat via `pg_stat_user_tables` and a bloat query, then show that autovacuum (or a manual VACUUM) reclaims visibility and restores index-only scans — and explain when VACUUM FULL is the wrong tool.

---

## Intuition

Picture a legal archive where no document is ever physically destroyed. When a clerk amends a contract, they do not erase the old version — they place a new copy in the folder and write "superseded at 3:14 PM" on the old one. Any colleague who started reading the old version before 3:14 PM can finish reading it undisturbed; a colleague who starts after 3:14 PM picks up the new version automatically. Nobody waits for a lock on the folder.

That is exactly what PostgreSQL's Multi-Version Concurrency Control (MVCC) does with rows. When you `UPDATE` a row, Postgres does not overwrite anything. It writes a brand-new row version (called a **tuple**) to the table and marks the old version as expired. When you `DELETE` a row, it marks the existing tuple expired but leaves the bytes where they are. Every running transaction sees a consistent snapshot of the data as of the moment that transaction began, without any row-level locking. Readers never block writers; writers never block readers.

The catch is obvious once you see it: all those expired old versions — "dead tuples" — sit in the table file taking up disk space and slowing down sequential scans and index lookups. The archive folder grows even though most of what is in it is superseded paper. Someone has to come through periodically, confirm that nobody is still reading any of those old copies, and reclaim the space. That someone is **VACUUM**.

VACUUM is the custodian. It walks through the table, identifies dead tuples that no running transaction can still see, marks those pages as reusable, and updates the **visibility map** — a compact side-file that records which pages contain only live, visible tuples. That visibility map is what makes **index-only scans** possible: if a page is flagged "all live," an index scan can return the answer without touching the heap at all.

There is one more urgency that pushes this from "important" to "existential": **transaction ID wraparound**. Postgres uses a 32-bit counter to number transactions. That counter wraps around after about two billion transactions. If a table's oldest un-vacuumed transaction ID gets too close to the current counter, Postgres will protect itself by refusing all writes — a full database freeze — until the wraparound hazard is resolved. Understanding wraparound is the difference between a database administrator and someone who eventually gets paged at 2 AM.

This lesson teaches you to see all of this in action: reproduce bloat deliberately, measure it, and watch VACUUM clean it up.

---

## What's Actually Happening

### Row versions: xmin, xmax, and the tuple header

Every row stored in a Postgres heap file is a **tuple**. Each tuple carries a small header containing, among other fields:

- **`xmin`** — the transaction ID (XID) of the transaction that inserted this tuple. The tuple is only visible to transactions that started after `xmin` committed.
- **`xmax`** — the XID of the transaction that deleted or superseded this tuple. If `xmax` is zero, the tuple is still live. If `xmax` is set and committed, the tuple is dead (invisible to new transactions, but not yet reclaimed).

When you run `UPDATE orders SET status = 'shipped' WHERE id = 42`, two things happen atomically in storage:

1. A new tuple is inserted with the new `status` value; its `xmin` is your current transaction's XID.
2. The old tuple's `xmax` is set to your transaction's XID.

The old tuple is now a **dead tuple** — no new transaction will ever see it — but its bytes remain in the 8 KB heap page until VACUUM removes them.

```mermaid
stateDiagram-v2
    [*] --> Live: INSERT sets xmin
    Live --> Dead: UPDATE/DELETE sets xmax
    Dead --> Reclaimed: VACUUM marks space reusable
    Live --> Frozen: VACUUM freezes old xmin
    Frozen --> Dead: UPDATE/DELETE sets xmax
    Reclaimed --> [*]
```
*A tuple's life from insert to reclamation, and the freezing path that guards against XID wraparound.*

You can see this directly with the `pageinspect` extension:

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;

-- After updating a row, inspect the raw page:
SELECT lp, lp_off, t_xmin, t_xmax, t_ctid
FROM heap_page_items(get_raw_page('orders', 0))
LIMIT 20;
```

You will see two entries for the same logical row: the old one with `t_xmax` set to your update's XID, and the new one with `t_xmax = 0`.

### The visibility map and index-only scans

Alongside every heap file Postgres maintains a **visibility map** (VM) — a compact bitset, two bits per heap page:

- **All-visible bit**: every tuple on this page is visible to all current and future transactions. VACUUM sets this after cleaning a page.
- **All-frozen bit**: every tuple on this page has been frozen (explained in the wraparound section below).

When the query planner considers an **index-only scan**, it checks the visibility map. If the target page is all-visible, the executor returns the column value directly from the index leaf node without touching the heap. That is dramatically faster for read-heavy workloads. But after a wave of updates, many pages lose their all-visible bit, forcing the planner back to heap fetches — which is one reason a bloated table is slower than just the extra storage suggests.

### HOT updates

Postgres has an optimization called **Heap-Only Tuple (HOT)** updates. If an update does not change any indexed column AND the new tuple version fits on the same heap page as the old one, Postgres creates a chain between old and new tuple within the same page — no index entry needs to be added. The index still points to the old tuple's slot, and Postgres follows the HOT chain at query time to reach the current version. VACUUM can prune HOT chains cheaply, reclaiming the old slot without a full index vacuuming pass.

HOT updates matter because they reduce index bloat and allow intra-page cleanup to happen without a full VACUUM. When you design tables, choosing a page `fillfactor` below 100 (e.g., 70 or 80) leaves room on each page for HOT update versions, increasing the hit rate.

```sql
-- Create a table with room for HOT updates:
CREATE TABLE sessions (
    id bigint PRIMARY KEY,
    user_id int NOT NULL,
    last_seen timestamptz NOT NULL,
    metadata text
) WITH (fillfactor = 70);
```

### VACUUM vs VACUUM FULL

`VACUUM` (standard) does the following:

1. Scans the table for dead tuples.
2. Removes dead tuples from pages, marking space as reusable.
3. Updates the free space map (FSM) so new inserts can reuse that space.
4. Updates the visibility map.
5. Optionally vacuums indexes (by default, yes).
6. Updates `pg_class.relfrozenxid` to advance the freeze horizon.

Crucially, standard VACUUM does **not** return space to the OS. A 10 GB table that gets vacuumed might still report 10 GB in `pg_relation_size` — the freed pages are available for future inserts but the file does not shrink. That is correct and expected behavior.

`VACUUM FULL` is different: it rewrites the entire table into a new heap file, defragmenting everything and returning unused space to the OS. The cost is severe: it acquires an **exclusive lock** on the table for the entire duration, blocking all reads and writes. For a large table, that can mean minutes or hours of downtime. It also temporarily needs extra disk space for the new copy.

The practical rule: never reach for `VACUUM FULL` as a routine maintenance step. It is the right tool only when a table has shrunk dramatically in row count (e.g., after a massive delete that will not be reversed) and you need the disk space back. For ongoing bloat management, tune autovacuum so standard VACUUM runs frequently enough.

### Autovacuum

Autovacuum is a background daemon that launches worker processes to vacuum and analyze tables automatically. It monitors `pg_stat_user_tables` and triggers a VACUUM when the estimated number of dead tuples crosses a threshold. The default threshold is roughly:

```
autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor * reltuples
```

With default settings (`threshold = 50`, `scale_factor = 0.2`), autovacuum fires when dead tuples exceed 20% of the total row count plus 50. For a table with a million rows, that is 200,050 dead tuples before autovacuum intervenes — which can mean significant bloat on a high-churn table. Large, write-heavy tables need per-table overrides:

```sql
ALTER TABLE orders SET (
    autovacuum_vacuum_scale_factor = 0.01,  -- trigger at 1% dead tuples
    autovacuum_vacuum_threshold = 1000       -- minimum 1000 dead tuples
);
```

Autovacuum also runs **ANALYZE** to keep table statistics fresh, which is how the planner gets accurate row estimates (the topic of L05).

### Transaction ID wraparound — the existential threat

Every transaction in Postgres gets a 32-bit XID. After about two billion transactions, the counter would wrap around and old XIDs would appear "in the future" — the visibility logic would break catastrophically. Postgres prevents this through **freezing**.

During VACUUM, tuples whose `xmin` is old enough (older than `vacuum_freeze_min_age` transactions ago, by default around 50 million) have their `xmin` replaced with a special frozen XID that is considered older than everything. Frozen tuples are permanently visible; they are immune to wraparound.

The critical metric is `pg_database.datfrozenxid` and per-table `pg_class.relfrozenxid` — the oldest non-frozen XID in the database/table. If the gap between the current XID and `relfrozenxid` grows past a configurable limit (default: 200 million transactions), Postgres enters **autovacuum wraparound prevention mode**, aggressively vacuuming even tables it would otherwise skip. If the gap reaches the hard limit (default: around 2 billion, minus a safety buffer), Postgres will shut down all write transactions with the message:

```
ERROR: database is not accepting commands to avoid wraparound data loss
```

This is not theoretical. It has taken down production systems. The monitoring check is simple:

```sql
SELECT datname,
       age(datfrozenxid) AS xid_age,
       2000000000 - age(datfrozenxid) AS xids_remaining
FROM pg_database
ORDER BY xid_age DESC;
```

If `xid_age` is climbing toward the hundreds of millions and autovacuum is not keeping up, you need to investigate immediately. Common causes: a long-running transaction holding back the horizon (check `pg_stat_activity` for old transactions), autovacuum being too throttled, or a table that autovacuum cannot keep up with due to write volume.

---

## The Workflow (copy this)

This procedure walks you through reproducing bloat, measuring it, watching VACUUM clean it up, and verifying the visibility map is restored.

### Step 1 — Set up a churn table

```sql
-- Start fresh
DROP TABLE IF EXISTS churn_demo;

CREATE TABLE churn_demo (
    id        bigserial PRIMARY KEY,
    counter   int NOT NULL DEFAULT 0,
    payload   text NOT NULL DEFAULT repeat('x', 200)
);

-- Seed with 100,000 rows
INSERT INTO churn_demo (counter)
SELECT generate_series(1, 100000);

ANALYZE churn_demo;
```

### Step 2 — Snapshot baseline stats

```sql
-- Baseline: should show 0 dead tuples
SELECT relname,
       n_live_tup,
       n_dead_tup,
       last_vacuum,
       last_autovacuum,
       last_analyze
FROM pg_stat_user_tables
WHERE relname = 'churn_demo';
```

Also record the table size:

```sql
SELECT pg_size_pretty(pg_relation_size('churn_demo')) AS heap_size,
       pg_size_pretty(pg_total_relation_size('churn_demo')) AS total_size;
```

### Step 3 — Run a churn workload to produce bloat

Update every row multiple times. Each update leaves a dead tuple behind.

```sql
-- Three passes of full-table updates
UPDATE churn_demo SET counter = counter + 1;
UPDATE churn_demo SET counter = counter + 1;
UPDATE churn_demo SET counter = counter + 1;
```

If autovacuum might fire too quickly, disable it temporarily for this demo table:

```sql
ALTER TABLE churn_demo SET (autovacuum_enabled = false);
-- Then re-run the updates above
```

### Step 4 — Observe the bloat

Check dead tuple count (you may need to wait a moment, or run a quick `SELECT count(*)` to refresh the stats collector):

```sql
SELECT relname,
       n_live_tup,
       n_dead_tup,
       round(n_dead_tup::numeric / nullif(n_live_tup + n_dead_tup, 0) * 100, 1) AS dead_pct
FROM pg_stat_user_tables
WHERE relname = 'churn_demo';
```

Expected output after three full-table updates: roughly 300,000 dead tuples vs. 100,000 live, so about 75% dead.

Check table size — it should have grown roughly 3-4x:

```sql
SELECT pg_size_pretty(pg_relation_size('churn_demo')) AS heap_size;
```

Check whether an index-only scan is now being forced back to heap fetches:

```sql
-- Force an index-only scan candidate and check the plan
EXPLAIN (ANALYZE, BUFFERS)
SELECT id FROM churn_demo WHERE id BETWEEN 1 AND 10000;
```

Before the bloat, the plan should say `Index Only Scan` with `Heap Fetches: 0`. After the churn, you will see `Heap Fetches` climb into the thousands because pages are no longer all-visible.

### Step 5 — Run VACUUM and observe recovery

```sql
-- Re-enable autovacuum first (good hygiene)
ALTER TABLE churn_demo RESET (autovacuum_enabled);

-- Manual vacuum with verbose output so you can see what it does
VACUUM (VERBOSE, ANALYZE) churn_demo;
```

The verbose output will tell you:
- How many dead tuples it found and removed
- How many pages were scanned and how many had removable tuples
- Whether index vacuuming was performed
- The new `relfrozenxid` value

### Step 6 — Verify recovery

```sql
-- Dead tuples should now be 0 (or very close)
SELECT relname, n_live_tup, n_dead_tup, last_vacuum
FROM pg_stat_user_tables
WHERE relname = 'churn_demo';
```

Re-run the EXPLAIN from Step 4. You should see `Heap Fetches: 0` restored — the visibility map has been updated, and index-only scans work again.

Note that `pg_relation_size` will not shrink back to the pre-churn baseline (that is VACUUM FULL territory), but future inserts will reuse the reclaimed pages, so the table will not continue growing.

### Step 7 — Check wraparound health

```sql
-- Check the age of the oldest frozen XID across all databases
SELECT datname,
       age(datfrozenxid) AS xid_age,
       2000000000 - age(datfrozenxid) AS xids_remaining
FROM pg_database
ORDER BY xid_age DESC;

-- Check per-table freeze horizon
SELECT relname,
       age(relfrozenxid) AS xid_age
FROM pg_class
WHERE relkind = 'r'
ORDER BY xid_age DESC
LIMIT 20;
```

On a development database, these numbers will be small. On a busy production system, you want `xid_age` safely below the autovacuum wraparound threshold (check `autovacuum_freeze_max_age` in `pg_settings`).

---

## Produce the Artifact

Below is the complete bloat-diagnosis query you should keep in your DBA toolkit. It estimates actual bloat by comparing the number of live tuples against the expected size given the average tuple width, then reports wasted space per table:

```sql
-- Bloat estimation query (simplified; not as precise as pgstattuple but requires no extension)
WITH table_stats AS (
    SELECT
        schemaname,
        relname AS tablename,
        n_live_tup,
        n_dead_tup,
        pg_relation_size(schemaname || '.' || relname) AS heap_bytes,
        -- estimate how much space live tuples should need
        -- 24 bytes overhead per tuple is a rough approximation
        CASE WHEN n_live_tup > 0
             THEN (n_live_tup * 24 +
                   n_live_tup * (pg_relation_size(schemaname || '.' || relname)::float8
                                 / nullif(n_live_tup + n_dead_tup, 0)))::bigint
             ELSE 0
        END AS estimated_live_bytes
    FROM pg_stat_user_tables
    WHERE pg_relation_size(schemaname || '.' || relname) > 8192  -- skip trivial tables
)
SELECT
    schemaname,
    tablename,
    n_live_tup,
    n_dead_tup,
    pg_size_pretty(heap_bytes) AS actual_size,
    round(n_dead_tup::numeric / nullif(n_live_tup + n_dead_tup, 0) * 100, 1) AS dead_pct,
    last_autovacuum,
    last_vacuum
FROM table_stats
JOIN pg_stat_user_tables USING (schemaname, relname)
ORDER BY dead_pct DESC NULLS LAST, heap_bytes DESC
LIMIT 30;
```

For more precise bloat measurement, install the `pgstattuple` extension:

```sql
CREATE EXTENSION IF NOT EXISTS pgstattuple;

-- Returns exact live/dead byte counts by physically scanning the table
SELECT * FROM pgstattuple('churn_demo');
```

`pgstattuple` reports `dead_tuple_percent` directly. Its downside: it does a full sequential scan, so use it during off-peak hours on large tables.

The complete monitoring dashboard for a production system combines these queries:

```sql
-- 1. Tables with high dead tuple percentage (bloat candidates)
SELECT schemaname, relname, n_dead_tup, n_live_tup,
       round(n_dead_tup::numeric / nullif(n_live_tup + n_dead_tup, 0) * 100, 1) AS dead_pct,
       last_autovacuum
FROM pg_stat_user_tables
WHERE n_dead_tup > 1000
ORDER BY dead_pct DESC
LIMIT 20;

-- 2. Tables autovacuum has not touched recently (danger zone on busy systems)
SELECT schemaname, relname, n_dead_tup,
       last_autovacuum,
       now() - last_autovacuum AS since_last_autovacuum
FROM pg_stat_user_tables
WHERE last_autovacuum < now() - interval '24 hours'
   OR last_autovacuum IS NULL
ORDER BY n_dead_tup DESC
LIMIT 20;

-- 3. Wraparound check (run this in every monitoring sweep)
SELECT datname,
       age(datfrozenxid) AS xid_age,
       2000000000 - age(datfrozenxid) AS xids_remaining
FROM pg_database
ORDER BY xid_age DESC;

-- 4. Long-running transactions that block vacuum's freeze horizon
SELECT pid, usename, state, wait_event_type, wait_event,
       now() - xact_start AS txn_age,
       query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
  AND now() - xact_start > interval '5 minutes'
ORDER BY txn_age DESC;
```

---

## Pitfalls

### Pitfall 1: Disabling autovacuum on busy tables

**Symptom:** A developer or DBA sets `autovacuum_enabled = false` on a large table to "reduce overhead" and forgets about it. Dead tuples accumulate unchecked, the table swells to many times its live data size, and query performance degrades steadily.

**Fix:** Never permanently disable autovacuum. If a specific autovacuum run is causing I/O disruption, tune `autovacuum_vacuum_cost_delay` and `autovacuum_vacuum_cost_limit` at the table level to throttle it, rather than disabling it entirely. The overhead of a well-tuned autovacuum is far less than the overhead of a bloated table.

```sql
-- Throttle rather than disable:
ALTER TABLE hot_table SET (
    autovacuum_vacuum_cost_delay = 20,     -- ms pause between cost units
    autovacuum_vacuum_cost_limit = 200     -- cost units before pausing
);
```

### Pitfall 2: Reaching for VACUUM FULL to "fix" bloat

**Symptom:** A table is bloated, so someone runs `VACUUM FULL` expecting a quick fix. Instead the table is locked for 45 minutes during peak hours, causing an incident.

**Fix:** Reserve `VACUUM FULL` for the rare case where a table has permanently shed a large fraction of its rows and you need disk space back immediately. For ongoing bloat, tune autovacuum. For one-time catch-up without locking, consider `pg_repack` — a third-party extension that rewrites the table online without an exclusive lock.

### Pitfall 3: Long-running transactions preventing VACUUM from advancing the freeze horizon

**Symptom:** Dead tuples accumulate even though autovacuum is running frequently. The wraparound age keeps climbing. Checking `pg_stat_activity` reveals a transaction that has been open for hours or days (perhaps a forgotten `BEGIN` in a psql session or a sleeping application connection).

**Fix:** Identify and terminate the offending transaction. VACUUM cannot remove tuples with `xmax` newer than the oldest running transaction's snapshot horizon, and it cannot advance `relfrozenxid` past the oldest `xmin` any running transaction might still need.

```sql
-- Find the oldest transaction and who owns it
SELECT pid, usename, application_name,
       now() - xact_start AS txn_age,
       state, query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY xact_start ASC
LIMIT 5;

-- If safe, terminate it:
SELECT pg_terminate_backend(<pid>);
```

Set `idle_in_transaction_session_timeout` to automatically kill sessions that sit in a transaction doing nothing:

```sql
-- In postgresql.conf or per-database/role:
idle_in_transaction_session_timeout = '10min'
```

### Pitfall 4: Confusing "VACUUM ran" with "bloat is gone"

**Symptom:** `last_autovacuum` shows a recent timestamp, but the table is still bloated and slow.

**Fix:** VACUUM can be throttled or interrupted. Check `pg_stat_activity` to see if a VACUUM worker is currently running and how far it has gotten. Check `pg_stat_user_tables.n_dead_tup` directly after the vacuum completes. If autovacuum is being interrupted repeatedly, it might be due to `autovacuum_vacuum_cost_limit` being too low — the worker hits its cost budget, sleeps, and gets interrupted before finishing. Increasing the cost limit or the number of autovacuum workers (`autovacuum_max_workers`) helps.

### Pitfall 5: Ignoring index bloat

**Symptom:** Standard VACUUM reclaims heap space and the dead tuple count drops to zero, but queries are still slower than expected. `pg_relation_size` on indexes shows they have grown large.

**Fix:** Indexes accumulate bloat separately from the heap. VACUUM removes dead index entries, but index pages may not be compacted. Over time, B-tree index pages can have large numbers of empty slots. Check index bloat:

```sql
-- Rough index bloat check
SELECT indexrelname,
       pg_size_pretty(pg_relation_size(indexrelid)) AS index_size,
       idx_scan,
       idx_tup_fetch
FROM pg_stat_user_indexes
JOIN pg_index USING (indexrelid)
WHERE pg_relation_size(indexrelid) > 1024 * 1024  -- > 1 MB
ORDER BY pg_relation_size(indexrelid) DESC;
```

For severe index bloat, `REINDEX CONCURRENTLY` rebuilds the index without blocking reads (though it does block writes momentarily at the end). This was added in a recent major version of Postgres — verify availability for your version.

```sql
REINDEX INDEX CONCURRENTLY idx_churn_demo_counter;
```

### Pitfall 6: Not monitoring wraparound until it is urgent

**Symptom:** The database suddenly starts refusing writes with a message about wraparound. The on-call engineer has never seen `datfrozenxid` before.

**Fix:** Add wraparound monitoring to your standard alerting. Alert at some comfortable threshold (e.g., xid_age above 500 million) and page at a more urgent threshold (e.g., above 1.5 billion). Do this before you ever need it.

---

## Terms Used

**Tuple** — A single physical row version stored in a heap file. A logical row may have multiple tuple versions in flight simultaneously during MVCC.

**xmin** — The transaction ID stored in a tuple header recording which transaction inserted this version. Determines when the tuple becomes visible.

**xmax** — The transaction ID stored in a tuple header recording which transaction deleted or superseded this version. Zero means the tuple is still live.

**Dead tuple** — A tuple whose `xmax` has been set by a committed transaction. It is invisible to all new transactions but has not yet been physically removed from the heap page.

**VACUUM** — The Postgres maintenance command that removes dead tuples, updates the visibility map and free space map, and advances the freeze horizon. Does not return space to the OS.

**VACUUM FULL** — A more aggressive variant that rewrites the table into a new heap file, returning space to the OS. Requires an exclusive table lock for its entire duration.

**Autovacuum** — The background daemon that launches VACUUM and ANALYZE workers automatically based on dead-tuple thresholds and time intervals.

**Bloat** — The condition where a table or index file has grown significantly larger than the space actually needed to store its live data, due to unreclaimed dead tuples or fragmented index pages.

**Visibility map (VM)** — A compact per-table file with two bits per heap page. The all-visible bit signals that every tuple on that page is visible to all transactions. The all-frozen bit signals that all tuples have been frozen.

**Index-only scan** — A query execution strategy where the executor satisfies the query entirely from index data without fetching the heap, possible only when the visibility map confirms the relevant pages are all-visible.

**HOT update (Heap-Only Tuple)** — An optimization where an update that does not change indexed columns and fits on the same page creates an intra-page chain between old and new tuple versions, avoiding a new index entry.

**fillfactor** — A storage parameter (default 100 for tables) that controls what fraction of each page is filled on initial insert. A lower fillfactor leaves room for HOT updates on the same page.

**Transaction ID (XID)** — A 32-bit counter assigned to each transaction. Used in `xmin`/`xmax` to determine visibility.

**Wraparound** — The condition where the 32-bit XID counter approaches the point where it would cycle back to values used by old transactions, breaking visibility logic. Prevented by freezing old tuples.

**Freezing** — The process of replacing a tuple's `xmin` with a special frozen XID that is considered older than all other XIDs. Frozen tuples are permanently visible and safe from wraparound.

**relfrozenxid** — A per-table value in `pg_class` recording the oldest non-frozen XID in that table. VACUUM advances this as it freezes tuples.

**datfrozenxid** — A per-database value in `pg_database` recording the minimum `relfrozenxid` across all tables in the database. The real wraparound risk metric.

**pgstattuple** — A PostgreSQL extension that performs a physical scan of a table and returns exact counts of live bytes, dead bytes, and free bytes.

**pg_repack** — A third-party PostgreSQL extension that rewrites a table online (without a long exclusive lock), similar to `VACUUM FULL` but safer for production use.

**REINDEX CONCURRENTLY** — A command that rebuilds an index without holding a lock that blocks reads throughout the operation (available from a recent major Postgres version — check your version's docs).

**Free space map (FSM)** — A per-table side file that tracks which pages have free space, allowing INSERT and UPDATE to find reusable pages without scanning the heap.

---

## Going Deeper

**Inspect raw page contents with pageinspect.** The `heap_page_items()` function returns every tuple slot on a page, including dead ones with their raw `xmin`/`xmax` values. Spending 30 minutes running `pageinspect` queries on a table you are actively updating cements everything in this lesson into a tactile understanding.

**Tune autovacuum per-table.** Read the Postgres documentation section on autovacuum storage parameters (`autovacuum_vacuum_scale_factor`, `autovacuum_vacuum_threshold`, `autovacuum_freeze_max_age`). Practice setting per-table overrides on a table you know to be high-churn and observe the effect on `pg_stat_user_tables` over a few hours.

**Explore pg_repack.** If you have a production table that has suffered severe one-time bloat (e.g., after a large backfill or mass delete), `pg_repack` is the safe way to reclaim space without taking the table offline. Understanding when and how to use it is a core production DBA skill.

**Monitor wraparound in staging.** Set up the wraparound monitoring queries from this lesson as a scheduled job in your staging environment. Watch `xid_age` climb during load tests and observe autovacuum's freeze runs keeping it in check.

**Bridge to L08.** Now that you understand how MVCC produces concurrent row versions and why dead tuples accumulate, you are ready to look at what happens when multiple transactions interact — not just one transaction producing dead tuples, but two transactions trying to read and write the same data simultaneously. That is the territory of isolation levels, snapshots, and the anomalies (including write skew) that only Serializable isolation fully prevents. L08 picks up exactly there.
