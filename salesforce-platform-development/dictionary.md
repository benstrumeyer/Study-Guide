# Dictionary — Salesforce Platform Development

> Every term you'll meet across this guide, defined plainly. Alphabetical within each group.

## The Platform Itself

**Org (Organization)** — A single, isolated instance of Salesforce: one database, one set of users, one set of metadata (custom objects, code, configuration). Your company's org is walled off from every other customer's org even though you're all running on the same physical infrastructure. Everything else in this dictionary lives inside an org.

**Multi-tenancy** — The architectural fact that thousands of orgs share the same physical database tables, application servers, and code path. Salesforce doesn't spin up a separate database per customer; instead every custom field you create becomes a row in a shared, generic "extra columns" table under the hood, and the platform's query optimizer and governor limits exist specifically to keep one tenant's runaway code from degrading service for everyone else.

**Metadata-driven runtime** — The platform doesn't compile your object definitions, page layouts, or Flow logic into a fixed binary the way a traditional app is compiled. Instead, almost everything is metadata (declarative configuration) that the platform's engine reads and interprets live. This is why you can add a custom field in Setup and see it appear immediately with no deploy — you're not shipping code, you're writing configuration the runtime already knows how to execute.

**API version pinning** — Every deployable component (an Apex class, a Flow, an LWC bundle) declares which release's API version it targets, independent of what release the org itself is currently running. A class written against API 60.0 keeps behaving like API 60.0 forever, even after the org upgrades to Summer '26, unless a developer deliberately bumps the number in that component's metadata. This is the platform's mechanism for shipping breaking changes without breaking anyone's existing code — see Term "User mode" below for the biggest recent example.

**Seasonal release (Spring / Summer / Winter)** — Salesforce ships three major platform upgrades a year, confusingly named for the season they land in (Spring, Summer, Winter), each bumping the org to a new API version and rolling out to production in a series of weekend maintenance windows. Sandboxes get a preview of the next release weeks before production does, so you can test upgrade impact before it's forced on you.

**Setup** — The gear-icon administrative console where you configure almost everything non-code: objects, fields, page layouts, users, profiles, Flows, security settings. It's the primary surface for declarative (point-and-click) configuration, as opposed to the Developer Console or an IDE, which is where you write Apex and LWC code.

## Data Model

**Standard object** — An object Salesforce ships out of the box with a fixed, unprefixed API name — Account, Contact, Opportunity, Case. You can add custom fields to these, but you cannot rename the object or delete the ones Salesforce depends on for its own features.

**Custom object (`__c`)** — An object you define yourself. Its API name always ends in `__c` (e.g., `Invoice__c`) so the platform's generic query and metadata engines can tell at a glance that it's tenant-created rather than platform-provided.

**Relationship field (`__r`)** — The name you use in a query to traverse a relationship rather than read a raw ID. If `Invoice__c` has a lookup field `Account__c` pointing at Account, the relationship name for querying related Account fields is conventionally `Account__r` (e.g., `SELECT Account__r.Name FROM Invoice__c`). The `__c` suffix names the storage column; the `__r` suffix names the traversal path.

**Lookup relationship** — A loose link between two objects: a field on the child record stores the parent's ID, but the two records' lifecycles are independent. Deleting the parent does not delete the child by default. Think of it like writing a colleague's employee ID on a form — the link exists, but erasing the colleague from the company directory doesn't shred your form.

**Master-detail relationship** — A tight, ownership-style link: the detail (child) record's security and existence depend on the master. Delete the master and its detail records go with it (unless recycle-bin recovery applies); the detail record also inherits the master's sharing settings and can't be independently owned. Think of it like a book's chapters — delete the book, the chapters have nowhere to exist.

**Roll-up summary field** — A field on a master object that automatically aggregates (SUM, COUNT, MIN, MAX) values from its detail records. Only possible across a master-detail relationship, because the platform needs the tight dependency to know when to recalculate. Example: an Account's "Total Opportunity Value" field that sums all child Opportunities.

