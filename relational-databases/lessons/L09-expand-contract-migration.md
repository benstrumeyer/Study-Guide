# Online schema migration: expand / contract

> Renaming a column while your app serves live traffic requires a multi-phase deploy — not a single `ALTER TABLE`. The **expand / contract** pattern is the standard way to do it safely at any scale.

## Intuition

Imagine you're replacing a load-bearing wall in a house while people are still living there. You don't knock it down first and then build the new one — you build the new wall *beside* the old one, transfer the load gradually, then remove the old one once nothing depends on it anymore. That's exactly expand / contract: the old column and the new column co-exist for a window of time, the application learns to write to both and read from either, and only once every row carries valid data do you drop the old one.

## What's actually happening

Databases are shared-state systems. When multiple app servers are running — which is always true during a rolling deploy — `Old App v1` and `New App v2` are both hitting the same schema simultaneously. A single-statement `ALTER TABLE ec_users RENAME COLUMN full_name TO display_name` breaks v1 the instant it runs, because v1 still sends `full_name` in every query.

The fix is to never have a moment where the schema disagrees with *any* running version of the application. Expand / contract achieves this by splitting the migration into three safe checkpoints:

**Phase 1 — Expand.** `ALTER TABLE ADD COLUMN display_name text` (nullable, no default). In Postgres 11+ this is a metadata-only operation: it takes no table rewrite, no lock, and completes in microseconds regardless of table size. After this deploy both columns exist; v2 writes both, v1 only writes `full_name` — neither breaks.

**Phase 2 — Backfill.** Rows inserted before v2 was deployed only have `full_name`. A background job copies `full_name → display_name` for each such row in small batches (e.g. 500–1 000 rows per update) with short-lived row locks. This is the *only* phase that touches every row, and because it happens in tiny chunks it never causes noticeable contention. When the loop drains the `WHERE display_name IS NULL` predicate, every row now carries a value in both columns.

**Phase 3 — Contract.** Once the backfill is complete *and* all app servers are on v2 (which reads `display_name`): set `NOT NULL` on `display_name`, then drop `full_name`. The `NOT NULL` constraint validation in Postgres 11+ can also be split: add it as `NOT VALID` first (skips scanning old rows), then `VALIDATE CONSTRAINT` later to scan without blocking writes. Dropping the column is then a safe metadata operation.

The pattern generalises beyond column renames to type changes, splitting one column into two, adding non-nullable columns, and changing constraints.

## Walkthrough

The PoC steps through all four phases against a **real Postgres instance**, exposing each as a separate POST endpoint so you can watch the schema change live.

**Phase 0 — Baseline.** Drops and recreates `ec_users` with a single `full_name text NOT NULL` column and seeds 20 rows. This is the starting state: the schema the old application was built against.

**Phase 1 — Expand.** Calls `ALTER TABLE ec_users ADD COLUMN IF NOT EXISTS display_name text`. Because it is nullable and carries no default, Postgres writes nothing to disk — it is a catalog-only change. The endpoint then inserts 2 additional rows using the *new* write path that populates both columns, simulating the first deploy of v2. In the snapshot you'll see rows 1–20 have `NULL` in `display_name`; rows 21–22 have real values.

**Phase 2 — Backfill.** Loops an `UPDATE … WHERE display_name IS NULL … LIMIT 5` in batches of 5, committing after each. The response reports how many batches and rows were touched. After this phase every row has a non-null `display_name`. NULLs in the snapshot table disappear row by row as each batch commits.

**Phase 3 — Contract.** The server first safety-checks for any remaining NULLs (throws if any exist, so you can't accidentally constrain a half-backfilled table). Then: `ALTER COLUMN display_name SET NOT NULL` followed by `ALTER TABLE DROP COLUMN full_name`. The snapshot now shows only `id` and `display_name` — the old column is gone and the new one is enforced.

The `/snapshot` GET returns the live column list and first 8 rows at any point in the flow, letting the UI reflect the schema state after each phase.

If Postgres is not running every route returns `503` with a hint (`npm run up:sql`) rather than crashing — the same graceful degradation pattern used throughout this lab.

## Tools

- **PostgreSQL** — the real engine; `ADD COLUMN` without a default is the critical Postgres 11+ behavior that makes expand near-zero-cost. On older versions (or MySQL pre-8.0) the same operation rewrites the entire table.
- **`pg` (node-postgres)** — the driver; uses a `Pool` because these operations are short UPDATE batches, not long-lived transactions that need a dedicated `Client`.
- **`ALTER TABLE … ADD COLUMN IF NOT EXISTS`** — the expand step; `IF NOT EXISTS` makes it idempotent so the migration can be re-run safely.
- **`ALTER TABLE … ADD COLUMN … NOT VALID` / `VALIDATE CONSTRAINT`** — advanced Postgres technique to add a NOT NULL constraint without taking a full-table lock; the validate step runs as a non-blocking scan. Used in production when tables are too large to risk even a brief lock.
- **`information_schema.columns`** — the system view queried by `/snapshot` to show which columns currently exist and their nullability; useful during migration to confirm each phase applied correctly.
- **`psql`** — connect directly to inspect `\d ec_users` and watch the schema change between phases; also lets you query `pg_locks` to verify that batch updates aren't blocking concurrent reads.
- **`pg_stat_activity`** — system view to watch in-flight queries; during a backfill job you can observe the batch UPDATEs and confirm they are not accumulating lock waiters.
- **`EXPLAIN ANALYZE`** — profile the backfill UPDATE to confirm it uses the index on `id` and that the `WHERE display_name IS NULL` filter is efficient; if the table lacks an index covering that predicate, each batch may do a sequential scan.
- **`pg_stat_user_tables`** — check `n_dead_tup` and `last_autovacuum` after a large backfill; writing to many rows generates dead tuples and may require a manual `VACUUM ANALYZE` before query plans update.
- **Docker (`npm run up:sql`)** — spins up the Postgres container; required before any route works (they return 503 otherwise).
