# Schema Evolution and Architect Judgment
> An event schema is an API you published to strangers you can't see and can't redeploy — evolve it like a public contract, and only reach for events when the decoupling is worth signing that contract.

**Tier:** 10/10 - Contracts and Judgment | **Lesson handle:** `schema-evolution-and-judgment`

## Intuition

Every lesson before this one assumed the event's *shape* was fixed and asked how to move it safely — exactly-once, ordering, idempotency, sagas. This lesson asks a different question: what happens when the shape itself needs to change, and when should you have used events at all?

Think about the difference between changing a function signature and changing a public HTTP API. If you rename a parameter in a private helper function, you `grep`, fix every call site, run the build, done — the compiler is your safety net and every caller is visible to you in the same repo. If you rename a field in a public REST API that mobile apps three App Store releases behind are still calling, you can't just fix every call site. You don't know who's calling. You can't force them to upgrade. You have to keep the old field working, or version the endpoint, or accept that some fraction of callers break.

An event schema is the second case, except worse — there's usually no version pinned in a URL path, no request/response cycle where a caller immediately notices breakage. A consumer team deploys a new version of their service six weeks from now, points it at a topic you've been publishing to for two years, and it either works or it silently drops fields, throws deserialization exceptions, or worse, misinterprets a repurposed field and corrupts data. You will not be in the room when that happens. This is why schema evolution deserves its own rung: it's the idempotent-consumer problem (design for the version you can't see) applied to the *shape* of the message instead of its *delivery*.

The second half of this lesson is different in kind. Rungs 1–9 taught you how to build event-driven systems correctly. This rung asks whether you should have built one. Architect judgment here isn't a technique — it's the discipline of running a design through a checklist of known event-driven failure modes before you commit to the pattern, and the willingness to say "a synchronous call is the correct answer here" when a queue would just be latency with extra steps.

## What's actually happening

**Compatibility is defined by who deploys when, not by what changed.** There are three standard compatibility modes, and they only make sense once you fix the deployment order they're solving for:

- **Backward compatibility**: a consumer running the *new* schema can read data written with the *old* schema. This is what lets you upgrade consumers before producers finish rolling out — the new consumer code must tolerate old-shaped messages still in flight.
- **Forward compatibility**: a consumer running the *old* schema can read data written with the *new* schema. This is what lets you upgrade producers before every consumer has caught up — old consumer code must tolerate new-shaped messages without crashing.
- **Full compatibility**: both hold. This is the target for any topic with consumers you don't control the release schedule of, which in a real event-driven system is almost every topic.

Because producers and consumers deploy independently and you cannot force a global stop-the-world cutover, at any moment on a live topic there is a mix of old-schema and new-schema messages, and a mix of old-code and new-code consumers reading them. The compatibility mode isn't a nice-to-have property — it's the thing that determines whether that mixed period is safe or a live incident.

**Safe changes vs unsafe changes.** Mapped onto that framework, changes fall into three buckets:

- **Always safe (additive):** adding a new *optional* field with a default. Old consumers ignore the field they don't know about (this is why forward-compat requires consumers to ignore unknown fields rather than reject them). New consumers reading old messages get the default.
- **Usually safe with care:** removing a field that was already optional and unused, or widening a type (int32 → int64). Requires checking no consumer actually reads that field, and that the type widening doesn't overflow anything downstream.
- **Breaking, full stop:** renaming a field, changing a field's meaning while keeping its name, changing a required field's type, removing a field consumers still read, or repurposing an enum value. These require either a coordinated migration or a new schema version — never a silent edit to the existing one.

The failure mode to internalize: JSON with no enforced schema will happily let you make a breaking change with zero compile-time or even runtime signal — the producer ships, the field is gone, and the first sign of trouble is a consumer NPE or, worse, a silent misread that pollutes a database. This is the whole argument for a **schema registry**: a service (Confluent Schema Registry is the canonical example, used with Avro or Protobuf) that stores every version of every topic's schema and enforces a compatibility rule *at publish time* — a producer that tries to push a breaking change gets rejected before the message ever reaches a consumer. It moves the failure from "discovered in production weeks later" to "rejected at deploy time." The registry doesn't make evolution free; it makes unsafe evolution loud instead of silent.

**The expand-migrate-contract sequence.** When a change genuinely can't be additive — you need to rename a field, split one field into two, or change a fundamental type — you don't do it in one step. You do it in three, each one independently safe and independently deployable:

