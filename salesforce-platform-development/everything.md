Salesforce Platform Development. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/high-level-lesson.md)
5. [Platform As Constrained Runtime](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/lessons/L01-platform-as-constrained-runtime.md)
6. [Schema Is The Application](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/lessons/L02-schema-is-the-application.md)
7. [Declarative First And The Flow Boundary](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/lessons/L03-declarative-first-and-the-flow-boundary.md)
8. [Apex Triggers And The Handler Pattern](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/lessons/L04-apex-triggers-and-the-handler-pattern.md)
9. [Governor Limits By Design](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/lessons/L05-governor-limits-by-design.md)
10. [Soql Sosl And Selectivity](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/lessons/L06-soql-sosl-and-selectivity.md)
11. [Security Model And User Mode](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/lessons/L07-security-model-and-user-mode.md)
12. [Lwc And Inherited Legacy Ui](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/lessons/L08-lwc-and-inherited-legacy-ui.md)
13. [Deployment Packaging And Data Migration](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/lessons/L09-deployment-packaging-and-data-migration.md)
14. [Extend Integrate Or Build Outside](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/lessons/L10-extend-integrate-or-build-outside.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/salesforce-platform-development/dictionary.md)


Part 1. Index.

Salesforce Platform Development.
Building on the Salesforce platform as a developer.

The ladder.
The Platform as a Constrained Multi Tenant Runtime, Why Salesforce is a shared metadata driven runtime rather than an app server, and how every later constraint descends from that.
Objects, Fields, and Relationships, The Schema Is the Application, Modeling the domain in metadata, where relationship choice determines lifecycle, sharing, and aggregation.
Declarative First and the Real Clicks vs Code Boundary, Flow as the only supported declarative automation tool, and the honest decision rule for when code is justified.
Apex, Triggers, and the Trigger Handler Pattern, Writing Apex for a bulk first execution context, with one trigger per object delegating to a testable handler.
Governor Limits as the Defining Constraint, The fixed per transaction budget, bulkification as the only survivable style, and async as a fresh limit context.
SOQL, SOSL, and Query Selectivity at Volume, Relationship queries, index selectivity thresholds, and why a sandbox fast query times out in production.
The Security Model and the v67 User Mode Shift, Object/field permissions, record access, and the API 67.0 change that made Apex enforce them by default.
Lightning Web Components and the Legacy UI You Inherit, LWC as the modern UI layer over Lightning Data Service and Apex, with Aura and Visualforce as maintained legacy.
Release Engineering, Packaging, and Data Migration, Source tracked development with the sf CLI, unlocked packages versus change sets, and idempotent data loads.
Architect Judgment, Extend, Integrate, or Build Outside, Deciding what belongs on the platform, what belongs beside it, and how the two connect without hitting retirements.

Reference.
Rubric, rate yourself 1 10
Concepts, the route up
Dictionary, every term
Tools, the instrument panel
Debug, the debugging playbook
High level lesson, the whole guide as one standalone file


Part 2. Rubric.

Salesforce Platform Development, Rubric.

Salesforce is not an application server you deploy code onto. It is a multi tenant, metadata driven runtime that you configure into an application, and it enforces its constraints on you at runtime whether or not you designed for them. An experienced engineer arriving in a Salesforce org usually fails in one of two predictable ways: writing normal object oriented code that dies on governor limits the first time it meets real data volumes, or writing Apex for problems the platform already solves declaratively and thereby creating maintenance surface nobody else on the team can touch. This rubric measures the difference between someone who can make the org do something and someone who can be trusted with the org: whether you design within the limits rather than fighting them, whether you can read a schema as an application, whether you know which of the platform's many overlapping automation and security mechanisms is the right one, and whether you can tell when the right answer is to not build it on Salesforce at all.

Score yourself on what you can do under production conditions, a shared org, other people's triggers already firing, data volumes past a million rows, and a release that has to deploy without breaking anyone.

