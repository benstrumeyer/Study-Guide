# CDC pipeline from the Postgres WAL

> Every write to Postgres is first recorded in the Write-Ahead Log — **Change Data Capture** taps that log so a downstream system (search index, cache, replica, data warehouse) can mirror every mutation in real time, with zero coupling to the application that made it.

## Intuition

Imagine a restaurant kitchen with an order ticket rail. When a waiter takes an order the *ticket* goes on the rail first — it's the permanent record — then the cooks work from it. Even if a cook drops a dish, the ticket is still there; the order can be replayed. The kitchen never shouts directly to the cashier "a burger just sold!" Instead, a runner monitors the rail and relays each completed ticket to whoever needs it (cashier, inventory, analytics).

That rail is the WAL. The runner is your CDC consumer. The cashier, inventory system, and analytics are your sinks (search index, cache, data warehouse). The kitchen (your app) never changes; all coordination flows through the immutable ticket log.

## What's actually happening

**The WAL (Write-Ahead Log)** is how Postgres guarantees crash safety. Before any change lands on a heap page, Postgres writes a record to the WAL. On restart it replays the WAL to reconstruct any uncommitted work. This log exists for *every* Postgres installation regardless of any CDC configuration.

**Logical replication** exposes a decoded, table-level view of that log. You opt in with two objects:

- **Publication** (`CREATE PUBLICATION`) — declares *which* tables (and optionally columns) to expose. Think of it as a subscription list.
- **Replication slot** (`pg_create_logical_replication_slot`) — a cursor into the WAL that Postgres holds open for a named consumer. Postgres *does not discard* WAL segments until every slot that covers them has confirmed it has read past them. This durability guarantee is what makes slots safe: the consumer can be offline for a bit without losing events.

The slot takes a **decoder plugin** argument. `pgoutput` is the binary protocol used by streaming replication; `test_decoding` emits human-readable strings like:
```
table public.products: INSERT: id[integer]:4 name[text]:'Gadget' price[numeric]:7.50
```
Both carry the same semantic content. This PoC uses `test_decoding` so you can read the output directly without implementing the binary protocol.

**Consuming events** is a single SQL call: `pg_logical_slot_get_changes(slot_name, ...)`. It returns rows — each row is one WAL record (BEGIN, DML statement, COMMIT). Calling it *advances the slot's LSN*, so the same events are not returned twice. In production, Debezium, pgoutput streaming, or `pg_recvlogical` do the same thing at higher throughput.

**The downstream sink** applies events as upserts (INSERT/UPDATE) or deletes. If the sink is Elasticsearch, this keeps the search index exactly current. If it's another Postgres database, it's logical replication in its standard form. The key property: the application only writes once (to Postgres); the CDC fan-out is entirely infrastructure.

## Walkthrough

The PoC has five routes, all under `/api/pocs/relational-databases.L10`:

**`POST /setup`** — idempotent bootstrap. Creates the `products` table if absent, creates the `poc_pub` publication, and creates both a `pgoutput` slot (`poc_cdc_slot`) and a `test_decoding` slot (`poc_cdc_text_slot`). Seeds three rows if the table is empty. Safe to call repeatedly; `IF NOT EXISTS` guards prevent duplicates.

**`POST /mutate`** — applies one INSERT, UPDATE, or DELETE to `products`. The body carries `{ op, id?, name?, price? }`. The handler validates the combination (UPDATE requires all three fields, DELETE only needs `id`) and returns the affected row. Crucially, this is just a normal DML statement — no CDC-specific code. The WAL capture is transparent.

**`GET /changes`** — calls `pg_logical_slot_get_changes` on the text slot, parses each line with a regex, and returns structured `{ lsn, xid, type, table, fields }` objects. BEGIN/COMMIT lines are filtered out in the UI (they're architectural noise for this demo). The server advances the slot's LSN each call, so events are consumed exactly once per drain cycle.

**`GET /products`** — a plain `SELECT * FROM products ORDER BY id`. This is the "source of truth" view — the table the search index is supposed to mirror. After you mutate a row and drain events, you can compare this list with what the CDC stream told the sink.

**`POST /reset`** — drops both replication slots and truncates the table so the demo is repeatable without leftover slot state.

**The Demo UI flow:**
1. Setup initialises the slot and seeds three products. The source table appears on the left.
2. Pick an operation (insert / update / delete), fill in the fields, click **Apply mutation**. The server mutates and immediately drains the slot — events appear in the right panel.
3. Click **drain slot** any time to pull accumulated events; events accumulate in reverse-chronological order so the newest is always at the top.
4. Reset wipes everything and starts clean.

Each event line shows its LSN (log-sequence number, Postgres's monotonic position pointer), the operation type (color-coded: green = INSERT, amber = UPDATE, red = DELETE), the table name, and the field values as decoded by `test_decoding`.

If Postgres is unreachable every route returns `503` with a human-readable hint, exactly like the other be-db PoCs. No route ever throws an unhandled error.

## Tools

- **PostgreSQL logical replication** — the built-in WAL decoding feature; requires `wal_level = logical` (one line in `postgresql.conf` or the Docker compose env). Everything else in this PoC is standard SQL.
- **`pg_create_logical_replication_slot`** — creates the durable consumer cursor; combined with a publication, this is the CDC foundation. Use `pg_replication_slots` to inspect active slots.
- **`pg_logical_slot_get_changes`** — the polling API: call it to drain pending events and advance the slot LSN. In production, `pg_recvlogical` (CLI) or streaming replication protocol does this continuously.
- **`test_decoding` plugin** — built-in decoder that emits human-readable change records; ideal for debugging and learning. Switch to `pgoutput` for production or to connect Debezium.
- **`pgoutput` plugin** — the standard binary protocol decoder; used by Debezium, logical replication standby servers, and most production CDC tooling.
- **Debezium** — the production CDC connector (Kafka-based) that wraps `pgoutput`, handles slot management, schema registry, offset storage, and fan-out to many consumers. The PoC's slot + drain loop is a minimal version of what Debezium does.
- **`pg_replication_slots` view** — inspect all slots: `SELECT slot_name, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots`. Critical for ops: an *inactive* slot that is never drained will cause WAL to accumulate and disk to fill.
- **`pg` (node-postgres)** — the driver used here; note each route opens and closes a `Client` (not a pool) because replication slot calls don't benefit from pooling and the single-connection lifecycle is clearer for teaching.
- **`psql`** — run `SELECT * FROM pg_logical_slot_peek_changes('poc_cdc_text_slot', NULL, 10)` by hand to inspect pending events without advancing the slot (peek, not get). Also use `pg_recvlogical --slot poc_cdc_slot --start -f -` for a live stream in the terminal.
- **Docker (`npm run up:sql`)** — the compose file sets `POSTGRES_INITDB_ARGS=--wal-level=logical` (or equivalent). Without `wal_level=logical`, slot creation succeeds but events are never emitted.
