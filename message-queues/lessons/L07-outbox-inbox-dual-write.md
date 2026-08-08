# L07 — The Outbox / Inbox Pattern and Dual-Write

> **The bug that bites every event-driven service eventually**: writing to your database and publishing to a broker are two separate operations with no shared transaction — and the gap between them is where correctness goes to die.

**Tier:** Advanced  ·  **Lesson handle:** An outbox design for one write path: table columns, the single local transaction, the relay (poller or CDC), and why the consumer still needs an inbox/dedup step.

---

## Intuition

Imagine you run a small accounting office. At the end of each day you do two things: you record every new invoice in your ledger, and you drop a letter in the mail to each client telling them what they owe.

One evening you record an invoice — pen to paper, ink drying — and then you stand up to walk to the mailbox. On the way across the room you faint. An hour later you wake up on the floor, groggy. The entry is in the ledger. The letter is still in your hand, unsent.

Tomorrow morning a colleague looks at the ledger and sees the invoice. The client never got a letter. Your books say the debt exists; the client has no idea. The two records of the world have diverged, and there is no clean way to reconcile them short of calling the client and explaining what happened.

Now imagine the opposite: you mail the letter first, then sit down to write the ledger entry — and faint before your pen touches paper. The client gets a bill for something your own records don't show. The world is inconsistent in the other direction.

This is the **dual-write problem** in its most human form. Your database is the ledger. Your message broker is the postal service. The two operations look simple in isolation, but between them lives a window of time — however small — where a crash, a network blip, or a process restart leaves the two systems telling different stories about what happened.

The transactional outbox is the solution a careful accountant would reach: before you walk to the mailbox, you leave a note in the ledger itself — a sealed envelope stapled to the relevant page — that says "this invoice needs a letter mailed." A separate clerk whose only job is mailing letters comes by periodically, picks up any sealed envelopes they find, sends them, and marks each one "sent." Now your personal fainting spell is irrelevant. If you collapse, the clerk will still find the envelope. The ledger and the mail stay in sync, not because two separate acts are kept coordinated, but because the intention to send is recorded atomically with the underlying fact.

Hold that image. Everything in this lesson is a precise technical elaboration of it.

---

## What's actually happening

### The dual-write problem in detail

Your order service receives a request to place an order. It needs to do two things:

1. Insert a row into the `orders` table.
2. Publish an `OrderPlaced` event to the message broker so that the inventory service, the email service, and the analytics pipeline can react.

The naive implementation does them sequentially:

```
BEGIN TRANSACTION
  INSERT INTO orders ...
COMMIT

broker.publish("order-placed", event)  // ← outside the transaction
```

This code has a correctness window the size of a truck. Consider what can go wrong:

- The `COMMIT` succeeds. The process crashes before `broker.publish` is called. The order exists in the database. No event was ever published. Downstream services never know.
- The `broker.publish` call is made. The process crashes before it receives an acknowledgment. The broker may or may not have accepted the message. The service has no way to know. If it restarts and republishes to be safe, it duplicates. If it does not, it loses the event.
- The broker is temporarily unavailable. The `COMMIT` is already done. The caller got a success response. Now you are stuck in a retry loop publishing an event for a committed transaction with no clean rollback path.

Some engineers try to invert the order: publish first, then commit. This just flips the failure modes. Now you can publish an event for an order that never commits, which is arguably worse — consumers act on data that does not exist.

Others try to make the publish part of the transaction: open the database transaction, do the insert, publish to the broker inside the transaction, and then commit. This sounds appealing but does not work.

### Why you cannot span a local commit and a remote publish in one atomic transaction

A database transaction is atomic because the database controls the commit log. It can roll back anything it has written. A message broker is a completely separate system with its own durability guarantees. For two systems to participate in a single atomic transaction, you need a distributed coordination protocol — most commonly a two-phase commit (2PC) — where both systems agree on a coordinator and follow a prepare/commit dance.

Two-phase commit exists and is implemented in some enterprise middleware. In practice it is almost never used in modern systems, for good reason. It is slow: the coordinator must hold locks across both systems for the duration of the protocol. It is fragile: if the coordinator itself crashes between the prepare phase and the commit phase, both participants can end up blocked waiting for a decision that may never come. It creates tight operational coupling between two systems that you chose to separate precisely because you wanted them to be independent. And most message brokers do not implement the XA protocol that 2PC requires.

