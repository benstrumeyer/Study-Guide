# Frontend to Fullstack: Tools

> The staff engineer's instrument panel for modeling data and wiring the whole chain — the handful of instruments that turn "this feels wrong" into "here is the exact hop where truth breaks, and here is the number that proves it."

This guide's domain doesn't have a CLI you install. Its instruments are the ones that let you *see* a system you're designing before it exists, and *see through* one that's misbehaving after it ships: the diagram that forces every entity into the open, the query plan that tells you what a `SELECT` will really cost, the constraint that makes a bug unstorable, and the log line that follows one click all the way down to a row and back. A frontend engineer already owns half of these (the browser, the network tab) and has never been handed the other half. This is the other half.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **ER diagram** (mermaid `erDiagram`) | "What are the entities, and what's the cardinality between them?" | At the blank page — before a single line of DDL, step 2–3 of the method in [concepts.md](./concepts.md). |
| **Sequence diagram / chain trace** (mermaid `sequenceDiagram`) | "Does every hop from click to row and back actually exist, and who owns each one?" | When a design *looks* clean but you haven't yet narrated it out loud. |
| **`EXPLAIN` / `EXPLAIN ANALYZE`** | "What will this query actually cost, and *why* — which operation is expensive?" | Before shipping any query that will run hot; the instant any query is slow. |
| **The ORM / query log** | "What SQL is my code *really* emitting, and how many statements per request?" | Whenever the query count per request is suspicious — the N+1 smell. |
| **Boundary schema validation** (a validator like Zod, or an explicit DTO mapper) | "Is the data crossing this seam actually the shape I promised?" | At every trust boundary — request coming in, response going out. |
| **Database constraints** (`NOT NULL`, `UNIQUE`, `CHECK`, foreign keys, exclusion constraints) | "Which illegal states are *literally impossible* to store?" | At modeling time — the cheapest bug is the one the database refuses to write. |
| **`psql` / a SQL console** | "What does the table actually say, right now, independent of my app?" | When the render and the row disagree and you must find which one is lying. |
| **Structured logs + a correlation id** | "Where along the chain did *this specific* request go wrong?" | In production, where there is no debugger and no breakpoint. |

## Core tools, deeply

### `EXPLAIN ANALYZE` — the cost x-ray

**What it is.** A prefix you put in front of a query that makes the database hand back its execution plan instead of (or, with `ANALYZE`, in addition to) the rows: which indexes it used, which joins it chose, how many rows each step actually touched, where it sorted, and where it spilled.

**How a staff engineer actually uses it.** Not "the query is slow, let me look at the plan" — that's the tutorial usage, and it's reactive. The staff move is to run it *against realistic data volumes before shipping*, because the plan is the only place a cheap-looking query confesses that it's secretly O(N) per row. L07 of this guide leans on exactly this: the honest feed query looks like one statement, and `EXPLAIN ANALYZE` is what exposes the per-post `count(*)` re-executing once per row (a correlated subquery) and the sort node spilling to disk (`Sort Method: external merge`) because the planner had to materialize far more than the twenty rows you wanted. You read the plan to name the *specific* expensive operation — a per-row subquery, a fan-out join, a sequential scan where you assumed an index — rather than waving at "it's slow."

**One power move.** Seed a scratch table with production-*shaped* cardinality — not ten rows, but the ratio that actually hurts (one account with ten million followers, one post with a hundred thousand likes) — and run the plan against *that*. Average data never reproduces the tail; the tail is where the join fans out and the incident lives.

**Its blind spot.** It tells you what *this* query costs in *this* moment against *this* data. It cannot tell you the query shouldn't exist at all. A perfectly-planned query against a wrongly-shaped model is still the wrong query — `EXPLAIN` will happily optimize your walk to the freezer without ever suggesting you needed a prep station. Cost analysis is downstream of model design, never a substitute for it.

### The diagram pair — ER diagram + sequence diagram

**What it is.** Two cheap drawings, both of which this guide renders in mermaid so they live in the doc next to the code. The **ER diagram** (`erDiagram`) shows entities, their columns, and the cardinality of every relationship. The **sequence diagram** (`sequenceDiagram`) shows the chain in motion: component → handler → service → query → table → response → render, with a participant per hop.

