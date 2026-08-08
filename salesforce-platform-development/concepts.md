# Salesforce Platform Development — Concepts

## The Route Up

Most engineers who struggle on Salesforce are not bad engineers. They are good engineers applying instincts that are correct everywhere else and wrong here. On a normal stack you own the process, the memory, the query planner, and the deploy; you optimize when you must and you fight the framework when it gets in the way. On Salesforce you own none of that. Your code runs inside a shared multi-tenant runtime that will terminate your transaction the moment it exceeds a fixed resource budget, your application is mostly *metadata interpreted at runtime* rather than compiled artifacts, half the behavior belongs to admins who configure it without you, and the whole org is upgraded three times a year on Salesforce's schedule.

So the ladder below is deliberately ordered around that reality rather than around a feature tour. It starts with the runtime's nature (rung 1) because every later constraint descends from multi-tenancy. It goes to the schema next (rung 2) because on this platform the data model *is* a large fraction of the application. Only then does it reach automation — declarative first (rung 3), then Apex (rung 4) — because reaching for code too early is the single most common junior mistake here. Governor limits (rung 5) come immediately after code, not at the end, because they are a design input rather than a performance topic. Selectivity (rung 6) follows because bulkified code still dies at volume. Security (rung 7) sits above both because the Summer '26 / API 67.0 shift to user-mode Apex made access control a *code* concern, not just an admin one. The UI layer (rung 8) comes after security because components call Apex and inherit its enforcement. Release engineering (rung 9) comes near the top because you cannot safely industrialize something you don't yet understand. And rung 10 is judgment: knowing when the answer is to build it somewhere else.

*Facts here are current as of Summer '26, API version 67.0. Re-verify version-sensitive claims against current release notes — Salesforce ships three releases a year.*

---

## 1. [Beginner] The Platform as a Constrained Multi-Tenant Runtime

**Cluster: One shared runtime, many orgs, metadata instead of binaries.**

**Handle: "Your code is a guest in someone else's process."**

Salesforce runs thousands of customer orgs on shared infrastructure. Your org is not a machine you were given; it is a logical tenant inside a runtime that other companies are using at the same moment. Everything follows from that. You get no shell, no filesystem, no persistent process, no control over the query planner, and no ability to run something for an hour. In exchange, you get an enormous amount of application behavior for free — a data layer, a UI framework, a security model, an API, a reporting engine — provided you express your application the way the platform expects.

The expression medium is **metadata**. Objects, fields, page layouts, Flows, permission sets, and even Apex classes are stored as metadata that the runtime interprets. This is why an "app" here can be built without deploying anything, and why the deployment story later (rung 9) is about moving *metadata* between orgs rather than shipping a binary. It is also why every component is **version-pinned**: an Apex class or an LWC bundle declares its own API version, so a platform release changes your component's behavior only when someone bumps that number. That property is a gift — upgrades are not flag days — and a trap, because a routine-looking version bump can be a semantic change (you will meet the sharpest example of this at rung 7).

Finally, the release cadence is not yours. Salesforce ships three seasonal releases a year — Spring, Summer, Winter. Summer '26 is current at API version 67.0, with production release weekends of May 9, June 5, and June 12, 2026; Winter '27 sandbox preview begins August 28, 2026, with orgs needing to be on a preview instance by August 27. Your org will be upgraded. Your job is to be ready.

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

Why this comes first: every irritating thing about Salesforce development is a direct consequence of this diagram. If you internalize "shared runtime, fixed budget, metadata-defined, upgraded on their schedule," the rest of the ladder stops feeling arbitrary.

---

## 2. [Beginner] Objects, Fields, and Relationships — The Schema Is the Application

**Cluster: Model the domain in metadata and most of the app appears.**

**Handle: "Choose the relationship and you have chosen the behavior."**

On most stacks, a schema is storage and the application logic lives above it. Here the schema carries behavior: choosing a field type determines validation and UI rendering, a formula field is computed logic, a validation rule is enforcement, and — most consequentially — the *relationship type* determines lifecycle, security, and available aggregation.

The core decision is **lookup versus master-detail**. A lookup is a loose reference: the child has its own owner, its own sharing, its own lifecycle, and survives the parent's deletion (or is nulled out). A master-detail declares ownership: the detail record has no independent owner, inherits the master's sharing, is deleted when the master is deleted, and unlocks **roll-up summary fields** on the parent. Getting this wrong is not a refactor — converting relationship types on a populated object is a data migration. Many-to-many is modelled with a **junction object** carrying two master-detail relationships.