The honest conclusion is that you cannot atomically commit to a database and publish to a broker as a single operation. The two-generals problem sits behind this wall: there is no messaging protocol between two independent nodes that guarantees both sides observe the same outcome in the presence of arbitrary failures. You must design around it, not through it.

### The transactional outbox

The insight is elegant once you see it: stop trying to coordinate two systems. Reduce the problem to one.

Add a table to your database — call it `outbox`. It lives in the same database as your business data. When your service processes a write, it does everything inside a single local database transaction:

```
BEGIN TRANSACTION
  INSERT INTO orders (id, customer_id, total, status)
    VALUES (...)

  INSERT INTO outbox (id, aggregate_type, aggregate_id, event_type, payload, created_at, sent_at)
    VALUES (gen_random_uuid(), 'Order', :order_id, 'OrderPlaced', :event_json, NOW(), NULL)
COMMIT
```

That `COMMIT` is atomic. Either both rows land — the order and the outbox entry — or neither does. The database guarantees this. There is no window between them. If the process crashes after the commit, the outbox row is there, waiting. If the process crashes before the commit, neither row exists and the caller can retry cleanly.

You have now reduced a distributed coordination problem to a local ACID transaction. The intention to publish is recorded as data inside the same transactional boundary as the business event that triggered it. This is the key move.

The outbox table typically holds these columns:

| Column | Purpose |
|---|---|
| `id` | Unique identifier for this outbox entry (used for dedup by the relay) |
| `aggregate_type` | What kind of thing changed (e.g., `Order`, `User`) |
| `aggregate_id` | The identifier of the specific instance |
| `event_type` | The event name (e.g., `OrderPlaced`) |
| `payload` | The full serialized event, ready to publish |
| `created_at` | When the entry was created |
| `sent_at` | NULL until the relay publishes it; set to the publish time afterward |
| `sequence` | Optional monotonic sequence number to preserve ordering |

### The relay

The outbox table is a staging area. A separate process — the relay — reads from it and does the actual publishing.

The relay runs in a loop:

1. Query for rows where `sent_at IS NULL` (unsent entries), ordered by `created_at` or a sequence column.
2. For each unsent row, publish the payload to the broker.
3. On successful publish, mark the row `sent_at = NOW()`.
4. Optionally, after some retention window, delete or archive sent rows to keep the table from growing indefinitely.

The relay can run as a sidecar process alongside your service, as a dedicated microservice, or as a scheduled job. The important constraint is that it must have access to both the database and the broker — it is the bridge between them.

The relay must be retryable and it must tolerate its own crashes. If it publishes a message and then crashes before it can mark the row sent, it will re-query that row on restart and publish again. This is deliberate and unavoidable. The relay is therefore **at-least-once** by nature. Duplicates can and will occur. This is not a flaw in the design — it is a known, managed property. The consumer must handle duplicates, which brings us to the inbox.

### Relay flavors: polling vs. Change Data Capture

There are two main ways to implement the relay, and they involve a genuine tradeoff.

**Polling publisher**: The relay queries the outbox table on a fixed interval — say, every hundred milliseconds or every second. It selects unsent rows, publishes them, and updates the rows. This is simple to build and reason about. The database and the relay code are fully in your control. The drawback is added load on the database from constant polling, and latency that is bounded below by the poll interval. If you need sub-second event delivery, polling at one-second intervals is a floor you cannot get below without shortening the interval, which increases the polling load proportionally.

```javascript
setInterval(async () => {
  const rows = await db.query(
    `SELECT * FROM outbox WHERE sent_at IS NULL ORDER BY created_at LIMIT 100`
  );
  for (const row of rows) {
    await producer.send({ topic: row.event_type, messages: [{ value: row.payload }] });
    await db.query(`UPDATE outbox SET sent_at = NOW() WHERE id = $1`, [row.id]);
  }
}, 500);
```
*A minimal polling relay — the failure mode to guard against is marking a row sent before the broker actually confirms it.*

**Change Data Capture (CDC)**: Most relational databases maintain a transaction log — a persistent, append-only record of every change applied to every table. CDC tools tail this log and emit events for every row-level change. A CDC relay watches the outbox table's log stream and publishes to the broker whenever a new row appears — typically with much lower latency than polling, often in the tens of milliseconds.

