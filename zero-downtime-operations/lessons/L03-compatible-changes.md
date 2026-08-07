# Compatible Changes: Additive-Safe vs Breaking
> Every change you ship either lets old and new code keep talking, or it doesn't — and that one property is what you're actually deciding when you write a migration.

**Tier:** 3/10 - Compatible Changes | **Lesson handle:** `compatible-changes`

## Intuition

You already know the shape from the last lesson: expand, migrate, contract. Three deployable steps, never two changes at once. But that framework only works if you can answer one question correctly for every single change you make: is this thing I'm about to ship *additive-safe*, or is it *breaking*?

Get that classification wrong and the whole discipline collapses. You'll think you're doing a safe expand step, deploy it, and take down half your fleet anyway — because the "expand" itself broke something the old code depended on.

Here's the mental model. Picture your production system, mid-deploy, as a Venn diagram of two overlapping circles: the set of things old code assumes about the world, and the set of things new code assumes about the world. Additive-safe changes only ever *add* to the world — they never remove or repurpose something the other circle depends on. The overlap stays intact. Breaking changes shrink or shift one circle so it no longer covers what the other circle needs. That's the whole test. Not "is this a big change" or "does this touch the schema" — those are red herrings. The only question is: **does every version of code currently running still get what it expects?**

This lesson gives you the classification rules for three surfaces — schema, API, events — and then the harder skill underneath all of them: writing code that doesn't just tolerate a compatible change, but actively expects one. That's called a tolerant reader, and it's the difference between a fleet that survives a rolling deploy and one that doesn't.

## What's actually happening

Rung 1 established that a live system is never in one state — during any deploy, some fraction of requests are served by old code and some by new code, for anywhere from seconds to hours. Rung 2 gave you the three-beat shape for making changes safely across that window. This lesson is about the middle beat's precondition: before you can expand safely, you need to know which changes are actually expansions.

The core insight is that "additive" and "breaking" aren't properties of a change in isolation — they're properties of a change *relative to what currently-running code assumes*. A column drop is catastrophic if old code still selects it. The same drop is a no-op if you already migrated every reader away. Compatibility is contextual, and the context is: what's deployed right now, across every service, client, and consumer that touches this data.

Three surfaces, one classification rule each:

**Schema.** Additive-safe: adding a nullable column, adding a new table, adding an index (built non-locking/concurrently), adding a new enum value at the *end* if consumers do string matching rather than positional access, widening a column's type or precision. Breaking: dropping a column, renaming a column (this is secretly a drop + add — more on this in the worked example), narrowing a type, adding a NOT NULL constraint without a default on a populated table, adding a foreign key that existing rows would violate, reordering columns if anything reads positionally.

**API.** Additive-safe: adding a new optional field to a response, adding a new endpoint, adding a new optional request parameter with a sensible default when absent, adding a new value to an enum *if clients are required to have a default/unknown case* (a big "if" — see the misconception below). Breaking: removing a field, renaming a field, changing a field's type (string to int), making an optional field required, changing the meaning of an existing field, changing status codes or error shapes callers pattern-match on, tightening validation on an existing field.

**Events.** Same rules as API payloads, plus one that's unique to events: you cannot control who's still consuming last month's event schema from a durable queue or log. A breaking event change doesn't just risk the currently-running consumer — it risks every consumer that replays history, and every consumer that hasn't deployed yet but will read events produced today. Additive-safe: new optional fields, new event types nobody's required to handle. Breaking: removing a field a consumer parses, renaming a field, changing an event's routing key or topic if consumers key off it, changing field semantics (a field that used to mean "requested at" now means "processed at").

Notice the pattern across all three: additive changes add new information that absence doesn't break; breaking changes remove or repurpose information that presence was relied on. This is why "add a column, then in a separate deploy remove the old one" works — each half, alone, is classifiable, and only the breaking half needs the safety of contract-after-everyone's-migrated.

```mermaid
flowchart TD
    A["Change to schema / API / event"] --> B{"Does anything CURRENTLY\ndeployed depend on the old shape\nbeing absent, or the new shape\nbeing absent?"}
    B -->|"No one depends on absence either way"| C["Additive-safe:\nship anytime, in one step"]
    B -->|"Yes — some running code\nwould break"| D{"Can you make readers\ntolerant first?"}
    D -->|Yes| E["Ship tolerant reader,\nthen the change becomes\nadditive-safe"]
    D -->|No — must remove/repurpose\nsomething relied on| F["Breaking:\nneeds full expand-migrate-contract,\nnever a single-step deploy"]
```
**The whole classification question collapses to one check: does removing or renaming break someone who's already deployed?**

## The workflow (copy this)

Run this checklist on every change before you write the migration or the PR:

