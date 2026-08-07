# Frontend to Fullstack — Modeling the Data and Wiring the Whole Chain

> Ten whole-system design reps that take you from a vague product requirement to a defensible data model, tracing the full path from a React click to a table row and back — the connective tissue between the backend ladders you already have.

Ten system-design reps that escalate. Each one hands you a vague product requirement, walks you from entities to schema to query path to API contract to what the component renders — showing a wrong model first so you can feel why the right one is right — and calls out plainly which decisions are expensive to reverse and which are cheap to change. TypeScript/Node examples with real SQL.

Companions: [data-modeling/](../data-modeling/_index.md) for modeling depth, [backend/](../backend/_index.md) for the ground-up topic ladder, [system-design/](../system-design/_index.md) for interview-scale distributed design.

- [Rubric — rate yourself 1-10](./rubric.md)
- [Concepts — the route up + how to work a blank page](./concepts.md)
- [Dictionary — every term](./dictionary.md)
- [High-level lesson — the whole guide in one sitting](./high-level-lesson.md)

## Lessons

1. [One Table, One Trip: The Shape of a Single Entity](./lessons/L01-one-table-and-the-whole-chain.md) — *A personal task tracker — keep a list of things to do, mark them done, filter them.* — Design the smallest possible system end to end, so you see the entire chain in one piece before anything gets complicated.
2. [Who Owns This Row? One-to-Many and the Ownership Spine](./lessons/L02-ownership-and-one-to-many.md) — *A shared notes app — notes live inside folders, folders belong to a person.* — The foreign key is not bookkeeping; it is the spine that makes every later query, permission check, and delete safe.
3. [The Join Table Is a Noun: Many-to-Many and Its Hidden Attributes](./lessons/L03-many-to-many-is-an-entity.md) — *A team project tool — projects have many members, members belong to many projects, and everything is taggable.* — Every many-to-many hides a third entity, and the moment it grows an attribute you find out whether you modeled it or faked it.
4. [Booleans Lie: Modeling State, Transitions, and Overlap](./lessons/L04-state-machines-and-illegal-states.md) — *A room-booking app — reserve a room for a time range, confirm it, cancel it.* — Status is not a flag, it is a state machine, and the database is where you make illegal states impossible.
5. [Identity Is a Model: Users, Membership, and Where Permission Lives](./lessons/L05-identity-and-permission-shape.md) — *A document workspace — people share docs, with viewers, editors, and owners.* — A role column on the user is the single most common modeling mistake in B2B products; here is what to build instead.
6. [The Past Is Data: Events, Audit, and Why Deletes Are a Lie](./lessons/L06-time-history-and-append-only.md) — *An activity feed and audit trail for the document workspace from the previous rep.* — Most schemas store only the present; this rep teaches you to model systems that remember, and what that costs.
7. [Shaping for the Read: Counters, Feeds, and the Cost of Fast](./lessons/L07-read-models-and-denormalization.md) — *A social feed — follow people, post, see a ranked timeline with like counts.* — The first rep where the correct normalized model is the wrong answer, and you learn to buy read speed with explicit, owned duplication.
8. [The Job Is a Row: When Async Work Rewrites Your Schema](./lessons/L08-async-work-changes-the-model.md) — *A marketplace checkout — place an order, charge a card, email a receipt, notify the seller.* — Moving work off the request path is not just an infrastructure decision; it adds tables, states, and a new contract with the frontend.
9. [Many Writers, One Truth: Realtime and Shared Mutable State](./lessons/L09-realtime-and-shared-mutable-state.md) — *A collaborative kanban board — several people drag cards between columns at once.* — The moment two people write the same row, ordering becomes part of your data model and last-write-wins becomes a bug you shipped.
10. [Tenancy, Migration, and the Blank Page Method](./lessons/L10-tenancy-evolution-and-the-blank-page.md) — *Turning the single-team product into a multi-tenant B2B tool — while it is live and has customers.* — The synthesis rep: retrofit tenancy into a running system, evolve the schema without downtime, and leave with a repeatable method for any blank page.
