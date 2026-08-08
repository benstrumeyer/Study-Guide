# L09 — Splitting Reads from Writes and Storing the Why — CQRS and Event Sourcing

> **Most systems throw away the most valuable data they produce**: instead of saving what *happened*, they only save what *is* — CQRS and Event Sourcing are the architectural patterns that fix that.

**Tier:** Expert  ·  **Lesson handle:** Design an event-sourced aggregate (e.g., a bank account or shopping cart): list its events, show how current state is rebuilt by replaying them, design one read projection, and then state plainly when this whole approach would be overkill.

---

## Intuition

Picture a bank. When you deposit $200, the teller does not open your account file, erase the old balance, and write a new one. That would be malpractice — a bank *must* keep a ledger of every transaction. The ledger is not a cache or a convenience. It is the primary record. The balance shown on your statement is derived from the ledger; it is a computed summary, not the truth itself.

Most software systems work the opposite way. They store the current state — the balance — and throw away the transaction history. The balance is "the truth," and when it changes, the old value is overwritten and gone forever. This works fine until someone asks "why is the balance what it is?" or "what was the balance last Tuesday?" or "did this customer ever go negative?" You cannot answer those questions from a single number. You needed the ledger.

**Event Sourcing** is the architectural decision to be the bank: store the ledger (the sequence of events that happened), not just the current state. Current state becomes a derived view, rebuilt on demand by replaying the ledger.

**CQRS** — Command/Query Responsibility Segregation — is a related but independent idea. It says that the model you use to *change* state (the write side) should be different from the model you use to *read* state (the read side). They are separate code paths, optimized for different concerns. CQRS does not require Event Sourcing, and Event Sourcing does not require CQRS — but they are frequently combined because they solve complementary problems and pair together naturally.

This lesson explains both, shows where they fit, and is honest about the substantial costs.

---

## What's Actually Happening

### CQRS: Separating Reads and Writes

In a conventional CRUD application, you have one model — say, a `BankAccount` class with an `id`, `owner`, and `balance` — and you use it for both reading and writing. You fetch it from the database, mutate it, save it back, and also return it in your API responses.

This works until the reading and writing needs diverge, which they almost always do in complex systems:

- Write operations are complex, involve validation and business rules, and touch a small slice of data at a time.
- Read operations are often shaped completely differently — they join many entities, aggregate data, and need to serve very specific UI requirements that do not map cleanly onto the write model.

The classic symptom is a single `GET /account/:id` endpoint that returns a bloated response combining ten tables worth of joined data just to satisfy the dashboard — data that has nothing to do with the business object you'd validate a deposit against.

CQRS draws a sharp line. You have **Commands** (intents to change state: `DepositMoney`, `WithdrawMoney`, `OpenAccount`) and **Queries** (requests for information: `GetAccountSummary`, `ListTransactionsForMonth`). These go through separate code paths and can use completely separate models.

The write side handles Commands. It loads the *minimal domain model* needed to apply business rules, validates, and persists the change. Its job is correctness.

The read side handles Queries. It serves data from a **read model** — a denormalized, query-optimized data store that is purpose-built for what the UI needs. Its job is performance and ergonomics. The read model might be a set of materialized views in PostgreSQL, a Redis hash, an Elasticsearch index, or a combination of all three. Each read model is shaped exactly for the query it serves.

**The read model is kept up to date** by listening to changes on the write side and updating accordingly. In a system without Event Sourcing, this update might happen synchronously in the same transaction, or asynchronously via a database trigger or an application-level event. In a system *with* Event Sourcing, the read model is updated by subscribing to the event stream — which is the more common pattern, and the reason the two ideas are so often combined.

### The Asymmetry of Reads and Writes

Why separate them at all? The load profile of reads and writes is almost never the same. For most applications, reads outnumber writes by a large margin — sometimes ten-to-one, sometimes a thousand-to-one. The optimization strategies are also different.

For writes, you want atomicity, consistency, and careful locking. You want to be slow and careful. You are often happy with normalized data because you're only touching one record.

For reads, you want speed and flexibility. Normalization is the enemy of read performance. You want pre-joined, pre-aggregated, denormalized views that can be served from memory or a fast index. You do not want locking.

CQRS lets you tune each side independently. Scale your read replicas without touching your write infrastructure. Add a new read model for a new feature without refactoring the core domain model. Rewrite your query layer in a completely different technology without touching your command handlers. These are real, practical benefits — but they come at the cost of more code, more infrastructure, and **eventual consistency** between the write side and the read models.

