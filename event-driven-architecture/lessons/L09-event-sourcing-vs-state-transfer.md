# Event Sourcing vs Event-Carried State Transfer
> Notification says "something happened, go look"; state transfer says "here's everything you need"; event sourcing says "the happenings ARE the database" — each step buys autonomy and pays in consistency.

**Tier:** 9/10 - Two Ways to Share State | **Lesson handle:** `event-sourcing-vs-state-transfer`

## Intuition

You've spent eight rungs learning how to move facts between services safely — reliably, in order (within limits), without duplication, with a place for failures to go, and with a pattern for chaining local transactions into a saga. All of that machinery answers *how do I get a fact from A to B without losing or corrupting it*. This rung asks a different question: once B has the fact, **what does B actually keep, and where does the truth live?**

There are three answers, and they form a spectrum, not a menu of unrelated options.

At one end: **event notification**. The event is thin — "order 123 changed" — and it carries almost no data. Any consumer that cares has to call back to the source service to find out what actually changed. This is what rung 1 called an event as a fact about the past, kept deliberately skeletal.

In the middle: **event-carried state transfer (ECST)**. The event is fat — it carries the data the consumer needs (`order 123, status: shipped, address: {...}, items: [...]`) — and the consumer stores its own local copy. No callback needed. The consumer built itself a read-only replica by listening to a stream of facts.

At the far end: **event sourcing**. The event stream isn't a notification mechanism *about* state that lives somewhere else — the event stream *is* the state. There is no separate "current row" that the events describe; the current row, if it exists at all, is a cache you can throw away and rebuild by replaying the log from the beginning.

These three are not competing patterns you pick one of forever. They're points on an axis of "how much does the consumer trust and depend on the producer being reachable, versus how much consistency risk does the consumer accept by keeping its own copy." Moving right on that axis buys autonomy. It also spends consistency, storage, and — at the far end — a genuinely different way of writing your application. Most systems should stop well before the far end. This lesson is about knowing where you are on that axis, and why.

## What's actually happening

**Event notification is the cheapest and most consistent of the three, because there's only one copy of the truth.** The producer owns the data; the event just says "check now." Any consumer that acts on the event reads fresh from the producer's API, so it can never be looking at stale data — at the cost of a synchronous dependency at read time. If the producer is down, consumers that need details are stuck, even though the async event itself arrived fine. You've decoupled the *write* path but re-coupled the *read* path. This is often the right trade for low-volume, low-latency-tolerant consumers who don't want to own a replica.

**Event-carried state transfer trades that synchronous read dependency for a local, always-available replica — and pays for it in staleness and duplicated storage.** The consumer subscribes to a stream of fat events and materializes its own copy of whatever slice of the producer's data it needs — often called a **read model** or **projection**. Once built, the consumer can serve reads with zero calls to the producer, at any latency it wants, even if the producer is completely offline. The cost: the replica is only as fresh as the last event it processed. There's a lag, and during that lag the consumer's copy can disagree with the producer's live state. This is a straightforward instance of **eventual consistency** — a term you should already recognize from the ordering and idempotency rungs, now showing up in the shape of "your read model versus the source of truth" instead of "your database versus another database."

ECST also means the event schema has become a bigger contract. A thin notification event barely changes shape over time. A fat state-transfer event carries most of the producer's domain model on the wire — which is exactly the problem rung 10 exists to manage. For now, just notice: the fatter the event, the more surface area you've committed to as a public contract.