(Platform facts here are current as of Summer '26, API version 67.0. Salesforce ships three releases a year; always re verify version sensitive behavior against the current release notes.)

Honest signals you are stuck between levels.

Stuck between 1 and 2, You can navigate Setup but you build the schema the way you'd design a Postgres schema: junction tables everywhere, lookups where the domain clearly means ownership, no roll ups. You are surprised that deleting a parent deleted the children, or that a roll up summary field isn't available on the relationship you chose. Fix: pick master detail versus lookup by asking "does this child have an independent life and owner?" before anything else.

Stuck between 2 and 3, Your first instinct for every requirement is a trigger. You've written Apex to do a field update that a record triggered Flow does in four clicks, and the admin who owns the org can no longer change it without you. Alternatively you've gone the other way and built a Flow with fifteen branches and a loop doing DML that nobody can debug. Fix: write the decision rule down, per requirement, and make yourself justify code in writing.

Stuck between 3 and 4, Your triggers work in the UI and fail on data loads. You write logic assuming one record, use, or put all the logic in the trigger body itself. You also don't yet distinguish before and after context, so you're doing an extra DML to set a field on the record that just fired the trigger. Fix: force yourself to test with 200 record inserts, always.

Stuck between 4 and 5, You can bulkify a trigger you're writing, but you can't predict which existing transaction will blow up. You hit and add a call to make the error go away rather than finding the query in a loop. You don't know that scheduled Apex is on synchronous limits. Fix: read the limits list until you can recite it, then trace one real transaction's whole automation chain, triggers, flows, roll ups, sharing recalculation, and add up its cost.

Stuck between 5 and 6, Your code is bulkified and still times out in production. You test only in a sandbox with a few thousand rows, so every query looks fast. You've never opened the Query Plan tool, and you filter on formula fields or with leading wildcards without realizing you've forced a full scan. Fix: get a realistic volume sandbox, run Query Plan on your five worst queries, and learn the selectivity thresholds as numbers.

Stuck between 6 and 7, You treat security as "the admin's problem." You can't explain how org wide defaults, role hierarchy, and sharing rules compose to produce a given user's record visibility, and you've never checked what your Apex returns for a low privilege user. The clearest tell in 2026: you still write, or you bump a class to API 67.0 as a routine cleanup without expecting behavior to change. Fix: pick one class, bump it to 67.0 deliberately, and run its tests as a restricted user.

Stuck between 7 and 8, You can build LWCs that work but you reimplement things the platform gives you: hand rolled record forms instead of Lightning Data Service, custom pages where App Builder configuration would do. Or you inherit Visualforce and either refuse to touch it or announce a rewrite, when the honest answer is that it isn't going anywhere and interoperation is cheaper. Fix: before building a component, find the standard capability you'd be replacing and state why it's insufficient.

Stuck between 8 and 9, You develop in a sandbox UI and deploy with change sets, and every release involves someone clicking through a component list at 9pm. You have no repo of record, so the org is the source of truth and nobody can review a diff. You still type. Fix: put one small piece of the org into a source tracked repo with sf CLI and CI run tests, end to end, before arguing about packaging strategy.

Stuck between 9 and 10, You are technically excellent on platform and reflexively solve every problem there, so the org has accumulated a nightly batch job doing work that belongs in a data warehouse, or a customer facing high traffic page served by Visualforce. Conversely, you may over correct and push everything to a middleware layer, leaving admins unable to change anything and the platform paying for licenses it isn't using. The tell is that you can argue for your architecture but can't state the conditions under which it would be the wrong one. Fix: for your last three builds, write the alternative you rejected and the specific threshold, volume, latency, or ownership, at which it would have won.

See also: Concepts, the route up.


Part 3. Concepts.

Salesforce Platform Development, Concepts.

The Route Up.

Most engineers who struggle on Salesforce are not bad engineers. They are good engineers applying instincts that are correct everywhere else and wrong here. On a normal stack you own the process, the memory, the query planner, and the deploy; you optimize when you must and you fight the framework when it gets in the way. On Salesforce you own none of that. Your code runs inside a shared multi tenant runtime that will terminate your transaction the moment it exceeds a fixed resource budget, your application is mostly metadata interpreted at runtime rather than compiled artifacts, half the behavior belongs to admins who configure it without you, and the whole org is upgraded three times a year on Salesforce's schedule.

So the ladder below is deliberately ordered around that reality rather than around a feature tour. It starts with the runtime's nature (rung 1) because every later constraint descends from multi tenancy. It goes to the schema next (rung 2) because on this platform the data model is a large fraction of the application. Only then does it reach automation, declarative first (rung 3), then Apex (rung 4), because reaching for code too early is the single most common junior mistake here. Governor limits (rung 5) come immediately after code, not at the end, because they are a design input rather than a performance topic. Selectivity (rung 6) follows because bulkified code still dies at volume. Security (rung 7) sits above both because the Summer '26 / API 67.0 shift to user mode Apex made access control a code concern, not just an admin one. The UI layer (rung 8) comes after security because components call Apex and inherit its enforcement. Release engineering (rung 9) comes near the top because you cannot safely industrialize something you don't yet understand. And rung 10 is judgment: knowing when the answer is to build it somewhere else.

Facts here are current as of Summer '26, API version 67.0. Re verify version sensitive claims against current release notes, Salesforce ships three releases a year.
Beginner The Platform as a Constrained Multi Tenant Runtime.

Cluster: One shared runtime, many orgs, metadata instead of binaries.

Handle: "Your code is a guest in someone else's process."

Salesforce runs thousands of customer orgs on shared infrastructure. Your org is not a machine you were given; it is a logical tenant inside a runtime that other companies are using at the same moment. Everything follows from that. You get no shell, no filesystem, no persistent process, no control over the query planner, and no ability to run something for an hour. In exchange, you get an enormous amount of application behavior for free, a data layer, a UI framework, a security model, an API, a reporting engine, provided you express your application the way the platform expects.

The expression medium is metadata. Objects, fields, page layouts, Flows, permission sets, and even Apex classes are stored as metadata that the runtime interprets. This is why an "app" here can be built without deploying anything, and why the deployment story later (rung 9) is about moving metadata between orgs rather than shipping a binary. It is also why every component is version pinned: an Apex class or an LWC bundle declares its own API version, so a platform release changes your component's behavior only when someone bumps that number. That property is a gift, upgrades are not flag days, and a trap, because a routine looking version bump can be a semantic change (you will meet the sharpest example of this at rung 7).

Finally, the release cadence is not yours. Salesforce ships three seasonal releases a year, Spring, Summer, Winter. Summer '26 is current at API version 67.0, with production release weekends of May 9, June 5, and June 12, 2026; Winter '27 sandbox preview begins August 28, 2026, with orgs needing to be on a preview instance by August 27. Your org will be upgraded. Your job is to be ready.

Why this comes first: every irritating thing about Salesforce development is a direct consequence of this diagram. If you internalize "shared runtime, fixed budget, metadata defined, upgraded on their schedule," the rest of the ladder stops feeling arbitrary.
Beginner Objects, Fields, and Relationships, The Schema Is the Application.

Cluster: Model the domain in metadata and most of the app appears.

Handle: "Choose the relationship and you have chosen the behavior."

On most stacks, a schema is storage and the application logic lives above it. Here the schema carries behavior: choosing a field type determines validation and UI rendering, a formula field is computed logic, a validation rule is enforcement, and, most consequentially, the relationship type determines lifecycle, security, and available aggregation.

The core decision is lookup versus master detail. A lookup is a loose reference: the child has its own owner, its own sharing, its own lifecycle, and survives the parent's deletion (or is nulled out). A master detail declares ownership: the detail record has no independent owner, inherits the master's sharing, is deleted when the master is deleted, and unlocks roll up summary fields on the parent. Getting this wrong is not a refactor, converting relationship types on a populated object is a data migration. Many to many is modelled with a junction object carrying two master detail relationships.

Around that sit the rest of the schema vocabulary: standard objects (Account, Contact, Opportunity, Case) that come with substantial built in behavior; custom objects and fields with the c suffix and relationship fields with r; record types and page layouts that vary presentation and picklists by business process; record IDs in 15 character case sensitive or 18 character case safe form. When you land in an unfamiliar org, reading the schema, objects, relationships, required fields, validation rules, tells you what the business actually does faster than reading any Apex.

Why here: rungs 3 and 4 are about reacting to records changing. You cannot reason about what a record triggered Flow or a trigger does until you can see the object graph it is walking, and you cannot reason about sharing (rung 7) until you know which relationships inherit it.
Novice Declarative First and the Real Clicks vs Code Boundary.

Cluster: Configuration is the default; code is the exception you justify.

Handle: "Code is the most expensive way to change a Salesforce org."

The instinct that gets experienced engineers in trouble is writing Apex for problems the platform solves with configuration. Every line of Apex you add is a line the org's admin cannot change, that requires tests, that consumes CPU inside the shared transaction budget, and that someone must maintain across three upgrades a year. The platform's own answer to most automation is Flow.

Know the current state precisely: Workflow Rules and Process Builder reached end of support on December 31, 2025. Existing automations still execute but receive no bug fixes, and Flow Builder is the only supported declarative automation tool for new work. Salesforce ships a "Migrate to Flow" tool in Setup. So in a real org you will find three generations of automation layered on the same object, and part of your job is consolidation rather than addition.

The decision boundary is not "simple versus complex," it is about who owns the change and what the failure mode is:
Declarative (Flow) wins for record updates, field derivations, approvals, notifications, screen based data capture, and branching that business stakeholders will want to tweak. The owner is the admin. The failure mode is a runtime fault that's harder to unit test.
Code (Apex) wins for complex bulk processing, transactional integrity across many objects, integration callouts with real error handling and retries, reusable domain services, and anything that needs version control, code review, and automated tests. The owner is the developer. The failure mode is maintenance debt and governor consumption.

The non negotiable technical fact underneath the debate: Flows and Apex run in the same transaction and share the same governor budget. A "clicks not code" solution does not get a separate allowance. Ten record triggered Flows on one object plus a trigger plus roll up recalculation all draw on the same 100 SOQL queries and 10,000 ms of CPU. (Flow specific limit numbers, elements per interview and the like, should be verified in current docs rather than quoted from memory.)

Why here: this rung sits before Apex on purpose. If you learn Apex first you will use it for everything, and you will be the reason the org needs a developer for a picklist change.
Novice Apex, Triggers, and the Handler Pattern.

Cluster: Java like code in a bulk first execution context.

Handle: "A trigger never fires for one record. Write it as if it never will."

Apex is a strongly typed, Java flavored language with first class SOQL and DML built into the syntax. Its surface is easy for an experienced engineer. Its execution context is the part that catches people out.

The central fact: a trigger fires once per batch of up to 200 records, not once per record. A UI save gives you one record; a data load, an API integration, or a Flow bulk update gives you 200 at a time. Code written against works in the sandbox and destroys the first real import. Every trigger must be written for collections from the first line.

The context model matters too. before triggers let you mutate the incoming records in memory, no DML required, and no re entrancy, which is the right place for defaulting and derivation on the same record. after triggers see committed IDs and are the right place for DML against related records, and for anything needing the record's ID. Trigger.new, Trigger.old, Trigger.newMap, and Trigger.oldMap give you the before/after view for change detection.

Structurally, the community converged on the trigger handler pattern: one trigger per object whose entire body delegates to a handler class, with the handler holding the logic in testable methods and often exposing a bypass switch. This is a widely adopted community convention, its lineage runs through Kevin O'Hara's framework and successors like the Trigger Actions Framework, not a documented Salesforce standard. Adopt it because it makes ordering explicit, logic unit testable, and recursion controllable, not because a docs page told you to.

Testing is mandatory, not optional: 75% Apex code coverage org wide is required to deploy to production, and every trigger needs at least one covered line. Coverage is a gate, not a goal, meaningful assertions and 200 record bulk tests are what actually protect you.

One fact to lodge now because it becomes critical at rung 7: Apex triggers always run in system mode and cannot declare sharing or access modes. Whatever changes at API 67.0 about user mode defaults, triggers are the exception.

Why here: you now have the language and the shape. Rung 5 tells you what it costs.
Intermediate Governor Limits as the Defining Constraint.

Cluster: A fixed per transaction budget you design around, never raise.

Handle: "Limits are not a performance problem. They are the specification."

This is the rung that separates people who can write Apex from people who can be trusted with an org. Because the runtime is shared (rung 1), Salesforce enforces hard per transaction resource ceilings. Exceed one and the transaction throws an uncatchable in practice limit exception and rolls back. These limits are not adjustable, support cannot raise them.

The numbers to internalize (per transaction, from the Apex Developer Guide):

Plus: 50 calls per transaction; 50 System.enqueueJob calls synchronously but only 1 from an async context; and a maximum of 100 Apex classes scheduled concurrently org wide (5 in Developer Edition). One trap worth memorizing: scheduled Apex runs under synchronous limits despite being asynchronous.

Two disciplines follow. First, bulkification: never put SOQL or DML inside a loop. Query once into a, loop over memory, accumulate into a List, and perform one DML at the end. This is not an optimization; it is the only way code survives a 200 record batch.

Second, choosing an async boundary. Moving work into, Queueable, Batch, or Scheduled Apex gives it a fresh limit context with a higher ceiling, that is the real reason to go async, more than "it's slow." Each carries tradeoffs: is fire and forget with primitive only parameters; Queueable takes objects and can chain; Batch processes large record sets in chunks; Scheduled runs on a cron but under sync limits. (Batch scope sizing, Database.Stateful semantics, max active batch jobs, Queueable chain depth, Platform Event limits, and Bulk API 2.0 limits should be verified in current docs before you design against specific numbers.)

The mature move is to budget the whole transaction, not just your code. Your trigger shares its 100 queries with every other trigger, Flow, roll up, and sharing recalculation firing on that save.

Handle exercise: take one save on a busy object and enumerate everything that fires. Add up the SOQL and DML. If you cannot do this, you do not yet know whether your next feature fits.
Intermediate SOQL, SOSL, and Selectivity at Volume.

Cluster: Bulkified code still dies if the query cannot use an index.

Handle: "Sandbox fast means nothing. Ask the Query Plan."

Rung 5 keeps you under the query count limit. This rung keeps each query from timing out. SOQL is a relationship aware query language over your objects: child to parent traversal through r fields, parent to child subqueries, aggregate functions, and relationship filters. SOSL is the text search cousin, full text across multiple objects at once, capped at 20 per transaction, and the right tool when the user is searching rather than filtering.

The concept that matters most at scale is selectivity. Salesforce's optimizer will use an index only if your filter targets a small enough fraction of the object:
Standard index: under 30% of the first million records, and 15% beyond that, capped at 1,000,000 targeted records.
Custom index: under 10% of the first million records, and 5% beyond, capped at 333,333 targeted records.

Fields marked Unique or External ID are automatically indexed. Filters that defeat indexes include leading wildcards, negative operators (, NOT), null checks on some field types, and formula fields that aren't deterministic. When a query is non selective on a large object, the optimizer falls back to a full table scan, and past a few million rows that means a timeout, in production only, because your sandbox never had enough rows to notice.

The tool that ends the guessing is the Query Plan in the Developer Console: it shows the plan cardinality and whether an index or a table scan was chosen. Run it against your worst queries before you ship, not after the incident.

At genuine large data volume scale the conversation widens: custom indexes requested through support, skinny tables, archiving or off platform storage for cold data, deferring sharing recalculation during loads, and designing filters around indexed fields from the start. The architectural point is that data volume is a design input at schema time (rung 2), not something you tune later.
Advanced The Security Model and the v67 User Mode Shift.

Cluster: Object, field, and record access composed from several independent layers, now enforced in Apex by default.

Handle: "Two questions: can you see the object/field, and can you see this row?"

Salesforce access control is layered, and the layers answer different questions. Conflating them is the most common source of confusion.

Object and field permissions, what kinds of things you can touch, come from profiles, permission sets, and permission set groups (which can mute individual permissions). Every user has exactly one profile and any number of permission sets, and access is the union. Field level security (FLS) is an independent axis controlling read/edit per field.

Record access, which rows, is a separate stack. Org wide defaults (OWD) set the restrictive baseline per object (Private, Public Read Only, Public Read/Write, or Controlled by Parent). Access is then opened up by the role hierarchy (managers see subordinates' records), sharing rules (criteria or owner based), manual sharing, Apex managed sharing, and team/territory mechanisms. The mental model is: OWD locks it down, everything else grants.

A correction you must carry, because a lot of 2023, 2025 material is now wrong: the retirement of permissions on profiles was CANCELLED. Announced in January 2023 targeting Spring '26, Salesforce officially cancelled enforcement on June 6, 2026, citing customer feedback and feature gaps. Profiles continue to support permissions with no end of life date. Salesforce still recommends a permission set led model, that guidance stands, but "profiles are being retired" is a false statement today.

Then the big one. From API version 67.0, Apex database operations run in USER MODE by default. SOQL, SOSL, DML, and Database methods enforce the running user's object permissions, field level security, and sharing rules, where prior versions defaulted to system mode. Consequences:
A class compiled at 67.0 with no sharing keyword now defaults to (previously it behaved as in most entry point cases).
no longer compiles at 67.0+. Its replacement is (with as the explicit opt out), which handles polymorphic fields, checks the WHERE clause, and reports every FLS violation rather than only the first.
Bumping an existing class to v67 is a security behavior change, not a no op. The same code can silently return fewer rows or throw on fields the running user cannot see. Treat version bumps as a change requiring tests run as a restricted user.
Apex triggers always run in system mode and cannot declare sharing or access modes. Do not tell anyone triggers inherit user mode in v67.

(Whether the v67 user mode default applies identically to Flows, process invoked Apex, or anonymous Apex is not confirmed, only classes, plus the trigger exception. Don't assert it.)

Why here: security had to come after Apex and SOQL because in v67 it is an Apex and SOQL concern. And it must come before the UI layer, because components call Apex and inherit whatever enforcement that Apex declares.
Advanced Lightning Web Components, and the Legacy You Inherit.

Cluster: Standards based components on top of the platform's data layer.

Handle: "Build LWC for new work. Interoperate with what's already there, none of it is being removed."

Lightning Web Components are the modern UI layer: a bundle of standards based JavaScript, an HTML template, and a configuration file, running on the browser's own web components primitives with a thin framework layer. The developer facing model is familiar, reactive properties, lifecycle hooks, composition, and events for child to parent communication.

What's platform specific is how components get data. Lightning Data Service with adapters gives you record reads and writes with shared caching, automatic FLS handling, and no Apex at all, this is the preferred path for straightforward record work. When you need real logic you call imperative Apex from a method, which drops you straight back into rung 5's limits and rung 7's user mode enforcement.

Two current details worth pinning: an LWC bundle must declare in its to receive new release features, and Lightning Web Security now blocks the URI scheme, use instead. On the Apex side, v67 added triple quoted  multiline string literals and with interpolation, both of which make component facing code less painful.

Now the legacy, stated accurately because the internet is full of wrong claims here. Aura is NOT deprecated and has no announced end of life; net new platform investment is LWC first, but Aura components keep working and LWCs can be composed inside them. Visualforce is not deprecated either, Summer '26 added mandatory HTTPS enforcement for custom domains and Visualforce pages, which is the signature of a technology being actively maintained, not sunset. Treat both as legacy you inherit and interoperate with, and route new work to LWC without promising anyone a rewrite deadline that doesn't exist.

The judgment layer above all of this: before building any custom component, identify the standard capability you'd be replacing. Lightning App Builder, standard record pages, list views, and Dynamic Forms cover an enormous amount of what people write components for.
Expert Deployment, Packaging, and Data Migration.

Cluster: Moving metadata and data between orgs, repeatably.

Handle: "The repo is the source of truth, not the org."

The naive Salesforce lifecycle is: change things in a sandbox by clicking, assemble a change set, click through validation, deploy on a Friday night, hope. It works until it doesn't, and it has no diff, no review, and no history.

The modern model is source tracked development. Metadata lives in a git repo in source format; developers work in scratch orgs or source tracked sandboxes; CI deploys and runs Apex tests against the 75% coverage gate; releases are reviewable diffs. The tool is the sf CLI (v2), released weekly on Wednesdays. The predecessor sfdx (v7) is deprecated, it entered maintenance mode on July 12, 2023 with a last stable of, so any command you find in a blog post is dead syntax. Also new in Summer '26: the CLI strips access tokens and passwords from and; retrieve them deliberately with.

For packaging, unlocked packages give you versioned, dependency aware units of metadata with an upgrade path, the closest thing the platform has to a real artifact. Change sets are not retired and no retirement has been announced, but Salesforce explicitly recommends graduating from the org to org model to source tracked development, unlocked packages, or DevOps Center. (DevOps Center's 2026 packaging model is genuinely unclear, Salesforce Help still titles its page "DevOps Center (Managed Package)" while vendor material describes a switch on capability. Verify before writing setup steps. Likewise verify sandbox refresh intervals, sandbox storage limits, and which editions entitle unlocked packages or Dev Pro sandboxes.)

Data migration is the other half and is usually underestimated. The essentials: load in relationship dependency order (parents before children); use External ID fields with upsert so loads are idempotent and re runnable without duplicates; disable or defer automation (triggers, Flows, sharing recalculation) during bulk loads and re enable deliberately; watch the DML row limits from rung 5 and the selectivity effects from rung 6; and reconcile record counts and spot check relationships afterward. A migration that cannot be re run safely is a migration you will do at 3am.

( is Developer Preview and Elastic Async Limits are Beta, do not present either as GA or production safe.)
Master Architect Judgment, Extend, Integrate, or Build Outside.

Cluster: Choosing what belongs on the platform at all.

Handle: "The best Salesforce architecture decision is usually about what you didn't build there."

Everything below this rung makes you capable of building on the platform. This rung is about knowing when not to. The failure mode of a strong Salesforce developer is that the platform becomes the answer to every question, and five years later the org contains a nightly batch job doing warehouse work, a customer facing high traffic page, and a per record integration that burns callouts.

The judgment runs along a few axes:

Grain. Salesforce is excellent at record centric business process with human workflow, declarative surface admins can own, and a rich security model. It is poor at heavy compute, high throughput streaming, low latency public traffic, and large unstructured data. Match the shape to the platform, not the platform to the shape.

Limits and cost. Rung 5's per transaction budget is a hard architectural ceiling, not a tuning knob. Data storage is priced. Licenses are priced per user. A design that needs a million record scan per request is not a Salesforce design.

Ownership and cadence. The org is a shared substrate, your trigger runs alongside everyone else's automation, and it will be upgraded three times a year. Code you write is code an admin cannot change. Sometimes the correct architecture is the one that keeps the change in configuration even at a small technical cost.

When you go off platform, know the integration surface and its retirements. Salesforce Functions was retired January 31, 2025, it is not an option. Platform API versions 21.0, 30.0 are already retired and calls fail today; 31.0, 40.0 are deprecated in Summer '27 and fully retired in Summer '28 ( June 1, 2028), so integrations must be on 41.0 or later. SOAP API login for versions 31.0, 64.0 retires in Summer '27, migrate to OAuth flows and External Client Apps (SOAP API in 67.0 now accepts JWT access tokens in the sessionId header). What remains: REST and SOAP APIs, Platform Events and Change Data Capture for event driven integration, External Services for declarative API invocation, and External Objects for federated data that never lands in the org.

Finally, keep the product map current, because naming churn is how architects get caught out. Data Cloud was renamed "Data 360" in October 2025 at Dreamforce, under the "Agentforce 360" umbrella; its lineage runs Customer 360 Audiences becomes Salesforce CDP becomes Marketing Cloud CDP becomes Genie becomes Data Cloud becomes Data 360. The developer AI extension went Einstein for Developers becomes Agentforce for Developers becomes Agentforce Vibes, name the chain, but hedge on the present day label, since one Salesforce docs page for it is already marked "(Deprecated)."

Handle exercise: take your last three Salesforce builds. For each, write the alternative you rejected and the specific threshold, record volume, latency budget, or who owns the change, at which that alternative would have won. If you can't name a threshold, you made the decision by habit, not judgment.

See also: Rubric, the 1, 10 self assessment.


Part 4. High Level Lesson.

Salesforce Platform Development: A Standalone Mini Course.
Salesforce isn't a framework you install, it's a shared runtime you're a guest in, and every real constraint in the platform traces back to that one fact.

Tier: High level overview
Lesson handle: salesforce platform development/high level lesson

Intuition.

Picture an apartment building instead of a house. In a house, you own the wiring, the plumbing, the load bearing walls, you can knock one down if you're willing to deal with the consequences. In an apartment building, thousands of tenants share the same electrical grid, the same water pressure, the same structural frame, and a building manager enforces rules that exist precisely because everyone shares that infrastructure. You cannot run a space heater that trips the whole building's breaker. You cannot renovate in a way that weakens a wall your neighbor's ceiling depends on. And the building gets renovated on the landlord's schedule, three times a year, whether you're ready or not.

Salesforce is that apartment building. Your "org" is a unit inside a runtime that thousands of other companies are using at the same moment, on the same shared infrastructure. You don't get a server to yourself, a query planner you control, or a process you can run for an hour. What you get in exchange is enormous: a data layer, a UI framework, a full security model, an API surface, a reporting engine, and an automation layer, all built and maintained for you, provided you build the way the platform expects.

The thing most engineers get wrong when they arrive from a normal stack is applying instincts that are correct everywhere else and wrong here. On a normal stack, you optimize when you must and fight the framework when it's in your way. On Salesforce, the framework enforces fixed resource ceilings that will kill your code mid transaction the instant you exceed them, and there is no "fight it and win", there's only "design around it before you start."

This mini course climbs ten rungs, and the order is deliberate. It starts with the nature of the runtime itself, because everything else is a consequence of multi tenancy. It moves to the schema next, because on this platform the data model is a large fraction of the application, more than on most stacks, where the schema is just storage underneath the "real" logic. Only then does it reach automation: declarative tools first, because reaching for code too early is the single most common expensive mistake here, and code (Apex) second. Governor limits come immediately after code, not as a footnote at the end, but as a design input you should have in your head before you write your first trigger. Query selectivity follows, because bulkified code that respects governor limits can still die at volume if it can't use an index. Security comes after that, because a genuinely significant platform change, the shift to enforcing security by default inside Apex, turned access control from "an admin's job" into "a code concern." The UI layer comes next because components call into that same security enforced Apex. Release engineering comes near the top because you can't safely industrialize a system you don't yet understand. And the final rung is judgment: knowing when the right answer is to not build something on the platform at all.

One more thing worth saying up front: every component, an Apex class, an LWC bundle, declares its own API version, and the platform's behavior for that component only changes when someone bumps that number. Upgrades are not "flag days" where everything changes at once; they're opt in, per component. A routine looking version bump can quietly be a meaningful behavior change, and you'll meet the sharpest example of that at rung 7. Facts in this guide are current as of Summer '26, API version 67.0. Salesforce ships three releases a year (Spring, Summer, Winter), so re verify anything version sensitive against current release notes before relying on it.

What's actually happening.

Part 1, The platform as a constrained multi tenant runtime.

Salesforce runs thousands of customer orgs on shared infrastructure. Your org is not a machine handed to you; it's a logical tenant inside a runtime other companies are using right now. That single fact is the root cause of nearly everything that feels arbitrary about Salesforce development the first time you meet it: no shell, no filesystem, no long running process, no control over the query optimizer, and a hard ceiling on how much CPU and how many database round trips any one transaction can consume.

The medium you build in is metadata, not compiled binaries. Objects, fields, page layouts, Flows, permission sets, and even Apex classes are all stored as metadata that the runtime interprets at execution time. This is why you can build a meaningful "application" here without deploying anything in the traditional sense, you're configuring a shared interpreter, not shipping an executable. It's also why the deployment story later in this course (rung 9) is fundamentally about moving metadata between orgs rather than shipping artifacts the way you would on most stacks.

Because every component is version pinned to a specific API version, the platform can ship three releases a year without breaking your code out from under you, as long as you never touch that component's version number, its behavior is frozen. That's a genuine gift for stability. It's also a trap the moment you do bump a version, because you can inherit new default behavior you didn't ask for and might not notice until something in production behaves differently than it did in your sandbox.

The release cadence itself is not yours to control. Salesforce ships three seasonal releases a year, Spring, Summer, Winter. Summer '26 is current as of this writing, at API version 67.0, with production release weekends of May 9, June 5, and June 12, 2026. Winter '27 sandbox preview begins August 28, 2026, and orgs need to be on a preview instance by August 27. Your org will be upgraded on this schedule whether you've prepared for it or not; the job is to be ready, not to prevent it.

Everything below traces back to this diagram. If you internalize "shared runtime, fixed budget, metadata defined, upgraded on their schedule," the rest of this guide stops feeling like an arbitrary list of platform quirks and starts feeling like a coherent set of consequences.

Part 2, Objects, fields, and relationships: the schema is the application.

On most stacks, the database schema is storage, and the "real" application logic sits in a layer above it. On Salesforce, the schema itself carries behavior. Choosing a field type determines validation and how it renders in the UI. A formula field is computed logic that lives in metadata, not code. A validation rule is enforcement, declared, not written. And most consequentially, the type of relationship you pick between two objects determines lifecycle, security inheritance, and what kind of aggregation is even possible.

The central decision every time you model a relationship is lookup versus master detail. A lookup is a loose reference: the child record has its own owner, its own sharing rules, and its own independent lifecycle, deleting the parent either nulls out the lookup or is blocked, depending on configuration, but the child survives on its own terms. A master detail relationship is a declaration of ownership: the detail record has no independent owner of its own, it inherits the master's sharing rules wholesale, it is deleted automatically when the master is deleted, and, critically, it unlocks roll up summary fields on the parent, letting the parent aggregate (sum, count, min, max) values from its children declaratively, with no code. Getting this choice wrong on a populated object is not a quick refactor; converting relationship types after data exists is a real data migration project. When you need many to many, you model it with a junction object: a custom object carrying two master detail relationships, one to each side of the relationship.

Around that central decision sits the rest of the schema vocabulary you'll use constantly: standard objects (Account, Contact, Opportunity, Case) that arrive with substantial built in behavior already wired up; custom objects and custom fields, always suffixed c, with relationship fields suffixed r when you traverse them in a query; record types and page layouts, which let a single object present different fields and picklist values depending on which business process a record belongs to; and record IDs, which come in a 15 character case sensitive form and an 18 character case safe form (the extra three characters encode a checksum that makes case irrelevant for comparison).

Here's why this matters as much as it does practically: when you land in an org you've never seen, reading the schema, the objects, the relationships between them, which fields are required, what validation rules exist, will tell you what the business actually does faster than reading any of its Apex code. The schema is a large fraction of the application, in a way that isn't true on most other stacks. It's also a prerequisite for everything else: you can't reason sensibly about what a trigger or a record triggered Flow does (rungs 3 and 4) until you can see the object graph it's walking, and you can't reason about sharing and record access (rung 7) until you know which relationships inherit whose sharing settings.

Part 3, Declarative first, and the real clicks vs code boundary.

The instinct that gets experienced engineers into trouble here is reaching for Apex on problems the platform already solves with configuration. Every line of Apex you write is a line an admin cannot change without you, a line that requires tests, a line that consumes CPU and query budget inside the same shared transaction as everything else running on that record, and a line someone has to maintain across three platform upgrades a year. The platform's own default answer to "how do I automate this" is Flow.

Get the current state precise, because a lot of what circulates online is stale: Workflow Rules and Process Builder reached end of support on December 31, 2025. They still execute if they exist in an org already, but they receive no further bug fixes, and Flow Builder is now the only supported declarative automation tool for new work. Salesforce even ships a "Migrate to Flow" tool in Setup for exactly this reason. Practically, this means a real org you inherit will often have three generations of automation layered on the same object, old Workflow Rules, old Process Builder flows, and current Flow Builder automations, and part of your job when you touch that object is consolidation, not just addition.

The decision boundary between declarative and code is not "simple versus complex." It's about who owns the change and what the failure mode looks like when something goes wrong:
Declarative (Flow) is the right call for record updates, field derivations, approval processes, notifications, screen based data capture, and any branching logic that business stakeholders will realistically want to tweak themselves later. The owner is the admin. The failure mode is a runtime fault that's harder to unit test than code.
Code (Apex) is the right call for complex bulk processing, transactional integrity that spans many objects, integration callouts that need real error handling and retry logic, reusable domain services, and anything that genuinely benefits from version control, code review, and automated tests. The owner is the developer. The failure mode is maintenance debt and governor consumption that nobody's watching.

The fact underneath this whole debate that people forget in the moment: Flows and Apex execute inside the same transaction and draw from the same governor budget. Choosing "clicks not code" does not grant you a separate resource allowance. Ten record triggered Flows stacked on one object, plus a trigger, plus roll up summary recalculation, all draw from the same shared pool, the same 100 synchronous SOQL queries, the same 10,000 ms of CPU time, on a single save of that record. (Flow specific limit numbers, elements per interview and similar, should be verified against current documentation rather than quoted from memory; the shared transaction principle above is what's solid.)

This rung sits deliberately before Apex in the ladder. Learn Apex first and you will reach for it on everything, and you'll become the reason the org needs a developer on staff just to change a picklist.

Part 4, Apex, triggers, and the handler pattern.

Apex is a strongly typed, Java flavored language with SOQL and DML as first class syntax rather than library calls. Its surface is genuinely easy to pick up for anyone who's written Java or C. The part that catches experienced engineers out isn't the syntax, it's the execution context it runs in.

The single fact to internalize before you write a line of trigger code: a trigger fires once per batch of up to 200 records, not once per record. A single save from the UI happens to hand you one record, which is exactly why code that only handles one record looks correct in a sandbox, but a data import, an API integration, or a bulk Flow update hands you up to 200 records in one invocation. Code written against works perfectly in your sandbox and then breaks the very first real bulk import that hits it in production. Every trigger has to be written for a collection, from the first line, with no exceptions.

The context model inside a trigger matters just as much. before triggers let you mutate the incoming records in memory before they're written, no DML required to do it, and no re entrancy concerns, which makes them the right place for defaulting and derivation logic on the same record being saved. after triggers see the records with their now committed IDs, and are the right place for DML against related records, or for anything that specifically needs the saved record's ID. Trigger.new, Trigger.old, Trigger.newMap, and Trigger.oldMap give you the before/after views you need to detect what actually changed.

Structurally, the developer community converged on the trigger handler pattern: exactly one trigger per object, and that trigger's entire body does nothing but delegate to a handler class, where the handler holds the actual logic in testable methods and often exposes a bypass switch for administrative or migration scenarios. Be precise about what this pattern is: it is a widely adopted community convention, its lineage runs through Kevin O'Hara's early framework and later successors like the Trigger Actions Framework, not a documented Salesforce platform standard. Adopt it because it makes execution order explicit, makes logic unit testable in isolation from the trigger event, and makes recursion controllable, not because a Salesforce docs page told you to.

Testing here is not optional in the way it often is elsewhere: 75% Apex code coverage org wide is required just to deploy to production, and every trigger specifically needs at least one line of covered code. Treat that number as a floor, not a target, coverage without meaningful assertions protects nothing, and a test that never exercises a 200 record bulk scenario hasn't actually validated the thing that will break in production.

One fact to lodge in memory now, because it becomes load bearing at rung 7: Apex triggers always run in system mode and cannot declare sharing or access modes at all. Whatever changes about default security enforcement in newer API versions, triggers are the standing exception, don't let anyone tell you triggers inherit the newer user mode defaults, because they don't and structurally can't.

You now have the language and the shape code takes on this platform. The next rung tells you exactly what that code is allowed to cost.

Part 5, Governor limits as the defining constraint.

This is the rung that separates someone who can write Apex from someone you'd trust to be alone with a production org. Because the runtime is shared across every tenant (rung 1), Salesforce enforces hard, per transaction resource ceilings on everything your code does. Cross one, and the transaction throws a limit exception that's effectively uncatchable in practice and the whole transaction rolls back. These numbers are not adjustable, support will not raise them for you, ever. They are a fixed design constraint, the same way physical memory is a fixed constraint on an embedded device.

The numbers worth having memorized, per transaction, straight from the Apex Developer Guide:

On top of that table: 50 calls per transaction; 50 System.enqueueJob calls allowed synchronously but only 1 when you're already inside an async context (you can't chain queueables indefinitely without hitting that ceiling); and a maximum of 100 Apex classes scheduled concurrently org wide (only 5 in a Developer Edition org). One trap that catches people specifically because the name implies otherwise: Scheduled Apex runs under the synchronous limits, despite technically being asynchronous.

Two disciplines fall directly out of this table. First, bulkification: never put a SOQL query or a DML statement inside a loop, full stop. Query once, up front, into a; loop over that map in memory, which costs nothing against your budget; accumulate results into a List; and issue one DML statement at the end for the whole batch. This isn't a nice to have optimization, it is the only coding style that survives a 200 record batch without blowing the query or DML ceiling.

Second, choosing an async boundary deliberately. Moving work into, Queueable, Batch, or Scheduled Apex hands that work a fresh limit context with a higher ceiling, and that reset, more than raw speed, is the real reason to go asynchronous. Each option carries its own tradeoffs: is fire and forget and only accepts primitive parameters; Queueable accepts real objects and can chain into another queueable job; Batch Apex processes very large record sets in deliberate chunks; Scheduled Apex runs on a cron like schedule but, as noted above, still under synchronous limits. (Batch scope sizing, Database.Stateful semantics, the max number of active batch jobs, Queueable chain depth, Platform Event limits, and Bulk API 2.0 limits should all be verified against current docs before you design a system around specific numbers, those specifics weren't confirmed for this guide.)

The mature habit is budgeting the whole transaction, not just the code you personally wrote. Your trigger shares its 100 query, 10 second budget with every other trigger, every Flow, every roll up recalculation, and every sharing recalculation that also fires on that same save.

A concrete exercise worth doing on a real org: take one save on a busy object and enumerate everything that fires as a result, every trigger, every Flow, every roll up. Add up the SOQL and DML each one consumes. If you can't do this exercise for an object you work on regularly, you don't yet know whether your next feature actually fits inside its budget.

Part 6, SOQL, SOSL, and query selectivity at volume.

Rung 5 keeps you under the count of queries you're allowed to run. This rung is about a different failure mode entirely: a single query that's well within your count limit can still time out, because the platform's query optimizer refuses to use an index on it and falls back to scanning the whole table.

SOQL is the relationship aware query language over your objects: you traverse child to parent relationships through r suffixed fields, you write parent to child subqueries to pull related records in the same query, and you use aggregate functions and relationship filters much like SQL, minus arbitrary joins across unrelated objects. SOSL is the full text search cousin, it searches across multiple objects at once for a term, is capped at 20 uses per transaction, and is the right tool specifically when a user is searching rather than when your code is filtering on a known criterion.

The concept that matters most once an object has real volume is selectivity. Salesforce's query optimizer will only choose to use an index if your filter is estimated to target a small enough fraction of the object's total rows:
Standard index: selective under 30% of the first million records, and 15% of everything beyond that, with a hard cap of 1,000,000 targeted records regardless of percentage.
Custom index: a tighter bar, selective under 10% of the first million records, and 5% beyond that, capped at 333,333 targeted records.

Fields marked Unique or External ID get an index automatically, no extra configuration needed. Filters that quietly defeat an otherwise available index include leading wildcards in a LIKE clause, negative operators (, NOT), null checks on certain field types, and formula fields that aren't deterministic. When your query is non selective on a large object, the optimizer falls back to a full table scan, and once an object has a few million rows, that scan is a production timeout waiting to happen, one that never shows up in your sandbox, because your sandbox never had enough rows to trip the threshold in the first place.

The tool that turns this from a guessing game into a fact is the Query Plan feature in the Developer Console: point it at a query and it shows you the estimated plan cardinality and, critically, whether it chose an index or a full table scan. Run it against your worst, highest volume queries before you ship them, not after the production incident that follows from skipping this step.

At genuine large data volume scale, the conversation widens further: custom indexes requested through support for cases the automatic rules don't cover, "skinny tables" that strip a wide object down to just the indexed and frequently queried columns, archiving or moving cold data off platform entirely, deliberately deferring sharing recalculation during large bulk loads, and designing your filter fields to be indexed from the moment you design the schema, not retrofitted after the object already has millions of rows. The architectural point underneath all of this: data volume is a design input at schema time (back at rung 2), not something you tune your way out of after the fact once an object is already large.

Part 7, The security model and the user mode shift.

Salesforce access control is layered, and the layers each answer a genuinely different question. Conflating them is the single most common source of confusion for anyone new to the platform's security model.

Object and field permissions answer "what kinds of things can this user touch at all," and they come from profiles, permission sets, and permission set groups (which can mute individual permissions granted elsewhere, not just add them). Every user has exactly one profile and can have any number of permission sets layered on top; their effective access is the union of everything granted across all of them. Field level security (FLS) is a fully independent axis on top of object access, controlling read and edit permission per individual field.

Record access answers a different question entirely, "which specific rows can this user see", and it's a separate stack. Org wide defaults (OWD) set the restrictive baseline per object: Private, Public Read Only, Public Read/Write, or Controlled by Parent. From that restrictive baseline, access is opened back up by the role hierarchy (managers automatically see their subordinates' records), sharing rules (criteria based or ownership based), manual sharing on individual records, Apex managed sharing your own code grants programmatically, and team or territory based mechanisms for specific business models. The mental model worth keeping: OWD locks everything down by default, and every other mechanism in this stack only ever grants access back, never restricts further.

A correction genuinely worth carrying forward, because a meaningful amount of material written between 2023 and 2025 is now flatly wrong on this point: the planned retirement of permissions on profiles was cancelled. It was announced in January 2023, originally targeting Spring '26, and Salesforce officially cancelled the enforcement on June 6, 2026, citing customer feedback and real feature gaps in the permission set only model. Profiles continue to support permissions today with no announced end of life date. Salesforce still recommends moving toward a permission set led model as a matter of best practice, that guidance stands on its own merits, but stating flatly that "profiles are being retired" is a false claim as of this writing.

Now the change that reshapes how you should think about writing Apex going forward. From API version 67.0 onward, Apex database operations run in user mode by default. SOQL, SOSL, DML, and the Database class's methods now enforce the running user's object permissions, field level security, and sharing rules automatically, where prior API versions defaulted to system mode, effectively bypassing all of that unless you went out of your way to enforce it. The consequences ripple outward:
A class compiled at API 67.0 with no sharing keyword now defaults to, previously, an unmarked class behaved as in most entry point scenarios, which was a frequent and genuinely dangerous surprise.
no longer compiles at all once you're on 67.0 or later. Its replacement is (with available as an explicit, deliberate opt out). The replacement is also more correct, it handles polymorphic fields properly, checks the WHERE clause for violations too, and reports every FLS violation it finds rather than stopping at the first one.
Bumping an existing, working class from an older API version up to 67.0 is a security behavior change, not a harmless no op. The exact same logic can start silently returning fewer rows, or start throwing on fields the running user simply can't see, purely because of the version number in the class's metadata. Treat any version bump as a change that needs to be tested by running as a genuinely restricted user, not just as your own admin account.
Apex triggers always run in system mode and cannot declare sharing or access modes at all, no matter what version they're compiled at. This is the fact planted at rung 4, don't let anyone tell you triggers inherit the new user mode default, because structurally they can't.

(One thing genuinely not confirmed and worth flagging: whether this v67 user mode default applies identically to Flows, to Apex invoked from a process, or to anonymous Apex windows the same way it applies to compiled classes. Only classes, plus the standing trigger exception, were confirmed for this guide, don't assert the broader claim.)

Security had to land after Apex and SOQL in this ladder specifically because, as of Summer '26, it is an Apex and SOQL concern in a way it wasn't before. And it has to land before the UI layer, because Lightning components call into that same Apex and inherit whatever enforcement mode that Apex declared.

Part 8, Lightning Web Components, and the legacy UI you inherit.

Lightning Web Components (LWC) are the modern UI layer on the platform: a bundle made up of standards based JavaScript, an HTML template, and a configuration file, running on top of the browser's own native web components primitives with a comparatively thin framework layer above them. The developer facing mental model will feel familiar coming from most modern frontend work, reactive properties, lifecycle hooks, component composition, and events for child to parent communication.

What's genuinely platform specific is how a component gets its data. Lightning Data Service, accessed through adapters, gives you record reads and writes with shared caching across components, automatic field level security handling baked in, and, for a large share of ordinary record work, no Apex at all. This is the preferred path whenever the task is straightforwardly "show and edit fields on a record." When the task needs actual logic beyond that, you call imperative Apex from an method, and the moment you do, you're back inside rung 5's governor limits and rung 7's user mode enforcement, the component doesn't get an exemption from either.

Two current details worth pinning down precisely: an LWC bundle must declare in its to actually receive newly released platform features (the version pinning behavior from rung 1, applied here), and Lightning Web Security now blocks the URI scheme outright, reach for instead wherever you'd previously have used a URI. On the Apex side of the same release, v67 added triple quoted  multiline string literals and a method with style interpolation, both of which make the Apex code sitting behind a component noticeably less painful to write and read.

Now the legacy layer, stated as accurately as the evidence supports, because a lot of what circulates about it online is simply wrong. Aura is not deprecated, and it has no announced end of life date. Net new platform investment is unambiguously LWC first, but existing Aura components keep working exactly as they always have, and LWCs can be composed inside an Aura component when you need to mix the two. Visualforce is not deprecated either, in fact, Summer '26 added mandatory HTTPS enforcement for custom domains and Visualforce pages, which is the signature of a technology being actively maintained, not one being sunset. Treat both Aura and Visualforce as legacy you inherit and interoperate with, and route genuinely new work to LWC, without ever promising anyone a rewrite deadline for the old stuff that doesn't actually exist.

The judgment layer sitting above all of this: before you build any custom component, first identify the standard, out of the box capability you'd be duplicating. Lightning App Builder, standard record pages, list views, and Dynamic Forms already cover an enormous amount of what people instinctively reach for a custom component to build.

Part 9, Release engineering, packaging, and data migration.

The naive version of the Salesforce release lifecycle looks like this: make changes by clicking around in a sandbox, assemble a change set by hand, click through validation, deploy on a Friday night, and hope. It works right up until it doesn't, it has no real diff, no meaningful code review, and no history you can reconstruct afterward.

The modern model is source tracked development. Metadata lives in a real git repository in source format; developers work in scratch orgs or source tracked sandboxes rather than clicking directly in a shared org; CI deploys the metadata and runs the full Apex test suite against the 75% coverage gate from rung 4; and releases become reviewable diffs like any other software change. The tool for all of this is the sf CLI (version 2), which ships weekly on Wednesdays. Its predecessor, sfdx (version 7), is deprecated, it entered maintenance mode on July 12, 2023, with a last stable release of, so if you find an command in an old blog post or Stack Overflow answer, treat it as dead syntax, not a shortcut. Also new as of Summer '26: the CLI now strips access tokens and passwords out of and output by default; retrieve them deliberately with when you actually need one, rather than expecting them in the default output.

For packaging, unlocked packages give you versioned, dependency aware units of metadata with a real upgrade path, the closest thing this platform has to a genuine deployable artifact in the way most other stacks understand that term. Change sets are not retired, and no retirement has actually been announced for them, but Salesforce is explicit in its own guidance about wanting customers to graduate from the org to org change set model toward source tracked development, unlocked packages, or DevOps Center. (DevOps Center's exact 2026 packaging model is genuinely unclear from available sources, one vendor blog describes it as, as of April 2026, "no longer a package you install, it's a capability you switch on," describing a next generation version, while Salesforce's own Help page for it is still titled "DevOps Center (Managed Package)." These two sources conflict, so don't assert either version confidently, the safe framing is that DevOps Center exists as Salesforce's native release management pipeline, and its current packaging model should be verified directly before you write setup steps around it. The same caveat applies to sandbox refresh intervals, sandbox storage limits by type, and exactly which editions entitle unlocked packages or Developer Pro sandboxes, none of that was verified for this guide.)

Data migration is the other half of release engineering, and it's routinely underestimated by people who've only ever thought of "deployment" as moving metadata. The essentials that actually matter in practice: load records in relationship dependency order, parents strictly before their children; use External ID fields together with an upsert operation so that loads are genuinely idempotent, safely re runnable without creating duplicate records if something fails partway through; disable or deliberately defer automation (triggers, Flows, sharing recalculation) during a bulk load, and re enable it deliberately afterward rather than leaving it disabled by accident; watch both the DML row limits from rung 5 and the selectivity effects from rung 6, since a naive bulk load is exactly the kind of operation that trips both; and reconcile record counts and spot check relationships once the load finishes. A migration that can't be safely re run is a migration you'll end up doing manually at 3 a.m. when it fails the first time.

(Two more things worth flagging as explicitly not production ready as of this writing: is Developer Preview, and Elastic Async Limits are Beta, don't present either one to anyone as generally available or safe to build a production release process around yet.)

Part 10, Architect judgment: extend, integrate, or build outside.

Everything below this final rung makes you capable of building competently on the platform. This rung is about the harder skill of knowing when not to. The characteristic failure mode of a genuinely strong Salesforce developer is that the platform quietly becomes the answer to every question that gets asked, and five years later the org contains a nightly batch job doing what's really warehouse scale compute work, a customer facing page taking real public traffic, and a per record integration burning through its callout budget on every single save, none of which belonged there in the first place.

The judgment runs along a few distinct axes worth separating out explicitly.

Grain. Salesforce is genuinely excellent at record centric business process with real human workflow woven through it, at a declarative surface admins can own and change without you, and at a rich, layered security model most other stacks would take months to build from scratch. It is genuinely poor at heavy compute, high throughput streaming, low latency public facing traffic, and large unstructured data. The discipline is matching the shape of the problem to the platform's actual strengths, rather than forcing the platform to fit a problem shaped for something else.

Limits and cost. Rung 5's per transaction governor budget is a hard architectural ceiling you design around, not a tuning knob you gradually turn up as you optimize. Data storage on the platform is priced. Licenses are priced per user. A design that fundamentally requires scanning a million records on every incoming request is not, on its face, a Salesforce design, no amount of clever Apex changes that.

Ownership and cadence. The org is a shared substrate in the same sense established at rung 1, your trigger runs alongside everyone else's automation on the same object, and the whole org gets upgraded three times a year on a schedule you don't control. Every line of code you write is a line an admin cannot change on their own. Sometimes the genuinely correct architectural call is the one that keeps a change living in configuration even at some real technical cost, purely because it preserves who's allowed to own that change going forward.

When the right call is to go off platform, you need to know the current integration surface and, just as importantly, its actual retirements, not the retirements people assume happened. Salesforce Functions was retired on January 31, 2025, it is genuinely not an option today, don't propose it. Platform API versions 21.0 through 30.0 are already retired, and calls against them fail right now, today; versions 31.0 through 40.0 are deprecated starting Summer '27 and fully retired by Summer '28 (roughly June 1, 2028), so any integration you build now needs to target 41.0 or later at a minimum. SOAP API's login call for versions 31.0 through 64.0 retires in Summer '27, the migration path is toward OAuth flows and External Client Apps, and notably, SOAP API at 67.0 now accepts a JWT access token directly in the sessionId header, which is new. What remains solidly available as integration surface: the REST and SOAP APIs generally, Platform Events and Change Data Capture for genuinely event driven integration, External Services for declaratively invoking an outside API, and External Objects for federated data that's queried live and never actually lands inside the org's own storage.

Finally, keep the product naming map current in your head, because naming churn is a real and recurring way architects get caught flat footed in front of someone who knows the current names. Data Cloud was renamed "Data 360" in October 2025 at Dreamforce, now sitting under the broader "Agentforce 360" umbrella; its full naming lineage runs Customer 360 Audiences becomes Salesforce CDP becomes Marketing Cloud CDP becomes Genie becomes Data Cloud becomes Data 360, in case you encounter any of those older names in still current looking material. The developer facing AI extension has been renamed twice in quick succession: Einstein for Developers becomes Agentforce for Developers becomes Agentforce Vibes. Name the full chain when it comes up, but hedge on whether "Agentforce Vibes" is still the current label at the moment someone reads this, one of Salesforce's own docs pages for it is already marked "(Deprecated)," which suggests the churn isn't finished yet.

A concrete exercise worth doing on real work: take your last three Salesforce builds. For each one, write down the alternative architecture you rejected, and the specific threshold, a record volume, a latency budget, or a concrete statement of who needs to own the next change, at which that rejected alternative would actually have won instead. If you can't name a real threshold for any of the three, you made that decision by habit rather than by judgment, and it's worth going back and finding out which.

The workflow (copy this).

A practical path for approaching a new piece of Salesforce work, in the order this course builds the reasoning:
Read the schema before you read any code. Objects, relationships (lookup vs. master detail), required fields, validation rules. This tells you what the business actually does faster than the Apex will.
Default to declarative. Before writing a line of Apex, check whether Flow, a formula field, a roll up summary, or a validation rule already solves it. If an admin should own the next change to this logic, it belongs in Flow, not code.
When code is genuinely justified, write it bulk first. No SOQL or DML inside a loop, ever. Query once into a map, mutate in memory, DML once at the end. Assume 200 records from the first line, not one.
Structure Apex with one trigger per object, delegating immediately to a handler class. Keep the trigger itself empty of logic; put the logic somewhere unit testable.
Budget the whole transaction, not just your code. Before shipping, enumerate everything else that fires on the same save, other triggers, Flows, roll ups, and check the combined SOQL/DML/CPU cost against the governor limits table.
Run the Query Plan tool on any query touching a large or growing object, before you ship it, to confirm it's actually using an index rather than falling back to a full table scan.
Treat security as a code concern, not just an admin concern. Know whether the class you're touching is compiled at API 67.0+ (user mode by default) or an older version, and test as a genuinely restricted user, not just your own admin account.
Build new UI in LWC, reaching for Lightning Data Service and first, and imperative Apex only when real logic is needed, remembering that Apex call inherits both the governor budget and the security enforcement mode.
Keep metadata in source tracked git, deploy through the sf CLI, and gate deploys on the 75% coverage requirement rather than clicking through change sets by hand.
Before extending the org further, ask whether this capability actually belongs on the platform at all, check it against the grain, limits, and ownership axes from rung 10 before writing more Apex.

Produce the artifact.

The tangible output of internalizing this course isn't a single deliverable, it's a small set of habits that show up concretely in real work:
A schema diagram or written model for any object you're about to build on, with relationship types called out explicitly (lookup vs. master detail) and the reasoning for each, done before any automation is written against it.
A decision note, even a one line one, for every automation you add, stating why it's Flow rather than Apex or Apex rather than Flow, the kind of note that lets someone else understand the choice without re litigating it later.
A trigger handler class pair per object, with the trigger body empty except for the delegation call, and tests that exercise a genuine 200 record bulk scenario, not just a single record.
A governor budget tally for any transaction touching a busy object, the enumeration exercise from rung 5, written down somewhere, not just done once in your head and forgotten.
A Query Plan screenshot or note for any query against a large object, confirming index usage, attached to the PR that introduces it.
An explicit statement of API version and sharing mode for any Apex class you touch, especially when bumping an existing class's version, plus a test run as a restricted user.
A source tracked deployment, not a change set, metadata in git, deployed via the sf CLI, gated on the coverage requirement, reviewable as a diff.
A one paragraph justification for any capability built outside the platform, naming which axis (grain, limits, or ownership) actually drove the decision.

Pitfalls.
Writing Apex before checking whether Flow already solves it. The most common expensive mistake on this platform.
Testing only against a single record. Sandbox only testing hides bulk context bugs a 200 record data load will expose immediately in production.
Putting SOQL or DML inside a loop. The single fastest way to blow a governor limit, regardless of how testing went.
Assuming a Flow is exempt from governor limits because it's "clicks not code." It shares the exact same transaction budget as every trigger and Apex line firing on that same save.
Trusting a sandbox fast query to behave the same in production. Sandboxes rarely have enough rows to trip selectivity thresholds. Run the Query Plan tool before you ship, not after the timeout.
Assuming an Apex class version bump is harmless housekeeping. At API 67.0+, it's a security behavior change, the same code can silently return fewer rows or throw on invisible fields.
Telling anyone triggers inherit the new user mode default. They don't, and structurally can't, triggers always run in system mode.
Asserting that profiles are being retired. That retirement was cancelled June 6, 2026. Profiles have no announced end of life.
Presenting Aura or Visualforce as deprecated. Neither has an end of life. Visualforce got a new mandatory HTTPS requirement in Summer '26, active maintenance, not sunset.
Using syntax from an old blog post. sfdx v7 is deprecated; the current tool is the sf CLI (v2).
Proposing Salesforce Functions as an option. Retired January 31, 2025.
Building an integration on Platform API versions 21.0, 30.0. Those calls already fail. Target 41.0 or later.
Assuming DevOps Center's packaging model without checking current docs. Sources conflict on its 2026 shape, verify before writing setup steps.
Loading bulk data without disabling automation or using upsert with an External ID. A non idempotent load is one you'll be re running by hand at 3am.
Building a custom LWC before checking what a standard capability already covers. App Builder, Dynamic Forms, and standard record pages replace a meaningful share of custom components.

Terms used.
API version, a version number every metadata component (Apex class, LWC bundle) declares; determines which platform behavior applies to that component, independent of other components in the same org.
Apex, the platform's strongly typed, Java flavored programming language with SOQL/DML built into its syntax., the annotation exposing an Apex method to be called imperatively from a Lightning component.
Bulkification, writing Apex so SOQL/DML happen once per transaction against a collection, never inside a loop; the only style that survives a 200 record trigger invocation.
Change set, the org to org metadata deployment mechanism; not retired, but Salesforce recommends graduating away from it toward source tracked development or packages.
Custom index, an index requested on a non standard field; tighter selectivity thresholds (10%/5%) than a standard index.
DML (Data Manipulation Language), insert/update/delete/upsert operations against the database, subject to governor limits.
External ID, a field flagged for use in upsert operations to make data loads idempotent and safely re runnable.
Field level security (FLS), per field read/edit permission, independent of object level permission.
Flow / Flow Builder, the current, only supported declarative automation tool, replacing Workflow Rules and Process Builder.
Governor limits, fixed, non adjustable per transaction resource ceilings (SOQL count, DML count, CPU time, heap, callouts) enforced because the runtime is shared across tenants.
Junction object, a custom object with two master detail relationships, used to model many to many relationships.
Lightning Data Service (LDS), the based record data layer for LWC, with built in caching and FLS handling, no Apex required for basic record work.
Lightning Web Component (LWC), the current standards based UI component model: JavaScript, HTML template, and a config file.
Lookup relationship, a loose object relationship; child has independent ownership, sharing, and lifecycle.
Master detail relationship, a strict ownership relationship; child inherits the parent's sharing, is deleted with the parent, and unlocks roll up summary fields.
Metadata, the interpreted, declarative representation (objects, fields, Flows, even Apex) that the shared runtime executes; the medium Salesforce apps are actually built in.
Multi tenant runtime, infrastructure shared across many customer orgs simultaneously; the root cause of governor limits and the fixed release cadence.
Org wide default (OWD), the restrictive record access baseline per object; every other sharing mechanism only opens access back up from this baseline.
Permission set / permission set group, additive (or, for groups, potentially muting) grants of object/field permission layered on top of a user's single profile.
Profile, the single required permission granting assignment every user has; its planned retirement was cancelled.
Query Plan, a Developer Console tool showing whether a SOQL query will use an index or fall back to a full table scan.
Record type, metadata that varies picklist values and page layout by business process, on a single object.
Roll up summary field, a declarative aggregate (sum/count/min/max) on a master, computed from its master detail children.
sf CLI, the current Salesforce CLI (v2), replacing the deprecated sfdx (v7).
Sharing rule, a criteria or ownership based mechanism that opens record access beyond the OWD baseline.
Selectivity, the fraction of an object's rows a filter is estimated to target; below the relevant threshold, the optimizer uses an index instead of a full table scan.
SOQL / SOSL, Salesforce's relationship aware record query language, and its full text multi object search cousin, respectively.
Standard index, the automatic index on Unique/External ID fields; looser selectivity thresholds (30%/15%) than a custom index.
Trigger, Apex code bound to a DML event on an object, always firing once per batch (up to 200 records), always in system mode.
Trigger handler pattern, the community convention of one thin trigger per object delegating to a testable handler class; not an official Salesforce standard.
/, the API 67.0+ replacement for, explicitly declaring whether a SOQL query enforces the running user's permissions or bypasses them.
Unlocked package, a versioned, dependency aware, upgradeable metadata artifact; the platform's closest equivalent to a real deployable build.
User mode, the API 67.0+ default for Apex database operations: SOQL/SOSL/DML/Database methods enforce the running user's object, field, and record level permissions automatically.

Going deeper.
Read the current Apex Developer Guide's governor limits page directly rather than trusting a summarized table (including this one), the numbers change with API version.
Read the Summer '26 release notes on the API 67.0 security changes in full, the shift to user mode Apex is the single highest leverage fact in this course, and the notes have precise wording on edge cases flagged here as uncertain (Flows, anonymous Apex, process invoked Apex).
Read the Large Data Volumes best practices guide before designing any object expected to grow past a few hundred thousand records, the selectivity thresholds and custom index request process from rung 6 are covered there in full.
Read the sf CLI setup and migration guide before running a deployment command copied from an older tutorial, it will confirm whether a given sfdx command has a direct sf equivalent.
Read primary reporting on the profile permission retirement cancellation and the Workflow Rules/Process Builder end of support dates directly rather than a secondhand paraphrase, both are recent and consequential.
Read a current trigger handler library's documentation before adopting the pattern on a real project, bypass mechanisms and ordering control vary meaningfully between implementations, and this course intentionally didn't endorse one.
Read the DevOps Center Salesforce Help page directly before writing setup steps around it, given the conflicting descriptions of its 2026 packaging model noted at rung 9, check fresh rather than relying on this guide.


Part 5. Platform As Constrained Runtime.

L01, The Platform as a Constrained Multi Tenant Runtime.
Salesforce is not a server you rent, it is an apartment you're assigned a unit in: thousands of other tenants share the same building, the same plumbing, the same electrical panel, and the landlord enforces hard rules on every unit so that nobody's renovation can take down the building.

Tier: Beginner Lesson handle: A one paragraph explanation, in your own words, of why "deploying to Salesforce" means moving metadata rather than shipping a binary, plus a worked example of one Apex class or LWC component whose or API version you deliberately choose and justify.

Intuition.

Picture two very different buildings.

The first is a house you own outright. You bought the land, you poured the foundation, you wired the electrical panel yourself. If you want a room that draws twice the normal amperage, you upgrade your own breaker box. If your neighbor's toaster catches fire, it does not touch your circuits. There is no landlord to ask permission from, and no shared meter that caps how much power your whole street can draw at once. This is what it feels like to run your own application server: you provision the CPU, you own the process, and if you want more headroom you buy more hardware.

The second is a high rise apartment building with four thousand units. You don't own the electrical panel, the building owns one shared panel, and every unit's wiring taps into it. You didn't pour the foundation. You can renovate the inside of your unit extensively, new paint, new fixtures, knock out a non load bearing wall, but you cannot touch the building's structural beams, its shared water main, or its central electrical capacity. And critically: the building enforces a hard rule that no single unit may draw more than a fixed amount of current at once, no matter how badly you want to run four space heaters simultaneously. That rule isn't there to annoy you. It's there because if your unit could draw unlimited current, the whole building's electrical system could brown out, and everyone else's lights would flicker along with yours.

Salesforce is the high rise. When you write Apex code or build a Lightning web component, you are renovating your unit inside a building where thousands of other organizations ("orgs"), completely different companies, completely different data, completely unaware of each other, are running their own customizations on the same shared physical infrastructure at the same time. The platform is multi tenant: one running system, one shared pool of compute and memory, serving many separate customers who never see or touch each other's data, but who share the underlying capacity.

This single fact, that you are one tenant among many on shared infrastructure, is the reason nearly everything else about developing on Salesforce looks the way it does. It's why there are hard ceilings on how many database queries your code can run in one transaction (Lesson 5). It's why you cannot open a raw socket, spin up a background daemon, or write to a local filesystem, there is no "local" to write to; you don't have a machine, you have a unit in a shared building. It's why your code doesn't get compiled into a binary and copied onto a server the way a Node.js app or a Rails app does, instead, what you write gets stored as metadata, a description of behavior that the platform's shared runtime interprets on the fly, for every tenant, using the same running system.

Once you internalize "I am a tenant in a shared building, not an owner of a private house," a huge number of Salesforce's rules stop looking arbitrary and start looking like the obvious consequence of the multi tenant design. That reframe is the entire point of this lesson.

What's actually happening.

No shell, no filesystem, no long running process, and why.

If you've written backend code before, you're used to having a machine underneath you: a filesystem you can write temp files to, a process that keeps running between requests, maybe a background worker you can leave chugging away for hours, a shell you could theoretically ssh into if you had access. None of that exists for you as a Salesforce developer, and it's not a missing feature, it's structurally impossible in a shared tenant system.

If your code could spin up a long running background process, that process would compete for shared CPU with every other tenant's code, indefinitely, with no natural end. If your code could write arbitrary files to a shared filesystem, one tenant's runaway write could fill disk for everyone. If you could ssh into "your" server, there would need to be a server that's yours alone, which defeats the entire economic and operational model of multi tenancy, one shared system serving many customers cheaply because the infrastructure itself is not duplicated per customer.

So instead, your code runs in short, bounded transactions, a request comes in, your Apex executes, it does its work within a tight resource budget, and it finishes. There is no process that outlives the transaction. There is no local disk. Anything you need to persist goes into the Salesforce database, not a file. Anything long running gets chopped into asynchronous chunks (queued jobs, batch jobs, scheduled jobs) that each still individually obey the same bounded transaction rules, they just get to run more of those bounded transactions, one after another, rather than running forever in one continuous process. You'll meet those bounded, non negotiable resource ceilings by their proper name, governor limits, in Lesson 5. For now, just absorb the shape of the constraint: nothing runs forever, nothing writes to a private disk, and every unit of work has to fit inside a budget that the building sets, not you.

Your application is metadata, not a deployed binary.

Here is the idea that reframes everything else in this guide, so it's worth sitting with.

In a normal application stack, you write source code, a compiler or bundler turns it into an artifact, a binary, a JAR, a bundle of JavaScript and static assets, and you deploy that artifact onto a server you control. The server just runs what you gave it. The server doesn't know or care what "shape" your application has; it just executes the binary.

On Salesforce, there is no server you control to deploy a binary onto. Instead, there is one shared runtime, operated by Salesforce, and your entire application, your custom objects, your fields, your page layouts, your Apex classes, your Lightning components, your validation rules, your automation, is stored as metadata: structured descriptions of what your org should do, sitting alongside every other tenant's metadata in the same underlying system. When a user in your org clicks a button, the shared runtime reads your org's metadata, figures out what behavior you've defined, and interprets it on the fly. Apex classes do get compiled (into an intermediate form the runtime executes), but the crucial point is that they're compiled and interpreted within the shared runtime, not shipped as a standalone artifact you deploy onto infrastructure you own.

This is why, later in this guide (Lesson 9), "deploying" on Salesforce means something conceptually different than it does elsewhere. You're not copying a binary onto a server. You're moving a set of metadata definitions, this object, that field, this Apex class, that Lightning component bundle, from one org (say, a sandbox where you built and tested it) into another org (say, production), where the shared runtime will start interpreting your metadata as part of that org's configuration. The mental model to hold onto: deployment is metadata movement between orgs, not binary distribution to a server.

Everything you build, every object, field, Apex class, trigger, flow, and Lightning component, is a metadata definition sitting in this shared, interpreted system. That's not a limitation bolted on top of "real" development. It is the platform.

Governor limits are the building's electrical panel.

Because you and thousands of other tenants share one running system, the platform cannot let any single tenant's code run unboundedly, one runaway loop in one org's Apex trigger could otherwise degrade performance for every other org sharing that infrastructure. So the platform enforces hard, non negotiable ceilings on what any single unit of work (a transaction) can do: how many database queries it can issue, how many rows it can touch, how much CPU time it can consume, how much memory it can allocate.

You will learn the actual numbers in Lesson 5, this lesson isn't the place for them. What matters right now is the shape of the idea: these ceilings exist because the runtime is shared, they apply per transaction, and they are the same conceptual mechanism as the building's electrical panel capping how much current your unit can draw. It's not personal, and it's not adjustable by asking nicely, it's the physics of a shared building.

Per component API version pinning, a gift and a trap.

Here is a detail that surprises people coming from other stacks, where the whole application usually moves to a new runtime version all at once. On Salesforce, that is not how upgrades work.

Every Apex class, every Lightning web component bundle, and most other metadata types individually declare which API version they were written against, a number, tied to a specific seasonal release, embedded in that component's own metadata (for Apex, in the class's associated metadata; for an LWC bundle, in its configuration file). This means the platform can roll out new releases three times a year without silently changing the behavior of every class and component you've already written. A class you wrote two years ago, pinned to an old API version, keeps behaving exactly the way it did two years ago, even while the platform underneath it has moved through several newer releases, until you deliberately edit that class's version number upward.

This is genuinely a gift: it means you are never forced to deal with a flag day where every component in your org changes behavior simultaneously on a release weekend. You can upgrade one class at a time, test it, and move on to the next, at your own pace.

But it is also a trap for the careless. Bumping a component's API version is not a cosmetic metadata edit, it can change real runtime behavior, because a version bump is how you opt into whatever behavior changes shipped in that release. A concrete instance of this you'll study closely in Lesson 7: bumping an existing Apex class from an older API version up to a version at or above 67.0 can change how that class enforces the running user's object and field level permissions on the same queries it has always run, purely because of the version number in its metadata, no other line of code needs to change. So "just bump the version, it's a small number" is a habit worth breaking early. Every version bump is a question, "what changed in the releases between where this component was and where I'm moving it to?", not a reflex.

The core discipline this teaches: a seasonal release shipping does not, by itself, change what any of your existing code does. Behavior only changes for a given component when a human deliberately edits that component's declared API version. Three releases a year happen to the platform; behavior changes happen to your code only when you ask for them.

The release cadence, precisely.

Salesforce ships three seasonal releases per year, conventionally Spring, Summer, and Winter, each identified by both a season/year name and a numeric API version.

As of this writing, Summer '26 is the current production release, at API version 67.0. Its production release weekends landed May 9, June 5, and June 12, 2026 (Salesforce rolls a release out to different groups of orgs across a few weekends rather than flipping every org on the same day). The next release, Winter '27, begins its sandbox preview phase on August 28, 2026, meaning orgs that want early access to test against Winter '27 functionality need to be on a preview enabled sandbox instance by August 27, 2026. Do not treat Winter '27's eventual API version number or its production release dates as known yet; they are not confirmed here, and you should look them up fresh when you need them rather than assuming a pattern.

This cadence matters practically in two ways. First, it means "what version is the platform on" is a moving target you should expect to re check periodically, not a fact to memorize once. Second, combined with per component version pinning, it means your org can simultaneously contain components written against several different past API versions, all coexisting, all behaving exactly as they did when they were last touched, while new components you write today default to whatever the current version is. That coexistence is normal and by design, not a sign that your org's metadata is "out of date."

Setup orientation: telling the three kinds of metadata apart.

The last piece of grounding for this lesson is learning to look at Setup, Salesforce's central administration screen, and correctly categorize what you're looking at, because the three broad categories of metadata behave differently and are owned by different parties.

Standard metadata ships with the platform itself. Standard objects like Account, Contact, Opportunity, and their standard fields exist in every org by default, defined by Salesforce, not by you. You can extend them (add custom fields, add automation), but you did not create them and you cannot delete the object itself.

Custom metadata is what you, or an admin/developer at your organization, built inside your specific org: custom objects, custom fields, Apex classes, Lightning components, custom automation. This is "your" application, in the sense that it's the metadata your team authored to model your business, but remember, it's still interpreted by the same shared runtime as everyone else's custom metadata, and it's still subject to the same governor limits.

Managed package metadata comes from a third party, often an AppExchange vendor, and is installed into your org as a packaged, versioned unit. The defining trait of managed package metadata is that you generally cannot directly edit its internals the way you can your own custom metadata; the package vendor controls upgrades to it, and it's designed to be extended (through documented extension points) rather than modified in place. When you're reading through Setup and you see components with an unfamiliar prefix before their name (a namespace, assigned to that package), that's your signal you're looking at managed package metadata, not something your own team built.

Learning to tell these three apart on sight, standard object versus custom object versus something a namespace prefix tells you came from a package, is a basic orientation skill you'll use constantly for the rest of this guide, especially once you get to Lesson 2's discussion of schema and Lesson 10's discussion of when to extend existing metadata versus building something new.

The workflow (copy this).

A repeatable way to orient yourself whenever you open an unfamiliar Salesforce org or pick up an unfamiliar component for the first time:

Step 1: Identify what kind of metadata you're looking at.
Standard, custom, or managed package? Check for a namespace prefix (packaged), check whether it's one of the well known standard objects, or otherwise assume custom. This single question changes what you're allowed to do to it.

Step 2: Check its declared API version.
For an Apex class, find the version it was saved against. For a Lightning web component bundle, open its and read the value. Do not assume it matches the org's current release, assume it doesn't, until you've checked.

Step 3: Ask what changed between that version and the current one.
If you are about to edit this component, and especially if you're about to bump its version, look up what behavior changes shipped between its current pinned version and the version you're moving it to. Treat this as mandatory research, not an afterthought.

Step 4: Remember there is no server underneath you.
If you find yourself reaching for "write to a temp file," "spin up a background worker," or "just SSH in and check," stop, that instinct is importing assumptions from a different kind of stack. Reframe the problem in terms of bounded transactions and the shared database.

Step 5: Assume your transaction has a budget, even before you know the numbers.
You'll learn the specific governor limit numbers in Lesson 5. Until then, write code as though every loop, every query, and every DML statement is metered, because it is.

Produce the artifact.

The handle for this lesson is a short written explanation plus one small, real decision. Do both.

Part 1, the explanation. In your own words, one paragraph, answer: why does "deploying" on Salesforce mean moving metadata between orgs rather than shipping a compiled binary to a server? Your answer should reference the shared multi tenant runtime, not just repeat the definition of the word "metadata."

Part 2, the version decision. Pick one small unit of work you could plausibly build: either a trivial Apex class (even a one method utility class) or a trivial Lightning web component. Write down:

This exercise is small on purpose. The goal isn't the artifact itself, it's building the reflex of treating "what API version is this pinned to, and why" as a question you ask about every component, every time, rather than a detail you only notice when something breaks.

Pitfalls.

Pitfall 1: Treating Salesforce like "just another cloud host."
The tell: reaching for patterns from a normal server stack, background daemons, local file writes, unbounded loops, without stopping to ask whether they're even possible here.
Fix: Before writing code that assumes a long running process or local disk, ask explicitly: "is there a server under me here, or am I a tenant in a shared runtime?" On Salesforce, the answer is always the latter, and that answer should change your design before you've written a line.

Pitfall 2: Assuming a new release changes your existing code's behavior automatically.
The tell: worrying that a seasonal release "might break" a class you wrote months ago, without checking that class's pinned API version first.
Fix: Remember that behavior is frozen per component until someone deliberately bumps that component's version. A release shipping is not, by itself, an event that changes what your code does.

Pitfall 3: Bumping an API version as a reflex, without researching what changed.
The tell: editing a component's version number up "to stay current" as routine maintenance, with no investigation of what behavior differences exist between the old and new version.
Fix: Treat every version bump as opting into a set of behavior changes you are responsible for understanding first. Lesson 7 gives you a concrete, high stakes example of why this matters.

Pitfall 4: Confusing "custom" with "yours to freely modify."
The tell: assuming that because a component doesn't have an obvious namespace prefix, it's safe to edit however you like.
Fix: Custom metadata built by your own team is indeed yours to change, but double check for a namespace prefix before assuming that. Managed package metadata can sometimes look unprefixed in certain views depending on how it's surfaced; when in doubt, check the component's source/package origin before editing.

Pitfall 5: Memorizing today's release name and version as if it were permanent.
The tell: hardcoding "Summer '26 / API 67.0" into your mental model as the current state of the platform, indefinitely.
Fix: The cadence is three releases a year, on a predictable rhythm, but the specific season and version you should treat as current is whatever is actually current when you're doing the work, not what a lesson written on a particular date told you. Re check it.

Terms used.
Multi tenant runtime: A single running system that serves many separate customer organizations ("tenants") simultaneously, sharing the same underlying infrastructure while keeping each tenant's data and configuration isolated from the others.
Org (organization): One tenant's complete Salesforce environment, its data, its metadata, its users, its configuration, isolated from every other org even though all orgs run on the same shared platform.
Metadata: Structured descriptions of behavior and configuration (objects, fields, Apex classes, Lightning components, automation, and more) that the platform's shared runtime interprets at execution time, rather than a compiled artifact you deploy onto infrastructure you control.
Transaction: A bounded unit of work executed by the platform's runtime, for example, everything that happens in response to a single request. Governor limits apply per transaction.
Governor limit: A hard, non adjustable per transaction ceiling the platform enforces (on things like database queries, rows retrieved, CPU time, and memory) so that no single tenant's code can degrade the shared runtime for other tenants. Covered in depth in Lesson 5.
API version: A number, declared individually by each metadata component (an Apex class, an LWC bundle, and most other metadata types), that pins that component's behavior to a specific seasonal release. A component keeps behaving as it did at its pinned version until that version number is deliberately changed.
Seasonal release: One of the three yearly platform wide upgrades to Salesforce (conventionally named Spring, Summer, and Winter), each carrying a new API version and a set of new or changed platform behaviors. Releases roll out across multiple release weekends rather than to every org at once.
Sandbox preview: A period before a seasonal release reaches production during which orgs can opt certain sandbox instances into the upcoming release early, to test against it before it goes live broadly.
Standard metadata: Metadata that ships with the platform itself (standard objects like Account and Opportunity, and their standard fields), defined by Salesforce rather than by any individual tenant.
Custom metadata: Metadata authored by a tenant's own team, custom objects, fields, Apex classes, Lightning components, and automation built to model that organization's specific business.
Managed package metadata: Metadata installed from a third party package (commonly from the AppExchange), generally not directly editable by the installing org, versioned and upgraded by the package vendor, and identifiable by a namespace prefix on its component names.
Namespace prefix: A short identifier prepended to the names of components belonging to a managed package, used to distinguish packaged metadata from the installing org's own custom metadata and to avoid naming collisions between packages.

Going deeper.

Read:
Before your next lesson, skim whatever official release notes exist for the current seasonal release (search for the release name plus "release notes" on Salesforce's developer site). You don't need to read them cover to cover, just get a feel for how release notes are organized and what kinds of changes they typically announce.
Look up how to find a component's declared API version directly in your own org's Setup, for both an Apex class and a Lightning web component bundle. Confirming you can find this yourself, rather than taking it on faith, will pay off constantly through the rest of this guide.

Practice:
Open Setup in any org you have access to (a free developer signup org is fine if you don't have one). Find one standard object, one custom object, and, if any packages are installed, one piece of managed package metadata. Write down how you told each one apart.
Pick any existing Apex class or LWC bundle you can find (in a sample repo, a trailhead exercise, or your own org) and identify its pinned API version without being told what it is.

Bridge to Lesson 2, Objects, Fields, and Relationships:
This lesson established the runtime you're building inside: shared, bounded, metadata driven, versioned per component. Lesson 2 turns to the shape of what you build inside that runtime, objects and fields, which together form your org's schema. On most platforms, "the schema" is a supporting detail behind the application. On Salesforce, because so much of the platform's behavior (page layouts, automation, permissions, reporting) is generated directly from the schema rather than hand coded on top of it, the schema effectively is the application to a degree that's worth taking seriously from the very next lesson onward.


Part 6. Schema Is The Application.

Objects, Fields, and Relationships, The Schema Is the Application.
Modeling the domain in metadata, where relationship choice determines lifecycle, sharing, and aggregation.

Tier: Beginner
Lesson handle: L02 schema is the application

Intuition.

On most stacks you build the schema and then you build the application on top of it. The database holds rows; the application holds the rules. If you want a field to be required, you write a check in a controller or a form component. If you want a number to be computed from other numbers, you write a function that computes it, probably in a service layer, and you call that function from wherever the number is needed. The schema is dumb storage. The behavior lives in code.

On this platform, that split mostly doesn't exist. The schema is a large fraction of the application. When you declare a field, you are not just naming a column, you are choosing a data type that comes with built in validation, a default UI widget, and often behavior that would otherwise be a small function. A checkbox field can't hold anything but true or false, full stop, no code required to enforce that. A picklist field constrains input to a fixed set of values and renders as a dropdown without anyone writing a. A formula field is a small program, written in a spreadsheet like expression language, that recalculates every time it's read, with no trigger, no batch job, and no stored intermediate value to keep in sync. A validation rule is an enforcement statement that runs on every save, again with zero application code.

The metaphor that fits best: imagine if your database schema definition language had first class support for "this column must satisfy this business rule," "this column's value is always derived from these other three columns," and "this column, when it changes, must automatically ripple a total up to a parent row", and all of that lived in the same file where you declared the column's type. That's roughly what you're working with here. A junior engineer who has only ever worked in a normal three tier stack will look at an unfamiliar org and ask "where's the code that does X?" and the honest answer, disturbingly often, is: there isn't any code, it's a field.

This has a direct consequence for how you learn a codebase here. In a typical web app, you start by reading route handlers or controllers to understand what the system does. Here, you start by reading the schema, the objects, the fields, and above all the relationships between objects, because the relationships encode ownership, cascading behavior, and permission propagation that would otherwise require careful, error prone application code to get right. Get the relationship type wrong and you don't get a subtle bug that shows up in code review; you get corrupted data ownership, orphaned records, or a sharing model that leaks or hides data incorrectly, baked into the platform's enforcement layer where it's very hard to see from the outside.

What's actually happening.

Objects are tables, sort of. A Salesforce "object" corresponds loosely to a database table: it has a name, it holds records (rows), and each record has field values (columns). There are two kinds:
Standard objects, Account, Contact, Opportunity, Case, Lead, and so on, are objects Salesforce ships pre built with the platform. They come with their own fields, their own standard behavior (an Opportunity closing as "won," for instance, is meaningful to platform provided reports and forecasting), and their own standard relationships to each other.
Custom objects, anything you define yourself, always carry a c suffix on their API name, e.g. Project Milestone c. This suffix is not decoration; it's how the platform (and every piece of code that references the object) distinguishes "something a developer at this org built" from "something Salesforce shipped." Custom fields get the same suffix: Priority c, Region c. When you see c in code or in a query, you know instantly you're looking at org specific customization, not platform furniture.

Fields carry more than a type, they carry behavior. A field's type is a contract about what the field enforces automatically, with no application code:
A checkbox field is a boolean; there is no code path where it can hold a third value.
A picklist constrains values to a defined set (and can be "restricted" so no other value is even accepted by the platform on save).
A lookup relationship field and a master detail relationship field are both, at the storage level, essentially a foreign key, a pointer from one record to another. But which type you pick changes ownership, sharing, and cascade delete behavior, covered in depth below. This is the single most consequential modeling decision you will make on this platform, more consequential than almost any schema decision in a conventional stack, because it is silently enforced everywhere, all the time, by the platform itself.
A formula field holds no stored value at all, its value is computed on every read from an expression referencing other fields, sometimes on the same record, sometimes reachable through relationships. Conceptually this is a computed property or a derived column, except it needs no code, no cache invalidation, and no recompute job; the platform recalculates it live.
A roll up summary field (available only on the "detail" side of a master detail relationship, more on that below) aggregates values from child records, a count, a sum, a min, a max, directly onto the parent record, again with no batch job or trigger required.

Validation rules are enforcement, not documentation. A validation rule is an expression that must evaluate to false for a save to succeed; if it evaluates to true, the save is blocked and the user sees an error. This is functionally equivalent to a CHECK constraint that also generates its own user facing error message and can reference values across the record being saved, but again, no code. When you're trying to understand why a save is failing in an unfamiliar org and there's no exception being thrown by any trigger, check validation rules before you look anywhere else.

Record types and page layouts change the shape of the same object for different audiences. A single object, Opportunity, say, might represent both "new business deals" and "renewal deals" for a given company, and those two kinds of deals might need different picklist value sets (a renewal doesn't need a "competitor" field, say) and a different arrangement of fields on the edit screen. A record type is a named subtype of an object that controls which picklist values are available and which business process (if applicable) applies. A page layout controls which fields, in what arrangement, appear on the record's detail and edit screens, and page layouts are typically assigned per record type per profile, meaning two users can look at the identical database row and see two entirely different screens. If you're trying to understand what an object "does," you usually need to look at more than the field list, you need to see which record types exist and what layout each combination of record type and user profile produces, because that's what actually structures the day to day work being done against that data.

Lookup vs. master detail: the centerpiece decision.

Both relationship field types point one record at another. The difference is what that pointer means, and it changes several distinct behaviors at once, not just one.

Lookup relationship
The child record has its own independent lifecycle. Deleting the parent does not delete the child (by default the lookup field on the child is simply cleared, or the delete is blocked, depending on configuration).
The child has its own owner, independent of the parent's owner.
The child's sharing (who can see it) is determined by its own sharing rules, not inherited from the parent.
No automatic roll up summary fields, you can't roll up a count or sum from lookup children onto the parent without writing code (a trigger) or declarative automation to do it yourself.
Use this when the two records are related but genuinely independent: a Contact can exist and be worked whether or not a particular related record exists; an Opportunity is linked to a Contact but the Contact's life doesn't depend on that Opportunity.

Master detail relationship
The child ("detail") record's lifecycle is bound to the parent ("master"). Deleting the parent cascades: all detail records are deleted with it (this is enforced by the platform, not by a trigger someone wrote).
The detail record has no owner field of its own, ownership is inherited from the master.
Sharing on the detail record is inherited from the master's sharing, if a user can see the parent, by default they can see the children, and you generally cannot grant separate sharing rules directly on the detail object.
Roll up summary fields become available on the master, letting you aggregate detail records (count, sum, min, max) with zero code.
The master detail field is required on the detail object, a detail record cannot exist without its master.
Use this when the child record's entire reason for existing is to belong to, and be aggregated into, the parent: an OpportunityLineItem (a line item on a deal) doesn't make sense floating free of its Opportunity, and you want the Opportunity to automatically total its line items.

The trap: converting between them on populated data is a migration, not a settings toggle. It looks like flipping a dropdown in the field's setup page. It is not. Converting a lookup to master detail requires every existing child record to already have a non blank value in that relationship field (because master detail can't be blank), and it changes ownership and sharing model for every affected record going forward, records that used to have their own owner and sharing now inherit the parent's. Converting master detail back to lookup removes cascade delete and removes the ability to keep any roll up summary fields that depended on it (those fields either need to be deleted first or will error). Treat either direction, on an object with real data in production, the same way you'd treat a schema migration that changes a column's nullability and ownership semantics on a live table with foreign key constraints: plan it, back up first, and expect to reconcile broken assumptions (integrations, reports, sharing rules) that were written against the old behavior.

Junction objects: how many to many actually gets modeled.

Neither lookup nor master detail directly expresses "many Accounts can be related to many Contacts" or "many Students can enroll in many Courses." Just like in a conventional relational schema, many to many is modeled with an intermediate table, here called a junction object: a custom object that sits between the two objects you want to relate, holding two relationship fields, one to each side.

The junction object is typically built with two master detail relationships, one to each parent, specifically so that both parents can define roll up summary fields off the junction (e.g., a Course rolling up "number of enrolled Students," and a Student rolling up "number of enrolled Courses"), and so that deleting either parent correctly cascades away the join records that only make sense in that parent's context. A junction object can also carry its own fields beyond the two relationships, grade, enrollment date, role, exactly like a rich join table in a normal relational schema.

15 vs. 18 character record IDs.

Every record on the platform gets a unique ID, and you'll encounter it in two lengths:
The 15 character ID is case sensitive. It's what a human sees in the browser URL bar and in the standard UI.
The 18 character ID appends 3 extra characters that encode a checksum derived from the case pattern of the first 15, making the 18 character version case insensitive, two IDs differing only in letter case still compare equal.

Why this matters in practice: any integration or storage system that isn't guaranteed to preserve character case (a lot of external databases, spreadsheets, and case insensitive lookup systems) will silently corrupt a 15 character ID's meaning if the case gets normalized somewhere in the pipe. The 18 character ID is the safe one to persist externally, in integrations, or in any comparison where you can't be sure the case survived the round trip. When you see code or an integration explicitly converting a 15 character ID to 18 characters before storing or comparing it, that's not defensive paranoia, it's protecting against a real, previously common bug class.

The workflow (copy this).

When you need to model a new relationship, or you're deciding how to represent a piece of the domain, walk through this in order:
Ask: does the "child" record make sense without the parent? If a Contact should still exist and be workable even if some related record were deleted, that's independence, lean lookup. If the child record's whole purpose is to be a piece of the parent (a line item, a milestone, an enrollment), that's dependence, lean master detail.
Ask: who should be able to see the child record? If the child needs its own, separately configurable sharing (different visibility rules than the parent), it must be a lookup, master detail forces inherited sharing, full stop.
Ask: does the child need its own owner, distinct from the parent's owner? Same constraint as above, master detail children have no owner field.
Ask: do you need aggregated totals/counts on the parent, computed live with no code? If yes, and the relationship also satisfies the dependency and sharing checks above, master detail unlocks roll up summary fields for free. If you need aggregation but the relationship must stay independent (own owner/sharing), you'll need a trigger, Flow, or scheduled aggregation to fake the roll up yourself.
Ask: is this actually two object relationship, or is it many to many? If both sides can have many of each other, stop trying to force it into a single lookup or master detail field and build a junction object instead, typically with master detail relationships on both sides so both parents can roll up.
Before converting an existing populated relationship field's type, treat it as a migration: audit which records have blanks in that field (blockers for lookup becomes master detail), audit dependent roll up summaries and sharing rules that assume the current behavior, and plan for the ownership/sharing change explicitly rather than discovering it after the fact.

Produce the artifact.

Below are the two required diagrams for this lesson: the ER model showing lookup vs. master detail edges with a junction object, and the decision tree for choosing a relationship type. A third diagram maps the schema element taxonomy, which elements carry behavior and which are pure structure.

Pitfalls.
Treating lookup and master detail as an implementation detail you can pick arbitrarily and fix later. They aren't equivalent options with different names; they encode different ownership, sharing, and lifecycle contracts that other parts of the org (reports, sharing rules, integrations, other automation) come to depend on. Changing your mind later on populated data is a migration project, not a field setting change.
Assuming a formula field is "just a calculated column" with no cost. It's recomputed on every read, and if it traverses relationships to pull in fields from parent records, that traversal has real performance and query implications, especially inside reports or list views touching many rows.
Forgetting that master detail children have no owner field. Code, reports, or integrations that assume every record has an OwnerId populated the normal way will break or behave unexpectedly on detail records, their ownership is a property of the master, not a stored field on themselves in the same way.
Not noticing record types and page layouts when reading an unfamiliar object. The field list alone tells you what data can exist. It doesn't tell you what a given kind of user actually sees or is required to fill in, that's controlled by record type + page layout + profile, and skipping this step means you'll misjudge what the "real" business process actually forces someone to do.
Persisting or comparing 15 character IDs across any system that might normalize case. Spreadsheets, some external databases, and case insensitive string comparisons will silently treat two different records as the same one, or vice versa. Always use the 18 character ID for anything leaving the platform's own case sensitive UI/API context.
Reading Apex before reading the schema. In a codebase this metadata heavy, code often exists to handle the exceptional cases that couldn't be expressed declaratively, it's the tail, not the body, of the application's behavior. Starting with the trigger and working backward to the schema gets the emphasis backward and wastes time.

Terms used.
Object, the platform's equivalent of a database table; holds records (rows) with fields (columns). Standard (platform provided) or custom (org defined, c suffix).
Field, a typed column on an object; the type itself often enforces validation and determines the default UI control with no code required.
c / r suffix, c marks a custom object or custom field's API name. r marks the relationship name used when traversing a lookup or master detail field to reach related record fields (as opposed to c, which refers to the raw ID value stored in the field itself).
Lookup relationship, a relationship field giving the child record an independent lifecycle, its own owner, and its own sharing; no cascade delete, no automatic roll up summaries.
Master detail relationship, a relationship field binding the child ("detail") record's lifecycle to the parent ("master"): cascade delete, inherited owner and sharing, and it unlocks roll up summary fields on the parent. The relationship field is required on the detail record.
Roll up summary field, a field on a master detail parent that aggregates (count/sum/min/max) values from its detail children, computed live with no code.
Formula field, a field with no stored value, computed on every read from an expression over other fields, potentially traversing relationships.
Validation rule, an expression that, when true, blocks a save and shows an error message; declarative enforcement with no code.
Junction object, a custom object modeling a many to many relationship between two other objects, typically via two master detail relationships, one to each side.
Record type, a named subtype of an object controlling which picklist values (and business process, where applicable) apply to a given record.
Page layout, controls which fields appear, and how they're arranged, on an object's detail/edit screens; usually assigned per combination of record type and user profile.
15 character ID, the case sensitive record identifier shown in the standard UI URL.
18 character ID, the case insensitive record identifier (15 characters plus a 3 character case checksum), safe to use in external systems or comparisons where case may not survive.

Going deeper.
Open Setup's object management pages for a handful of standard objects (Account, Contact, Opportunity) in any org you have access to and look at their relationship fields before looking at anything else, you'll start to see the shape of the sharing and ownership model just from the relationship types, without reading a line of code.
Practice reading an unfamiliar org "top down": list its custom objects (the c ones), note which relationships are master detail versus lookup, and try to state in a sentence what the business process is, before opening any Apex class or trigger. You'll usually get most of the way there.
Look for roll up summary fields on parent objects and read what they're aggregating, they're often the fastest way to find out what the org's builders considered the important derived numbers for a given entity, without reading a single report definition.
Next: L03, Declarative First and the Real Clicks vs Code Boundary picks up directly from formula fields, validation rules, and roll up summaries, and asks the next question, when does declarative automation stop being enough, and what does "real code" actually buy you on this platform.


Part 7. Declarative First And The Flow Boundary.

Lesson 3, Declarative First and the Real Clicks vs Code Boundary.
Every line of Apex you write is a line an admin can no longer touch, a line that needs a test, and a line that spends from the same shared CPU budget as everything else in the org, so the decision to write it is not "can I," it's "have I earned it."

Tier: Novice Lesson handle: For a set of real automation requirements, a written decision table that routes each one to Flow or Apex with a justified reason, plus a diagram of the shared transaction budget those decisions all draw from.

Intuition.

Picture a building with two ways to change how a room works. The first way: walk up to a wall panel, flip labeled switches, and the change takes effect immediately. Anyone trained on the panel can do it, the change is visible to everyone who looks at the panel, and if you flip the wrong switch you flip it back. The second way: call an electrician, who opens the wall, rewires something, closes it back up, and hands you documentation of what changed. The rewiring can do things the panel can't, route power in ways the panel was never designed for, but now only an electrician can touch that wall again, and if the electrician makes a mistake, nobody finds out until something downstream stops working.

Salesforce automation is built the same way. The wall panel is declarative configuration, Flow Builder, validation rules, approval processes, a set of switches that live admins and non developers can see, understand, and safely operate inside the guardrails Salesforce built for them. The rewired wall is Apex, code that can do things the panel fundamentally cannot, but that only someone who reads code can touch, that has no undo button beyond redeploying a fixed version, and that draws on the same shared electrical capacity as the rest of the building (more on that shared capacity below, it's the same governor limit budget from Lesson 5, and it doesn't care whether the draw came from a switch or a rewire).

The temptation, especially for someone who already knows how to code, is to reach for the electrician's tools by default, because code feels more controllable, more precise, more like "real engineering." On this platform that instinct is backwards. The platform was built declarative first: most of what a business automation actually needs, update a field when a record changes, route a request for approval, send a notification, branch on a status, was designed to be expressible as switches on a panel, on purpose, so that the people who understand the business process can also be the people who maintain it. Code is not the senior move here. Code is the expensive move, and the platform expects you to justify reaching for it.

What's actually happening.

Why "declarative first" isn't a slogan, it's a cost structure.

On most platforms, "should this be code or config" is a taste question. On this platform it's an operational cost question with real, measurable dimensions:

Who can maintain it. A Flow lives in a visual builder that an admin, someone without a software engineering background, who owns the business process day to day, can open, read, and modify. An Apex class lives in source code that requires someone who can read and write a programming language, understands the org's deployment pipeline, and (per Lesson 9) has to get it through a release process. Every automation you write in Apex instead of Flow moves ownership of that piece of the business process out of the hands of the people who understand the business process and into the hands of whoever wrote the code, who may not still work there in a year.

What it costs to change safely. A validation rule or a Flow element can be edited and activated in minutes, tested by clicking through the UI, and rolled back by deactivating it. An Apex class requires updating a test class alongside it (Lesson 9 covers the 75% code coverage requirement to deploy to production, and every trigger needs at least one line of coverage), running that test suite, and deploying through whatever pipeline the org uses. This isn't bureaucracy for its own sake, it's the honest cost of the fact that code can do more, and "can do more" needs more verification before it's trusted in production.

What it draws from. This is the part that surprises people coming from a language and framework where "compute" feels close to unlimited. Every Flow interview and every Apex trigger that fires on the same record save spends from the same per transaction governor limit budget, the same pool of SOQL queries, DML statements, and CPU milliseconds covered in Lesson 5. A screen Flow calling out to code, a record triggered Flow doing a lookup, and a trigger doing its own query are not three separate budgets. They're three withdrawals from one account. A business process that "seems simple" in isolation can blow the transaction's limits when five different automations all fire off the same save and none of them knows about the other four. Declarative first doesn't make this problem go away, but it does mean the platform's own tooling (the Flow Builder's visual debugger, the "view dependencies" panel) gives you more visibility into what's about to fire than a codebase full of triggers scattered across dozens of Apex classes ever will.

None of this means code is bad. It means code is the tool you reach for once you've confirmed the panel genuinely can't do the job, not the tool you reach for because it's familiar.

The landscape you're actually working in today.

This part matters because the "right" declarative tool has changed, and guidance written even a couple of years ago may point you at something that's no longer where new work should go.

Salesforce has shipped three generations of point and click automation over the platform's history: Workflow Rules (the oldest, simplest, field updates, email alerts, and outbound messages triggered by simple criteria), Process Builder (a more capable successor that could branch, call subprocesses, and invoke Apex), and Flow Builder (the current and only actively developed generation, capable of everything the first two could do plus screens, loops, subflows, scheduled execution, and direct Apex integration).

As of December 31, 2025, Workflow Rules and Process Builder reached end of support. That is a specific, meaningful status, distinct from "removed" or "deleted": automations built in either tool that are already active in an org continue to execute exactly as before. Nothing breaks on that date. What changes is that Salesforce will no longer ship bug fixes for either tool. If you find a defect in how a legacy Workflow Rule behaves, there is no patch coming, your options are to work around it or migrate that automation to Flow. Salesforce provides a "Migrate to Flow" tool in Setup specifically for this transition, which walks an admin through converting an existing Workflow Rule or Process Builder process into an equivalent Flow.

The practical consequence for anyone doing new work: Flow Builder is the only supported declarative automation tool for new automation. If you're starting a new requirement today, you do not choose between Workflow Rules, Process Builder, and Flow, you choose Flow, or you choose Apex. The other two options exist only as legacy you might inherit and eventually need to retire.

The three Flow types you'll actually build.

"Flow" is a container for several different execution shapes, and picking the right one is itself part of the clicks vs code judgment, because each shape has a different trigger, a different audience, and a different relationship to the transaction.

Record triggered Flow. Fires automatically when a record is created, updated, or deleted, the direct declarative equivalent of an Apex trigger. This is the workhorse: field updates, related record creation, validation adjacent logic, and notifications that need to happen the moment a record changes. Because it fires on the save transaction, it shares that transaction's budget with every trigger and every other record triggered Flow on the same object, this is the fan out the sequence diagram below makes concrete.

Screen Flow. A guided, multi step interface a user actively runs, clicking a button, launching it from a Lightning page, or being routed into it from a list view action. This is the tool for anything that needs a human making decisions step by step: an intake wizard, a guided data correction process, a multi object creation flow where a user needs to review before committing. Screen Flows are declarative UI, and they cover a meaningful slice of what teams reach for a custom Lightning Web Component to build (Lesson 8 draws that line).

Scheduled Flow. Runs on a time based schedule rather than in response to a record event or a user, the declarative equivalent of scheduled Apex. Useful for batch style housekeeping: nightly cleanup of stale records, periodic recalculation, scheduled reminder notifications. Because it isn't tied to a single record's save transaction, it gets its own transaction context when it runs, but it's still bound by the platform's asynchronous governor limits (Lesson 5), and a Scheduled Flow that tries to process too many records in one run will hit the same kind of wall a poorly bulkified batch job would.

There are other Flow variants (autolaunched Flows invoked from Apex or other Flows, for instance), but these three cover the overwhelming majority of what a novice will be deciding between.

How the three generations relate to each other over time.

It helps to see the succession as a timeline of support status, not just a list of names:

Both legacy tools sit in the same place today: still running whatever was built in them, receiving no further fixes, and only leaving that state through an explicit migration to Flow. New work never enters the legacy branches at all.

The decision boundary: ownership and failure mode, not complexity.

The instinct many developers reach for is "if the logic is simple, use Flow; if it's complicated, use Apex." That's a bad heuristic, because "complicated" is subjective and Flow Builder can express surprisingly intricate branching before it becomes unmanageable. The boundary that actually holds up is about who should own this logic and what happens when it fails, not how many steps it takes.

Reach for declarative (Flow) when:
The logic belongs to the business process, not to the technical architecture, record updates, field driven branching, approval routing, and notifications that a business analyst or admin should be able to read and adjust without engineering involvement.
The people who will maintain this change over time are the org's admins, not its developers. If ownership of the requirement will realistically sit with an admin team, build it where an admin can open it.
The failure mode of a mistake is visible and correctable in the same tool. If a Flow's branching logic is wrong, an admin can open the Flow, see the faulty condition, and fix it in the builder, no deployment pipeline required.
It's approvals, record updates driven by field values, cross object field population, or notifications, the classic declarative territory that both Workflow Rules and Process Builder used to cover and that Flow now owns outright.

Reach for code (Apex) when:
The logic requires complex bulk processing, operating correctly and efficiently across hundreds or thousands of records in a single transaction, with control over exactly how queries and DML are batched. Flow can process collections, but hand tuned bulk logic with precise control over query shape and iteration is Apex's territory.
It needs a callout with retry logic, an outbound HTTP call to an external system where you need fine grained control over timeout handling, retry/backoff behavior, and error branching that goes beyond what a Flow's callout action exposes.
You're building a reusable service that many different consumers, multiple Flows, multiple triggers, an LWC, an API endpoint, need to call with one shared, tested implementation. Duplicating logic across five Flows because there's no code to centralize it in is a maintenance trap; a well named invocable Apex method that five Flows all call is not.
The requirement genuinely needs version control and tests as a first class property, logic complex enough, or risky enough, that you want a diffable history, code review, and an automated test asserting specific behavior before it ships. This isn't available to a Flow the same way; a Flow's version history exists, but it isn't the same discipline as a reviewed pull request against a test suite.

Notice what's not on the code side of this list: "it has more than three branches," "it's hard to read in the builder," or "I'm faster in code." Those are real practical pressures, but they're not the justification the platform is asking for. The justification is: does this logic need bulk control, external retry handling, reuse across many callers, or the discipline of tests and version history that only code gives you. If none of those apply, the fact that a Flow is annoying to build is not the same as it being the wrong tool.

Laid out as a decision tree, with the ending every path shares:

Whichever branch a requirement takes, it lands in the same place: one shared transaction budget that every automation on that object draws from, covered next.

The shared budget: why this decision isn't private to your automation.

Here's the part that makes this more than a style preference. Whatever you build, Flow or Apex, it does not execute in isolation. When a record is saved, every record triggered Flow bound to that object, every Apex trigger on that object, and any Process Builder or Workflow Rule still limping along from before December 2025 all fire within the same single transaction. They share one governor limit budget for that transaction: the same pool of SOQL queries, the same pool of DML statements, the same CPU time ceiling (Lesson 5 has the exact numbers).

This has a concrete consequence for the clicks vs code decision: choosing Flow over Apex does not make a requirement "free" from a resource standpoint. A record triggered Flow that queries related records inside a loop spends real SOQL queries from the transaction's budget just as surely as an un bulkified Apex trigger would. The platform's tooling makes Flow's resource use more visible, you can see the elements in the builder and reason about what each one does, but visibility isn't the same as immunity. A save that fires three Flows and a trigger, each independently reasonable, can still exhaust the transaction's query or DML budget if nobody is thinking about the object's total automation load, not just their one piece of it.

Here is what that fan out actually looks like for a single Opportunity save, with three independent automations all firing inside one transaction:

None of Flow A, Flow B, or the trigger can see what the others spent. Each one looks reasonable in isolation. The transaction either has room for all three, or it doesn't, and if it doesn't, the failure shows up as the whole save failing, not as a clean error pointing at whichever automation happened to be last in line.

This is also exactly why the "reusable service, testable in isolation" justification for Apex matters: a well written Apex service can be written once, bulkified once, and called from multiple places without each caller re deriving its own resource hungry logic. A pattern where five different Flows each independently query the same related object because nobody centralized that lookup is a resource problem hiding behind five reasonable looking pieces of declarative configuration.

The workflow (copy this).

This is how you route a real automation requirement to Flow or Apex, and document why, so the decision survives contact with the next engineer who reads it.

Step 1: State the requirement as a business sentence, not a technical one.

Write down what needs to happen in plain language, "when an opportunity closes as won, create a follow up task for the account owner", before thinking about implementation at all. If you can't state it this way, you don't understand the requirement well enough to route it yet.

Step 2: Ask who owns this process today, and who will own the fix when it's wrong in six months.

If the honest answer is "the sales ops admin," that's a strong pull toward declarative. If the honest answer is "whoever's on the platform engineering team," that's a signal code may be acceptable, but it's not yet a justification.

Step 3: Check the requirement against the four code triggers.

Does it need complex bulk processing across many records in one pass? Does it need a callout with custom retry/backoff logic? Will multiple different callers (Flows, triggers, UI, integrations) need to invoke the exact same logic? Does its risk profile genuinely call for tests and version controlled review? If none of these are true, default to Flow.

Step 4: If it's Flow, pick the type.

Fires on a record change becomes record triggered Flow. A human runs it interactively becomes screen Flow. Runs on a schedule independent of any single record becomes scheduled Flow.

Step 5: If it's Apex, identify which of the four triggers justified it, explicitly, in writing.

Don't just write "Apex", write why. "Apex: needs a callout to the shipping carrier's API with custom retry on 5xx responses" is a decision another engineer can evaluate later. "Apex: seemed cleaner" is not.

Step 6: Note what else already fires on this object.

Before shipping, check whether other Flows or triggers already run on saves to this object. If they do, your new automation is not the only thing spending from that transaction's budget, factor that into the bulk processing question in Step 3.

Produce the artifact.

The artifact is a decision table covering a realistic set of automation requirements, with a written justification column and a note on shared transaction exposure. Fill in your own requirements using this template.

Worked example:

Pitfalls.

Pitfall 1: Defaulting to Apex because you already know how to code.

The tell: a requirement that's a straightforward field update or notification gets written as an Apex trigger "because it was faster to write," and six months later an admin needs a business rule changed and has to file a ticket instead of clicking a checkbox.

Fix: Run the requirement through Step 3 of the workflow before opening a code editor. If none of the four code triggers apply, build it in Flow even if you personally find code faster to write. Speed for you today isn't the cost being measured, maintainability for the org over the requirement's lifetime is.

Pitfall 2: Assuming Workflow Rules or Process Builder are still fine to build in because "they still work."

The tell: an existing org has active Workflow Rules, and a new requirement gets bolted onto one of them because it's already there and "just needs one more condition."

Fix: End of support means no more bug fixes, not that new work belongs there. Any new automation, even a small addition to an existing legacy rule, should go into Flow. If you're touching a Workflow Rule or Process Builder process anyway, that's the moment to run it through the Migrate to Flow tool rather than extending the legacy tool further.

Pitfall 3: Believing a Flow can't cause a governor limit problem because "it's declarative."

The tell: a record triggered Flow with a query inside a loop element ships without review, on the assumption that Flow Builder's guardrails prevent resource problems automatically.

Fix: Flow Builder gives you tools to build efficiently, but it does not force you to. A query action placed inside a loop element executes once per loop iteration, spending from the transaction's SOQL budget exactly like an un bulkified Apex query would. Treat "bulkify your logic" as a Flow discipline, not just an Apex one.

Pitfall 4: Treating the Apex justification triggers as permanent once claimed.

The tell: a class was written in Apex two years ago because it needed a callout; the callout was later removed, but the class stayed in Apex out of inertia, even though what remains is now a simple field update an admin could own.

Fix: The four triggers justify code at the time you write it, they don't grandfather the whole class forever. When a requirement's shape changes, re run it through Step 3. If none of the original justifications still apply, migrating the logic back to declarative is a legitimate simplification, not wasted effort.

Pitfall 5: Building five separate Flows that each independently query the same related data.

The tell: five different record triggered Flows on the same object, each with its own "get related records" element pointed at the same relationship, none of them aware the other four exist.

Fix: This is where the "reusable service" justification for Apex earns its keep, a single invocable Apex method that all five Flows call centralizes the query once and gives you one place to bulkify it. Alternatively, consolidate the logic into fewer Flows if the branching allows it. Either way, before shipping a new automation, check what else already runs on saves to that object (Step 6) so you're not adding a sixth independent query to a transaction that's already crowded.

Terms used.
Autolaunched Flow, a Flow invoked programmatically (from Apex, another Flow, or a Process) rather than by a screen or a schedule; not covered in depth here but the mechanism that lets Apex and Flow call into each other.
Declarative automation, configuration built through point and click tools (Flow Builder, validation rules, approval processes) rather than written in a programming language; admin maintainable by design.
End of support, Salesforce's status for Workflow Rules and Process Builder as of December 31, 2025: existing automations keep executing, but no further bug fixes ship.
Migrate to Flow, the Setup tool that converts an existing Workflow Rule or Process Builder process into an equivalent Flow.
Process Builder, the second generation of declarative automation, more capable than Workflow Rules but now end of support; superseded by Flow.
Record triggered Flow, a Flow that fires automatically on record creation, update, or deletion, the declarative counterpart to an Apex trigger.
Scheduled Flow, a Flow that runs on a time based schedule rather than in response to a record event.
Screen Flow, a Flow that presents a guided, multi step interface a user actively runs.
Workflow Rule, the original, simplest generation of declarative automation (field updates, email alerts, outbound messages); now end of support.

Going deeper.

Read: Open Setup and find the Flows list view in your own org (or a Developer Edition org if you don't have one). Look for the "Migrate to Flow" entry point and, if the org has any legacy Workflow Rules or Process Builder processes, walk through what the migration tool shows you without actually completing the migration, just to see how it maps legacy logic onto Flow elements.

Practice: Take three real automation requirements from a project you're familiar with, or invent three plausible ones for a common object like Opportunity or Case, and run them through the full workflow above, producing the decision table with real justifications, not placeholders.

Bridge to L04 and L05: This lesson established when code is justified. The next lesson, on Apex triggers and the trigger handler pattern, assumes you've already decided code is the right tool and shows you how to structure that code so a single object doesn't end up with five uncoordinated triggers fighting for the same transaction budget. And the governor limit numbers this lesson deliberately left unquoted for Flow, but stated precisely for Apex, are coming in full in Lesson 5.


Part 8. Apex Triggers And The Handler Pattern.

Apex, Triggers, and the Trigger Handler Pattern.
Writing Apex for a bulk first execution context, with one trigger per object delegating to a testable handler.

Tier: Novice Lesson handle: A trigger never fires for one record. Write it as if it never will.

Intuition.

Picture a mail sorting facility that receives packages in trucks, not one at a time through a mail slot. A truck backs up to the dock, the doors open, and out comes a pallet of two hundred boxes. The sorting facility's whole design assumes this: conveyor belts sized for pallets, workers scanning boxes in batches, a manifest that lists everything on this truck as one unit. If a worker at this facility only knew how to open a mail slot and process one envelope at a time, they would be paralyzed the moment a truck arrived, or worse, they'd try to process the truck one box at a time by hand, checking a paper ledger for every single box, and the line behind them would back up until the whole facility ground to a halt.

Apex triggers are that sorting facility, and Salesforce is that truck. When someone edits one record in the UI, sure, one box comes through, a truck with a single box on the pallet. But when a data import runs, when an integration pushes updates, when a Flow does a bulk update, when a batch job processes a chunk of records, the truck arrives full: up to two hundred records land on the trigger's dock in a single invocation. The trigger does not fire two hundred times. It fires once, and it is handed all two hundred records together, in a list.

This is the single fact that separates code that works forever from code that works until the day it matters. If you write your trigger logic assuming there's one record, reach into and work with it directly, query something for just that one record, insert one related record, your code will pass every manual test you run in the sandbox, because you'll always be testing by editing one record in the UI. Then a real data load hits it. Two hundred records arrive on the truck. Your code either does the wrong thing (only the first box gets sorted, the other 199 sit ignored) or, far more commonly, it tries to do a database query or a database write inside a loop over the 200, and the sorting facility's own resource limits, the governor limits you'll meet properly in the next lesson, physically cannot allow that many trips to the database in one transaction. The transaction dies. The whole truckload rolls back. Nothing was sorted, and the exception message that greets the person running the data load is cryptic and unhelpful.

So before you write a single line of Apex, internalize this: a trigger is a facility built to receive a truck, and the correct code is code that processes the truck's manifest as one job, one query to look up everything the batch needs, one loop in memory to do the work, one database write for everything that changed. Never one trip per box.

What's actually happening.

Apex, briefly, as a language.

Apex is a strongly typed, class based, Java flavored language. If you've written Java or C, the syntax will feel immediately familiar: classes, interfaces, access modifiers (public, private, global), typed collections (, ), for loops, try/catch, and so on. What makes it distinct is that database access is built directly into the language grammar rather than bolted on as a library call.

SOQL (Salesforce Object Query Language) is embedded in the syntax with square brackets:

That's not a string being parsed at runtime and handed to a driver, it's a first class language construct, checked at compile time against your actual schema. Misspell a field name and the class won't compile.

DML (Data Manipulation Language, insert, update, delete, upsert) is likewise a language keyword, not a method call:

That's the whole surface an experienced engineer needs to start reading Apex comfortably. The part that actually requires new instincts isn't the syntax, it's the execution context the code runs inside, and that's the rest of this lesson.

The context: a trigger fires once per batch, up to 200 records.

Here is the fact to memorize before anything else: a trigger invocation is handed a batch of records, never a single record in isolation, and that batch can contain up to 200 records.

Where does 200 come from? It's the batch size the platform uses when it hands work to triggers, the size of one "truck." A single UI save produces a batch of one (a truck with one box). But:
A Data Loader import processes records in batches, and each batch invokes the trigger once with up to 200 records.
An API integration inserting or updating many records at once triggers the same batching behavior.
A Flow performing bulk record operations, or a Batch Apex job processing its scope, likewise hands the trigger a multi record batch.

The trigger code has no idea, and should not care, whether it received one record or two hundred. It should be written identically either way, as code that operates on a collection.

This is where the classic beginner mistake lives:

This compiles. It passes a test where you create one Account in the UI. It silently does the wrong thing, only touching the first record, the moment 200 Accounts arrive in one batch, and every record from index 1 through 199 is left untouched with no error raised. Worse versions of this mistake put a SOQL query or a DML statement inside a for loop over Trigger.new, which doesn't silently misbehave, it throws a governor limit exception and rolls back the entire batch, because now you're attempting 200 separate database round trips in a context that permits only a small fixed number of them per transaction (the next lesson covers this budget in detail).

The fix is always the same shape: loop over the collection once to gather what you need, do one query (if any) for everything the whole batch requires, loop again in memory to compute results, and do one DML statement for everything the whole batch produced. This discipline is called bulkification, and it is not optional style, it is the only way trigger code survives contact with a real data volume.

Context variables: what the trigger can see.

Inside a trigger, Salesforce populates a set of implicit context variables that describe what fired and what the records looked like:
Trigger.new, a List of the records after the change (available on insert, update, undelete).
Trigger.old, a List of the records before the change (available on update, delete).
Trigger.newMap, a version of Trigger.new, keyed by record Id (not available on insert, because the records don't have Ids yet before they're saved).
Trigger.oldMap, a version of Trigger.old.
Boolean context flags, Trigger.isInsert, Trigger.isUpdate, Trigger.isDelete, Trigger.isUndelete, Trigger.isBefore, Trigger.isAfter, let one trigger body branch on which event fired.

The map variants exist specifically so you can detect change: comparing against for each record is how you write "only do this if the field actually changed" logic across a whole batch, without a separate query.

The before/after split.

Every trigger event happens at one of two moments relative to the database write, and the two moments have very different rules.

Before triggers (, ) run before the records are committed to the database. This is your chance to look at and change the records themselves, set a default value, normalize a field, compute a derived value, by directly mutating fields on the Trigger.new records. Whatever you change here gets saved as part of the same write; you never issue DML to save changes to the trigger's own records in a before context, because the platform is about to write them anyway. Since nothing has hit the database yet, records in a before insert context have no Id.

After triggers (, ) run after the records are committed. Now Trigger.new records have real, permanent Ids. This is the right place to do anything that needs an Id that didn't exist before, creating related child records, calling out to another system with the new record's identifier, updating a different object based on what just happened. Because the records are already saved, changing a field on Trigger.new here does nothing on its own; if you need to modify the same records further, that requires a separate DML statement, and separate DML statements have consequences.

That last point deserves its own line: before triggers avoid DML because the save is about to happen anyway, and avoiding an extra DML statement also avoids re entrancy, issuing DML on the trigger's own object from inside its own trigger can cause the trigger to fire again on those records, and a badly guarded recursive re fire is a classic way to blow through the DML statement and CPU time budgets or create an infinite loop. after triggers doing DML on related objects don't have this specific self recursion risk, but any DML anywhere still consumes the shared per transaction budget covered in the next lesson.

The rule of thumb: mutate in memory in before, do related record work and anything ID dependent in after.

The trigger handler pattern.

A trigger body written directly in the file is hard to unit test, Apex test classes can insert records and let the trigger fire, but they can't call trigger logic as an isolated method, and untestable logic tends to rot. The pattern the Salesforce developer community converged on to fix this, with no single canonical author, though lineage is usually traced back to Kevin O'Hara's early trigger framework and carried forward by successors like the Trigger Actions Framework, is the trigger handler pattern.

The shape: exactly one trigger per object, and that trigger's entire body is a thin dispatcher that delegates every context to a handler class. The handler holds the real logic as ordinary, testable methods, one method per context (beforeInsert, afterUpdate, and so on), which means you can call those methods directly from a test without needing the full trigger machinery to fire. A well built handler also exposes two more things: an explicit ordering of the pieces of logic that run in each context (so "validate, then default, then calculate" is a readable list, not an accident of file position), and a bypass switch, a static flag or custom setting a script or another trigger can set to skip the handler's logic entirely, which matters enormously during data migrations and integration replays where you deliberately do not want your automation re running.

Say this plainly, because guides and blog posts often blur it: the trigger handler pattern is a widely adopted community convention, not an official Salesforce standard. Salesforce's own documentation does not mandate it, ship an official framework for it, or require it to pass any review. You will find it in the overwhelming majority of professionally maintained orgs because it solves real, recurring pain, testability, ordering, recursion control, but you adopt it because those problems are real in your org, not because a platform doc told you to.

Notice the ordering is explicit and numbered inside each context, that's the whole point. Anyone reading the handler can see exactly what runs, in what order, and can add a new step by inserting a line rather than hoping their new trigger doesn't race an existing one.

Testing, Test.startTest/Test.stopTest, and the coverage gate.

Apex test classes are marked with the annotation, and test methods inside them are marked (or the older testMethod keyword) as well. A test class runs in its own transaction with its own fresh, empty view of the org's data, you don't see the real org's records, and the real org never sees anything your test inserts. This means every test has to set up its own data: insert the Accounts, Contacts, or whatever records the logic under test needs, before exercising it.

Inside a test method, code wrapped between and gets a fresh set of governor limits, separate from whatever the test's setup code already consumed. This exists so that setup heavy tests (inserting a lot of records to establish realistic state) don't eat into the limit budget you're actually trying to test against. also forces any asynchronous work queued inside the block, calls, Queueable jobs, scheduled jobs, to run synchronously before the method continues, which is how you can assert on the results of async work inside a synchronous test.

That test deliberately inserts 200 records, not one, because a test that only ever exercises a single record will never catch the exact mistake this lesson opened with.

Then the hard gate, stated precisely because it is often misquoted: to deploy Apex to a production org, the org wide average code coverage across all Apex must be at least 75%, and every trigger must have at least one line of test coverage. Coverage is a deploy gate, not a quality signal on its own, a test with no meaningful assertions can hit 100% coverage on a method while proving nothing about whether it's correct. Write tests that assert real outcomes (record counts, field values, exception behavior on bad input) against realistic bulk data, and let the coverage percentage be a byproduct of that discipline rather than the goal itself.

Execution mode: triggers always run in system mode.

One fact to carry forward, because it becomes sharply relevant when you study the platform's security model: Apex triggers always execute in system mode and cannot declare a sharing keyword or an explicit access mode. A regular Apex class can be marked, or, and, depending on the API version it's compiled against, database operations inside it can run in system mode or enforce the running user's permissions. A trigger has no such declaration available to it at all; it simply runs with full system level access to the object it's defined on, every time, regardless of API version or who caused it to fire.

This means any access control enforcement that needs to apply to the effects a trigger produces has to be built deliberately inside the trigger's logic (or inside the handler/service classes it calls), it is never inherited automatically the way it can be for an ordinary class.

The workflow (copy this).

Follow this sequence every time you build automation on an object with a trigger.

1. Confirm a trigger is the right tool.

Before writing a trigger, check whether the requirement can be met declaratively. Triggers are for cases that genuinely need bulk safe procedural logic, complex branching across many objects, or integration callouts with real error handling, not for a field default a formula field could handle.

2. Create (or confirm) exactly one trigger for the object.

If a trigger already exists for the object, add your logic to its handler rather than creating a second trigger. Multiple triggers on the same object for the same event is a common source of unpredictable ordering.

3. Write the trigger body as a thin dispatcher.

The file itself should do nothing but check the bypass switch and call into the handler with the context. No business logic lives in the trigger file.

4. Write handler methods per context, in explicit order.

One method per relevant context (beforeInsert, beforeUpdate, afterInsert, afterUpdate, beforeDelete, afterDelete, afterUndelete, only the ones you actually need). Inside each, list the steps in the order they must run, as a readable sequence of calls, not as tangled inline logic.

5. Assign work to before or after correctly.

Field defaulting and derivation on the trigger's own records becomes before, mutate in memory, no DML. Anything needing an Id, or touching a related object becomes after, with DML batched into as few statements as possible.

6. Write bulk first from the first line.

No SOQL or DML inside a loop over Trigger.new or Trigger.old. Query once (if needed) into a Map keyed by Id, loop in memory, accumulate results into a List, and issue one DML statement per operation type at the end.

7. Add the bypass switch.

Give the handler a way to be skipped entirely, a static Boolean, a custom setting, whatever fits the org's existing conventions, so data migrations and integration replays can opt out deliberately.

8. Write bulk tests before declaring it done.

At minimum, one test that exercises a single record and one that exercises 200 records inserted or updated together. Assert real outcomes, not just "no exception was thrown." Confirm coverage meets the 75% org wide bar and that the trigger itself has at least one covered line.

9. Trace the batch through on paper.

Before shipping, walk through what happens when 200 records arrive at once: how many SOQL queries fire, how many DML statements fire, and whether either count is fixed regardless of batch size (it should be) or grows with the batch size (it shouldn't).

Produce the artifact.

Fill this out for any trigger you're building or reviewing. It forces the before/after and bulk safety decisions into the open before code gets written.

Pitfalls.

Pitfall 1: Assuming Trigger.new has exactly one record

Code that reaches directly into, or that otherwise treats the trigger as firing per record, works perfectly in manual UI testing and breaks the moment a real bulk operation arrives.

The tell: any indexing into Trigger.new or Trigger.old by a fixed position  instead of iterating the whole collection.

Fix: always process the full collection with a for loop or a bulk oriented method call. Never assume a batch size of one.

Pitfall 2: SOQL or DML inside a loop over the trigger records

A query or a DML statement placed inside a loop issues one database round trip per record. Two hundred records means two hundred round trips inside one transaction, which blows past the fixed per transaction limits covered in the next lesson and throws an uncatchable in practice limit exception, rolling back the entire batch.

The tell: a or insert/update/delete statement literally inside the body of a loop that iterates trigger records.

Fix: move the query above the loop (querying for everything the whole batch needs at once, typically into a ) and move the DML below the loop (accumulating results into a List during the loop, then issuing one DML statement after it ends).

Pitfall 3: Doing DML on the trigger's own records inside a before context

A trigger that calls (or similar) to save a field change is redundant at best, the platform is about to save those records anyway, and at worst causes re entrant firing that's hard to reason about and easy to turn into runaway recursion.

The tell: DML against the trigger's own SObject type appearing inside a before context handler.

Fix: in before contexts, mutate the fields on the Trigger.new records directly in memory and let the platform's own save carry the change through. Reserve DML for after contexts and for objects other than the one the trigger is defined on.

Pitfall 4: Multiple triggers on the same object

A second trigger gets added to an object, maybe by a different team, maybe because someone didn't realize one already existed, and now two independent trigger bodies fire on the same event with no defined relative order and no shared bypass mechanism.

The tell: searching Setup for triggers on an object returns more than one for the same object.

Fix: consolidate into a single trigger delegating to a single handler (or a handler that itself composes multiple ordered pieces of logic). One trigger per object, full stop.

Pitfall 5: Business logic living directly in the file

Conditionals, field math, and callouts get written straight into the trigger body because it was faster than creating a handler class. This logic is now nearly impossible to unit test in isolation, a test has to insert real records and let the whole trigger fire just to exercise one branch, and it tends to accumulate without any visible ordering.

The tell: a file with more than a handful of lines, or with if statements and business rules inside it.

Fix: reduce the trigger body to a bypass check and a call into a handler class. Move every piece of logic into named, individually testable handler methods.

Pitfall 6: Coverage without assertions

A test method inserts records, lets a trigger fire, and ends, no System.assertEquals, no check on the resulting state, nothing that would fail if the logic were wrong. It contributes to the 75% coverage number and gates deployment, but it proves nothing.

The tell: a test method with no assertion statements, or assertions that only check "no exception was thrown."

Fix: assert on the actual outcome, the field values, the record counts, the related records created, the specific exception type and message for invalid input. Coverage percentage should be a side effect of testing real behavior, not the goal being optimized for directly.

Pitfall 7: Believing a trigger can run "as the user" like a class can

Someone reads about the user mode Apex shift and assumes it applies to triggers too, that a trigger will now enforce the running user's field level security and sharing automatically.

The tell: expecting a trigger's DML or SOQL to be restricted by the running user's permissions without any explicit enforcement code inside the trigger or its handler.

Fix: remember triggers always run in system mode, with no sharing keyword and no access mode declaration available at all. If a trigger's effects need to respect the running user's access, that enforcement has to be written deliberately inside the trigger's own logic, it is never automatic.

Terms used.
Apex, Salesforce's strongly typed, Java flavored programming language, with SOQL and DML built directly into the syntax.
SOQL (Salesforce Object Query Language), the query language for reading records from the platform's data store, embedded in Apex syntax with square brackets and checked at compile time against the schema.
DML (Data Manipulation Language), the insert/update/delete/upsert keywords used to write changes to the database; a first class part of Apex syntax, not a library call.
Trigger, a piece of Apex that runs automatically when records on a given object are inserted, updated, deleted, or undeleted; invoked once per batch of up to 200 records, never once per record.
Batch (trigger context), the collection of records, up to 200, handed to a single trigger invocation. Where the batch comes from (UI save, data load, API call, Flow, Batch Apex) varies; the trigger code must handle any size uniformly.
Bulkification, the discipline of writing trigger and Apex logic to operate on collections with a fixed, small number of SOQL queries and DML statements regardless of how many records are in the batch, rather than one query or DML statement per record.
Trigger.new / Trigger.old, the List of records after and before the change, respectively, available in the relevant contexts.
Trigger.newMap / Trigger.oldMap, versions of the above, used to look up a specific record's before/after state by Id and detect field level change across a batch.
Before context, a trigger context (, ) that runs prior to the database commit; the place to mutate the trigger's own records in memory without DML.
After context, a trigger context (, ) that runs after the database commit, when records have real Ids; the place for DML against related records and anything Id dependent.
Trigger handler pattern, a community convention (not an official Salesforce standard) of one trigger per object that delegates its entire body to a handler class holding testable, ordered logic, typically with a bypass mechanism. Traces its lineage to community frameworks including Kevin O'Hara's early trigger framework and successors like the Trigger Actions Framework.
Bypass switch, a mechanism (commonly a static Boolean flag or a custom setting) that lets calling code deliberately skip a handler's logic, used during data migrations and integration replays., the annotation marking a class or method as Apex test code, which runs in its own isolated transaction with no visibility into the org's real data.
/, test code markers that grant the enclosed code a fresh set of governor limits (separate from setup code) and force any queued asynchronous work to run synchronously before the method continues.
Code coverage gate, the deployment requirement that Apex code coverage be at least 75% org wide, with every trigger having at least one covered line, in order to deploy to a production org.
System mode, an execution mode with full access to data and metadata, ignoring the running user's object, field, and record level permissions. Apex triggers always run this way and cannot opt out of it.

Going deeper.

Read:
The Apex Developer Guide's sections on triggers and on testing, read the trigger context variables reference directly rather than from memory, since exact availability per context (for example, which variables are populated on insert versus update versus delete) is easy to misremember.
Community write ups on the trigger handler pattern and its lineage (Kevin O'Hara's original framework, and later community frameworks like the Trigger Actions Framework), read a couple of different implementations side by side to see that the shape (one trigger, a handler, explicit ordering, a bypass) is the convention, while the specific class structure varies by author.
The Apex testing best practices documentation on writing meaningful assertions and bulk test data, which goes well beyond "hit 75%."

Practice:

Take an object in a sandbox (or a scratch org) with no existing trigger and build one from scratch following the workflow above: a single trigger delegating to a handler, a before context method that defaults a field in memory, an after context method that creates one related child record per parent, a bypass switch, and two tests, one single record, one 200 record. Then deliberately break bulk safety (move a query inside the loop) and watch the 200 record test fail with a limit exception. Put it back. This is the fastest way to feel viscerally why bulkification isn't optional.

Bridge to Rung 5:

This lesson established the shape bulk safe Apex has to take, but only gestured at why the limits are so unforgiving. Rung 5 makes that precise: the exact per transaction ceilings on SOQL queries, DML statements, CPU time, and heap; why they're enforced this strictly on a shared multi tenant runtime; and how choosing an asynchronous execution boundary (, Queueable, Batch, Scheduled) gives a piece of work a fresh limit budget rather than just "making it faster." The trigger handler shape you just learned is what makes it possible to reason clearly about which piece of logic is consuming which part of that budget.


Part 9. Governor Limits By Design.

L05, Governor Limits as the Defining Constraint.
The per transaction resource budget isn't a performance ceiling you bump into occasionally, it's the specification your code is written against from the first line, because the runtime is shared and nobody gets to raise it.

Tier: Intermediate Lesson handle: Take one save on a busy object, enumerate every SOQL query and DML statement everything that fires on it will issue, and show the running total against the transaction's budget.

Intuition.

Picture a shared commercial kitchen. A dozen food trucks rent time in it, each running their own menu, their own staff, their own equipment. The kitchen doesn't care whose burger is on the grill, it cares that nobody hogs all six burners for forty minutes, nobody leaves every pot dirty and stacked in the sink, nobody runs the walk in door open long enough to spoil everyone else's inventory. So the kitchen manager posts hard rules on the wall: max four burners per fifteen minute slot, dishes must be back in circulation within an hour, walk in door closed within ten seconds. Break a rule and your slot ends immediately, food half cooked, no appeal.

That's a governor limit. Salesforce runs your Apex transaction on shared infrastructure alongside every other customer's orgs, at the same moment, on the same physical machines (rung 1 established this). If your code could run an unbounded number of database queries or hold the CPU indefinitely, one badly written trigger in one org could degrade the platform for everyone else sharing that hardware. So instead of trusting each tenant to behave, the platform enforces hard, fixed ceilings on every transaction, a maximum number of queries, a maximum amount of memory, a maximum slice of processor time, and if you cross any one of them, the transaction is killed and rolled back, no partial credit, no appeal to a human, no environment variable that raises the number.

Here's the part that trips up experienced engineers arriving from other stacks: on most platforms, resource limits are things you tune. You profile, you find the query that's slow, you add an index, you scale the box, you raise a connection pool size in a config file. Governor limits are none of that. They are fixed by Salesforce, identical for every customer, non negotiable through any support channel, and, this is the crucial reframe, they are not a warning sign that your code is inefficient. They are the actual specification for how Apex code must be shaped. You don't write code and then optimize it to fit inside the limits. You design against the limits from the first line, the same way you'd design a shipping container's contents against its fixed dimensions rather than pack it and hope.

The kitchen has one more feature worth carrying forward: a food truck that needs to slow braise a brisket for six hours doesn't try to do it during its fifteen minute burner slot. It preps ingredients during the slot and hands the actual braising off to a separate overnight process with its own separate time allowance. That's the async boundary you'll meet later in this lesson, moving work to, Queueable, Batch, or Scheduled Apex doesn't just move it off the critical path, it hands the work a fresh set of limits to work within. Understanding when and how to make that handoff is half of writing Apex that survives contact with real data volume.

What's actually happening.

Why the limits exist, and why they're fixed.

Rung 1 covered the mechanism: your org is a logical tenant inside a shared runtime, not a machine you were given. Governor limits are the enforcement layer of that arrangement. Every transaction, a button click, a REST call, a scheduled job firing, a trigger cascading through automation, gets a fresh, isolated budget of resources for that single transaction, and the platform tracks consumption against that budget in real time as your code runs. Cross any single ceiling and Salesforce throws a LimitException that, in practice, you cannot meaningfully catch and recover from, the transaction is over, and everything it did rolls back.

The fixed part is not an accident or a temporary limitation waiting for a bigger server. It's the mechanism that makes multi tenancy survivable at all. If Salesforce support could raise your SOQL limit because your org "really needs it," the ceiling would stop meaning anything, and the platform would be back to trusting individual customers not to overwhelm shared hardware, the exact problem the limits exist to prevent. So the numbers below are not targets to approach carefully. They are walls. Design so you never get close.

The numbers, verbatim, per transaction.

These are the ceilings from the Apex Developer Guide, current as of API 67.0 (Summer '26). Memorize the shape of this table before you memorize the individual numbers, the pattern (a query count limit, a row limit, a DML count limit, a DML row limit, a CPU limit, a memory limit) is what generalizes; the exact figures are what you look up when you need precision.

Sitting alongside that table: a maximum of 50 method invocations per transaction; a maximum of 50 System.enqueueJob calls from a synchronous context, collapsing to just 1 if you're already inside an async context (a Queueable can enqueue exactly one more Queueable, not fifty, this is the mechanism that stops infinite chaining); and a platform wide ceiling of 100 Apex classes scheduled concurrently (only 5 in a Developer Edition org).

Two things about this table deserve to be said explicitly rather than left implicit. First, the async column has higher ceilings than sync across the board, double the SOQL queries, six times the CPU time, double the heap. That's the concrete, numeric reason async Apex exists as a pattern, not just "because callouts are slow." Second, and this is the trap that catches people who've internalized "async means the async column applies", Scheduled Apex is asynchronous in every practical sense (it runs on a cron, off the immediate request path) but it is governed under the synchronous limits. A scheduled job that assumes it has 60,000 ms of CPU because it's "async" will hit the wall at 10,000 ms. This single fact has cost more than one engineer a debugging afternoon, because the natural assumption, everything not running inline with a user click gets the generous budget, is simply wrong for this one execution context. Flag it now so you don't discover it in production.

One more grounding point: these are per transaction numbers, and "transaction" doesn't mean "your Apex method." It means the entire unit of work that started when the outermost trigger, button click, batch chunk, or API call began, and everything that fires as a consequence of it, your trigger, three other triggers on the same object, a handful of record triggered Flows, roll up summary recalculation, sharing recalculation, all draw from the same pool of 100 queries and 10,000 ms. You'll come back to this at the end of the lesson, because it's the single most commonly mis scoped idea in governor limit thinking.

Bulkification: the only style that survives.

If the limits are the specification, bulkification is the coding style that specification forces on you. The rule is short: never put a SOQL query or a DML statement inside a loop. Every iteration of a loop that queries or writes is one more unit consumed from a budget that doesn't grow no matter how many records show up.

The mechanical pattern that satisfies this, every time, has three steps:
Query once, into a map keyed by Id. If you need related records for every item in a trigger batch, issue one SOQL query, using an IN clause against the batch's Ids, or a relationship subquery, and load the results into a.
Loop in memory. Iterate the trigger batch (or whatever collection you're processing) and read from the map you already built. No database access happens inside this loop, it's pure in memory logic, and pure in memory logic doesn't consume any governor budget worth worrying about (heap aside).
Accumulate into a list, then issue one DML statement at the end. Instead of updating each record as you go, collect the changed records into a inside the loop, and call a single update (or insert, or upsert) on the whole list after the loop finishes.

The result: whether the trigger fires for 1 record or 200, the transaction issues the same fixed handful of queries and DML statements. That invariance, resource consumption independent of record count, up to the platform's own batch ceiling, is the entire point. Code that queries or writes once per record works flawlessly against the five test records in a sandbox and then throws a LimitException the day someone imports a real 200 record file, because 200 records times "one query per record" blows straight through the 100 synchronous query ceiling. This isn't a rare edge case to guard against, it's the default volume any real data load, integration, or bulk API call will hand your trigger, which is why rung 4 already told you to write triggers as if they'll never see a single record.

An unbulkified loop failing, versus the bulkified rewrite.

The sequence below shows the same requirement, "look up each Contact's Account and update a field on it", implemented two ways. The first issues one SOQL query per Contact and one DML statement per Contact; the second issues exactly one of each, regardless of batch size.

The unbulkified version isn't slightly worse, it's categorically broken at scale. It will pass every test you write against a handful of records and then fail the first time it meets real data, which is exactly the trap: the failure is invisible until volume exposes it, and by then it's usually a production incident during a data load rather than something caught in review.

Choosing an async boundary.

Sometimes bulkification alone isn't enough, the work genuinely needs more room than even the async column limits inside the current transaction provide, or it needs to happen after a callout that can't run synchronously from a trigger, or it needs to process a data volume too large for any single transaction regardless of how well it's bulkified. That's when you move work to an async execution context, and the reason to do that is fundamentally about limits, not about speed. Handing work to, Queueable, Batch, or Scheduled Apex hands it a fresh transaction with its own governor budget, separate from the transaction that triggered it.

Each of the four options makes a different tradeoff:
methods are the simplest form: fire and forget, run in their own transaction at some point after the current one commits, capped at 50 invocations per transaction. The catch is the parameter contract, methods accept only primitive types and collections of primitives (no sObjects, no complex objects), which pushes you toward passing Ids and re querying inside the future method. There's no way to monitor or chain from a call once it's fired.
Queueable Apex is the modern general purpose async tool: it accepts real objects as state (implement Queueable, hold whatever you need as instance fields), and, critically, a Queueable can enqueue another Queueable, giving you a chaining mechanism doesn't have. That chaining is exactly why the enqueue limit collapses from 50 to 1 once you're already inside an async context: unrestricted chaining would let one bad job spin forever.
Batch Apex is built for processing large record sets that don't fit in a single transaction at all: it implements a start/execute/finish contract, and the platform automatically chunks the record set into scope sized pieces, each running as its own governed transaction. (The default and maximum scope size, Database.Stateful semantics for carrying state across chunks, and the maximum number of concurrently active batch jobs are details worth confirming in current docs before you design a batch job around specific numbers, they weren't verified for this lesson.)
Scheduled Apex runs on a cron like schedule via the Schedulable interface, and, as flagged above, is the one option that does not get the generous async limits. Treat anything you schedule as if it were running synchronously, because governance wise, it is.

The flowchart below threads that decision, including the gotcha that scheduled Apex doesn't get the reward you'd expect from being asynchronous.

A transaction's lifecycle: accumulation, then commit or rollback.

It helps to see the whole transaction as a single state machine rather than a sequence of independent operations. Every SOQL query, every DML statement, every millisecond of CPU accumulates against the budget the moment the transaction begins, and the moment any single ceiling is crossed, the entire transaction, no matter how much useful work it already did, rolls back as if none of it happened.

The note on that diagram is the emotional core of this lesson. Governor limits don't fail gracefully. There's no partial success, no "committed what fit and warned about the rest." One statement over any ceiling and the whole transaction, everything it touched, including work that had nothing to do with the operation that tipped it over, is undone. That's why the discipline has to be upfront design, not after the fact defensive coding.

Budgeting the whole transaction, not just your code.

This is the idea the earlier sections have been building toward, and it's the one that separates competent Apex writers from people who genuinely understand the platform's constraint model: the budget belongs to the transaction, not to your method.

When a record saves on a busy object, the 100 query, 10,000 ms budget for that transaction is shared by every single thing that fires as a consequence of that save, not just the Apex trigger you wrote. If the object has three other triggers from other features, two record triggered Flows doing their own lookups and updates, a roll up summary field recalculating, and sharing rules re evaluating because a field that affects visibility changed, all of that draws from the exact same pool your trigger draws from. You can write your own handler in flawless bulkified style, consuming exactly one query and one DML statement no matter the batch size, and still watch the transaction blow through its SOQL ceiling, because the other five things firing on that same save weren't as careful, and there's no per feature allowance to protect you from someone else's mistake.

This is why rung 3's framing matters here too: Flow and Apex genuinely share one governor budget. A "we moved it to Flow so it wouldn't count against the Apex limits" plan is based on a misunderstanding, ten record triggered Flows plus a trigger plus roll up recalculation on one object all draw on the same fixed pool regardless of which layer wrote each piece.

The practical discipline this produces: before you add a new trigger, a new Flow, or a new automation to an object, go find out what already fires on that object and add up what it already consumes. If the existing automation on Account already uses 60 of the 100 available synchronous queries during a typical save, your new feature doesn't get a fresh 100 to work with, it gets whatever's left, and it inherits the responsibility of not being the automation that finally tips the whole save over the edge.

The workflow (copy this).

Follow this sequence whenever you're about to add automation, Apex or otherwise, to an object, or whenever you're diagnosing a LimitException.

Step 1: Identify the transaction boundary. What single user action, API call, batch chunk, or scheduled job starts this transaction? Everything that fires as a downstream consequence of that one starting event shares one budget, draw the boundary before you count anything.

Step 2: Enumerate everything that fires inside that boundary. On the object in question, list every trigger, every record triggered Flow, every roll up summary recalculation, every sharing rule re evaluation that the save could trigger. Don't just list your own code, list all of it.

Step 3: For each item, estimate its SOQL query count and DML statement count per invocation. If you don't know, go read the code or the Flow's elements. A rough estimate beats no estimate.

Step 4: Sum the totals and compare against the ceiling for the execution context. Synchronous (100 SOQL / 150 DML) unless you've deliberately moved into an async context, and remember Scheduled Apex still uses the synchronous numbers.

Step 5: If your addition would push the total over any ceiling, choose a mitigation before writing code. Options, roughly in order of preference: tighten your own bulkification further, consolidate duplicate queries across existing automations if you have the access to do so, or move your work to an async context that gets a fresh budget (using the flowchart above to pick which one).

Step 6: Write the automation using the mechanical bulkification pattern. Query once into a map, loop in memory, accumulate, one DML statement (or a small fixed number) at the end, regardless of whether the transaction ends up needing an async boundary or not.

Step 7: Test at the batch ceiling, not at one record. Your unit tests should insert or update 200 records (the trigger batch maximum) and assert the transaction stays under the relevant limits, not just that it produces the correct result. A test with one record proves nothing about survivability.

Produce the artifact.

The concrete deliverable for this lesson: a transaction budget worksheet for one busy object in a real (or realistic) org. Copy and fill in.

Pitfalls.

Pitfall 1: Writing against a five record sandbox test and assuming it proves scale

The tell: a trigger passes all its unit tests, ships, and then a data load or an integration hits it with 150 records at once, and it throws.

Fix: write and run tests against 200 records, the actual trigger batch maximum, before shipping, every time. If the test suite doesn't include at least one bulk test at that size for every trigger, the coverage percentage is measuring the wrong thing.

Pitfall 2: Treating "we're under the limit today" as permanent

The tell: a trigger that queries once and updates once per save looks perfectly bulkified in isolation, but six months later three more Flows and two more triggers were added to the same object by other teams, and the combined transaction now regularly fails.

Fix: governor limit budgeting isn't a one time check at ship time, it's a property of the object that degrades as automation accumulates. Revisit the transaction budget worksheet whenever new automation is added to a busy object, not just when writing new automation yourself.

Pitfall 3: Assuming Scheduled Apex gets the async limits because it "runs in the background"

The tell: a nightly scheduled job that processes a modest batch of records mysteriously throws a CPU time limit exception, even though the same logic comfortably fits inside 60,000 ms when tested as a Queueable.

Fix: remember that Scheduled Apex is governed under synchronous limits (10,000 ms CPU, 100 SOQL) despite running asynchronously in every other sense. If a scheduled job needs the larger budget, have it enqueue a Queueable (or kick off a Batch job) rather than doing the heavy work directly inside the scheduled execute method.

Pitfall 4: Querying or writing inside a loop "just this once, it's a small list"

The tell: code that does, reasoned as safe because someList is usually small in testing.

Fix: there's no such thing as a safe SOQL in a loop, because you don't control what triggers your code with how many records. Query once outside the loop using an IN clause or a relationship subquery, build a map, and read from the map inside the loop, every time, regardless of how small the list looks today.

Pitfall 5: Chaining Queueable jobs without noticing the async context enqueue drop

The tell: code that calls System.enqueueJob from inside a Queueable's execute method, intending to process the next chunk of work, throws a limit exception on the second chain attempt.

Fix: remember the enqueue ceiling collapses from 50 (synchronous context) to exactly 1 (already inside an async context). A Queueable can chain to exactly one more Queueable per execution, design the chaining logic around that single hop constraint rather than assuming the generous synchronous number still applies.

Pitfall 6: Forgetting that other automation on the same object shares your budget

The tell: a well bulkified trigger, tested in isolation and passing every test, throws a limit exception in production, but the stack trace shows the exception was thrown inside a different team's Flow, not your code.

Fix: before shipping new automation to a busy object, enumerate everything else that already fires on it (Step 2 of the workflow above) and account for its consumption, not just your own. The transaction budget is shared property, and the last automation to run before the ceiling is crossed isn't necessarily the one that used the most resources.

Terms used.
Governor limit, a fixed, non adjustable per transaction ceiling on a specific resource (query count, DML count, CPU time, heap, etc.), enforced by the shared multi tenant runtime; exceeding any one throws an unrecoverable exception and rolls back the whole transaction.
Transaction, the full unit of work triggered by one starting event (a save, an API call, a batch chunk, a scheduled job firing) plus everything that fires as a consequence of it; governor limits apply to the transaction as a whole, not to any one piece of code inside it.
Bulkification, the coding discipline of never issuing SOQL or DML inside a loop: query once into a map, operate in memory, and issue DML once (or a small fixed number of times) at the end, so resource consumption doesn't scale with record count.
Synchronous limits, the tighter governor ceilings (100 SOQL, 10,000 ms CPU, 6 MB heap) applied to transactions running inline with the triggering event, including, notably, Scheduled Apex despite it running on a cron.
Asynchronous limits, the looser governor ceilings (200 SOQL, 60,000 ms CPU, 12 MB heap) applied to transactions running in a genuinely deferred execution context, Queueable, and Batch Apex.
method, a simple fire and forget async execution context taking only primitive typed parameters, capped at 50 invocations per transaction, with no chaining and no monitoring once fired.
Queueable Apex, an async execution context that accepts real object state and can chain to one additional Queueable job from within an already async context (versus 50 from a synchronous context), used for general purpose deferred work.
Batch Apex, an async execution context (start/execute/finish) built for processing record sets too large for a single transaction; the platform automatically splits the set into chunks, each governed as its own transaction.
Scheduled Apex, Apex run on a cron like schedule via the Schedulable interface; despite running asynchronously in every practical sense, it is governed under synchronous limits, not the looser async ceilings.
LimitException, the exception thrown when a transaction crosses any single governor ceiling; in practice not recoverable, and it rolls back everything the transaction had done up to that point.

Going deeper.

Read:
The Apex Developer Guide's governor limits reference page is the canonical, versioned source for the exact numbers in this lesson, bookmark it and re check it against whatever API version you're actually building on, since limits have occasionally shifted between releases.
Read the Apex Developer Guide's sections on Batch Apex and Queueable Apex directly before designing anything against specific scope size or chain depth numbers; this lesson deliberately did not assert figures for default/max batch scope size, Database.Stateful semantics, or maximum concurrently active batch jobs, because they weren't verified in this pass.

Practice:
Take one object in an org you have access to (or a plausible hypothetical one) and do the full transaction budget worksheet from the "Produce the artifact" section: enumerate every trigger, Flow, and platform managed automation firing on a save, estimate its SOQL and DML, and sum against the ceiling. If you can't get real numbers, estimate, the exercise is the discipline of accounting for automation you didn't write, not precision.
Take a piece of unbulkified code (write one deliberately, or find one in a codebase) that queries or writes inside a loop. Rewrite it using the query once map, loop in memory, one DML at end pattern, and confirm in a test with 200 records that the query and DML counts stay flat regardless of batch size.

Bridge to rung 6, SOQL, SOSL, and Selectivity at Volume:

This lesson kept you under the query count ceiling, 100 or 200 queries per transaction, full stop. It says nothing about whether any individual one of those queries actually runs fast. A trigger can be flawlessly bulkified, issuing exactly one SOQL query no matter the batch size, and still time out in production on a busy object with millions of rows if that one query can't use an index. Rung 6 picks up exactly where this one stops: what makes a query selective enough for Salesforce's optimizer to use an index instead of falling back to a full table scan, and how to find out, before an incident, not during one, whether your worst queries are about to become the next problem this lesson didn't cover.


Part 10. Soql Sosl And Selectivity.

SOQL, SOSL, and Query Selectivity at Volume.
Relationship queries, index selectivity thresholds, and why a sandbox fast query times out in production.

Tier: Intermediate Lesson handle: SOQL as a relationship aware query language against a shared, indexed, multi tenant store, and selectivity as the number that decides whether your query is fast at 500 rows and dead at 5 million.

Intuition.

Picture a library that isn't organized by a single card catalog but by dozens of separate index cards, one stack per attribute, a stack sorted by author, a stack sorted by publication year, a stack sorted by ISBN. If you ask the librarian for "the book by this exact author," she pulls the author stack, flips to the right card, and hands you the book in seconds, she never touches the shelves. If you ask for "every book that does not have a blue cover," there is no stack for that. She has no choice but to walk every shelf in the building, checking each book by hand.

That's the entire selectivity story in one scene. An index card stack is fast because it narrows the search before any shelf is touched. A request that can't be satisfied by flipping to a card forces a walk of every shelf, a full table scan. The librarian will still get you an answer. She just won't get it to you quickly, and the bigger the library gets, the worse "not quickly" becomes.

Salesforce's underlying database is a single, gigantic, shared table holding every customer's data for every object of a given type, distinguished only by an organization ID column. Your production org's 4 million Account rows live in the same physical table as thousands of other orgs' Account rows. An index that works for you is doing real, measurable work to find your organization's slice of a much larger table. A query written and tested against your 200 row sandbox has no way to reveal whether it's using an index card or forcing a shelf walk, 200 rows fly by either way. Volume is the only thing that makes selectivity visible, and by the time you have volume, you're usually in production.

SOQL and SOSL are the two languages you use to ask this library for things. SOQL is precise, you name the object, the fields, and the filter, and it can walk relationships up to parent records and down into child records in the same query. SOSL is the librarian's front desk, you hand over a search term and it checks every stack across multiple objects at once, the way a full text search engine would. Understanding both, and understanding exactly when the library reaches for an index card versus when it starts walking shelves, is the difference between a query that scales and one that quietly becomes the reason a batch job times out six months after launch.

What's actually happening.

SOQL is relationship aware by design.

SOQL (Salesforce Object Query Language) looks like a restricted dialect of SQL, but its defining feature is that relationships between objects are first class syntax, not something you bolt on with a JOIN clause.

Child to parent traversal walks up a lookup or master detail relationship using dot notation through the relationship name, suffixed with r for custom relationships (standard relationships use their own predefined relationship name, like Account from Contact). If a Contact has a lookup to Account, you can pull fields off the parent Account directly in a query against Contact:

No join keyword, no join condition to write, the relationship is baked into the schema (see L02), so the query language just walks it. This works up to a limited number of relationship levels from the query's root object; deeply nested parent chains (grandparent, great grandparent) are possible but the traversal depth is bounded.

Parent to child traversal goes the other direction using a subquery, a nested SELECT inside the parent object's query, referencing the child relationship name (typically the plural form for custom objects, suffixed r):

This returns each matching Account with its related Cases nested underneath, in one round trip. Without this, you'd query Accounts, then loop over the results issuing one Case query per Account, which is exactly the pattern that burns through the governor limit on synchronous SOQL queries per transaction (covered in L05). Parent to child subqueries exist specifically so you don't write that loop.

Aggregate functions, COUNT, SUM, AVG, MAX, MIN, paired with let you summarize without pulling every row into memory:

This returns one row per Account with an open case count above five, not five thousand Case rows for your code to count in Apex. Aggregate queries push the counting work into the database layer, which is both faster and lighter on heap.

The unifying theme: SOQL wants you to describe the shape of the data you need in one declarative statement, and let the query engine figure out how to assemble it, rather than you assembling it procedurally in Apex with multiple round trips.

SOSL is the multi object full text cousin.

SOSL (Salesforce Object Search Language) answers a different question: "where does this search term appear, across however many objects I care about?" Rather than filtering rows of one object by field equality, SOSL performs full text search against indexed text fields and can return results from several object types in a single call.

This looks for "Acme" across Accounts, Contacts, and Leads simultaneously and returns typed result lists for each. This is the shape of a global search box, the user doesn't know or care which object holds the match; they just want anything relevant.

SOSL is capped at 20 search queries per transaction, tighter than SOQL's synchronous cap of 100. It also behaves differently under the hood: SOSL always searches the search index (a separately maintained full text index Salesforce builds behind the scenes), which is why it can search across objects and free text fields efficiently, but also why it doesn't support the same precise relational filtering SOQL does. SOSL answers "does this term appear anywhere relevant," not "give me exactly these rows meeting this exact condition." When you know the object and the exact field condition, reach for SOQL. When you're building a cross object search experience, reach for SOSL, and budget your 20 calls per transaction carefully if the surrounding code also does other things.

Selectivity: the number that decides everything.

Here is the fact that governs every performance conversation on this platform: an index is only used if the filtered result set is small enough, relative to the total row count, to be worth using.

This sounds backwards the first time you hear it, shouldn't an index always help? But think back to the library. If you ask for "every book except the ones with blue covers," and 95% of the books in the library don't have blue covers, checking an index card for "not blue" doesn't save the librarian anything, she still has to visit nearly every shelf. Below some threshold of how much of the collection you're excluding, walking every shelf directly is actually just as fast, or the query optimizer judges it not worth the overhead of consulting the index at all.

Salesforce publishes concrete numbers for this threshold:
Standard indexes (the ones Salesforce automatically maintains on certain fields, Id, Name, OwnerId, CreatedDate, and fields marked Unique or External ID) are used when the filter targets fewer than roughly 30% of the first million records, and fewer than roughly 15% of records beyond the first million, with a hard cap of 1,000,000 targeted records regardless of percentage.
Custom indexes (ones your admin has Salesforce Support add to a specific field) are used when the filter targets fewer than roughly 10% of the first million records, and fewer than roughly 5% beyond the first million, capped at 333,333 targeted records.

The custom index thresholds are tighter than the standard index thresholds. A custom index is a heavier structure to maintain against write heavy tables, so the query optimizer sets a stricter bar before it decides consulting it is worth the cost.

Notice what this actually means in practice: at 2 million rows, a filter that would return 400,000 rows (20% of the total) will not use even a standard index, because 20% exceeds the 15% threshold for records beyond the first million. The query falls back to scanning the whole table. At 500,000 rows, that same 20% filter (100,000 rows) would use a standard index, because 20% is under the 30% threshold for the first million. Same filter logic, same field, different outcome, purely because of table size. This is exactly why a query that flies in a sandbox with a few hundred records tells you nothing about whether it will use an index in a production org with millions.

Fields marked Unique or External ID are automatically indexed by the platform, on top of the standard indexes Salesforce maintains by default (Id, Name type fields, OwnerId, CreatedDate, system audit fields, master detail/lookup foreign keys, and a few others depending on object).

What defeats an index even when one exists.

Having an eligible index on a field doesn't guarantee your specific query uses it. Certain filter shapes make an index unusable no matter how selective the underlying data is:
Leading wildcards. cannot use an index, because an index is sorted, and a sorted structure can only be searched efficiently from a known starting point. (trailing wildcard) can use an index, because the engine can jump straight to entries starting with "acme." (leading wildcard) can match "Pinnacme" or anything containing the substring anywhere, so there's no starting point to jump to, every row has to be inspected.
Negative operators., these describe everything except some set, which is usually most of the table. An index card stack tells you where the matches are; it's not built to efficiently enumerate everything that isn't a match.
Null checks. or typically cannot use a standard index the way an equality filter on a real value can, because null handling in indexes is a special case, not a normal indexed value.
Non deterministic formula fields. A formula field that references data outside the record itself, related object fields, certain system context, can't be pre computed and stored the way a deterministic formula can, so it can't be indexed the way a stored value can.

The pattern across all four: an index is a precomputed shortcut to specific values. Anything that asks "give me everything that ISN'T like this" or "give me anything that could match this pattern anywhere" defeats the whole premise of a shortcut, because the shortcut can't be built for a negative or an open ended condition. The safe rewrite in each case is usually the same move: restate the filter as a positive, bounded condition. Replace a leading wildcard search with a trailing wildcard search where the requirement allows it. Replace with an explicit. Replace a null check with a real sentinel value if the schema allows it. None of these rewrites are free, they may change what the query actually expresses, but they're the lever available when a filter shape is the thing defeating the index, not the data itself.

The uncomfortable truth about full table scans.

When no index applies, the query falls back to a full table scan: Salesforce reads every row in the underlying table (filtered to your organization first, since the table is shared across tenants) and evaluates your WHERE clause against each one in turn. This isn't a crash or an error, it's a valid, correct way to execute a query, and Salesforce will happily run it. It's just slow, and it gets slower in direct proportion to how many rows exist across the whole org.

The trap is that a full table scan against a sandbox with 300 test records is indistinguishable, from the developer's chair, from an indexed query. Both come back in under a second. The query passed code review. The query passed every test. The query shipped. Then the org accumulates two years of real data, someone runs a nightly batch job against that same query, and it times out or blows through CPU limits, not because anything in the code changed, but because the row count crossed the threshold where "fast enough that nobody noticed" became "a full scan of four million rows." This is the single most common way governor limit and performance incidents show up in production Salesforce orgs: not a bug introduced today, but a query written months ago that was always doing a full scan and was always going to fail once the data caught up to it.

Reading a relationship query's shape.

Not every part of a relationship query costs the same. Child to parent traversal through r (or a standard relationship name) is filtering on fields you can index directly, it's a lookup on a known key, cheap in the same way a direct field filter is cheap. A parent to child subquery is a separate query the engine runs per parent row in the result set; if the outer query is itself unselective (returning a huge slice of the parent object), the subquery cost multiplies across every one of those rows. The expensive spot is almost never the relationship traversal itself, it's an unselective filter on either side of the relationship that forces a scan, and the relationship traversal just means that scan now happens once per parent, not once total.

The takeaway from that diagram: the foreign key columns that implement lookups and master detail (AccountId on Contact, AccountId on Case) are indexed by the platform because they're the mechanism relationships are built on, traversing them is cheap. What's not automatically cheap is filtering on a non indexed field like Industry or Status, and it doesn't matter whether that filter sits on the parent query or inside a child subquery, the selectivity math applies the same way in both places.

Stop guessing: the Query Plan tool.

You do not have to reason about all of this from first principles every time. The Developer Console includes a Query Plan tool that takes your actual SOQL and tells you what the query optimizer intends to do with it, which index (if any) it plans to use, and a relative cost estimate for the plan. This turns "I think this should be selective enough" into "I confirmed this uses the index I expected."

The habit worth building: any time you write a SOQL query that will run against an object you expect to hold real production volume, not a lookup table with fifty rows, but Accounts, Contacts, Cases, custom transactional objects, run it through Query Plan before you consider the work done. It costs a minute and it replaces a guess with a fact.

The workflow (copy this).
Write the query for the shape of data you actually need, using child to parent dot notation or parent to child subqueries so you get everything in one round trip instead of looping. Reach for SOSL only when the requirement is genuinely "search across multiple objects for a term," not as a substitute for a precise SOQL filter.
Identify every field in your WHERE clause and ask, for each one: is this field indexed (standard, custom, Unique, or External ID)? If you don't know, ask whoever administers the org, or check the field's setup page.
Check the filter shape for the four index defeating patterns: leading wildcard, negative operator, null check, non deterministic formula field. If you find one, decide whether it can be rewritten as a positive, bounded condition.
Estimate the targeted row count against total table size. If you can query or estimate the object's current row count, do the percentage math against the relevant threshold (30%/15% for standard, 10%/5% for custom) before you assume the filter is selective.
Open the Developer Console, paste the query into the Query Editor, and run Query Plan. Read which plan the optimizer chose and its relative cost.
If the plan shows a full table scan on an object with meaningful production volume, rewrite the filter, narrow it, remove the index defeating shape, or add a leading condition on an indexed field, and re run Query Plan until the plan shows index usage or you've confirmed a scan is genuinely unavoidable and acceptable for this use case.
Test against a volume that resembles production, not the sandbox default. A query that only gets exercised against a few hundred rows will never reveal a selectivity problem before it ships.

Produce the artifact.

Write a short document, plain text or markdown is fine, containing:
One SOQL query using child to parent traversal (dot notation through a relationship, e.g., pulling a parent field into a child object's query) and a one sentence note on what makes that traversal cheap.
One SOQL query using a parent to child subquery, and a one sentence note on what would make that subquery expensive (an unselective filter on the outer/parent query).
One SOSL statement searching a term across at least two objects, with a note on the 20 per transaction cap.
A worked selectivity calculation: pick a hypothetical object with a stated row count (e.g., "2.4 million Case rows"), a hypothetical filter that would return some number of rows, and show the percentage math against both the standard index and custom index thresholds, concluding whether an index would be used.
A screenshot or pasted output of the Developer Console Query Plan tool run against one of your queries, with a sentence stating whether it used an index and what the relative cost was.
One example of an index defeating filter shape (pick one of the four), rewritten into an index friendly equivalent, with a sentence on what changed in meaning, if anything, by rewriting it.

Pitfalls.

Pitfall 1: Trusting sandbox performance as a proxy for production performance
The tell: a query performs fine in every test and in the sandbox, then times out or exceeds CPU limits weeks after a production release, with no code change in between.
Fix: selectivity is a function of row count, and sandboxes rarely hold production scale data. Run Query Plan against production representative estimates, or request a full copy sandbox for genuinely volume sensitive testing, rather than trusting a developer sandbox's near empty tables.

Pitfall 2: Assuming an indexed field guarantees an indexed query
The tell: the field has a custom index, the developer knows it, and the query still runs slow.
Fix: an index existing on a field doesn't mean every filter shape against that field can use it. Check for leading wildcards, negative operators, and null checks, any of these can defeat an otherwise eligible index. Confirm with Query Plan rather than assuming.

Pitfall 3: Looping SOQL or SOSL inside for loops over another query's results
The tell: a batch job or trigger handler issues one query per record instead of one query for the whole set, and hits the synchronous SOQL queries per transaction limit on a moderately sized batch.
Fix: use parent to child subqueries, bulk filters, or Map collections built from a single upfront query, instead of querying inside a loop. This is the SOQL specific instance of the "bulkify everything" discipline covered in L04 and L05.

Pitfall 4: Reaching for SOSL to filter precisely
The tell: a developer uses and then filters or post processes the results in Apex to get an exact match on a specific field and value.
Fix: SOSL is for "does this term appear somewhere relevant across possibly several objects." If you know the object and the exact field condition, a SOQL WHERE clause is more precise, cheaper, and not subject to the tighter 20 per transaction SOSL cap.

Pitfall 5: Ignoring the relationship traversal depth limit
The tell: a deeply nested Grandparent r.Parent r.Field c traversal compiles fine in a small test but fails or behaves unexpectedly once the schema or query complexity grows, or simply becomes unreadable and fragile to maintain.
Fix: keep relationship chains short and legible. If you find yourself needing many hops of parent traversal routinely, that's often a sign the query, or the schema itself, deserves reconsideration, not a deeper dot notation chain.

Pitfall 6: Treating "it uses an index" as the end of the analysis
The tell: Query Plan confirms index usage, but the query is still slow in absolute terms because the index narrows the search to, say, 200,000 rows, and evaluating the remaining filter conditions against those rows is itself expensive.
Fix: index usage narrows the search, it doesn't guarantee the entire query is cheap. Look at the full relative cost Query Plan reports, not just whether an index name appears in the output.

Terms used.
SOQL (Salesforce Object Query Language): The primary query language for retrieving records from Salesforce objects, with first class syntax for traversing relationships and computing aggregates.
SOSL (Salesforce Object Search Language): A full text search language that searches indexed text fields across one or more objects at once and returns typed result lists per object, capped at 20 search queries per transaction.
Child to parent traversal: Following a lookup or master detail relationship "upward," from a child object to fields on its parent, using dot notation (e.g., Contact.Account.Name), with custom relationships referenced via a r suffix.
Parent to child subquery: A nested SELECT inside a parent object's query, referencing the child relationship name, that returns related child records embedded in each parent row of the result, avoiding a separate query per parent.
Aggregate function: A SOQL function (COUNT, SUM, AVG, MAX, MIN) that computes a summary value over a group of rows, typically paired with, executed by the database rather than in Apex.
Selectivity: The proportion of an object's total rows that a filter condition targets. A highly selective filter narrows to a small slice of the table; an unselective filter targets a large slice.
Standard index: An index Salesforce automatically maintains on certain fields (Id, Name type fields, OwnerId, CreatedDate, and fields marked Unique or External ID, among others), used when a filter targets under roughly 30% of the first million rows and under 15% beyond, capped at 1,000,000 targeted rows.
Custom index: An index added to a specific field at an admin's or developer's request (typically via Salesforce Support), used when a filter targets under roughly 10% of the first million rows and under 5% beyond, capped at 333,333 targeted rows.
Full table scan: The fallback execution path when no eligible index applies to a query's filter, every row in the underlying table (scoped to the organization) is read and evaluated against the WHERE clause. Correct but slow, and its cost scales with total row count.
Leading wildcard: A LIKE pattern with a wildcard at the start of the search string (e.g., ), which cannot use a sorted index because there is no fixed starting point to search from.
Negative operator: A filter operator (, ) that describes exclusion rather than inclusion. Typically cannot use an index efficiently, since indexes are built to locate specific matching values, not to enumerate everything that doesn't match.
Non deterministic formula field: A formula field whose computed value depends on data outside the record itself (related object fields or certain system context), and therefore cannot be pre computed and indexed the way a deterministic, self contained formula can.
Query Plan tool: A Developer Console feature that analyzes a SOQL query and reports the execution plan the query optimizer would use, including whether an index is used and a relative cost estimate, used to confirm selectivity assumptions instead of guessing.
Large data volume (LDV): Shorthand for the class of design and performance considerations, indexing, archiving, skinny tables, sharing recalculation, that become necessary once an object's row count grows large enough that naive queries and defaults stop performing acceptably.
Skinny table: A narrower, Salesforce maintained copy of a table containing only a frequently queried subset of fields, used to speed up common read patterns on very large objects without the full row width.
Sharing recalculation: The process by which Salesforce re evaluates and rebuilds sharing/visibility rules after data changes. On very large data loads, this recalculation can be a significant cost, and deferring it during bulk loads is a common large data volume technique.

Going deeper.

This lesson focused on the mechanics of writing relationship aware queries and reading the selectivity math that decides whether they scale. The larger conversation, once you're operating on an object with genuinely large data volume, millions of rows, sustained growth, moves from "is this one query selective" to "how do we design and operate this object so that queries stay selective as it grows."

That conversation includes a handful of levers worth knowing exist, even without full technical depth on each: requesting a custom index through Support when a business critical filter pattern isn't naturally indexed; using skinny tables to speed up reads that only need a narrow slice of a very wide object; archiving old records out of the primary table (to Big Objects, an external system, or cold storage) so the "live" table your everyday queries run against stays smaller than the object's full history; and deferring sharing recalculation during large data loads so that a bulk insert of hundreds of thousands of records doesn't also trigger hundreds of thousands of sharing rule recalculations inline.

The unifying idea across all of them is the one this lesson has been building toward: data volume is not an operational surprise to react to, it's a schema time design input. An object that will hold a few thousand rows for the life of the org can be designed casually. An object on a trajectory toward millions of rows needs its indexing strategy, its archiving strategy, and its query patterns considered before the volume arrives, because by the time a selectivity problem shows up in production, the fix is a migration, not a one line change.

For where relationship and query design meets the rest of the platform, L07 picks up the security dimension of every query you've just learned to write, the v67 user mode default that now filters SOQL results through the running user's actual field level and object permissions, which changes what "correct" query results even means. See L05 for the governor limit numbers this lesson's bulkification pitfalls assume, and L07 for how those same queries behave once user mode enforcement is in play.


Part 11. Security Model And User Mode.

The Security Model and the v67 User Mode Shift.
Object/field permissions, record access, and the API 67.0 change that made Apex enforce them by default.

Tier: Advanced Lesson handle: Trace a query through object access, field level security, and record access checks, then explain what changes about that trace when the executing Apex class is compiled at API 67.0 versus an earlier version.

Intuition.

Picture a large corporate archive with two independent security systems layered on top of each other, run by two different departments that don't talk to each other.

The first system is at the door of each room. Every room in the archive is labeled, "Contracts," "Payroll," "Customer Complaints", and before you can even turn the handle, a badge reader checks whether your badge is provisioned for that room at all, and if it is, whether it's provisioned to read the payroll room's employee ID cabinet specifically, or only the vacation request cabinet. This is a yes/no gate per room and per cabinet. It doesn't care which specific folder you want, it cares whether your badge type is allowed anywhere in that room, touching that cabinet.

The second system is inside the room, and it's about the individual folders once you're standing there with a legitimately opened cabinet drawer. Some folders are marked "restricted to the Northeast team." Some are marked "your manager can see this even though you can't." Some are shared one off, with a sticky note: "Dana, you personally may read this one." The badge reader has nothing to do with this, you already passed it. This is entirely about which rows in the cabinet you're allowed to pull, not whether the cabinet exists for you.

Salesforce's security model is built exactly this way, as two genuinely independent axes:
Can you see the object/field at all, the badge reader question. Answered by profiles, permission sets, permission set groups, and field level security.
Can you see this particular row, the folder question. Answered by organization wide defaults, role hierarchy, sharing rules, manual sharing, Apex managed sharing, and teams.

A user can pass axis 1 completely, full read/write on the Contact object, every field visible, and still see zero rows, because axis 2 locked every record away from them. Conversely a generous org wide default can expose every row in the org, but a user with no field level security on the SSN field will never see that column's contents no matter how open the sharing model is. The two systems never override each other. They both have to say yes.

For a long time there was a third, separate question layered underneath both of those: when your Apex code runs, does it even check either of these systems, or does it quietly run as an all powerful admin regardless of who clicked the button? That third question is what changed, sharply, in API version 67.0, and it's the headline of this lesson.

What's actually happening.

Axis 1: object and field access, the badge reader.

Profiles are the original, mandatory access control container. Every user has exactly one profile. A profile bundles object permissions (Create/Read/Edit/Delete/View All/Modify All, per object), field level security (FLS, per field: visible or not, editable or not), Apex class and Visualforce page access, tab visibility, login hour and IP restrictions, and a handful of user level toggles like "API Enabled." Nothing about a profile deals with individual records, a profile answers "can this user, in principle, touch this object/field at all."

Permission sets grant additional object permissions, FLS, and app/tab access on top of a profile, they only add, they never take away what the profile grants (a bare permission set can't revoke something the profile already opened up). This is why the platform recommended pattern is a minimal, mostly empty base profile plus a stack of granular permission sets assigned per role or responsibility, it's additive and composable in a way a single monolithic profile isn't.

Permission set groups bundle multiple permission sets into one assignable unit, so an admin assigns one group instead of five individual permission sets to a new hire. The one wrinkle worth knowing: permission set groups support muting permission sets, a component permission set inside the group that would normally grant something, but the group definition explicitly suppresses ("mutes") that specific grant for members of this group. It's the one place in the whole additive model where something behaves like a subtraction, useful when you want 90% of a bundle's grants but need to hold back one sensitive piece for this particular group.

Field level security (FLS) is its own independent layer within axis 1, not a sub feature of object permissions. A user can have full Edit access on the Account object and still be blind to the "Annual Revenue" field specifically, because FLS on that field says "not visible" for their profile/permission sets. FLS is enforced by the Lightning UI and by Lightning Data Service automatically. Historically it was not automatically enforced by Apex SOQL/DML unless the developer explicitly checked for it, which is the seam that the v67 change closes for database operations (more below).

Axis 2: record access, the folder system.

Record level access is a genuinely separate stack, and it's built to be restrictive by default and then deliberately widened:

Organization wide defaults (OWD) are the floor. Set per object, OWD says what the baseline visibility is for a record the user doesn't own and has no other grant to: Private, Public Read Only, Public Read/Write, or (for some objects) Controlled by Parent. OWD is deliberately the most restrictive layer, everything else in axis 2 exists to widen access above the OWD floor, never below it. If OWD is Private, nobody sees anyone else's records except through an explicit grant.

Role hierarchy opens access upward. If OWD is Private, a user's manager (and their manager, up the chain) automatically gets access to records the subordinate owns, visibility flows up the org chart, not sideways or down. This mirrors how a real management structure works: your manager can see your work; you don't automatically see theirs.

Sharing rules widen access based on criteria or ownership, declaratively, "all Accounts owned by the East Region queue are visible to the West Region role," for example. These are configured in Setup, evaluated automatically, and don't require code.

Manual sharing is a one off, user initiated grant, the "share this specific record with this specific person" button on a record's sharing detail page. It's the sticky note on one folder.

Apex managed sharing is programmatic, code inserts rows into an object's Share table to grant access based on logic too complex for declarative sharing rules (e.g., "share this Case with everyone who has ever been assigned to any Case for this Account"). It survives even without a running user context, and it's the escape hatch when the criteria based sharing rule UI can't express the condition you need.

Teams (Account Teams, Opportunity Teams, Case Teams) are a structured, purpose built form of sharing where specific users get specific access roles (Read Only, Read/Write) on a record, surfaced through a dedicated related list rather than a generic sharing grant.

None of axis 2 has any opinion about whether the user can see the Account object at all, or whether they can see the "Annual Revenue" field. That's still fully governed by axis 1. Both axes have to open the gate.

The correction: profiles were not retired.

For years, the platform's stated direction, announced around January 2023, targeted for the Spring '26 release, was that permissions would be removed from profiles entirely, forcing every org onto a pure permission set led model where profiles handled only login/session settings and record types, and all object/field/Apex/tab access moved to permission sets and permission set groups.

That retirement was cancelled on June 6, 2026. Salesforce cited customer feedback and feature gaps and officially walked it back. Profiles continue to carry permissions with no announced end of life. Salesforce still recommends migrating toward a permission set led model, it's better practice, more composable, easier to audit, but it is no longer a deadline. A guide, a migration plan, or an architectural writeup that asserts "profiles are being retired, permissions are moving exclusively to permission sets by such and such date" is stating something that used to be true and no longer is. If you inherit an org that already did a full profile to permission set migration in anticipation of the retirement, that work wasn't wasted, it's still the recommended pattern. But nobody is forced onto it, and profiles with permissions is not legacy debt to be apologized for.

The headline: API 67.0 makes Apex enforce both axes by default.

Everything above, object permissions, FLS, sharing, has always existed and always applied to the user interface. Standard Lightning pages, Lightning Data Service, and declarative tools like Flow have always respected them. Apex was the exception. Historically, Apex database operations ran in system mode: SOQL, SOSL, and DML executed with full object/field/record access regardless of the running user's actual permissions, unless the developer went out of their way to check otherwise (an explicit clause, manual checks, or the keyword for record level enforcement). A junior developer writing a plain inside an Apex class, with no special keywords, would get every row and every field back, even for a running user whose profile hid the SSN field and whose sharing model excluded most of those Contacts entirely.

From API version 67.0, that default flips. A class compiled at 67.0 runs its SOQL, SOSL, DML, and Database methods in user mode by default: object permissions, field level security, and sharing rules are enforced against the actual running user, automatically, with no extra syntax required. The same query that used to silently return every field and every row for every user now returns only what that specific user is actually allowed to see.

This cascades into a few concrete, specific changes:
The default flips too. A class compiled at 67.0 that declares no sharing keyword at all now defaults to (record level enforcement on), where previously an undeclared class behaved, in most entry point situations, effectively like.
no longer compiles at 67.0 and above. It's not deprecated but working, it is a compile error. The replacement is the / clause pair, which is also a meaningfully better tool than what it replaces: it correctly handles polymorphic fields (which SECURITY ENFORCED handled poorly), it checks fields referenced in the WHERE clause and not just the SELECT list, and it reports every field level security violation on a query rather than throwing on just the first one it finds.
Triggers are the standing exception, and this doesn't change with version. Apex triggers always execute in system mode. A trigger has no sharing keyword to declare and no access mode clause to set, it cannot be made to run in user mode by bumping its API version, because triggers don't participate in this mechanism at all. If a class you call from a trigger is itself compiled at 67.0, that class enforces user mode as normal; the trigger body itself does not.

The practical, non obvious consequence writers and reviewers need to internalize: bumping an existing class's API version to 67.0 is not a no op. It's tempting to treat an API version bump as housekeeping, "just picking up new language features", but for a class with SELECT/DML statements and no override, the bump is a security behavior change. The exact same code, unmodified, can start silently returning fewer rows (because sharing now filters them), silently returning fewer fields (because FLS now strips them), or throwing a new exception on a DML statement that used to succeed (because the running user lacks Create/Edit on that object). A regression that shows up after nothing but a version number edit in the class header is the signature of this change, and it is worth testing explicitly, as a restricted, non admin user, whenever a class crosses into 67.0.

What is not confirmed, and should not be asserted: whether this same user mode default applies to Flow's Apex invoking actions, to Apex invoked indirectly through process style automation, or to anonymous Apex execution. The confirmed scope is classes compiled at API 67.0+ (with the trigger exception above), extending the claim further than that is speculation this guide won't make.

The workflow (copy this).

Use this checklist any time you're evaluating why a user can or can't see something, or auditing a class before/after an API version bump.
Ask the object/field question first, in isolation. Does this user's profile plus permission sets plus permission set groups (minus any muted grants) give Read/Edit on the object? Does FLS on the specific field say visible/editable? Answer this without thinking about which record, it's a yes/no per object and per field, not per row.
Ask the record question second, independently. Start from OWD as the floor. Does role hierarchy open it (is the requester above the owner)? Does a sharing rule apply? Is there manual sharing on this specific record? Does Apex managed sharing grant it? Is the user on a team for this record? Any one "yes" among these widens access above the OWD floor; none of them override axis 1.
Both axes must say yes. A "no" on either one is a "no" overall. If a user reports "I can't see the Annual Revenue field" but they clearly own the Account record, the bug is almost certainly axis 1 (FLS), not axis 2 (sharing), don't go debugging sharing rules for a field visibility complaint.
When the question involves Apex, add a third check: what mode is this code running in, and by version. Find the class's declared API version in its metadata. If it's below 67.0, check for an explicit / declaration and any or manual FLS checks, absence of those means the query is running with elevated, unchecked access. If it's 67.0+, the query enforces user mode by default unless it explicitly opts into.
If the code path runs through a trigger body directly, remember system mode is unconditional there regardless of version, don't expect a version bump to change trigger behavior, only the behavior of classes the trigger calls into.
Before bumping any existing class's API version to 67.0 or higher, test as a representative restricted user, not as a system administrator. Confirm row counts and field values you expect are still returned. Treat any diff as either an intentional security fix (the class was over permissive before) or a bug to fix by adding an appropriate clause where deliberately elevated access is actually required (e.g., a trusted integration class that legitimately needs to bypass the running user's restrictions).

Produce the artifact.

Write down, for one Apex class you maintain (or a representative example), a short security mode statement, the kind of thing that belongs in a code comment or a migration review note:

This is the artifact this lesson is training you to produce: not a diagram, but a written, reviewable statement of which mode this code intends to run in, and why, made explicit rather than left as an accident of whatever version the class happened to be created at.

Pitfalls.

Treating "the user can't see the record" and "the user can't see the field" as the same bug. They have completely disjoint fix paths, one is a sharing/OWD/role hierarchy problem, the other is a profile/permission set FLS problem. Debugging the wrong axis wastes time and can lead to dangerous overcorrection (e.g., loosening OWD org wide to fix what was actually a field visibility complaint for one user).

Assuming a permission set can revoke something. Permission sets are additive on top of the profile; they cannot take away an object permission or field access the profile already grants. If a user has more access than they should, the fix is on the profile (or a muting permission set inside a permission set group), not "just add a restrictive permission set", that won't do anything.

Believing profiles are being deprecated and building a migration plan around a deadline that no longer exists. The permissions on profiles retirement was cancelled June 6, 2026. Migrating to a permission set led model is still good practice and still recommended, but it is not urgent compliance work with an expiration date. Don't scope a project around a retirement date that was walked back.

Assuming a version bump to API 67.0 is purely cosmetic. This is the single most consequential pitfall in this lesson. Nothing about bumping apiVersion in a class's metadata looks like a security change, there's no diff in the Apex body itself. But for any class doing SOQL/SOSL/DML without an explicit, the bump silently switches from system mode to user mode. Treat every 67.0+ version bump on a class touching the database as a change that needs a restricted user regression pass, not a no op metadata edit.

Writing or porting into new code targeting 67.0+. It doesn't compile there. If you're referencing older code samples, blog posts, or your own muscle memory, swap in (or where elevated access is deliberate).

Assuming triggers inherit the user mode default because "the class they're attached to is on 67.0." Triggers don't have a version driven mode switch at all, they are unconditionally system mode, full stop. If a trigger body itself does DML without delegating to a version aware handler class, that DML runs with elevated access no matter what API version anything nearby is set to.

Extending the user mode default to Flow, process invoked Apex, or anonymous Apex without verification. Only classes (with the trigger exception) are confirmed to have this default flip behavior tied to API version. Don't assume anonymous Apex windows in the developer console, or Apex actions invoked from Flow, behave identically, that hasn't been confirmed here, and asserting it without checking current documentation risks shipping wrong guidance.

Terms used.
Object permission, Per object Create/Read/Edit/Delete/View All/Modify All grants, set on a profile or permission set. Axis 1.
Field level security (FLS), Per field visible/editable grants, independent of object level CRUD. Axis 1.
Profile, The single mandatory permission container every user has exactly one of; historically the sole home for object/field/Apex/tab access plus login and session settings.
Permission set, An additive grant of object permissions, FLS, and app/tab access layered on top of a profile; cannot revoke what the profile grants.
Permission set group, A bundle of permission sets assigned as one unit, supporting muting, explicitly suppressing a specific grant a member permission set would otherwise provide.
Organization wide default (OWD), The restrictive record visibility floor per object (Private / Public Read Only / Public Read/Write / Controlled by Parent), which every other record access mechanism widens above.
Role hierarchy, Automatic upward record visibility grant from a record's owner to that owner's manager and above.
Sharing rule, A declarative, criteria or ownership based rule widening record access above OWD.
Manual sharing, A one off, user initiated share of a single record with a specific user or group.
Apex managed sharing, Programmatic sharing grants inserted into an object's Share table by code, for logic too complex for declarative sharing rules.
Teams (Account/Opportunity/Case Team), A structured sharing mechanism assigning specific users a specific access role on a record via a dedicated related list.
System mode, Apex database execution that ignores the running user's object permissions, FLS, and sharing, full access regardless of who triggered the code.
User mode, Apex database execution that enforces the running user's actual object permissions, FLS, and sharing, the API 67.0+ default for classes.
/, Inline SOQL clauses explicitly forcing a query's enforcement mode, replacing the retired; correctly handle polymorphic fields, WHERE clause fields, and report all FLS violations rather than just the first.
/, Class level keywords controlling record level (not field level) sharing enforcement; a 67.0+ class with neither declared now defaults to.

Going deeper.

The natural next question, once you can trace whether a given piece of Apex enforces both axes correctly, is what the user interface layer built on top of all this actually looks like, and how much of it is genuinely current versus how much is legacy you inherit and must not mistake for the recommended path. L08, "Lightning Web Components and the Legacy UI You Inherit", picks that up directly: Lightning Data Service (which has always respected both axes automatically, unlike raw Apex before 67.0), LWC as the current UI layer, and Aura/Visualforce as still maintained but no longer invested in predecessors.

To go deeper on this lesson specifically: read the record access and sharing architecture material directly rather than a paraphrase of it, since the interaction between role hierarchy, sharing rules, and Apex managed sharing has enough edge cases (queues, portal/community users, territory management) that this lesson deliberately did not cover in order to stay within what's confirmed. When you next touch a class that's still below API 67.0, treat the bump itself as a small project: read the class for every SOQL/SOSL/DML statement, decide per statement whether user mode or system mode is the actually intended behavior, and make that intent explicit in code rather than accidental by version number.


Part 12. Lwc And Inherited Legacy Ui.

Lightning Web Components and the Legacy UI You Inherit.
LWC as the modern UI layer over Lightning Data Service and Apex, with Aura and Visualforce as maintained legacy.

Tier: Advanced Lesson handle: Build a small Lightning Web Component that reads a record two ways, once through a adapter over Lightning Data Service with zero Apex, and once through an imperative Apex call, so you feel the difference between the path that inherits FLS and caching for free and the path that hands you rung 5's limits and rung 7's user mode enforcement directly.

Intuition.

Picture a building with three generations of renovation still standing at once. The original wing was built in an older style, load bearing, ornate, still fully occupied, still up to code, still getting its wiring inspected on schedule. A second wing was added later, lighter and more modern, also still occupied, also still maintained. The newest wing is built to current standards, using materials the rest of the construction industry recognizes on sight, and it's where all new tenants move in. Nobody is tearing down the first two wings. There's no demolition order. They're just not where you'd choose to build something new.

That's the Salesforce UI layer. Visualforce was the original wing, a server rendered page framework from the era before the platform had a real component model. Aura was the second wing, Salesforce's first component framework, introduced to bring reusable, event driven UI to the platform. Lightning Web Components (LWC) is the newest wing, built on the same standards every other web team already uses (native custom elements, ES modules, no proprietary templating language to learn from scratch), and it's where net new work goes.

Here is the fact that trips people up, because a lot of what's floating around online says otherwise: neither older wing has been condemned. Aura has no announced end of life. Visualforce has no announced end of life either, and Summer '26 just added mandatory HTTPS enforcement to it, you do not spend engineering effort hardening the security posture of something you're about to demolish. You will land in orgs where all three wings are occupied simultaneously: a Visualforce page from 2014 that still runs a billing workflow nobody wants to touch, an Aura app that wraps a dashboard, and a fresh LWC that a team built last quarter. Your job is not to evict the tenants. It's to build the newest wing well and know how to walk into the older ones without breaking anything.

And within the new wing, there's a second intuition worth building early: an LWC talking to data is like a diner ordering off two different menus. One menu is the house special, you say "give me this record" and the kitchen (Lightning Data Service) hands it to you already checked for what you're allowed to see, already cached so the next table asking for the same dish doesn't wait, no chef consulted. The other menu is "ask the chef directly", you get exactly what you ask for, cooked however you specify, but now you're standing in the kitchen, subject to how many burners are free (governor limits) and the health inspector checking every ingredient against what you personally are cleared to handle (user mode enforcement). The house special is faster to build and safer by default. The chef's menu is where real logic lives. Most components need both, but you reach for the chef only when the house special can't make what you need.

What's actually happening.

The LWC bundle: four files with one job each.

An LWC is not a single file, it's a bundle, a folder whose name becomes the component's tag. A component folder named recordViewer contains, at minimum:

Each file has exactly one job. The file is a JavaScript class extending LightningElement, it holds reactive properties and methods. The file is a template using Salesforce's expression syntax to bind those properties into markup and wire up event handlers. The file is metadata, not code, it tells the platform what API version this bundle targets, whether it's exposed to Lightning App Builder or Experience Builder, and which page types it can be dropped onto.

The API version line matters more than it looks. A bundle's declares:

This is the same version pinning idea from rung 1: your component only gets Summer '26 / API 67.0 features, the syntax and runtime behaviors that shipped this release, if this number says 67.0. A bundle left at an older version keeps behaving like an older version, on purpose, so a platform upgrade never silently changes your component underneath you.

Reactive properties: three flavors, three purposes.

LWC's reactivity is decorator driven. Three decorators cover almost everything:
marks a property whose internal mutations (pushing into an array, setting a nested object field) should re render the template. For a plain reassignment, LWC's own reactivity already catches it, exists for the deeper mutation case.
marks a property (or method) as public, the component's contract with whatever contains it. A parent component or the Lightning App Builder page sets decorated properties from the outside. This is the component's input surface.
connects a property or function to a data source, a Lightning Data Service adapter or an Apex method, and re invokes automatically when its reactive parameters change. This is covered in depth below; it's the backbone of the data story.

The mental model: is how data flows in from a parent or a page. is how you tell the framework about mutations it wouldn't otherwise notice. is a standing subscription to a data source that keeps itself current.

Lifecycle: the order things happen in.

A component goes through a predictable sequence of lifecycle hooks, and knowing the order tells you where to put what:
constructor, runs first, before the component is in the DOM. You cannot touch the DOM here, and you generally shouldn't touch properties yet either, they may not be set.
connectedCallback, fires when the component is inserted into the DOM. This is where you kick off imperative Apex calls, subscribe to events, or do setup that depends on the component actually existing on the page.
render, rarely overridden directly; it's the templating engine's own hook.
renderedCallback, fires after every render, including re renders. Useful for DOM measurements or third party library initialization, but be careful, if you mutate reactive state unconditionally inside it, you can trigger a re render loop.
disconnectedCallback, fires when the component is removed from the DOM. This is where you unsubscribe from anything you subscribed to in connectedCallback, so you don't leak listeners.

sits slightly outside this list, a wired adapter connects when the component connects and disconnects when it disconnects, automatically, without you writing the hook yourself.

Composition: parent, child, and the one way data flow.

LWCs compose the way most component frameworks do: a parent template references a child component by its tag and passes data down through the child's properties.

Note the naming convention: a component folder recordViewer becomes the tag (namespace, then kebab case), and an property becomes the HTML attribute.

Data flows down. Events flow up. A child never reaches up and mutates a parent's state directly, that would make data flow untrackable in both directions at once. Instead, a child that needs to tell its parent something dispatches a custom event:

This one way flow, props down, events up, is what keeps a tree of composed components debuggable. When something's wrong, you know to look either at what a parent passed down or at what event a child fired; you never have to wonder whether a child silently reached backward and changed something.

The two data paths.

This is the center of the lesson, and it's the same fork you've been building toward since rung 5 and rung 7.

Path one: over Lightning Data Service, no Apex at all. LDS is the platform's client side data layer, a shared, cached record store that every LWC on the page draws from. When you wire a component to a record:

Two things happen for free here that you'd otherwise have to build yourself. First, caching: if another component on the same page also wires up this record, LDS serves it from the shared client side cache rather than issuing a second round trip, and a write through LDS updates every wired consumer automatically. Second, field level security is enforced automatically, LDS respects the running user's FLS the same way rung 7's user mode Apex does, without you writing a single permission check. This is why LDS is the default choice for straightforward record read/write: less code, fewer round trips, and the security question is already answered.

The $recordId syntax matters, the $ prefix tells that recordId is a reactive parameter. When this.recordId changes, the wire re fires automatically with the new value. Without the $, you'd be passing a static value that never updates.

Path two: imperative Apex, when you need real logic. The moment you need something LDS can't express, a cross object aggregation, a calculation, a callout, anything with actual business logic, you call an Apex method exposed with:

methods can also be wired instead of called imperatively, which gets you Lightning Message Service style caching behavior for Apex results too, but the moment you're inside that Apex method, you are back in rung 5's territory (every SOQL query counts against the transaction's 100/200 query budget, every DML against the 150 statement ceiling) and rung 7's territory (this class, compiled at API 67.0 with no explicit sharing keyword, defaults to, and its SOQL should say explicitly rather than relying on an implicit default you haven't verified). LDS handled FLS for you silently. Apex makes you handle it, and at 67.0 the platform enforces it whether you handled it correctly or not.

on an method is what makes it wireable and lets the platform cache its result client side like an LDS call, but it also constrains the method to read only work (no DML). Write operations are always imperative, never cacheable.

v67 details worth pinning to the component.

Two current release facts belong in your working memory whenever you're touching a bundle today:
Lightning Web Security blocks the URI scheme. If you're building an image preview, a generated thumbnail, or anything that used to embed content via a URI, that path is closed. Use instead, construct a Blob, get an object URL via the browser's own URL API, and point your markup at that.
Apex gained triple quoted  multiline string literals and with interpolation at API 67.0. These land squarely in the imperative Apex path, building a longer SOQL string, composing an error message for the component to display, templating something without string concatenation. They don't change anything about LDS or the wire path; they only matter once you're writing the method itself, and only if that method is compiled at 67.0 or later.

The legacy you inherit: Aura and Visualforce, stated accurately.

Two corrections that matter because a lot of secondhand material gets this wrong:

Aura is not deprecated. It has no announced end of life. Aura components can host LWCs inside them (an LWC can be a child of an Aura component; the reverse is not true, an LWC cannot directly contain an Aura component), which is how orgs incrementally adopt LWC without a rewrite: new work goes into an LWC embedded in the existing Aura shell, and the Aura container keeps running everything around it. All net new platform investment is LWC first, but that's a Salesforce roadmap choice, not a retirement notice.

Visualforce is not deprecated either. The proof is Summer '26 itself: it added mandatory HTTPS enforcement for custom domains and Visualforce pages, a security hardening change, which is the opposite of what happens to a framework being sunset. You will find Visualforce pages driving print layouts, PDF generation, and legacy workflows that nobody has had a reason to rebuild. Treat it the same way you treat Aura: maintained, interoperable, not where new work goes.

The judgment layer sits above both facts: before writing a custom LWC, check what standard App Builder configuration already does the job. Lightning App Builder record pages, standard list views, related lists, and Dynamic Forms (which lets admins place individual fields and control visibility declaratively, without a page layout or custom component) cover an enormous amount of what people reach for a custom component to build. The same discipline from rung 3, code is the exception you justify, not the default, applies one layer up here: a custom LWC is the exception you justify against what App Builder and Dynamic Forms already give you for free.

The workflow (copy this).

1. Decide the surface before you decide the framework. Ask whether Lightning App Builder, a standard list view, or Dynamic Forms already covers the requirement. Only proceed to a custom component if the answer is genuinely no.

2. Scaffold the bundle with the current API version. Create the four file structure and set (or whatever the org's current release version is) in deliberately, don't inherit a stale default from a copy pasted template.

3. Reach for over Lightning Data Service first. If the component's job is reading or writing fields on a known record, try the LDS wire adapters (getRecord, updateRecord, getFieldValue from, or the related object info adapters) before writing any Apex. You get caching and FLS enforcement for free.

4. Only write Apex when LDS genuinely can't express the requirement. Cross object logic, aggregation, callouts, anything transactional, that's the signal to drop to Apex. Mark the method explicitly (don't rely on the 67.0 default silently doing the right thing, say it), and use explicitly in SOQL rather than assuming.

5. Design the method call against rung 5's budget, not just correctness. Before writing the Apex, sketch what else fires in the same transaction, triggers, Flows, other wired components on the same page, and make sure your method's queries and DML fit inside the shared allowance.

6. Wire up parent child composition with props down, events up. Pass data into children through properties; have children report back through, never by mutating something the parent handed them.

7. Test the imperative path's failure modes deliberately. Run the component as a user with restricted FLS or object access and confirm the around the Apex call actually surfaces something usable, rather than a raw stack trace, when the platform denies or strips a result.

8. If the component needs to touch an existing Aura app or Visualforce page, don't plan a rewrite. Embed the LWC as a child inside the Aura container, or leave the Visualforce page as its own surface and link between them. Neither older wing needs to be torn down for the new one to exist.

Produce the artifact.

The artifact for this lesson is the two file, two path component sketched above, build it in a real bundle and see both round trips happen:

accountSummary.js

AccountController.cls

Deploy both, drop the component on a record page in Lightning App Builder, and confirm two things by inspecting the browser network tab: the LDS backed accountName resolves without a visible Apex request at all (or serves from cache if another wired component on the page already fetched it), while the getTopContacts call is a distinct request whose failure path you can trigger by testing as a user without read access to Contact.

Pitfalls.
Assuming Aura or Visualforce is going away and planning a rewrite around that assumption.

Mistake: Scoping a project as "migrate the legacy Aura app to LWC before it's deprecated."

Problem: No end of life has been announced for either Aura or Visualforce. Summer '26 actively added HTTPS enforcement to Visualforce, that's maintenance investment, not sunset signaling. A rewrite scoped around an imaginary deadline burns budget on urgency that doesn't exist and usually crowds out work that actually matters.

Fix: Treat both as legacy you interoperate with. Migrate opportunistically when you're already touching that surface for a real reason, not on a manufactured timeline.
Reaching for imperative Apex before checking whether LDS can do the job.

Mistake: Writing an method to fetch a single record's fields when would have done it.

Problem: You've traded caching, automatic FLS enforcement, and less code for a hand rolled round trip that now has to handle its own errors, its own permission checks, and its own governor limit accounting, for something LDS already solved.

Fix: Default to LDS wire adapters for straightforward record work. Drop to Apex only when the requirement is genuinely beyond what LDS expresses, cross object logic, aggregation, callouts.
Building a custom component before checking what Dynamic Forms or App Builder already does.

Mistake: Writing a component to conditionally show or hide fields based on record type, when Dynamic Forms' visibility rules already do exactly that declaratively.

Problem: Custom code an admin can't touch, that needs deployment to change, replacing a configuration surface that was built for precisely this.

Fix: Before scoping a component, spend ten minutes in Lightning App Builder checking what standard components and Dynamic Forms field visibility can already express.
Leaving at a stale API version and wondering why new syntax doesn't work.

Mistake: Copy pasting a bundle template from an older component and never updating.

Problem: The bundle silently doesn't get the current release's features, new component capabilities, new base component behaviors, because it's still declaring an older version. This mirrors the version pinning behavior from rung 1 exactly, and it's just as easy to miss.

Fix: Set the API version deliberately when scaffolding a new bundle, and treat it as a value worth checking, not a template artifact to ignore.
Using a URI for generated or embedded image content.

Mistake: Building a base64 data URI  to preview a generated thumbnail or embed a small image inline, the way you might on a plain web page.

Problem: Lightning Web Security blocks the URI scheme. The image silently fails to render, or the browser reports a security policy violation, and it's not obvious from the component code alone why.

Fix: Build a Blob and use object URLs instead.
Not catching the imperative Apex call's failure path.

Mistake:

Problem: No. If the Apex method throws, a governor limit exceeded, a query returning fewer rows than expected because of FLS, a null accountId, the promise rejection is unhandled and the component shows nothing useful, or throws an unhandled rejection into the console that the user never sees explained.

Fix: Wrap the call, extract error.body.message (the shape Apex exceptions surface as when re thrown to the client), and give the component a way to display it, this is the cost of the imperative path, and it's yours to pay because LDS was hiding an equivalent cost from you on the other path.
Forgetting that on the controller doesn't stand alone, it's rung 7's whole model.

Mistake: Assuming that marking the Apex controller is the complete security story for the component.

Problem: controls record level access via sharing rules. It says nothing about field level security on its own, that's why the query also needs (or equivalent explicit enforcement) rather than relying on an implicit default. Skipping the explicit FLS enforcement means a user without access to a field can still have that field's value returned by a query that only checked record sharing.

Fix: Be explicit about both layers in every method: (or a deliberate with a documented reason) on the class, and on the query, rather than trusting whichever default the compiled API version happens to apply.

Terms used.

LWC bundle
The folder based unit of a Lightning Web Component: the class, template, and configuration file together, named after the folder.

The bundle's configuration file, declares apiVersion, exposure (isExposed), and which page types the component can target. Not executable code.

Decorator marking a property whose internal mutations (not just reassignment) should trigger a re render.

Decorator marking a property or method as part of the component's public contract, settable from outside by a parent or a page.

Decorator that connects a property or function to a data source (an LDS adapter or an Apex method) and re invokes automatically when its reactive ($ prefixed) parameters change.

Reactive parameter
A parameter prefixed with $, telling the framework to re fire the wire whenever the referenced property changes, rather than treating it as a one time static value.

Lifecycle hooks
The predictable sequence of methods (constructor, connectedCallback, renderedCallback, disconnectedCallback) a component passes through as it enters and leaves the DOM.

Custom event / dispatchEvent
The mechanism a child component uses to communicate upward to its parent, carrying a payload in event.detail. Complements the downward prop flow, props down, events up.

Lightning Data Service (LDS)
The platform's client side record data layer. Provides shared caching across components on a page and automatic field level security enforcement, reachable through adapters like getRecord, with no Apex required.

Annotation exposing an Apex method to Lightning components (both Aura and LWC), called either imperatively  or via.

An modifier that makes a method wireable and cacheable client side like an LDS call, restricted to read only work, since writes can't safely be cached.

The API 67.0+ SOQL clause that explicitly enforces the running user's object, field, and sharing access on a query, the replacement for the retired. Covered in depth in rung 7.

Aura
Salesforce's first component framework, still maintained, no announced end of life, capable of hosting LWCs as children.

Visualforce
Salesforce's original server rendered page framework, still maintained, no announced end of life; Summer '26 added mandatory HTTPS enforcement for custom domains and Visualforce pages as active hardening, not a sunset signal.

Dynamic Forms
Declarative field placement and visibility control on record pages, configured through Lightning App Builder without a page layout or custom component, one of the standard capabilities worth checking before building an LWC.

Lightning Web Security (LWS)
The security architecture governing what LWC code can do in the browser, including blocking the URI scheme, which is why generated or embedded image content should use URLs instead.

URL
A browser generated object URL pointing at an in memory Blob, the LWS compliant replacement for URIs when displaying generated or dynamic binary content.

Going deeper.

What to study next
Lightning Message Service (LMS), a publish subscribe channel for communication between components that aren't in a direct parent child relationship, including across Aura and LWC and even Visualforce boundaries. The tool for when "props down, events up" doesn't fit because the components aren't related in the DOM tree.
and, the fuller LDS surface beyond getRecord: updateRecord, deleteRecord, createRecord, and object/picklist metadata adapters that let you build forms without ever writing Apex.
Base Lightning components, the standard component library (, and dozens more) that often replaces a custom component outright, the same way Dynamic Forms replaces custom field visibility logic.
Jest testing for LWC, based unit testing for component logic, separate from Apex test coverage, letting you verify wiring, event dispatch, and rendering logic without a live org.
Experience Cloud (community) targeting, LWCs and Aura components can also target public or partner facing sites, which introduces a different, wider security surface than an internal record page and is worth studying before building anything customer facing.

Bridge to rung 9, Release Engineering, Packaging, and Data Migration

You can now build the UI layer and choose correctly between LDS and Apex. But a bundle, a controller class, and a file are all just metadata sitting in your sandbox until something moves them into production reliably and repeatably. Rung 9 covers how that metadata actually travels, source tracked development with the sf CLI, unlocked packages versus change sets, and the data migration discipline that makes a load re runnable instead of a one time hope.


Part 13. Deployment Packaging And Data Migration.

Release Engineering, Packaging, and Data Migration.
Source tracked development with the sf CLI, unlocked packages versus change sets, and idempotent data loads.

Tier: Expert
Lesson handle: deployment packaging and data migration

Intuition.

Picture two ways of moving a house's worth of furniture between two apartments.

The first way: you and a friend physically carry each item, the couch, the lamp, the bookshelf, from apartment A to apartment B, by hand, once. Nobody writes down what moved or in what order. Next month when you need to do it again for a third apartment, you're relying on memory and on hoping the two of you remember the same things. If the couch doesn't fit through the new doorway, you find out when it's already wedged there. There's no photograph of what the first apartment looked like before you started, so if something goes wrong you can't easily tell what changed.

The second way: you write an itemized inventory list, couch, lamp, bookshelf, with each item's dimensions, check it into a shared notebook that both of you read and edit, and before moving day, you use a scale model of the new apartment to test whether the couch fits through the door. A moving crew follows the list mechanically, item by item, and if anything doesn't fit, the process stops and tells you before the couch gets stuck. The notebook has the full history: who added the bookshelf, when, and why.

Salesforce, as a platform, has both of these moving patterns baked into its history, and they are still both alive today. The first is change sets, click a checkbox in one org's UI to mark a component "included," click a button, and it moves to a connected org. No file, no diff, no version history you can read outside the org itself. The second is source tracked development, the org's metadata is checked out as a folder of files in a git repository, changes are diffed and reviewed like any other code change, a temporary scale model org (a scratch org) tests whether the metadata is even valid before anyone commits, and a CI pipeline moves the reviewed, tested result to the target org mechanically, running Apex tests against the coverage gate on the way.

Both patterns exist in Salesforce today. Change sets are not going away, nothing has announced their retirement, but Salesforce's own tooling investment, documentation, and public guidance point toward the source tracked model as the one to build fluency in, because it is the only one of the two that gives you a diff, a review step, and a history.

Data migration is a separate but related problem: once the schema (the shape of your objects) has moved, the data, the actual records, has to move too, and it has its own order of operations trap. You cannot load a Contact that points at an Account that doesn't exist yet. Parents have to exist before children can reference them, in strict analogy to why you cannot install a door hinge onto a door frame that hasn't been hung.

What's actually happening.

The two release models.

Change sets are an org to org mechanism: an "Outbound Change Set" is assembled by hand in the source org's Setup UI by selecting individual components (a class, an object, a field, a Flow), and a matching "Inbound Change Set" is validated and deployed in the connected target org, also by hand, also through the UI. There is no local file representation of what moved. There is no diff tool that shows you, before you deploy, exactly which lines of an Apex class changed. There is no shared history that a second developer can read to understand why a field was added. Two developers working on the same change set can silently overwrite each other's inclusions. Because the change set lives entirely inside the orgs themselves, nothing about the process plugs into ordinary code review tooling, pull requests, diffs, commit messages, CI.

Change sets are not retired, and Salesforce has not announced an end of life for them. If your organization is small, has one or two orgs, and the volume and pace of change is low, change sets remain a legitimate, supported way to move metadata. But Salesforce's own guidance steers teams toward graduating away from the org to org model as complexity grows, toward source tracked development, unlocked packages, or DevOps Center (see the Pitfalls section for why that last one is one you should verify carefully before relying on it).

Source tracked development flips the source of truth. The authoritative copy of your metadata is a folder of files in a git repository, Apex classes as files, object definitions as XML, Lightning Web Component bundles as folders of ///metadata files, checked into version control exactly like any other codebase. A developer works against either a scratch org (a full, disposable Salesforce org created on demand from a configuration file, seeded with exactly the metadata the repo says it should have, and typically deleted after a short lifespan) or a source tracked sandbox (a longer lived org where the CLI tracks which local file changes have and haven't been pushed, so you don't have to manually diff what's different). Either way, the discipline is the same: change the file, not the org directly through clicks; commit the file; open it for review; let CI push it somewhere and prove it works before it goes anywhere that matters.

The tooling, exactly.

The command line tool that does this work today is the sf CLI (v2). It ships new releases weekly, on Wednesdays. This matters because a lot of tutorial content, blog posts, and even some internal runbooks reference the previous tool, sfdx (v7), which is deprecated, it has been in maintenance mode since July 12, 2023, and its last stable release was 7.209.6. If you see a command that starts with, that syntax belongs to a tool that is no longer receiving updates. Treat any blog post using command syntax as historical, not current, and translate its intent into the current sf command structure rather than copying it verbatim. This guide will not fabricate the exact current sf subcommand names, verify them against the CLI's own help output or current official docs before running anything unfamiliar, but the shape to expect is a namespaced command tree (something like ) replacing the old flag heavy prefix.

Summer '26 introduced a CLI security hardening worth knowing by name: previously, commands that displayed org information, the org list and org display commands, could print an active session's access token or password inline in their output, including in form, which is exactly the kind of output that ends up pasted into a chat window, a bug report, or a CI log by accident. As of Summer '26, that information is stripped from those commands by default. If you need the access token deliberately, for a scripted integration, for example, there is a dedicated command for retrieving it explicitly ( per the official migration documentation), rather than it leaking as a side effect of an informational command. The design intent is the same pattern you'll see elsewhere in this guide: make the safe path the default path, and require an explicit, named action to get the more dangerous behavior.

Packaging: unlocked packages versus change sets.

An unlocked package is a different unit of metadata than either a change set or a raw folder of files: it is a versioned, dependency aware bundle of metadata that Salesforce itself tracks as a first class object. Where a change set is an ad hoc, one time selection of components with no persistent identity, a package has a version number, and later versions can declare what earlier versions or other packages they depend on. That means the platform itself understands and can enforce "component X requires component Y to already be installed", a dependency graph that a change set has no concept of at all. Packages are what let you deploy the same, tested, versioned bundle of metadata into multiple orgs with confidence that what landed in org B is bit for bit what was validated in org A, rather than change sets' "recreate the same manual selection every time and hope."

This is the deeper reason Salesforce recommends unlocked packages (and source tracked development generally) as you scale: a change set is a snapshot of intent captured by hand, every single time, with no record connecting this deployment to the last one. A package version is an artifact, build it once, test it once, promote the same artifact through every downstream org.

The CI release run.

A typical CI driven release, in shape, looks like:
A developer merges reviewed metadata changes into the trunk branch.
CI checks out the repo and authenticates to a target org (sandbox or production) using CLI driven authentication rather than interactive login.
CI deploys the metadata to the target org.
As part of that deploy (or a follow up step), CI runs Apex tests and checks that the org's aggregate code coverage clears the 75% threshold required to deploy to production, and that every trigger has at least one line of coverage, the same gate covered in the testing discussion elsewhere in this guide, now enforced mechanically rather than by a human remembering to run tests before clicking deploy.
If a destructive change is part of the release, a field or object being removed, that is applied as its own deliberate step, typically kept separate from additive changes so a failed destructive step doesn't also block or entangle the additive deploy.
On success, the pipeline reports back (or promotes the same artifact to the next org in the chain); on failure, nothing lands, and the humans see exactly which test or which coverage number failed.

The value of this over the change set path isn't a new capability, it's removing the manual steps that are also the failure points. Nobody forgets to run tests. Nobody clicks "deploy" against production by mistake at 5pm on a Friday because there's no manual click to make. And because the review happened on the file diff before any of this ran, there's a durable, readable record of exactly what changed and why, sitting in the git history, independent of any org.

The workflow (copy this).
Represent metadata as files, in a repo, not as clicks in an org. Every Apex class, object, Flow, LWC bundle, and permission set exists as version controlled source. State changes in an org start as a pull request, not a Setup menu click.
Develop against a scratch org or a source tracked sandbox, never directly against a shared or production org. Pull the metadata you need, make the change locally, and let the CLI tell you what's different from source before you push anything.
Use the current sf CLI (v2), not sfdx. If a runbook or blog post shows syntax, translate it, don't copy it, and verify the current command shape against the tool's own help output.
Never rely on / for secrets. If you need a token deliberately, retrieve it through the dedicated access token command, and treat any script that greps a token out of general org info output as broken by the Summer '26 hardening.
Open a pull request; get a real diff based review, the thing change sets structurally cannot give you.
Let CI deploy and run Apex tests against the 75% coverage gate (and the per trigger coverage line) before anything reaches production. Treat a coverage failure exactly like a failing unit test elsewhere, it blocks the release, it doesn't get waived.
For metadata you intend to reuse or version across multiple target orgs, pull it into an unlocked package rather than re selecting it into a change set every time; let the package's version and dependency graph do the bookkeeping a change set can't.
If you're still on change sets because your org footprint is small, that's fine, but know that you're choosing the option Salesforce documents as easier to outgrow, not the option with an announced deadline forcing you off it.
When moving data, order the loads by dependency (parents before children), use an External ID field with upsert so the same load can be safely re run, defer automation and sharing recalculation during bulk loads where the platform allows it, respect the 10,000 row DML limit per transaction by batching, and reconcile record counts and key fields after the load finishes rather than assuming success from a lack of errors.

Produce the artifact.

Two mermaid diagrams: the release path contrast, and the data migration dependency order.

Pitfalls.

Assuming change sets are being retired. They are not. No end of life has been announced. The correct claim is narrower and more honest: Salesforce recommends graduating away from the org to org model as your team and org count grow, because change sets structurally cannot give you a diff, a review step, or a durable history, not because a deprecation clock is running.

Copying commands from search results or old internal docs. sfdx (v7) has been in maintenance mode since July 12, 2023, with as its last stable release. The current tool is sf (v2), shipping weekly on Wednesdays. If a script or wiki page still invokes prefixed commands, that's a signal the content predates the migration, don't run it unexamined, and don't assume the flag names carry over.

Pulling a token out of or output in a script. As of Summer '26, that output no longer includes tokens or passwords by default. A script written against the old behavior will silently get nothing back where it expects a token, or will need to be rewritten against the dedicated access token retrieval command instead.

Treating DevOps Center's current packaging model as settled. One vendor description claims that, as of April 2026, DevOps Center is "no longer a package you install, it is a capability you switch on," describing a next generation version, while Salesforce's own Help documentation, at least as this guide was researched, still titles it "DevOps Center (Managed Package)." Those two descriptions conflict. The safe, defensible framing is: DevOps Center exists as Salesforce's native release management pipeline tooling. Verify its current packaging model directly before writing setup steps or telling anyone how to install it, don't repeat either claim as settled fact.

Loading child records before their parents exist. A Contact insert that references an Account by a lookup or master detail relationship will fail (or worse, silently attach to the wrong parent if you're matching loosely) if that Account isn't already present with a resolvable identifier. Always sequence a data migration in dependency order: objects with no outbound relationships first, then objects that reference them, and so on down the graph.

Using the Salesforce record ID as the join key across environments. Record IDs are org specific, the same logical Account will have a different ID in a sandbox than in production, and a different one again after a full sandbox refresh. An External ID field (a custom field flagged as an external identifier, holding a value stable across environments, a legacy system's primary key, for instance) paired with an upsert operation (insert or update keyed on that field rather than on the Salesforce record ID) is what makes a load idempotent, safe to re run after a partial failure without creating duplicate records the second time through.

Forgetting the DML row limit mid load. The 10,000 rows per transaction DML limit (covered in full in the governor limits lesson) applies to data loads the same as it applies to any other Apex driven DML. A migration script or tool that doesn't batch its inserts/updates into chunks under that ceiling will fail partway through a large load, and depending on the tool, that failure may not be obviously visible, reconciliation after the load is what catches it.

Skipping automation during load, and skipping the reconciliation that should follow. Bulk data loads commonly defer triggers, Flows, and sharing recalculation where the loading tool and platform support it, both for performance and to avoid automation firing on records that aren't in their final state yet. That's a legitimate optimization, but it means the safety net those automations normally provide (validation, sharing rule application, rollups) didn't run during the load either. A migration isn't done when the last batch reports success; it's done after you've reconciled record counts against the source system and spot checked key fields, and after any deferred automation or sharing recalculation has actually been triggered.

Presenting or Elastic Async Limits as production ready. is Developer Preview and the Elastic Async Limits feature is Beta at the time this guide was researched. Neither should be described as generally available or as something to build a production release pipeline around without checking their current status first.

Terms used.
Change set, an org to org metadata deployment mechanism, assembled by manually selecting components in the source org's Setup UI, with no local file representation, no diff, and no shared history outside the orgs themselves.
Source tracked development, a development model where an org's metadata is represented as files in a version controlled repository, and the repository (not any single org) is the source of truth.
Scratch org, a full, disposable Salesforce org created on demand from a configuration file, seeded with exactly the metadata a repo specifies, typically short lived.
Source tracked sandbox, a longer lived sandbox org where the CLI tracks which local file changes have and haven't yet been pushed to or pulled from the org.
sf CLI (v2), the current Salesforce command line tool, released weekly on Wednesdays.
sfdx (v7), the prior Salesforce command line tool; in maintenance mode since July 12, 2023, with as its last stable release. Its prefixed command syntax should be treated as historical, not current.
Unlocked package, a versioned, dependency aware bundle of metadata that Salesforce tracks as a first class object, distinct from a change set's one time, non versioned component selection.
75% code coverage gate, the minimum aggregate Apex code coverage required to deploy to a production org, with the additional requirement that every trigger has at least one line of test coverage.
Destructive changes, a deployment step that removes metadata (fields, objects, etc.) from the target org, typically applied as a separate step from additive changes.
External ID, a custom field flagged as an external identifier, holding a value that stays stable across environments (e.g., a legacy system's primary key), used as the join key for cross environment data operations.
Upsert, an insert or update DML operation keyed on a specified field (commonly an External ID) rather than the Salesforce record ID, making a data load safely re runnable.
Idempotent load, a data migration that can be re run after a partial failure without creating duplicate records or corrupting already loaded data, typically achieved via External ID + upsert.
DevOps Center, Salesforce's native release management pipeline tooling; its current packaging model (installed managed package versus a built in, switched on capability) is unverified as of this guide and should be confirmed directly before relying on it., an Apex testing feature that was Developer Preview status at the time of research; not to be presented as production ready.
Elastic Async Limits, a governor limits related feature that was Beta status at the time of research; not to be presented as generally available.

Going deeper.
The governor limits lesson covers the 10,000 row DML limit and the other per transaction ceilings that a data migration script has to batch around.
The security model lesson covers the v67 user mode default that affects what a CI run Apex test actually sees and is allowed to touch during a deploy.
The architect judgment lesson covers when a migration or integration problem is better solved outside the platform entirely, which changes what "release engineering" even needs to cover.
Official documentation: the sfdx to sf migration guide and the Apex code coverage best practices page are the primary sources for the tooling and coverage gate claims in this lesson, read them directly before writing any CI pipeline that depends on their exact behavior.


Part 14. Extend Integrate Or Build Outside.

Architect Judgment, Extend, Integrate, or Build Outside.
The platform is a powerful tenant of a building you don't own: the architect's job is deciding what lives inside that building, what lives next door, and how the two talk to each other without hitting a wall that was scheduled for demolition years in advance.

Tier: Master Lesson handle: Write a one page placement memo for a real or plausible feature that states where it lives (on platform, off platform, or split), names the axes that decided it, and specifies the integration surface with its retirement aware version floor.

Intuition.

Imagine you've been handed the keys to a large, well run apartment building. The building has excellent shared infrastructure, a lobby staff who greet every visitor consistently (the security model), a maintenance crew that keeps the pipes and wiring to code (governor limits and platform upgrades), and a strict lease that says the building's owner runs three renovation cycles a year whether you're ready or not (the release cadence). You don't own the building. You rent a very capable unit inside it, and in exchange for the convenience of never having to fix a boiler yourself, you agree to live within the building's rules.

Now someone asks you to open a small manufacturing shop. Do you put the lathes and the compressor and the industrial ventilation inside your apartment? You could try. But the building wasn't built for that load, the lease doesn't allow it, and the maintenance crew will shut you down the first time you trip a breaker for the whole floor. The sane answer is: rent a warehouse down the street, run a dedicated line between the two buildings, and use the apartment for what apartments are good at, people, paperwork, and the front desk.

This is the whole of platform architecture judgment. Salesforce is an extraordinarily good building for record centric business processes with human approvers, admin tunable configuration, and predictable transaction volumes. It is a bad building for a video transcoding pipeline, a public API that needs to answer in ten milliseconds at ten thousand requests a second, or a system that ingests a firehose of IoT telemetry. The question every senior engineer eventually has to answer, in front of a room that includes admins, other developers, and someone holding the budget, is: does this feature belong inside the building, next door, or split across both, and if it's split, what's the wire between them, and will that wire still be plugged in two release cycles from now?

This lesson is not about how to write a trigger or a Flow. It's about the judgment call that happens before any of that, the one that determines whether everything you build in L01 through L09 was even the right thing to build here.

What's actually happening.

The three axes that actually decide the question.

Every "should this live on Salesforce" conversation collapses into noise unless you pin it to concrete axes. There are three that matter, and none of them are about developer preference or which language the team likes.

Axis 1, Grain: what shape is the work?

Salesforce is built around records, relationships, and human paced workflow. A record centric process, an opportunity moving through stages, a case being triaged and escalated, an approval chain that needs a manager to click a button, fits the grain of the platform extremely well. The data model is the application (L02); the automation tools are built to sit on top of records with human approvers in the loop (L03, L04).

Work that does not fit that grain:
Heavy compute. Video encoding, large scale numerical simulation, machine learning training, anything where the bottleneck is CPU bound work measured in minutes, not milliseconds. Apex's CPU time limit exists precisely because the platform was never built to be a compute farm (L05).
High throughput streaming. A firehose of sensor data arriving at thousands of events per second has no comfortable home in a system whose async job counts and per transaction row limits are tuned for business documents, not telemetry streams.
Low latency public traffic. A public facing endpoint that needs sub 50ms responses under unpredictable spiky load is fighting the platform's multi tenant governor model at every request. Salesforce was not built to be your CDN fronted public API.
Large unstructured data. Salesforce stores records and related files, but it is not a data lake. If the core asset is video, imagery, or bulk log data measured in terabytes, that asset belongs in storage built for it, with Salesforce holding metadata and pointers rather than the payload.

The test isn't "can Apex technically do this." Apex can technically do almost anything in small enough pieces. The test is whether the shape of the work, record centric, human paced, admin configurable, matches what the platform was built to reward.

Axis 2, Limits and cost: what does the budget actually say?

Two different kinds of "cost" live on this axis, and conflating them is a common mistake.

The first is the governor limit ceiling (L05): 100 synchronous SOQL queries, 50,000 rows retrieved, 10,000ms of CPU time per synchronous transaction, 150 DML statements, and so on. These are not soft guidelines you can request an exception to, they are architectural constraints baked into the runtime, the same way a building's electrical panel has a fixed number of breaker slots. If your design requires touching more rows, running more queries, or burning more CPU than the ceiling allows in a single transaction, no amount of clever Apex changes the ceiling. You either restructure the work into async chunks that each fit under the ceiling, or the work doesn't belong in that transaction at all.

The second is priced cost: storage and licenses. Every record, every file, every piece of Big Object data occupies storage that is metered and billed. Every user who touches the org needs a license, and license tiers gate which features and API call volumes are available. A design that stores millions of high volume, low value log rows directly as Salesforce records isn't just flirting with query selectivity problems (L06), it's also renting warehouse space at apartment building prices. The architectural ceiling (governor limits) tells you what's possible in a transaction; the pricing model tells you what's sane to store and who's allowed to touch it. Both belong in the same conversation, because a design that clears the governor limit ceiling by paying for enough async jobs and enough storage can still be the wrong answer economically.

Axis 3, Ownership and cadence: whose building is this, and how often does it get renovated?

This is the axis engineers underweight most, because it isn't visible in a code diff.

You are not the only tenant. Your Apex trigger runs in the same execution context as everyone else's automation on that object, a runaway transaction you wrote can starve limits shared by a completely unrelated team's process on the same object graph. Your design has to assume it is one voice in a room, not the only one.

The org is also upgraded three times a year, on a schedule you don't control (Spring, Summer, Winter). A class you compile at one API version keeps behaving the way it did when you compiled it, metadata is version pinned per component, but the platform underneath it keeps moving, and eventually you or someone else bumps that version number, at which point behavior can change under you (the v67 user mode shift in L07 is the textbook example: bumping an existing class to a new API version can silently return fewer rows or throw on fields the running user can't see). Architecture that assumes "our code never changes so it's safe" is wrong twice, once because dependencies move even when you don't touch them, and once because eventually someone will touch them.

And there's a governance dimension that's easy to miss: putting logic in code takes it out of an admin's hands. A Flow that a business analyst can read, adjust, and redeploy without engineering involvement is a very different kind of asset than an Apex class that requires a deployment pipeline and a developer's attention to change a single threshold value. Moving something from declarative to code is not neutral, it's a transfer of who can change the business rule tomorrow, and it should be a deliberate choice, not a side effect of "Apex felt more familiar."

Reading the three axes together.

None of these axes work alone. A record centric approval process (good grain) that needs to process ten million records nightly (bad limits fit) might still belong on platform if you route the heavy lifting through an async pattern designed for volume, or it might mean the volume itself signals this isn't a Salesforce shaped problem anymore. A low latency public API (bad grain) that only serves internal admins twice a day (loose limits, low stakes) might be tolerable to build on platform anyway, because the cost of building and operating a second system outweighs the discomfort of a slow endpoint nobody urgent is waiting on.

The judgment call is: score the feature against grain, limits/cost, and ownership/cadence, and see where two or three axes agree. When they agree, the placement decision is easy to defend. When they disagree, you write down the disagreement and make an explicit tradeoff call, that write up is the actual deliverable of this lesson, not a diagram.

The integration surface, and its retirement calendar.

Once you decide something lives off platform, wholly or in part, you need a wire between the buildings. Salesforce offers several, and each has a different shape and a different set of dates you cannot ignore.

REST and SOAP APIs. The general purpose way to move data in and out of Salesforce, or to call into Salesforce, or to have Salesforce call out. Both exist and both are actively used, but they are not interchangeable in how they age. Platform API versions 21.0 through 30.0 are already retired, calls on those versions fail today, not eventually. Versions 31.0 through 40.0 are deprecated starting Summer '27 and fully retired in Summer '28 (around June 1, 2028). Any integration you build or maintain needs to be pinned to API version 41.0 or later to avoid inheriting a countdown you didn't choose. On the SOAP side specifically, the login call for API versions 31.0 through 64.0 retires in Summer '27, if you have legacy SOAP integrations authenticating this way, the fix is to move to OAuth flows and External Client Apps rather than patch the old login call forward. As of API 67.0, SOAP API also accepts JWT access tokens in the sessionId header, which is the modern path for SOAP consumers that still need to exist.

Platform Events and Change Data Capture (CDC). Instead of an off platform service polling Salesforce or making a callout on every single record change, these give you an event stream: Salesforce publishes an event when something happens (a custom business event you define, or in CDC's case, automatic change notifications on standard and custom objects), and subscribers outside the platform listen for it. This inverts the integration direction from "off platform system reaches in and asks" to "on platform change reaches out and announces", which matters enormously for the limits axis, because it replaces N synchronous callouts (bounded by the 100 callout, 120 second cumulative timeout ceiling) with one durable, asynchronous stream that off platform infrastructure can consume at its own pace.

External Services. A way to bring an externally hosted API's schema into Salesforce declaratively, you register the external API's definition and Flow Builder or Apex can then invoke it as if it were a native action, without hand writing the HTTP callout plumbing every time. This is the "extend" pattern pointed outward: business logic that actually needs to run off platform gets a clean, admin visible seam to call out to.

External Objects (via a connector framework Salesforce ships for this purpose). A way to make data that physically lives in another system appear inside Salesforce's UI and reports as if it were a native object, fetched live rather than copied and stored. This is the right tool when the data's system of record must stay outside Salesforce, for cost, volume, or ownership reasons, but end users still need to see and act on it from inside their normal workflow, without the storage bill or staleness of copying it in.

What's retired and must not be treated as an option: Salesforce Functions was retired on January 31, 2025. If you're evaluating "run some elastic off platform compute that Salesforce manages for me," that specific product is gone, do not present it as a live choice, and be suspicious of any older internal doc, blog post, or your own memory that still lists it as an option. The general shape of the need it addressed (elastic compute triggered from Salesforce) still exists as a need; it just has to be met with infrastructure you stand up and connect yourself now, via the APIs and events above.

The workflow (copy this).

Step 1: State the feature in one sentence, naming the actor and the trigger.
"When a role does action, the system should outcome." If you can't compress it to one sentence, you don't understand the feature well enough to place it yet.

Step 2: Score the three axes explicitly.
Grain: Is this record centric with human paced workflow, or is it heavy compute / high throughput streaming / low latency public traffic / large unstructured data? Write one sentence per side.
Limits and cost: Estimate the transaction shape, rows touched, queries run, CPU burned, even roughly. Does it fit under governor limits, including chunked into async jobs? Separately, estimate the storage and license cost of keeping the relevant data as Salesforce records.
Ownership and cadence: Who needs to be able to change this rule tomorrow, an admin, or only a developer with a deploy pipeline? What happens to this feature when the org's API version moves forward three times this year?

Step 3: Name where the axes agree and where they conflict.
If all three point the same direction, state the placement and move on. If they conflict, write the conflict down explicitly, do not silently pick a side. "This is record centric and admin owned (favors on platform) but the nightly volume blows through governor limits even chunked (favors outside)" is the sentence that earns your architecture review's trust.

Step 4: Make the placement call, extend, integrate, or build outside.
Extend: the feature lives entirely on platform. State whether it's declarative (Flow) or requires Apex, and if Apex, name the sharing mode explicitly.
Build outside: the feature lives entirely off platform. Name what triggers it from Salesforce, if anything.
Split / integrate: parts live in both places. Name exactly which data or logic lives where, and why the split falls where it does.

Step 5: If there's a wire between platform and off platform, name the integration surface and pin the version.
Choose from REST/SOAP, Platform Events, Change Data Capture, External Services, External Objects. State the direction (caller initiated vs. event driven) and justify it against the limits axis, specifically, would a caller initiated pattern blow through the callout ceiling that an event driven pattern would avoid?

Step 6: Check every integration choice against the retirement calendar.
Any API reference gets pinned to 41.0 or later. Any SOAP login flow gets checked against the Summer '27 retirement of login for versions 31.0, 64.0, with OAuth / External Client Apps as the replacement. Any assumption that Salesforce Functions is available gets removed, it's been retired since January 31, 2025.

Step 7: Write the one page memo.
This is the deliverable. Not a diagram, not a proof of concept, a page someone can read in three minutes and understand exactly what you decided and why.

Produce the artifact.

Pitfalls.

Pitfall: Scoring only the grain axis and skipping limits and ownership.
The tell: the memo says "this is record centric, so it belongs on Salesforce" and stops there. Six months later the nightly batch job that seemed fine in testing starts hitting governor limits at production volume, or the "quick Apex fix" an admin can no longer touch becomes a standing bottleneck every time the business rule needs a tweak.
Fix: Score all three axes every time, even when one seems obviously decisive. The axis you skip is the one that bites.

Pitfall: Treating governor limits as negotiable.
The tell: a design assumes "we'll ask for an exception" or "we'll optimize it later" for a transaction shape that's already over the ceiling in the design phase.
Fix: Per transaction limits are not adjustable, they are the architecture, not a suggestion. If the design doesn't fit under them (including chunked into async work), the design is wrong, not the limit.

Pitfall: Naming Salesforce Functions as an off platform compute option.
The tell: an architecture diagram or memo references "spin up a Function" for elastic compute triggered from Salesforce. This product was retired January 31, 2025. If this appears in your memo, it's either stale institutional memory or a copy pasted old diagram.
Fix: Name the actual need (elastic compute reachable from Salesforce) and solve it with infrastructure you stand up and connect via REST, Platform Events, or CDC, not with a retired product.

Pitfall: Building a per record callout integration where an event stream would fit.
The tell: an off platform service makes a synchronous REST callout for every single record change, and the integration starts failing intermittently once volume grows, because it's now competing for the 100 callout, 120 second cumulative timeout ceiling alongside everything else running in that transaction.
Fix: If the off platform system needs to react to changes rather than drive them, prefer Platform Events or Change Data Capture. The event stream decouples volume growth from the synchronous callout ceiling.

Pitfall: Pinning an integration to an old API version without checking the retirement calendar.
The tell: an integration was written against whatever API version was current at the time and nobody has revisited it since. It's quietly sitting on a version in the 31.0, 40.0 range, unaware that range is deprecated in Summer '27 and fully retired by roughly June 1, 2028.
Fix: Any integration touching the REST or SOAP API states its pinned version explicitly in the memo and checks it against 41.0 as the floor. Put a calendar reminder ahead of Summer '27 for anything still on SOAP login.

Pitfall: Choosing "build outside" purely because the team prefers a different language.
The tell: the axis scoring is thin, but the memo's actual driving force is "the team is more comfortable in language." Team comfort is real and worth naming, but it is not one of the three axes, and dressing it up as a limits or grain argument makes the memo dishonest to the next reader.
Fix: If team familiarity is genuinely the deciding factor, name it explicitly as its own line, separate from the axis scoring, so a future reader can tell the difference between "the architecture demanded this" and "the team preferred this."

Pitfall: Writing the memo after the code, not before.
The tell: the placement memo shows up as documentation of a decision that was already implemented, with the axis scoring reverse engineered to justify what got built.
Fix: The whole value of this exercise is forcing the decision before the first line of code. A memo written after the fact is a rationalization, not a decision record.

Terms used.
Grain, the shape of the work being placed: record centric and human paced (fits Salesforce) versus heavy compute, high throughput streaming, low latency public traffic, or large unstructured data (does not fit).
Governor limit ceiling, the fixed, non adjustable per transaction resource budget (SOQL queries, DML rows, CPU time, callouts, etc.) that bounds what any single Salesforce transaction can do; an architectural constraint, not a request based quota.
Version pinned metadata, the property that each Apex class, trigger, or LWC bundle declares its own API version, so a behavior change tied to a new platform version only takes effect for a component once that component's declared version is bumped.
External Services, a declarative mechanism for registering an externally hosted API's schema inside Salesforce so Flow Builder or Apex can invoke it as a native feeling action, without hand writing callout plumbing.
External Objects, objects that surface data physically stored in another system inside Salesforce's UI and reports as if native, fetched live rather than copied in, via a connector framework built for this purpose.
Platform Events, a custom, developer defined event stream that Salesforce publishes on, which off platform (or on platform) subscribers can consume asynchronously instead of being polled or called synchronously.
Change Data Capture (CDC), an automatic change notification stream for standard and custom objects, publishing an event whenever a tracked record changes, without requiring a custom event definition.
API version floor, the minimum REST/SOAP API version an integration should target to avoid relying on versions that are already retired or scheduled for retirement.
Salesforce Functions, a retired (as of January 31, 2025) product that offered elastic, Salesforce managed off platform compute; not an available option for new designs.
Placement decision, the architect level call of whether a feature lives entirely on platform (extend), entirely off platform (build outside), or is split between the two (integrate), driven by the grain, limits/cost, and ownership/cadence axes.

Going deeper.

Read: The Apex Developer Guide's governor limits page and the Large Data Volumes best practices documentation are the two references worth rereading with an architecture hat on rather than a coding hat, they were both cited across this guide (L05, L06) and this lesson is where their numbers turn into placement decisions rather than coding constraints.

Read: Salesforce's own release notes and developer blog for each seasonal release are the only reliable way to track the retirement calendar going forward, deprecation and retirement dates move, and a study guide is a snapshot, not a subscription. Before relying on any version floor number from this lesson in a real design, verify it against the current release notes.

Practice, the exercise this lesson is built around: Take a feature you've actually built, or one you're currently deciding how to build, and write the full placement memo above. Do not skip the "Rejected Alternative" section. For whichever placement you chose, name the alternative you didn't pick, and then answer honestly: at what threshold, what transaction volume, what latency requirement, what admin ownership need, would that rejected alternative have been the right call instead? If you can't name a threshold, you haven't actually tested your decision against the axes; you've just described what you already felt like building.

Bridge to the whole guide: L01 through L09 taught you what the platform is and how to work within it, the runtime, the schema, the automation tools, Apex, the limits, the queries, the security model, the UI layer, and the release pipeline. This lesson is the one where none of that is a given. Every fact from the earlier lessons becomes an input to a single judgment call: does this belong here at all? That question, asked honestly and answered in writing before the first line of code, is what separates an engineer who knows the platform from an architect who knows when not to use it.


Part 15. Debug.

Salesforce Platform Development: Debugging at Staff Level.
Diagnosing failures inside a runtime you don't control, where the record count that breaks it is always bigger than your sandbox, why the platform's own error messages point at the wrong culprit, and when to stop debugging and go redesign the schema instead.

Grounding in the route up: the shared multi tenant runtime and per component API versioning (rung 1), relationship driven schema (rung 2), the Flow/Apex boundary sharing one transaction budget (rung 3), the trigger handler pattern and bulk execution context (rung 4), governor limits (rung 5), SOQL selectivity (rung 6), the security model and the API 67.0 user mode shift (rung 7), LWC and inherited legacy UI (rung 8), and source tracked deployment (rung 9).

Debugging here has one property that makes it unlike debugging a normal service: the platform runs your code inside other people's automation, on a data volume your sandbox has never seen, under a resource budget you cannot raise. A bug that is invisible in a fifteen record sandbox test is not "probably fine", it is untested. Most of what makes Salesforce debugging hard is not the Apex itself; it's that the failure surface includes declarative automation you didn't write, a security mode that changed based on which API version a class happens to declare, and an optimizer decision (index vs. table scan) that flips only once the object crosses a row count threshold nobody set up in a dev org.

How this layer fails.

A working taxonomy, because naming the failure narrows the hunt immediately:
The bulk only failure. Code that works perfectly for one record throws or a similar governor exception the moment it runs against 200. The bug was there from the first line, a query or DML statement inside a loop, but nothing in a manual UI test could ever have found it, because a UI save never sends more than one record.
The invisible cascade failure. A single record save quietly fires a trigger, two record triggered Flows, a roll up summary recalculation, and a validation rule, all in the same transaction, all sharing the same 100 query budget. The exception blames whichever consumer happened to cross the line last, usually not the actual offender, because the budget is transaction scoped, not component scoped.
The version pin surprise. A class that has run unchanged for years starts behaving differently after someone bumps its API version during a routine deploy. At API 67.0 this is not hypothetical: a class with no sharing keyword now defaults to, and Database operations without an explicit mode now enforce the running user's field level security. The code didn't change. The meaning of the same code changed.
The silent strip failure. A query returns fewer fields, or fewer rows, than expected, not an exception, just quietly incomplete data, because the running user lacks field level security or record access and user mode enforcement stripped or filtered rather than throwing. This is the hardest class to notice because nothing fails; a report just looks wrong.
The production only table scan. A query that returns instantly in every sandbox times out in production, because the filter is non selective and the object only has enough rows in production to force a full table scan. Sandbox data is always too small to expose this.
The order of execution race. Two automations on the same object, a trigger and a Flow, or two Flows, depend on each other's side effects but fire in an order nobody guaranteed. It works after a metadata deploy that happened to preserve ordering, and breaks after the next one that didn't.
The async context surprise. Code tested synchronously works; the same logic wrapped in, Queueable, or Batch behaves differently, because async contexts get their own (higher, but different) limits, run under a different user context in some cases, and cannot always see uncommitted state from the calling transaction.
The coverage without assertion pass. A deploy succeeds because the org is at 75% coverage, but the tests that provide that coverage never assert on outcomes, they just execute the code path without checking it did the right thing. The gate passed; nothing was actually verified.
The declarative automation blind spot. A developer debugging Apex never thinks to check whether a Flow, a Workflow Rule still limping along from before its 2025 end of support, or a validation rule is the actual source of the wrong value, because none of those show up when you're staring at a class.

The triage sequence, the first fifteen minutes.

Order matters: each step either localizes the fault or eliminates a whole category, cheapest and most decisive first.
Read the exact error, then distrust its attribution. A governor limit exception names the resource that was exhausted (SOQL queries, CPU time, heap) but almost never names the actual offender, because the budget is shared across every trigger, Flow, and roll up in the transaction. Note the resource and the count, then move on, don't start editing the class the stack trace happens to point at.
Ask what actually fired. Before touching code, list everything that runs on this object for this operation: the trigger, every active record triggered Flow, any surviving Workflow Rule, validation rules, roll up summary recalculation, and assignment/escalation rules. Salesforce debug logs show this if you turn on the right log categories; the Setup Audit Trail shows what changed recently. Most "Apex bugs" are actually a Flow someone added last sprint.
Reproduce at the real batch size, not one record. If the report came from a data load, an API integration, or any bulk path, test with 200 records, not one. A huge fraction of governor limit and DML row bugs simply do not exist at n=1, the bug is genuinely absent in a single record test, not merely hidden.
Check who is running it and what API version the failing class declares. Because behavior is version pinned per component, and because API 67.0 made Apex enforce the running user's object/field/record access by default, the same code can behave differently for a system administrator profile versus a standard user, and differently before and after a version bump with no other code change. Reproduce as the reporting user, not as yourself with admin rights.
Separate "wrong data" from "an exception was thrown." An exception localizes fast, you have a stack trace and a line number. Wrong but silent data (missing fields, missing rows, a stale value) is the harder case and usually means the security layer stripped something or a cache (Lightning Data Service, ) is serving an old value. Don't debug these the same way.
Only then open the actual code. By this point you know whether you're chasing a shared budget exhaustion, a security mode change, a selectivity problem, or a plain logic bug, and which specific automation or class to open. Opening the code first, before this sequence, is how people spend an afternoon fixing the wrong trigger.

Localizing the fault, cutting the search space.
Bisect by record count. Run the operation at 1 record, then 200. If it only fails at 200, the bug is a non bulkified SOQL/DML call inside a loop, rung 4/5 territory, and you don't need to read further than "is there a query or DML statement between the for and its closing brace."
Bisect by disabling automations one at a time. Most well built orgs have a bypass mechanism (a custom setting, permission set, or hierarchy custom setting checked at the top of triggers and Flow entry conditions) for exactly this reason. Toggle each automation off in isolation against a sandbox copy until the symptom disappears, the last one you disabled is your culprit, and you've ruled out everything else without reading their logic.
Bisect by running user. Reproduce as the profile that reported the bug, then as a system administrator. If it only breaks under the restricted profile, you're in the security layer (object/field permission, sharing, or the v67 user mode default), not in the business logic, which is identical for both users.
Bisect sync versus async. If a, Queueable, or Batch wrapper behaves differently from the same logic called synchronously, the fault is in what changes across that boundary: a different limit ceiling, loss of visibility into uncommitted data from the calling transaction, or (for Batch) a different execution user or Database.Stateful scoping. Isolate the wrapped logic and call it directly to confirm the core logic is sound before suspecting the async plumbing.
Bisect selectivity with the Query Plan tool, not guesswork. For a slow or timing out query, run it through the Developer Console's Query Plan against a full size (or production) org and read whether it chose an index or a table scan, and at what estimated cardinality. Don't tune a WHERE clause by trial and error against a sandbox that will never show you the scan.
Bisect an order of execution race by pinning order. If two automations on the same object seem to race, temporarily force strict ordering, run one synchronously, defer the other, or merge both into one handler for the test, and see if the symptom becomes deterministic. If it does, you've confirmed an ordering dependency that the platform never promised you, and the fix is to remove the dependency, not to hope the deploy order stays lucky.

The hard bugs.

The ones that eat real time, and the move that actually corners each one.
The recursive trigger cascade that only appears in bulk data loads. A trigger updates a related record; that update fires another trigger (or a Flow) on the related object, which updates back, and at low volume the loop terminates inside the limit budget, but a 200 record load with cross references multiplies the query count past the ceiling. It reads as correct because a manual test with two records never hits the wall. Corner it by logging (or asserting in a test) the query/DML count consumed per record processed at increasing batch sizes, if it's not roughly flat, something is scaling with N instead of being bulkified, and that's your leak.
The class that silently returns fewer rows after an API version bump, for one profile only. Nothing throws. A report or a component just shows less data than before, and it reproduces for some users and not others. This is the v67 user mode default doing exactly what it's supposed to for a profile that genuinely lacks field or object access, except nobody expected a version bump to be the trigger. Corner it by diffing the class's declared API version against its last known good version, and testing the exact same query with against the affected profile explicitly, rather than as an admin.
The full table scan that only exists in production. The query is filtered, looks selective, passes every sandbox test instantly, and times out in production once the object crosses roughly a million rows. The filter field isn't indexed, or the operator (, a leading wildcard, a non deterministic formula) defeated the index that does exist. Corner it with the Query Plan tool against a production scale org, never by staring at the SOQL, and treat the fix as a schema/indexing decision, not a query tuning one.
Mixed context DML in the same transaction. An operation touches a setup object (e.g., a User or permission related record) and a non setup object in the same transaction and throws a mixed DML error, but only on the specific save path that happens to combine both, most paths through the org never touch a setup object at all, so this is invisible until the one workflow that does. Corner it by tracing which object types are written in the failing transaction and separating the setup object DML into its own asynchronous context (a call, for instance), which runs outside the calling transaction's mixed context restriction.
The Flow and trigger order dependency nobody documented. A Flow assumes a trigger has already run and set a field; the trigger assumes the Flow already ran. It's worked for months because deployment happened to preserve execution order, and it breaks the day someone reorders record triggered Flows in Setup or adds a new one that now runs first. Corner it by pinning order explicitly in a test (force each sequence) rather than trusting whatever order the UI shows today, and treat "this depends on Flow before trigger" as a design defect to remove, not a fact to defend.

False trails.

Symptoms that reliably send people at the wrong cause.
"The stack trace names this class, so this class is the bug." Governor exceptions report which operation crossed the ceiling, not which consumer caused it. In a transaction with a trigger, three Flows, and a roll up, the exhaustion is almost always cumulative, and the named class may simply be the unlucky one that made the final call.
"It passed in sandbox, so it's fine." Sandboxes routinely have a tiny fraction of production's row count, and several of the worst bug classes here, table scans, bulk only governor exceptions, mixed DML in rare paths, are structurally invisible below a certain scale or combination. Passing sandbox tests is necessary, not sufficient.
"Coverage is above 75%, so it's tested." Coverage counts lines executed, not outcomes verified. A test that calls a method with no assertions inflates coverage and catches nothing. If a "well tested" area keeps producing surprises, check whether the tests that cover it actually assert anything.
"I'm an admin and it worked for me, so the permissions are fine." Testing as a system administrator profile bypasses the entire object, field, and sharing layer that a standard user is subject to, and bypasses the v67 user mode enforcement path almost by definition. A bug reported by a standard user has to be reproduced as that user, not confirmed away as an admin.
"The field is null, so the data is missing." Under user mode enforcement, a field the running user cannot see can come back null or simply absent rather than throwing, indistinguishable from the data genuinely being empty unless you check field level security for that profile directly.
"It's intermittent, so it's probably a platform glitch." Intermittent Salesforce failures are usually one of: an order of execution race between automations, an async job racing the calling transaction's commit, or a governor budget that's sometimes shared with a concurrent process and sometimes not. "Intermittent" here almost always means a real, findable dependency you haven't pinned yet, not noise to wait out.
"The deploy failed at 74% coverage, so I just need one more assertion free test." Chasing the coverage number instead of writing a real bulk test for the failing trigger gets you past the gate and directly into the next bulk only production incident. The gate is a proxy for "someone tested this at scale," not the goal itself.

When to stop debugging.

Most bugs here resolve with the sequence above. Two situations call for stopping and re scoping instead of continuing to dig:

Stop when the fix is a schema or architecture decision, not a code fix. A confirmed full table scan on a multi million row object, a relationship modeled as lookup where cascading business rules actually require master detail, or a workload that structurally needs more compute or lower latency than a per transaction governor budget can ever provide, none of these are solved by a cleverer query or a smarter trigger. Continuing to "debug" a selectivity problem by rewriting the WHERE clause five more ways burns time a rung 2 schema change or a rung 10 off platform decision would have settled outright. Recognize the pattern, the same symptom keeps returning after each fix, as the signal to escalate to a design conversation, not another patch.

Stop chasing headroom you haven't actually hit. Governor limits are hard ceilings, but they are design inputs, not a scoreboard to optimize against for its own sake. If a transaction comfortably uses 40 of its 100 synchronous SOQL queries at realistic peak volume, further squeezing query counts "to be safe" trades engineering time for margin nobody asked for. Spend that effort on the thing that's actually broken, and revisit headroom only when volume projections say you'll need it.

Escalate rather than keep debugging when the limit itself is the obstacle. Per transaction governor limits are not adjustable by support, no amount of debugging produces a case where they'll be raised. If the honest conclusion is "this design needs more than one transaction's budget can ever give it," the next step is restructuring into Batch/async chunks or moving the workload off platform (rung 10), not further investigation of the current transaction.

See also.
Concepts, the route up, the ten rung ladder whose failures this playbook diagnoses.
Rubric, self assess where you sit on each rung.
L04, Apex, Triggers, and the Trigger Handler Pattern, the bulk execution context behind the bulk only failure class.
L05, Governor Limits as the Defining Constraint, the shared per transaction budget behind the invisible cascade and mixed context bugs.
L06, SOQL, SOSL, and Query Selectivity at Volume, the Query Plan tool and the index thresholds behind the production only table scan.
L07, The Security Model and the v67 User Mode Shift, the enforcement change behind the silent strip and version pin surprise classes.
L09, Release Engineering, Packaging, and Data Migration, the coverage gate this playbook warns not to treat as sufficient testing.


Part 16. Tools.

Salesforce Platform Development: Tools.
The instrument panel for building on Salesforce day to day, the CLI that moves metadata, the consoles that show you what the runtime actually did, and the query tools that tell you whether your SOQL will survive contact with a million row org. The tutorials teach you to open each one; this teaches you which one answers your specific question right now, the one move that earns its keep, and the blind spot that will burn you if you trust it past where it can see.

Salesforce development is unusual because you are never fully in control of the runtime, you're a tenant inside someone else's server, and most of your tools exist to answer one recurring question: what is actually happening inside the box I can't open? Every tool below is a different window into that box. Learn which window shows which room.

The toolbox at a glance.

Core tools, deeply.

The sf CLI.

What it is. The command line interface for everything that touches metadata: authenticating to orgs, retrieving and deploying source, spinning up scratch orgs, running Apex tests, and executing anonymous Apex from a script. It replaced the older sfdx CLI (deprecated, in maintenance mode since mid 2023), and it ships weekly updates.

How you actually use it. As the backbone of the local dev loop, not a deploy day only tool. You authenticate once, then the day to day rhythm is: edit source in your IDE becomes retrieve/deploy against a scratch org or sandbox becomes run the Apex test class that covers your change becomes repeat. The CLI is also how you read org state without opening a browser tab, org info, deployed component status, and (new as of the Summer '26 CLI) access tokens are deliberately not printed by default in / output; you have to ask for them explicitly. That's a security default, not a missing feature, treat a script that tries to scrape a token from the default output as broken by design, not by bug.

Power move. Drive your whole deploy pipeline, retrieve, deploy, run tests, from the CLI in CI, not by hand from a laptop. Source tracked development means your repo is the source of truth and the CLI is the only thing that's allowed to push it, which is what makes a deploy reproducible instead of "whatever was clicked in Setup that day."

Blind spot. The CLI tells you whether a deploy succeeded, not whether the thing you deployed does what you meant. A deploy can pass cleanly, valid metadata, sufficient coverage, while quietly changing behavior for reasons unrelated to your diff, most notably an API version bump silently flipping a class from system mode to user mode. The CLI has no concept of "did this deploy change what data the running user can see." That's a code review and testing question, not a CLI question.

The Setup UI (Object Manager, Flow Builder, Permission Sets).

What it is. The point and click admin console, the same surface an admin uses, and the ground truth for what an org's declarative configuration actually is right now.

How you actually use it. As the fastest way to confirm what's really configured, independent of what a metadata file on disk claims. Source files can drift from the org (someone clicked a change directly in production, a merge conflict silently dropped a field), so when behavior in an org doesn't match what you expect from the repo, the UI is where you go to see ground truth, open the object, the flow, the permission set, and read it as it exists in that org right now, not as your local checkout says it should be.

Power move. Use it to explore an unfamiliar org before you touch it. Walking Object Manager for the objects involved in a change, their fields, their relationships, the flows and validation rules already attached, before writing a line of Apex tells you what's already handling a case declaratively, so you don't duplicate logic in code that a Flow already owns.

Blind spot. The UI shows you the current state, not how it got there or what depends on it. It will happily let you delete a field with no warning about the seventeen Flows, Apex classes, and reports that reference it, dependency awareness in the UI is partial at best. Treat a change made through Setup as invisible to your source tracked repo until you retrieve it; the UI and your git history are two different sources of truth that only agree when you deliberately sync them.

Debug logs and log levels.

What it is. The per transaction trace of everything that ran, SOQL issued, DML performed, governor limit usage at each checkpoint, exceptions thrown, captured at a log level you configure per user or per trace flag.

How you actually use it. As the only reliable way to answer "why did this transaction fail, and how close was it to a limit before it did?" Governor limits fail with a runtime exception that names the limit, but the debug log is where you see the trajectory, how many SOQL queries had already run, how many DML rows were already queued, whether a trigger fired recursively and multiplied a call count you thought was bounded. You read it top to bottom looking for the LIMIT USAGE markers and the point right before the exception, because that's where the actual mistake is, not necessarily where the exception surfaces.

Power move. Set the log level narrowly (the specific user or the specific automated process) rather than broadly. A debug log at maximum verbosity across a busy org is enormous and gets truncated before you find the line you need; a scoped trace flag on the one user or one integration you're diagnosing gives you a log you can actually read start to finish.

Blind spot. Logs are per transaction and reactive, they tell you what happened after you've reproduced the failure, and they say nothing about a class compiled at a different API version behaving differently than you expect. A log won't flag "this class defaults to now because it's pinned to API 67.0 and it wasn't before", it will just show you fewer rows returned than you expected, and you have to already know to check the version pin to connect the two.

The Query Plan tool.

What it is. A Developer Console feature that shows whether a given SOQL query will use an index or fall back to a full table scan, based on the standard and custom index selectivity thresholds the platform enforces.

How you actually use it. Before you ship any query against an object that will grow past a trivial size, not after a customer reports a timeout. You paste the query, and it tells you the query plan the optimizer will actually pick, whether your filter is selective enough to use an index (roughly under 30% of the first million records for a standard index, tighter for custom indexes) or whether it's about to scan the whole table. A query that's instant in a sandbox with a thousand records and painfully slow in production with five million is almost always this exact problem, invisible until you deliberately check it.

Power move. Run it against a realistic data volume, not your dev sandbox's toy dataset. Selectivity thresholds are percentage based, so a filter that looks selective against a thousand rows can be non selective against five million, the tool only tells you the truth if you feed it a query plan built on data that resembles production.

Blind spot. It evaluates one query in isolation. It has no opinion on whether that query, called 200 times in a loop inside a trigger processing a bulk update, is about to blow the per transaction SOQL query limit regardless of how well indexed it is. Selectivity and bulkification are two separate problems, and this tool only diagnoses the first one.

VS Code with the Salesforce Extension Pack.

What it is. The standard local IDE setup, syntax highlighting, Apex/LWC language support, inline deploy on save against a connected org, and integrated debug log viewing.

How you actually use it. As the place where source tracked development actually lives day to day: you edit, the extension deploys the changed component to your scratch org or sandbox, and you see errors inline before you've even run a test. It's also where you navigate, jump to a field's definition, see where a class is referenced, which matters enormously on a platform where the "source" of a behavior might be a Flow, a validation rule, or an Apex trigger, and you need to rule two of the three out fast.

Power move. Let it manage the API version per component through the project's source format metadata rather than hand editing version numbers. Since behavior changes (like the v67 user mode default) are version pinned per component, the IDE workflow of "author against a known, deliberate version" is what keeps you from accidentally shipping a security behavior change disguised as an unrelated edit.

Blind spot. It knows your local source tree; it does not know what's live in the target org beyond what you've explicitly retrieved. Editing a file locally tells you nothing about whether someone else changed the same component directly in the org since your last retrieve, deploy conflicts on a shared sandbox are a source of truth problem the editor can't see coming.

The Apex test runner.

What it is. The command (and its Developer Console / IDE equivalents) that executes your test classes and reports pass/fail plus code coverage, the number that gates whether a deploy to production is even allowed.

How you actually use it. As a gate, not a chore. Production deploys require 75% aggregate Apex coverage and at least one covered line in every trigger, so the test runner is the tool that stands between "I think this works" and "this is allowed to ship." Beyond the gate, it's your fastest regression signal: run the specific test class touching your change before you run the whole suite, because the full org test run on anything nontrivial is slow enough that you don't want it in your inner loop.

Power move. Write tests that assert on governor limit relevant behavior, bulk inserts of 200 records, not one, because a test that only exercises a single record will pass cleanly on code that fails the instant it meets a real bulk operation. Coverage percentage says nothing about whether your test actually exercised the bulk path; only the assertions you write do that.

Blind spot. Coverage is a quantity metric, not a quality one. A test with no assertions that merely calls a method still counts toward the 75%, it proves the code executed without throwing, not that it did the right thing. High coverage and a broken feature coexist constantly; treat the number as a deploy gate, never as evidence of correctness.

Scratch orgs and sandboxes.

What it is. Disposable or long lived non production org instances, scratch orgs defined by a config file and spun up fresh from source, sandboxes copied (fully or partially) from production, where you develop and test without touching real data or real limits.

How you actually use it. As the place you deliberately try to break things. A scratch org built from your source tracked metadata is cheap to discard and rebuild, which makes it the right place to test destructive changes, data volume edge cases, or a feature end to end before it ever gets near a code review. Sandboxes matter separately because some behavior, governor limits at realistic scale, integration with other connected systems, release preview behavior ahead of the next platform release, only shows up somewhere that isn't a throwaway scratch org.

Power move. Test against a preview sandbox instance in the run up to a new release (Winter '27's preview window opens in late August 2026, per the standard cadence), specifically to catch a version pinned behavior change, like a class quietly inheriting a new API version's defaults, before it surfaces in production on release weekend.

Blind spot. A scratch org's data is synthetic and its volume is small by default, so it will not reproduce a selectivity or governor limit problem that only appears at real scale. "It works in my scratch org" is evidence about correctness, not about survivability under load, those are different questions, and only one of them is answerable in a small disposable environment.

Setup Audit Trail and field history.

What it is. The built in log of configuration changes made in Setup, who changed what, and when, plus, separately, field level history tracking for actual record data changes.

How you actually use it. As the tool for "this used to work, what changed?" When a Flow that's been stable for months suddenly behaves differently, or a permission set someone edited last week is now the reason a user can't see a record, the audit trail is where you go to find the event, not just the current state. It's the only tool in this list that answers a "when" question about configuration rather than a "what is it now" question.

Power move. Check it before you assume the bug is in your code. A surprising number of "the Apex is broken" investigations turn out to be "someone changed a validation rule or a permission set three days ago," and the audit trail finds that in thirty seconds where reading code finds it never.

Blind spot. It only covers what's tracked, and retention is limited, it does not go back indefinitely, and it doesn't capture every category of change with the same granularity. Treat it as a strong first check, not a guarantee; if the change is old enough or the record type isn't tracked, the trail has already gone cold.

Choosing under pressure.

The wrong first tool costs you the first twenty minutes of an incident. Match the tool to the symptom:
"A record is missing fields the user swears they should see." Don't start with the Apex. Check whether the component is compiled at API 67.0 or later, then check whether it declares / explicitly, a version bump that silently defaulted the class into user mode enforcement is now the single most common cause of "fewer rows than expected," and it will not throw an exception to tell you.
"A transaction just threw a governor limit exception." Debug log first, read top to bottom for the LIMIT USAGE trail, and look specifically for a loop issuing SOQL or DML inside it, that's the overwhelming majority of limit failures, and the log will show you the count climbing before it breaks.
"This query is fast in my sandbox and times out in production." Query Plan tool, run against production realistic volume assumptions, not your test data. This is a selectivity problem almost every time, and the fix is an index or a tighter filter, not more code.
"It worked yesterday, nobody touched the Apex." Setup Audit Trail before anything else. Declarative changes, a Flow, a permission set, a validation rule, cause the majority of "nothing changed but it's broken" reports, and they're invisible to a code diff.
"A deploy to production failed on coverage." Run the Apex test runner locally first to see the actual percentage and which classes are under it, rather than guessing from the CI error text, the local run gives you the per class breakdown the pipeline summary often truncates.

Setup that pays rent.

The staff level move is that the incident is not the time to figure out which API version your classes run at. Everything below is decided and configured before you need it:
Know the API version pinned on every Apex class and LWC bundle, and bump it deliberately, one class at a time, with tests re run after each bump. Since the v67 user mode default is a per component, version pinned change, a blanket "bump everything to the latest API version" pass is a security and behavior change wearing a routine maintenance disguise. Bump, test, confirm the coverage and the row counts didn't shift, then move to the next class.
Wire the Apex test runner into CI as a blocking gate, with bulk data assertions in the tests that matter. A coverage gate that only checks the percentage, not what the tests assert, will let a broken bulk path through as easily as a correct one.
Keep a preview sandbox current with the upcoming release, and put it in the calendar ahead of each release's preview window open date, so version behavior surprises show up in a sandbox with time to fix them, not in production on release weekend.
Use explicitly in new SOQL rather than relying on class level sharing alone, since it's the direct replacement for the now non compiling and it reports every field level security violation instead of stopping at the first one, better information at the moment you actually need it.
Retrieve before you assume your local source matches the org. On any org where more than one person (or a running automation) can make declarative changes through Setup, a stale local checkout is a standing source of "why did my deploy just overwrite someone's config change" incidents. Retrieve first, diff, then deploy.

See also.
Salesforce Platform Development, the full course, the ten lesson ladder this instrument panel supports
L05, Governor Limits as the Defining Constraint, the budget the debug log and Query Plan tool are both measuring against
L06, SOQL, SOSL, and Query Selectivity at Volume, the selectivity thresholds the Query Plan tool evaluates
L07, The Security Model and the v67 User Mode Shift, the version pinned behavior change behind most of this file's "check the API version first" advice
L09, Release Engineering, Packaging, and Data Migration, the sf CLI and source tracked deploy pipeline in full
Concepts Dictionary Rubric


Part 17. Dictionary.

Dictionary, Salesforce Platform Development.
Every term you'll meet across this guide, defined plainly. Alphabetical within each group.

The Platform Itself.

Org (Organization), A single, isolated instance of Salesforce: one database, one set of users, one set of metadata (custom objects, code, configuration). Your company's org is walled off from every other customer's org even though you're all running on the same physical infrastructure. Everything else in this dictionary lives inside an org.

Multi tenancy, The architectural fact that thousands of orgs share the same physical database tables, application servers, and code path. Salesforce doesn't spin up a separate database per customer; instead every custom field you create becomes a row in a shared, generic "extra columns" table under the hood, and the platform's query optimizer and governor limits exist specifically to keep one tenant's runaway code from degrading service for everyone else.

Metadata driven runtime, The platform doesn't compile your object definitions, page layouts, or Flow logic into a fixed binary the way a traditional app is compiled. Instead, almost everything is metadata (declarative configuration) that the platform's engine reads and interprets live. This is why you can add a custom field in Setup and see it appear immediately with no deploy, you're not shipping code, you're writing configuration the runtime already knows how to execute.

API version pinning, Every deployable component (an Apex class, a Flow, an LWC bundle) declares which release's API version it targets, independent of what release the org itself is currently running. A class written against API 60.0 keeps behaving like API 60.0 forever, even after the org upgrades to Summer '26, unless a developer deliberately bumps the number in that component's metadata. This is the platform's mechanism for shipping breaking changes without breaking anyone's existing code, see Term "User mode" below for the biggest recent example.

Seasonal release (Spring / Summer / Winter), Salesforce ships three major platform upgrades a year, confusingly named for the season they land in (Spring, Summer, Winter), each bumping the org to a new API version and rolling out to production in a series of weekend maintenance windows. Sandboxes get a preview of the next release weeks before production does, so you can test upgrade impact before it's forced on you.

Setup, The gear icon administrative console where you configure almost everything non code: objects, fields, page layouts, users, profiles, Flows, security settings. It's the primary surface for declarative (point and click) configuration, as opposed to the Developer Console or an IDE, which is where you write Apex and LWC code.

Data Model.

Standard object, An object Salesforce ships out of the box with a fixed, unprefixed API name, Account, Contact, Opportunity, Case. You can add custom fields to these, but you cannot rename the object or delete the ones Salesforce depends on for its own features.

Custom object ( c), An object you define yourself. Its API name always ends in c (e.g., Invoice c) so the platform's generic query and metadata engines can tell at a glance that it's tenant created rather than platform provided.

Relationship field ( r), The name you use in a query to traverse a relationship rather than read a raw ID. If Invoice c has a lookup field Account c pointing at Account, the relationship name for querying related Account fields is conventionally Account r (e.g., ). The c suffix names the storage column; the r suffix names the traversal path.

Lookup relationship, A loose link between two objects: a field on the child record stores the parent's ID, but the two records' lifecycles are independent. Deleting the parent does not delete the child by default. Think of it like writing a colleague's employee ID on a form, the link exists, but erasing the colleague from the company directory doesn't shred your form.

Master detail relationship, A tight, ownership style link: the detail (child) record's security and existence depend on the master. Delete the master and its detail records go with it (unless recycle bin recovery applies); the detail record also inherits the master's sharing settings and can't be independently owned. Think of it like a book's chapters, delete the book, the chapters have nowhere to exist.

Roll up summary field, A field on a master object that automatically aggregates (SUM, COUNT, MIN, MAX) values from its detail records. Only possible across a master detail relationship, because the platform needs the tight dependency to know when to recalculate. Example: an Account's "Total Opportunity Value" field that sums all child Opportunities.

Junction object, A custom object with two master detail relationships, used to model a many to many relationship between two other objects. Neither of the two "outer" objects can directly have many to many links with each other, so you insert a junction object in the middle, each row of which represents one pairing.

Record type, A way to give different subsets of users a different picklist value set and page layout for records on the same object. Example: Case records for "Billing Support" vs. "Technical Support" might share the Case object but show different fields and different status options depending on record type.

Page layout, The classic, admin configured arrangement of fields, related lists, and buttons a user sees on a record's detail/edit page. Distinct from Dynamic Forms (below), which layers conditional, field level control on top of or instead of a static layout.

Dynamic Forms, A newer layout mechanism that lets you place individual fields (rather than whole layout sections) onto a Lightning record page, with visibility rules per field. It decouples field placement from the traditional page layout editor and allows conditional show/hide logic without Apex.

Validation rule, A declarative, formula based check that blocks a save if a condition is true, showing a custom error message. No code, you write a formula that evaluates to true/false against the record being saved.

Formula field, A read only field whose value is computed on the fly from a formula referencing other fields, rather than stored. Recalculates every time it's displayed or queried; it's derived data, not stored data.

Record ID (15 vs. 18 character), Every record's unique identifier. The 15 character form is case sensitive and is what you see in the browser URL. The 18 character form appends three characters that encode a checksum of the case of each character in the first 15, making it case insensitive, this is the form the API and formulas generally use so that case mangling elsewhere (e.g., a spreadsheet auto capitalizing text) doesn't silently corrupt a lookup.

Declarative Automation.

Flow Builder, The current, actively developed point and click tool for building automation and guided processes on the platform. As of the end of 2025 it is the only supported destination for new declarative automation work (see Workflow Rule and Process Builder below).

Record triggered Flow, A Flow that runs automatically when a record is created, updated, or deleted, without any user interaction, the declarative equivalent of an Apex trigger.

Screen Flow, A Flow that presents an interactive, multi step UI to a user (a wizard), collecting input and taking action based on it, rather than running silently in the background.

Workflow Rule (end of support), An older, simpler declarative automation tool (immediate or time based field updates, email alerts, outbound messages) that reached end of support on December 31, 2025. Existing Workflow Rules keep running, but Salesforce will not fix bugs in them or add new capability.

Process Builder (end of support), A more capable declarative automation tool than Workflow Rules that sat between Workflow Rules and Flow in the product's history; it also reached end of support December 31, 2025 alongside Workflow Rules. Both are being succeeded entirely by Flow Builder.

Migrate to Flow, A tool available in Setup that helps convert existing Workflow Rules and Process Builder processes into equivalent Flows, easing the move off the now unsupported tools.

Apex and Triggers.

Apex, Salesforce's proprietary, strongly typed, Java like programming language that runs on the platform's servers (not in the browser). It's used for logic too complex for declarative tools: multi object transactions, callouts to external systems, complex branching business rules.

Apex trigger, A piece of Apex code bound to a specific object and a specific set of database events (before insert, after update, etc.) that runs automatically whenever those events occur. Triggers always run in system mode and cannot declare a sharing keyword, a fact that matters a lot once you understand user mode, below.

Trigger context variables (Trigger.new, Trigger.oldMap), Special variables available only inside a trigger that give you access to the records being processed. Trigger.new is the list of records after the change (or the new records being inserted); Trigger.oldMap is a map of record Id to the pre change version of each record, letting you compare old vs. new field values.

Before vs. after trigger context, Triggers can fire before the database write happens or after it. In a before context, you can modify fields on the in memory records directly and the change gets saved as part of the same operation, cheaply. In an after context, the records are already committed, so any further change requires a separate DML statement (an update).

Trigger handler pattern, A widely used community convention (not an official Salesforce feature) where each object has exactly one trigger, and that trigger immediately delegates to a separate Apex class ("handler") that contains the actual logic, organized by context (beforeInsert, afterUpdate, etc.). This avoids the common failure mode of an object accumulating multiple, order dependent triggers whose interactions become impossible to reason about.

Bulkification, Writing Apex (especially trigger logic) so it operates on a whole collection of records at once, one query, one DML statement covering all records in the batch, rather than looping and running a query or DML statement per record. Required because the platform can process up to 200 records per trigger invocation, and per record queries/DML would blow through governor limits almost immediately at that volume.

Governor Limits.

Governor limits, Hard, non negotiable ceilings the platform enforces on what a single transaction of code can do, number of queries, rows processed, CPU time, memory, and more. They exist because multi tenancy means one customer's runaway script could otherwise degrade the shared infrastructure for every other customer; you cannot get these limits raised by support, you can only write code that respects them.

SOQL query limit (100 sync / 200 async), The maximum number of SOQL query statements a single transaction may issue: 100 in a synchronous transaction, 200 in an asynchronous one (see Asynchronous limit context).

SOQL rows limit (50,000), The maximum total number of records a transaction may retrieve via SOQL across all its queries combined, regardless of sync or async.

DML statement limit (150), The maximum number of DML operations (insert, update, delete, upsert, etc. as individual statements) a single transaction may execute.

DML row limit (10,000), The maximum total number of records a transaction may create, modify, or delete via DML, across all its DML statements combined.

CPU time limit (10,000 ms sync / 60,000 ms async), The maximum accumulated CPU processing time a transaction may consume: 10 seconds synchronous, 60 seconds asynchronous. This measures actual CPU work, not wall clock time, so a transaction waiting on a slow callout isn't necessarily burning this budget the whole time it waits.

Heap limit (6 MB / 12 MB), The maximum amount of memory a transaction's variables and objects may occupy at once: 6 MB synchronous, 12 MB asynchronous. Loading very large collections of records into memory can hit this before it hits any row count limit.

Callout limit (100, 120 s cumulative), A transaction may make at most 100 callouts (HTTP requests to external systems), and the combined time spent waiting on all of them together may not exceed 120 seconds.

method, A way to mark an Apex method to run asynchronously, outside the current transaction, later and separately. Historically the simplest way to make a callout from a trigger context (which cannot make callouts directly) or to offload work that doesn't need to block the current transaction. Limited to 50 calls per transaction.

Queueable Apex, A more capable successor to for running work asynchronously: it accepts complex, non primitive parameters (an object, not just primitives), and one Queueable job can enqueue another, allowing simple job chaining. Limited to 50 jobs enqueued per synchronous transaction, but only 1 from within an already asynchronous context.

Batch Apex, An asynchronous framework purpose built for processing very large numbers of records (millions) by breaking the job into manageable chunks and processing each chunk in its own transaction, each with its own fresh set of governor limits. (Specific scope size and stateful behavior details aren't covered here, verify current specifics before relying on them.)

Scheduled Apex, Apex you register to run automatically at a specified time, on a recurring schedule (like a cron job). Despite running asynchronously (detached from any interactive user), it is governed by the synchronous limits, not the more generous asynchronous ones, an easy trap if you assume "async" always means "higher limits."

Asynchronous limit context, The general principle that code running outside the main, synchronous, user triggered transaction (Queueable, Batch, ) gets a separate, generally higher set of governor limits than code running synchronously in response to a user action or API call, with Scheduled Apex as the notable exception described above.

SOQL, SOSL, and Query Performance.

SOQL (Salesforce Object Query Language), The SQL like language for querying records from Salesforce objects. Structurally similar to SQL's SELECT statement but scoped to a single object's tree of relationships per query, and shaped throughout by the governor limits above.

SOSL (Salesforce Object Search Language), A full text search language that searches across multiple objects at once for a keyword match, the way a search bar works, rather than filtering one object by field conditions the way SOQL does. Limited to 20 SOSL queries per transaction.

Relationship query, A SOQL query that pulls fields from a related object in the same query, either walking "up" a lookup/master detail relationship (via the r name) or pulling "down" a list of child records via a subquery.

Query selectivity, How effectively a query's filter conditions narrow down the record set using an index, versus forcing the database to examine a large fraction of the table. A selective query hits a small, targeted slice of a large table; a non selective one forces broad scanning and gets slow (or gets outright blocked) as data volume grows.

Standard index threshold (30% / 15%), For fields the platform automatically indexes (like Id, Name, or Owner), a query is considered selective if its filter would return under roughly 30% of the first million records in the table, or under 15% beyond that first million, capped at a maximum of 1,000,000 targeted records regardless of percentage.

Custom index threshold (10% / 5%), For fields you've explicitly asked Salesforce to index (or that are marked Unique / External ID, which are auto indexed), the selectivity bar is stricter: roughly 10% of the first million records, 5% beyond that, capped at 333,333 targeted records.

External ID, A field flagged to hold a unique identifier from an external system (e.g., a legacy database's primary key), used to correlate records across systems during integration or data loads. Fields marked External ID are automatically indexed, which is what makes them viable filter/upsert match candidates at volume.

Full table scan, What happens when a query's filter isn't selective enough to use an index: the database walks every row in the object's table checking the condition, rather than jumping directly to matching rows. Slow and increasingly costly as record counts grow, and a common root cause of query timeout errors at high data volumes.

Query Plan tool, A feature in the Developer Console that shows you, before you run a query, whether the platform's optimizer intends to use an index or fall back to a full table scan, letting you diagnose selectivity problems before they show up as production timeouts.

Large data volumes (LDV), The general term for architecture and query patterns concerned with objects holding millions of records, where the ordinary defaults (default indexes, unfiltered list views, naive triggers) start to break down and deliberate indexing/query design becomes necessary.

Skinny table, A Salesforce maintained, narrower copy of a large table containing only a subset of frequently queried fields, used internally by the platform to speed up queries against very large objects. You request one from Salesforce; you don't create or manage it directly like a custom index.

Security Model.

Profile, The base level security assignment every user must have exactly one of. It controls default object, field, and system permissions, along with things like login hour and IP restrictions. Contrary to a plan Salesforce previously announced, permissions on profiles were not retired, that plan was officially cancelled in June 2026, and profiles remain a fully supported way to grant access.

Permission set, An additional, optional bundle of permissions you can layer on top of a user's profile, without changing the profile itself. Lets you grant a specific extra capability (say, access to one custom object) to a handful of users without needing a whole new profile.

Permission set group, A named bundle of multiple permission sets, assigned to a user as a single unit, so you can manage a role's full permission footprint as one assignable object instead of assigning each permission set individually.

Permission muting, A mechanism within a permission set group that lets you explicitly revoke ("mute") a specific permission that one of the group's member permission sets would otherwise grant, without having to remove that member set or restructure the group.

Field level security (FLS), Per field visibility and editability control: independent of whether a user can see a record at all, FLS controls whether they can see or edit a specific field on it. A user might be able to open a Contact record but have a Social Security Number field hidden by FLS.

Org wide defaults (OWD), The baseline, most restrictive sharing setting for each object, defining what a user can see for records they don't own and haven't otherwise been granted access to (Private, Public Read Only, Public Read/Write, etc.). Everything else in the sharing model, role hierarchy, sharing rules, only ever adds visibility on top of this baseline, never subtracts from it.

Role hierarchy, A tree of roles (typically mirroring management structure) where, by default, a user can see records owned by anyone below them in the hierarchy, in addition to whatever OWD grants everyone. Like a manager automatically being able to see their direct reports' work.

Sharing rule, A declarative rule that opens up additional record access beyond OWD and the role hierarchy, based on criteria (e.g., "share all Cases where Region = 'West' with the West Support group") or based on record ownership by a particular group/role.

Manual sharing, A one off share of a single record from one user to another (or to a group), done by hand rather than through a rule, like temporarily forwarding one specific document to a colleague who wouldn't otherwise see it.

Apex managed sharing, Programmatic sharing, done by inserting rows into a record's Share object from Apex code, used when the sharing logic is too dynamic or complex to express as a declarative sharing rule.

System mode, An execution mode in which Apex code runs with full access, ignoring the running user's object permissions, field level security, and sharing rules entirely, as if run by an all powerful system user. This used to be the default for most Apex; Apex triggers always run this way and cannot be changed.

User mode (default at API 67.0), The alternate execution mode in which Apex code's database operations enforce the running user's actual object permissions, field level security, and sharing rules, exactly as if that user had run the equivalent action through the UI. Starting with API version 67.0 (Summer '26), classes compiled at that version default to user mode for their SOQL, SOSL, and DML operations, a reversal from the prior system mode default. This is the single biggest security relevant change in the current release: bumping an existing class's API version to 67.0 can silently cause it to return fewer rows, or throw, for users who lack visibility into data the class used to freely touch.

/, Keywords a class declares to control whether record level sharing rules are enforced for that class's operations (distinct from user mode's broader enforcement of object/field permissions too). A class compiled at API 67.0 that declares neither keyword now defaults to behaving as, whereas before 67.0 the unset default behaved, in most entry point cases, like., A clause you can add to a SOQL query (or pass to a Database method) to force that specific operation to run in user mode, regardless of the class's overall mode, checking object permissions, FLS, and sharing for the running user, including on the WHERE clause and on polymorphic fields., The counterpart clause that forces a specific operation to run in system mode (bypassing the running user's permissions), used when you deliberately need a query or DML operation to see/write data the user normally couldn't.

(removed at 67.0), An older clause that similarly asked a SOQL query to enforce field and object level security, but it only reported the first FLS violation it hit and had gaps around polymorphic fields and WHERE clause enforcement. It no longer compiles in code targeting API 67.0 or later; is its replacement.

User Interface Layer.

Lightning Web Component (LWC), The current, standards based JavaScript framework for building custom UI on the platform, built on native Web Components rather than a proprietary component model. It's where new UI investment goes., The configuration file paired with each LWC bundle that declares metadata about the component: which API version it targets, where it's allowed to be placed (record page, app page, etc.), and what configurable properties it exposes to an admin dropping it onto a page.

Lightning Data Service (LDS), A built in service that lets an LWC read and write record data declaratively (via wire adapters) without writing any Apex, while automatically handling caching and keeping multiple components on the same page in sync when the underlying record changes.

adapter, A decorator used in an LWC to declaratively bind a property or function to a reactive data source (a Lightning Data Service record, a call to an Apex method, etc.) so the component automatically re renders whenever that underlying data changes, without you writing manual fetch/subscribe code., An annotation on an Apex method that exposes it to be called from client side UI code (an LWC or an Aura component). Without it, client side JavaScript cannot invoke that Apex method at all.

Imperative Apex call, Calling an Apex method directly, as a one time JavaScript function call (e.g., in response to a button click), as opposed to a call, which is reactive and automatically re runs when its inputs change.

Lightning Web Security (LWS), The security architecture enforced on LWC and Aura components at runtime, sandboxing each component's JavaScript so components can't reach into each other's internals or bypass platform security. As of the current release it blocks the URI scheme for things like embedded images, requiring instead.

Aura component, The prior generation's component framework (predating LWC), based on a proprietary JavaScript programming model rather than web standards. It is not deprecated and has no announced retirement date, but essentially all new platform UI investment goes to LWC, you inherit Aura components in existing orgs rather than choosing to write new ones.

Visualforce, An even older, server rendered page templating technology (HTML with a tag library plus a server side controller) that predates both Aura and LWC. Also not deprecated, the current release even added mandatory HTTPS enforcement for it, showing it's still actively maintained, but like Aura, it's legacy you inherit rather than a default choice for new work.

Lightning App Builder, The drag and drop, declarative page building tool used to assemble record pages, home pages, and app pages out of LWC and Aura components, without writing layout code.

Apex Language Additions (v67)., A newer Apex method for building strings with named placeholder interpolation (e.g., a template containing gets that placeholder substituted with a supplied value), offering a more readable alternative to string concatenation.

Triple quoted string literal, A newer Apex syntax  for writing multi line string literals directly in code, without needing to manually concatenate line by line strings or embed escape sequences.

Testing and Deployment.

Apex test, A class or method annotated to mark it as test code rather than production logic; test methods are what generate the code coverage percentage the platform tracks and are excluded from counting against an org's normal Apex code limits.

Test.startTest / Test.stopTest, A pair of statements you wrap around the specific code under test within a test method. Everything between them gets a fresh set of governor limits (as if it were its own transaction), and any asynchronous work queued inside the block (Queueable, Batch) is forced to run synchronously at the stopTest call, so you can assert on its results immediately rather than needing to wait or poll.

75% code coverage gate, The platform will not allow you to deploy Apex to a production org unless the org's overall Apex code coverage, aggregated across all classes, is at least 75%, and every trigger has at least one line of test coverage. Coverage below this blocks the deployment outright; it isn't just a warning.

sf CLI (v2), The current, actively developed command line tool for interacting with Salesforce orgs: authenticating, deploying metadata, running scripts, managing scratch orgs, and more. It receives weekly releases.

sfdx (v7, deprecated), The prior command line tool. It entered maintenance mode in mid 2023 and will not receive further feature updates; the sf CLI (above) is its replacement, and current guidance and syntax should be written around sf, not style commands.

Scratch org, A temporary, disposable, source controlled org spun up on demand from a configuration file, used for isolated development and testing; you throw it away and recreate it rather than maintaining it long term the way you would a sandbox.

Sandbox, A copy of a production org (with varying amounts of data and configuration depending on sandbox type) used for development, testing, or staging changes before they reach production, without risking the live org.

Source tracked development, A development model where an org (typically a scratch org, but also certain sandbox types) automatically tracks which metadata has changed locally versus what's retrieved from the org, letting tooling diff and sync changes incrementally, the modern alternative to manually building change sets.

Source format, The way metadata is represented on disk in a source tracked project (broken into small, individually version controllable files organized by type), as opposed to the older, more monolithic metadata package format.

Unlocked package, A modern packaging format for bundling a set of metadata (objects, Apex, LWC, etc.) as a versioned, installable unit that can be deployed and upgraded across orgs in a structured, source controlled way, one of the models Salesforce points teams toward as a graduation path off change sets.

Change set, The older, point and click mechanism for migrating metadata directly from one connected org to another (e.g., sandbox to production) without going through source control at all. Not retired and has no announced retirement date, but Salesforce actively steers new projects toward source tracked development, unlocked packages, or DevOps Center instead.

DevOps Center, Salesforce's native, declarative release management/pipeline tool intended to give admins and developers a shared, structured way to promote changes between orgs (an alternative to change sets and to fully custom CI/CD). (Its exact current packaging/delivery model has genuinely conflicting descriptions in the available sources, treat it as "exists and is Salesforce's native pipeline offering," and verify current setup details before relying on them.)

Destructive changes, A deployment that removes metadata (deletes a field, object, or class) from an org, as opposed to adding or updating it. Handled as an explicit, separate kind of deployment package because deleting metadata can be destructive to data and dependent components in ways adding it isn't.

Data and Integration.

Upsert, A single DML operation that inserts a record if it doesn't already exist (matched by Id or by a designated External ID field) or updates it if it does, sparing you from having to query first to decide which operation to perform.

Bulk API, A REST based API optimized for loading or extracting very large numbers of records asynchronously, in batches, designed to handle volumes where the normal synchronous SOQL/DML limits would be impractical.

Platform Event, A lightweight, publish subscribe message format built on the platform, used to broadcast that "something happened" to any number of subscribers (internal Apex/Flow or external systems) in near real time, decoupling the publisher from needing to know who's listening.

Change Data Capture (CDC), A platform feature that automatically publishes an event whenever a record of a subscribed object is created, updated, deleted, or undeleted, letting external systems or other org processes react to data changes as they happen rather than polling for them.

External Service, A platform feature that lets you register an external REST API (via its schema) as something Flow and Apex can invoke declaratively, without hand writing the HTTP callout code yourself.

External Object, An object definition that represents data living in an external system, queryable through SOQL/SOSL and displayable in the UI like a normal object, without the data actually being copied into and stored in the org's own database.

External Client App, The current model for registering an external application (one that will call into Salesforce's APIs) and configuring its OAuth/authentication settings, superseding the older, all purpose "Connected App" configuration for this purpose in current guidance.

OAuth flow, Any of the standard OAuth 2.0 authorization patterns (e.g., authorization code flow) used to let an external application obtain a token to act on a user's behalf against Salesforce's APIs, without that application ever seeing the user's actual password.

SOAP login retirement, The SOAP API's original username/password based login call, used for versions 31.0 through 64.0, is scheduled to retire in the Summer '27 release; the durable replacement path is an OAuth based flow (or, in the very latest API, JWT based access tokens) rather than passing credentials directly.

Salesforce Functions (retired), A prior product that let you run custom code (in various languages) on serverless, elastic compute outside the constraints of the core Apex governor limits, intended for computationally heavy workloads. It was fully retired on January 31, 2025 and should not be described as an available option for offloading heavy processing.

Product Naming.

Data 360 (formerly Data Cloud), Salesforce's customer data platform product, renamed from "Data Cloud" to "Data 360" in October 2025. It has gone through several names over its life: Customer 360 Audiences, then Salesforce CDP, then Marketing Cloud CDP, then Genie, then Data Cloud, and now Data 360.

Agentforce 360, The current umbrella branding under which Salesforce packages its AI/agent related products, including Data 360.

Agentforce Vibes, The current name (as of the most recent renaming) of Salesforce's AI assisted developer tooling extension for building on the platform, which itself was previously called "Einstein for Developers" and then "Agentforce for Developers" before this name. Given how quickly this particular product has been renamed, treat the present day label as liable to change again rather than settled.