1. **List every consumer of the thing you're changing.** Not just "the API" — every service, background job, mobile client, analytics pipeline, and event consumer that reads this column/field/topic. If you don't know the full list, that's finding #1: you have a discoverability gap, not a safe change.
2. **For each consumer, ask: does it read positionally, by name, or does it assume a closed set of values?** Positional readers break on reordering. By-name readers break on rename/removal. Closed-set readers (`switch` with no default, non-nullable enum deserialization) break on new values being added — this is the trap most people miss.
3. **Classify the change**: additive-safe (nothing above breaks) or breaking (something above breaks).
4. **If additive-safe**: ship it as a single step. Add the column, add the field, add the event type. No coordination needed beyond normal review.
5. **If breaking**: do not ship it directly. Reframe it as expand-migrate-contract:
   - Expand: add the new shape alongside the old one (additive, ship now).
   - Migrate: move every consumer from old to new, one at a time, verifying each.
   - Contract: remove the old shape only after step 5's consumer list is empty of stragglers.
6. **Before shipping any additive step, write or verify a tolerant reader** on every consumer that will encounter data in both the old and new shape during the coexistence window. A tolerant reader: ignores unknown fields instead of erroring, treats a missing new field as "not yet migrated" rather than crashing, has a default/unknown branch for enums, and doesn't assume field order.
7. **Write down the coexistence window's failure mode**: what happens to a consumer that sees the new shape before it's deployed the code that understands it? If the answer is "it crashes" or "it silently corrupts," you're not additive-safe yet — go back to step 6.

## Produce the artifact

Take a real (or realistic) column and API field from something you're working on, and produce a **compatibility classification table**. This is the artifact you'd paste into a PR description or a migration RFC.

| Change | Surface | Classification | Why | If breaking, expand step |
|---|---|---|---|---|
| Add `users.display_name` (nullable) | Schema | Additive-safe | No reader currently expects its absence to be enforced; `SELECT *` readers get a new nullable field they can ignore | — |
| Rename `users.name` → `users.full_name` | Schema | Breaking | Every reader doing `SELECT name` or `row.name` breaks the instant new code queries a table without that column | Add `full_name` (expand), dual-write old+new (migrate), backfill, cut reads over, drop `name` (contract) |
| Add `status: "archived"` to a 3-value enum | API | Breaking *unless* every consumer has a default case | A `switch(status){case a: case b: case c:}` with no default throws or silently mis-renders on the new value | Ship tolerant readers with a default branch first (expand-the-reader), then add the value |
| Add `metadata` optional object to webhook payload | Event | Additive-safe | Consumers that don't reference `metadata` are unaffected; JSON deserializers ignore unknown keys by default in most stacks | — |
| Remove `legacy_id` from webhook payload | Event | Breaking | Any consumer parsing `legacy_id`, including ones that only replay history later, breaks | Stop populating it only after grepping every known + best-effort-discovered consumer, and only after a deprecation window |

Build this table for your own change before you write a single line of migration code. If a row's classification surprises you, that's the row to slow down on.

## Pitfalls

- **Treating "nullable column" as automatically safe.** It's safe for *reads*. It's not automatically safe for writes — if new code starts requiring it non-null before every writer has been upgraded, you've made the additive column secretly load-bearing too early.
- **Renaming and calling it "just a rename."** There is no atomic rename across a live schema and a live fleet. A rename is a drop plus an add wearing a trenchcoat; classify it as breaking, always.
- **Forgetting closed-set consumers when adding enum values.** This is the single most common "safe expand" that isn't. A new enum value is additive at the data layer and breaking at every non-tolerant reader.
- **Assuming "I updated all my services" covers events.** Durable queues and logs mean a message produced today may be read by a consumer deployed next month, or replayed from six months ago. Event compatibility has to hold across a much longer window than request/response API compatibility.
- **Confusing "backward compatible" with "forward compatible" and only checking one.** Backward-compatible means new code can read old data. Forward-compatible means old code can survive new data. During a rolling deploy you need *both directions* simultaneously, because both old and new code are live at once.
- **Skipping the consumer inventory because "it's just an internal field."** Internal fields get consumed by internal services you forgot existed — cron jobs, admin tools, that one analytics export nobody's touched since it was written. The classification is only as good as the consumer list underneath it.

> **Common misconception:** "Adding a new enum value is always additive, since I'm only adding, not removing anything." False — additive/breaking is about the *reader*, not the *writer*. If any consumer treats the enum as a closed set (a non-defaulted switch statement, a non-nullable typed deserialization, a database CHECK constraint enumerating fixed values), a new value is indistinguishable from a breaking change to that consumer. The fix isn't to avoid new enum values forever — it's to make every reader tolerant of unknown values *before* you introduce one, which is itself a small expand-migrate-contract on the reader.

## Terms used