Around that sit the rest of the schema vocabulary: standard objects (Account, Contact, Opportunity, Case) that come with substantial built-in behavior; custom objects and fields with the `__c` suffix and relationship fields with `__r`; record types and page layouts that vary presentation and picklists by business process; record IDs in 15-character case-sensitive or 18-character case-safe form. When you land in an unfamiliar org, reading the schema — objects, relationships, required fields, validation rules — tells you what the business actually does faster than reading any Apex.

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

Why here: rungs 3 and 4 are about *reacting to records changing*. You cannot reason about what a record-triggered Flow or a trigger does until you can see the object graph it is walking, and you cannot reason about sharing (rung 7) until you know which relationships inherit it.

---

## 3. [Novice] Declarative-First and the Real Clicks-vs-Code Boundary

**Cluster: Configuration is the default; code is the exception you justify.**

**Handle: "Code is the most expensive way to change a Salesforce org."**

The instinct that gets experienced engineers in trouble is writing Apex for problems the platform solves with configuration. Every line of Apex you add is a line the org's admin cannot change, that requires tests, that consumes CPU inside the shared transaction budget, and that someone must maintain across three upgrades a year. The platform's own answer to most automation is **Flow**.

Know the current state precisely: **Workflow Rules and Process Builder reached end of support on December 31, 2025**. Existing automations still execute but receive no bug fixes, and **Flow Builder is the only supported declarative automation tool for new work**. Salesforce ships a "Migrate to Flow" tool in Setup. So in a real org you will find three generations of automation layered on the same object, and part of your job is consolidation rather than addition.

The decision boundary is not "simple versus complex," it is about *who owns the change and what the failure mode is*:

- **Declarative (Flow)** wins for record updates, field derivations, approvals, notifications, screen-based data capture, and branching that business stakeholders will want to tweak. The owner is the admin. The failure mode is a runtime fault that's harder to unit test.
- **Code (Apex)** wins for complex bulk processing, transactional integrity across many objects, integration callouts with real error handling and retries, reusable domain services, and anything that needs version control, code review, and automated tests. The owner is the developer. The failure mode is maintenance debt and governor consumption.

The non-negotiable technical fact underneath the debate: **Flows and Apex run in the same transaction and share the same governor budget.** A "clicks not code" solution does not get a separate allowance. Ten record-triggered Flows on one object plus a trigger plus roll-up recalculation all draw on the same 100 SOQL queries and 10,000 ms of CPU. *(Flow-specific limit numbers — elements per interview and the like — should be verified in current docs rather than quoted from memory.)*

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

Why here: this rung sits *before* Apex on purpose. If you learn Apex first you will use it for everything, and you will be the reason the org needs a developer for a picklist change.

---

## 4. [Novice] Apex, Triggers, and the Handler Pattern

**Cluster: Java-like code in a bulk-first execution context.**

**Handle: "A trigger never fires for one record. Write it as if it never will."**

Apex is a strongly typed, Java-flavored language with first-class SOQL and DML built into the syntax. Its surface is easy for an experienced engineer. Its *execution context* is the part that catches people out.

The central fact: **a trigger fires once per batch of up to 200 records**, not once per record. A UI save gives you one record; a data load, an API integration, or a Flow bulk update gives you 200 at a time. Code written against `Trigger.new[0]` works in the sandbox and destroys the first real import. Every trigger must be written for collections from the first line.

The context model matters too. `before` triggers let you mutate the incoming records in memory — no DML required, and no re-entrancy — which is the right place for defaulting and derivation on the same record. `after` triggers see committed IDs and are the right place for DML against *related* records, and for anything needing the record's ID. `Trigger.new`, `Trigger.old`, `Trigger.newMap`, and `Trigger.oldMap` give you the before/after view for change detection.

Structurally, the community converged on the **trigger-handler pattern**: one trigger per object whose entire body delegates to a handler class, with the handler holding the logic in testable methods and often exposing a bypass switch. This is a *widely adopted community convention* — its lineage runs through Kevin O'Hara's framework and successors like the Trigger Actions Framework — **not a documented Salesforce standard**. Adopt it because it makes ordering explicit, logic unit-testable, and recursion controllable, not because a docs page told you to.

Testing is mandatory, not optional: **75% Apex code coverage org-wide is required to deploy to production, and every trigger needs at least one covered line.** Coverage is a gate, not a goal — meaningful assertions and 200-record bulk tests are what actually protect you.

One fact to lodge now because it becomes critical at rung 7: **Apex triggers always run in system mode and cannot declare sharing or access modes.** Whatever changes at API 67.0 about user-mode defaults, triggers are the exception.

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

Why here: you now have the language and the shape. Rung 5 tells you what it costs.

---