**Junction object** — A custom object with two master-detail relationships, used to model a many-to-many relationship between two other objects. Neither of the two "outer" objects can directly have many-to-many links with each other, so you insert a junction object in the middle, each row of which represents one pairing.

**Record type** — A way to give different subsets of users a different picklist-value set and page layout for records on the *same* object. Example: Case records for "Billing Support" vs. "Technical Support" might share the Case object but show different fields and different status options depending on record type.

**Page layout** — The classic, admin-configured arrangement of fields, related lists, and buttons a user sees on a record's detail/edit page. Distinct from Dynamic Forms (below), which layers conditional, field-level control on top of or instead of a static layout.

**Dynamic Forms** — A newer layout mechanism that lets you place individual fields (rather than whole layout sections) onto a Lightning record page, with visibility rules per field. It decouples field placement from the traditional page layout editor and allows conditional show/hide logic without Apex.

**Validation rule** — A declarative, formula-based check that blocks a save if a condition is true, showing a custom error message. No code — you write a formula that evaluates to true/false against the record being saved.

**Formula field** — A read-only field whose value is computed on the fly from a formula referencing other fields, rather than stored. Recalculates every time it's displayed or queried; it's derived data, not stored data.

**Record ID (15 vs. 18 character)** — Every record's unique identifier. The 15-character form is case-sensitive and is what you see in the browser URL. The 18-character form appends three characters that encode a checksum of the case of each character in the first 15, making it case-*insensitive* — this is the form the API and formulas generally use so that case mangling elsewhere (e.g., a spreadsheet auto-capitalizing text) doesn't silently corrupt a lookup.

## Declarative Automation

**Flow Builder** — The current, actively developed point-and-click tool for building automation and guided processes on the platform. As of the end of 2025 it is the only supported destination for new declarative automation work (see Workflow Rule and Process Builder below).

**Record-triggered Flow** — A Flow that runs automatically when a record is created, updated, or deleted, without any user interaction — the declarative equivalent of an Apex trigger.

**Screen Flow** — A Flow that presents an interactive, multi-step UI to a user (a wizard), collecting input and taking action based on it, rather than running silently in the background.

**Workflow Rule (end of support)** — An older, simpler declarative automation tool (immediate or time-based field updates, email alerts, outbound messages) that reached end of support on December 31, 2025. Existing Workflow Rules keep running, but Salesforce will not fix bugs in them or add new capability.

**Process Builder (end of support)** — A more capable declarative automation tool than Workflow Rules that sat between Workflow Rules and Flow in the product's history; it also reached end of support December 31, 2025 alongside Workflow Rules. Both are being succeeded entirely by Flow Builder.

**Migrate to Flow** — A tool available in Setup that helps convert existing Workflow Rules and Process Builder processes into equivalent Flows, easing the move off the now-unsupported tools.

## Apex and Triggers

**Apex** — Salesforce's proprietary, strongly typed, Java-like programming language that runs on the platform's servers (not in the browser). It's used for logic too complex for declarative tools: multi-object transactions, callouts to external systems, complex branching business rules.

**Apex trigger** — A piece of Apex code bound to a specific object and a specific set of database events (before insert, after update, etc.) that runs automatically whenever those events occur. Triggers always run in system mode and cannot declare a sharing keyword — a fact that matters a lot once you understand user mode, below.

**Trigger context variables (`Trigger.new`, `Trigger.oldMap`)** — Special variables available only inside a trigger that give you access to the records being processed. `Trigger.new` is the list of records after the change (or the new records being inserted); `Trigger.oldMap` is a map of record Id to the pre-change version of each record, letting you compare old vs. new field values.

**Before vs. after trigger context** — Triggers can fire before the database write happens or after it. In a before-context, you can modify fields on the in-memory records directly and the change gets saved as part of the same operation, cheaply. In an after-context, the records are already committed, so any further change requires a separate DML statement (an update).

