# Concepts — The Route Up Frontend to Fullstack

> You already manipulate the data model on the frontend — you reshape it in components, cache it, mutate it optimistically. What you haven't done is derive it, defend it, and trace it all the way down to a table row and back. This ladder is ten whole-system design reps that build exactly that: data modeling as the spine, and the end-to-end chain — component to handler to query to table to response to render — narrated in full, every single time.

Six concept clusters, ten lessons, one system apiece — escalating from a single table you can hold in your head to a live multi-tenant migration under traffic. Each lesson shows a wrong model first, because modeling intuition comes from contrast, not from being handed the right answer.

## Entities and Identity

**Handle:** `one table, done properly`

Before you can model two things and how they relate, you have to know what makes *one* thing a well-formed entity: an identity that doesn't change out from under you, types the database will actually enforce, and constraints that make specific bugs impossible rather than merely unlikely. L01 works this in isolation — a single `Task` entity, deliberately too small to hide behind — and uses that smallness to walk the whole chain, start to finish, for the first time. L02 adds the second entity and, with it, the idea that "ownership" is not a UI convenience you add later; it's a modeling decision — a foreign key — that everything downstream (queries, permissions, cascades) depends on getting right from the start.

Built by: [L01](./lessons/L01-one-table-and-the-whole-chain.md), [L02](./lessons/L02-ownership-and-one-to-many.md)

## Relationships Are Nouns

**Handle:** `the join table is an entity`

The one-to-many foreign key from L02 is the easy case. The moment a relationship is many-to-many, frontend instinct reaches for an array of ids — and that instinct is the bug. L03 pushes on exactly that: two many-to-many relationships in the same system, one of which is a pure link and stays that way, and one of which grows a `role` and a `joined_at` the instant the product needs "when did Dana join and what can she do" — proof that a join table is not bookkeeping, it's a noun waiting to be named.

Built by: [L03](./lessons/L03-many-to-many-is-an-entity.md)

## Rules, Lifecycle, and Access

**Handle:** `making illegal states impossible`

Two of the most common shapes a frontend engineer reaches for — a pile of booleans for status, a `role` column for permission — both fall apart under exactly the same kind of pressure: real concurrency and real product nuance. L04 replaces booleans with an explicit state machine and shows the database, not the service layer, as the only place that can stop two concurrent requests from double-booking the same room. L05 replaces a global role with a resolvable, per-resource permission model, and lands the point that hiding a button in React is UX, not authorization — the check has to live where the query is built.

Built by: [L04](./lessons/L04-state-machines-and-illegal-states.md), [L05](./lessons/L05-identity-and-permission-shape.md)

## Time and Truth

**Handle:** `systems that remember`

Every schema so far stores only the present. L06 is the pivot lesson: the moment a product needs to answer "who changed this, and when" or "undo that," the shape of every table it touches changes — append-only event logs instead of mutable audit columns, and an honest accounting of what a soft delete actually costs you in every query you already wrote. This is also where the guide teaches restraint: naming event sourcing, then saying plainly that this product doesn't need it.

Built by: [L06](./lessons/L06-time-history-and-append-only.md)

## Shaping for Reads and Async Seams

**Handle:** `buying speed, paying explicitly`

The first cluster where the textbook-normalized model is the *correct* model and still the *wrong* answer, because it's too slow at real scale. L07 takes a social feed's join-and-count query from beautiful to unusable and replaces it with deliberate, owned duplication — a counter column, a read model — where every duplicated fact names its owner, its sync path, and its staleness window. L08 does the same move on the write side: moving checkout work off the request path doesn't just add a queue, it adds new lifecycle states (`payment_state` distinct from `fulfillment_state`), an idempotency contract, and a frontend that now has to render "we don't know yet" as a real, modeled state.

Built by: [L07](./lessons/L07-read-models-and-denormalization.md), [L08](./lessons/L08-async-work-changes-the-model.md)

## Shared and Evolving Systems

**Handle:** `many writers, many tenants, live change`

The synthesis cluster. L09 is the first system with genuinely concurrent writers to the *same* row — a kanban board — where ordering, conflict, and "what did I miss while disconnected" become modeling problems, not just transport problems, solved with version columns, fractional ranks, and a monotonic sequence. L10 closes the guide by retrofitting tenant isolation into that same kind of system while it's live and has customers — the hardest ordinary thing you'll model — and then distills every lesson before it into a repeatable method for facing any blank page.

Built by: [L09](./lessons/L09-realtime-and-shared-mutable-state.md), [L10](./lessons/L10-tenancy-evolution-and-the-blank-page.md)

## The ladder

