# The Job Is a Row: When Async Work Rewrites Your Schema

> Moving work off the request path is not just an infrastructure decision; it adds tables, states, and a new contract with the frontend.

**Tier:** Advanced
**Lesson handle:** `checkout-outbox`

## The system you're designing

A marketplace checkout. The PM's ticket reads: "when someone checks out, charge their card and send them a confirmation. Also let the seller know they made a sale." Four sentences. One button in the UI. Sounds like a function call: `checkout(cart)`.

It is not a function call. It is four systems — your database, a payment processor, an email provider, a notification pipeline — each of which can fail independently, at different times, for different reasons, while the other three succeed. The PM's sentence hides all of that, on purpose — that's not their job. It's yours.

## Intuition

You've built `onSubmit` handlers your whole career. They await one thing, maybe two, and if either throws you show a toast. The mental model is: call some functions in order, if one fails, none of them "happened."

That mental model is built on a lie you've never had to notice, because in the browser it's mostly true — a failed `fetch` really did roll back, because nothing durable happened yet. On the server, "roll back" only applies to things *inside your own database transaction*. A charged credit card does not roll back when your Node process throws on the next line. A sent email does not un-send. The moment your handler talks to a second system, you've left the world where a transaction can undo everything, and you're now in the world of *partial failure* — some of it happened, some of it didn't, and you have to design for every combination.

This lesson is about the schema you need once you accept that: two independent lifecycles (did we get paid? did we ship?), a way to promise "I will do this at most once" even when the network lies to you about whether your first attempt landed, and a way to guarantee "if the order exists, the world *will* eventually hear about it" without holding a database transaction open while you wait on a payment processor's API.

## Modeling it

### Wrong model #1: one transaction, three side effects

Here's what a frontend engineer reaches for first — and it's a completely reasonable instinct, it's just wrong once you look at what's actually inside the transaction:

```typescript
// DON'T — everything in one request, one DB transaction
app.post("/checkout", async (req, res) => {
  const { cartId, paymentMethodId } = req.body;

  await db.transaction(async (tx) => {
    const order = await tx.insert(orders).values({
      cartId,
      status: "pending",
      total: computeTotal(req.body.cart),
    }).returning();

    const charge = await paymentProvider.charge({    // network call, INSIDE the tx
      amount: order.total,
      paymentMethodId,
    });

    await tx.update(orders)
      .set({ status: "paid", chargeId: charge.id })
      .where(eq(orders.id, order.id));

    await emailProvider.send({                        // another network call, still inside
      to: req.body.email,
      template: "receipt",
      orderId: order.id,
    });
  });

  res.json({ ok: true });
});
```

Walk the failure modes one at a time, because each one is a specific, nameable bug a payments team has hit in production:

1. **The charge succeeds, the commit fails.** `paymentProvider.charge()` returns 200 — you *have the customer's money* — and then a deploy restarts your process, or the DB connection drops, one line later. The `UPDATE` never runs, the transaction never commits, and from the database's point of view no order exists at all. The customer was charged for nothing. This is not a rare race — it's guaranteed to happen eventually at any real volume, because "call an external API from inside a transaction" is exactly the shape that produces it.

2. **The email provider is slow, and the transaction holds a lock for 8 seconds.** The `orders` row is open inside `tx` for however long the SMTP/API call takes. Every other request that needs to touch that row — or, depending on isolation level, that needs to scan the table — queues up behind it. Your connection pool has, say, 20 connections. If ten checkouts land in the same ten seconds, ten connections are now blocked waiting on a third-party email API that has nothing to do with your database. The eleventh checkout gets a pool-exhausted error. You just took down checkout because of your *email* vendor.

3. **The client times out and retries — and now the card is charged twice.** The request took 12 seconds (payment + email, serially, inside the transaction). The frontend's fetch had a 10-second timeout and gave up. The user, seeing nothing happen, clicks "Place Order" again. Nothing in this handler knows the second request is "the same" checkout as the first — it has no memory of it — so it dutifully charges the card again.

None of these are exotic. They are the direct, predictable cost of putting a network call to a system you don't control *inside* a transaction to a system you do control, and then treating "did the whole thing succeed" as a single boolean.

### Wrong model #2: fire the job, then commit