CDC is powerful but introduces its own complexity. The CDC tool must be configured against your specific database version and replication setup. It introduces a dependency on the internal structure of the database's transaction log, which means database version upgrades or changes to the outbox table schema can require coordination with the CDC configuration. If the outbox table's schema changes — adding a column, renaming a field — the CDC pipeline may need to be updated in lockstep. For teams already running a CDC pipeline for other purposes, adding the outbox table is low marginal cost. For teams who would be standing up CDC from scratch solely for the outbox, polling is often the more pragmatic starting point.

Neither approach changes the fundamental guarantee: the relay is at-least-once. Both approaches require the consumer to be idempotent.

### The inbox pattern: the consumer-side mirror

The outbox solves the producer side. It guarantees that once a business event is committed, the intention to publish is durably recorded and the relay will eventually deliver it to the broker. But delivery to the broker is still at-least-once. A consumer that receives the same event twice and processes it twice has a correctness problem if the processing is not idempotent.

Rung 6 covered idempotent consumers in detail — idempotency keys, dedup tables, and conditional writes. The inbox pattern is the named crystallization of that approach on the consumer side.

The consumer maintains an `inbox` (or `processed_messages`) table. Before processing a message, it checks whether the message's ID has already been recorded:

```
BEGIN TRANSACTION
  -- Check if we've seen this message before
  INSERT INTO inbox (message_id, processed_at)
    VALUES (:message_id, NOW())
    ON CONFLICT (message_id) DO NOTHING

  -- If the above inserted a row, we're the first to process this message
  -- Apply business logic...
  UPDATE inventory SET quantity = quantity - :amount WHERE product_id = :product_id

COMMIT
```

The uniqueness constraint on `message_id` means that concurrent or duplicate delivery of the same message will result in only one successful insert into the inbox table, and therefore only one execution of the business logic within that transaction. The duplicate delivery hits the constraint, the transaction rolls back the duplicate processing attempt, and the consumer acks the message without side effects.

The inbox is the outbox's mirror: the outbox records the intention to send before sending; the inbox records the fact of processing before the side effects take hold. Together they form a complete solution.

```mermaid
sequenceDiagram
    participant S as Order Service
    participant DB as Local DB (orders + outbox)
    participant R as Relay
    participant Br as Broker
    participant Cn as Consumer
    participant Ib as Inbox Table

    S->>DB: BEGIN, insert order + outbox row, COMMIT
    R->>DB: poll for unsent outbox rows
    R->>Br: publish event
    R->>DB: mark outbox row sent
    Br->>Cn: deliver event (at-least-once)
    Cn->>Ib: check message_id in inbox
    alt not yet processed
        Cn->>Cn: apply business logic
        Cn->>Ib: insert message_id
    else already processed
        Cn->>Cn: skip, ack anyway
    end
```
*The outbox guarantees at-least-once publishing; the inbox is what turns that into exactly-once processing.*

### What we have actually achieved

Step back and look at what the pattern delivers.

You started with an impossible problem: atomically update a database and publish to a broker, two systems with no shared transaction. The honest answer is that this is genuinely impossible. No amount of retry logic or careful ordering makes it disappear.

What the outbox does is reframe the problem. Instead of trying to atomically span two systems, you:

1. Use one atomic local transaction to record both the business state change and the intention to publish.
2. Accept that the publication itself is a separate, retryable, at-least-once process.
3. Manage the consequences of at-least-once delivery with an idempotent consumer and an inbox table.

The distributed transaction that was impossible has been decomposed into a local transaction (which databases are very good at) plus a reliable relay (which is just a retryable loop) plus an idempotent consumer (which you needed anyway under at-least-once delivery semantics). Each piece is tractable. The combination is correct.

---

## The workflow (copy this)

Use this workflow whenever you identify a write path that must reliably emit an event.

**Step 1: Identify the write that must emit an event.**

Name the service, the operation, and the event. Be specific: "When the Order service commits a new order, it must emit an `OrderPlaced` event." If more than one table is being written, confirm they are all in the same database — the outbox pattern requires a single transactional boundary.

**Step 2: Create the outbox table in the same database.**

Add the table with at minimum: a unique `id`, the `event_type`, the serialized `payload`, `created_at`, and `sent_at` (nullable). Add a `sequence` column if ordering matters within an aggregate. Index on `sent_at IS NULL` and `created_at` for efficient relay queries.

**Step 3: Modify the write path to include the outbox insert in the same transaction.**

Audit every code path that performs the business write. Each must include the outbox insert before the commit. There must be no path where the business data is committed without a corresponding outbox row. Code review and tests should enforce this.

