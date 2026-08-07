# Outbox pattern & dual-write hazards

> When two stores must stay in sync, writing to both in the same request is a trap — crash between the two writes and you have permanent data loss. The outbox pattern makes that impossible by hiding the second write inside the first store's transaction.

## Intuition

Imagine you're a post-office clerk. A customer asks you to (1) log their letter in your ledger **and** (2) stamp it for delivery. The broken way: log it first, stamp it second — a fire alarm between steps leaves an unstamped letter with no record that it needs stamping. The outbox way: log the letter **and** drop a sticky note in your outbox tray in one motion. Even if you get called away, the tray is always consistent with the ledger. Your colleague's only job is to read the tray and go stamp everything in it.

The "sticky note" is an event row. The colleague is the relay worker.

## What's actually happening

### The dual-write problem

Any time you write to two independent stores sequentially, you have a window where the process can die mid-flight:

```
1. INSERT product into Postgres  ← succeeds
2. PutItem into DynamoDB         ← crashes / times out / throttled
```

After step 1 Postgres is updated. After the crash DynamoDB is not. There is no compensating transaction, no distributed coordinator. The stores are permanently inconsistent. Retrying the second write blindly can cause duplicates; not retrying leaves the gap open.

This is not a theoretical edge case. Mobile clients drop connections. Lambda functions time out. DynamoDB provisioned-throughput exceptions are real. The dual-write pattern fails continuously at scale.

### The outbox pattern

The fix is to convert the cross-store problem into a single-store problem. Both the business record and the intent-to-replicate are written in one atomic database transaction:

```sql
BEGIN;
  INSERT INTO products (id, name, price) VALUES (...);
  INSERT INTO outbox_events (payload) VALUES ('{"id":...}');
COMMIT;
```

Either both rows land or neither does. The second store (DynamoDB here) is never touched in the request path. A separate relay process reads `outbox_events WHERE relayed_at IS NULL`, writes each to DynamoDB, and marks the row done. If the relay crashes mid-flight it simply re-reads and retries the un-marked rows — DynamoDB's `PutItem` is idempotent on the same item, so duplicate delivery is harmless.

The stores are **eventually consistent** — DynamoDB lags behind Postgres by however fast the relay runs. That's the explicit tradeoff: you get durability (no lost writes) at the cost of a short lag and an extra table.

### DynamoDB hot partitions

DynamoDB splits items across physical partitions by hashing the partition key. Every partition can serve roughly 1 000 write-capacity units per second. If all traffic shares the same `pk` — say `PRODUCT#HOT` — every write lands on the same partition, and you hit that ceiling immediately no matter how much capacity you provision globally.

The fix is write-sharding: append a shard suffix computed from a low-cardinality counter or modulo:

```
pk = "PRODUCT#SHARD" + (seq % 4)   // spreads over 4 physical shards
```

Reads become a scatter-gather (query each shard and merge), but write throughput scales with the number of shards. This is why high-traffic DynamoDB tables are designed with synthetic keys, not natural ones.

## Walkthrough

The PoC has three interactive modes.

**Outbox pattern.** Enter a product name and price, hit *Write (outbox)*. The server opens a Postgres transaction, inserts the product row and an `outbox_events` row, then commits — one atomic operation. The right panel shows the Postgres products table and the outbox queue; DynamoDB is still empty. Hit *Relay → DynamoDB*: the relay reads every pending event, calls `PutItem` for each, then stamps `relayed_at`. DynamoDB fills in. Hit *Write* several times without relaying to see the outbox queue grow — all those events are safe even if DynamoDB were completely down.

**Broken dual-write.** The same product write but split into two sequential calls. Toggle *Force DynamoDB failure* and hit the button — the server inserts into Postgres successfully then immediately returns without writing DynamoDB (simulating a crash). The right panel shows Postgres count > DynamoDB count with a red "stores diverged" warning. There is no recovery without manual intervention. Toggle the fault off and write again to see both succeed — but you cannot tell from the outside which case you're in.

**Hot partition.** Write a batch to DynamoDB. With sharding off, every item gets `pk=PRODUCT#HOT` — all land on one partition. Toggle *Use write-sharding* on and the keys become `PRODUCT#SHARD0` through `PRODUCT#SHARD3`, spreading the load. The activity log shows the actual keys written in both cases.

**Reset** wipes both Postgres tables and recreates the DynamoDB table to start fresh.

## Tools

- **Fastify** — the HTTP server; each mode maps to a dedicated route (`/outbox-write`, `/dual-write-broken`, `/hot-partition-demo`).
- **pg (`Pool`)** — the Postgres driver; `pool.connect()` gives a `PoolClient` you hold across `BEGIN … COMMIT` for transaction isolation.
- **`@aws-sdk/client-dynamodb` + `@aws-sdk/util-dynamodb`** — the AWS DynamoDB v3 SDK; `marshall`/`unmarshall` convert plain JS objects to/from DynamoDB's typed attribute-map format.
- **`DynamoDB Local`** — the official AWS Docker image that runs DynamoDB on `localhost:8000`; use it for integration tests without touching real AWS or incurring cost; started with `docker compose --profile dynamo up -d`.
- **Zod** — validates request bodies at the route boundary so handlers work with typed, trusted data.
- **psql** — inspect the outbox queue live: `psql -U postgres -c "SELECT id, payload->>'id', relayed_at FROM outbox_events ORDER BY id DESC LIMIT 10"`.
- **AWS CLI** — list the DynamoDB table directly: `aws dynamodb scan --table-name products-search --endpoint-url http://localhost:8000 --region us-east-1`.
- **curl** — trigger the relay from the terminal to test it independently of the UI: `curl -X POST localhost:3000/api/pocs/nosql-stores.L08/relay`.
- **Chrome DevTools → Network** — inspect request/response bodies for each mode; compare the `diverged` flag in the broken path vs the `outboxQueued` flag in the safe path.
- **Fastify logger (pino)** — the server emits structured JSON logs; watch them to confirm exactly when each Postgres transaction commits and when the relay marks events done.