The instinct to fix this — get the slow stuff out of the transaction — is correct. Reaching for a background queue is correct. But there's a version of "just enqueue a job" that reintroduces the exact same bug through a different door:

```typescript
// DON'T — the dual-write problem
await db.transaction(async (tx) => {
  const order = await tx.insert(orders).values({ ... }).returning();
  await jobQueue.enqueue("process-payment", { orderId: order.id }); // fires immediately
});
```

`jobQueue.enqueue` talks to a *different system* than your database — Redis, SQS, RabbitMQ, whatever's backing the queue. That publish and the `orders` insert are now two independent writes to two independent systems, with no shared transaction between them. This is the **dual-write problem**, and it fails in both directions:

- If the queue publish happens and then the transaction rolls back (a later statement in the same `tx` throws), a worker can pick up `process-payment` for an order that *does not exist*. It looks the order up, gets nothing, and now has to guess whether to retry, drop the job, or blow up.
- If the transaction commits but the process crashes between the commit and the `enqueue` call (which — note — isn't even inside the transaction in this version, it's a separate network call), the order sits there forever in `pending` with no job ever fired to move it forward. Nobody is charged, nobody is notified, and there's no error anywhere — just a customer staring at a spinner that never resolves.

The fix for both wrong models is the same fix: **the only thing that gets to be atomic with the order is a write to your own database.** Everything that talks to another system happens *after* that commit, driven by something durable that survives a crash.

### The real model: two lifecycles, an idempotency guard, and an outbox

Start from the observation the PM's sentence hides: "charge them" and "fulfill the order" are not one status, they're **two independent state machines**. Payment can fail while fulfillment hasn't started. Fulfillment can be blocked (seller unreachable) while payment already succeeded. Cramming both into one `status` column is the same "booleans lying" mistake as [L04](./L04-state-machines-and-illegal-states.md), just with enum values instead of booleans — you'd end up with `status = 'paid_but_not_shipped'` and `status = 'shipped_but_refunded'` multiplying out combinatorially.

```sql
create table orders (
  id                uuid primary key default gen_random_uuid(),
  buyer_id          uuid not null references users(id),
  seller_id         uuid not null references users(id),
  total_cents       integer not null check (total_cents > 0),

  payment_state     text not null default 'pending'
                       check (payment_state in ('pending', 'authorized', 'charged', 'failed', 'refunded')),
  fulfillment_state text not null default 'unfulfilled'
                       check (fulfillment_state in ('unfulfilled', 'notified', 'shipped', 'cancelled')),

  created_at        timestamptz not null default now(),
  updated_at        timestamptz not null default now()
);

create index orders_buyer_idx  on orders (buyer_id, created_at desc);
create index orders_seller_idx on orders (seller_id, created_at desc);
```

Two columns, two independently-owned vocabularies, each with its own `CHECK`. A dashboard asking "which orders got charged but never shipped" is now `where payment_state = 'charged' and fulfillment_state = 'unfulfilled'` — a real query against real columns, not a guess about what a single overloaded `status` string meant that week.

Next: the client needs a way to say "this is the *same* checkout attempt, no matter how many times you see it." That's a value the client generates once, before the first request, and resends unchanged on every retry:

```sql
create table idempotency_keys (
  key          text primary key,        -- client-generated, e.g. a uuid
  user_id      uuid not null references users(id),
  order_id     uuid references orders(id),
  status       text not null default 'in_progress'
                 check (status in ('in_progress', 'completed')),
  response_body jsonb,
  created_at   timestamptz not null default now()
);
```

The handler's very first move, inside the same transaction as the insert, is `insert into idempotency_keys ... on conflict (key) do nothing`. If the key already exists, you already handled this request once — return the stored `response_body`, do not touch payment or the order again. This turns "the network is unreliable and retries are inevitable" from a bug into a boring, handled case.

Finally, the piece that solves the dual-write problem for real: instead of publishing to the queue directly, write the *intent to publish* into your own database, in the *same transaction* as the order:

```sql
create table outbox (
  id            bigint generated always as identity primary key,
  aggregate_id  uuid not null,           -- the order id
  event_type    text not null,           -- 'order.placed'
  payload       jsonb not null,
  published_at  timestamptz,             -- null until a relay confirms delivery
  created_at    timestamptz not null default now()
);

create index outbox_unpublished_idx on outbox (created_at) where published_at is null;
```