### What is Eventual Consistency Here?

When you accept a command and write the event (or update the write-side database), your read models are not updated instantly unless you force it. If you update them asynchronously — which is the common choice, because it decouples the write path from the read path — there is a window of time, usually milliseconds to seconds, where a read will return stale data.

This is *eventual consistency*. The read model will *eventually* be consistent with the write side, but it is not guaranteed to be consistent at the moment a query arrives.

For many use cases, this is completely acceptable. If you post a tweet, you do not need to see it in your timeline the instant you hit "post." For others, it is unacceptable. If you submit a bank transfer, you need to see the updated balance immediately. Managing these tradeoffs is a major part of the operational complexity CQRS introduces.

```mermaid
sequenceDiagram
    participant Client
    participant Handler as Command Handler
    participant Store as Event Store
    participant Worker as Projection Worker
    participant ReadDB as Read Model

    Client->>Handler: DepositMoney command
    Handler->>Store: append MoneyDeposited (expected version N)
    Store-->>Handler: appended at version N+1
    Store->>Worker: MoneyDeposited (subscription)
    Worker->>ReadDB: update balance
    Client->>ReadDB: GetAccountSummary query
    ReadDB-->>Client: balance (may lag by projection delay)
```

*The write path and the read path are separate trips through the system — the gap between them is where eventual consistency lives.*

### Event Sourcing: Events as the Source of Truth

Now let us go deeper. Event Sourcing is the decision to make the **event log** the primary source of truth, rather than the current-state snapshot.

In a conventional system, you persist state:

```
accounts table:
  id | owner | balance
   1 | Alice | 850.00
```

In an event-sourced system, you persist *what happened*:

```
account_events table:
  id | account_id | type              | data                        | occurred_at
   1 |          1 | AccountOpened     | { owner: "Alice" }          | 2025-01-01T10:00:00Z
   2 |          1 | MoneyDeposited    | { amount: 1000.00 }         | 2025-01-01T10:01:00Z
   3 |          1 | MoneyWithdrawn    | { amount: 150.00 }          | 2025-01-05T14:23:00Z
```

The current balance is not stored. It is *derived* by replaying these events in order: start at zero, apply `AccountOpened` (set owner), apply `MoneyDeposited` (+1000.00), apply `MoneyWithdrawn` (-150.00). Result: 850.00. If the events are correct, the current state is always derivable.

This is the fundamental shift: **events are immutable facts**. Once written, they are never updated or deleted. The history is append-only, just like a ledger.

### The Aggregate

Event Sourcing is almost always applied at the level of an **aggregate** — a bounded cluster of domain objects that changes together and has a single root entity as its identity. In Domain-Driven Design (covered in its own guide), the aggregate is the consistency boundary. For our purposes, think of it as "the thing whose lifecycle we're tracking."

A `BankAccount` is a good aggregate. A `ShoppingCart` is another. The aggregate's current state is fully reconstructable from its own event stream.

Here is what the lifecycle looks like in pseudocode:

```
// Loading an aggregate from the event store
function loadAccount(id):
    events = eventStore.getEventsFor(accountId: id)
    account = new BankAccount()
    for event in events:
        account.apply(event)  // mutate state based on the event
    return account

// Handling a command
function handleDeposit(command: DepositMoney):
    account = loadAccount(command.accountId)
    account.deposit(command.amount)   // validate + produce new event
    eventStore.append(account.pendingEvents)
    publishToReadModelUpdater(account.pendingEvents)

// The aggregate's internal apply method
function BankAccount.apply(event):
    if event.type == "AccountOpened":
        this.owner = event.data.owner
        this.balance = 0
    if event.type == "MoneyDeposited":
        this.balance += event.data.amount
    if event.type == "MoneyWithdrawn":
        this.balance -= event.data.amount
```

The `deposit()` method on the aggregate does not set `this.balance` directly. It validates (is the amount positive? is the account open?), *raises* a `MoneyDeposited` event, and calls `apply()` on itself with that event. The `apply()` method is the only place that actually mutates state. This separation is important: `apply()` is a pure state transition; the business logic lives in the command-handling methods.

### The Event Store

The event store is the persistence layer for Event Sourcing. Conceptually, it is a database optimized for append-only sequential writes and sequential reads of all events for a given aggregate.

Key operations:

- **Append**: Write one or more events for a given aggregate stream. Usually includes an **optimistic concurrency check**: "only append these events if the current version of this stream is N." This prevents two concurrent commands from both succeeding and producing conflicting events.
- **Load**: Read all events for a given aggregate stream, in order.
- **Subscribe**: Listen to new events as they are appended, for updating read models or triggering side effects.

You can build a basic event store on top of any relational database with a table like: `(stream_id, version, event_type, event_data, occurred_at)`. Purpose-built event stores like EventStoreDB provide richer subscription and projection primitives, but they are not required to get started.

### Read Projections and Materialized Views

A **projection** is a function that takes a stream of events and builds a view. The view is the output of replaying some or all events through a handler that understands what each event means and updates some state accordingly.

Projections answer queries. You might have:

- A `AccountBalanceProjection` that maintains a simple `(account_id, balance, owner)` table in PostgreSQL, updated whenever a `MoneyDeposited` or `MoneyWithdrawn` event arrives.
- A `MonthlyStatementProjection` that maintains a `(account_id, month, net_inflow, transaction_count)` table, updated by the same events but aggregating differently.
- A `SuspiciousActivityProjection` that maintains a list of accounts that have had more than five withdrawals in a single day — something that would be expensive to compute on demand from raw transaction data.

Each projection is an independent consumer of the event stream. It only cares about the event types relevant to it. New projections can be built at any time by replaying all historical events — this is one of the most powerful properties of Event Sourcing. You can answer questions today that you did not know you would need to ask when you wrote the original code, as long as you saved the events.

This is also called building a **materialized view**: a precomputed, stored result of a query, kept up to date as new data arrives. The difference from a database materialized view is that the source here is an event stream, not a table.

### Rebuilding State by Replay

Replay is the killer feature and the source of most operational complexity.

**What replay lets you do:**

- Fix a bug in your projection logic, then rebuild the projection from scratch by replaying all historical events through the corrected code. The projection is completely reconstructed with correct values. No manual data migration.
- Add a brand-new projection that needs historical data. Just replay from the beginning. The projection catches up to the present and then tails the live event stream.
- Audit exactly what happened to any aggregate at any point in time. Load the events up to timestamp T, replay, and you have the exact state at T.
- Recover from a corrupted read database. Wipe it, replay, done.

**The cost of replay:** If you have millions of events, replaying from the beginning takes time — potentially a long time. You need to manage this carefully in production: run rebuilds offline against a separate database, use event-range subscriptions, and don't block your live system on a full replay.

### Snapshots

Replay has a performance problem: loading an aggregate that has thousands of events means fetching and applying thousands of events every time. For most aggregates, the event stream is short (dozens of events), and this is fine. For long-lived aggregates — a bank account open for ten years, a shopping cart that's been restored dozens of times — it can become slow.

**Snapshots** are the solution. Periodically, you serialize the current computed state of the aggregate and store it alongside the event stream. When you load the aggregate, you find the most recent snapshot and only replay events *after* the snapshot's version number. If the snapshot is at version 950 and there are 1000 total events, you only replay events 951 through 1000.

Snapshots are an optimization, not a requirement. Do not add them until you actually have a performance problem. The logic for creating and loading snapshots adds code complexity, and the snapshot format must be versioned alongside the event format.

### Audit Trail and Temporal Queries

Event Sourcing gives you a complete, immutable audit trail for free, as a side effect of the core architecture.

Every change to every aggregate is recorded as an event with a timestamp, a version number, and whatever metadata you choose to include (who issued the command, their IP address, a correlation ID). Auditors, regulators, and debugging sessions all benefit enormously from this.

**Temporal queries** — "what was the state at time T?" — become trivially answerable: load all events up to T and replay. In a conventional system, answering this question requires either having built a separate history table, or mining log files, or admitting you cannot answer it.

For financial, medical, legal, or compliance-heavy domains, this is not a nice-to-have. It is often a regulatory requirement.

### Event Schema Versioning

Here is one of the hardest problems in Event Sourcing: events are immutable and live forever, but your understanding of the domain changes. What happens when you rename a field? When you split one event type into two? When you realize an event is missing a critical piece of data?

Since you cannot change historical events, you need strategies for handling schema evolution:

**Upcasting:** When you load an event from the store, transform old-format events into the new format before passing them to the aggregate's `apply()` method. The event store still contains the original bytes; the transformation happens in memory during deserialization. This works well for minor field renames and additions.