1. [L01 — One Table, One Trip: The Shape of a Single Entity](./lessons/L01-one-table-and-the-whole-chain.md) — Design a personal task tracker end to end, so the whole chain — component to handler to query to table and back — shows up in one piece before anything gets complicated.
2. [L02 — Who Owns This Row? One-to-Many and the Ownership Spine](./lessons/L02-ownership-and-one-to-many.md) — Build a notes-and-folders app and learn that the foreign key is the spine that makes every later query, permission check, and delete safe.
3. [L03 — The Join Table Is a Noun: Many-to-Many and Its Hidden Attributes](./lessons/L03-many-to-many-is-an-entity.md) — Model a team project tool's memberships and tags side by side, and learn the tell for when a many-to-many is secretly a third entity.
4. [L04 — Booleans Lie: Modeling State, Transitions, and Overlap](./lessons/L04-state-machines-and-illegal-states.md) — Design a room-booking system and replace status booleans with a real state machine, then stop double-booking with a database constraint instead of a race-prone check.
5. [L05 — Identity Is a Model: Users, Membership, and Where Permission Lives](./lessons/L05-identity-and-permission-shape.md) — Share documents by team and role, and learn why a role column on the user is the single most common modeling mistake in B2B products.
6. [L06 — The Past Is Data: Events, Audit, and Why Deletes Are a Lie](./lessons/L06-time-history-and-append-only.md) — Add an activity feed and audit trail to the document workspace, and learn what it actually costs a schema to remember.
7. [L07 — Shaping for the Read: Counters, Feeds, and the Cost of Fast](./lessons/L07-read-models-and-denormalization.md) — Build a social feed's timeline and like counts, and learn to buy read speed with explicit, owned duplication instead of hopeful caching.
8. [L08 — The Job Is a Row: When Async Work Rewrites Your Schema](./lessons/L08-async-work-changes-the-model.md) — Model a marketplace checkout and discover that moving work off the request path adds tables, states, and a new contract with the frontend, not just a queue.
9. [L09 — Many Writers, One Truth: Realtime and Shared Mutable State](./lessons/L09-realtime-and-shared-mutable-state.md) — Design a live collaborative kanban board where concurrent drags make ordering and conflict part of the data model, not just the transport.
10. [L10 — Tenancy, Migration, and the Blank Page Method](./lessons/L10-tenancy-evolution-and-the-blank-page.md) — Retrofit multi-tenant isolation into a live product without downtime, then close the guide with a repeatable method for facing any blank page.

## How to work a blank page

Every lesson in this guide runs the same order of operations. Internalize the order, not just the outputs — it's the actual answer to "how do I design a system," and it's the same order whether the system is a to-do list or a live migration.

1. **Requirements, stated vaguely, like real life.** A PM does not hand you a schema; they hand you a sentence like "let people keep a list of things to do." Your first job is translating fuzzy language into concrete nouns and verbs before you touch a table.
2. **Entities.** Pull the nouns out of the requirement. Be suspicious of any noun you can't name a real-world identity for, and be suspicious of any entity you were tempted to store as a blob or an array — that's usually a sign it's a table you haven't drawn yet.
3. **Relationships.** For every pair of entities, ask the cardinality question directly — one-to-many or many-to-many — and if it's many-to-many, ask whether the relationship itself could ever grow an attribute. If you can imagine a column on it, it's an entity, not a link.
4. **Constraints.** Decide what makes a row *valid* — NOT NULL, UNIQUE, CHECK, foreign keys, exclusion constraints — and for each one, name the specific bug it makes impossible. A constraint you can't justify with a bug story is decoration.
5. **Access patterns.** Before you write DDL, list the actual queries the product needs: what's fetched together, what's filtered by, what's sorted by, what's written concurrently. Model for how the data is read and written, not just for how it's described.
6. **Queries and indexes.** Write the real queries the access patterns demand, and index deliberately for the ones that will run often or run hot — not hopefully, not "just in case."
7. **The contract.** Decide what the API returns — the response shape, the error shape, what's safe to retry — as its own deliberate design, not a straight dump of the table.
8. **The flow.** Trace the whole chain out loud, one more time: component event, request, validation at the boundary, service logic, query, table, response, render or mutate. If you can't narrate every hop, you don't understand the system yet, no matter how clean the schema looks.
9. **What breaks, and what you'd change.** Every design has a scale, a concurrency level, or a compliance requirement that breaks it. Name it before someone else finds it, and say what you'd change — and just as important, what you'd leave alone because the failure mode hasn't arrived yet.

Framework, ORM, folder layout, and hosting are step ten, if they're a step at all. They're cheap to change later. Everything from step 2 through step 4 is not.

## How this relates to the rest of the corpus

This guide is connective tissue, not a foundation and not a third full ladder. It exists because the deep ladders below already teach their subjects well — this guide's job is to make sure you can walk from a fuzzy requirement into any one of them with the right vocabulary and the right instinct for what to model first, and then walk the whole chain back out to a rendered component.

- [../backend/_index.md](../backend/_index.md) — the ground-up companion: what a backend *is*, built from an empty server upward through APIs, persistence, auth, jobs, and architecture. Go there for first-principles depth on any single layer this guide moves through quickly.
- [../data-modeling/_index.md](../data-modeling/_index.md) — the deep ladder on modeling itself: normalization, access-pattern-driven design, denormalization as a deliberate trade, polymorphism, isolation levels, and zero-downtime migration. This guide's "wrong model first" reps are a rehearsal for the rigor that ladder goes on to formalize.
- [../system-design/_index.md](../system-design/_index.md) — the interview-style companion: box-and-arrow architecture, back-of-envelope capacity math, replication, partitioning, and sharding at a scale beyond what one team ships day to day. Go there once a system in this guide's L07-L10 range stops fitting on one database.

Each lesson's own "Going deeper" section routes into these three, plus the narrower ladders — postgresql, permissions-in-practice, authorization, caching, background-jobs, message-queues, websockets, query-optimization, database-migrations-schema-evolution, multi-tenancy, and more — at the exact point the lesson's system needs them.
