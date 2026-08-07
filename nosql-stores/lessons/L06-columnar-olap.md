# Columnar / OLAP

> A columnar store groups all the values for each column together on disk, so an analytics query that only touches two out of twenty columns reads one-tenth the data — that's the scan-cost gap.

## Intuition

Picture a spreadsheet printed on paper. A row store is bound like a book: every row is a page, so to tally just the "Amount" column you must flip through every page and glance at every other column on the way. A columnar store is like a filing cabinet with one drawer per column: to total "Amount" you open only that drawer, ignoring the other nineteen completely. At a thousand rows the difference is a few flips; at a billion rows it's the difference between a three-second dashboard and one that times out.

## What's actually happening

**Row storage** (PostgreSQL, MySQL, most OLTP databases) stores one *row* at a time: `[id, product, region, amount, ts, …]` packed together on a disk page. A query reading 10 million rows to SUM one column still loads all the other columns into memory because the storage engine has no choice — they share the same page. This is perfect for OLTP: you frequently need all the columns of one row (fetch a user, update an order), and pages cover full records efficiently.

**Columnar storage** (ClickHouse, DuckDB, Parquet/BigQuery) stores one *column* at a time: all 10 million `amount` values are packed together, all `product` values together, and so on. An analytics query `SELECT product, SUM(amount) GROUP BY product` touches only those two column files. The other columns are not read at all. This also makes each column file trivially compressible (similar values side-by-side), so the on-disk footprint is much smaller.

**ClickHouse MergeTree** is the canonical OLAP engine: data is ingested in *parts*, which background merges coalesce. The `ORDER BY (product, region, ts)` primary key acts as a sparse index — queries filtered on those dimensions skip entire granules (8,192-row chunks by default). For aggregation queries, ClickHouse further uses vectorised execution (SIMD operations over the column arrays) instead of row-at-a-time interpretation.

The fundamental rule: if your access pattern is **"give me one record"**, use a row store. If it is **"aggregate millions of records"**, use a columnar store. Many production systems run both — a Postgres OLTP database and a ClickHouse replica fed by CDC — so each query type hits its optimal engine.

## Walkthrough

This PoC runs the *same* aggregation — `SUM(amount) GROUP BY product` — against two stores and shows the elapsed time side by side.

**Server** (`server.ts`) exposes five routes, all mounted under `/api/pocs/nosql-stores.L06`:

- `POST /seed?count=N` — generates N random `SaleRow` objects (product, region, amount, ts) and writes them to **both** stores simultaneously: pushed into a module-level JS array (the row store) and inserted into ClickHouse via `@clickhouse/client`. If ClickHouse isn't available, the route returns `503` with a Docker hint.
- `GET /row-agg` — iterates the JS array with a `for` loop, deliberately touching every field (including `id` and `ts` — the unused columns), accumulates `totals[product] += amount`, and returns elapsed milliseconds. This faithfully simulates a row store's "read everything" cost at the JavaScript layer.
- `GET /col-agg` — fires `SELECT product, SUM(amount) FROM sales GROUP BY product` at ClickHouse. ClickHouse reads only the two column files that matter. The route also queries `count()` so the client can display how many rows were scanned.
- `GET /status` — tells the client whether ClickHouse bootstrapped successfully, so the UI can show a meaningful banner instead of an opaque error.
- `POST /reset` — clears the JS array and `TRUNCATE`s the ClickHouse table.

The ClickHouse table uses `ENGINE = MergeTree()` with `ORDER BY (product, region, ts)` and `LowCardinality(String)` for the two string columns (fewer than 10,000 distinct values — ClickHouse stores them as a dictionary, cutting both I/O and compression ratio).

If ClickHouse is unreachable at startup, `chReady` stays `false` and every route that needs it returns `503` with an actionable hint — the row-store path still works so the concept is partially explorable offline.

**Client** (`Demo.tsx`) has three steps:

1. **Seed** — choose a row count (100–5,000) and push data into both stores. The status line confirms how many rows each store holds.
2. **Run aggregation** — fires `/row-agg` and `/col-agg` concurrently via `Promise.all`, then displays three numbers: row-store elapsed, ClickHouse elapsed, and the speedup ratio. At 500 rows on a local machine the difference is visible but modest; at 5,000 it's pronounced. In production the same query at 100 M rows would be seconds vs milliseconds.
3. **Side-by-side bar charts** — both stores return identical results (same products, same totals) because they were seeded from the same data. The bars confirm correctness; the timing badges reveal the cost.

The UI degrades gracefully: if ClickHouse is down, a banner explains what to run and the "Run" button is disabled so the user isn't shown a confusing error.

## Tools

- **ClickHouse (`@clickhouse/client`)** — the official Node.js driver; use it to `insert` rows and `query` with `JSONEachRow` format. The driver handles HTTP chunked streaming for large result sets.
- **ClickHouse HTTP interface** — ClickHouse exposes its query API over plain HTTP on port 8123; you can `curl 'http://localhost:8123/?query=SELECT+1'` to verify connectivity without any SDK.
- **ClickHouse `EXPLAIN` / `EXPLAIN PIPELINE`** — run `EXPLAIN SELECT product, sum(amount) FROM sales GROUP BY product` in the ClickHouse client to see which columns are actually read and whether granule skipping fired.
- **`clickhouse-client` CLI** — the interactive terminal client (`docker exec -it clickhouse clickhouse-client`); use it to inspect table state (`SELECT count() FROM sales`), run manual queries, and verify `TRUNCATE` worked.
- **MergeTree `system.parts` table** — `SELECT * FROM system.parts WHERE table = 'sales'` shows how many on-disk parts exist, their compressed sizes, and row counts; useful to see compression ratios vs a row store.
- **`LowCardinality(String)`** — ClickHouse type that dictionary-encodes low-cardinality strings; check `system.columns` to see the codec actually applied.
- **Chrome DevTools → Network** — compare the payload sizes of `/row-agg` vs `/col-agg` responses; also confirm both return identical `result` arrays, which proves the two stores agree.
- **`performance.now()` (server-side)** — how elapsed time is measured here; accurate to sub-millisecond in Node.js. For production profiling, wrap with OpenTelemetry spans instead.
- **Docker Compose `--profile olap`** — the ClickHouse container is gated behind the `olap` profile so it doesn't start for unrelated PoCs; run `docker compose --profile olap up -d` to bring it up.