**Versioned event types:** Name events with a version suffix: `MoneyDeposited_v1`, `MoneyDeposited_v2`. Your `apply()` method handles both versions. This is explicit but leads to sprawling handler logic over time.

**Weak schema / schema-tolerant serialization:** Store events as JSON (or similar) and make your code tolerant of missing fields. Use defaults for fields that didn't exist in old events.

**New event streams / migration events:** In extreme cases, write a migration process that reads old events, produces new events on a new stream, and marks the old stream as migrated.

There is no universally clean answer here. This is real operational complexity that you must plan for before committing to Event Sourcing. The longer-lived your events and the faster your domain evolves, the more painful schema versioning becomes.

### CQRS and Event Sourcing as Independent Choices

This deserves to be stated plainly because it is commonly misunderstood:

**You can use CQRS without Event Sourcing.** Your write model commits to a regular relational database. After committing, you publish domain events in-process (or via database triggers) and update your read models. The read models are kept in sync with the write-side database, but the write-side database stores current state, not events. This is a common, practical pattern that captures many of CQRS's benefits without the full weight of Event Sourcing.

**You can use Event Sourcing without CQRS.** You store events and rebuild state from them, but you have a single model that handles both reads and writes. This is unusual in practice because once you have an event store, building separate read projections is the natural next step — but it is architecturally valid.

**Using both together** is the most powerful combination and the most complex. Commands go to the write side, which validates against the current aggregate state (rebuilt from events), appends new events to the event store, and returns. Projections listen to the event stream and update read models asynchronously. Queries hit the read models. The write side and read models are only loosely coupled through the event stream.

### The Real Costs

Let us be direct about what you are paying for all of this.

**Eventual consistency** is unavoidable if your read models are updated asynchronously. Users will sometimes see stale data. You must design your UI and your user experience around this — showing last-updated timestamps, using optimistic UI updates, avoiding situations where immediate consistency is a hard requirement on an asynchronously-updated read model.

**Learning curve** is steep. CQRS and Event Sourcing require a team to think differently about persistence. Developers used to CRUD patterns find the paradigm shift disorienting. Onboarding new engineers is slower.

**Operational complexity** is significant. You now have an event store to run, multiple read-model databases to maintain, projection workers that can fall behind or fail, replay infrastructure, snapshot management, and monitoring for projection lag. A conventional CRUD system running one PostgreSQL database is simpler to operate.

**Event schema versioning** is an ongoing maintenance burden, as described above. It does not go away; it accumulates.

**Debugging is different.** The current state of an aggregate is not directly visible in any database row — you have to replay events to see it. Debugging projections that are misbehaving requires understanding the full event stream. Tooling helps, but it is a different debugging mental model.

---

## The Workflow (copy this)

This is the procedure for designing and implementing an event-sourced aggregate with a CQRS read side.

1. **Identify the aggregate.** Name the thing whose lifecycle you are tracking. Define its identity (e.g., `account_id`). Ask: what changes about this thing over time? What business operations are performed on it? What questions need to be answered about it?

2. **List the domain events.** For each operation that changes the aggregate, name a past-tense event that records what happened. Events are facts: `AccountOpened`, `MoneyDeposited`, `MoneyWithdrawn`, `AccountSuspended`, `AccountClosed`. Do not name them after commands — commands are intents that may fail; events are facts that already occurred.

3. **Define the event payloads.** For each event, decide what data to include. Include everything a reader of that event alone would need to understand what happened, without looking at other events. Err on the side of including more data — you cannot add it later.

4. **Implement the aggregate's `apply()` method.** Map each event type to a state mutation. This method must be a pure function of (current state, event) — no side effects, no I/O.

5. **Implement command handlers.** Each command handler loads the aggregate (by replaying its events), validates the command against current state, raises one or more new events, and hands them to the `apply()` method to update state. The new events are then appended to the event store.

6. **Implement the event store persistence.** At minimum: an append operation with optimistic concurrency, and a load operation that returns all events for a stream in order.

7. **Design your read projections.** For each query the system needs to answer, define a projection: what events does it listen to? What does it update when each event arrives? What is its schema?

8. **Implement projection workers.** These subscribe to the event stream (either by polling the event store or via a message broker) and apply events to update the read models. Include error handling, position tracking (so the worker can resume after a crash), and monitoring for lag.

9. **Expose queries against read models.** Your query handlers simply read from the appropriate read model. They do not touch the event store or the aggregate.