**How a staff engineer actually uses it.** The ER diagram is a *forcing function for step 3 of the method* — cardinality. You cannot draw the crow's-foot between two entities without deciding, out loud, whether it's one-to-many or many-to-many, and the act of drawing a many-to-many is what surfaces the hidden join entity from L03 (the moment you'd want a `role` or `joined_at` on the line, the line is a table). The sequence diagram is the antidote to the most seductive failure in this domain: a schema that looks clean on the page but has a hop nobody owns. If you can't draw a participant for validation, or the arrow from "post committed" to "fan-out ran" has no owner, you've found a gap *before* it's a 2 a.m. page. The diagrams are design instruments, not documentation you write afterward.

**One power move.** Draw the sequence diagram for the *unhappy* path, not just the happy one — the `alt` branch where the version guard fails (L09), the "we don't know yet" state where the payment is pending (L08). The happy path always looks fine; the branches are where unmodeled states hide.

**Its blind spot.** A diagram is a claim, not a proof. It shows the hops you *thought of*. It will faithfully draw a chain that omits the concurrent second writer, the celebrity tail, or the stale reader — because you didn't draw them. The diagram is only as honest as the "what breaks?" question you asked while drawing it (step 9 of the method).

### Database constraints — the tool that makes bugs unstorable

**What it is.** The declarative rules you attach to a table — `NOT NULL`, `UNIQUE`, `CHECK`, foreign keys, and the sharper ones like exclusion constraints — that the database enforces on *every* write, from every code path, forever, whether or not the application remembered to check.

**How a staff engineer actually uses it.** As the primary defense, not the backstop. The frontend instinct is to validate in the form and trust the happy path; the staff instinct is that a rule enforced only in application code is a rule that's already been violated by the second service, the migration script, or the manual data fix nobody told you about. L04 is the purest example: you don't prevent double-booking with a race-prone "check then insert" in the service layer — you hand the database an exclusion constraint so two overlapping reservations *cannot coexist as rows*, and the second one fails loudly at commit. The composite primary key on a join table (L03, L07) is the same move: it makes a duplicate `like` a constraint violation instead of a silent double-count. You reach for a constraint by asking step 4 of the method directly — "name the specific bug this makes impossible" — and if you can't name the bug, the constraint is decoration and the column probably shouldn't exist either.

**One power move.** Use `CHECK` and exclusion constraints to enforce *relationships between columns*, not just single-column validity — "a row in `confirmed` state must have a `confirmed_at`," "no two reservations for the same room overlap in time." Those are the illegal states booleans quietly permit, and pushing them into the schema is what "make illegal states impossible" actually means in DDL.

**Its blind spot.** A constraint can enforce invariants the database can see in one row or across rows it can lock, but it can't encode a business rule that depends on the outside world, a human decision, or state in another system. It also can't tell you the invariant is *wrong* — it will defend a rule you never should have written with the same iron certainty as a good one. Constraints enforce; they don't judge.

### The ORM / query log — what your code actually emitted

**What it is.** The setting (present in every serious ORM and query builder) that echoes the real SQL your application generated for a request, usually with timing.

**How a staff engineer actually uses it.** To close the gap between "the code reads like one fetch" and "the database saw forty-one statements." The N+1 problem is invisible in application code — a `.map()` that loads each row's author looks like a loop, not like forty queries — and the query log is where it becomes visible as forty near-identical `SELECT`s in a row. You turn it on in development *by default* and scan the count per request the way you'd scan the network tab for a waterfall. A request that should cost one query and costs twenty is a design signal, not a micro-optimization.

**One power move.** Log the query count per request as a number, not just the queries, and treat a sudden jump as a regression — the same way you'd treat a bundle-size jump on the frontend. It's the cheapest possible early warning that an eager-loading boundary quietly collapsed into a lazy one.

**Its blind spot.** It shows you the SQL and the count, but the timing it reports is *your dev database on your laptop* — a hundred rows, warm cache, no contention. It will show you the N+1 exists; it will lie to you about how much it costs, because at dev scale forty tiny queries are still fast. For the cost, you still need `EXPLAIN ANALYZE` against real cardinality.

### Boundary schema validation — the seam guard

**What it is.** An explicit, executable description of the shape crossing a trust boundary — a validator that parses an incoming request body into a known type, or a DTO mapper that decides deliberately what a response contains — that *rejects* anything that doesn't match rather than letting a malformed value flow inward.

**How a staff engineer actually uses it.** As the enforced border between "untrusted outside" and "trusted inside," placed at exactly two seams: the request coming in (step 7's error shape, validated at the boundary before any service logic runs) and the response going out (the contract, designed deliberately, *not* a raw dump of the table). The staff distinction is that the response shape is a *decision*, not a `SELECT *` serialized to JSON — the internal `like_count` counter, the `version` guard, the `owner_id` you filtered by all live in the table and most of them have no business on the wire. Validation at the inbound seam is also where you refuse the client-supplied id that L02 and L05 warn about: ownership comes from the authenticated session, and the validator is where a request that tries to smuggle a `userId` in the body gets its hand slapped.

**One power move.** Make the response DTO a *separate named type* from the table row, even when they look identical today. The day they diverge — you add an internal column, or a second consumer needs a different slice — the boundary is already there and you change one mapper instead of hunting every `res.json(row)` in the codebase.

**Its blind spot.** It validates *shape and type*, not *truth*. A payload can be perfectly well-formed — every field present, every type correct — and still be a stale write, a lost update, or a value the client had no permission to send. The validator confirms the envelope is addressed correctly; it says nothing about whether the letter is a lie. Concurrency guards (the `version` column), authorization checks, and staleness are separate defenses the validator can't stand in for.

### `psql` / a SQL console — the ground truth

**What it is.** A direct connection to the database that bypasses your application entirely, so you can ask the table what it holds without your own code's interpretation in the way.

**How a staff engineer actually uses it.** As the tiebreaker when the render disagrees with the row. Every bug in this domain is ultimately "the value on the screen isn't the value that should be there," and the chain has six hops where a value can get corrupted. The SQL console is how you pin down whether the row itself is wrong (bug is at or below the write) or the row is right and something above it lied (bug is in the query, the DTO, or the render). You go straight to the offending id — `where id = '<the actual uuid from the bug report>'` — and read the raw row, the `version`, the `updated_at`, the counter, the state column. It's the one instrument in the panel that has no opinion.

**One power move.** When a denormalized value is suspected of drift (L07's `like_count`, a read model), run the reconciliation query *as a read* — recompute the aggregate from its source and diff it against the stored value — before you touch anything. That single `SELECT` tells you instantly whether you're chasing a sync bug or a red herring, and it's the same query the repair job will run.

**Its blind spot.** It shows you the *current committed state*, one row at a time, after the fact. It cannot show you the *interleaving* that produced a lost update, the request that raced, or the transaction that rolled back halfway. For a concurrency bug, the row tells you the crime scene, never the sequence of events — for that you need the logs and the `version`/`seq` trail.

## Choosing under pressure — which tool first

- **"I'm staring at a blank page and a vague requirement."** ER diagram first, always — nouns and cardinality before anything else. The sequence diagram second, to prove the chain exists. DDL and constraints third. `EXPLAIN` doesn't enter until there's a query to explain. This is just [the method in concepts.md](./concepts.md) with an instrument attached to each step.
- **"A page that was instant is now slow."** Query log first — count the statements, because an N+1 is the most common cause and the cheapest to confirm. If the count is sane but one query is slow, `EXPLAIN ANALYZE` on that query against realistic data. Reach for a cache *last*, and only after the read model is shaped right (L07's whole warning).
- **"The value on screen is wrong."** `psql` first — is the row itself wrong, or is the row right and something above it lied? That one lookup bisects the entire chain in thirty seconds and tells you whether to look above or below the query. (The full sequence is in [debug.md](./debug.md).)
- **"Two users' actions are stepping on each other."** The `version`/`seq` trail and the logs first — the SQL console shows you the damaged row but never the interleaving. You're reconstructing an order of events, so you need the timeline, not the snapshot. This is L09 territory.

## Setup that pays rent

The staff move is that the incident is not the time to add the instrumentation. Every tool below is one you wire in while the system is calm, so that when it isn't, you're reading a gauge instead of installing one.

- **A correlation id on every request, threaded through every log line.** One id, attached at the boundary, carried through handler, service, and query logs, so that when a single user reports a single broken action you can `grep` one id and watch that exact request walk the whole chain. Retrofitting this during an incident means you have the logs you have, which is the wrong ones.
- **The slow-query log turned on, with a threshold.** The database can record every statement that ran longer than N milliseconds. Turn it on before you're slow, so the first sign of an N+1 or a plan regression is a log entry you notice on Tuesday, not a page on Saturday. (`pg_stat_statements` is the Postgres extension that aggregates this into "which query shapes cost the most total time" — the report that tells you where to point `EXPLAIN ANALYZE` first.)
- **Constraints written at modeling time, not "added later when we harden."** A `NOT NULL`, a foreign key, a `CHECK` costs nothing to add to an empty table and requires a careful, sometimes locking migration to add to a full one. Every constraint you defer is a class of bad row you're inviting in during exactly the window before you get around to it. The cheapest audit trail is a database that never accepted the bad data.
- **The query log on by default in development.** Not a thing you switch on to investigate — a thing that's always echoing, so an accidental N+1 announces itself the day you write it, while the change is still in your head and cheap to fix.
- **A reconciliation query for every denormalized value, written the same day you write the value.** L07's discipline — owner, sync path, staleness window — includes "how do we detect drift," and the answer is a `SELECT` that recomputes the value from its source. Write it when you write the counter, not when the counter is visibly wrong in production and you're improvising the diff under pressure.
- **The response DTO separated from the row from day one.** So that the day an internal column must never reach the client, or a second consumer needs a different shape, the seam already exists and you're editing one mapper instead of auditing every endpoint.

## See also

- [debug.md](./debug.md) — the playbook for when these instruments are pointed at a system that's already broken.
- [concepts.md](./concepts.md) — the blank-page method each design instrument attaches to, step by step.
- [../data-modeling/_index.md](../data-modeling/_index.md) — the deep ladder on the modeling decisions the ER diagram and constraints are used to make.
- [../backend/_index.md](../backend/_index.md) — first-principles depth on any single layer of the chain these tools cross.
- [../system-design/_index.md](../system-design/_index.md) — where the cost instruments graduate once a system stops fitting on one database.
