# Relational Databases

The relational model from the query down to the write-ahead log — ten hands-on lessons built around things you run and watch, not things you read about. The worked examples are PostgreSQL, but everything except the specific system catalogs and the WAL mechanics transfers directly to SQL Server, MySQL, and any other relational engine.

**This guide is laid out flat.** Unlike most guides in this library it has no `rubric.md`, `concepts.md`, or `dictionary.md`, and its lessons sit at the folder root rather than in a `lessons/` subfolder. Links into it must point at a lesson file directly — for example `./L05-index-types.md`.

## Start here

- **[Mini-course](./high-level-lesson.md)** — the whole ladder as one standalone file. This is the one to pull into a mobile chat for voice Q&A when you're away from a terminal.
- **[Tools](./tools.md)** — the instrument panel: what each tool actually answers, one power move per tool, and its blind spot.
- **[Debug](./debug.md)** — how a production Postgres system really fails, the order to look at things in the first fifteen minutes, and the judgment calls that separate senior from mid.

## The ladder

| Lesson | What you'll be able to do |
| --- | --- |
| [L01 — SQL query sandbox](./L01-query-sandbox.md) | Slice, filter, and sort typed tables with single SQL statements. |
| [L02 — Join visualizer](./L02-join-visualizer.md) | Predict which rows survive each join type, and use keys deliberately. |
| [L03 — Normalization & the N+1 problem](./L03-normalization-n-plus-one.md) | Put each fact in exactly one place, and spot the N+1 that follows when you don't. |
| [L04 — Window functions, CTEs & leaderboard](./L04-window-functions.md) | Look sideways at neighbouring rows without collapsing the result set. |
| [L05 — Index types & query planning](./L05-index-types.md) | Choose index type and column order so the planner can skip most of the table. |
| [L06 — Isolation levels & phantom reads](./L06-isolation-levels.md) | Decide how much of the rest of the database is allowed to leak into a transaction. |
| [L07 — Deadlocks & the lock-ordering fix](./L07-deadlock-mvcc.md) | Diagnose a deadlock and fix it by ordering locks rather than by retrying blindly. |
| [L08 — Replication lag & read-your-writes](./L08-replication-lag-ryw.md) | Reason about stale replicas and preserve read-your-writes where it matters. |
| [L09 — Online schema migration: expand / contract](./L09-expand-contract-migration.md) | Rename a column under live traffic as a multi-phase deploy instead of one `ALTER TABLE`. |
| [L10 — CDC pipeline from the Postgres WAL](./L10-cdc-wal-pipeline.md) | Tap the write-ahead log to feed a search index, cache, or warehouse downstream. |

## Companion guides

- [Data Modeling](../data-modeling/_index.md) — designing the schema in the first place; this guide is what happens once it exists.
- [SQL Server](../sql-server/_index.md) — the Microsoft-stack counterpart, including T-SQL and stored-procedure practice.
- [Query Optimization](../query-optimization/_index.md) — the depth companion to L05, on reading plans and fixing slow queries.
- [Database Internals](../database-internals/_index.md) — how storage engines, B-trees, and MVCC actually work underneath L05–L07.
- [Database Migrations & Schema Evolution](../database-migrations-schema-evolution/_index.md) — the full discipline behind L09.
- [Data Engineering & Warehousing](../data-engineering-warehousing/_index.md) — where the CDC stream from L10 usually ends up.