- **Additive-safe change** — a change that only adds new capability or information; nothing currently deployed depends on its absence, so it can ship in a single step.
- **Breaking change** — a change that removes, renames, or repurposes something a currently-running consumer relies on; requires expand-migrate-contract instead of a single deploy.
- **Tolerant reader** — code written to ignore unknown fields, handle missing new fields gracefully, and default gracefully on unrecognized enum values, so it survives both old- and new-shape data during a coexistence window.
- **Closed-set consumer** — code that assumes a fixed, enumerable set of values (a switch with no default case, a non-nullable enum deserializer) and therefore breaks when a new value it doesn't recognize appears.
- **Backward compatibility** — new code can correctly read data or messages produced by old code.
- **Forward compatibility** — old code can survive (not necessarily fully understand) data or messages produced by new code, without crashing or corrupting state.
- **Coexistence window** — the span of time, from seconds to weeks, during which old and new code (or old and new data shapes) are both live in production simultaneously.
- **Consumer inventory** — the explicit, verified list of every service, job, client, and event subscriber that reads a given field, column, or message type, gathered before classifying a change.

## Going deeper

- Read your database engine's documentation on which DDL operations take locks vs. which run online/concurrently — this determines not just correctness but whether an "additive" schema change can still cause an outage through lock contention (previewed here, covered fully in the Schema Expand lesson).
- Look at how a JSON schema or protobuf definition in your own codebase marks fields optional vs. required, and check whether your deserializers actually enforce that distinction or silently coerce — this is the concrete mechanism behind "tolerant reader."
- If your stack has an API contract-testing tool (consumer-driven contract tests, schema-diff linting in CI), see whether it's configured to fail the build on breaking changes as classified in this lesson — that's the automatable half of the workflow above.
- Find one enum or closed-set type in your own codebase and trace every place it's consumed. Count how many of those call sites have a default/unknown branch. That number is your organization's actual exposure to the enum-value misconception above.

## Check yourself

1. Why is "does this feel like a small change" the wrong test for additive-safe vs. breaking?
2. A teammate proposes renaming a column directly with `ALTER TABLE ... RENAME COLUMN` in one deploy, arguing "the database does it atomically, so it's safe." What's wrong with this argument?
3. You're adding a fourth value to a three-value status enum returned by an API. Under what condition is this additive-safe, and under what condition is it breaking?
4. What's the difference between backward compatibility and forward compatibility, and why do you need both during a rolling deploy specifically?
5. Why does event-based compatibility need a longer safety window than request/response API compatibility?

<details><summary>Answers</summary>

1. "Feels small" measures the size of the diff, not whether any currently-deployed consumer depends on the old shape being present or absent. A one-line change (dropping a column) can be catastrophic; a large change (adding ten new optional fields) can be perfectly safe. The only valid test is the consumer-dependency check, not the size of the change.
2. The database-level atomicity of the rename is irrelevant to the fleet-level problem: the moment the rename completes, every already-running instance of old code that queries the old column name starts failing, and there is no way to make "old code" and "new column name" coexist without the intermediate expand step (add new column, dual-write/backfill, migrate readers, drop old column).
3. Additive-safe if every consumer of that enum has a default/unknown-value branch (open-world handling). Breaking if any consumer is a closed-set reader — a switch with no default, a non-nullable strict enum deserializer, a DB CHECK constraint — because that consumer will error or misbehave on a value it doesn't recognize.
4. Backward compatibility means new code can read data produced by old code; forward compatibility means old code can survive data produced by new code. During a rolling deploy both old and new code are live simultaneously, and data produced by either version can be read by either version, so you need both directions covered or some fraction of requests will fail depending on which version happens to touch which record.
5. Because durable queues/logs decouple production time from consumption time — a consumer might read a message the moment it's produced, or replay it from a backlog days or months later, or not be deployed yet when the message that will eventually flow to it is written. The compatibility window has to span not just "until everyone's redeployed" but "until every consumer, present and future replay, has stopped depending on the old shape."

</details>

## TL;DR

- Additive-safe vs. breaking is not about change size — it's about whether any currently-deployed consumer depends on the old shape being absent or the new shape being absent.
- Schema: adding nullable columns/tables/indexes is additive-safe; dropping, renaming, or narrowing is breaking. A rename is always a drop + add in disguise.
- API: new optional fields/endpoints are additive-safe; removing, renaming, retyping, or tightening validation on existing fields is breaking.
- Events: same rules as API, but the safety window is longer because durable queues mean future and replayed consumers matter, not just currently-running ones.
- The enum-value trap: adding a new value is additive at the data layer but breaking at any closed-set (non-defaulted) reader — check readers, not just writers.
- A tolerant reader ignores unknown fields, treats missing new fields as "not yet migrated," and defaults gracefully on unrecognized enum values — write these *before* the compatible change that needs them.
- You need both backward compatibility (new code reads old data) and forward compatibility (old code survives new data) simultaneously during any rolling deploy.
- Before classifying, build a real consumer inventory — services, jobs, mobile clients, analytics exports, event subscribers — because the classification is only as trustworthy as that list.
- Breaking changes aren't forbidden — they just require the full expand-migrate-contract shape instead of a single-step deploy.
