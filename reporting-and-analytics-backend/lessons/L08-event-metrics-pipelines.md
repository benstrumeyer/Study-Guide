# Event and metrics pipelines
> Stop mining your OLTP tables for analytics they were never shaped to answer — emit what happened as a fact, once, and let everything downstream be built from that stream.

**Tier:** 8/10 - Event and metrics pipelines | **Lesson handle:** `event-metrics-pipelines`

## Intuition

Every rung so far in this guide has been about protecting your OLTP database from reporting load: replicas move the query elsewhere, denormalization makes the query cheaper, rollups precompute the answer, caching avoids recomputing it. All of that assumes the data you need to report on already lives in your transactional tables.

It often doesn't.

Your `orders` table tells you an order was placed. It does not tell you that a user added three items to cart, removed one, viewed the pricing page twice, abandoned checkout at the shipping-address step, came back forty minutes later, and then bought. None of that is a "row" in any OLTP table, because OLTP tables are built to answer "what is true right now" — the current state of an order, a user, a subscription. They are not built to answer "what happened, in order, over time." A `UPDATE orders SET status = 'shipped'` overwrites the fact that the order was ever `'processing'`. The history is gone the instant the write commits, unless something captured it on the way past.

Event pipelines are the fix: instead of asking your transactional tables what happened, you record what happened directly, as an immutable fact, at the moment it happens, into its own append-only stream. The transactional tables keep doing their job — holding current state for the app to operate on. The event stream does a different job — holding the full history of everything worth knowing for analytics, decoupled from whatever schema the app happens to use today.

This is the lesson where "reporting" stops being "a slow query against the same database" and starts being "a second, parallel pipeline that was designed for reporting from the start."

## What's actually happening

**The core move: write facts, not state.**

An OLTP row is mutable state: "this order's status is X." An event is an immutable fact: "at time T, this order transitioned to status X." State is what you get by replaying every event and keeping only the latest value per key. Events are strictly more informative than state, because state is a lossy projection of events — you can always derive current state from a full event history, but you can never recover history from state alone.

This is why analytics wants events. A dashboard asking "what's our cart-abandonment rate by hour" cannot be answered from an `orders` table that only contains completed orders — the abandoned carts left no row at all, or worse, left a row that got overwritten into oblivion. It can be answered from an event stream containing `cart_item_added`, `checkout_started`, `checkout_step_completed`, `order_placed` events, each with a timestamp and a session id, because the funnel *is* the sequence of events.

**Where events come from.**

Two families, and most real systems have both:

- **Business/domain events** — things your own backend already "knows" happened, because they correspond to state transitions you already have code for: `order.placed`, `subscription.cancelled`, `payment.failed`. The discipline here is to emit an event at the same moment you make the state change, not to reconstruct it later by diffing tables.
- **Behavioral/interaction events** — things that never had a corresponding database write to begin with: page views, clicks, search queries, scroll depth, feature-flag exposures, funnel steps. These are almost always emitted from the client (browser/mobile) or an edge layer, because the transactional backend was never involved in a "user hovered over a button."

Both kinds flow into the same append-only log. The unifying idea is: *emit the fact as a small, self-contained, immutable message the instant it's known*, and let something else worry about aggregating it later. The producer doesn't need to know who will read it or how — that's the whole point of decoupling.

**Append-only, not update-in-place.**

The stream is a log: events are appended, never edited or deleted (short of retention/compliance policies). This has consequences that matter for reporting correctness, and they show up again in the next lesson (incremental aggregation) — a stream lets you replay from any point, reprocess history when you find a bug in your rollup logic, and support multiple independent consumers reading the same events for different purposes (one consumer builds a rollup table, another feeds a fraud-detection model, another just archives raw events to cheap storage) without those consumers stepping on each other.

**Schema, but loose.**

"Decoupled from the OLTP schema" does not mean schemaless chaos. Good event pipelines still define a shape per event type — an `order_placed` event has a stable, versioned set of fields (order_id, user_id, amount, currency, timestamp, occurred_at vs. recorded_at). The decoupling is that this shape is *owned by the event contract*, not by whatever columns happen to exist in the `orders` table this quarter. You can add an `order_placed` field without an ALTER TABLE anywhere near your OLTP database, and you can rename an OLTP column without breaking every historical event, because the event already committed its own copy of the data at the time it happened.

**The pipeline shape.**

At small-to-medium scale, before you have (or need) a real warehouse, the pipeline usually looks like: producers emit events → a durable, ordered log (a queue or log system) buffers and fans them out → one or more consumers read the log and roll events up into the summary tables your dashboards actually query (the rollup tables and materialized views from the earlier rung). The log is the new "table" analytics reads from, conceptually — except nothing reads the log directly for a dashboard; the log feeds rollups, and rollups feed dashboards.