10. **Plan for schema evolution from day one.** Document each event's version and your current upcasting policy. As soon as you modify an event schema, write the upcast before you merge the change.

---

## Produce the Artifact

Walk through this to prove you own the pattern.

### Step 1: Name the Aggregate and its Events

Choose a bank account aggregate. Its identity is `account_id`.

Here are the events in its lifecycle:

| Event | When it occurs | Key payload fields |
|---|---|---|
| `AccountOpened` | A new account is created | `owner_name`, `initial_balance` |
| `MoneyDeposited` | A deposit is accepted | `amount`, `description` |
| `MoneyWithdrawn` | A withdrawal is accepted | `amount`, `description` |
| `TransferSent` | A transfer out is initiated | `amount`, `target_account_id` |
| `TransferReceived` | A transfer in is completed | `amount`, `source_account_id` |
| `AccountSuspended` | Account is flagged/suspended | `reason` |
| `AccountClosed` | Account is closed | `reason`, `final_balance` |

### Step 2: Rebuild State by Replay

Imagine account `acc-1001` has this event stream in the store:

```
v1: AccountOpened      { owner_name: "Alice Chen", initial_balance: 0 }
v2: MoneyDeposited     { amount: 1000.00, description: "Initial funding" }
v3: MoneyDeposited     { amount: 250.00,  description: "Payroll" }
v4: MoneyWithdrawn     { amount: 80.00,   description: "Coffee shop" }
v5: MoneyWithdrawn     { amount: 320.00,  description: "Rent partial" }
v6: TransferSent       { amount: 500.00,  target_account_id: "acc-1042" }
v7: MoneyDeposited     { amount: 2000.00, description: "Freelance invoice" }
```

Replay the `apply()` function step by step:

```
Initial state: { owner: null, balance: 0, isOpen: false, isSuspended: false }

After v1 AccountOpened:
  { owner: "Alice Chen", balance: 0.00, isOpen: true, isSuspended: false }

After v2 MoneyDeposited 1000.00:
  { balance: 1000.00 }

After v3 MoneyDeposited 250.00:
  { balance: 1250.00 }

After v4 MoneyWithdrawn 80.00:
  { balance: 1170.00 }

After v5 MoneyWithdrawn 320.00:
  { balance: 850.00 }

After v6 TransferSent 500.00:
  { balance: 350.00 }

After v7 MoneyDeposited 2000.00:
  { balance: 2350.00 }

Final state: { owner: "Alice Chen", balance: 2350.00, isOpen: true, isSuspended: false }
```

The current balance is $2,350.00. This is never stored anywhere — it is always derived from the event stream.

### Step 3: Design One Read Projection

The UI needs an account summary page showing the owner, current balance, and the last five transactions with their descriptions and running balances.

Design a `AccountSummaryProjection` that maintains two tables:

**`account_summaries`**
```
account_id | owner_name | balance  | event_version
acc-1001   | Alice Chen | 2350.00  | 7
```

**`account_recent_transactions`**
```
account_id | version | type       | amount   | description          | balance_after
acc-1001   | 3       | Deposit    | 250.00   | Payroll              | 1250.00
acc-1001   | 4       | Withdrawal | 80.00    | Coffee shop          | 1170.00
acc-1001   | 5       | Withdrawal | 320.00   | Rent partial         | 850.00
acc-1001   | 6       | Transfer   | 500.00   | Transfer to acc-1042 | 350.00
acc-1001   | 7       | Deposit    | 2000.00  | Freelance invoice    | 2350.00
```

The projection worker listens to all `BankAccount` events. When a relevant event arrives:
- Update `balance` in `account_summaries`.
- Insert a new row in `account_recent_transactions` and delete rows where `version < (current_max - 5)` to keep only the last five.
- Update `event_version` so the worker knows its position.

The query handler for the summary page simply does two SELECTs — one on each table. No aggregation, no replay, no joins across the event store. Fast and simple.

### Step 4: State When This is Overkill

Be honest with yourself: this pattern is overkill in most situations.

Reach for Event Sourcing specifically when **all** of the following are true:

1. You have a legal, regulatory, or product requirement for a complete, immutable audit trail — not just "we'd like logs" but "we must be able to reconstruct exact historical state."
2. You have genuinely complex, rapidly evolving domain logic where the history of changes *is itself a first-class business concern* (financial transactions, medical records, supply-chain movements, legal documents).
3. Your team has the experience and operational maturity to run an event store, manage projection workers, and handle schema evolution correctly.
4. You have thought carefully about eventual consistency and your product UX can tolerate it, or you have a plan for the parts that cannot.

