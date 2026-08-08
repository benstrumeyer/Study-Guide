# Salesforce Platform Development: A Standalone Mini-Course

> Salesforce isn't a framework you install — it's a shared runtime you're a guest in, and every real constraint in the platform traces back to that one fact.

**Tier:** High-level overview
**Lesson handle:** salesforce-platform-development/high-level-lesson

## Intuition

Picture an apartment building instead of a house. In a house, you own the wiring, the plumbing, the load-bearing walls — you can knock one down if you're willing to deal with the consequences. In an apartment building, thousands of tenants share the same electrical grid, the same water pressure, the same structural frame, and a building manager enforces rules that exist precisely because everyone shares that infrastructure. You cannot run a space heater that trips the whole building's breaker. You cannot renovate in a way that weakens a wall your neighbor's ceiling depends on. And the building gets renovated on the landlord's schedule, three times a year, whether you're ready or not.

Salesforce is that apartment building. Your "org" is a unit inside a runtime that thousands of other companies are using at the same moment, on the same shared infrastructure. You don't get a server to yourself, a query planner you control, or a process you can run for an hour. What you get in exchange is enormous: a data layer, a UI framework, a full security model, an API surface, a reporting engine, and an automation layer — all built and maintained for you, provided you build the way the platform expects.

The thing most engineers get wrong when they arrive from a normal stack is applying instincts that are correct everywhere else and wrong here. On a normal stack, you optimize when you must and fight the framework when it's in your way. On Salesforce, the framework enforces fixed resource ceilings that will kill your code mid-transaction the instant you exceed them, and there is no "fight it and win" — there's only "design around it before you start."

This mini-course climbs ten rungs, and the order is deliberate. It starts with the nature of the runtime itself, because everything else is a consequence of multi-tenancy. It moves to the schema next, because on this platform the data model *is* a large fraction of the application — more than on most stacks, where the schema is just storage underneath the "real" logic. Only then does it reach automation: declarative tools first, because reaching for code too early is the single most common expensive mistake here, and code (Apex) second. Governor limits come immediately after code — not as a footnote at the end, but as a design input you should have in your head before you write your first trigger. Query selectivity follows, because bulkified code that respects governor limits can still die at volume if it can't use an index. Security comes after that, because a genuinely significant platform change — the shift to enforcing security by default inside Apex — turned access control from "an admin's job" into "a code concern." The UI layer comes next because components call into that same security-enforced Apex. Release engineering comes near the top because you can't safely industrialize a system you don't yet understand. And the final rung is judgment: knowing when the right answer is to *not* build something on the platform at all.

One more thing worth saying up front: **every component — an Apex class, an LWC bundle — declares its own API version**, and the platform's behavior for that component only changes when someone bumps that number. Upgrades are not "flag days" where everything changes at once; they're opt-in, per component. A routine-looking version bump can quietly be a meaningful behavior change, and you'll meet the sharpest example of that at rung 7. Facts in this guide are current as of Summer '26, API version 67.0. Salesforce ships three releases a year (Spring, Summer, Winter), so re-verify anything version-sensitive against current release notes before relying on it.

## What's actually happening

### Part 1 — The platform as a constrained multi-tenant runtime

Salesforce runs thousands of customer orgs on shared infrastructure. Your org is not a machine handed to you; it's a logical tenant inside a runtime other companies are using right now. That single fact is the root cause of nearly everything that feels arbitrary about Salesforce development the first time you meet it: no shell, no filesystem, no long-running process, no control over the query optimizer, and a hard ceiling on how much CPU and how many database round-trips any one transaction can consume.

The medium you build in is **metadata**, not compiled binaries. Objects, fields, page layouts, Flows, permission sets, and even Apex classes are all stored as metadata that the runtime interprets at execution time. This is why you can build a meaningful "application" here without deploying anything in the traditional sense — you're configuring a shared interpreter, not shipping an executable. It's also why the deployment story later in this course (rung 9) is fundamentally about moving *metadata* between orgs rather than shipping artifacts the way you would on most stacks.

Because every component is version-pinned to a specific API version, the platform can ship three releases a year without breaking your code out from under you — as long as you never touch that component's version number, its behavior is frozen. That's a genuine gift for stability. It's also a trap the moment you *do* bump a version, because you can inherit new default behavior you didn't ask for and might not notice until something in production behaves differently than it did in your sandbox.

The release cadence itself is not yours to control. Salesforce ships three seasonal releases a year — Spring, Summer, Winter. Summer '26 is current as of this writing, at API version 67.0, with production release weekends of May 9, June 5, and June 12, 2026. Winter '27 sandbox preview begins August 28, 2026, and orgs need to be on a preview instance by August 27. Your org *will* be upgraded on this schedule whether you've prepared for it or not; the job is to be ready, not to prevent it.

```mermaid
flowchart TD
    subgraph Shared["Multi-tenant Salesforce infrastructure"]
        RT["Shared runtime<br/>(interprets metadata)"]
        GOV["Governor limits<br/>(per-transaction budget)"]
        DB[("Shared data store<br/>with org partitioning")]
    end

    O1["Org A metadata<br/>objects, flows, Apex, permissions"] --> RT
    O2["Org B metadata"] --> RT
    O3["Org C metadata"] --> RT

    RT --> GOV
    GOV -->|"enforces fair share,<br/>kills over-budget transactions"| DB

    RT -.->|"3 seasonal releases/year"| VER["Per-component API version<br/>(e.g. 67.0) decides<br/>which behavior you get"]

    style GOV fill:#f9d5d3,stroke:#b23,color:#000
    style VER fill:#d6e8f7,stroke:#246,color:#000
```

Everything below traces back to this diagram. If you internalize "shared runtime, fixed budget, metadata-defined, upgraded on their schedule," the rest of this guide stops feeling like an arbitrary list of platform quirks and starts feeling like a coherent set of consequences.

### Part 2 — Objects, fields, and relationships: the schema is the application