```mermaid
flowchart TD
    A[App backend: order state change] -->|emit order_placed event| Q[Append-only event log]
    B[Web/mobile client] -->|emit click / page_view / funnel_step events| Q
    Q --> C[Rollup consumer: hourly funnel aggregates]
    Q --> D[Rollup consumer: revenue by product rollup]
    Q --> E[Raw archive: cheap cold storage for replay]
    C --> F[(Rollup tables)]
    D --> F
    F --> G[Dashboard reads rollups only]
```
**Producers never know who consumes; the log lets many independent rollups and an archive all read the same facts without touching OLTP.**

**Why this is a *pre-warehouse* pipeline, not a warehouse.**

This whole setup — event log plus a handful of purpose-built rollup consumers — is something you can build with tools you probably already run: a message queue (even a simple one), a background worker, and the same relational database you use for OLTP (just different tables, or a separate reporting database). It's small, single-purpose, and each rollup is hand-built for one dashboard's question. That's exactly its limitation, and exactly why the next lesson exists: this approach starts to strain once you have many ad-hoc questions, need to join events against multiple unrelated sources, or the volume outgrows what hand-rolled consumers can keep up with. At that point you graduate to a real warehouse. Building the event pipeline now is not wasted work — the warehouse will consume the same event stream, just with a fundamentally more general engine on the read side.

> **Common misconception:** "Event pipeline" means Kafka, or means you need a warehouse to make sense of events. Neither is true. The essential idea — append-only facts, decoupled from OLTP schema, consumed by purpose-built rollups — works with a Postgres `events` table and a cron job at small scale. The technology scales up; the *idea* doesn't change. Reach for heavier stream infrastructure when volume or consumer count demands it, not because it sounds more "real."

## The workflow (copy this)