If you are building a content management system, a simple SaaS product, a CRUD-heavy admin tool, or anything where "what is the current state?" is the only question that matters — use a conventional database. Add an `updated_at` column, maybe a simple audit log table, and call it done. You will ship faster, operate more easily, and your junior engineers will not be confused.

The classic mistake is adopting Event Sourcing because it *sounds* powerful and then spending months fighting the complexity without receiving commensurate business value.

---

## Pitfalls

1. **Treating commands and events as the same thing.**
   You name your event `WithdrawMoney` (a command name) instead of `MoneyWithdrawn` (a past-tense fact). Events describe what happened, not what was requested. A command can fail; an event is already true.
   *Fix:* All event names must be past-tense. If you find yourself writing `WithdrawMoney` as an event, stop and rename it `MoneyWithdrawn`.

2. **Storing too little in event payloads.**
   You record `MoneyWithdrawn { amount: 80.00 }` and later realize you need the merchant name or the category for a budgeting projection, but you cannot add it to historical events.
   *Fix:* Include all context available at the time the event occurs. It is far cheaper to store a few extra fields now than to realize later you are missing them forever. Treat event payloads as immutable public contracts.

3. **Skipping optimistic concurrency on the event store.**
   Two concurrent commands both load the aggregate at version 5, both produce events, and both succeed. Now the event stream has two conflicting events at version 6.
   *Fix:* Always pass the expected version when appending. The event store should reject the append if the current version does not match, causing the second command handler to retry.

4. **Not planning for projection failures.**
   A projection worker crashes mid-stream. When it restarts, it does not know where it left off, so it either replays from the beginning (creating duplicates in the read model) or starts at the current position (creating a gap).
   *Fix:* Projection workers must track their position (the last event version they successfully processed) in a durable, transactional manner — ideally in the same database as the read model, so the position update and the read model update happen atomically.

5. **Using Event Sourcing as an audit log bolt-on to a CRUD system.**
   You keep the `accounts` table as the source of truth and also write events to a separate log. Now you have two sources of truth and they drift.
   *Fix:* If you are doing Event Sourcing, the event store is the *only* source of truth for that aggregate. Remove the CRUD table or make it a projection. Do not run both in parallel as co-equal truths.

6. **Replaying in production against the live event store.**
   You have a bug in a projection and trigger a full replay during business hours. The event store is hammered, projection lag grows, and queries against the stale read model mislead users.
   *Fix:* Run projection rebuilds against a separate read replica of the event store, and point the new projection at a separate staging read database. Swap over once the rebuild is complete and verified.

7. **Ignoring eventual consistency in the UX.**
   A user deposits money, the command succeeds, and they immediately see the old balance in the dashboard — because the `AccountSummaryProjection` has not yet processed the `MoneyDeposited` event.
   *Fix:* Use optimistic UI updates (show the new balance the moment the command is confirmed), or add a read-your-own-writes mechanism (query the event store directly for the current aggregate after a write), or communicate clearly to users that dashboards refresh on a delay.

8. **Adopting Event Sourcing for a simple domain.**
   Your application is a blog platform. Posts are created, edited, published, and deleted. Nothing about this domain benefits from a full event history.
   *Fix:* Use CRUD. Add an `updated_at` column. Move on. Event Sourcing is not a universal upgrade.

---

## Terms Used

- **CQRS (Command/Query Responsibility Segregation):** The architectural pattern of separating the code path for state-changing operations (commands) from the code path for data retrieval (queries), often using separate models for each.

- **Command:** An intent to change state. A command can be rejected if it fails validation. Named in the imperative: `OpenAccount`, `DepositMoney`.

- **Query:** A request for data that does not change state. Handled by the read side against read models.

- **Event:** An immutable record of something that happened in the past. Named in the past tense: `AccountOpened`, `MoneyDeposited`. In Event Sourcing, events are the primary artifact persisted to the event store.

- **Event Sourcing:** The persistence strategy of storing a sequence of immutable events as the primary source of truth for an aggregate, deriving current state by replaying those events.

- **Event Store:** The append-only database that persists domain events. Provides append (with optimistic concurrency) and load-by-stream operations, and usually a subscription mechanism for projections.

