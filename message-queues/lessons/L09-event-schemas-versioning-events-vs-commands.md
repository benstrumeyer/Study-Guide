# L09 — Event Schemas, Versioning, and Events vs Commands

> **The thing that kills these systems isn't infrastructure — it's schema rot**: a producer quietly changes the shape of a message and, one by one, every consumer that trusted that shape starts failing in ways that are hard to trace.

**Tier:** Expert  ·  **Lesson handle:** A v1 event schema plus three specified changes (one additive, one staged-breaking v2, a thin-vs-fat decision) and the registry compatibility rules for the stream.

---

## Intuition

Imagine you draft a legal contract and get thirty parties to sign it. The contract defines exactly what each party is entitled to and obligated to do. Now imagine you want to quietly rewrite one clause — change "payment in dollars" to "payment in euros," remove an obligation that some parties were relying on, or rename a party's title. You can't. Everyone signed the original. Any change has to go through a formal amendment process: you propose the new clause, you distribute it, you give all parties time to re-sign, and only after everyone has acknowledged the new version does the old one retire.

A message schema is that contract. The producer wrote it. Every consumer signed it the moment they deployed code that parsed the fields. The fact that the contract lives in a queue rather than a filing cabinet does not make it any less binding. The queue is patient — it will happily deliver the same malformed message to a consumer that still expects the old shape, forever, until someone notices that the consumer is dying.

What makes this especially treacherous is that the producer and its consumers almost never deploy at the same instant. In any reasonably large system, consumers are spread across teams, regions, and deployment schedules. The producer's engineer merges a change on Tuesday. Some consumers have updated by Wednesday. Others are still on the old version on Friday. A few are maintained by a team that is on vacation. The schema has to survive all of them simultaneously.

This lesson is about governing that contract layer. It covers the vocabulary you need (events vs commands, backward vs forward compatibility), the operational patterns you reach for (schema registries, additive evolution, staged breaking changes, thin vs fat events), and the governance habits that keep a system from accumulating technical debt in its message shapes.

---

## What's Actually Happening

### Events vs Commands: Two Different Intents

The word "message" is overloaded. Every queue tutorial uses it generically, but beneath the surface there are two fundamentally different kinds of messages, and confusing them corrupts the ownership and coupling model of your entire system.

**An event is a fact about the past.** Something happened, the system recorded it, and now it is broadcasting that fact for anyone who cares. `OrderPlaced`, `PaymentReceived`, `UserAccountCreated`, `InventoryLevelChanged` — all of these are events. They are named in the past tense because they describe something that has already occurred and cannot be un-occurred. The producer of an event has no idea who will consume it. It does not need to know. Its job is to record and publish the fact faithfully. Consumers opt in, subscribe, and react however they wish. If a new team wants to build a feature that reacts to `OrderPlaced`, they can subscribe to that stream without touching the order service at all. The producer is not involved. The coupling is inverted: consumers depend on the producer, but the producer does not depend on any consumer.

**A command is an instruction to do something.** `PlaceOrder`, `SendNotificationEmail`, `ProcessRefund` — these are commands. They are named in the imperative mood because they are asking a specific executor to take a specific action. Commands have an intended recipient. Sending a command to a queue is a way to make that delivery reliable and decoupled in time, but the intent is still directional: one sender, one intended processor. The sender implicitly knows something about the shape of the processor's capabilities. This is explicit coupling, and that is fine — but you should know that is what you have.

#### Why the Distinction Matters in Practice

When you correctly label something as an event, you get several properties for free. You can add a new consumer without modifying the producer. You can replay the event stream to rebuild a new read model. You can audit who reacted to what and when. The producer owns the event and its schema, but consumers are free agents.

When you mislabel a command as an event, you get something that looks decoupled on the surface but is actually tightly coupled in practice. Imagine an "event" called `UserCreated` that only ever has one consumer: the service that sends welcome emails. If the email service is down, nobody retries the "event" — they just miss the email. If the email team adds fields to their processing that the user service has to provide, the user service has to change. You have the operational overhead of a queue without the decoupling benefits of events. The fix is to name it what it is: a `SendWelcomeEmail` command, accept the explicit coupling, and design the retry / dead-letter behavior accordingly.

The practical test is this: **does the producer care who processes this message and whether they succeed?** If yes, it is a command. If the producer would be equally happy with zero consumers or ten, it is an event.

### Schema Evolution: The Problem