1. **Identify what the OLTP tables cannot answer.** List the reporting questions that require history your current tables overwrite (funnels, "how many users did X before Y"), or things that never had a table row (clicks, views, search queries). If a question can be answered from current OLTP state via a rollup, you don't need an event for it yet — don't build pipeline you don't need.
2. **Define the event contract, not just the payload.** For each event type, nail down: event name (versioned, e.g. `order_placed_v1`), the fields and their types, `occurred_at` (when it really happened) vs `recorded_at` (when the pipeline saw it — these diverge under retries, offline clients, and backfills), and an idempotency key (so re-delivery doesn't double-count). Write this down somewhere durable — a schema registry, a shared doc, or a versioned schema file in the repo. Treat it like an API contract, because consumers depend on it exactly like one.
3. **Emit at the source, synchronously with the fact becoming true.** Business events: emit in the same transaction or immediately after the state-changing write commits (outbox pattern if you need exactly-once-ish guarantees — emit an "event row" in the same DB transaction as the state change, have a separate process publish it to the log). Behavioral events: emit directly from client/edge, accepting that these are best-effort and can be lost or duplicated.
4. **Land events in an append-only log.** A queue/log (Kafka, SQS+something, Postgres `LISTEN/NOTIFY` plus a table, a simple `events` table with an auto-increment id used as an offset) — pick the simplest thing that gives you durability and ordered/offset-based replay. At this stage a well-indexed append-only Postgres table is a completely legitimate choice.
5. **Build one rollup consumer per question, reading from the log, writing to the rollup tables from the earlier rung.** Each consumer is small and dumb: read events since its last watermark, aggregate, write. This is where incremental aggregation (next lesson) becomes the load-bearing technique.
6. **Keep a raw archive.** Even the cheapest possible storage of raw events (a flat file dump, a cold table) pays for itself the day someone asks a question your rollups didn't anticipate, or the day you find a bug in a rollup and need to replay history to fix it.
7. **Instrument the pipeline itself.** Track event lag (time between `occurred_at` and rollup update), consumer failure rate, and duplicate/drop rates. An event pipeline that silently drops 2% of events produces dashboards that are *confidently wrong*, which is worse than a dashboard that's visibly stale.

## Produce the artifact

Design an event pipeline for one concrete funnel: **"signup → first purchase" conversion**, something your OLTP tables cannot currently answer because intermediate steps (viewed pricing, started signup, abandoned signup, completed signup, browsed products, added to cart, purchased) aren't all durably recorded as rows anywhere, or get overwritten.

Produce, as your artifact, a short design doc containing:

1. **The event contract table** — one row per event type, columns: event name+version, emitted by (client/server), key fields, idempotency key, `occurred_at` source.

| Event | Emitted by | Key fields | Idempotency key |
|---|---|---|---|
| `pricing_viewed_v1` | client | session_id, plan_viewed | client-generated event_id |
| `signup_started_v1` | client | session_id, referrer | client-generated event_id |
| `signup_completed_v1` | server | user_id, session_id | user_id (one per user) |
| `cart_item_added_v1` | client | session_id, user_id?, sku | client-generated event_id |
| `order_placed_v1` | server | order_id, user_id, amount | order_id |

2. **The pipeline diagram** (adapt the Mermaid flowchart above to your funnel's producers/consumers).
3. **One rollup definition** derived from these events — e.g. "daily signup→purchase conversion rate by acquisition channel" — stating its grain, the events it consumes, and its refresh cadence.
4. **A one-paragraph answer to: "what happens if the client drops 5% of behavioral events?"** — name which numbers become approximate (funnel counts) versus which stay exact (server-emitted `order_placed`, since that one has a durable OLTP-backed source of truth to reconcile against). This is the honest tradeoff of client-emitted events: acknowledge it in the design instead of discovering it in a postmortem.

## Pitfalls

- **Treating events as a second copy of OLTP rows instead of a distinct fact stream.** If your `order_placed` event just mirrors every column of the `orders` table, you've built a slower, more complicated replica — not an event pipeline. Events should capture things state doesn't: the sequence, the intermediate steps, the things that never got a row.
- **No idempotency key, so retries double-count.** Networks retry. Consumers crash mid-batch and reprocess. Without a stable idempotency key per event, "revenue today" silently inflates every time a retry happens. This is the single most common way homegrown pipelines produce numbers nobody trusts.
- **Confusing `occurred_at` with `recorded_at`.** A mobile client that was offline for six hours delivers a batch of old events all at once. If your rollup buckets by `recorded_at`, that user's activity all lands in the wrong hour. Always carry the client-asserted `occurred_at` through the pipeline, and be explicit about which one each rollup uses.
- **No raw archive, so you can never fix a bad rollup.** If a consumer had a bug for two weeks and you only kept the (wrong) rollup output, there's nothing to replay from. The raw log is your insurance policy — keep it even if it's just cheap flat files.
- **Coupling the event schema to the current OLTP schema.** If `order_placed_v1`'s fields are literally "whatever columns `orders` has right now," a routine OLTP migration silently breaks every downstream consumer. Define the event contract independently and translate into it at emission time.
- **Building a full streaming platform before you have events worth streaming.** This rung's whole point is that a Postgres table with an offset column is a legitimate log at modest volume. Reaching for Kafka/Kinesis/Flink on day one, before you've validated which events actually matter, is solving a scale problem you don't have yet — see the next lesson for the actual signals that justify heavier infrastructure.
- **Losing events on client crash/close with no retry buffer.** Client-emitted events (page views, clicks) are inherently best-effort, but "best-effort" should mean "buffered locally and flushed on next launch," not "gone if the tab closes before the network call fires."

## Terms used

- **Append-only log** — a storage structure where records are only ever added, never modified or deleted in place; consumers read forward from an offset/watermark.
- **Event** — an immutable record that something happened at a point in time, as opposed to a row representing current state.
- **Idempotency key** — a stable identifier on an event that lets a consumer detect and discard duplicate deliveries.
- **Outbox pattern** — writing an event to a table in the same transaction as the state change it describes, then having a separate process reliably publish it, avoiding the "committed the state change but lost the event" failure mode.
- **`occurred_at` vs `recorded_at`** — the timestamp the event claims to represent versus the timestamp the pipeline actually ingested it; they diverge under retries, offline clients, and backfills.
- **Consumer** — a process that reads events off the log (from its own watermark/offset) and does something with them, e.g. builds a rollup.
- **Funnel** — a sequence of events representing steps toward a goal (view → signup → purchase), analyzable only if every step is captured as a discrete fact.
- **Behavioral event** — an interaction (click, view, scroll) with no corresponding OLTP row, typically emitted client-side.
- **Domain event** — a business fact corresponding to a state transition your backend already performs, emitted alongside the transactional write.

## Going deeper

- Read up on the **outbox pattern** specifically — it's the standard answer to "how do I emit an event reliably without a distributed transaction between my database and my queue," and it will come up again anywhere you need exactly-once-ish delivery guarantees.
- Look at how **product analytics tools** (the client-SDK category, not naming specific vendors here since pricing/features change) structure their event schemas — most converge on a similar shape (event name, distinct/user id, session id, properties bag, timestamp) because they're solving the same funnel-analysis problem this lesson describes.
- The concept of **CDC (change data capture)** is the mirror image of hand-emitted events: instead of your app code explicitly emitting a fact, a tool tails your OLTP database's write-ahead log and turns every row change into an event automatically. Worth knowing as an alternative or complement — CDC guarantees you never forget to emit an event for a state change, at the cost of coupling your event stream back to the OLTP schema you were trying to decouple from. Investigate CDC tools if you find your team keeps forgetting to instrument new state transitions.
- The next lesson in this guide (**incremental aggregation**) is the direct sequel: once you have an append-only event stream, the technique for turning it into fresh rollups without rescanning everything each time is exactly incremental aggregation's subject — watermarks, additive vs. non-additive measures, late data.
- For where this pipeline eventually graduates to, see the guide's data-engineering-warehousing material and this guide's own "When to adopt a warehouse" lesson — the event log described here is very often literally the same stream a warehouse's ingestion layer consumes later; you're not throwing this away when you outgrow it.

## Check yourself

1. Why can't you answer "what's our cart-abandonment funnel" from the `orders` table alone, no matter how well-indexed it is?
2. What's the difference between `occurred_at` and `recorded_at`, and name one concrete scenario where a rollup using the wrong one produces a wrong dashboard number.
3. A teammate proposes emitting `order_placed` events by having the event payload be `SELECT * FROM orders WHERE id = ?` at emission time. What's wrong with tying the event schema to the OLTP schema this way?
4. Why does an idempotency key matter more for server-emitted domain events (which usually have retries/at-least-once delivery) than it might seem at first — what actually breaks without one?
5. Why is "Postgres table with an offset column" a legitimate event log at small scale, and what would push you toward heavier stream infrastructure?

<details><summary>Answers</summary>

1. The `orders` table only ever contains rows for orders that were *completed*. A user who added items and left never produced an order row at all — there's nothing to index or query, because the fact "user abandoned at step X" was never captured anywhere. You'd need a row emitted at each intermediate step, which is precisely what an event stream captures and OLTP state does not.
2. `occurred_at` is when the event's subject actually happened (client-asserted); `recorded_at` is when your pipeline ingested it. A mobile client offline for hours delivers a burst of old events on reconnect — if a rollup buckets by `recorded_at`, all that activity gets misattributed to the reconnect hour instead of when it really happened, skewing any hourly/daily breakdown.
3. It couples the event's shape to whatever columns `orders` has *today*. A routine migration (renaming or dropping a column) silently changes or breaks the event contract for every downstream consumer, even though nothing about the actual business fact changed. The event schema should be defined and versioned independently, with an explicit translation step at emission time.
4. At-least-once delivery is the norm for reliable pipelines (retries on failure, network timeouts where the producer isn't sure if the message landed). Without an idempotency key, a retried `order_placed` event gets processed twice by a rollup consumer, double-counting that order's revenue — and because rollups are additive by design (SUM/COUNT), that double-count silently and permanently inflates the aggregate with no obvious symptom until someone reconciles against the source of truth.
5. At modest event volume, a well-indexed append-only table with an auto-increment id (used as an offset/watermark) durably preserves order and lets consumers replay from any point — which is all a "log" fundamentally needs to provide. You'd move to heavier infrastructure (Kafka, Kinesis, etc.) when a single database can't sustain the write/read throughput, when you need many independent high-throughput consumers reading concurrently without contending on the same table, or when you need stream-native features like partitioning/exactly-once processing frameworks that a plain table doesn't give you.

</details>

## TL;DR

- OLTP tables hold current state, not history — they overwrite or never capture the intermediate facts (clicks, funnel steps, prior statuses) that reporting often needs.
- An event is an immutable fact ("X happened at time T"); state is a lossy projection of a full event history.
- Emit events at the source (client for behavioral, server alongside the state-changing write for domain events) into an append-only log — a Postgres table with an offset is a legitimate log at small scale.
- Define each event type as a versioned contract (fields, idempotency key, `occurred_at`) owned independently of the current OLTP schema, so OLTP migrations don't silently break analytics.
- Consumers read the log and build the rollup tables/materialized views from earlier rungs — the log doesn't get queried directly by dashboards.
- Keep a raw archive of events even if cheap/flat-file — it's your only way to replay history and fix a buggy rollup after the fact.
- Idempotency keys and `occurred_at` vs `recorded_at` discipline are the two most common sources of silently-wrong analytics numbers.
- This whole setup is a deliberate pre-warehouse pipeline: small, hand-built consumers per question. It doesn't get thrown away when you graduate to a warehouse — the warehouse typically consumes the same event stream with a more general engine.
