# The Transactional Outbox and CDC
> Never write to two systems and hope — write once, to your database, and let something reliable copy the fact out afterward.

**Tier:** 5/10 - Atomic Handoff | **Lesson handle:** `outbox-and-cdc`

## Intuition

You just charged a customer's card. Now you need to tell the rest of the system: publish an `OrderPlaced` event to Kafka so the warehouse service reserves stock, the email service sends a receipt, and the analytics pipeline counts a sale.

So you write the obvious code:

```
BEGIN TRANSACTION
  INSERT INTO orders (...) VALUES (...)
COMMIT

kafka.publish("OrderPlaced", order)
```

This looks fine until you ask: what happens if the process dies between the `COMMIT` and the `publish`? The order exists. No event ever goes out. The warehouse never hears about it. Or flip it: what if you publish first and the database write fails afterward — now the warehouse is reserving stock for an order that doesn't exist.

This is the **dual-write problem**: you have two systems (a database and a message broker) that each have their own idea of "committed," and there is no way to make one atomic operation span both of them. You cannot roll back a Kafka publish. You cannot two-phase-commit a Postgres transaction against Kafka. Whatever order you do the two writes in, there's a crash window where they disagree.

Rung 4 solved "what if the same event arrives twice" — idempotent consumers. This rung solves a problem one step earlier: **how do you guarantee the event gets published at all**, exactly once for every commit, with no crash window that loses it or fabricates it. The answer both patterns in this lesson converge on: stop trying to write to two places. Write to *one* place — your database — and have something else, running after the fact, reliably turn that write into an event.

## What's actually happening

### Why "just be careful" doesn't fix it

Some engineers respond to the dual-write problem by trying to order the two writes so that failure is "less bad." Publish-then-commit means a crash after publish leaves a phantom event with no order behind it — worse, because now downstream systems act on something that never happened. Commit-then-publish means a crash after commit leaves a real order with no event — quieter, but just as broken, and now you have data silently drifting out of sync with no error anywhere.

Wrapping both in a try/catch and retrying the publish doesn't fix it either, because the retry itself can fail, or the process can die mid-retry, and you're back to the same crash window, just narrower. There is no application-level trick that closes this gap, because the two writes are fundamentally to two different systems with two different commit protocols. The fix has to change what you're committing, not how carefully you sequence the commits.

### The transactional outbox

The core move: don't publish to Kafka in the same breath as the business write. Instead, write the *fact that you need to publish* into a table in the same database, in the same local transaction, as the business write.

```
BEGIN TRANSACTION
  INSERT INTO orders (...) VALUES (...)
  INSERT INTO outbox (id, aggregate_id, event_type, payload, created_at)
    VALUES (uuid(), order.id, 'OrderPlaced', json(order), now())
COMMIT
```

Both inserts are ordinary rows in the same database. A single ACID transaction either commits both or neither — there is no crash window where one exists without the other, because relational transactions are the one thing your database already guarantees atomically. You haven't touched Kafka at all yet. You've turned a cross-system atomicity problem into a single-system one, which your database already solves for free.

Now a separate process — the **relay** — reads rows out of the outbox table and publishes them to Kafka, one at a time, marking or deleting each row once the publish succeeds. If the relay crashes mid-publish, it just resumes later: unpublished rows are still sitting in the table. This gives you **at-least-once delivery** to Kafka — the same honest contract from rung 3 — with the crash-safety coming from the database transaction, not from careful ordering of network calls. A message might get published twice if the relay crashes right after the publish succeeds but before it marks the row done — which is exactly why rung 4's idempotent consumer still matters downstream. The outbox does not remove the need for idempotency; it removes the possibility of *losing* the event.

### Two ways to build the relay: polling vs CDC

**Polling relay.** The simplest relay is a background job that does `SELECT * FROM outbox WHERE published = false ORDER BY created_at`, publishes each row, then marks it published (or deletes it). It's easy to build and reason about, but it has real costs: polling introduces latency (events wait for the next poll interval), it puts continuous read load on the production database table, and if you delete rows on publish you're doing a write for every publish — churning the table.

**Change Data Capture (CDC).** Instead of a job that polls, CDC tools (Debezium is the standard example) read the database's own internal write-ahead log — the same log Postgres or MySQL use for replication and crash recovery — and turn each committed row change into an event automatically. Since the outbox INSERT is already a row change that gets written to the WAL as part of the transaction commit, a CDC connector watching that table picks it up the moment the transaction commits, with no polling delay and no extra read load on the table. This is qualitatively the same idea as the outbox but the "relay" is generic infrastructure reading the database's own commit log instead of application code polling a table.

This matters beyond the outbox table specifically: CDC can be pointed at *any* table, not just an outbox, and stream every row change (insert, update, delete) as an event. That's **raw CDC** — turning your whole database into an event stream by tailing its transaction log. It sounds like it obsoletes the outbox pattern, but it trades one problem for another.