**Step 4: Build or adopt the relay.**

Decide between polling and CDC based on your latency requirements, operational maturity, and database infrastructure. For polling: write a loop that selects unsent rows, publishes each, marks it sent, and sleeps briefly. Ensure the relay is restartable and that it handles publish failures by leaving rows unsent (so they will be retried on the next pass). For CDC: configure your CDC tool against the outbox table and wire its output to the broker.

**Step 5: Ensure the relay handles its own failures safely.**

The relay must never mark a row sent unless the broker has acknowledged the publish. On any failure — broker unavailable, network timeout, process crash — the row must remain unsent so the next relay run picks it up. This is what makes the relay at-least-once, and it is a feature, not a bug.

**Step 6: Add outbox row pruning.**

Sent rows accumulate. Add a background job or extend the relay to delete rows where `sent_at` is older than your chosen retention window (a few days is typical). Without pruning, the outbox table grows indefinitely and relay queries slow down as they scan more rows.

**Step 7: Ensure the consumer has an inbox or equivalent dedup mechanism.**

Confirm that every downstream consumer of these events handles duplicates safely. Either build an inbox table (message ID unique constraint, transactional insert + business logic), or verify that the processing is naturally idempotent. Document which approach is in use. Do not rely on the broker to deliver exactly once — it will not.

**Step 8: Test the failure scenarios explicitly.**

Write tests or runbooks for: crash after business commit (relay should pick up and deliver), crash after publish but before sent_at update (relay republishes, consumer deduplicates), broker unavailable (relay retries on next pass, business data already committed and visible), and duplicate delivery (consumer inbox absorbs it cleanly).

---

## Produce the artifact

The artifact for this lesson is an outbox design document for a single write path. Fill in each section for your specific service.

```markdown
## Outbox Design: [Service Name] — [Write Operation]

### Write path
- Service: <e.g., Order Service>
- Operation: <e.g., Place Order (POST /orders)>
- Event emitted: <e.g., OrderPlaced>
- Database: <e.g., PostgreSQL, orders_db>

### Outbox table: outbox
| Column         | Type        | Notes                                      |
|----------------|-------------|--------------------------------------------|
| id             | UUID PK     | Generated on insert; used as message ID    |
| aggregate_type | VARCHAR     | e.g., 'Order'                              |
| aggregate_id   | UUID        | FK to the business entity                  |
| event_type     | VARCHAR     | e.g., 'OrderPlaced'                        |
| payload        | JSONB       | Full serialized event, ready to publish    |
| created_at     | TIMESTAMPTZ | Set by DB default                          |
| sent_at        | TIMESTAMPTZ | NULL = unsent; non-null = sent by relay    |
| sequence       | BIGSERIAL   | For ordering within an aggregate (optional)|

Indexes:
- (sent_at) WHERE sent_at IS NULL — relay query
- (aggregate_id, sequence) — ordering within aggregate (if used)

### Local transaction
```sql
BEGIN;
  INSERT INTO orders (id, customer_id, total, status)
    VALUES ($1, $2, $3, 'pending');

  INSERT INTO outbox (id, aggregate_type, aggregate_id, event_type, payload, created_at)
    VALUES (gen_random_uuid(), 'Order', $1, 'OrderPlaced',
            $event_json::jsonb, NOW());
COMMIT;
```
Both rows land or neither does. No publish occurs here.

### Relay approach
- [ ] Polling publisher — poll interval: ___ms, runs as: sidecar / standalone job
- [ ] CDC — tool: ___, watches: outbox table, delivers to: ___ topic

Relay behavior on failure:
- If broker publish fails: leave sent_at NULL, retry on next pass
- If relay crashes after publish but before marking sent: row remains unsent, re-published on restart (at-least-once)

Pruning:
- Delete rows where sent_at < NOW() - INTERVAL '___ days'

### Consumer inbox / dedup
Consumer service: ___
Dedup mechanism: inbox table / natural idempotency (describe)

Inbox table (if used):
| Column       | Type        | Notes                      |
|--------------|-------------|----------------------------|
| message_id   | UUID PK     | Sourced from outbox.id     |
| processed_at | TIMESTAMPTZ |                            |

Processing transaction:
```sql
BEGIN;
  INSERT INTO inbox (message_id, processed_at)
    VALUES ($message_id, NOW())
    ON CONFLICT (message_id) DO NOTHING;

  -- Only if above inserted (i.e., not a duplicate):
  <business logic here>