**Trigger-handler pattern** — A widely used community convention (not an official Salesforce feature) where each object has exactly one trigger, and that trigger immediately delegates to a separate Apex class ("handler") that contains the actual logic, organized by context (beforeInsert, afterUpdate, etc.). This avoids the common failure mode of an object accumulating multiple, order-dependent triggers whose interactions become impossible to reason about.

**Bulkification** — Writing Apex (especially trigger logic) so it operates on a whole collection of records at once — one query, one DML statement covering all records in the batch — rather than looping and running a query or DML statement per record. Required because the platform can process up to 200 records per trigger invocation, and per-record queries/DML would blow through governor limits almost immediately at that volume.

## Governor Limits

**Governor limits** — Hard, non-negotiable ceilings the platform enforces on what a single transaction of code can do — number of queries, rows processed, CPU time, memory, and more. They exist because multi-tenancy means one customer's runaway script could otherwise degrade the shared infrastructure for every other customer; you cannot get these limits raised by support, you can only write code that respects them.

**SOQL query limit (100 sync / 200 async)** — The maximum number of SOQL query statements a single transaction may issue: 100 in a synchronous transaction, 200 in an asynchronous one (see Asynchronous limit context).

**SOQL rows limit (50,000)** — The maximum total number of records a transaction may retrieve via SOQL across all its queries combined, regardless of sync or async.

**DML statement limit (150)** — The maximum number of DML operations (insert, update, delete, upsert, etc. as individual statements) a single transaction may execute.

**DML row limit (10,000)** — The maximum total number of records a transaction may create, modify, or delete via DML, across all its DML statements combined.

**CPU time limit (10,000 ms sync / 60,000 ms async)** — The maximum accumulated CPU processing time a transaction may consume: 10 seconds synchronous, 60 seconds asynchronous. This measures actual CPU work, not wall-clock time, so a transaction waiting on a slow callout isn't necessarily burning this budget the whole time it waits.

**Heap limit (6 MB / 12 MB)** — The maximum amount of memory a transaction's variables and objects may occupy at once: 6 MB synchronous, 12 MB asynchronous. Loading very large collections of records into memory can hit this before it hits any row-count limit.

**Callout limit (100, 120 s cumulative)** — A transaction may make at most 100 callouts (HTTP requests to external systems), and the combined time spent waiting on all of them together may not exceed 120 seconds.

**`@future` method** — A way to mark an Apex method to run asynchronously, outside the current transaction, later and separately. Historically the simplest way to make a callout from a trigger context (which cannot make callouts directly) or to offload work that doesn't need to block the current transaction. Limited to 50 `@future` calls per transaction.

**Queueable Apex** — A more capable successor to `@future` for running work asynchronously: it accepts complex, non-primitive parameters (an object, not just primitives), and one Queueable job can enqueue another, allowing simple job chaining. Limited to 50 jobs enqueued per synchronous transaction, but only 1 from within an already-asynchronous context.