### Outbox vs raw CDC — the contract question

Raw CDC on your `orders` table gives consumers a row-shaped event: "this row changed from this to that." That event is your internal schema, leaking directly to every consumer. Add a column, rename a column, change a type for an unrelated reason — every downstream consumer parsing that CDC stream can break, because they were never given a contract, just a mirror of your table.

The outbox table is *itself* the contract. The row you write there — `event_type`, `payload` — is an event you deliberately designed to be public, versioned, and stable, decoupled from whatever your `orders` table's internal schema happens to look like this week. You can refactor `orders` freely as long as the code that writes to the outbox keeps producing the same event shape.

So the honest framing isn't "outbox vs CDC" — they're not competitors. CDC is a *mechanism* for reliably getting committed rows out of a database. The outbox is a *design decision* about what those rows should mean. The strongest setup combines them: an outbox table as the intentional contract, with CDC (rather than polling) as the low-latency, low-overhead relay that tails it. Raw CDC on business tables is the pattern to reach for only when you deliberately want a replica or a mirror of internal state (rung 9's event-carried state transfer), not when you're trying to publish a stable public event.

## The workflow (copy this)

```mermaid
sequenceDiagram
    participant App as Application
    participant DB as Database
    participant Relay as Relay (poll or CDC)
    participant Kafka as Kafka

    App->>DB: BEGIN TRANSACTION
    App->>DB: INSERT orders row
    App->>DB: INSERT outbox row (event payload)
    App->>DB: COMMIT
    Note over DB: Both rows committed atomically.<br/>No crash window between them.
    Relay->>DB: Poll table OR tail WAL (CDC)
    DB-->>Relay: New outbox row
    Relay->>Kafka: Publish event
    Kafka-->>Relay: Ack
    Relay->>DB: Mark row published (poll) /<br/>advance log offset (CDC)
```
**The business write and the outbox write share one transaction; the relay's publish happens later and separately, so it can safely retry.**

Steps to apply this to a real system:

1. **Identify the dual write.** Find every place your code writes to your database and then separately calls out to a broker, a webhook, or another service in the same request. That's a candidate for this pattern.
2. **Add an outbox table** in the same database, same schema as your business tables. Minimum columns: an id, an aggregate/entity id (for partition-key choice downstream — see rung 6), event type, a serialized payload, and a created timestamp.
3. **Write to the outbox inside the existing transaction.** No new transaction, no new connection — same `BEGIN`/`COMMIT` as the business write.
4. **Design the payload as a public contract**, not a dump of the row you just wrote. Decide now what fields consumers get and keep that stable (this sets up rung 10's schema evolution).
5. **Build or adopt a relay.** Start with a polling job if you need something running today; migrate to CDC (Debezium or your cloud provider's managed equivalent) once latency or database load from polling becomes a real cost.
6. **Confirm the relay's publish is at-least-once**, not best-effort — it must not mark a row done until the broker has acked the publish.
7. **Verify every consumer of these events is idempotent** (rung 4) since the outbox guarantees delivery, not exactly-once delivery.

## Produce the artifact

Take one real dual-write in a system you know (or a plausible one: "place order" writing to a database and publishing to a queue). Produce:

1. A short **before/after** description: the current code's two separate writes, and what outbox table + relay replaces them.
2. The **outbox table schema** you'd actually create (columns, types, at minimum: id, aggregate_id, event_type, payload, created_at, published flag or equivalent).
3. One paragraph stating **which relay you'd start with** (polling vs CDC) for this system today, and the one condition that would make you switch.
4. One paragraph on the **payload contract**: what fields you'd expose in the event vs what stays internal to the row, and why.

This is a design decision, not a full implementation — the goal is to show you can locate the dual-write and design the fix, not to stand up Debezium.

## Pitfalls

- **Treating the outbox as solved once the row is written.** The outbox guarantees the event *will* be published, not that it's published *now*. If your relay is down, events queue up in the table — that's fine, but only if you're monitoring for it.
- **Skipping idempotent consumers because "the outbox makes it exactly-once."** It doesn't. The relay can publish a row twice (crash between publish-ack and mark-done). At-least-once delivery downstream is still the contract; rung 4 still applies.
- **Making the outbox payload a straight dump of the business table row.** That silently recreates the raw-CDC contract problem — a schema change to your internal table becomes a breaking change for every consumer.
- **Polling too aggressively or too rarely.** Too aggressive adds real load to a production table; too rare adds latency that shows up as "why didn't the warehouse hear about this order for 30 seconds."
- **Forgetting to clean up published rows.** Whether you delete or mark-and-archive, an outbox table that grows forever becomes its own operational problem — index bloat, slower polls, slower CDC log replay.
- **Assuming CDC removes the need to design events.** CDC is a delivery mechanism. It has no opinion on what a "good event" looks like — that's still your job, which is why the outbox table (a deliberately-shaped row) is usually what you point CDC at, not your live business tables.

> **Common misconception:** "CDC replaces the outbox pattern — just tail the database log and skip the extra table." CDC replaces the *relay* (polling vs log-tailing is an implementation choice). It does not replace the *decision* to write a deliberately-shaped, versioned event row instead of exposing your internal table schema directly to every consumer.

## Terms used

- **Dual-write problem** — the impossibility of atomically committing to two independent systems (e.g., a database and a message broker) with a single operation; whichever order you write in, a crash between the two leaves them disagreeing.
- **Transactional outbox** — a table in the same database as your business data, written to in the same local transaction, holding events waiting to be relayed to a broker.
- **Relay** — the process that reads rows from the outbox and publishes them to the broker, marking or removing them once published.
- **Polling relay** — a relay implemented as a scheduled job querying the outbox table directly.
- **CDC (Change Data Capture)** — reading a database's write-ahead log (WAL) to capture every committed row change as a stream of events, without querying the table.
- **Debezium** — a widely used open-source CDC connector framework that tails database WALs (Postgres, MySQL, etc.) and streams changes into Kafka.
- **Write-ahead log (WAL)** — the internal, ordered log a database writes to before applying changes, used for crash recovery and replication; CDC tools read this rather than the tables themselves.
- **Raw/table-level CDC** — streaming changes directly off a business table (not a dedicated outbox), which exposes the table's internal schema as the event contract.

## Going deeper

- Kleppmann, *Designing Data-Intensive Applications*, ch. 11 ("Stream Processing") covers CDC as a mechanism for turning a database into a stream of change events, and discusses the outbox-style pattern of making the log the source of truth.
- Richardson, *Microservices Patterns*, covers the transactional outbox explicitly as a named pattern for reliably publishing events from a service that owns its own database, alongside the "event sourcing" alternative (rung 9).
- Debezium's own documentation is a good qualitative read on how log-based CDC actually works against Postgres/MySQL WALs, without needing to run it yourself.

## Check yourself

1. Why can't you just wrap the database write and the Kafka publish in a try/catch with a retry and call the dual-write problem solved?
<details><summary>Answer</summary>Because the crash window doesn't disappear, it just narrows — the process can still die between the two writes (or mid-retry), and there's no atomic operation spanning both systems. You need the two writes to become one atomic write to one system, which is what the outbox does by moving the "event to publish" into the same database transaction as the business write.</details>

2. Does the outbox pattern give you exactly-once delivery to Kafka?
<details><summary>Answer</summary>No — it gives you at-least-once delivery, same as rung 3's honest contract. The relay can crash after the broker acks a publish but before it marks the outbox row done, causing a duplicate publish on resume. Idempotent consumers (rung 4) are still required downstream.</details>

3. What's the actual difference between a polling relay and a CDC-based relay?
<details><summary>Answer</summary>Both read committed outbox rows and publish them — the difference is mechanism. Polling repeatedly queries the table on a schedule, adding read load and latency. CDC tails the database's write-ahead log and reacts the moment a transaction commits, with lower latency and no extra table load, at the cost of needing CDC infrastructure (e.g., Debezium).</details>

4. Why isn't "just point CDC at my orders table directly" a good substitute for an outbox?
<details><summary>Answer</summary>Because it exposes your internal table schema as the event contract to every consumer. Any refactor of that table — a rename, a type change, a new column for unrelated reasons — becomes a breaking change downstream. The outbox table is a deliberately designed, stable event payload, decoupled from the internal schema.</details>

5. Where does the atomicity guarantee in the transactional outbox actually come from?
<details><summary>Answer</summary>From the database's own ACID transaction guarantee — the business-table insert and the outbox-table insert are two ordinary rows committed in one local transaction. The pattern doesn't invent new atomicity; it relocates the problem to a place (a single database) where atomicity is already guaranteed for free.</details>

## TL;DR

Writing to your database and publishing to a broker are two separate commits with no way to make them atomic together — the dual-write problem. The transactional outbox fixes this by writing the event as a row in your own database, in the same local transaction as the business write, so the database's own ACID guarantee covers both. A relay — either a polling job or a CDC tool like Debezium tailing the database's write-ahead log — then delivers that row to the broker at-least-once, later and separately, where it can safely retry without losing or fabricating events. CDC is the delivery mechanism; the outbox table is the deliberate, stable contract you point it at, which is why pairing CDC with a dedicated outbox (rather than raw table-level CDC) keeps your internal schema from leaking to every consumer. Idempotent consumers (rung 4) are still required — the outbox solves "never losing the event," not "never seeing it twice."