## 5. [Intermediate] Governor Limits as the Defining Constraint

**Cluster: A fixed per-transaction budget you design around, never raise.**

**Handle: "Limits are not a performance problem. They are the specification."**

This is the rung that separates people who can write Apex from people who can be trusted with an org. Because the runtime is shared (rung 1), Salesforce enforces hard per-transaction resource ceilings. Exceed one and the transaction throws an uncatchable-in-practice limit exception and rolls back. **These limits are not adjustable — support cannot raise them.**

The numbers to internalize (per transaction, from the Apex Developer Guide):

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

Plus: **50 `@future` calls** per transaction; **50 `System.enqueueJob` calls** synchronously but **only 1 from an async context**; and a maximum of **100 Apex classes scheduled concurrently org-wide** (5 in Developer Edition). One trap worth memorizing: **scheduled Apex runs under *synchronous* limits despite being asynchronous.**

Two disciplines follow. First, **bulkification**: never put SOQL or DML inside a loop. Query once into a `Map<Id, SObject>`, loop over memory, accumulate into a `List`, and perform one DML at the end. This is not an optimization; it is the only way code survives a 200-record batch.

Second, **choosing an async boundary**. Moving work into `@future`, Queueable, Batch, or Scheduled Apex gives it a *fresh* limit context with a higher ceiling — that is the real reason to go async, more than "it's slow." Each carries tradeoffs: `@future` is fire-and-forget with primitive-only parameters; Queueable takes objects and can chain; Batch processes large record sets in chunks; Scheduled runs on a cron but under sync limits. *(Batch scope sizing, `Database.Stateful` semantics, max active batch jobs, Queueable chain depth, Platform Event limits, and Bulk API 2.0 limits should be verified in current docs before you design against specific numbers.)*

The mature move is to *budget the whole transaction*, not just your code. Your trigger shares its 100 queries with every other trigger, Flow, roll-up, and sharing recalculation firing on that save.

**Handle exercise:** take one save on a busy object and enumerate everything that fires. Add up the SOQL and DML. If you cannot do this, you do not yet know whether your next feature fits.

---

## 6. [Intermediate] SOQL, SOSL, and Selectivity at Volume

**Cluster: Bulkified code still dies if the query cannot use an index.**

**Handle: "Sandbox-fast means nothing. Ask the Query Plan."**

Rung 5 keeps you under the *query count* limit. This rung keeps each query from timing out. SOQL is a relationship-aware query language over your objects: child-to-parent traversal through `__r` fields, parent-to-child subqueries, aggregate functions, and relationship filters. SOSL is the text-search cousin — full-text across multiple objects at once, capped at 20 per transaction, and the right tool when the user is searching rather than filtering.

The concept that matters most at scale is **selectivity**. Salesforce's optimizer will use an index only if your filter targets a small enough fraction of the object:

- **Standard index**: under **30% of the first million records**, and **15% beyond that**, capped at **1,000,000 targeted records**.
- **Custom index**: under **10% of the first million records**, and **5% beyond**, capped at **333,333 targeted records**.

Fields marked **Unique or External ID are automatically indexed**. Filters that defeat indexes include leading wildcards, negative operators (`!=`, `NOT`), `null` checks on some field types, and formula fields that aren't deterministic. When a query is non-selective on a large object, the optimizer falls back to a **full table scan**, and past a few million rows that means a timeout — in production only, because your sandbox never had enough rows to notice.

The tool that ends the guessing is the **Query Plan** in the Developer Console: it shows the plan cardinality and whether an index or a table scan was chosen. Run it against your worst queries before you ship, not after the incident.

At genuine large-data-volume scale the conversation widens: custom indexes requested through support, skinny tables, archiving or off-platform storage for cold data, deferring sharing recalculation during loads, and designing filters around indexed fields from the start. The architectural point is that **data volume is a design input at schema time** (rung 2), not something you tune later.

---

## 7. [Advanced] The Security Model and the v67 User-Mode Shift

**Cluster: Object, field, and record access composed from several independent layers — now enforced in Apex by default.**

**Handle: "Two questions: can you see the object/field, and can you see this row?"**

Salesforce access control is layered, and the layers answer different questions. Conflating them is the most common source of confusion.

**Object and field permissions** — what *kinds* of things you can touch — come from **profiles**, **permission sets**, and **permission set groups** (which can *mute* individual permissions). Every user has exactly one profile and any number of permission sets, and access is the union. **Field-level security (FLS)** is an independent axis controlling read/edit per field.

