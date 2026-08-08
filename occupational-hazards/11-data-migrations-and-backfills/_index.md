# Data Migrations & Backfills

> Migrations rewrite the live source of truth in place — the cost of doing it right is an extra hour; the cost of doing it wrong is a locked table, orphaned data, and a rollback with no clean path.

---

### Schema changes

- **Locking ALTER on a large live table** — Use a tool like `pt-online-schema-change` (MySQL) or `pg_repack` / `ALTER TABLE ... CONCURRENTLY` patterns (Postgres) that copy the table in the background; never run a bare `ALTER TABLE` on a table with significant row count during live traffic.
- **Adding a NOT NULL column with no default** — Add the column as nullable first, backfill, add the constraint with `SET NOT NULL` (Postgres validates existing rows without a full rewrite if you've pre-filled), then optionally add a default.
- **Creating an index without CONCURRENTLY** — Always use `CREATE INDEX CONCURRENTLY`; it builds the index without holding a write lock, at the cost of taking slightly longer.
- **Deploying code and schema change simultaneously** — Deploy schema changes independently first (additive, backward-compatible), then deploy the code that reads the new shape; never ship both in a single deploy step.
- **Skipping expand/contract** — Follow the four-phase pattern: (1) add new column/table, (2) dual-write and backfill, (3) switch reads to new shape, (4) drop the old column/table only after all readers are gone.

```mermaid
flowchart TD
    A["Phase 1: add new column/table<br/>(additive, backward-compatible)"] --> B["Phase 2: dual-write + backfill<br/>(old and new both populated)"]
    B --> C["Phase 3: switch reads<br/>(app reads from new shape)"]
    C --> D{"All readers confirmed<br/>off the old shape?"}
    D -- no --> C
    D -- yes --> E["Phase 4: drop old column/table"]
```
*The drop only happens after phase 3 is verified — never collapse the four phases into one deploy.*
- **Renaming or dropping a column while readers still reference it** — Use expand/contract: add the new name, migrate all read/write paths, verify zero references to the old name in code and queries, then drop it in a separate migration.

---

### Backfills

- **Backfilling with one giant locking statement** — Batch by primary key range (e.g. `WHERE id BETWEEN :start AND :end`) with a configured batch size (1 000–10 000 rows); never `UPDATE whole_table SET ...` in one shot.
- **No idempotent, resumable batching** — Write the backfill so re-running a batch is safe (use an idempotency key or `WHERE new_col IS NULL`); track the last processed ID so the job can resume from a checkpoint after a crash.

```sql
UPDATE users
SET new_col = compute(old_col)
WHERE id BETWEEN :start AND :start + 5000
  AND new_col IS NULL;
-- record :start as the checkpoint before running the next batch
```
*Batched by ID range, idempotent via the `IS NULL` guard, and resumable from the last checkpoint.*
- **No kill-switch or pause between batches** — Add a `SLEEP` or configurable delay between batches and a feature flag / env var that halts the job; this lets you throttle replication lag or CPU impact without a code deploy.
- **Backfilling under code that old code cannot read on rollback** — Ensure the backfilled data shape is readable by the currently-deployed version of the app before cutting over; if it isn't, the backfill must be deferred until rollback risk is gone.

---

### Safety & reconciliation

- **Irreversible destructive migration with no snapshot first** — Take a table-level backup or snapshot (e.g. `pg_dump -t tablename`, RDS snapshot, `CREATE TABLE bak_tablename AS SELECT * FROM tablename`) before any DROP, mass DELETE, or data-rewriting UPDATE.
- **No row-count or reconciliation check after the migration** — After every migration, assert: source row count == destination row count, spot-check a sample of rows, and confirm no NULL/unexpected values in critical columns before closing the deploy.
- **Coupling schema change and code deploy into one irreversible step** — Treat schema changes and code deploys as independent, separately reversible steps; each must be individually rollback-able without forcing the other to also roll back.
- **No tested down-migration or documented rollback procedure** — Write and test the `down` migration before you run the `up`; document the exact rollback command sequence and who can approve it so the path is known before it's needed.

---

## Pre-flight checklist

- [ ] **Schema change:** uses CONCURRENTLY / online DDL tool — no bare `ALTER TABLE` on large tables
- [ ] **New NOT NULL column:** added nullable first, backfilled, constraint applied separately
- [ ] **Expand/contract followed:** add → backfill → switch reads → drop (never rename/drop while code references old name)
- [ ] **Code and schema deploy decoupled:** schema is backward-compatible before code ships
- [ ] **Backfill is batched:** uses ID-range chunks, idempotent, resumable from last checkpoint
- [ ] **Backfill has kill-switch:** configurable delay/pause between batches; flag to halt without redeploy
- [ ] **Backfill data readable by current deployed code:** rollback stays safe after backfill starts
- [ ] **Snapshot taken:** table backup exists before any destructive migration runs
- [ ] **Reconciliation queued:** row-count + spot-check assertion runs after migration completes
- [ ] **Down migration written and tested:** rollback procedure documented and verified before running up
