# Relational Databases — Rubric

Ten levels, one per lesson, in ladder order. Each level is written as something you can
*do* — not something you can recognise. The "stuck between levels" line is the honest
tell that you have the vocabulary of the next level but not yet the reflex.

Route up: [concepts.md](./concepts.md). Instrument panel: [tools.md](./tools.md).
Failure playbook: [debug.md](./debug.md).

---

## Level 1 — Typed tables and a single declarative statement
**Lesson:** [L01 — SQL query sandbox](./lessons/L01-query-sandbox.md)

You can:
- Read a schema as a set of named, typed columns and say what each type buys you —
  `numeric` for money because `float` accumulates rounding error, `timestamptz` because a
  bare `timestamp` drops the offset and corrupts silently, `uuid` because it needs no
  central counter.
- Write `SELECT … WHERE … ORDER BY` and describe *what* you want without describing how to
  find it.
- Combine two predicates with `AND`, compare a `numeric` column exactly, and range-filter a
  `timestamptz` against an ISO-8601 literal.
- State why a result set with no `ORDER BY` has no guaranteed order even when it looks stable.

**Stuck between 1 and 2:** you can write single-table queries fluently but you reach for a
second query when you need data from a second table, because you are not yet confident about
which rows a join keeps.

---

## Level 2 — Keys, and which rows survive a join
**Lesson:** [L02 — Join visualizer](./lessons/L02-join-visualizer.md)

You can:
- Explain a primary key as a uniqueness guarantee that comes with a B-tree index, and a
  foreign key as a constraint the engine enforces — not documentation.
- Predict the row count of an `INNER JOIN` versus a `LEFT JOIN` on the same data *before*
  running it, including the duplicate rows a one-to-many produces.
- Say why a left row with no match survives with `NULL` in every right column.
- Choose `COUNT(o.id)` over `COUNT(*)` after a `LEFT JOIN` because `COUNT(*)` counts the
  all-NULL row, and wrap `SUM` in `COALESCE(…, 0)` so the summary means something.

**Stuck between 2 and 3:** your joins are correct but your schema still repeats the same fact
on many rows, and your application still loops over parents issuing one query per child.

---

## Level 3 — One fact in one place, and one round trip
**Lesson:** [L03 — Normalization & the N+1 problem](./lessons/L03-normalization-n-plus-one.md)

You can:
- Name the transitive dependency that breaks 3NF in a flat table and pull the offending
  columns into their own table with a foreign key back.
- Say what 1NF and 2NF forbid, and describe denormalization as a deliberate read-performance
  trade rather than an accident.
- Recognise the N+1 shape in ORM code — one query for the parents, one per parent for the
  children — and explain why it is invisible at five rows and fatal at fifty thousand.
- Replace it with a single join and regroup the flat result in memory.
- State that a foreign key does not create an index; you add it, or every child lookup is a
  sequential scan paid N times.

**Stuck between 3 and 4:** you can aggregate with `GROUP BY` but you lose the individual rows
whenever you need a per-row ranking or a running total alongside them.

---

## Level 4 — Looking sideways without collapsing the result
**Lesson:** [L04 — Window functions, CTEs & leaderboard](./lessons/L04-window-functions.md)

You can:
- Explain that `OVER (…)` is what turns an aggregate into a window function, and that the row
  is never removed from the output.
- Pick correctly between `ROW_NUMBER`, `RANK`, and `DENSE_RANK` by what you want ties to do —
  unique ordinal, shared rank with a gap after, or shared rank with no gap.
- Use `PARTITION BY` to reset a calculation per group, and a `ROWS UNBOUNDED PRECEDING` frame
  to make a running total explicit.
- Name an intermediate result with a CTE so it is computed once, instead of a correlated
  subquery that re-runs per row.
- Write a `WITH RECURSIVE` anchor plus recursive step to walk a tree of arbitrary depth,
  accumulating depth and a path — the only standard-SQL way to do it.

**Stuck between 4 and 5:** your SQL expresses anything you want, but you cannot say why one
correct query takes ten seconds and another takes ten milliseconds.

---

## Level 5 — Making the planner skip the table
**Lesson:** [L05 — Index types & query planning](./lessons/L05-index-types.md)

You can:
- Choose an index type on purpose: B-tree for equality, range, and `ORDER BY`; hash for bare
  equality only; GIN for elements inside a value (array membership, JSONB containment,
  full-text); GiST for geometry, ranges, and other user-defined types.
- Order composite index columns so the leading prefix matches the equality predicate and the
  trailing column matches the range and the sort.
- Reach for a partial index when you always query a small slice of a large table, and a
  covering `INCLUDE` index when you want an index-only scan with zero heap access.
- Read `EXPLAIN (ANALYZE, BUFFERS)` and separate estimated cost from actual time, spot a large
  estimated-vs-actual row gap as stale statistics, and fix it with `ANALYZE`.
- Compare plans against a no-index baseline instead of guessing at improvement.

**Stuck between 5 and 6:** single queries are fast and correct, but under concurrent load you
see results that contradict themselves and you have no vocabulary for why.

---

## Level 6 — Choosing how much of the world leaks in
**Lesson:** [L06 — Isolation levels & phantom reads](./lessons/L06-isolation-levels.md)

