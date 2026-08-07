# Relational Databases

## The ladder

1. [SQL query sandbox](./lessons/L01-query-sandbox.md) — Typed tables (numeric, timestamptz, uuid) and SELECT / WHERE / ORDER BY against a real Postgres orders table with per-column type badges.
2. [Join visualizer](./lessons/L02-join-visualizer.md) — Primary and foreign keys, INNER vs LEFT JOIN row survival, and GROUP BY aggregates where COUNT(o.id) and COALESCE(SUM(...),0) matter.
3. [Normalization & the N+1 problem](./lessons/L03-normalization-n-plus-one.md) — 1NF/2NF/3NF and deliberate denormalization, plus the ORM N+1 pattern measured against the single JOIN that replaces it.
4. [Window functions, CTEs & leaderboard](./lessons/L04-window-functions.md) — OVER windows with ROW_NUMBER/RANK/DENSE_RANK, PARTITION BY, running totals, named CTEs, and WITH RECURSIVE tree traversal.
5. [Index types & query planning](./lessons/L05-index-types.md) — B-tree, hash, GIN, GiST plus composite, partial and covering indexes compared on one query via EXPLAIN (ANALYZE, BUFFERS).
6. [Isolation levels & phantom reads](./lessons/L06-isolation-levels.md) — Dirty, non-repeatable and phantom reads across the four isolation levels, reproduced with two connections and explained through MVCC snapshots.
7. [Deadlocks & lock-ordering fix](./lessons/L07-deadlock-mvcc.md) — Row-level locks forming a wait-for cycle, ERROR 40P01 and victim selection, and the lock-ordering convention that prevents it.
8. [Replication lag & read-your-writes](./lessons/L08-replication-lag-ryw.md) — WAL streaming lag measured by LSN comparison, read-your-writes with wait or primary fallback, and MVCC dead-tuple bloat with VACUUM ANALYZE.
9. [Online schema migration: expand / contract](./lessons/L09-expand-contract-migration.md) — Renaming a column under live traffic in three phases — nullable ADD COLUMN, batched backfill, then SET NOT NULL and DROP COLUMN.
10. [CDC pipeline from the Postgres WAL](./lessons/L10-cdc-wal-pipeline.md) — Logical replication via publication and replication slot, draining decoded events with pg_logical_slot_get_changes to feed downstream sinks.

## Reference

- [Rubric](./rubric.md) — rate yourself
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
</content>
</invoke>