This is the **transactional outbox pattern**. The order row and the outbox row commit or roll back together — they're in the same `INSERT`/`INSERT` inside one `BEGIN`/`COMMIT`, guaranteed by ordinary ACID atomicity, no two-phase commit or distributed transaction required. A separate, simple process (a *relay* — polling `outbox` for `published_at is null`, or reading Postgres's write-ahead log via logical replication/CDC) picks up the row and publishes it to your real queue or broker, then marks it published. If the relay crashes mid-publish, it just retries the same row next pass — which means a consumer *will* sometimes see the same event twice. That's not a bug in the relay; it's **at-least-once delivery**, and it's the reason every consumer downstream — the payment worker, the email worker, the seller-notification worker — has to be an **idempotent consumer**: dedupe on the event's own id before doing anything with side effects, so processing it twice is a no-op the second time.

```mermaid
erDiagram
    ORDERS ||--o{ OUTBOX : "produces events for"
    ORDERS ||--|| IDEMPOTENCY_KEYS : "created via"
    USERS ||--o{ ORDERS : "places (buyer)"
    USERS ||--o{ ORDERS : "receives (seller)"

    ORDERS {
        uuid id PK
        uuid buyer_id FK
        uuid seller_id FK
        int total_cents
        text payment_state
        text fulfillment_state
    }
    OUTBOX {
        bigint id PK
        uuid aggregate_id FK
        text event_type
        jsonb payload
        timestamptz published_at
    }
    IDEMPOTENCY_KEYS {
        text key PK
        uuid user_id FK
        uuid order_id FK
        text status
        jsonb response_body
    }
```
*Two lifecycles on one order row, a durable idempotency guard, and an outbox that makes "commit the order" and "guarantee the event ships" one atomic fact.*

> **Common misconception:** "the outbox pattern means I don't need idempotent consumers." Backwards. The outbox is *why* you need them. It trades "might lose the event" for "might deliver the event twice" — that's the whole point, since losing a charge confirmation is worse than processing one twice — but it only pays off if every consumer can absorb a duplicate for free.

## The flow, end to end

Trace one real click: a buyer on a `CheckoutButton` component clicks "Place Order."

1. **Component.** Before the request goes out, the client generates an idempotency key (a `uuid`) and stores it alongside the pending cart state so a retry — the browser's own fetch retry, a double-click, the user hitting the back button and forward again — reuses the *same* key. It `POST`s to `/checkout` with `Idempotency-Key: <uuid>` as a header, `{ cartId, paymentMethodId }` as the body, and immediately renders a "Placing your order…" state — it does not wait for payment to finish.

2. **Handler + validation.** Fastify reads the header and the body, a zod schema checks `cartId` is present and `paymentMethodId` looks like the shape your payment provider expects. Missing or malformed → `400`, before anything durable happens.

3. **Idempotency check.** The service layer opens a transaction and attempts `insert into idempotency_keys (key, user_id) values ($1, $2) on conflict (key) do nothing`. If that insert affected zero rows, the key already existed: fetch the stored `order_id`/`response_body` and return it immediately — this request is a retry, and nothing below runs again.

4. **The write.** Still in the same transaction: insert the `orders` row with `payment_state = 'pending'`, `fulfillment_state = 'unfulfilled'`; insert an `outbox` row with `event_type = 'order.placed'` and the order id as `aggregate_id`; update the `idempotency_keys` row to `status = 'completed'` with the response body it should return on any future replay. Commit. **No network call to the payment provider happens in this transaction.**

5. **Response.** The handler returns `202 Accepted` with `{ orderId, paymentState: "pending" }` — not `200`, because nothing is actually done yet, and the frontend needs to know that on the wire, not infer it.

6. **Component routes forward.** `CheckoutButton` navigates to `/orders/:orderId`, an `OrderStatus` component that either polls `GET /orders/:orderId` every couple seconds or opens a subscription (a websocket channel, per [L09](./L09-realtime-and-shared-mutable-state.md)) and renders whatever `paymentState`/`fulfillmentState` it's given. This page has to render a genuinely pending state — a spinner with "confirming payment," not a blank screen — because the schema now has a state, `pending`, that has no equivalent in the synchronous world the frontend engineer is used to: "we don't know yet" is a real value your UI has to represent, not an error to swallow.