On most stacks, the database schema is storage, and the "real" application logic sits in a layer above it. On Salesforce, the schema itself carries behavior. Choosing a field type determines validation and how it renders in the UI. A formula field is computed logic that lives in metadata, not code. A validation rule is enforcement, declared, not written. And most consequentially, the *type of relationship* you pick between two objects determines lifecycle, security inheritance, and what kind of aggregation is even possible.

The central decision every time you model a relationship is **lookup versus master-detail**. A lookup is a loose reference: the child record has its own owner, its own sharing rules, and its own independent lifecycle — deleting the parent either nulls out the lookup or is blocked, depending on configuration, but the child survives on its own terms. A master-detail relationship is a declaration of ownership: the detail record has no independent owner of its own, it inherits the master's sharing rules wholesale, it is deleted automatically when the master is deleted, and — critically — it unlocks **roll-up summary fields** on the parent, letting the parent aggregate (sum, count, min, max) values from its children declaratively, with no code. Getting this choice wrong on a populated object is not a quick refactor; converting relationship types after data exists is a real data migration project. When you need many-to-many, you model it with a **junction object**: a custom object carrying two master-detail relationships, one to each side of the relationship.

Around that central decision sits the rest of the schema vocabulary you'll use constantly: standard objects (Account, Contact, Opportunity, Case) that arrive with substantial built-in behavior already wired up; custom objects and custom fields, always suffixed `__c`, with relationship fields suffixed `__r` when you traverse them in a query; record types and page layouts, which let a single object present different fields and picklist values depending on which business process a record belongs to; and record IDs, which come in a 15-character case-sensitive form and an 18-character case-safe form (the extra three characters encode a checksum that makes case irrelevant for comparison).

```mermaid
erDiagram
    ACCOUNT ||--o{ CONTACT : "lookup (independent lifecycle)"
    ACCOUNT ||--o{ OPPORTUNITY : "lookup"
    OPPORTUNITY ||--|{ OPPORTUNITY_LINE_ITEM : "master-detail (cascade delete, roll-up)"
    OPPORTUNITY }o--o{ CONTACT : "many-to-many"
    OPPORTUNITY_CONTACT_ROLE }o--|| OPPORTUNITY : "master-detail"
    OPPORTUNITY_CONTACT_ROLE }o--|| CONTACT : "master-detail"

    ACCOUNT {
        id Id
        string Name
        currency AnnualRevenue
    }
    OPPORTUNITY {
        id Id
        currency Amount "roll-up target"
        date CloseDate
    }
    OPPORTUNITY_LINE_ITEM {
        id Id
        currency TotalPrice
    }
    OPPORTUNITY_CONTACT_ROLE {
        id Id
        string Role "junction object"
    }
```

Here's why this matters as much as it does practically: when you land in an org you've never seen, reading the schema — the objects, the relationships between them, which fields are required, what validation rules exist — will tell you what the business actually does faster than reading any of its Apex code. The schema *is* a large fraction of the application, in a way that isn't true on most other stacks. It's also a prerequisite for everything else: you can't reason sensibly about what a trigger or a record-triggered Flow does (rungs 3 and 4) until you can see the object graph it's walking, and you can't reason about sharing and record access (rung 7) until you know which relationships inherit whose sharing settings.

### Part 3 — Declarative-first, and the real clicks-vs-code boundary

The instinct that gets experienced engineers into trouble here is reaching for Apex on problems the platform already solves with configuration. Every line of Apex you write is a line an admin cannot change without you, a line that requires tests, a line that consumes CPU and query budget inside the same shared transaction as everything else running on that record, and a line someone has to maintain across three platform upgrades a year. The platform's own default answer to "how do I automate this" is **Flow**.

Get the current state precise, because a lot of what circulates online is stale: **Workflow Rules and Process Builder reached end of support on December 31, 2025.** They still execute if they exist in an org already, but they receive no further bug fixes, and **Flow Builder is now the only supported declarative automation tool for new work.** Salesforce even ships a "Migrate to Flow" tool in Setup for exactly this reason. Practically, this means a real org you inherit will often have three generations of automation layered on the same object — old Workflow Rules, old Process Builder flows, and current Flow Builder automations — and part of your job when you touch that object is consolidation, not just addition.

The decision boundary between declarative and code is not "simple versus complex." It's about who owns the change and what the failure mode looks like when something goes wrong:

- **Declarative (Flow)** is the right call for record updates, field derivations, approval processes, notifications, screen-based data capture, and any branching logic that business stakeholders will realistically want to tweak themselves later. The owner is the admin. The failure mode is a runtime fault that's harder to unit test than code.
- **Code (Apex)** is the right call for complex bulk processing, transactional integrity that spans many objects, integration callouts that need real error handling and retry logic, reusable domain services, and anything that genuinely benefits from version control, code review, and automated tests. The owner is the developer. The failure mode is maintenance debt and governor consumption that nobody's watching.