You cannot redeploy all consumers at once. This is not a failure of coordination; it is a law of distributed systems. Deployments take time. Some consumers are in different services, different regions, different teams. Some are lambda functions that are invoked from cached deployment packages. Some are embedded in mobile applications that users have not updated yet.

This means that at any point in time, the messages in your queue or log may be read by a mix of old and new consumer versions. If you change the schema carelessly, you will break some of them.

The four dangerous mutations:

1. **Removing a field** — any consumer that reads that field will either error or get a null/undefined where they expected a real value.
2. **Renaming a field** — from the consumer's perspective, the old field disappeared and an unknown new field appeared. Same as removing.
3. **Repurposing a field** — keeping the name but changing its meaning. A field called `status` that used to hold `["pending", "complete"]` and now holds `["queued", "processing", "done"]` looks compatible but is semantically broken. Consumers that mapped `"complete"` to business logic will never see it again.
4. **Changing a field's type or semantics** — a numeric ID field that becomes a string UUID, or a timestamp field that switches from epoch milliseconds to ISO 8601. Parsers will crash or silently misinterpret.

### The Additive-Only Rule

The safe direction of schema change is: **add new optional fields with sensible defaults; never touch existing fields.**

Old consumers reading a new message will simply ignore the fields they do not know about, as long as their parser is lenient enough to accept unknown fields. This is the standard behavior of well-designed serialization libraries. New consumers reading an old message will see the new field is absent and fall back to the default. Both directions work without any coordination.

This is not a suggestion. In a system with durable logs and long retention windows, old messages may be replayed months later. A consumer processing a replay must be able to handle messages written under any previous schema version. The additive-only rule is what makes that possible.

### Backward and Forward Compatibility

These terms are precise and worth defining carefully, because they are often used loosely.

**Backward compatibility** means a new schema can be read by old code. You write a new version of the schema; an old consumer that has not updated yet can still parse it without errors. This is the property that lets you update the producer before the consumers.

**Forward compatibility** means an old schema can be read by new code. You update a consumer with a new schema; it can still parse messages written under the old schema. This is the property that lets you update consumers before the producer.

In practice you want both, in every direction, because in a distributed system you cannot guarantee deployment order. The additive-only rule, combined with parsers that ignore unknown fields, gives you both. If you add a new optional field with a default, old readers ignore it (backward compatible). New readers expecting that field get the default when reading old messages (forward compatible).

The moment you remove or rename a field, you break forward compatibility for any consumer that expected the old field. The moment you change a field's type, you potentially break both.

### Schema Registries

A schema registry is a service that stores the canonical schemas for your streams and enforces compatibility rules at publish time. Before a producer can publish a message, it submits the schema to the registry. The registry checks whether the proposed schema is compatible with the current schema for that stream, according to a configured compatibility mode. If the check passes, the producer gets a schema ID it can embed in the message. If the check fails, the publish is rejected with an error before any consumer ever sees a broken message.

This is the key insight: **compatibility problems should be caught at the moment of publishing, not at the moment of consuming**. A consumer that crashes on a bad message is doing so far from the source of the error, often long after the producer deployed. A registry pushes that error back to the producer at deploy time, when it is cheapest to fix.

```
POST /compatibility/subjects/order.placed-value/versions/latest
Content-Type: application/vnd.schemaregistry.v1+json

{ "schema": "{...proposed order.placed.v1.1 schema...}" }

-> 200 OK { "is_compatible": true }
```
*The registry rejects an incompatible schema at publish time — before any consumer ever sees the bad message.*

Common serialization formats that registries work with include binary formats like Avro and Protocol Buffers, and text-based formats like JSON Schema. Each has different tradeoffs around schema expressiveness, encoding size, cross-language support, and how naturally they model schema evolution. The important point is not which format you choose but that you choose one and register it, so the compatibility contract is explicit and machine-enforced rather than implicit and honor-based.

Compatibility modes you configure per stream:

- **Backward** — new schema must be readable by the previous schema's consumers.
- **Forward** — new schema must be able to read messages written under the previous schema.
- **Full** — both directions; the safest setting for streams with many long-running consumers.
- **None** — no enforcement; appropriate only for streams under complete control of a single team with tight deployment coupling.

### Breaking Change Rollout: The Staged Migration

Occasionally an additive change is not enough. A field name is genuinely confusing. A type genuinely needs to change. A structural redesign is unavoidable. The answer is never a flag-day cut-over. It is a staged migration.

The pattern:

1. **Publish a new version of the schema** — call it `order.placed.v2`, leaving `order.placed.v1` intact. The new schema adds the new field or structure; the old schema remains exactly as it was.
2. **Enter the dual-publish window** — the producer publishes both `v1` and `v2` simultaneously for every event. Every consumer continues reading `v1` as before.
3. **Migrate consumers one by one** — teams update their consumers to read `v2`. They test. They deploy. This happens at each team's pace, not at one coordinated moment.
4. **Stop dual-publishing** — once all consumers have confirmed they are on `v2`, the producer stops publishing `v1`.
5. **Allow retention to clear old messages** — wait for the retention window to expire so no old `v1` messages remain in the log.
6. **Retire the v1 schema** — remove it from the registry and the producer's code.

This process takes days or weeks, not minutes. That is intentional. It is the cost of not breaking anyone.

```mermaid
sequenceDiagram
    participant Pr as order-service
    participant Reg as Schema Registry
    participant C1 as Consumer (still on v1)
    participant C2 as Consumer (migrated to v2)

    Pr->>Reg: register order.placed.v2
    loop dual-publish window
        Pr->>C1: publish v1 event
        Pr->>C2: publish v2 event
    end
    Note over C2: migrates at its own pace,<br/>no coordination with C1's schedule
    Pr->>Reg: confirm all consumers on v2
    Pr->>C2: stop publishing v1, v1 retired
```
*The dual-publish window decouples the producer's migration timeline from every consumer team's own schedule.*

The dual-publish window is the critical mechanism. It decouples the producer migration from the consumer migrations entirely. The producer can deploy on Tuesday; individual consumer teams can deploy over the following two weeks; no one's schedule is blocked by anyone else's.

### Thin Events vs Fat Events

When you design an event, you face a choice about how much information to include in the payload.

**A thin event** carries only a reference — typically an ID. `{ "event": "OrderPlaced", "order_id": "ord_8827" }`. Consumers who want the full order details must call back to the order service to fetch them. This keeps the event small and ensures consumers always get the current state of the resource. But it creates a coupling to your API: consumers need network access to the order service, and if the service is unavailable or the data has changed between event emission and fetch, consumers may get stale or missing data. Thin events also cause a thundering herd if a high-volume event triggers many consumers all simultaneously fetching the same resource.

**A fat event** carries the full payload at the time of the event. `{ "event": "OrderPlaced", "order_id": "ord_8827", "customer_id": "cust_441", "items": [...], "total": 89.99, "currency": "USD", ... }`. Consumers are self-contained — they can process the event without any additional network calls. But the payload is larger, and more importantly, it encodes a snapshot of your internal data model. If the order service restructures its internal representation of orders, that restructuring leaks into the event schema and all consumers feel it. Fat events also age: a consumer replaying a year-old event gets the state of the order at the moment it was placed, which may differ significantly from the current state.

There is no universally correct answer. The decision matrix:

- **Use thin events** when downstream processing frequently needs the current state, not the state at event time; when the referenced resource's data is large and rarely needed in full; when you have strict payload size constraints; or when consumers are under the same team boundary and can reliably call back.
- **Use fat events** when consumers must work even when the source service is unavailable; when you need point-in-time accuracy (the state at the moment of the event, not current state); when replay is a first-class use case; or when downstream consumers will never need to call back anyway.

Many systems settle on a middle ground: include the key fields that all consumers are likely to need, and omit internal model details. This requires deliberate thought about what "all consumers are likely to need" means, which brings us to governance.

### Event Ownership and Naming as Governance

Every event stream should have a single owning team. That team is responsible for the schema, the compatibility guarantees, and the migration process when the schema must change. Without a clear owner, schemas drift: multiple teams add fields in incompatible ways, no one removes deprecated fields because no one knows who uses them, and the schema becomes an archaeological dig of past decisions.

Naming is not cosmetic. `OrderPlaced` vs `OrderWasPlaced` vs `order_placed` vs `order-service.order.placed` are not just style choices. They encode semantics (past tense confirms event vs command), namespace (the owning service), and stream topology (the topic hierarchy). Establish a naming convention for your organization and treat deviations as breaking changes to your governance model.

---

## The Workflow (Copy This)

**Goal:** Govern a new or changed message from design through production without breaking any consumer.

1. **Classify: event or command?**
   Ask: does the producer care who processes this and whether they succeed? If yes, command — name it in the imperative (`ProcessRefund`), route it to one executor, design retry and DLQ behavior. If no, event — name it in the past tense (`RefundProcessed`), broadcast it, let consumers self-select.