7. **Relay.** A small polling process (or a CDC reader on Postgres's replication stream) notices the new `outbox` row, publishes `order.placed` to the queue, marks `published_at`.

8. **Payment worker (a consumer, idempotent by design).** Picks up `order.placed`, checks "have I already processed this event id" against its own dedupe table, calls the payment provider, and on success runs `update orders set payment_state = 'charged' where id = $1 and payment_state = 'pending'` — the `where` clause matters: if this event is redelivered, the second run affects zero rows and does nothing, rather than charging twice.

9. **Fan-out.** The payment worker's own transaction writes a *new* outbox row, `payment.charged`, which two more idempotent consumers pick up independently: one sends the buyer's receipt email, one notifies the seller. Neither blocks the other; neither blocks the checkout request, which returned in step 5, long before either of them ran.

10. **Component, closing the loop.** `OrderStatus`'s next poll (or subscription push) sees `payment_state: "charged"` and re-renders — receipt link, "seller notified" — reconciling the UI state it's been showing against the now-current row.

```mermaid
sequenceDiagram
    participant C as CheckoutButton
    participant H as POST /checkout
    participant DB as Postgres (orders + outbox + idempotency_keys)
    participant R as Outbox relay
    participant Q as Queue/broker
    participant W as Payment worker
    participant P as Payment provider

    C->>H: POST /checkout, Idempotency-Key: k1
    H->>DB: BEGIN - insert idempotency_key(k1) ON CONFLICT DO NOTHING
    alt key already existed
        DB-->>H: 0 rows affected
        H-->>C: 202, cached response for k1
    else new key
        H->>DB: insert order(pending), insert outbox(order.placed) - COMMIT
        H-->>C: 202 { orderId, paymentState: "pending" }
        C->>C: navigate to /orders/:id, render pending state
        R->>DB: poll unpublished outbox rows
        R->>Q: publish order.placed
        R->>DB: mark published_at
        Q->>W: deliver order.placed (at-least-once)
        W->>W: seen event id before? (dedupe)
        W->>P: charge card
        P-->>W: success
        W->>DB: UPDATE orders SET payment_state='charged' WHERE payment_state='pending'
        W->>DB: insert outbox(payment.charged)
        C->>H: GET /orders/:id (poll)
        H-->>C: paymentState: "charged"
    end
```
*The request returns before any external system is touched; everything after the commit is driven off the outbox, and every consumer has to survive seeing its event more than once.*

## What's actually important here

**Expensive to reverse:**
- **The idempotency key contract.** Once clients are built around "generate a key, resend it unchanged on retry," that's baked into every checkout-adjacent client you ship. Changing the semantics later means every existing client is wrong until it updates.
- **The outbox and the fact that the write to your DB is the only atomic operation.** This is the shape your entire write path assumes. Retrofitting it onto handlers that got used to calling external APIs inline is a rewrite, not a patch — you're not adding a table, you're changing what "the transaction" is allowed to touch.
- **Splitting `payment_state` from `fulfillment_state` into two columns.** Merge them into one status field early and you'll spend real effort later untangling every place that pattern-matched on the combined string.
- **The event contract itself** (`order.placed`, `payment.charged` — field names, types, what's in the payload). Other services and future consumers start depending on this shape the moment a second consumer exists. See the events-vs-commands framing in event-driven-architecture for why that makes it closer to a public API than an internal detail.

**Cheap to change:**
- **Which broker sits behind the outbox** — Redis Streams, SQS, RabbitMQ, Kafka. The relay and the outbox table don't care; swapping the broker is a relay-internals change, invisible to producers and mostly invisible to consumers.
- **Polling vs CDC for the relay.** Start with a polling relay (dead simple, a `WHERE published_at IS NULL` query on a cron) and move to log-based CDC later if publish latency or DB load demands it — it's an implementation detail of "how fast does the outbox drain," not a schema decision.
- **How the frontend gets the pending→charged transition** — polling vs a websocket push. Either way it's rendering the same two columns; switching transport doesn't touch the model.

The rule underneath all of it: rigor goes into the boundary where you promise something to another system (a charge, a durable event) and into the shape that promise takes in your own tables. Everything downstream of "the event is guaranteed to eventually be seen at least once" is implementation and is genuinely cheap to swap.

## The workflow (copy this)

1. **Name every system the one user action touches**, and mark which ones you control (your DB) vs don't (payment provider, email vendor, third-party APIs).
2. **Find the boundary of your only atomic operation.** It's a transaction against your own database. Nothing outside that boundary gets to be "part of the same commit," full stop.
3. **Split lifecycles that are actually independent** into separate state columns/state machines rather than one combined status. Ask: can these two things be true and false in every combination? If yes, they're two columns.
4. **Add an idempotency guard** keyed on something the *client* generates before the first attempt, not something the server invents after — the whole point is surviving a retry the server can't distinguish from a first attempt.
5. **Write the "this happened" fact into an outbox row in the same transaction as the domain write.** Never call the queue/broker directly from inside the request handler's success path for anything that must not be silently dropped.
6. **Make every consumer of that event idempotent** — dedupe on event id before any side effect — because at-least-once delivery means duplicates are not an edge case, they're the contract.
7. **Give the frontend a real "pending"/"unknown" state to render**, sourced from the same columns the workers update, via polling or a subscription — never leave the UI holding only "loading" or "done."

## Produce the artifact

Design the async seam for a **support ticket system**: a user submits a ticket, which should (a) create the ticket, (b) run it through a spam/abuse classifier that takes a few seconds, and (c) notify the assigned support agent by email — and none of those three should be able to block or corrupt the others.

Work through it exactly as above:
- What are the independent lifecycles? (Hint: "is this ticket visible/created" is not the same lifecycle as "has it been classified" or "has the agent been notified.")
- What's the wrong model — a single handler that creates the ticket, calls the classifier API synchronously, and sends the email, all before responding? Name the specific failure modes, the way this lesson did for checkout.
- Write the DDL: the `tickets` table with its state column(s), an `outbox` table (or reuse the shape above), and think about whether this system needs an `idempotency_keys` table at all — what's the client retry story for "submit a ticket," and does it actually need the same guard checkout does?
- Draw the sequence: component → handler → transaction → response → relay → consumers → how the frontend learns the classification/notification finished.
- State, in one line each, what's expensive to reverse here vs. cheap.

## Pitfalls

- **Calling an external API inside a DB transaction.** Every second that call takes is a lock held and a connection tied up. If it must happen synchronously, do it *before* opening the transaction, or push it out to a worker entirely.
- **Enqueueing directly from the handler instead of writing to an outbox.** This is the dual-write problem wearing a disguise — it looks fixed because the slow work left the request, but the atomicity gap is still there, just moved.
- **Treating `202 Accepted` as optional.** Returning `200` with a body that implies completion, when the actual charge hasn't happened, forces the frontend to guess at truth the backend already knows and isn't telling it.
- **Idempotency keys that expire too aggressively or never.** Too short a TTL and a legitimately slow retry (user's flaky connection) sails past it and double-charges; storing them forever without a purge job quietly grows an unbounded table. Pick a window (24–48h is typical for checkout flows) and clean it up.
- **"Idempotent" meaning "has a unique constraint" and nothing else.** A `unique` constraint stops a duplicate *insert*; it does nothing to stop a consumer from charging a card twice before it ever tries to write a row. Idempotency has to be checked before the side effect, not just enforced on the row after.
- **Forgetting the reconciliation job.** However careful the outbox/consumer design, drift happens — a worker crashes between charging and writing its own outbox row, a webhook from the payment provider never arrives. Ship a scheduled job that compares your `orders.payment_state` against the payment provider's own record of truth and flags mismatches; don't assume the happy path is the only path.

## Terms used

idempotency key · transactional outbox · dual-write problem · at-least-once delivery · idempotent consumer · payment_state / fulfillment_state (two lifecycles) · event payload · relay · CDC (change data capture) · aggregate_id · reconciliation

## Going deeper

- **[background-jobs L04 — idempotency keys](../../background-jobs/lessons/L04-idempotency-keys.md):** this lesson used one idempotency key end to end; that guide goes deep on the mechanics — key scope, TTL, and how to design the storage table for high-volume retries.
- **[background-jobs L01 — work that leaves the request](../../background-jobs/lessons/L01-work-leaves-the-request.md):** the general case of "get work off the request path" that checkout is one instance of — read this if you want the pattern without the payment-specific detail.
- **[event-driven-architecture L05 — the transactional outbox and CDC](../../event-driven-architecture/lessons/L05-outbox-and-cdc.md):** the outbox table here was the minimum viable version; that lesson covers CDC-based relays, exactly the "polling vs log-based" choice this lesson called cheap to change.
- **[event-driven-architecture L04 — idempotency keys and the idempotent consumer](../../event-driven-architecture/lessons/L04-idempotent-consumer.md):** deeper treatment of what "dedupe on event id" actually requires in a consumer's own storage.
- **[message-queues L07 — the outbox/inbox pattern and dual-write](../../message-queues/lessons/L07-outbox-inbox-dual-write.md):** the broker-facing half of this lesson — what the relay and the consumer side look like once you're choosing a real queue technology.
- **[data-modeling L08 — transactions, isolation levels, and the anomalies](../../data-modeling/lessons/L08-isolation-and-anomalies.md):** go here for exactly what your transaction boundary is and isn't allowed to assume once two workers can update the same order concurrently.

## Check yourself

<details>
<summary>1. Why does calling the payment provider from inside the same DB transaction that inserts the order create a real, non-rare bug — not just a theoretical one?</summary>

Because the transaction now holds a row lock (and a connection) for as long as the external call takes, and because a crash or dropped connection *after* the charge succeeds but *before* commit leaves you with a charged customer and no order row. At real traffic, both failure modes will happen, not might happen.
</details>

<details>
<summary>2. What specifically is wrong with enqueuing a background job from inside the transaction, right after the insert?</summary>

The queue is a separate system from the database, so the insert and the enqueue are two independent writes with no shared atomicity — the dual-write problem. If the transaction later rolls back, a worker can pick up a job for an order that never existed; if the process crashes between commit and enqueue, the job never fires and the order is stuck.
</details>

<details>
<summary>3. Why do you need `payment_state` and `fulfillment_state` as two separate columns instead of one `status`?</summary>

Because they're independent lifecycles — an order can be charged but not yet fulfilled, or fulfillment can be blocked while payment already succeeded. One combined status column forces you to invent compound values like `"charged_unfulfilled"` that multiply out combinatorially and can't be queried or constrained cleanly.
</details>

<details>
<summary>4. Why must every consumer of an outbox-published event be idempotent, even though the outbox guarantees the order and the event commit together?</summary>

The outbox guarantees the event *will* eventually be published, not that it will be published exactly once — the relay itself can crash and retry, and brokers deliver at-least-once. So a consumer that isn't idempotent will eventually double-charge, double-email, or double-notify when (not if) it sees the same event twice.
</details>

<details>
<summary>5. Why does the frontend need to render a genuine "pending, we don't know yet" state instead of just showing a spinner until a normal-looking response arrives?</summary>

Because the backend now legitimately doesn't know the answer at response time — the request returns `202` before payment has run — so "we don't know yet" is real application state living in the database (`payment_state = 'pending'`), not a transient UI loading flicker. Hiding it as a spinner throws away information the schema is deliberately tracking.
</details>

## TL;DR

A checkout click looks like one function call and is actually four systems with independent failure. Don't call external APIs inside a DB transaction, and don't enqueue a job directly from a handler either — both reintroduce the same atomicity gap in different clothes. Instead: split independent lifecycles (`payment_state`, `fulfillment_state`) into separate columns, guard retries with a client-generated idempotency key, and write "this happened" into an outbox row in the *same* transaction as the domain write — then let a relay publish it and make every consumer idempotent, because at-least-once delivery means duplicates are the contract, not a bug. The handler returns `202` and an id immediately; the frontend gets a real "pending" state to render, sourced from the same columns the workers update. The idempotency key, the outbox, and the split state machines are expensive to reverse; the broker and the transport for status updates are cheap.

---
Previous: [L07 — Shaping for the Read: Counters, Feeds, and the Cost of Fast](./L07-read-models-and-denormalization.md)
Next: [L09 — Many Writers, One Truth: Realtime and Shared Mutable State](./L09-realtime-and-shared-mutable-state.md)