COMMIT;
```

### Why this is correct
The business data and the publish intention are committed atomically.
The relay is at-least-once; duplicates reach the consumer.
The consumer inbox absorbs duplicates without re-processing.
Result: exactly-once processing, at-least-once delivery, no distributed transaction required.
```

---

## Pitfalls

**Pitfall 1: Still publishing directly "just this once"**

The tell: a developer adds a new event and, because it feels simpler or because the outbox table doesn't exist yet for this service, publishes directly to the broker after the database commit. The dual-write bug is back. It will not manifest in development — it shows up in production under load or during a deployment.

Fix: the outbox pattern must be the only permitted path for event publication in a service. Make direct broker calls from write paths a code-review violation. If the outbox table does not exist yet, create it before writing the feature, not after.

---

**Pitfall 2: A relay with no retry**

The tell: the relay runs once, publishes what it can, and if the broker is unavailable during that pass, it logs an error and moves on. Those outbox rows are marked sent only on success — except they weren't marked at all because the publish failed. Actually, the pitfall is subtler: the relay marks rows sent before confirming acknowledgment from the broker, or it silently swallows publish errors and marks rows sent anyway.

Fix: the relay must mark a row sent if and only if the broker has confirmed receipt. Any failure — connection refused, timeout, error response — must leave the row unsent. The relay should log the failure, back off briefly, and retry on the next pass. Never mark a row sent speculatively.

---

**Pitfall 3: Outbox rows pile up because pruning was never added**

The tell: six months after launch, relay queries are slow, the outbox table has tens of millions of rows, and the database is burning CPU on a full table scan for `WHERE sent_at IS NULL`. The index on `sent_at IS NULL` was added, but the sent rows — the vast majority — accumulate without bound.

Fix: add a pruning job from day one. Sent rows have served their purpose the moment they are published. A simple background job or an extension of the relay loop that deletes rows older than a few days keeps the table small and the index useful. Make the retention window a configuration parameter so it can be tuned without a code change.

---

**Pitfall 4: Assuming the outbox makes delivery exactly-once**

The tell: a team implements the outbox pattern, feels confident that events will be delivered reliably, and removes their idempotency logic from consumers. "The outbox handles it." The first relay crash-and-restart that re-publishes a message produces a double-processed order, a double-charged card, or a double-sent email.

Fix: the outbox provides exactly-once writing intention. The relay is at-least-once. Duplicate delivery to consumers is not an edge case — it is a routine occurrence during relay restarts and broker retries. Every consumer must be idempotent. The inbox pattern is the systematic way to achieve this. Rung 6 is not optional; it is a prerequisite for rung 7.

---

**Pitfall 5: CDC schema coupling surprises**

The tell: the team uses CDC to tail the outbox table. Six months later, a developer adds a new column to the outbox table — a non-nullable `retry_count` column, or renames `payload` to `event_payload` for clarity. The CDC pipeline, which was consuming the row-change events, now receives a different column structure than it expected, breaks silently or loudly, and stops publishing events.

Fix: treat the outbox table schema as a public contract when using CDC. Any schema change to the outbox table must be coordinated with the CDC pipeline configuration. Make this explicit in your runbook: "Outbox table changes require CDC pipeline review." Additive changes (new nullable columns) are usually safe; renames and drops are breaking. If you are using polling instead of CDC, this coupling does not apply — the relay code is what reads the columns, and you update it in the same deployment.

---

**Pitfall 6: Relay draining order produces stale events downstream**

The tell: the relay processes outbox rows in insertion order for the table overall, but multiple aggregates are being written concurrently. Aggregate A's `OrderPlaced` at timestamp 10:00:01 sits behind a backlog of aggregate B events that are taking time to publish. Consumers downstream receive events in a different order than they occurred, causing temporary inconsistency in views that depend on ordering.

Fix: the relay should publish and mark rows in `created_at` or `sequence` order within an aggregate, not globally. Within a single aggregate's event stream, ordering is critical. Across aggregates, ordering is usually not a required guarantee (and the broker's partitioning by aggregate ID will handle in-order delivery per partition). Design the relay to sort by `(aggregate_id, sequence)` when publishing per-aggregate streams, and do not make cross-aggregate ordering guarantees that the system cannot provide.

---

## Terms used