**Batch Apex** — An asynchronous framework purpose-built for processing very large numbers of records (millions) by breaking the job into manageable chunks and processing each chunk in its own transaction, each with its own fresh set of governor limits. (Specific scope-size and stateful-behavior details aren't covered here — verify current specifics before relying on them.)

**Scheduled Apex** — Apex you register to run automatically at a specified time, on a recurring schedule (like a cron job). Despite running asynchronously (detached from any interactive user), it is governed by the *synchronous* limits, not the more generous asynchronous ones — an easy trap if you assume "async" always means "higher limits."

**Asynchronous limit context** — The general principle that code running outside the main, synchronous, user-triggered transaction (Queueable, Batch, `@future`) gets a separate, generally higher set of governor limits than code running synchronously in response to a user action or API call — with Scheduled Apex as the notable exception described above.

## SOQL, SOSL, and Query Performance

**SOQL (Salesforce Object Query Language)** — The SQL-like language for querying records from Salesforce objects. Structurally similar to SQL's SELECT statement but scoped to a single object's tree of relationships per query, and shaped throughout by the governor limits above.

**SOSL (Salesforce Object Search Language)** — A full-text search language that searches across *multiple* objects at once for a keyword match, the way a search bar works, rather than filtering one object by field conditions the way SOQL does. Limited to 20 SOSL queries per transaction.

**Relationship query** — A SOQL query that pulls fields from a related object in the same query, either walking "up" a lookup/master-detail relationship (via the `__r` name) or pulling "down" a list of child records via a subquery.

**Query selectivity** — How effectively a query's filter conditions narrow down the record set using an index, versus forcing the database to examine a large fraction of the table. A selective query hits a small, targeted slice of a large table; a non-selective one forces broad scanning and gets slow (or gets outright blocked) as data volume grows.

**Standard index threshold (30% / 15%)** — For fields the platform automatically indexes (like Id, Name, or Owner), a query is considered selective if its filter would return under roughly 30% of the first million records in the table, or under 15% beyond that first million — capped at a maximum of 1,000,000 targeted records regardless of percentage.

**Custom index threshold (10% / 5%)** — For fields you've explicitly asked Salesforce to index (or that are marked Unique / External ID, which are auto-indexed), the selectivity bar is stricter: roughly 10% of the first million records, 5% beyond that, capped at 333,333 targeted records.

**External ID** — A field flagged to hold a unique identifier from an external system (e.g., a legacy database's primary key), used to correlate records across systems during integration or data loads. Fields marked External ID are automatically indexed, which is what makes them viable filter/upsert-match candidates at volume.

**Full table scan** — What happens when a query's filter isn't selective enough to use an index: the database walks every row in the object's table checking the condition, rather than jumping directly to matching rows. Slow and increasingly costly as record counts grow, and a common root cause of query timeout errors at high data volumes.

**Query Plan tool** — A feature in the Developer Console that shows you, before you run a query, whether the platform's optimizer intends to use an index or fall back to a full table scan — letting you diagnose selectivity problems before they show up as production timeouts.

**Large data volumes (LDV)** — The general term for architecture and query patterns concerned with objects holding millions of records, where the ordinary defaults (default indexes, unfiltered list views, naive triggers) start to break down and deliberate indexing/query design becomes necessary.

**Skinny table** — A Salesforce-maintained, narrower copy of a large table containing only a subset of frequently-queried fields, used internally by the platform to speed up queries against very large objects. You request one from Salesforce; you don't create or manage it directly like a custom index.

## Security Model

**Profile** — The base-level security assignment every user must have exactly one of. It controls default object, field, and system permissions, along with things like login-hour and IP restrictions. Contrary to a plan Salesforce previously announced, permissions on profiles were **not** retired — that plan was officially cancelled in June 2026, and profiles remain a fully supported way to grant access.

**Permission set** — An additional, optional bundle of permissions you can layer on top of a user's profile, without changing the profile itself. Lets you grant a specific extra capability (say, access to one custom object) to a handful of users without needing a whole new profile.

**Permission set group** — A named bundle of multiple permission sets, assigned to a user as a single unit, so you can manage a role's full permission footprint as one assignable object instead of assigning each permission set individually.

**Permission muting** — A mechanism within a permission set group that lets you explicitly revoke ("mute") a specific permission that one of the group's member permission sets would otherwise grant, without having to remove that member set or restructure the group.

**Field-level security (FLS)** — Per-field visibility and editability control: independent of whether a user can see a record at all, FLS controls whether they can see or edit a *specific field* on it. A user might be able to open a Contact record but have a Social Security Number field hidden by FLS.

**Org-wide defaults (OWD)** — The baseline, most-restrictive sharing setting for each object, defining what a user can see for records they don't own and haven't otherwise been granted access to (Private, Public Read Only, Public Read/Write, etc.). Everything else in the sharing model — role hierarchy, sharing rules — only ever *adds* visibility on top of this baseline, never subtracts from it.

**Role hierarchy** — A tree of roles (typically mirroring management structure) where, by default, a user can see records owned by anyone below them in the hierarchy, in addition to whatever OWD grants everyone. Like a manager automatically being able to see their direct reports' work.

**Sharing rule** — A declarative rule that opens up additional record access beyond OWD and the role hierarchy, based on criteria (e.g., "share all Cases where Region = 'West' with the West Support group") or based on record ownership by a particular group/role.

**Manual sharing** — A one-off share of a single record from one user to another (or to a group), done by hand rather than through a rule — like temporarily forwarding one specific document to a colleague who wouldn't otherwise see it.

**Apex-managed sharing** — Programmatic sharing, done by inserting rows into a record's `Share` object from Apex code, used when the sharing logic is too dynamic or complex to express as a declarative sharing rule.

**System mode** — An execution mode in which Apex code runs with full access, ignoring the running user's object permissions, field-level security, and sharing rules entirely — as if run by an all-powerful system user. This used to be the default for most Apex; Apex triggers always run this way and cannot be changed.

**User mode (default at API 67.0)** — The alternate execution mode in which Apex code's database operations enforce the running user's actual object permissions, field-level security, and sharing rules — exactly as if that user had run the equivalent action through the UI. Starting with API version 67.0 (Summer '26), classes compiled at that version default to user mode for their SOQL, SOSL, and DML operations, a reversal from the prior system-mode default. This is the single biggest security-relevant change in the current release: bumping an existing class's API version to 67.0 can silently cause it to return fewer rows, or throw, for users who lack visibility into data the class used to freely touch.

**`with sharing` / `without sharing`** — Keywords a class declares to control whether *record-level sharing rules* are enforced for that class's operations (distinct from user mode's broader enforcement of object/field permissions too). A class compiled at API 67.0 that declares neither keyword now defaults to behaving as `with sharing`, whereas before 67.0 the unset default behaved, in most entry-point cases, like `without sharing`.

**`WITH USER_MODE`** — A clause you can add to a SOQL query (or pass to a `Database` method) to force that specific operation to run in user mode, regardless of the class's overall mode — checking object permissions, FLS, and sharing for the running user, including on the WHERE clause and on polymorphic fields.

**`WITH SYSTEM_MODE`** — The counterpart clause that forces a specific operation to run in system mode (bypassing the running user's permissions), used when you deliberately need a query or DML operation to see/write data the user normally couldn't.

**`WITH SECURITY_ENFORCED` (removed at 67.0)** — An older clause that similarly asked a SOQL query to enforce field- and object-level security, but it only reported the *first* FLS violation it hit and had gaps around polymorphic fields and WHERE-clause enforcement. It no longer compiles in code targeting API 67.0 or later; `WITH USER_MODE` is its replacement.

## User Interface Layer

**Lightning Web Component (LWC)** — The current, standards-based JavaScript framework for building custom UI on the platform, built on native Web Components rather than a proprietary component model. It's where new UI investment goes.

**`js-meta.xml`** — The configuration file paired with each LWC bundle that declares metadata about the component: which API version it targets, where it's allowed to be placed (record page, app page, etc.), and what configurable properties it exposes to an admin dropping it onto a page.

**Lightning Data Service (LDS)** — A built-in service that lets an LWC read and write record data declaratively (via wire adapters) without writing any Apex, while automatically handling caching and keeping multiple components on the same page in sync when the underlying record changes.

**`@wire` adapter** — A decorator used in an LWC to declaratively bind a property or function to a reactive data source (a Lightning Data Service record, a call to an Apex method, etc.) so the component automatically re-renders whenever that underlying data changes, without you writing manual fetch/subscribe code.

**`@AuraEnabled`** — An annotation on an Apex method that exposes it to be called from client-side UI code (an LWC or an Aura component). Without it, client-side JavaScript cannot invoke that Apex method at all.

**Imperative Apex call** — Calling an `@AuraEnabled` Apex method directly, as a one-time JavaScript function call (e.g., in response to a button click), as opposed to a `@wire` call, which is reactive and automatically re-runs when its inputs change.

**Lightning Web Security (LWS)** — The security architecture enforced on LWC and Aura components at runtime, sandboxing each component's JavaScript so components can't reach into each other's internals or bypass platform security. As of the current release it blocks the `data:` URI scheme for things like embedded images, requiring `blob:` instead.

**Aura component** — The prior generation's component framework (predating LWC), based on a proprietary JavaScript programming model rather than web standards. It is not deprecated and has no announced retirement date, but essentially all new platform UI investment goes to LWC — you inherit Aura components in existing orgs rather than choosing to write new ones.

**Visualforce** — An even older, server-rendered page-templating technology (HTML-with-a-tag-library plus a server-side controller) that predates both Aura and LWC. Also not deprecated — the current release even added mandatory HTTPS enforcement for it, showing it's still actively maintained — but like Aura, it's legacy you inherit rather than a default choice for new work.

**Lightning App Builder** — The drag-and-drop, declarative page-building tool used to assemble record pages, home pages, and app pages out of LWC and Aura components, without writing layout code.

## Apex Language Additions (v67)

**`String.template()`** — A newer Apex method for building strings with named placeholder interpolation (e.g., a template containing `${name}` gets that placeholder substituted with a supplied value), offering a more readable alternative to string concatenation.

**Triple-quoted string literal** — A newer Apex syntax (`'''...'''`) for writing multi-line string literals directly in code, without needing to manually concatenate line-by-line strings or embed `\n` escape sequences.

## Testing and Deployment

**Apex test (`@isTest`)** — A class or method annotated to mark it as test code rather than production logic; test methods are what generate the code-coverage percentage the platform tracks and are excluded from counting against an org's normal Apex code limits.

**`Test.startTest` / `Test.stopTest`** — A pair of statements you wrap around the specific code under test within a test method. Everything between them gets a *fresh* set of governor limits (as if it were its own transaction), and any asynchronous work queued inside the block (Queueable, `@future`, Batch) is forced to run synchronously at the `stopTest()` call, so you can assert on its results immediately rather than needing to wait or poll.

**75% code coverage gate** — The platform will not allow you to deploy Apex to a production org unless the org's overall Apex code coverage, aggregated across all classes, is at least 75%, and every trigger has at least one line of test coverage. Coverage below this blocks the deployment outright; it isn't just a warning.

**`sf` CLI (v2)** — The current, actively developed command-line tool for interacting with Salesforce orgs: authenticating, deploying metadata, running scripts, managing scratch orgs, and more. It receives weekly releases.

**`sfdx` (v7, deprecated)** — The prior command-line tool. It entered maintenance mode in mid-2023 and will not receive further feature updates; the `sf` CLI (above) is its replacement, and current guidance and syntax should be written around `sf`, not `sfdx force:...`-style commands.

**Scratch org** — A temporary, disposable, source-controlled org spun up on demand from a configuration file, used for isolated development and testing; you throw it away and recreate it rather than maintaining it long-term the way you would a sandbox.

**Sandbox** — A copy of a production org (with varying amounts of data and configuration depending on sandbox type) used for development, testing, or staging changes before they reach production, without risking the live org.

**Source-tracked development** — A development model where an org (typically a scratch org, but also certain sandbox types) automatically tracks which metadata has changed locally versus what's retrieved from the org, letting tooling diff and sync changes incrementally — the modern alternative to manually building change sets.

**Source format** — The way metadata is represented on disk in a source-tracked project (broken into small, individually version-controllable files organized by type), as opposed to the older, more monolithic metadata-package format.

**Unlocked package** — A modern packaging format for bundling a set of metadata (objects, Apex, LWC, etc.) as a versioned, installable unit that can be deployed and upgraded across orgs in a structured, source-controlled way — one of the models Salesforce points teams toward as a graduation path off change sets.

**Change set** — The older, point-and-click mechanism for migrating metadata directly from one connected org to another (e.g., sandbox to production) without going through source control at all. Not retired and has no announced retirement date, but Salesforce actively steers new projects toward source-tracked development, unlocked packages, or DevOps Center instead.

**DevOps Center** — Salesforce's native, declarative release-management/pipeline tool intended to give admins and developers a shared, structured way to promote changes between orgs (an alternative to change sets and to fully custom CI/CD). (Its exact current packaging/delivery model has genuinely conflicting descriptions in the available sources — treat it as "exists and is Salesforce's native pipeline offering," and verify current setup details before relying on them.)

**Destructive changes** — A deployment that *removes* metadata (deletes a field, object, or class) from an org, as opposed to adding or updating it. Handled as an explicit, separate kind of deployment package because deleting metadata can be destructive to data and dependent components in ways adding it isn't.

## Data and Integration

**Upsert** — A single DML operation that inserts a record if it doesn't already exist (matched by Id or by a designated External ID field) or updates it if it does, sparing you from having to query first to decide which operation to perform.

**Bulk API** — A REST-based API optimized for loading or extracting very large numbers of records asynchronously, in batches, designed to handle volumes where the normal synchronous SOQL/DML limits would be impractical.

**Platform Event** — A lightweight, publish-subscribe message format built on the platform, used to broadcast that "something happened" to any number of subscribers (internal Apex/Flow or external systems) in near-real time, decoupling the publisher from needing to know who's listening.

**Change Data Capture (CDC)** — A platform feature that automatically publishes an event whenever a record of a subscribed object is created, updated, deleted, or undeleted, letting external systems or other org processes react to data changes as they happen rather than polling for them.

**External Service** — A platform feature that lets you register an external REST API (via its schema) as something Flow and Apex can invoke declaratively, without hand-writing the HTTP callout code yourself.

**External Object** — An object definition that represents data living in an external system, queryable through SOQL/SOSL and displayable in the UI like a normal object, without the data actually being copied into and stored in the org's own database.

**External Client App** — The current model for registering an external application (one that will call into Salesforce's APIs) and configuring its OAuth/authentication settings, superseding the older, all-purpose "Connected App" configuration for this purpose in current guidance.

**OAuth flow** — Any of the standard OAuth 2.0 authorization patterns (e.g., authorization code flow) used to let an external application obtain a token to act on a user's behalf against Salesforce's APIs, without that application ever seeing the user's actual password.

**SOAP `login()` retirement** — The SOAP API's original username/password-based `login()` call, used for versions 31.0 through 64.0, is scheduled to retire in the Summer '27 release; the durable replacement path is an OAuth-based flow (or, in the very latest API, JWT-based access tokens) rather than passing credentials directly.

**Salesforce Functions (retired)** — A prior product that let you run custom code (in various languages) on serverless, elastic compute outside the constraints of the core Apex governor limits, intended for computationally heavy workloads. It was fully retired on January 31, 2025 and should not be described as an available option for offloading heavy processing.

## Product Naming

**Data 360 (formerly Data Cloud)** — Salesforce's customer data platform product, renamed from "Data Cloud" to "Data 360" in October 2025. It has gone through several names over its life: Customer 360 Audiences, then Salesforce CDP, then Marketing Cloud CDP, then Genie, then Data Cloud, and now Data 360.

**Agentforce 360** — The current umbrella branding under which Salesforce packages its AI/agent-related products, including Data 360.

**Agentforce Vibes** — The current name (as of the most recent renaming) of Salesforce's AI-assisted developer tooling extension for building on the platform, which itself was previously called "Einstein for Developers" and then "Agentforce for Developers" before this name. Given how quickly this particular product has been renamed, treat the present-day label as liable to change again rather than settled.
