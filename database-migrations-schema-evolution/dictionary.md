---
title: Database Migrations & Schema Evolution — Dictionary
type: dictionary
tags:
  - study-guide
  - database-migrations
---

# Dictionary

**Expand-contract (parallel change)** — A pattern for shipping a breaking schema change as three separate steps: expand (add the new, additive shape alongside the old), migrate (move data and switch reads/writes to the new shape), and contract (remove the now-unused old shape). Each step is independently deployable and reversible until the contract step.

**Backfill** — A data migration that populates or transforms existing rows to match a new schema shape, run as its own phase separate from the DDL change itself, typically in batches over time rather than as a single statement.

**Online schema change** — Any technique for altering a table's schema while it remains readable and writable by production traffic, as opposed to taking the table offline or accepting a long lock.

**DDL lock (ACCESS EXCLUSIVE / metadata lock)** — The lock a database engine takes while applying a schema change. An `ACCESS EXCLUSIVE` lock (Postgres) or full table lock blocks all reads and writes for the duration; a metadata-only lock is brief and doesn't block normal traffic.

**gh-ost** — GitHub's online schema migration tool for MySQL. It copies a table's data into a new shadow table via row-by-row streaming (not triggers) and cuts over atomically, avoiding the long locks of a direct `ALTER`.

**pt-online-schema-change (pt-osc)** — A Percona Toolkit tool for MySQL online schema changes. It creates a shadow table, uses triggers to keep it in sync with live writes, copies existing rows in batches, then swaps the tables in.

**Forward migration** — The "up" half of a migration: the script that applies a schema or data change moving the database from one version to the next.

**Down migration** — The script that reverses a forward migration, returning the schema to its prior state. Not every forward migration has a down migration that can fully restore lost data.

**Idempotent migration** — A migration safe to apply more than once without changing the outcome or erroring — e.g. using `IF NOT EXISTS` guards — which matters when a migration run is retried after a partial failure.

**schema_migrations table** — The history table a migration tool writes to after each successful migration, recording which migrations have already been applied so the tool knows what's left to run.

**Dual write** — Writing every change to both the old and new data path/schema simultaneously during a transition period, so the new path accumulates real data before anything reads from it exclusively.

**Shadow read** — Reading from both the old and new data path and comparing the results (without serving the shadow result to the user) to verify the new path produces correct data before cutting over.

**Feature flag gating** — Wrapping the final cutover to a new schema or data path behind a feature flag, so the flip can be toggled instantly without a code deploy — and just as instantly reverted.

**N-1/N+1 compatibility** — The requirement that, during a rolling deploy, the previous version of the code (N-1) and the next version (N+1) both function correctly against whichever schema version happens to be live at that moment.

**Zero-downtime migration** — A schema or data migration executed such that the application remains fully available — no maintenance window, no failed requests — throughout the change.

**Table rewrite** — A DDL operation that requires the database to rebuild the entire table's physical storage (e.g. changing a column's type in some engines), which is slow and typically holds a heavier lock proportional to table size.

**Metadata-only change** — A DDL operation that only updates the database's catalog/metadata without touching existing row data, making it fast regardless of table size (e.g. adding a nullable column in Postgres).

**Point of no return** — The specific step in a migration sequence after which the change can no longer be cleanly rolled back — typically once old data or the old schema shape has been destructively removed.

**Migration rehearsal** — A dry run of a migration against a copy of production-shaped (and ideally production-scale) data, used to catch lock duration, performance, and correctness issues before running it against the real database.

**Cutover** — The moment a system fully switches from an old data path/schema to a new one — the culmination of an expand-contract or dual-write sequence.

**Checkpointed batch job** — A backfill or long-running data job that records its progress (e.g. the last processed ID) so that if it crashes or is paused, it can resume from where it left off instead of restarting from scratch.

**Additive schema change** — A schema change that only adds structure (a new column, table, or index) without altering or removing anything existing, making it inherently backward-compatible with old code.

**Destructive migration** — A schema or data change that removes or overwrites something (dropping a column, deleting rows, changing a type in a lossy way) and therefore can't be fully undone once applied.