You can:
- Distinguish a dirty read, a non-repeatable read, and a phantom read by exactly what changed —
  uncommitted data, the same row's value, or the set of rows matching the same `WHERE`.
- Order READ UNCOMMITTED → READ COMMITTED → REPEATABLE READ → SERIALIZABLE by what each forbids.
- Explain that MVCC gives readers a snapshot without blocking writers, that READ COMMITTED
  takes a fresh snapshot per statement while REPEATABLE READ fixes it at the transaction's
  first read, and that this is precisely why phantoms disappear at the stricter level.
- Reproduce a phantom deliberately with two separate connections, and read the result as
  evidence rather than as a bug.
- Argue the trade in both directions — too loose gives load-dependent heisenbugs, too strict
  gives serialization failures and lock contention.

**Stuck between 6 and 7:** you can pick an isolation level, but when transactions hang or abort
against each other your only move is to retry.

---

## Level 7 — Breaking wait-for cycles by convention
**Lesson:** [L07 — Deadlocks & the lock-ordering fix](./lessons/L07-deadlock-mvcc.md)

You can:
- Describe a deadlock as a cycle in the wait-for graph, and identify the cross-hold that
  creates it — A holds row 1 wanting row 2 while B holds row 2 wanting row 1.
- Recognise `ERROR 40P01: deadlock detected` as the detector choosing a victim and rolling it
  back so the survivor's lock is granted.
- Fix it by convention: every caller acquires the same resources in the same order, which
  converts a cycle into a brief wait.
- Explain why plain readers take no lock at all — MVCC filters row versions by `xmin`/`xmax`
  against the snapshot — while two writers on the same row must serialize.
- Use `pg_locks` joined to `pg_stat_activity` to see who holds what and who is waiting, and
  know that `deadlock_timeout` controls how fast the detector fires.

**Stuck between 7 and 8:** you reason well about one database instance, but you cannot say what
a user sees when reads and writes go to different machines.

---

## Level 8 — Reasoning about a replica that is always behind
**Lesson:** [L08 — Replication lag & read-your-writes](./lessons/L08-replication-lag-ryw.md)

You can:
- Explain streaming replication as WAL shipped and replayed, and lag as the gap between
  `pg_current_wal_lsn()` on the primary and `pg_last_wal_replay_lsn()` on the replica.
- Predict the stale-read hazard concretely: write to the primary, redirect to a replica-backed
  read, and the writer's own change is missing until they refresh.
- Implement read-your-writes — capture the write LSN, compare it to the replica's replay LSN,
  then either wait or fall back to the primary — and state that the guarantee covers only the
  writing session while everyone else stays eventually consistent.
- Explain bloat as MVCC's dead tuples accumulating from updates and deletes, read
  `n_live_tup`/`n_dead_tup` from `pg_stat_user_tables`, and know that `VACUUM ANALYZE`
  reclaims space for reuse and refreshes planner statistics without returning bytes to the OS.

**Stuck between 8 and 9:** you can operate a running system, but changing its schema still means
a maintenance window because you assume one `ALTER TABLE` is the migration.

---

## Level 9 — Changing the schema while traffic is on it
**Lesson:** [L09 — Online schema migration: expand / contract](./lessons/L09-expand-contract-migration.md)

You can:
- State the real constraint: during a rolling deploy both the old and new application versions
  hit the same schema, so the schema must never disagree with any running version.
- Split a rename into expand (add the nullable column — a metadata-only change on Postgres 11+,
  no rewrite, no lock), backfill (small batches with short-lived row locks until the
  `WHERE … IS NULL` predicate drains), and contract (`SET NOT NULL`, then drop the old column).
- Refuse to contract while any NULL remains, as a safety check rather than a hope.
- Use `NOT VALID` plus a later `VALIDATE CONSTRAINT` when the table is too large to risk even a
  brief full-table lock.
- Generalise the pattern past renames — type changes, splitting a column, adding a
  non-nullable column, changing constraints.

**Stuck between 9 and 10:** your database is safe to evolve, but keeping a search index, cache,
or warehouse in sync still means application code that dual-writes.

---

## Level 10 — Treating the log as the integration point
**Lesson:** [L10 — CDC pipeline from the Postgres WAL](./lessons/L10-cdc-wal-pipeline.md)

You can:
- Explain that the WAL already exists for crash safety, and that logical replication exposes a
  decoded, table-level view of it.
- Set up the two objects CDC needs — a publication declaring which tables are exposed, and a
  replication slot that acts as a durable named cursor into the WAL.
- Say why a slot is safe *and* dangerous: Postgres will not discard WAL a slot has not
  confirmed, so a consumer may go offline briefly without data loss — and an inactive,
  never-drained slot accumulates WAL until the disk fills.
- Choose a decoder deliberately: `test_decoding` for human-readable output while learning,
  `pgoutput` for production and for tools built on it.
- Drain events with `pg_logical_slot_get_changes` (which advances the slot) versus peek without
  advancing, and apply them downstream as upserts and deletes.
- Describe the payoff: the application writes once, and the fan-out to every sink is
  infrastructure rather than application code.

**Past level 10:** you stop treating the database as a place rows are kept and start treating it
as an ordered log of facts that other systems subscribe to. The depth companions to each half of
this ladder are listed at the bottom of [_index.md](./_index.md).