2. **Draft the schema with evolution in mind.**
   For every field, ask: "Could this field ever change name, type, or disappear?" If yes, add a comment documenting that risk. Mark all new fields as optional. Provide explicit defaults for any field that a consumer might not find in older messages.

3. **Decide thin or fat.**
   Write down who the known consumers are and what they need. If they all need the full payload and the payload does not expose internal model internals, go fat. If consumers need current state or the payload would expose internals, go thin with the minimum identifying fields.

4. **Register the schema with a compatibility mode.**
   Submit to the registry before any code ships. Choose Full compatibility mode unless you have a specific reason not to. Treat a registry rejection as a build failure — do not bypass it.

5. **For additive changes:** add the new optional field with a default, update the registry, deploy the producer. Consumers pick up the new field at their own pace. No coordination required.

6. **For breaking changes:** assign a new version name to the stream (e.g., `order.placed.v2`). Set a dual-publish start date. Notify all consumer teams of the migration window and the deadline for the old version's retirement. Track consumer migration status. Do not retire `v1` until all consumers confirm migration.

7. **After the migration window:** stop dual-publishing. Allow the retention window to clear old messages. Archive the old schema in the registry (do not delete — keep it for audit). Remove the old publisher code.

---

## Produce the Artifact

Below is the artifact for this lesson: a v1 event schema, three specified changes applied in order, and the registry compatibility rules for the stream.

```
STREAM: order.placed
OWNER: order-service team
REGISTRY COMPATIBILITY MODE: FULL

──────────────────────────────────────────────────────────────────
SCHEMA v1  (registered; currently in production)
──────────────────────────────────────────────────────────────────
{
  "event":       "OrderPlaced",          # string, required
  "order_id":    "ord_8827",             # string, required — opaque ID
  "customer_id": "cust_441",             # string, required — opaque ID
  "total_cents": 8999,                   # integer, required — amount in cents
  "currency":    "USD",                  # string, required — ISO 4217
  "placed_at":   "2026-06-15T14:22:00Z"  # string, required — RFC 3339
}

──────────────────────────────────────────────────────────────────
CHANGE 1 — Additive: add optional discount field
──────────────────────────────────────────────────────────────────
Action: add one optional field; no existing fields touched.

New field:
  "discount_cents": 0   # integer, optional — defaults to 0 if absent

SCHEMA v1.1 (registered as additive update to v1):
{
  "event":          "OrderPlaced",
  "order_id":       "ord_8827",
  "customer_id":    "cust_441",
  "total_cents":    8999,
  "currency":       "USD",
  "placed_at":      "2026-06-15T14:22:00Z",
  "discount_cents": 0                        # NEW — optional, default 0
}

Registry check: PASS (Full compatibility — old readers ignore the new
field; new readers default to 0 on old messages).
No consumer coordination required. Producer deploys. Done.

──────────────────────────────────────────────────────────────────
CHANGE 2 — Staged breaking: rename "total_cents" -> "amount_cents"
           (old name was ambiguous; new name reflects post-discount total)
──────────────────────────────────────────────────────────────────
Why breaking: removing "total_cents" breaks any consumer that reads it.
Renaming in place would be equivalent to a remove + add, which breaks
Full compatibility. Registry would REJECT a v1.x schema that drops the field.

Rollout plan:

  Step A — Publish v2 schema alongside v1 (dual-publish begins):
  {
    "event":          "OrderPlaced",
    "order_id":       "ord_8827",
    "customer_id":    "cust_441",
    "total_cents":    8999,     # KEPT in v2 during migration window
    "amount_cents":   8999,     # NEW canonical name (same value)
    "currency":       "USD",
    "placed_at":      "2026-06-15T14:22:00Z",
    "discount_cents": 0
  }

  Step B — Consumer teams migrate from "total_cents" to "amount_cents"
           at their own pace. Migration window: 3 weeks.

  Step C — All consumers confirmed on v2. Producer stops publishing
           "total_cents". v2 final schema:
  {
    "event":          "OrderPlaced",
    "order_id":       "ord_8827",
    "customer_id":    "cust_441",
    "amount_cents":   8999,     # canonical; "total_cents" retired
    "currency":       "USD",
    "placed_at":      "2026-06-15T14:22:00Z",
    "discount_cents": 0
  }

  Step D — Wait for retention window to clear all v1/v1.1 messages.
           Archive v1 and v1.1 schemas in registry (read-only; not deleted).

Registry streams after migration:
  order.placed.v1   — archived; Full compatibility enforced on writes (no new writes)
  order.placed      — active v2; Full compatibility enforced on writes

──────────────────────────────────────────────────────────────────
CHANGE 3 — Thin vs fat decision: should we include full item list?
──────────────────────────────────────────────────────────────────
Proposed addition: include the full line-item array in the event.

Known consumers:
  - inventory-service: needs item SKUs and quantities to decrement stock
  - analytics-service: needs item categories and prices for revenue reporting
  - fraud-service: needs item count and total only (already in event)

Analysis:
  PRO fat (include items):
    - Inventory and analytics are self-contained; no callback to order-service needed.
    - Replay works correctly — item snapshot at order placement time is preserved.
    - Order-service is occasionally under high load; removing callbacks reduces coupling.

  CON fat (include items):
    - Items array exposes internal order-service line-item model (product_id, internal
      sku codes, warehouse routing hints) that consumers should not depend on.
    - Item list can be large (orders with 50+ items). Payload size rises substantially.
    - If item model changes internally, schema evolution burden increases.

DECISION: Partial fat — include the fields consumers demonstrably need,
exclude internal model fields.

Added to v2:
  "items": [
    {
      "sku":       "SKU-001",   # string — public-facing SKU only
      "quantity":  2,           # integer
      "unit_price_cents": 1999  # integer — price at time of placement
    }
  ]

Internal fields excluded: warehouse_routing_id, fulfillment_zone,
internal_product_ref. Those remain inside order-service.

Registry compatibility mode: FULL (unchanged).
This addition is additive — existing consumers ignore "items" if they
do not use it.

──────────────────────────────────────────────────────────────────
REGISTRY RULES FOR THIS STREAM (standing policy)
──────────────────────────────────────────────────────────────────
1. Compatibility mode: FULL on all active versions.
2. Every schema change requires a registry submission before any code ships.
3. Additive changes (new optional fields with defaults): single-version update, no consumer coordination.
4. Breaking changes (remove / rename / type change / meaning change): new stream version, dual-publish window minimum 2 weeks, all consumer teams notified before Step A.
5. No flag-day cutovers. No compatibility mode overrides without VP-level sign-off.
6. Archived schemas are read-only. They are never deleted (audit trail).
7. Event ownership: order-service team. Schema change PRs require order-service tech lead approval.
```