**Event sourcing is a different claim entirely: not "replicate the state," but "there is no other state — the log is the only source of truth."** In a normal system, you write to a table, and maybe *also* emit an event describing the write (that's the outbox pattern from rung 5 — event as a side effect of a state change). In event sourcing, you don't store the current state directly at all. You store an append-only sequence of domain events — `AccountOpened`, `FundsDeposited`, `FundsWithdrawn` — and the "current balance" is not a stored fact, it's a **computed** fact: fold every event for that account, in order, and the balance falls out. This computation is usually called **rehydration** — reconstructing an aggregate's current state by replaying its full event history from the log.

This inverts the normal relationship between state and audit trail. In a conventional system, the current row is primary and the event (if you keep one) is a byproduct — an afterthought, sometimes lossy, sometimes just an audit log nobody trusts. In event sourcing, the event history is primary, and the current row — if you materialize one at all — is a derived cache, disposable and rebuildable. Delete every materialized "current state" table in an event-sourced system and you've lost nothing except query convenience; the truth is intact in the log. Delete the event log and you've lost everything, no matter how many current-state tables survive.

**Why would anyone want this?** A few real reasons, not hand-waving:
- **Perfect audit trail, by construction, not by discipline.** You don't have to remember to log changes — the "log" *is* the storage mechanism. Every state the system was ever in is reconstructable.
- **Temporal queries become natural.** "What was this account's balance on March 3rd?" is just "replay events up to March 3rd" — a query that's awkward-to-impossible against a system that only keeps current state.
- **New read models for free, after the fact.** If a new requirement shows up — "we now need a report we never anticipated" — you can build a brand-new projection by replaying the *existing* history, without having tracked that requirement from day one. A state-transfer consumer built today only has data from today forward; an event-sourced system can answer with history it never explicitly planned to keep for that purpose.
- **It matches domains that are naturally event-shaped.** Financial ledgers, inventory movements, order lifecycles — domains where "what happened, in what order" is closer to the actual business reality than "what is true right now."

**And the honest costs, because this is the part marketing material skips:**
- **Evolving an immutable history is genuinely hard.** You can never edit the past — `AccountOpened` events from five years ago are still being folded today, in their original shape, forever. If your understanding of the domain changes (a field was wrong, a rule was different back then), you can't just migrate a table. You need upcasting (transforming old event shapes into new ones at read time) or versioned event types, and both add real, permanent complexity that a conventional CRUD table doesn't carry.
- **Replay time grows with history.** Rehydrating an aggregate with ten events is instant. Rehydrating one with ten million events is not — which is why real event-sourced systems almost always add **snapshots**: a periodically saved "state as of event N," so rehydration means "load the nearest snapshot, then replay only the events after it," not "replay everything since the beginning of time."
- **Ad-hoc queries are painful.** "Give me every account with a balance over $10,000" is a trivial `SELECT` against a current-state table. Against a pure event log, it means rehydrating every single aggregate. This is why event-sourced systems almost always pair the log with a projection (a materialized read model) for querying — which means you've reintroduced ECST-style eventual consistency *inside* your own system, between the log and its projections.
- **It's a bigger commitment than it looks.** Once your write model is "append events, don't overwrite rows," that decision is structural. Retrofitting event sourcing onto an existing CRUD system, or backing out of it later, is a rewrite, not a config change.

**The judgment call this rung is actually testing:** most systems should not reach for event sourcing. It solves a specific set of problems (audit, temporal query, arbitrary future projections) that most domains don't have, at a cost (immutable-history evolution, replay complexity, harder ad-hoc queries) that most domains can't afford to carry for a benefit they don't need. Event-carried state transfer — fat events, local replicas, eventual consistency — solves the far more common problem ("I want to read this data without calling you every time") at a much lower cost. Reach for event sourcing when the *domain itself* is fundamentally about a sequence of things happening (ledgers, audit-critical systems, domains where "what was true when" is a first-class business question) — not because event logs sound more architecturally sophisticated than a table.

```mermaid
flowchart TD
    A["Consumer needs data\nfrom another service"] --> B{"Can it tolerate\na live call at read time?"}
    B -- "Yes, reads are rare\nor latency-tolerant" --> C["Event Notification\n(thin event, callback to producer)"]
    B -- "No, needs its own\nalways-available copy" --> D{"Is the domain itself\nfundamentally a history\n(ledger, audit, temporal queries)?"}
    D -- "No — just needs\ncurrent state locally" --> E["Event-Carried State Transfer\n(fat event, local read model,\neventually consistent)"]
    D -- "Yes — 'what happened when'\nIS the business question" --> F["Event Sourcing\n(log is the truth,\nstate is a fold over events)"]
```
**Three answers to "how does a consumer learn state," ordered by how much autonomy they buy and how much consistency/complexity they cost.**

**Projections tie ECST and event sourcing back together.** In both patterns, a "read model" is a materialized, queryable view built by folding a stream of events into a queryable shape. The difference is only *what* the stream represents: in ECST, the stream is a copy of someone else's already-current state (the source of truth is elsewhere, mutable, and the events are just how it gets replicated). In event sourcing, the stream *is* the source of truth (nothing else is more authoritative), and the projection is a derived cache of it. Same mechanical pattern — fold events into a table for fast reads — different ontological status of the events themselves.

## The workflow (copy this)

When you're deciding how a consumer should learn and hold state from another service:

1. **Ask whether the consumer needs its own copy at all.** If reads are rare, latency-tolerant, and the producer is reliably reachable, event notification (thin event + callback) is simpler and keeps you at a single source of truth. Don't build a replica you don't need.
2. **If a local copy is needed, default to event-carried state transfer.** Design the fat event's schema as the contract it is. Build a projection/read model that folds the event stream into whatever shape the consumer's queries need. Accept and document the eventual-consistency lag.
3. **Ask the event-sourcing question separately and skeptically: is "what happened, in what order" the actual business truth for this domain** — not merely "would an audit trail be nice"? Ledgers, inventory movements, and domains with real temporal-query or replay-from-scratch requirements qualify. "It would be neat to have full history" does not, by itself.
4. **If event sourcing is warranted, plan for its costs up front, not as an afterthought:** a snapshot strategy for rehydration performance, an upcasting/versioning strategy for evolving event shapes, and at least one projection for the ad-hoc queries the raw log can't answer efficiently.
5. **Never conflate "we emit an event when we write" (rung 5's outbox) with "we ARE event-sourced."** Emitting an event alongside a state change is a notification/transfer concern. Only call it event sourcing if the event log, not a table, is the actual source of truth that state is rebuilt from.

## Produce the artifact

Take one piece of shared state in a system you know (or a plausible one — e.g., "a `Shipment` whose status other services need to know"). Write out:

- Which of the three patterns (notification, ECST, event sourcing) fits it best, and one sentence on why.
- If you chose ECST: sketch the fat event's fields, and name the projection/read model a consumer would build from it.
- If you chose event sourcing: name three or four domain events that make up its full history (e.g., `ShipmentCreated`, `ShipmentDispatched`, `ShipmentDelivered`), and describe in one sentence how "current status" would be computed by folding them.
- One sentence stating the consistency cost you're accepting (a callback dependency, a replication lag, or a rebuild-from-log cost) — every choice here has one; name yours explicitly.

## Pitfalls

- **Reaching for event sourcing because it sounds more rigorous, not because the domain needs it.** Most systems that adopt it end up fighting the immutable-history-evolution problem for a benefit (perfect audit trail) they never actually use.
- **Building an ECST replica and forgetting it's eventually consistent.** Code that reads the local projection and assumes it's as fresh as a live call to the producer will occasionally be wrong, and "occasionally" becomes "at the worst moment" at scale.
- **Treating a fat ECST event's schema casually, as if it were a thin notification event.** A fat event is a bigger public contract; changing its shape breaks every consumer holding a replica built from the old shape. This is rung 10's problem showing up early if you're not paying attention here.
- **Skipping snapshots in an event-sourced system "until it's a problem."** Rehydration time grows with event count silently, then becomes a production incident the day an aggregate crosses whatever threshold makes replay too slow.
- **Confusing "we publish an event after every write" (a notification or outbox pattern) with "we are event sourced."** These are different claims about where the truth lives. The first is compatible with a normal CRUD table being the source of truth; the second says there is no other source of truth.
- **Under-planning for event-shape evolution in an event-sourced system.** Because old events can never be rewritten, a schema mistake made early lives forever in the log. Get the upcasting/versioning strategy in place before you have millions of old-shape events depending on it.
- **Using event sourcing's log as your only query surface.** Ad-hoc analytical queries against raw event streams are a performance and complexity trap; pair the log with at least one projection for querying.

## Terms used

- **Event notification** — a thin event that signals "something changed"; consumers call back to the producer for details. Single source of truth, synchronous read dependency.
- **Event-carried state transfer (ECST)** — a fat event that carries the data consumers need; consumers materialize and keep their own local replica. No read-time dependency on the producer; eventually consistent.
- **Event sourcing** — a pattern where the append-only event log is the sole source of truth; current state (if materialized at all) is a derived, disposable cache computed by replaying events.
- **Rehydration** — reconstructing an aggregate's current state by replaying its full (or snapshot-plus-recent) event history.
- **Snapshot** — a periodically saved "state as of event N," used to bound rehydration time by replaying only events after the snapshot instead of from the beginning.
- **Projection / read model** — a materialized, queryable view built by folding a stream of events (ECST or event-sourced) into a shape suited to a consumer's queries.
- **Upcasting** — transforming an old-shape event into a newer shape at read/replay time, so evolving event schemas don't require rewriting immutable history.
- **Eventual consistency** — the property that a replica (an ECST local copy, or an event-sourced projection) will converge to match its source given enough time with no new writes, but may lag behind it at any given instant.

## Going deeper

- Kleppmann, *Designing Data-Intensive Applications*, ch. 11 — covers event sourcing and CQRS directly, including the "log as source of truth, state as derived view" framing used throughout this lesson, and the honest tradeoffs of keeping only an event log.
- Richardson, *Microservices Patterns* — treats event-carried state transfer as a first-class pattern alongside event sourcing, and is a good source for concrete projection/read-model examples in a microservices context.
- Martin Fowler's writing on event sourcing (widely cited, not exclusive to any one book) is a common secondary reference for the snapshot and rehydration mechanics described above.

## Check yourself

1. What is the actual difference in claim between event-carried state transfer and event sourcing — not "fat event vs thin event," but what each says about where the truth lives?
<details><summary>Answer</summary>ECST says the producer's own state is still the source of truth, and the fat event is just how a replica of it gets copied to consumers. Event sourcing says there is no separate source of truth elsewhere — the event log itself is the truth, and any "current state" table is a derived, rebuildable cache of it.</details>

2. Why does event notification avoid the eventual-consistency problem that ECST and event sourcing both have, and what does it pay for that?
<details><summary>Answer</summary>Event notification never stores a local copy — it always reads fresh from the producer at the moment it's needed, so there's no replica to go stale. It pays for this by creating a synchronous read-time dependency on the producer being reachable, which ECST and event sourcing avoid by keeping local, independently-available copies.</details>

3. Why do event-sourced systems need snapshots, and what specifically do snapshots fix?
<details><summary>Answer</summary>Rehydrating an aggregate means replaying its full event history, and replay time grows with the number of events. A snapshot is a periodically saved "state as of event N" so rehydration only has to replay events after the snapshot, bounding replay time instead of letting it grow unboundedly with history.</details>

4. Why is evolving an event schema harder in an event-sourced system than changing a column in a conventional table?
<details><summary>Answer</summary>A conventional table's rows can be migrated — you can rewrite existing data to match a new schema. An event-sourced system's history is immutable by design; old events in the log can never be rewritten, so a schema change requires upcasting old-shape events at replay time or explicit versioning, rather than a one-time migration.</details>

5. Given a domain that just needs "let other services know my current state without them calling me every time," which of the three patterns fits, and why is event sourcing usually the wrong reach for that requirement?
<details><summary>Answer</summary>Event-carried state transfer fits — a fat event and a local replica solve exactly that problem at a moderate cost (eventual consistency, a bigger schema contract). Event sourcing is usually the wrong reach because it answers a different question ("is the sequence of what-happened-when itself the business truth?") and imposes costs — immutable-history evolution, replay/snapshot complexity, harder ad-hoc queries — that aren't justified by a requirement that's really just "give consumers a fresh local copy of current state."</details>

## TL;DR

Three patterns sit on one axis: event notification (thin event, callback to producer, single source of truth, synchronous read dependency), event-carried state transfer (fat event, local replica, eventually consistent, no read-time dependency), and event sourcing (the log itself is the only source of truth; current state is a disposable fold over events, rehydrated via replay and bounded with snapshots). Moving right buys autonomy and pays in consistency and complexity — event sourcing especially, since its immutable history can never be rewritten, only upcast. Most systems should stop at event-carried state transfer; reach for event sourcing only when the domain's actual business truth is "what happened, in what order," not because a log sounds more rigorous than a table.