1. **Expand**: add the new field/shape alongside the old one. Producer writes both. Nothing consuming the old field breaks; nothing depends on the new field yet.
2. **Migrate**: consumers switch to reading the new field, at their own pace, on their own release schedule. During this window some consumers read old, some read new — both are being written, so both work.
3. **Contract**: once telemetry (or an explicit deprecation deadline) confirms no consumer reads the old field anymore, the producer stops writing it and the field is retired.

This is the same shape as an expand-contract database migration (add column → backfill and dual-write → switch reads → drop old column) for exactly the same reason: you can't atomically flip every reader and writer of a shared resource at once, so you widen the contract, let consumers migrate on their own schedule, then narrow it back down once nobody's watching the old shape.

**Versioning strategy is the fallback for changes that aren't expand-migrate-contract-able at all** — a genuine semantic break in what the event means, not just its shape. Options, roughly in order of how much they cost the ecosystem:
- New field with sensible default (cheapest — this is just "additive").
- **Upcasting**: the consuming layer (or a transformation step before it) knows how to translate an old-version event into the current shape on read, so business logic only ever sees one shape. Pushes the versioning cost into a thin translation layer instead of scattering `if (version == 1)` checks through domain code.
- **New topic per breaking version** (`orders.v1`, `orders.v2`): the nuclear option — full isolation, but now you're running parallel infrastructure, dual-publishing during migration, and eventually deprecating a whole topic, which is a bigger lift than deprecating a field.

**The review checklist — the four classic defects.** When judging someone else's event-driven design (or your own, six months from now), these are the recurring ways these systems break, each one a callback to an earlier rung:

| Defect | What it looks like | Which rung explains why it matters |
|---|---|---|
| Hidden dual-write | Service writes to its DB, then separately publishes an event — two systems, no atomicity, and a crash between them loses or duplicates data | Rung 5 (outbox) |
| Non-idempotent handler | Consumer logic assumes each message arrives exactly once; a redelivery double-charges, double-ships, or double-counts | Rung 3 & 4 (delivery guarantees, idempotent consumer) |
| Cross-partition ordering assumption | Code assumes event A always precedes event B, but they land in different partitions with no ordering guarantee between them | Rung 6 (ordering limits) |
| Compensation gap | A saga's pivot step or a late step in the chain has no defined compensating action, so a failure partway through leaves the system in a state nothing can undo | Rung 8 (sagas) |

A design review that doesn't check for these four is checking style, not correctness.

**The architect's veto: when NOT to use events.** This is the least technical and most senior judgment call in the entire ladder. Events buy you decoupling — producers and consumers don't need to know about each other, don't need to be up at the same time, don't need to agree on a synchronous protocol. But that decoupling isn't free: it costs you the ability to get an immediate answer, it costs you eventual (not immediate) consistency, and — as this whole lesson has shown — it costs you a permanent schema-contract obligation to consumers you can't see. Reach for events when:

- Multiple, evolving-independently consumers genuinely need the same fact, and none of them needs an instant answer back.
- The producer shouldn't be blocked or fail because a consumer is down.
- The workflow is inherently a sequence of independent steps across service boundaries (this is the saga case).

Reach for a synchronous call — or don't split the service at all, and use a shared database or an in-process function call — when:

- There's exactly one caller and one callee, and the caller needs the answer *now* to proceed (e.g., "is this payment authorized" gating a checkout button).
- The two pieces of logic always change together and are owned by the same team — that's not a service boundary, that's an over-eager refactor wearing a service boundary's clothes.
- You'd be introducing eventual consistency, a schema contract, and DLQ/retry machinery to solve a problem a function call already solves correctly and more simply.

The failure mode on this side is subtler than a technical bug: it's an architecture that's "correctly" event-driven — good schemas, idempotent consumers, clean sagas — for a problem that never needed decoupling in the first place, paying complexity tax for autonomy nobody asked for.

```mermaid
flowchart TD
    A["Change needed to<br/>a published event schema"] --> B{"Additive only?<br/>(new optional field,<br/>widen a type)"}
    B -- yes --> C["Ship it.<br/>Old consumers ignore new field;<br/>new consumers get defaults."]
    B -- no --> D{"Registry allows it under<br/>current compatibility mode?"}
    D -- no, rejected --> E["Expand: add new field/shape<br/>alongside the old, dual-write"]
    E --> F["Migrate: consumers move to<br/>new shape on their own schedule"]
    F --> G["Contract: drop old field once<br/>telemetry shows nobody reads it"]
    D -- semantic break,<br/>not just shape --> H["Version it:<br/>upcast on read, or new topic<br/>(orders.v1 -> orders.v2)"]
```
**A schema change is either additive (ship it), structural (expand-migrate-contract), or semantic (version it) — never a silent in-place edit.**