- **Aggregate:** A cluster of domain objects with a single identity, treated as a consistency boundary. In Event Sourcing, each aggregate has its own event stream.

- **Stream:** The ordered sequence of all events for a single aggregate instance (e.g., all events for account `acc-1001`).

- **Version / Sequence Number:** A monotonically increasing integer assigned to each event within a stream, used for ordering and optimistic concurrency checks.

- **Optimistic Concurrency:** A conflict-prevention strategy where an append operation includes the expected current version. If the actual version differs (another writer has already appended), the operation fails and the caller must retry.

- **Apply (method):** The pure function on an aggregate that takes an event and updates the aggregate's in-memory state. Contains no business logic or validation — only state mutation.

- **Replay:** The process of loading all events for a stream (or for all streams) and processing them through an apply function or projection handler to reconstruct current state or build a view.

- **Projection:** A function that processes a stream of events and produces a derived view (read model). May handle a single aggregate type or aggregate across all event types.

- **Read Model:** A denormalized, query-optimized data structure maintained by a projection. Can be a database table, a Redis hash, an Elasticsearch index, or anything else suited to the query.

- **Materialized View:** A precomputed, stored result of a query, kept up to date as new events arrive. The read model produced by a projection is a materialized view.

- **Snapshot:** A periodically-saved serialization of an aggregate's current computed state, used to avoid replaying the full event history on load. The aggregate is loaded from the snapshot and only events after the snapshot's version are replayed.

- **Projection Worker:** The background process (or service) that subscribes to the event stream and updates read models as new events arrive.

- **Projection Lag:** The delay between an event being appended to the event store and the projection worker processing it to update the read model. The source of eventual consistency.

- **Eventual Consistency:** The guarantee that, given no new writes, all read models will *eventually* reflect the latest state — but may be stale for some window of time after a write.

- **Upcasting:** The practice of transforming old-format events into a current format during deserialization, so that aggregate `apply()` methods only need to handle the current schema.

- **Temporal Query:** A query for the state of an aggregate at a specific past point in time, answered by replaying events up to that timestamp.

- **Audit Trail:** The complete, immutable record of all changes to an aggregate, provided naturally by the event store in an event-sourced system.

---

## Going Deeper

### Before you move to L10

To genuinely own this rung, work through at least two of these:

- **Build a minimal event store** from scratch using a relational database (PostgreSQL or SQLite). Implement the append-with-version-check operation and the load-stream operation. Connect it to a simple aggregate (a shopping cart is perfect). Do not use a framework — build the machinery yourself once so you know how it works.

- **Build a projection and break it.** Create a projection that reads from your event store and maintains a read model. Then simulate a failure mid-replay. Implement position tracking in the same transaction as the read model update. Verify that the projection is idempotent (replaying the same event twice produces the same result).

- **Introduce a schema change.** Modify one of your events — rename a field or add a required field. Write an upcast that transforms old events into the new format. Replay the entire history and confirm the aggregate loads correctly.

- **Explore EventStoreDB** (a purpose-built open-source event store). Pay particular attention to persistent subscriptions and how projection catch-up and live-streaming subscriptions work. Compare the primitives it provides to the ones you built by hand.

- **Read Greg Young's "CQRS Documents"** — the original canonical exposition of these patterns by the person who named and popularized them. They are freely available online and have aged well.

- **Study how projections handle idempotency.** What happens if your projection worker processes the same event twice (due to a restart)? Design your read model updates to be idempotent: applying the same event twice produces the same outcome as applying it once.

### Bridge to L10

You have now catalogued eight major architectural styles, from the layered monolith through serverless and into the sophisticated territory of CQRS and Event Sourcing. Each style solves specific problems and carries specific costs. You know what they are, when to reach for each, and what the migration paths between them look like.

But real systems do not sit neatly inside one box. A production system might be a modular monolith at its core, with a handful of microservices extracted for scaling hotspots, an event-driven integration bus tying them together, and one critical subdomain using CQRS with Event Sourcing for audit requirements. The art is in composing these styles deliberately, migrating incrementally without breaking what works, and evolving the architecture as the product grows.

That is the final rung: **composing, evolving, and migrating between styles** — how experienced architects think about mixing patterns, how they plan incremental migrations (strangler fig, anti-corruption layers, parallel runs), and how they recognize when the current architecture has become the bottleneck that is holding the product back. L10 is where the individual rungs become a coherent toolkit.
