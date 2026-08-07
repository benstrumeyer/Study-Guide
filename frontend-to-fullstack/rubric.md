# Frontend to Fullstack — Modeling the Data and Wiring the Whole Chain: Self-Assessment Rubric

> Rate yourself by what you can **model, defend, and trace end to end** — not by which words you recognize.

## How to use this

You already have frontend concepts. You manipulate the data model in a component every day, you've done it in more than one language, and none of that is in question here. What this ladder measures is the other thing: whether you can start from a fuzzy product requirement, produce a schema you can defend against an alternative, and narrate the *entire* path a piece of state takes — from a click in a React component, through a request, a handler, validation, a service, a query, a table row, a response shape, and back into what the component renders — without a gap in the chain and without hand-waving.

Start at **Level 10** and read down. Stop at the first level where the descriptor and its checks feel true without hedging — no "I could probably," no "I've seen someone do that." That stopping point is not where you began, it's your **frontier**: the edge between what you can already defend on a whiteboard and what you're about to learn. Work the ladder's lessons from there, in order — each rep builds on the modeling instinct and the flow-tracing habit the one before it built.

Two abilities are the explicit spine of this rubric, and you'll see them named at every level:

1. **Modeling** — can you turn a vague requirement into entities, keys, relationships, and constraints, and can you say what a *plausible wrong model* would have cost you? (Every lesson in this guide shows you a wrong model first for exactly this reason.)
2. **The flow** — can you narrate, out loud, every hop between a user's click and a row in a table, and back, without skipping a layer or hand-waving the boundary where validation, authorization, or a transaction has to live?

Everything else — which ORM, which framework, which hosting provider — is downstream of these two and is comparatively cheap to change. This rubric does not reward knowing more vocabulary; it rewards being able to defend a schema and trace a chain under questioning.

For the concept clusters this rubric is built from — how the ten systems group into six clusters and what each one teaches — see [./concepts.md](./concepts.md). To start climbing right now, the on-ramp is [L01 — One Table, One Trip](./lessons/L01-one-table-and-the-whole-chain.md).

---

## Level 1 — Consumer

You call endpoints someone else designed and reshape their JSON in the client. If the API returns an awkward shape, you work around it in the component; you would not know where to file the complaint.

**You can honestly claim this level when:**
- You've written a `.map()` or a reshaping function specifically to work around a response shape you didn't like, without wondering whether the fix belonged in the schema or the query instead.
- Asked "where does this object's `id` come from," your honest answer is "wherever the backend put it" — not a table, not a key.

This is the default starting point named in the guide's own premise: frontend concepts, no sense yet of the flow or the model underneath them. If this is you, start at [L01](./lessons/L01-one-table-and-the-whole-chain.md).

## Level 2 — Reader of Schemas

You can read an existing schema and follow a foreign key, and you understand that the frontend object you hold came from a row somewhere — but you could not have produced the schema yourself.

**You can honestly claim this level when:**
- Handed the `folders`/`notes` DDL from [L02](./lessons/L02-ownership-and-one-to-many.md) cold, you can say which column is the foreign key, what `on delete cascade` will do to a folder's notes, and which query would 404 versus which would silently return someone else's data — but writing that DDL from the PM's one sentence, unprompted, is still a struggle.
- You can point at a `WHERE owner_id = $1` clause and explain what breaks if it's missing, even though you wouldn't have thought to add it yourself.

## Level 3 — First Draft

You can turn a clear requirement into tables with primary keys and foreign keys. You still model the domain as it is described rather than as it is queried, and constraints feel like optional decoration.

**You can honestly claim this level when:**
- Given the L01 task-tracker requirement, you produce a `tasks` table with real columns (not a JSON blob) and a primary key on your own — but your first draft skips `NOT NULL`, `CHECK`, and doesn't ask what a missing title should do.
- You can draw the L02 `notes`/`folders`/`users` relationship as boxes and arrows correctly, but your instinct is still to reach for a `folder_name` text column before someone points out the update anomaly.

## Level 4 — Constraint-Minded

You push rules into the database — `NOT NULL`, `UNIQUE`, `CHECK`, foreign keys — and you can articulate a specific bug each one prevents. You reliably spot many-to-many and give it a real join table.

**You can honestly claim this level when:**
- You've written the [L01 artifact](./lessons/L01-one-table-and-the-whole-chain.md) yourself: a `tasks` table with a surrogate key, a `status` `CHECK` constraint, a non-null `title` constraint, and `timestamptz` timestamps — and for each constraint you can name the exact bug it makes impossible, not just recite "it validates the data."
- Given the [L03](./lessons/L03-many-to-many-is-an-entity.md) project/member requirement, you reach for `project_members(project_id, user_id, role, joined_at)` with a composite primary key on your own, without being shown the array-column wrong model first.
- You can tell, for any pair of entities someone hands you, whether the relationship is one-to-many or many-to-many, and you know a many-to-many is a noun waiting to happen the moment it grows an attribute.

## Level 5 — Chain-Tracer

You can narrate the whole path from a component event to a table row and back without hand-waving, and you know where validation, authorization, and transaction boundaries belong in that chain.

