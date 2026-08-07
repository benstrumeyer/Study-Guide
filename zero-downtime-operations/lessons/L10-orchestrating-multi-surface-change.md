# The Architect: Orchestrating a Full Multi-Surface Parallel Change
> Renaming one column touches schema, API, events, and clients you don't control — the discipline is the same everywhere, but the sequencing across surfaces is where it actually gets hard.

**Tier:** 10/10 - The Architect | **Lesson handle:** `orchestrating-multi-surface-change`

## Intuition

Every lesson so far has handed you one tool: expand-migrate-contract as a shape, additive-vs-breaking as a classifier, rolling/blue-green/canary as delivery mechanics, batched backfills as a data technique, dual-write/dual-read as a proof technique, flagged cutover as a reversibility technique, tolerant API/event evolution as a contract technique. Each one, in isolation, is almost mechanical once you've seen it.

A real change is never one of these. It's all of them, at once, layered on top of each other, with dependencies running in every direction. Rename a database column and you've also got to rename it in your API responses (or not — maybe you keep the API name stable and only the storage name changes), in the events you emit, in the internal service-to-service contracts, and in the minds of the six other teams whose code reads that field. The database doesn't care what order you touch things in. The people and processes writing to the database, reading from your API, and consuming your events absolutely do.

This lesson is about being the architect of the whole thing — drawing the dependency graph across surfaces, sequencing deploys so nothing observes a state it can't handle, and knowing the one thing every other lesson in this guide dances around: sometimes the honest, professional answer is a maintenance window, not a parallel change. The skill isn't "never take downtime." It's knowing the true cost of avoiding it, and choosing deliberately.

## What's actually happening

Think about what a "simple" column rename actually requires once you refuse to treat any surface as free to break:

- **Schema**: the database column itself, indexes and constraints referencing it, foreign keys, materialized views, stored procedures — anything downstream of the physical name.
- **API**: whatever field name your REST/GraphQL/RPC layer exposes. It may already differ from the column name (good — decoupling helps you here) or may be a straight pass-through (bad — now the rename leaks outward).
- **Events**: anything you've published to a queue or stream with the old field name baked into the payload schema, plus every consumer's deserialization code, plus any event replay/reprocessing that reads historical messages written under the old schema.
- **Internal services**: other teams' code that queries your database directly (a smell, but common in older systems), or calls your internal RPCs.
- **External / un-upgradeable clients**: mobile apps in app-store review queues, third-party integrations, customer webhooks, browser tabs that loaded your SPA six hours ago and haven't refreshed. You cannot force these to deploy on your schedule, sometimes ever.

Each of these has its own coexistence window (Lesson 1) and its own compatible-change rules (Lesson 3). The architect's job is to find the union of all those constraints and produce **one sequence** that never violates any of them simultaneously.

The key realization: these surfaces aren't independent — they're a dependency graph, and the graph has a specific, teachable shape.

```mermaid
flowchart TD
    A[1. Schema expand<br/>add new_name column] --> B[2. Backfill<br/>copy old_name -> new_name]
    B --> C[3. App dual-write<br/>write both columns]
    C --> D[4. API: add new field<br/>tolerant reader added]
    D --> E[5. Events: add new field<br/>consumers updated to read either]
    E --> F[6. Flip reads<br/>app + API read new_name]
    F --> G[7. Wait out client<br/>upgrade tail]
    G --> H[8. Contract: drop old_name<br/>column, old API field, old event field]
```
**Takeaway: schema leads, clients lag — the contract step waits for the slowest surface, not the fastest.**

Notice the shape: schema expand always comes first (Lesson 5 — you can't dual-write to a column that doesn't exist yet). Contract always comes last, and it doesn't happen when *your* deploy finishes — it happens when the **last dependent surface** has moved off the old shape. If a mobile client only upgrades when users open the app, and 3% of your install base hasn't opened it in four months, your contract step is blocked for four months, or you accept that those 3% break, or you keep a compatibility shim indefinitely. That's not a bug in the plan — that's the plan correctly reporting a real constraint.