The fact underneath this whole debate that people forget in the moment: **Flows and Apex execute inside the same transaction and draw from the same governor budget.** Choosing "clicks not code" does not grant you a separate resource allowance. Ten record-triggered Flows stacked on one object, plus a trigger, plus roll-up summary recalculation, all draw from the same shared pool — the same 100 synchronous SOQL queries, the same 10,000 ms of CPU time — on a single save of that record. *(Flow-specific limit numbers — elements per interview and similar — should be verified against current documentation rather than quoted from memory; the shared-transaction principle above is what's solid.)*

```mermaid
flowchart TD
    START["New automation requirement"] --> Q1{"Does an admin need to<br/>own and change this?"}
    Q1 -->|Yes| Q2{"Does it fit Flow's<br/>native capabilities?"}
    Q1 -->|No| Q3

    Q2 -->|Yes| FLOW["Record-triggered or<br/>screen Flow"]
    Q2 -->|"No, needs loops over<br/>large collections or callouts"| Q3

    Q3{"Does it need complex bulk logic,<br/>callouts with retries,<br/>or reuse across contexts?"}
    Q3 -->|Yes| APEX["Apex service<br/>+ trigger handler"]
    Q3 -->|No| Q4{"Is it really just a<br/>field derivation?"}

    Q4 -->|Yes| DECL["Formula field, roll-up summary,<br/>or validation rule<br/>(no automation at all)"]
    Q4 -->|No| FLOW

    APEX --> BUDGET["Same transaction,<br/>same governor budget"]
    FLOW --> BUDGET
    DECL --> BUDGET

    style BUDGET fill:#f9d5d3,stroke:#b23,color:#000
    style DECL fill:#d9f2d9,stroke:#284,color:#000
```

This rung sits deliberately before Apex in the ladder. Learn Apex first and you will reach for it on everything, and you'll become the reason the org needs a developer on staff just to change a picklist.

### Part 4 — Apex, triggers, and the handler pattern

Apex is a strongly typed, Java-flavored language with SOQL and DML as first-class syntax rather than library calls. Its surface is genuinely easy to pick up for anyone who's written Java or C#. The part that catches experienced engineers out isn't the syntax — it's the *execution context* it runs in.

The single fact to internalize before you write a line of trigger code: **a trigger fires once per batch of up to 200 records, not once per record.** A single save from the UI happens to hand you one record, which is exactly why code that only handles one record looks correct in a sandbox — but a data import, an API integration, or a bulk Flow update hands you up to 200 records in one invocation. Code written against `Trigger.new[0]` works perfectly in your sandbox and then breaks the very first real bulk import that hits it in production. Every trigger has to be written for a collection, from the first line, with no exceptions.

The context model inside a trigger matters just as much. `before` triggers let you mutate the incoming records in memory before they're written — no DML required to do it, and no re-entrancy concerns — which makes them the right place for defaulting and derivation logic on the same record being saved. `after` triggers see the records with their now-committed IDs, and are the right place for DML against *related* records, or for anything that specifically needs the saved record's ID. `Trigger.new`, `Trigger.old`, `Trigger.newMap`, and `Trigger.oldMap` give you the before/after views you need to detect what actually changed.

Structurally, the developer community converged on the **trigger-handler pattern**: exactly one trigger per object, and that trigger's entire body does nothing but delegate to a handler class, where the handler holds the actual logic in testable methods and often exposes a bypass switch for administrative or migration scenarios. Be precise about what this pattern is: it is a *widely adopted community convention* — its lineage runs through Kevin O'Hara's early framework and later successors like the Trigger Actions Framework — **not a documented Salesforce platform standard**. Adopt it because it makes execution order explicit, makes logic unit-testable in isolation from the trigger event, and makes recursion controllable — not because a Salesforce docs page told you to.

Testing here is not optional in the way it often is elsewhere: **75% Apex code coverage org-wide is required just to deploy to production, and every trigger specifically needs at least one line of covered code.** Treat that number as a floor, not a target — coverage without meaningful assertions protects nothing, and a test that never exercises a 200-record bulk scenario hasn't actually validated the thing that will break in production.

One fact to lodge in memory now, because it becomes load-bearing at rung 7: **Apex triggers always run in system mode and cannot declare sharing or access modes at all.** Whatever changes about default security enforcement in newer API versions, triggers are the standing exception — don't let anyone tell you triggers inherit the newer user-mode defaults, because they don't and structurally can't.

```mermaid
sequenceDiagram
    participant Loader as "Data load (200 records)"
    participant Trig as "AccountTrigger"
    participant H as "AccountTriggerHandler"
    participant Svc as "AccountService"
    participant DB as "Database"

    Loader->>Trig: insert 200 Accounts (one invocation)
    Trig->>H: beforeInsert(Trigger.new)
    H->>Svc: deriveDefaults(list of 200)
    Svc-->>H: mutated in memory, no DML needed
    H-->>Trig: return
    Trig-->>DB: records written
    DB->>Trig: afterInsert fires with IDs
    Trig->>H: afterInsert(Trigger.new, Trigger.newMap)
    H->>Svc: createRelatedRecords(list of 200)
    Svc->>DB: ONE SOQL for parents, ONE DML for children
    DB-->>Svc: done
    Note over Svc,DB: One query and one DML for the whole batch,<br/>never one per record
```

You now have the language and the shape code takes on this platform. The next rung tells you exactly what that code is allowed to cost.

### Part 5 — Governor limits as the defining constraint

This is the rung that separates someone who can *write* Apex from someone you'd trust to be alone with a production org. Because the runtime is shared across every tenant (rung 1), Salesforce enforces hard, per-transaction resource ceilings on everything your code does. Cross one, and the transaction throws a limit exception that's effectively uncatchable in practice and the whole transaction rolls back. **These numbers are not adjustable — support will not raise them for you, ever.** They are a fixed design constraint, the same way physical memory is a fixed constraint on an embedded device.

The numbers worth having memorized, per transaction, straight from the Apex Developer Guide:

| Resource | Synchronous | Asynchronous |
|---|---|---|
| SOQL queries | 100 | 200 |
| SOQL rows retrieved | 50,000 | 50,000 |
| SOSL queries | 20 | 20 |
| DML statements | 150 | 150 |
| DML rows | 10,000 | 10,000 |
| CPU time | 10,000 ms | 60,000 ms |
| Heap | 6 MB | 12 MB |
| Callouts | 100 (cumulative timeout 120 s) | 100 |

On top of that table: **50 `@future` calls** per transaction; **50 `System.enqueueJob` calls** allowed synchronously but only **1** when you're already inside an async context (you can't chain queueables indefinitely without hitting that ceiling); and a maximum of **100 Apex classes scheduled concurrently org-wide** (only 5 in a Developer Edition org). One trap that catches people specifically because the name implies otherwise: **Scheduled Apex runs under the synchronous limits, despite technically being asynchronous.**

Two disciplines fall directly out of this table. First, **bulkification**: never put a SOQL query or a DML statement inside a loop, full stop. Query once, up front, into a `Map<Id, SObject>`; loop over that map in memory, which costs nothing against your budget; accumulate results into a `List`; and issue one DML statement at the end for the whole batch. This isn't a nice-to-have optimization — it is the only coding style that survives a 200-record batch without blowing the query or DML ceiling.