> **Common misconception:** "We use JSON, so schema evolution isn't really our problem — there's no schema to evolve." JSON's lack of an enforced schema doesn't remove the contract, it just removes your ability to detect when you've broken it. The consumers still have implicit expectations about which fields exist and what they mean; you've just traded a compile-time or registry-time error for a production incident.

## The workflow (copy this)

When you're about to change an event schema, or reviewing someone else's proposal to:

1. **Classify the change.** Is it purely additive (new optional field, widened type)? If yes, ship it — it's backward and forward compatible by construction. If it renames, removes a read field, or changes meaning, it's structural or semantic — go to step 2.
2. **Check compatibility mode against actual deploy order.** Ask: which side (producer or consumer) is guaranteed to deploy first in practice? If you can't guarantee an order — assume you can't, because independent teams deploy independently — you need full compatibility, which means both backward and forward have to hold during the transition.
3. **If it's structural, run expand-migrate-contract.** Add the new field/shape without removing the old one. Ship. Let consumers migrate individually. Only after confirming (via consumer logs, metrics, or a deprecation deadline with explicit sign-off) that nothing reads the old field, remove it in a separate, later change.
4. **If it's semantic (the meaning changed, not just the shape), version it.** Prefer upcasting at a translation boundary over scattering version checks through business logic; reserve a whole new topic for changes too large to translate cleanly.
5. **Gate it through a registry if you have one, or a manual review if you don't.** The registry check ("does this pass backward/forward/full compatibility against the last N versions?") should run in CI before the producer's new version can ship, not be discovered by a consumer crashing.
6. **Before finalizing any event-driven design (new or changed), run the four-defect checklist**: hidden dual-write, non-idempotent handler, cross-partition ordering assumption, compensation gap. Each is a one-sentence check against a specific piece of the design, not a deep audit.
7. **Ask the veto question first, honestly**: does this boundary need decoupling, or does it need an answer right now from exactly one place? If the latter, don't build the event path — call the function or the endpoint.

## Produce the artifact

Take a real (or realistic) event schema you'd publish from a service you know — pick something concrete, e.g. `OrderPlaced` or `UserEmailChanged`. Write a one-page **schema evolution note** covering:

1. The current schema (list the fields, types, and which are required vs optional).
2. One additive change you can foresee needing (a new optional field) — confirm in one sentence why it's safe under both backward and forward compatibility.
3. One structural change you can foresee needing (a rename or field split) — walk it through expand/migrate/contract as three concrete, separately-shippable steps, each with what "done" looks like for that step.
4. One semantic change that would require a version bump — state whether you'd upcast or spin a new topic, and why.
5. Run your own design against the four-defect checklist and note, honestly, whether any apply.
6. Answer the veto question for this specific event in one paragraph: is this event pulling its weight, or would a synchronous call have been simpler and just as correct?

This artifact is the actual deliverable an architect produces before signing off on a schema change in review — it's meant to be short enough to write in fifteen minutes and complete enough that a reviewer trusts the change.

## Pitfalls

- **Treating "we haven't broken anything yet" as proof the schema is safe.** Compatibility bugs surface only when the old-code/new-data or new-code/old-data combination actually occurs in production, which can be weeks after the schema change ships, during a slow consumer rollout you don't control.
- **Skipping the contract step of expand-migrate-contract.** Teams add the new field, migrate most consumers, and then never come back to remove the old one — five years later nobody remembers why both fields exist or which is authoritative, and a new hire picks the wrong one.
- **Assuming a schema registry's compatibility check is a substitute for the migration discipline**, not a supplement to it. The registry will happily let you add an optional field — it won't tell you that three consumers still silently depend on the field you're about to remove after "contract."
- **Renaming a field and calling it "just a naming cleanup."** From the consumer's perspective a rename is a removal plus an addition — both the breaking parts of a change, at once, with none of the safety of either.
- **Using events reflexively because the codebase is "microservices" and events are the house style**, without asking whether this particular interaction needs decoupling. This is the veto failure mode: technically correct event-driven code solving a problem a function call would have solved with less machinery and no eventual consistency.
- **Deploying a schema change without knowing your own consumer list.** If you can't answer "who reads this topic today," you cannot responsibly judge whether a change is safe — go find out before you ship.

## Terms used

