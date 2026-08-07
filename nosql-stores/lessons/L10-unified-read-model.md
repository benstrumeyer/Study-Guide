# Unified read-model pipeline

> A streaming pipeline that takes writes from two source stores, joins them through a worker, and materializes one denormalized read-model into a search index — so query paths never touch the authoritative stores.

## Intuition

Think of a restaurant kitchen. Orders are written on slips and pinned to the wheel (Postgres — the authoritative record). A runner picks each slip off the wheel (the bus), walks to the counter to check the customer's dietary notes (the join), and then types the full order onto the display screen in the dining room (OpenSearch — the read-model). Every table reads off the screen; no one calls back to the kitchen for every question.

The key insight: the **wheel is the truth**, but the **screen is optimized for reading**. They contain the same data, shaped differently. If the screen goes dark, you haven't lost any data — you rebuild it from the wheel.

## What's actually happening

### The problem read-models solve

A relational schema is normalized for write efficiency and data integrity — one fact in one place, foreign keys linking everything. But every query pays the join cost: `orders JOIN customers JOIN products`. At scale, those joins are slow, and you can't easily put `orders` behind a search index that understands full-text queries.

A **read-model** (also called a projection or materialized view) is a separate, denormalized copy shaped for a specific query. Because it's pre-joined, queries are cheap. Because it lives in the right store (here, OpenSearch), you get features the source store doesn't have (relevance ranking, text analysis, aggregations).

### The pipeline pattern

Three components work together:

1. **Source stores** stay authoritative. Postgres is the system of record; it enforces referential integrity, transactions, and constraints. Nothing about "query optimization" leaks into it.

2. **The bus decouples writes from materialization.** When an order is created, the API enqueues a lightweight job (`{ orderId }`). The write path returns to the client immediately — it doesn't wait for the read-model to update. BullMQ (backed by Redis) is the queue; it persists the job across restarts and retries on failure.

3. **A worker consumes the bus, joins, and writes.** The worker pulls an `order-created` job, queries Postgres with a JOIN to resolve the customer name and email, and indexes a single enriched document into OpenSearch. That document contains everything a search UI needs — no further database calls.

### Why not a Postgres materialized view?

A Postgres `MATERIALIZED VIEW` is refreshed in full on demand — it doesn't support real-time updates, and it can't live in a different engine. The bus+worker model is incremental (one doc per order), real-time (worker processes jobs in milliseconds), and cross-store (Postgres → OpenSearch). You pay a little operational complexity for a lot of flexibility.

### Consistency model

This is **eventual consistency**: after an order is written, the read-model lags by the worker's processing time (typically < 1 s). That's acceptable for search UIs but not for "did my payment go through?" — that query should still hit Postgres. The architecture is: **use the right store for the right query**.

## Walkthrough

The PoC wires three real services together behind a Fastify server and a React demo.

**Server (`server.ts`).** On startup it connects to Postgres (creates `customers` and `orders` tables if absent), initializes a BullMQ `Queue` against Redis, and pings OpenSearch (creating the `nosql-l10-orders` index with typed mappings if absent). Each connection is wrapped in a try/catch; a `pgOk`/`busOk`/`searchOk` flag tracks liveness. Every route that needs a service returns `503` with a `docker compose` hint if the flag is false.

`POST /customers` inserts a row into Postgres and returns the new ID. `POST /orders` inserts an order row, then calls `queue.add('order-created', { orderId })` to publish the pipeline event. `GET /read-model` runs an OpenSearch `multi_match` query across `product`, `customerName`, and `customerEmail` — it never touches Postgres.

**Worker.** A BullMQ `Worker` runs in the same process for isolation. On each job it executes `SELECT o.*, c.name, c.email FROM orders o JOIN customers c ON c.id = o.customer_id WHERE o.id = $1`, then calls `osClient.index(...)` with `refresh: 'wait_for'` so the doc is immediately searchable. In production this runs as a separate Docker service.

**Demo (`Demo.tsx`).** Three service badges (Postgres / Redis / OpenSearch) show live status via `GET /status`. The "Place order → run pipeline" button drives the full three-step flow, animating each pipeline stage as it completes. After the worker finishes (1.8 s poll), `GET /read-model` refreshes the table — you see the new denormalized doc with customer data already joined in. The search input runs a live `multi_match` query against OpenSearch.

**Edge cases.** If only Postgres is up, orders save but the read-model stays empty — the UI notes "Bus unavailable." If OpenSearch is down, the read-model panel shows a 503 notice but order creation still works. `POST /reset` wipes all three stores atomically for repeat experiments.

## Tools

- **Fastify** — the HTTP server; use it to declare all routes and handle graceful degradation when services are unavailable.
- **pg (node-postgres)** — the Postgres driver; use `pool.query` for parameterized SQL. When you need joins across tables, this is the right layer — not the ORM.
- **BullMQ** — a Redis-backed job queue; use `Queue.add` to publish and `Worker` to consume. Use it whenever you need reliable, retryable, async task processing — here it decouples the write path from materialization.
- **@opensearch-project/opensearch** — the OpenSearch client; use `client.index` to write docs and `client.search` with `multi_match` for full-text queries. `refresh: 'wait_for'` blocks until the doc is visible — only use in demos; use `false` in production for throughput.
- **Zod** — validates request bodies at the API boundary, giving you typed, safe data in handlers.
- **OpenSearch Dashboards (Dev Tools console)** — run `GET nosql-l10-orders/_search` to inspect the raw indexed documents; use `GET nosql-l10-orders/_mapping` to verify field types.
- **BullMQ Board / Bull-Board** — a UI for inspecting job queues; shows pending, active, completed, and failed jobs so you can verify the worker is processing events.
- **`psql`** — connect with `psql -h localhost -U poc poc` to verify source rows in `orders` and `customers` independently from the read-model.
- **Chrome DevTools → Network panel** — watch the `/read-model` request after placing an order; confirm the response contains denormalized `customerName` and `customerEmail` without a Postgres roundtrip.
- **curl** — `curl -s localhost:3000/api/pocs/nosql-stores.L10/status | jq` to check service health; `curl -s "…/read-model?q=widget" | jq '.hits[].product'` to probe the search index from the terminal.