This is also where the "maintenance window" honesty check belongs. Parallel change costs real things: engineering time to build the expand/contract scaffolding, calendar time to wait out backfills and client tails, and the operational risk of running two code paths simultaneously for weeks. If the system in question is a batch reporting pipeline with five known internal consumers, all on your own deploy schedule, an announced 20-minute maintenance window on a Sunday is *cheaper and lower-risk* than a three-week parallel-change campaign. The bias in this whole guide toward zero-downtime technique should not be mistaken for a rule that says downtime is always wrong. It's a rule that says: know what it costs, and choose deliberately instead of defaulting into either extreme.

> **Common misconception:** "We did expand-contract, so it's zero-downtime" — but if the contract step ships before every consumer (including that one internal cron job nobody remembers writing three years ago) has moved off the old shape, you've just scheduled the outage for later instead of preventing it. The parallel-change discipline only protects you for the surfaces you actually inventoried.

## The workflow (copy this)

This is the meta-workflow — it composes the workflows from every earlier lesson rather than replacing them.

**1. Inventory every surface that touches the thing you're changing.**
Not just "the database and the API." Grep for the column name across the codebase, search event schemas, check API documentation/OpenAPI specs, ask other teams, check for direct DB access from other services, and check what external integrations or webhooks reference this field. This step is where most real incidents originate — a consumer nobody inventoried.