---

## Pitfalls

**Pitfall 1: Treating commands as events (or vice versa)**
The tell: your "event" is always consumed by exactly one downstream service, and the producer's behavior depends on whether that consumer succeeds. Or your "command" is broadcast to multiple subscribers who each do independent things with it.
Fix: rename and reroute. Events go to broadcast topics with multiple subscriber groups. Commands go to dedicated queues with one owning executor. The naming convention enforces the distinction: past tense for events, imperative for commands.

**Pitfall 2: Removing or repurposing a field**
The tell: a consumer starts throwing null pointer errors or silent wrong-answer bugs after a producer deploys. The field the consumer was reading is gone or now contains values the consumer's code never anticipated.
Fix: follow the additive-only rule. If removal is necessary, go through the staged migration process. Never repurpose a field — retire it and add a new one with a name that reflects the new meaning.

**Pitfall 3: The flag-day breaking change**
The tell: the producer team schedules a "schema migration" deploy and asks all consumer teams to deploy their updates within the same two-hour window on the same day. Teams are blocked on each other's schedules. Something goes wrong in one team's deployment; suddenly half the consumer fleet is on the new schema and half is on the old.
Fix: dual-publish makes flag-day cutovers unnecessary. The migration window should be measured in days or weeks, not hours. If your window is short, extend it.

**Pitfall 4: No registry, so breaking changes ship silently**
The tell: a consumer starts failing in production. Looking at the logs, the field it expected is simply absent. Looking at the producer's commit history, someone changed the schema three days ago with no announcement. No one was notified because there was no mechanism to notify them.
Fix: adopt a schema registry and treat a registry rejection as a hard build failure. The registry is the mechanism that makes implicit contracts explicit and machine-enforced.

**Pitfall 5: Fat events that leak the internal model**
The tell: a consumer team is writing code that depends on a field in the event that corresponds directly to an internal database column name in the producer's schema. When the producer team does an internal refactor (renaming a column, splitting a table), the event schema must change too — and now every consumer has to update.
Fix: design fat event payloads as a deliberate public API, not as a JSON serialization of your database model. Include only fields that represent concepts consumers legitimately need, named in domain terms, not implementation terms.