**Dual-write problem**: The correctness hazard that arises when a service must write to two separate systems — typically a database and a message broker — with no shared transaction. A crash between the two writes leaves the systems in inconsistent states.

**Transactional outbox**: A design pattern that eliminates the dual-write problem by writing the message-to-be-published into an outbox table in the same local database transaction as the business data. The actual publication is performed later by a relay process.

**Outbox table**: A database table that acts as a staging area for messages. Each row represents one message that needs to be published to the broker. Rows are inserted transactionally with business data and marked sent after the relay publishes them.

**Message relay**: The background process responsible for reading unsent rows from the outbox table, publishing them to the broker, and marking them sent. The relay is at-least-once: it may publish a message more than once if it crashes between publishing and marking.

**Polling publisher**: A relay implementation that queries the outbox table on a repeating interval to find unsent rows. Simple and portable, with latency bounded by the poll interval and moderate continuous load on the database.

**Change Data Capture (CDC)**: A technique that reads a database's internal transaction log to detect row-level changes as they occur, typically with lower latency than polling. When used for the outbox relay, CDC watches the outbox table's log entries and publishes each new row to the broker as it appears.

**Inbox pattern**: The consumer-side counterpart to the outbox. A consumer maintains a table of processed message IDs, inserting the incoming message ID in the same transaction as the business logic. A uniqueness constraint on the message ID prevents duplicate processing.

**Atomic local transaction**: A database transaction that either commits all of its writes or rolls back all of them — the standard ACID atomicity guarantee. The transactional outbox exploits this property to make the pairing of a business write and an outbox entry atomic.

**Eventual publication**: The property of the outbox pattern: the message will be published to the broker eventually, after the relay processes the outbox row, even if publication does not happen at the same moment as the database commit.

**At-least-once relay**: The relay's delivery guarantee. Because the relay marks rows sent only after a successful publish, and because the relay can crash between publishing and marking, the same message may be published more than once. Downstream consumers must tolerate this.

**Transactional boundary**: The scope of a single database transaction — the set of operations that either all succeed or all fail together. The outbox pattern deliberately places the business write and the outbox insert within the same transactional boundary.

**Idempotency**: The property of an operation that produces the same result whether it is executed once or multiple times with the same inputs. Required of any consumer that operates under at-least-once delivery.

**Idempotency key**: A unique identifier attached to a message that allows the receiver to detect and discard duplicates. In the outbox pattern, the outbox row's `id` column serves as the idempotency key for downstream consumers.

**Dedup table**: A table (often called the inbox) that records the IDs of messages that have been successfully processed, enabling a consumer to detect and skip duplicates.

---

## Going deeper

**Read:**
- Pat Helland's "Life beyond Distributed Transactions" is a foundational paper on designing around the impossibility of cross-system atomicity. It will deepen your intuition for why the outbox pattern is the right shape.
- The original "Microservices Patterns" book by Chris Richardson has a full chapter on the transactional outbox with worked examples in multiple languages. Richardson coined the term in the context of microservices.
- Research the Debezium project (an open-source CDC platform) to understand what a mature CDC implementation looks like in practice. Reading its documentation will clarify the operational complexity of the CDC relay approach.

**Practice:**
- Take any existing service in your codebase that publishes events after a database write. Identify every code path that writes business data and ask: could a crash between the write and the publish leave the systems inconsistent? Then design the outbox table for that service and sketch the relay.
- Deliberately write a test that simulates the relay crashing after publishing but before marking the row sent. Verify that your consumer's inbox correctly deduplicates the re-delivered message without side effects.
- Instrument your relay with metrics: `outbox_rows_pending`, `outbox_publish_latency_ms`, `outbox_publish_errors_total`, `outbox_table_size_rows`. These metrics will tell you immediately if the relay falls behind, if the broker is unhealthy, or if pruning is not keeping up.

**Bridge to Rung 8 — Dead-Letter Queues, Retries, and Backpressure:**

The relay you built in this lesson retries indefinitely on transient failures. What if the failure is not transient? What if a specific outbox row contains a malformed payload that the broker always rejects? What if the consumer's inbox is consuming fine but downstream processing keeps failing for one specific event type? Rung 8 is about what happens when retry is not enough: bounding the retry count, recognizing poison messages, routing them to a dead-letter queue for human inspection, and managing the backpressure that builds when a consumer cannot keep up with the rate of delivery. The relay's retry loop and the inbox's dedup table are the foundation; the DLQ and backpressure mechanisms are the safety net above them.