**You can honestly claim this level when:**
- Given any lesson's system through [L05](./lessons/L05-identity-and-permission-shape.md), you can narrate, hop by hop and unprompted — component event, request, handler, validation, service, query, table, response DTO, render/mutate — the way each lesson's "The flow, end to end" section does, and say out loud which hop would produce a 400 versus a 404 versus a 500.
- You can explain, specifically, why hiding an Edit button in the component is not authorization, and where the real check has to live in the query.
- You've stopped writing `fetch()` calls that assume the happy path — you can point to the exact line in your own code where a rejected request gets turned into something the component can render.

## Level 6 — Workload-Driven

You model from the access pattern, not the noun list. You enumerate the queries a feature needs before writing DDL, you spot N+1 by reading code, and you index deliberately rather than hopefully.

**You can honestly claim this level when:**
- Before writing a single `CREATE TABLE`, you can list the actual queries a feature needs to answer — the discipline [L07](./lessons/L07-read-models-and-denormalization.md) forces on the social-feed system — and you let that list, not the requirement's noun list, shape the schema and its indexes.
- Reading someone else's service code, you can point at the loop that's about to issue N extra queries before it runs, the way [L02](./lessons/L02-ownership-and-one-to-many.md)'s folder-notes fetch does, and say what join or batched query replaces it.
- You've read an `EXPLAIN` output for a slow query you wrote and changed the query or the index because of what it said, not because of a guess.

## Level 7 — Trade Negotiator

You denormalize on purpose, naming the owner, sync path, and staleness window for every duplicated fact. You can defend your model against a plausible alternative and state what the alternative would have cost.

**You can honestly claim this level when:**
- You've worked through [L07](./lessons/L07-read-models-and-denormalization.md) and can defend a `like_count` column or a fan-out-on-write read model by naming, specifically, who updates it, in what transaction, and how stale it's allowed to get before that's a bug.
- For every wrong model shown across L01–L07, you can explain not just that it's wrong but what it would have cost in production — a lock-held-too-long request, a silent double-join, a race on a shared array — in your own words, not the lesson's.
- Handed a schema, you can propose a genuine alternative shape and argue both sides — which one you'd actually ship, and why — rather than defaulting to "more normalized is always better."

## Level 8 — Boundary Designer

You model lifecycles as state machines, put async work behind an outbox with idempotent consumers, and treat identity and permission as schema concerns. You know which decisions are expensive to reverse and spend your rigor there.

**You can honestly claim this level when:**
- Given the room-booking requirement from [L04](./lessons/L04-state-machines-and-illegal-states.md), your first instinct is a `status` column with a checked vocabulary and an overlap exclusion constraint — not three booleans — and you can explain why the exclusion constraint beats a check-then-insert in the service layer under concurrency.
- You've worked through the checkout system in [L08](./lessons/L08-async-work-changes-the-model.md) and can explain, unprompted, why an idempotency key and a transactional outbox exist — and what breaks the moment you fire a queue job inside a transaction instead.
- For any system in the guide, you can sort its decisions into "expensive to reverse" (schema shape, identity, the API contract, the consistency boundary) and "cheap to change" (framework, folder layout, library choice) and you spend your design time on the first pile, not the second.

## Level 9 — Evolver

You change a live model under traffic with expand-contract, backfills, shadow reads, and a rollback beside every step. You retrofit tenancy without leaks and design contracts a future team can extend without a rewrite.

**You can honestly claim this level when:**
- You've walked the [L10](./lessons/L10-tenancy-evolution-and-the-blank-page.md) migration runbook — nullable column, throttled backfill, dual-write, shadow-read, flag-gated cutover, `NOT NULL`, contract — and can explain what a big-bang `ALTER TABLE ... NOT NULL` would have locked and for how long.
- You can name the exact leak that a `tenant_id` on only the top-level tables produces, and why row-level security is the backstop for the join someone will eventually forget.
- You've reasoned through deriving `tenant_id` from the authenticated session rather than a header or query param, and can describe the attack that the header version enables.

## Level 10 — Owner

Handed a blank page and an ambiguous requirement, you derive the model, defend it against alternatives with concrete costs, wire the whole chain, and operate it in production — and you consistently choose the simplest design that meets the real requirement.

**You can honestly claim this level when:**
- Given a product requirement as vague as any PM line in this guide, you run the blank-page method from [L10](./lessons/L10-tenancy-evolution-and-the-blank-page.md) yourself — enumerate the reads and writes, name the entities, find the aggregate boundaries, pick identity, make illegal states unrepresentable, choose the framework last — without needing the checklist in front of you.
- You can hold an entire system's chain in your head at once — component, request, handler, validation, service, query, schema, response, render — and answer a question about any single hop without losing the others.
- You default to the simplest model that satisfies the actual access pattern, and when someone proposes more (event sourcing, a service split, a cache layer) you can say plainly whether this product needs it yet, the way [L06](./lessons/L06-time-history-and-append-only.md) says no to event sourcing for an audit trail that doesn't need it.

---

*This rubric is built from the ten systems in [./concepts.md](./concepts.md); if a level's language is unfamiliar, that's the lesson to read next. Start climbing at [L01 — One Table, One Trip](./lessons/L01-one-table-and-the-whole-chain.md).*