**Pitfall 6: Thin events causing stale or missing data fetches**
The tell: consumers process thin events by calling back to the source service. Under high load, the source service is slow or temporarily unavailable. Consumers fail or see data that has already been updated beyond the state it was in when the event was published.
Fix: recognize thin events as a coupling to an API and budget for it. Add circuit breakers on the fetch path. Consider whether point-in-time accuracy matters (if yes, include the relevant snapshot fields in the event). For high-fan-out streams, test the callback volume under realistic load.

---

## Terms Used

- **Event** — A message representing a fact about the past. Named in the past tense. The producer does not know or care who consumes it. Examples: `OrderPlaced`, `PaymentReceived`.

- **Command** — A message representing an instruction to perform an action. Named in the imperative. Directed at one specific executor. Examples: `PlaceOrder`, `SendNotificationEmail`.

- **Schema** — The formal definition of a message's structure: which fields exist, what types they have, which are required vs optional, and what they mean. The contract between producer and consumer.

- **Schema registry** — A service that stores canonical schemas for streams and enforces compatibility rules at publish time. Rejects schema changes that would break registered compatibility guarantees before any consumer sees a broken message.

- **Backward compatibility** — A new schema version can be read by consumers that were built against the previous version. Enables updating the producer before consumers.

- **Forward compatibility** — An old schema version can be read by consumers that were built against the new version. Enables updating consumers before the producer.

- **Additive change** — A schema change that only adds new optional fields with defaults. Compatible in both directions; requires no consumer coordination.

- **Breaking change** — A schema change that removes, renames, repurposes, or changes the type of an existing field. Requires a staged migration with a dual-publish window.

- **Schema evolution** — The process of changing a schema over time while maintaining compatibility with existing producers and consumers.

- **Versioning** — The practice of assigning explicit version identifiers to schemas so that producers and consumers can negotiate which version of a contract they are speaking.

- **Dual-publish** — Publishing a message to both the old and new version of a stream simultaneously during a migration window, allowing consumers to migrate at their own pace.

- **Thin event** — An event payload containing only identifying information (typically an ID), with consumers fetching full details from the source service on demand.

- **Fat event** — An event payload containing the full set of data needed by consumers, captured as a snapshot at the time of the event.

- **Event ownership** — The assignment of a single team as the responsible party for a stream's schema, compatibility guarantees, and migration coordination.

- **Serialization format** — The encoding scheme used to convert a structured message into bytes for transmission and storage. Common formats for event schemas include Avro, Protocol Buffers, and JSON Schema, each with different tradeoffs around expressiveness, size, and schema evolution support.

---

## Going Deeper

**Read:**
- Study the compatibility modes in your chosen registry carefully. The difference between Backward, Forward, Full, and None is not academic — the wrong mode will either let breaking changes through silently or block legitimate additive changes. Read your registry's documentation on how each mode evaluates a proposed schema against the previous version.
- Read about semantic versioning as applied to APIs. Event schemas are public APIs. The vocabulary of major/minor/patch changes maps cleanly onto breaking/additive/fix changes in schemas.

**Practice:**
- Take an existing event schema in your system (or invent a realistic one). Write down every field. For each field, ask: "Could this safely be removed by a new producer?" and "Could a new consumer safely add expectations about this field?" This exercise reveals hidden fragility.
- Design a breaking change migration for the same schema. Write out the dual-publish plan: the v2 schema, the migration window duration, how you will track consumer migration status, and the criteria for retiring v1.
- Audit one fat event in your system for internal model leakage. List the fields. Identify which ones represent internal implementation details vs domain concepts. Draft a trimmed version.

**Bridge to Rung 10:**
Rung 9 covered the contract layer in isolation — how individual schemas evolve safely. Rung 10 zooms out to the full system design: composing all these patterns (outbox, idempotent consumers, dead-letter queues, schema versioning) into a coherent architecture, and then honestly defending its most fundamental cost. That cost is eventual consistency — the acceptance that different parts of the system will have temporarily inconsistent views of the world, that there is no longer a single call stack you can follow from request to response, and that you must explain to stakeholders why a user might see stale data and what the recovery path looks like. The schema discipline you built in this lesson is a prerequisite: you cannot reason confidently about system-level eventual consistency if your message contracts are silently drifting under you.