**2. For each surface, classify: internal (you control the deploy schedule) or external (you don't).**
Internal surfaces (your own services) can be forced through a deploy sequence on a timeline you set. External surfaces (mobile apps, third-party integrations, customer-owned code calling your API) set the pace — you wait for them, or you version/deprecate formally with a published sunset date.

**3. Draw the dependency graph and find the true critical path.**
Schema expand is always the root. Contract is always the leaf. Everything else — dual-write, API field addition, event field addition, consumer updates — sits in between, and some of these can happen in parallel with each other (API field addition and event field addition don't block each other) while others are strictly sequential (you can't dual-write before the column exists).

**4. Decide, explicitly, whether this qualifies for a maintenance window instead.**
Ask: how many consumers, are they all internal, can they all deploy on your schedule, what's the actual cost (in engineering time and calendar time) of the full parallel-change campaign versus an announced window? Write the answer down. If a window is the honest call, take Lesson 8's rollback-plan discipline and apply it to the window itself (pre-agreed abort criteria still apply to a maintenance window).

**5. Sequence the deploys, respecting Lesson 4's coexistence windows at every step.**
Each deploy in the sequence must be safe to run alongside the deploy immediately before and after it — that's the entire content of "compatible changes" (Lesson 3) applied transitively across a chain of deploys instead of just one.

**6. Execute expand: schema, then internal app dual-write, then API/event additive fields — each as its own deploy, each verified before the next.**

**7. Backfill (Lesson 6) and run the dual-read/shadow-diff window (Lesson 7) to prove correctness before trusting the new path.**

**8. Cut over reads behind a flag (Lesson 8), with the abort criteria decided in step 4 still active.**

**9. Wait out the external-client tail.**
Track adoption (API version headers, event-schema version fields, app-version telemetry) until it crosses your chosen threshold —100% if you must guarantee no breakage, or a negotiated cutoff with a deprecation notice if 100% is unreachable in finite time.

**10. Contract: remove the old column, old API field, old event field — each its own deploy, each independently revertible until you're sure.**

## Produce the artifact

Ship a column rename with zero downtime: rename `users.name` to `users.full_name`, where the column is read directly by your own API service (internal, you control it) and also appears verbatim in a `user.updated` event that at least one external partner integration consumes (external, you don't control their deploy).

```mermaid
sequenceDiagram
    participant DB as Database
    participant App as App servers
    participant API as API layer
    participant Evt as Event consumers
    participant Ext as External partner

    Note over DB,Ext: Phase 1 — Expand
    App->>DB: ALTER TABLE users ADD COLUMN full_name (nullable, no default)
    App->>App: Deploy dual-write: write name AND full_name on every insert/update
    App->>DB: Backfill full_name from name (batched, throttled, checkpointed)
    App->>API: Deploy: API response includes both name and full_name
    App->>Evt: Deploy: user.updated event includes both name and full_name

    Note over DB,Ext: Phase 2 — Verify
    App->>App: Dual-read + diff name vs full_name in shadow (log mismatches, fix drift)

    Note over DB,Ext: Phase 3 — Migrate
    App->>App: Flip flag: app reads full_name as source of truth
    Ext-->>Evt: Partner still reads old "name" field — tail begins
    App->>Ext: Deprecation notice + sunset date sent to partner

    Note over DB,Ext: Phase 4 — Contract (gated on partner migration)
    Ext->>Evt: Partner confirms migrated to full_name
    App->>Evt: Deploy: drop name from event payload
    App->>API: Deploy: drop name from API response (own service — safe once verified)
    App->>DB: ALTER TABLE users DROP COLUMN name
```
**Takeaway: the database and your own API can contract as soon as you've verified correctness — the event field can't contract until the external partner confirms migration, because that's the surface you don't control.**

Notes on the sequencing decisions embedded in that diagram:

- The **schema and internal API contract independently and earlier** than the event contract, because they only depend on surfaces you control. Don't hold your whole cleanup hostage to the slowest external consumer if part of it doesn't actually depend on that consumer.
- The **event field is the long pole**, because an external partner sets the pace, not you. This is exactly Lesson 9's "clients you don't control" problem, showing up as the binding constraint on the entire campaign's timeline.
- If the partner integration turns out to be unresponsive or the sunset date keeps slipping, that's your signal to escalate to a formal API-versioning deprecation (return both fields indefinitely behind a version negotiation, or set a hard sunset date and accept that breakage after that date is a documented, agreed-upon outcome — not a rollback failure).

Write down, before you start, what the abort criteria are for each phase (elevated write error rate during dual-write, diff-mismatch rate above threshold during shadow-read, anything from Lesson 8) and who has authority to flip the rollback flag. The multi-surface version of a rollback plan is harder than the single-surface version because contracting one surface while another is still in-flight can strand you in a state where reverting isn't clean — which is exactly why contract steps are ordered last and gated independently per surface in the diagram above.

## Pitfalls

- **Treating "we did the schema expand-contract dance" as proof the whole change is safe**, while the event payload and an API field quietly kept the old name the whole time. Zero-downtime is a property of the *whole* change, not of whichever surface you happened to think about first.
- **Letting the slowest external consumer block cleanup on surfaces that don't depend on it.** If your own database and your own API have no dependency on the partner's event consumption, contract them once verified — don't hold a healthy, low-risk cleanup hostage to a slow-moving external party.
- **No sunset date on the external-facing deprecation.** "We'll remove the old field once everyone's migrated" with no date attached means never. Publish a date, communicate it, and treat the date crossing as a real decision point (extend, force, or accept breakage) rather than an accident.
- **Skipping the maintenance-window option out of habit.** If every consumer is internal and low-risk to coordinate, spending three weeks building expand-migrate-contract scaffolding for a five-minute problem is not senior judgment, it's cargo-culting the technique. Name the actual cost of each path and choose.
- **Missing a consumer in the inventory step.** The direct-DB-access internal service, the quarterly batch job, the customer's Zapier integration hitting an undocumented endpoint — these are exactly the things that don't show up in an API changelog review and exactly the things that break silently three weeks after you thought you were done.
- **Contracting all surfaces in a single deploy "to save time."** Even once every surface is individually verified safe to contract, batching the contract deploys removes your ability to isolate which surface caused a problem if something still goes wrong, and removes the option to revert just one.

## Terms used

- **Multi-surface change** — a change that spans more than one independently-deployed system (schema, API, events, multiple services, external clients) and therefore has more than one coexistence window to manage simultaneously.
- **Critical path (in this context)** — the surface with the slowest realistic migration timeline, which sets the earliest possible date for the overall contract phase.
- **Un-upgradeable client** — any consumer whose deploy schedule you don't control: mobile apps pending app-store review, third-party integrations, customer-owned code, cached/long-lived browser sessions.
- **Deprecation sunset date** — a published, committed date after which an old field/endpoint/event shape will be removed regardless of remaining stragglers; converts an open-ended wait into a bounded one.
- **Maintenance window** — a deliberate, announced period of reduced availability or downtime, chosen as a lower-cost alternative to a full parallel-change campaign when the consumer set is small, internal, and coordinable.

## Going deeper

- Re-read Lesson 9 (API & Event Evolution) with this lesson's dependency-graph framing in mind — the "clients you don't control" problem is the specific reason event and external-API contracts sit at the end of the critical path here.
- Re-read Lesson 8 (Flagged Cutover & Rollback) and adapt its abort-criteria discipline to a multi-phase, multi-surface campaign — the hard part is deciding what "rollback" even means once some surfaces have already contracted and others haven't.
- Look at your own team's API version-negotiation strategy (Accept headers, `X-API-Version`, GraphQL field deprecation directives) — the mechanism you already have is probably the right tool for a sunset-date-driven external contract.

## Check yourself

1. Why does the contract phase for the event field in the column-rename artifact have to wait for the external partner, while the contract phase for the database column and internal API doesn't?
2. You've inventoried every surface for a column rename except one: a quarterly batch job that reads the column directly from a read replica. Where in the workflow should this have been caught, and what breaks if it isn't?
3. Under what conditions is an announced maintenance window the more honest engineering choice than a full parallel-change campaign?
4. Why does schema expand always sit at the root of the dependency graph, and contract always at the leaves, no matter how many surfaces are involved?
5. What's the difference between "we haven't finished migrating consumers yet" and "we have a deprecation sunset date," and why does that difference matter for whether a campaign can ever actually finish?

<details><summary>Answers</summary>

1. The database and internal API are surfaces you control end-to-end — once you've verified the new shape works, you can deploy the contract step on your own schedule. The event field is consumed by an external partner whose deploy schedule you don't control, so contracting it before they've migrated would break their integration; the contract has to wait for their confirmed migration.
2. It should have been caught in step 1 (inventory every surface) — a grep for the column name and a conversation with anyone running scheduled jobs against the database would have surfaced it. If it isn't caught, the batch job breaks the next time it runs after the column is renamed or dropped, with no warning and no one watching for it because it wasn't in anyone's deploy or monitoring plan.
3. When the consumer set is small, entirely internal, and coordinable on your own timeline — the engineering cost and calendar time of building full expand-migrate-contract scaffolding exceeds the cost of an announced, low-risk downtime window. It's a deliberate cost comparison, not a default.
4. Because every other surface's new shape (dual-write, API field, event field) has to have somewhere to write to or read from — the schema has to exist first. And nothing can be safely removed until every dependent surface has stopped needing the old shape, which by definition is the last thing to become true. The graph shape is forced by these two facts regardless of how many intermediate surfaces you add.
5. "Haven't finished migrating consumers yet" is open-ended — there's no forcing function, so it can drift indefinitely while a compatibility shim stays in place forever. A published sunset date converts it into a bounded decision point: by that date, either everyone has migrated, the date gets explicitly extended (a deliberate decision), or the old shape is removed and any remaining consumers break as a documented, agreed-upon outcome. Without the date, "eventually" usually means "never," and the parallel change never actually completes.

</details>

## TL;DR

- A real change is never single-surface — inventory schema, API, events, internal services, and external/un-upgradeable clients before sequencing anything.
- Draw the dependency graph: schema expand is always the root, contract is always the leaf, and the slowest surface (usually an external client) sets the true critical path for when contract can happen.
- Surfaces you control can contract as soon as they're independently verified — don't hold a healthy cleanup hostage to a slow external consumer that doesn't block it.
- Publish a deprecation sunset date for external-facing changes; open-ended "wait for everyone to migrate" usually never finishes.
- A maintenance window is sometimes the more honest, lower-cost choice than a full parallel-change campaign — say so explicitly when the consumer set is small and internal.
- Rollback/abort criteria (Lesson 8) get harder, not easier, across multiple surfaces — decide before you start what "abort" means once some surfaces have already contracted.
- The column-rename artifact: schema expand → internal dual-write → API/event additive fields → backfill → shadow-diff → flagged read cutover → wait out external tail → independently-gated contract per surface.
- Missing a consumer in the inventory step is the most common real-world failure mode — grep, ask other teams, check for direct DB access, check third-party integrations.