**Record access** — which *rows* — is a separate stack. **Org-wide defaults (OWD)** set the restrictive baseline per object (Private, Public Read Only, Public Read/Write, or Controlled by Parent). Access is then *opened up* by the **role hierarchy** (managers see subordinates' records), **sharing rules** (criteria- or owner-based), **manual sharing**, **Apex-managed sharing**, and team/territory mechanisms. The mental model is: OWD locks it down, everything else grants.

A correction you must carry, because a lot of 2023–2025 material is now wrong: **the retirement of permissions on profiles was CANCELLED.** Announced in January 2023 targeting Spring '26, Salesforce officially cancelled enforcement on **June 6, 2026**, citing customer feedback and feature gaps. Profiles continue to support permissions with **no end-of-life date**. Salesforce still *recommends* a permission-set-led model — that guidance stands — but "profiles are being retired" is a false statement today.

Then the big one. **From API version 67.0, Apex database operations run in USER MODE by default.** SOQL, SOSL, DML, and `Database` methods enforce the running user's object permissions, field-level security, and sharing rules, where prior versions defaulted to system mode. Consequences:

- **A class compiled at 67.0 with no sharing keyword now defaults to `with sharing`** (previously it behaved as `without sharing` in most entry-point cases).
- **`WITH SECURITY_ENFORCED` no longer compiles at 67.0+.** Its replacement is **`WITH USER_MODE`** (with `WITH SYSTEM_MODE` as the explicit opt-out), which handles polymorphic fields, checks the WHERE clause, and reports *every* FLS violation rather than only the first.
- **Bumping an existing class to v67 is a security-behavior change, not a no-op.** The same code can silently return **fewer rows** or throw on fields the running user cannot see. Treat version bumps as a change requiring tests run as a restricted user.
- **Apex triggers always run in system mode** and cannot declare sharing or access modes. Do not tell anyone triggers inherit user mode in v67.

*(Whether the v67 user-mode default applies identically to Flows, process-invoked Apex, or anonymous Apex is not confirmed — only classes, plus the trigger exception. Don't assert it.)*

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

Why here: security had to come after Apex and SOQL because in v67 it *is* an Apex and SOQL concern. And it must come before the UI layer, because components call Apex and inherit whatever enforcement that Apex declares.

---

## 8. [Advanced] Lightning Web Components, and the Legacy You Inherit

**Cluster: Standards-based components on top of the platform's data layer.**

**Handle: "Build LWC for new work. Interoperate with what's already there — none of it is being removed."**

**Lightning Web Components** are the modern UI layer: a bundle of standards-based JavaScript, an HTML template, and a `.js-meta.xml` configuration file, running on the browser's own web-components primitives with a thin framework layer. The developer-facing model is familiar — reactive properties, lifecycle hooks, composition, and events for child-to-parent communication.

What's platform-specific is how components get data. **Lightning Data Service** with `@wire` adapters gives you record reads and writes with shared caching, automatic FLS handling, and no Apex at all — this is the preferred path for straightforward record work. When you need real logic you call **imperative Apex** from a `@AuraEnabled` method, which drops you straight back into rung 5's limits and rung 7's user-mode enforcement.

Two current details worth pinning: an LWC bundle must declare `<apiVersion>67.0</apiVersion>` in its `.js-meta.xml` to receive new-release features, and **Lightning Web Security now blocks the `data:` URI scheme** — use `blob:` instead. On the Apex side, v67 added triple-quoted (`'''`) multiline string literals and `String.template()` with `${named}` interpolation, both of which make component-facing code less painful.

Now the legacy, stated accurately because the internet is full of wrong claims here. **Aura is NOT deprecated** and has no announced end-of-life; net-new platform investment is LWC-first, but Aura components keep working and LWCs can be composed inside them. **Visualforce is not deprecated either** — Summer '26 added *mandatory HTTPS enforcement* for custom domains and Visualforce pages, which is the signature of a technology being actively maintained, not sunset. Treat both as **legacy you inherit and interoperate with**, and route new work to LWC without promising anyone a rewrite deadline that doesn't exist.

The judgment layer above all of this: before building any custom component, identify the standard capability you'd be replacing. Lightning App Builder, standard record pages, list views, and Dynamic Forms cover an enormous amount of what people write components for.

---

## 9. [Expert] Deployment, Packaging, and Data Migration

**Cluster: Moving metadata and data between orgs, repeatably.**

**Handle: "The repo is the source of truth, not the org."**

The naive Salesforce lifecycle is: change things in a sandbox by clicking, assemble a change set, click through validation, deploy on a Friday night, hope. It works until it doesn't, and it has no diff, no review, and no history.

The modern model is **source-tracked development**. Metadata lives in a git repo in source format; developers work in **scratch orgs** or source-tracked sandboxes; CI deploys and runs Apex tests against the **75% coverage gate**; releases are reviewable diffs. The tool is the **`sf` CLI (v2)**, released weekly on Wednesdays. The predecessor **`sfdx` (v7) is deprecated** — it entered maintenance mode on July 12, 2023 with a last stable of `7.209.6` — so any `sfdx force:...` command you find in a blog post is dead syntax. Also new in Summer '26: the CLI **strips access tokens and passwords from `org display` and `org list --json`**; retrieve them deliberately with `sf org auth show-access-token`.

For packaging, **unlocked packages** give you versioned, dependency-aware units of metadata with an upgrade path — the closest thing the platform has to a real artifact. **Change sets are not retired and no retirement has been announced**, but Salesforce explicitly recommends graduating from the org-to-org model to source-tracked development, unlocked packages, or **DevOps Center**. *(DevOps Center's 2026 packaging model is genuinely unclear — Salesforce Help still titles its page "DevOps Center (Managed Package)" while vendor material describes a switch-on capability. Verify before writing setup steps. Likewise verify sandbox refresh intervals, sandbox storage limits, and which editions entitle unlocked packages or Dev Pro sandboxes.)*

**Data migration** is the other half and is usually underestimated. The essentials: load in relationship dependency order (parents before children); use **External ID fields with upsert** so loads are idempotent and re-runnable without duplicates; disable or defer automation (triggers, Flows, sharing recalculation) during bulk loads and re-enable deliberately; watch the DML row limits from rung 5 and the selectivity effects from rung 6; and reconcile record counts and spot-check relationships afterward. A migration that cannot be re-run safely is a migration you will do at 3am.

*(`@IntegrationTest` is Developer Preview and Elastic Async Limits are Beta — do not present either as GA or production-safe.)*

---

## 10. [Master] Architect Judgment — Extend, Integrate, or Build Outside

**Cluster: Choosing what belongs on the platform at all.**

**Handle: "The best Salesforce architecture decision is usually about what you didn't build there."**

Everything below this rung makes you capable of building on the platform. This rung is about knowing when not to. The failure mode of a strong Salesforce developer is that the platform becomes the answer to every question, and five years later the org contains a nightly batch job doing warehouse work, a customer-facing high-traffic page, and a per-record integration that burns callouts.

The judgment runs along a few axes:

**Grain.** Salesforce is excellent at record-centric business process with human workflow, declarative surface admins can own, and a rich security model. It is poor at heavy compute, high-throughput streaming, low-latency public traffic, and large unstructured data. Match the shape to the platform, not the platform to the shape.

**Limits and cost.** Rung 5's per-transaction budget is a hard architectural ceiling, not a tuning knob. Data storage is priced. Licenses are priced per user. A design that needs a million-record scan per request is not a Salesforce design.

**Ownership and cadence.** The org is a shared substrate — your trigger runs alongside everyone else's automation, and it will be upgraded three times a year. Code you write is code an admin cannot change. Sometimes the correct architecture is the one that keeps the change in configuration even at a small technical cost.

When you go off-platform, know the integration surface and its retirements. **Salesforce Functions was retired January 31, 2025** — it is not an option. **Platform API versions 21.0–30.0 are already retired** and calls fail today; **31.0–40.0 are deprecated in Summer '27 and fully retired in Summer '28** (~June 1, 2028), so integrations must be on **41.0 or later**. **SOAP API `login()` for versions 31.0–64.0 retires in Summer '27** — migrate to OAuth flows and External Client Apps (SOAP API in 67.0 now accepts JWT access tokens in the `sessionId` header). What remains: REST and SOAP APIs, **Platform Events** and **Change Data Capture** for event-driven integration, External Services for declarative API invocation, and External Objects for federated data that never lands in the org.

Finally, keep the product map current, because naming churn is how architects get caught out. **Data Cloud was renamed "Data 360"** in October 2025 at Dreamforce, under the **"Agentforce 360"** umbrella; its lineage runs Customer 360 Audiences → Salesforce CDP → Marketing Cloud CDP → Genie → Data Cloud → Data 360. The developer AI extension went **Einstein for Developers → Agentforce for Developers → Agentforce Vibes** — name the chain, but hedge on the present-day label, since one Salesforce docs page for it is already marked "(Deprecated)."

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

**Handle exercise:** take your last three Salesforce builds. For each, write the alternative you rejected and the *specific threshold* — record volume, latency budget, or who owns the change — at which that alternative would have won. If you can't name a threshold, you made the decision by habit, not judgment.

---

See also: [Rubric — the 1–10 self-assessment](./rubric.md).