- **Backward compatibility** — new consumer code can correctly read old-schema data.
- **Forward compatibility** — old consumer code can correctly read new-schema data (typically requires ignoring unknown fields).
- **Full compatibility** — both backward and forward hold simultaneously.
- **Schema registry** — a service (e.g., Confluent Schema Registry) that stores versioned schemas per topic and enforces a compatibility rule at publish time.
- **Expand-migrate-contract** — a three-phase evolution pattern: add the new shape alongside the old, let consumers migrate at their own pace, then remove the old shape once unused.
- **Upcasting** — translating an old-version event into the current shape at read time, so downstream logic only ever handles one shape.
- **Topic versioning** — publishing breaking changes to a new topic (`orders.v2`) rather than mutating the existing one.
- **Dual-write** — writing to two systems (e.g., a database and a message broker) without atomicity between them; a classic hidden defect (Rung 5).
- **Pivot step / compensation gap** — a saga step with no defined compensating (undo) action, leaving a partial failure unrecoverable (Rung 8).
- **Architect's veto** — the judgment call to reject an event-driven design for an interaction that doesn't actually need decoupling.

## Going deeper

- Kleppmann, *Designing Data-Intensive Applications*, ch. 4 ("Encoding and Evolution") for the general theory of backward/forward compatibility that this lesson applies specifically to event topics, and ch. 11 for how it interacts with log-based systems.
- Richardson, *Microservices Patterns*, for the broader architectural judgment of when a service boundary — and therefore an event contract — is warranted at all.
- Confluent's documentation on Schema Registry compatibility modes (BACKWARD, FORWARD, FULL, and their transitive variants) is the concrete, vendor-specific version of the abstract rules in this lesson — worth reading once you're actually configuring a registry, not before.

## Check yourself

1. Why does "backward compatible" specifically mean new code reading old data, and not the other way around? What deployment order does it protect?

<details><summary>Answer</summary>
Backward compatibility protects the case where consumers upgrade before producers finish rolling out — the old schema is still being written by some producers, so new consumer code must be able to read old-shaped data. It's named from the consumer's perspective: it's compatible with data from the past ("backward" in time).
</details>

2. You need to rename a field from `customerId` to `buyerId` on a widely-consumed topic. Why can't you just make this change in one deploy?

<details><summary>Answer</summary>
A rename is simultaneously a removal (breaks anyone reading the old field name) and an addition (does nothing for anyone until they read the new name) — there's no single deploy that's safe for both old and new consumers at once, since you don't control when each consumer team redeploys. It has to go through expand (write both fields) → migrate (consumers switch to the new field on their own schedule) → contract (drop the old field once nothing reads it).
</details>

3. A schema registry rejects your producer's new schema version. What is it actually checking, and why is that check running at publish time rather than being left to fail at the consumer?

<details><summary>Answer</summary>
It's checking whether the new schema maintains the compatibility mode configured for that topic (backward/forward/full) against prior versions. It runs at publish time so an unsafe change is caught before any consumer ever sees it, turning a would-be production incident (discovered by a crashing or silently-corrupting consumer weeks later) into a deploy-time rejection.
</details>

4. Name the four classic event-driven design defects from the review checklist, and which earlier rung each one comes from.

<details><summary>Answer</summary>
Hidden dual-write (Rung 5, outbox); non-idempotent handler (Rungs 3–4, delivery guarantees / idempotent consumer); cross-partition ordering assumption (Rung 6, ordering limits); compensation gap (Rung 8, sagas).
</details>

5. Give an example of an interaction where the "architect's veto" applies — where events would be the wrong choice even though the codebase is otherwise event-driven.

<details><summary>Answer</summary>
Any single-caller, single-callee interaction where the caller needs an immediate answer to proceed — e.g., a checkout flow calling "authorize this payment" and needing a yes/no before it can show the confirmation screen. Publishing an event and waiting for an eventual response would add latency, eventual consistency, and a schema contract to a problem a direct synchronous call already solves correctly.
</details>

## TL;DR

An event schema is a contract with consumers you can't see and can't force to redeploy — treat every change as either purely additive (safe, ship it), structural (needs expand-migrate-contract: add the new shape, let consumers migrate at their own pace, then remove the old shape), or semantic (needs a version, via upcasting or a new topic). A schema registry makes unsafe changes fail loudly at publish time instead of silently in production. Before signing off on any event-driven design, run it against the four classic defects — hidden dual-write, non-idempotent handler, cross-partition ordering assumption, compensation gap — each a callback to an earlier rung. And the judgment call underneath all of it: events buy decoupling at the cost of eventual consistency and a permanent schema obligation, so reserve them for interactions that actually need that decoupling, and veto them — in favor of a plain synchronous call — when they don't.
