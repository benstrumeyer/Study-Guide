# SQL query sandbox

> A relational database is just a set of named, typed tables — and SQL is the language that lets you slice, filter, and sort those tables with a single declarative sentence.

## Intuition

Think of a spreadsheet where every column has a strict type enforced by the database engine rather than the person entering data. The *type* isn't decoration — it's a contract: the engine stores `numeric` amounts without the rounding errors that floating-point arithmetic introduces, keeps `timestamptz` datetimes anchored to UTC so they survive daylight-saving changes, and generates `uuid` primary keys that are globally unique without a central counter. SQL's `SELECT … WHERE … ORDER BY` is your query language: you describe *what* rows you want, not *how* to find them, and the database figures out the retrieval.

## What's actually happening

Every SQL query runs against a **schema** — a declaration of tables and their column types. Types are the first design decision that matters:

- **`numeric(10, 2)`** stores exact decimal values. `float` would silently accumulate rounding error on currency arithmetic (`0.1 + 0.2` is not exactly `0.3` in IEEE-754). For money, always `numeric`.
- **`timestamptz`** ("timestamp with time zone") stores a UTC instant and converts to the session timezone on display. `timestamp` (without timezone) drops the offset, which causes silent data corruption when servers change timezone or users are in different regions.
- **`uuid`** is a 128-bit random identifier. It avoids the sequential-leak problem of a `serial` (integer) key and allows rows to be created in multiple places without coordination — useful for distributed systems and for not exposing a record count to the outside world.

A `SELECT` statement has three core clauses you use every day:

- **`SELECT <columns>`** — choose which columns to return (or `*` for all).
- **`WHERE <predicate>`** — filter rows; the database evaluates the predicate per row and keeps only those where it's true. Comparisons work intuitively on every type: `amount > 100`, `placed_at >= '2024-04-01'`, `status = 'pending'`.
- **`ORDER BY <column> [DESC]`** — sort the result set. Without `ORDER BY`, the database makes no guarantee about row order, even if it looks stable in practice.

## Walkthrough

The PoC seeds a single `orders` table with eight rows. `server.ts` exposes two routes:

**`GET /schema`** — returns the column list and the full set of preset queries. This route needs no database connection; it is always available and is called on page load to populate the schema panel and the preset buttons.

**`GET /query?preset=<key>`** — runs a named, hard-coded SQL query against Postgres. On every call the server runs `SEED_SQL` first (`CREATE TABLE IF NOT EXISTS` + `INSERT … ON CONFLICT DO NOTHING`), so the table and its rows are always present regardless of whether you just started a fresh database. The query result includes both the raw `rows` and the `fields` metadata — specifically the Postgres **OID** (object identifier) of each column's type, which the client translates into a human-readable label (`uuid`, `numeric`, `timestamptz`, etc.) and color-codes.

The six presets cover every concept in the cluster:
- **All orders** — `ORDER BY placed_at DESC` to see newest first; no filter.
- **Completed USD orders** — `WHERE currency = 'USD' AND status = 'completed'`, showing how two equality conditions combine with `AND`.
- **Alice's orders** — single-customer filter, ascending `ORDER BY`.
- **High-value orders (> $100)** — numeric comparison demonstrating that `>` on a `numeric` column works exactly.
- **Orders since April 2024** — range filter on `timestamptz` using an ISO-8601 literal; Postgres parses and compares it as an instant.
- **Pending orders** — plain equality on the status column.

Each result panel shows: the SQL verbatim, a plain-English description of what the clause does, the returned rows, and a per-column type badge derived from the OID. UUID values are truncated to 8 characters in the UI to save space — the full value is the actual `uuid` type in the database. When Postgres is not running, the `/query` route returns `503` with a `hint` to start the Docker profile; the UI shows the error with the hint text so you know exactly what to do.

## Tools

- **PostgreSQL** — the real database engine; `numeric`, `timestamptz`, and `uuid` are all native Postgres types, and the behavior described here is the actual engine behavior, not a simulation.
- **`pg` (node-postgres)** — the Node.js driver; `client.query()` returns both `rows` (the data) and `fields` (column metadata including OIDs), which is how the UI knows the type of every column at runtime.
- **`psql`** — the Postgres command-line client; run `\d orders` to inspect the schema, and paste any query from the preset list to run it interactively. Indispensable for exploring and debugging SQL.
- **`EXPLAIN`** — prefix any `SELECT` with `EXPLAIN` (or `EXPLAIN ANALYZE` to actually run it) to see the query plan: which indexes the planner chose, estimated vs actual row counts, and where time was spent. Use it whenever a query is slower than expected.
- **`pg_typeof(val)`** — Postgres function that returns the type name of any expression; useful for confirming the actual storage type of a computed or coerced value in `psql`.
- **DevTools Network panel** — inspect the `/query` response to see the raw JSON, including the `fields` array with OIDs, exactly as the client receives it.
- **Docker (`npm run up:sql`)** — starts the Postgres container; the routes return `503` with a helpful message until this is running.