Second, **choosing an async boundary deliberately**. Moving work into `@future`, Queueable, Batch, or Scheduled Apex hands that work a *fresh* limit context with a higher ceiling — and that reset, more than raw speed, is the real reason to go asynchronous. Each option carries its own tradeoffs: `@future` is fire-and-forget and only accepts primitive parameters; Queueable accepts real objects and can chain into another queueable job; Batch Apex processes very large record sets in deliberate chunks; Scheduled Apex runs on a cron-like schedule but, as noted above, still under synchronous limits. *(Batch scope sizing, `Database.Stateful` semantics, the max number of active batch jobs, Queueable chain depth, Platform Event limits, and Bulk API 2.0 limits should all be verified against current docs before you design a system around specific numbers — those specifics weren't confirmed for this guide.)*

The mature habit is budgeting the *whole transaction*, not just the code you personally wrote. Your trigger shares its 100-query, 10-second budget with every other trigger, every Flow, every roll-up recalculation, and every sharing recalculation that also fires on that same save.

**A concrete exercise worth doing on a real org:** take one save on a busy object and enumerate everything that fires as a result — every trigger, every Flow, every roll-up. Add up the SOQL and DML each one consumes. If you can't do this exercise for an object you work on regularly, you don't yet know whether your next feature actually fits inside its budget.

### Part 6 — SOQL, SOSL, and query selectivity at volume

Rung 5 keeps you under the *count* of queries you're allowed to run. This rung is about a different failure mode entirely: a single query that's well within your count limit can still time out, because the platform's query optimizer refuses to use an index on it and falls back to scanning the whole table.

SOQL is the relationship-aware query language over your objects: you traverse child-to-parent relationships through `__r`-suffixed fields, you write parent-to-child subqueries to pull related records in the same query, and you use aggregate functions and relationship filters much like SQL, minus arbitrary joins across unrelated objects. SOSL is the full-text-search cousin — it searches across multiple objects at once for a term, is capped at 20 uses per transaction, and is the right tool specifically when a *user* is searching rather than when your code is filtering on a known criterion.

The concept that matters most once an object has real volume is **selectivity**. Salesforce's query optimizer will only choose to use an index if your filter is estimated to target a small enough fraction of the object's total rows:

- **Standard index**: selective under **30% of the first million records**, and **15% of everything beyond that**, with a hard cap of **1,000,000 targeted records** regardless of percentage.
- **Custom index**: a tighter bar — selective under **10% of the first million records**, and **5% beyond that**, capped at **333,333 targeted records**.

Fields marked **Unique** or **External ID** get an index automatically, no extra configuration needed. Filters that quietly defeat an otherwise-available index include leading wildcards in a `LIKE` clause, negative operators (`!=`, `NOT`), `null` checks on certain field types, and formula fields that aren't deterministic. When your query is non-selective on a large object, the optimizer falls back to a **full table scan**, and once an object has a few million rows, that scan is a production timeout waiting to happen — one that never shows up in your sandbox, because your sandbox never had enough rows to trip the threshold in the first place.

The tool that turns this from a guessing game into a fact is the **Query Plan** feature in the Developer Console: point it at a query and it shows you the estimated plan cardinality and, critically, whether it chose an index or a full table scan. Run it against your worst, highest-volume queries before you ship them, not after the production incident that follows from skipping this step.

At genuine large-data-volume scale, the conversation widens further: custom indexes requested through support for cases the automatic rules don't cover, "skinny tables" that strip a wide object down to just the indexed and frequently-queried columns, archiving or moving cold data off-platform entirely, deliberately deferring sharing recalculation during large bulk loads, and designing your filter fields to be indexed from the moment you design the schema — not retrofitted after the object already has millions of rows. The architectural point underneath all of this: **data volume is a design input at schema time** (back at rung 2), not something you tune your way out of after the fact once an object is already large.

### Part 7 — The security model and the user-mode shift

Salesforce access control is layered, and the layers each answer a genuinely different question. Conflating them is the single most common source of confusion for anyone new to the platform's security model.

**Object and field permissions** answer "what *kinds* of things can this user touch at all," and they come from **profiles**, **permission sets**, and **permission set groups** (which can *mute* individual permissions granted elsewhere, not just add them). Every user has exactly one profile and can have any number of permission sets layered on top; their effective access is the union of everything granted across all of them. **Field-level security (FLS)** is a fully independent axis on top of object access, controlling read and edit permission per individual field.

**Record access** answers a different question entirely — "which specific *rows* can this user see" — and it's a separate stack. **Org-wide defaults (OWD)** set the restrictive baseline per object: Private, Public Read Only, Public Read/Write, or Controlled by Parent. From that restrictive baseline, access is *opened back up* by the **role hierarchy** (managers automatically see their subordinates' records), **sharing rules** (criteria-based or ownership-based), manual sharing on individual records, Apex-managed sharing your own code grants programmatically, and team or territory-based mechanisms for specific business models. The mental model worth keeping: OWD locks everything down by default, and every other mechanism in this stack only ever grants access back, never restricts further.

A correction genuinely worth carrying forward, because a meaningful amount of material written between 2023 and 2025 is now flatly wrong on this point: **the planned retirement of permissions on profiles was cancelled.** It was announced in January 2023, originally targeting Spring '26, and Salesforce officially cancelled the enforcement on June 6, 2026, citing customer feedback and real feature gaps in the permission-set-only model. Profiles continue to support permissions today with **no announced end-of-life date**. Salesforce still *recommends* moving toward a permission-set-led model as a matter of best practice — that guidance stands on its own merits — but stating flatly that "profiles are being retired" is a false claim as of this writing.

Now the change that reshapes how you should think about writing Apex going forward. **From API version 67.0 onward, Apex database operations run in user mode by default.** SOQL, SOSL, DML, and the `Database` class's methods now enforce the running user's object permissions, field-level security, and sharing rules automatically — where prior API versions defaulted to system mode, effectively bypassing all of that unless you went out of your way to enforce it. The consequences ripple outward:

- **A class compiled at API 67.0 with no sharing keyword now defaults to `with sharing`** — previously, an unmarked class behaved as `without sharing` in most entry-point scenarios, which was a frequent and genuinely dangerous surprise.
- **`WITH SECURITY_ENFORCED` no longer compiles at all once you're on 67.0 or later.** Its replacement is `WITH USER_MODE` (with `WITH SYSTEM_MODE` available as an explicit, deliberate opt-out). The replacement is also more correct — it handles polymorphic fields properly, checks the `WHERE` clause for violations too, and reports *every* FLS violation it finds rather than stopping at the first one.
- **Bumping an existing, working class from an older API version up to 67.0 is a security-behavior change, not a harmless no-op.** The exact same logic can start silently returning fewer rows, or start throwing on fields the running user simply can't see, purely because of the version number in the class's metadata. Treat any version bump as a change that needs to be tested by running as a genuinely restricted user, not just as your own admin account.
- **Apex triggers always run in system mode and cannot declare sharing or access modes at all**, no matter what version they're compiled at. This is the fact planted at rung 4 — don't let anyone tell you triggers inherit the new user-mode default, because structurally they can't.

*(One thing genuinely not confirmed and worth flagging: whether this v67 user-mode default applies identically to Flows, to Apex invoked from a process, or to anonymous Apex windows the same way it applies to compiled classes. Only classes, plus the standing trigger exception, were confirmed for this guide — don't assert the broader claim.)*

```mermaid
stateDiagram-v2
    [*] --> RequestArrives

    RequestArrives --> ObjectCheck: user makes a query
    ObjectCheck: Object permissions<br/>profile + permission sets (union)
    ObjectCheck --> FieldCheck: object readable
    ObjectCheck --> Denied: no object access

    FieldCheck: Field-level security<br/>per-field read/edit
    FieldCheck --> RecordCheck: fields visible
    FieldCheck --> Stripped: invisible fields removed<br/>or exception raised

    RecordCheck: Record access<br/>OWD baseline, then role hierarchy,<br/>sharing rules, manual + Apex sharing
    RecordCheck --> Granted: row visible
    RecordCheck --> Filtered: row silently excluded

    Granted --> [*]
    Denied --> [*]
    Stripped --> [*]
    Filtered --> [*]

    note right of RecordCheck
        At API 67.0+ Apex classes run
        these checks BY DEFAULT (user mode).
        Triggers always run in system mode.
    end note
```

Security had to land after Apex and SOQL in this ladder specifically because, as of Summer '26, it *is* an Apex and SOQL concern in a way it wasn't before. And it has to land before the UI layer, because Lightning components call into that same Apex and inherit whatever enforcement mode that Apex declared.

### Part 8 — Lightning Web Components, and the legacy UI you inherit

**Lightning Web Components (LWC)** are the modern UI layer on the platform: a bundle made up of standards-based JavaScript, an HTML template, and a `.js-meta.xml` configuration file, running on top of the browser's own native web-components primitives with a comparatively thin framework layer above them. The developer-facing mental model will feel familiar coming from most modern frontend work — reactive properties, lifecycle hooks, component composition, and events for child-to-parent communication.

What's genuinely platform-specific is *how* a component gets its data. **Lightning Data Service**, accessed through `@wire` adapters, gives you record reads and writes with shared caching across components, automatic field-level-security handling baked in, and — for a large share of ordinary record work — no Apex at all. This is the preferred path whenever the task is straightforwardly "show and edit fields on a record." When the task needs actual logic beyond that, you call **imperative Apex** from an `@AuraEnabled` method, and the moment you do, you're back inside rung 5's governor limits and rung 7's user-mode enforcement — the component doesn't get an exemption from either.

Two current details worth pinning down precisely: an LWC bundle must declare `<apiVersion>67.0</apiVersion>` in its `.js-meta.xml` to actually receive newly released platform features (the version-pinning behavior from rung 1, applied here), and **Lightning Web Security now blocks the `data:` URI scheme outright** — reach for `blob:` instead wherever you'd previously have used a `data:` URI. On the Apex side of the same release, v67 added triple-quoted (`'''`) multiline string literals and a `String.template()` method with `${named}`-style interpolation, both of which make the Apex code sitting behind a component noticeably less painful to write and read.

Now the legacy layer, stated as accurately as the evidence supports, because a lot of what circulates about it online is simply wrong. **Aura is not deprecated**, and it has no announced end-of-life date. Net-new platform investment is unambiguously LWC-first, but existing Aura components keep working exactly as they always have, and LWCs can be composed inside an Aura component when you need to mix the two. **Visualforce is not deprecated either** — in fact, Summer '26 added *mandatory HTTPS enforcement* for custom domains and Visualforce pages, which is the signature of a technology being actively maintained, not one being sunset. Treat both Aura and Visualforce as **legacy you inherit and interoperate with**, and route genuinely new work to LWC — without ever promising anyone a rewrite deadline for the old stuff that doesn't actually exist.

The judgment layer sitting above all of this: before you build any custom component, first identify the standard, out-of-the-box capability you'd be duplicating. Lightning App Builder, standard record pages, list views, and Dynamic Forms already cover an enormous amount of what people instinctively reach for a custom component to build.

### Part 9 — Release engineering, packaging, and data migration

The naive version of the Salesforce release lifecycle looks like this: make changes by clicking around in a sandbox, assemble a change set by hand, click through validation, deploy on a Friday night, and hope. It works right up until it doesn't — it has no real diff, no meaningful code review, and no history you can reconstruct afterward.

The modern model is **source-tracked development**. Metadata lives in a real git repository in source format; developers work in **scratch orgs** or source-tracked sandboxes rather than clicking directly in a shared org; CI deploys the metadata and runs the full Apex test suite against the 75% coverage gate from rung 4; and releases become reviewable diffs like any other software change. The tool for all of this is the **`sf` CLI (version 2)**, which ships weekly on Wednesdays. Its predecessor, **`sfdx` (version 7), is deprecated** — it entered maintenance mode on July 12, 2023, with a last stable release of `7.209.6` — so if you find an `sfdx force:...` command in an old blog post or Stack Overflow answer, treat it as dead syntax, not a shortcut. Also new as of Summer '26: the CLI now **strips access tokens and passwords out of `org display` and `org list --json` output by default**; retrieve them deliberately with `sf org auth show-access-token` when you actually need one, rather than expecting them in the default output.

For packaging, **unlocked packages** give you versioned, dependency-aware units of metadata with a real upgrade path — the closest thing this platform has to a genuine deployable artifact in the way most other stacks understand that term. **Change sets are not retired, and no retirement has actually been announced for them**, but Salesforce is explicit in its own guidance about wanting customers to graduate from the org-to-org change-set model toward source-tracked development, unlocked packages, or **DevOps Center**. *(DevOps Center's exact 2026 packaging model is genuinely unclear from available sources — one vendor blog describes it as, as of April 2026, "no longer a package you install, it's a capability you switch on," describing a next-generation version, while Salesforce's own Help page for it is still titled "DevOps Center (Managed Package)." These two sources conflict, so don't assert either version confidently — the safe framing is that DevOps Center exists as Salesforce's native release-management pipeline, and its current packaging model should be verified directly before you write setup steps around it. The same caveat applies to sandbox refresh intervals, sandbox storage limits by type, and exactly which editions entitle unlocked packages or Developer Pro sandboxes — none of that was verified for this guide.)*

**Data migration** is the other half of release engineering, and it's routinely underestimated by people who've only ever thought of "deployment" as moving metadata. The essentials that actually matter in practice: load records in relationship dependency order, parents strictly before their children; use **External ID fields together with an upsert operation** so that loads are genuinely idempotent — safely re-runnable without creating duplicate records if something fails partway through; disable or deliberately defer automation (triggers, Flows, sharing recalculation) during a bulk load, and re-enable it deliberately afterward rather than leaving it disabled by accident; watch both the DML row limits from rung 5 and the selectivity effects from rung 6, since a naive bulk load is exactly the kind of operation that trips both; and reconcile record counts and spot-check relationships once the load finishes. A migration that can't be safely re-run is a migration you'll end up doing manually at 3 a.m. when it fails the first time.

*(Two more things worth flagging as explicitly not production-ready as of this writing: `@IntegrationTest` is Developer Preview, and Elastic Async Limits are Beta — don't present either one to anyone as generally available or safe to build a production release process around yet.)*

### Part 10 — Architect judgment: extend, integrate, or build outside

Everything below this final rung makes you capable of building competently on the platform. This rung is about the harder skill of knowing when *not* to. The characteristic failure mode of a genuinely strong Salesforce developer is that the platform quietly becomes the answer to every question that gets asked, and five years later the org contains a nightly batch job doing what's really warehouse-scale compute work, a customer-facing page taking real public traffic, and a per-record integration burning through its callout budget on every single save — none of which belonged there in the first place.

The judgment runs along a few distinct axes worth separating out explicitly.

**Grain.** Salesforce is genuinely excellent at record-centric business process with real human workflow woven through it, at a declarative surface admins can own and change without you, and at a rich, layered security model most other stacks would take months to build from scratch. It is genuinely poor at heavy compute, high-throughput streaming, low-latency public-facing traffic, and large unstructured data. The discipline is matching the shape of the problem to the platform's actual strengths, rather than forcing the platform to fit a problem shaped for something else.

**Limits and cost.** Rung 5's per-transaction governor budget is a hard architectural ceiling you design around, not a tuning knob you gradually turn up as you optimize. Data storage on the platform is priced. Licenses are priced per user. A design that fundamentally requires scanning a million records on every incoming request is not, on its face, a Salesforce design — no amount of clever Apex changes that.

**Ownership and cadence.** The org is a shared substrate in the same sense established at rung 1 — your trigger runs alongside everyone else's automation on the same object, and the whole org gets upgraded three times a year on a schedule you don't control. Every line of code you write is a line an admin cannot change on their own. Sometimes the genuinely correct architectural call is the one that keeps a change living in configuration even at some real technical cost, purely because it preserves who's allowed to own that change going forward.

When the right call is to go off-platform, you need to know the current integration surface and — just as importantly — its actual retirements, not the retirements people assume happened. **Salesforce Functions was retired on January 31, 2025** — it is genuinely not an option today, don't propose it. **Platform API versions 21.0 through 30.0 are already retired**, and calls against them fail right now, today; **versions 31.0 through 40.0 are deprecated starting Summer '27 and fully retired by Summer '28** (roughly June 1, 2028), so any integration you build now needs to target **41.0 or later** at a minimum. **SOAP API's `login()` call for versions 31.0 through 64.0 retires in Summer '27** — the migration path is toward OAuth flows and External Client Apps, and notably, SOAP API at 67.0 now accepts a JWT access token directly in the `sessionId` header, which is new. What remains solidly available as integration surface: the REST and SOAP APIs generally, **Platform Events** and **Change Data Capture** for genuinely event-driven integration, External Services for declaratively invoking an outside API, and External Objects for federated data that's queried live and never actually lands inside the org's own storage.

Finally, keep the product naming map current in your head, because naming churn is a real and recurring way architects get caught flat-footed in front of someone who knows the current names. **Data Cloud was renamed "Data 360"** in October 2025 at Dreamforce, now sitting under the broader **"Agentforce 360"** umbrella; its full naming lineage runs Customer 360 Audiences → Salesforce CDP → Marketing Cloud CDP → Genie → Data Cloud → Data 360, in case you encounter any of those older names in still-current-looking material. The developer-facing AI extension has been renamed twice in quick succession: **Einstein for Developers → Agentforce for Developers → Agentforce Vibes.** Name the full chain when it comes up, but hedge on whether "Agentforce Vibes" is still the current label at the moment someone reads this — one of Salesforce's own docs pages for it is already marked "(Deprecated)," which suggests the churn isn't finished yet.

```mermaid
flowchart TD
    REQ["New capability requested"] --> Q1{"Record-centric business process<br/>with human workflow?"}
    Q1 -->|No| OUT

    Q1 -->|Yes| Q2{"Fits per-transaction governor<br/>budget at real volume?"}
    Q2 -->|No| Q2b{"Can it be chunked into<br/>Batch or async work?"}
    Q2b -->|No| OUT
    Q2b -->|Yes| Q3
    Q2 -->|Yes| Q3

    Q3{"Do admins need to own<br/>and change it?"}
    Q3 -->|Yes| DECL["Build declaratively<br/>(Flow, config, App Builder)"]
    Q3 -->|No| Q4{"Low-latency public traffic,<br/>heavy compute, or<br/>large unstructured data?"}

    Q4 -->|Yes| OUT
    Q4 -->|No| CODE["Extend on-platform<br/>(Apex + LWC, packaged)"]

    OUT["Build outside Salesforce"] --> INT{"How does it connect?"}
    INT --> R1["REST/SOAP API<br/>(41.0+, OAuth — not SOAP login)"]
    INT --> R2["Platform Events /<br/>Change Data Capture"]
    INT --> R3["External Objects<br/>(data stays out of the org)"]

    style OUT fill:#f9d5d3,stroke:#b23,color:#000
    style DECL fill:#d9f2d9,stroke:#284,color:#000
    style CODE fill:#d6e8f7,stroke:#246,color:#000
```

**A concrete exercise worth doing on real work:** take your last three Salesforce builds. For each one, write down the alternative architecture you rejected, and the *specific threshold* — a record volume, a latency budget, or a concrete statement of who needs to own the next change — at which that rejected alternative would actually have won instead. If you can't name a real threshold for any of the three, you made that decision by habit rather than by judgment, and it's worth going back and finding out which.

## The workflow (copy this)

A practical path for approaching a new piece of Salesforce work, in the order this course builds the reasoning:

1. **Read the schema before you read any code.** Objects, relationships (lookup vs. master-detail), required fields, validation rules. This tells you what the business actually does faster than the Apex will.
2. **Default to declarative.** Before writing a line of Apex, check whether Flow, a formula field, a roll-up summary, or a validation rule already solves it. If an admin should own the next change to this logic, it belongs in Flow, not code.
3. **When code is genuinely justified, write it bulk-first.** No SOQL or DML inside a loop, ever. Query once into a map, mutate in memory, DML once at the end. Assume 200 records from the first line, not one.
4. **Structure Apex with one trigger per object, delegating immediately to a handler class.** Keep the trigger itself empty of logic; put the logic somewhere unit-testable.
5. **Budget the whole transaction, not just your code.** Before shipping, enumerate everything else that fires on the same save — other triggers, Flows, roll-ups — and check the combined SOQL/DML/CPU cost against the governor limits table.
6. **Run the Query Plan tool on any query touching a large or growing object**, before you ship it, to confirm it's actually using an index rather than falling back to a full table scan.
7. **Treat security as a code concern, not just an admin concern.** Know whether the class you're touching is compiled at API 67.0+ (user mode by default) or an older version, and test as a genuinely restricted user, not just your own admin account.
8. **Build new UI in LWC**, reaching for Lightning Data Service and `@wire` first, and imperative Apex only when real logic is needed — remembering that Apex call inherits both the governor budget and the security enforcement mode.
9. **Keep metadata in source-tracked git, deploy through the `sf` CLI, and gate deploys on the 75% coverage requirement** rather than clicking through change sets by hand.
10. **Before extending the org further, ask whether this capability actually belongs on the platform at all** — check it against the grain, limits, and ownership axes from rung 10 before writing more Apex.

## Produce the artifact

The tangible output of internalizing this course isn't a single deliverable — it's a small set of habits that show up concretely in real work:

- **A schema diagram or written model** for any object you're about to build on, with relationship types called out explicitly (lookup vs. master-detail) and the reasoning for each, done *before* any automation is written against it.
- **A decision note, even a one-line one, for every automation you add**, stating why it's Flow rather than Apex or Apex rather than Flow — the kind of note that lets someone else understand the choice without re-litigating it later.
- **A trigger-handler class pair per object**, with the trigger body empty except for the delegation call, and tests that exercise a genuine 200-record bulk scenario, not just a single record.
- **A governor-budget tally for any transaction touching a busy object** — the enumeration exercise from rung 5, written down somewhere, not just done once in your head and forgotten.
- **A Query Plan screenshot or note for any query against a large object**, confirming index usage, attached to the PR that introduces it.
- **An explicit statement of API version and sharing mode for any Apex class you touch**, especially when bumping an existing class's version, plus a test run as a restricted user.
- **A source-tracked deployment**, not a change set — metadata in git, deployed via the `sf` CLI, gated on the coverage requirement, reviewable as a diff.
- **A one-paragraph justification for any capability built outside the platform**, naming which axis (grain, limits, or ownership) actually drove the decision.

## Pitfalls

- **Writing Apex before checking whether Flow already solves it.** The most common expensive mistake on this platform.
- **Testing only against a single record.** Sandbox-only testing hides bulk-context bugs a 200-record data load will expose immediately in production.
- **Putting SOQL or DML inside a loop.** The single fastest way to blow a governor limit, regardless of how testing went.
- **Assuming a Flow is exempt from governor limits because it's "clicks not code."** It shares the exact same transaction budget as every trigger and Apex line firing on that same save.
- **Trusting a sandbox-fast query to behave the same in production.** Sandboxes rarely have enough rows to trip selectivity thresholds. Run the Query Plan tool before you ship, not after the timeout.
- **Assuming an Apex class version bump is harmless housekeeping.** At API 67.0+, it's a security-behavior change — the same code can silently return fewer rows or throw on invisible fields.
- **Telling anyone triggers inherit the new user-mode default.** They don't, and structurally can't — triggers always run in system mode.
- **Asserting that profiles are being retired.** That retirement was cancelled June 6, 2026. Profiles have no announced end-of-life.
- **Presenting Aura or Visualforce as deprecated.** Neither has an end-of-life. Visualforce got a new mandatory-HTTPS requirement in Summer '26 — active maintenance, not sunset.
- **Using `sfdx force:...` syntax from an old blog post.** `sfdx` v7 is deprecated; the current tool is the `sf` CLI (v2).
- **Proposing Salesforce Functions as an option.** Retired January 31, 2025.
- **Building an integration on Platform API versions 21.0–30.0.** Those calls already fail. Target 41.0 or later.
- **Assuming DevOps Center's packaging model without checking current docs.** Sources conflict on its 2026 shape — verify before writing setup steps.
- **Loading bulk data without disabling automation or using upsert with an External ID.** A non-idempotent load is one you'll be re-running by hand at 3am.
- **Building a custom LWC before checking what a standard capability already covers.** App Builder, Dynamic Forms, and standard record pages replace a meaningful share of custom components.

## Terms used

- **API version** — a version number every metadata component (Apex class, LWC bundle) declares; determines which platform behavior applies to that component, independent of other components in the same org.
- **Apex** — the platform's strongly typed, Java-flavored programming language with SOQL/DML built into its syntax.
- **`@AuraEnabled`** — the annotation exposing an Apex method to be called imperatively from a Lightning component.
- **Bulkification** — writing Apex so SOQL/DML happen once per transaction against a collection, never inside a loop; the only style that survives a 200-record trigger invocation.
- **Change set** — the org-to-org metadata deployment mechanism; not retired, but Salesforce recommends graduating away from it toward source-tracked development or packages.
- **Custom index** — an index requested on a non-standard field; tighter selectivity thresholds (10%/5%) than a standard index.
- **DML (Data Manipulation Language)** — insert/update/delete/upsert operations against the database, subject to governor limits.
- **External ID** — a field flagged for use in upsert operations to make data loads idempotent and safely re-runnable.
- **Field-level security (FLS)** — per-field read/edit permission, independent of object-level permission.
- **Flow / Flow Builder** — the current, only-supported declarative automation tool, replacing Workflow Rules and Process Builder.
- **Governor limits** — fixed, non-adjustable per-transaction resource ceilings (SOQL count, DML count, CPU time, heap, callouts) enforced because the runtime is shared across tenants.
- **Junction object** — a custom object with two master-detail relationships, used to model many-to-many relationships.
- **Lightning Data Service (LDS)** — the `@wire`-based record data layer for LWC, with built-in caching and FLS handling, no Apex required for basic record work.
- **Lightning Web Component (LWC)** — the current standards-based UI component model: JavaScript, HTML template, and a `.js-meta.xml` config file.
- **Lookup relationship** — a loose object relationship; child has independent ownership, sharing, and lifecycle.
- **Master-detail relationship** — a strict ownership relationship; child inherits the parent's sharing, is deleted with the parent, and unlocks roll-up summary fields.
- **Metadata** — the interpreted, declarative representation (objects, fields, Flows, even Apex) that the shared runtime executes; the medium Salesforce apps are actually built in.
- **Multi-tenant runtime** — infrastructure shared across many customer orgs simultaneously; the root cause of governor limits and the fixed release cadence.
- **Org-wide default (OWD)** — the restrictive record-access baseline per object; every other sharing mechanism only opens access back up from this baseline.
- **Permission set / permission set group** — additive (or, for groups, potentially muting) grants of object/field permission layered on top of a user's single profile.
- **Profile** — the single required permission-granting assignment every user has; its planned retirement was cancelled.
- **Query Plan** — a Developer Console tool showing whether a SOQL query will use an index or fall back to a full table scan.
- **Record type** — metadata that varies picklist values and page layout by business process, on a single object.
- **Roll-up summary field** — a declarative aggregate (sum/count/min/max) on a master, computed from its master-detail children.
- **`sf` CLI** — the current Salesforce CLI (v2), replacing the deprecated `sfdx` (v7).
- **Sharing rule** — a criteria- or ownership-based mechanism that opens record access beyond the OWD baseline.
- **Selectivity** — the fraction of an object's rows a filter is estimated to target; below the relevant threshold, the optimizer uses an index instead of a full table scan.
- **SOQL / SOSL** — Salesforce's relationship-aware record query language, and its full-text multi-object search cousin, respectively.
- **Standard index** — the automatic index on Unique/External ID fields; looser selectivity thresholds (30%/15%) than a custom index.
- **Trigger** — Apex code bound to a DML event on an object, always firing once per batch (up to 200 records), always in system mode.
- **Trigger-handler pattern** — the community convention of one thin trigger per object delegating to a testable handler class; not an official Salesforce standard.
- **`WITH USER_MODE` / `WITH SYSTEM_MODE`** — the API 67.0+ replacement for `WITH SECURITY_ENFORCED`, explicitly declaring whether a SOQL query enforces the running user's permissions or bypasses them.
- **Unlocked package** — a versioned, dependency-aware, upgradeable metadata artifact; the platform's closest equivalent to a real deployable build.
- **User mode** — the API 67.0+ default for Apex database operations: SOQL/SOSL/DML/`Database` methods enforce the running user's object, field, and record-level permissions automatically.

## Going deeper

- Read the current **Apex Developer Guide's governor limits page** directly rather than trusting a summarized table (including this one) — the numbers change with API version.
- Read the **Summer '26 release notes** on the API 67.0 security changes in full — the shift to user-mode Apex is the single highest-leverage fact in this course, and the notes have precise wording on edge cases flagged here as uncertain (Flows, anonymous Apex, process-invoked Apex).
- Read the **Large Data Volumes best-practices guide** before designing any object expected to grow past a few hundred thousand records — the selectivity thresholds and custom-index request process from rung 6 are covered there in full.
- Read the **`sf` CLI setup and migration guide** before running a deployment command copied from an older tutorial — it will confirm whether a given `sfdx` command has a direct `sf` equivalent.
- Read primary reporting on the profile-permission-retirement cancellation and the Workflow Rules/Process Builder end-of-support dates directly rather than a secondhand paraphrase — both are recent and consequential.
- Read a current trigger-handler library's documentation before adopting the pattern on a real project — bypass mechanisms and ordering control vary meaningfully between implementations, and this course intentionally didn't endorse one.
- Read the **DevOps Center** Salesforce Help page directly before writing setup steps around it, given the conflicting descriptions of its 2026 packaging model noted at rung 9 — check fresh rather than relying on this guide.
