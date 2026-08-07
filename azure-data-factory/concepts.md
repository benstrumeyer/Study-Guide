# Azure Data Factory — Concepts Ladder

This guide is about the **enterprise Microsoft data stack**, and it is deliberately a different animal from [Data Engineering & Warehousing](../data-engineering-warehousing/_index.md). That guide teaches the modern startup pattern: ELT-first, land raw data in Snowflake or BigQuery, transform with dbt, orchestrate with Airflow, everything code-first in a Python repo. This guide teaches the world you walk into at a wealth-management firm, an insurer, a hospital system, or a manufacturer: Azure Data Factory (ADF) orchestrating **Copy activities** that reach through a **self-hosted integration runtime** into an on-prem SQL Server behind a corporate firewall, transforms written as **stored procedures** because that's what the DBAs can read, a pile of **inherited SSIS packages** nobody wants to touch, a **nightly batch window** that is a hard business constraint rather than a nice-to-have, and a reconciliation culture where "the numbers must tie out to the custodian file" outranks every elegant architecture you might propose.

Read the companion guide for the *theory* — ETL vs ELT, dimensional modeling, star schemas, watermarks as a concept. This guide does not re-teach any of that. It teaches the *tool*, its failure modes, its cost model, and the politics of the shops that run it. Where the two overlap I will point across rather than repeat. Adjacent guides that carry real load here: [SQL Server](../sql-server/_index.md) for everything on the source and sink side, [CI/CD Pipelines](../cicd-pipelines/_index.md) and [Environments](../environments/_index.md) for the release story, [Secrets Management](../secrets-management/_index.md) for Key Vault, and [Incident Response](../incident-response/_index.md) for the 3 a.m. pager.

One framing to carry the whole way up: **ADF is an orchestrator, not a compute engine.** It moves bytes and it tells other systems to do work. Almost every design mistake in ADF comes from forgetting that and trying to make the factory do the thinking.

---

## Rung 1 — [Beginner] What ADF Actually Is, and Its Object Model

**Cluster: factory, pipeline, activity, dataset, linked service, integration runtime — and the JSON underneath the drag-and-drop.**

Azure Data Factory is Azure's managed data-integration service. The mental model that unlocks everything else: a **factory** is the top-level Azure resource, a management container. Inside it, a **pipeline** is a logical grouping of **activities** that together do a job. An activity is one step — a Copy activity, a Lookup, a ForEach, an Execute Pipeline, a Stored Procedure activity, a Data Flow activity, a Web activity. Microsoft still documents three broad classes of activity: data movement, data transformation, and control flow. A **linked service** is the connection-string-shaped object that says *how to reach* an external system — a SQL Server, a storage account, a REST endpoint. A **dataset** is a named pointer to specific data *inside* that system — a table, a folder, a file pattern — layered on top of a linked service with format and schema. And an **integration runtime (IR)** is the compute that actually executes the movement or dispatches the activity. Linked service = the address; dataset = the thing at that address; IR = the truck that drives there.

The visual designer in the Azure portal is a pleasant lie. Every object you drag is persisted as a JSON document, and once the factory is connected to Git those JSON documents are the actual artifact — reviewable in a pull request, diffable, deployable. Senior engineers who come from application code often try to fight the designer; the winning move is the opposite. Author in the UI because it validates expressions and gives you a debug run, but *read the JSON* because that's where you'll see the parameter binding you got wrong, and that's what your reviewer sees. This is also why "the factory is the deployment unit" (Rung 8) hurts later: everything lives in one resource, so everything ships together unless you plan for it.

What breaks without this rung: people build a pipeline that "works" and then cannot explain why moving it to another environment broke it, because they never internalized that the dataset's connection came from a linked service whose value is environment-specific.

**Handle:** In a dev factory, build a pipeline with a single Copy activity that moves one CSV from Blob Storage into a SQL table. Then open the JSON view for the pipeline, the two datasets, and the two linked services, and be able to point at exactly which file would need to change to repoint this at a different server.

---

## Rung 2 — [Novice] Integration Runtimes — The Piece That Makes or Breaks the Engagement

**Cluster: Azure IR, self-hosted IR, Azure-SSIS IR — where the compute actually lives, and what the network team has to agree to.**

There are three IR types and the distinction is not academic. **Azure IR** is fully managed serverless compute: cloud-to-cloud movement, activity dispatch, and Mapping Data Flow execution. **Self-hosted IR (SHIR)** is a Windows service *you install* on a VM or physical box inside the customer's network, and it is the standard mechanism for reaching data behind a firewall — the on-prem SQL Server, the file share, the legacy Oracle box. **Azure-SSIS IR** is dedicated managed compute that hosts the SSIS runtime so existing SSIS packages can be lifted into Azure and run more or less as-is.

On any real enterprise engagement, the SHIR is the thing that decides whether the project ships on time. It makes outbound connections to Azure — you do not open inbound firewall holes for it — but it still requires the network team's blessing, a service account with the right SQL permissions, a box with enough memory and disk for staging, a patching owner, and a monitoring story for "the SHIR node went offline and every pipeline silently queued." It can be registered as a cluster of multiple nodes (documented up to four) for high availability; going to two or more nodes syncs credentials and configuration across nodes and lets a single Copy activity fan out across nodes, which is the standard answer to the concurrency ceiling of a single node. Credentials can be stored encrypted on the node itself rather than in the cloud, which is a point regulated shops care about a lot.

Azure-SSIS IR deserves a careful posture, because it's the most likely place to say something dated in an interview. It is still supported as of 2026, with no announced retirement date for it or for SSIS itself — SSIS continues to ship with SQL Server. But it receives essentially no new functional investment; it is the supported lift-and-shift path for an existing estate, not the place to start new ETL development. "Supported, not strategic" is the defensible phrasing.

**Handle:** Write the one-page ask you would hand a network/infrastructure team to get a SHIR installed: which box, which OS, outbound connectivity requirements, the service account and its SQL permissions, node count and why, who patches it, and what alert fires when it goes offline.

---

## Rung 3 — [Novice] The Copy Activity in Earnest

**Cluster: the single most-used activity in the product, and all the knobs that separate a demo from a production load.**

The Copy activity reads from a source and writes to a sink. That sentence hides a lot. You choose connectors on both ends, and you decide how columns map — implicit mapping by name, or explicit mapping you author when the source's `CUST_NM` needs to land in `CustomerName`. Type mapping is where silent damage happens: a source `decimal(18,4)` flowing into a sink `float` will not error, it will quietly lose money-precision, and in a wealth-management shop that is a reportable defect rather than a bug.

The knobs that matter in practice: **staged copy**, where data lands in an interim blob location before being loaded into the sink, which is what enables bulk-load paths into SQL-family sinks and is often dramatically faster than row-by-row inserts. Bulk-load mechanisms (PolyBase and COPY INTO on the Synapse SQL side) exist precisely because inserting a hundred million rows one batch at a time is not a strategy. **Parallelism and Data Integration Units (DIUs)** control how much throughput ADF throws at the copy — more is not free, and more is not always faster when the bottleneck is the source server's ability to hand you rows. **Fault tolerance** lets you skip incompatible rows and log them to a file instead of failing the whole run, which is a business decision disguised as a checkbox: skipping is right for a marketing feed and catastrophically wrong for a positions file that must reconcile.

Binary copy (move the file, don't interpret it) versus tabular copy (parse rows and columns) is a distinction worth internalizing early — the fastest way to move a pile of files is to not parse them at all.

**Handle:** Build a Copy activity that loads a large table from on-prem SQL Server to Azure SQL using staged copy, with explicit column mapping and fault tolerance writing skipped rows to blob. Then articulate, for your specific dataset, whether skipping rows is acceptable — and if not, what you do instead.

---

## Rung 4 — [Intermediate] Control Flow and the Metadata-Driven Pipeline

**Cluster: parameters, variables, the expression language, and the pattern that replaces fifty hand-built pipelines with one.**

ADF's expression language is what turns a static pipeline into a program. **Parameters** are set at invocation and immutable during the run; **variables** are mutable within the run via a Set Variable activity. Expressions reference them with `@` syntax — `@pipeline().parameters.TableName` for a parameter, `@variables('Watermark')` for a variable, `@activity('LookupTables').output.firstRow.MaxDate` to reach into a previous activity's output, and string interpolation inside a larger literal with `@{...}`. The control activities are the language's statements: **Lookup** to fetch a configuration row or a small result set, **ForEach** to iterate a collection, **If Condition** and **Switch** to branch, **Until** to loop, **Execute Pipeline** to call a child pipeline, **Web** and **Webhook** to reach out to HTTP endpoints.

The payoff is the **metadata-driven pipeline**, the single most valuable pattern in enterprise ADF. Instead of building one pipeline per table, you build a control table in SQL — one row per table to load, with source name, sink name, load type, watermark column — and one pipeline that Lookups that table, ForEach's over the result, and passes each row's values as parameters into a parameterized child pipeline. Fifty tables become one pipeline plus fifty rows of configuration. Onboarding table fifty-one becomes an INSERT statement, not a pull request.

The trap in ForEach is the parallelism setting. ForEach runs in parallel by default with a configurable batch count, and the sequential checkbox exists for a reason. Twenty parallel Copy activities all hammering the same on-prem SQL Server through one SHIR node will not go twenty times faster — it will saturate the source, blow out the SHIR's memory, and produce a run that's slower and less predictable than the sequential version. Parallelism is a resource-allocation decision about the *source*, not a speed dial.

```adf-expression
@concat('SELECT * FROM ', pipeline().parameters.SchemaName, '.', pipeline().parameters.TableName, ' WHERE ModifiedDate > ''', variables('Watermark'), '''')
```

**Handle:** Build the metadata-driven skeleton: a `dbo.EtlControl` table, a parent pipeline with Lookup → ForEach → Execute Pipeline, and a parameterized child that copies any one table. Prove it by adding a new table with an INSERT and nothing else.

---

## Rung 5 — [Intermediate] Transformation Options and How to Choose

**Cluster: Mapping Data Flows, Copy-plus-stored-procedure, notebook activities, Functions — and the cost and debuggability tradeoffs that decide it.**

ADF gives you several places to put transformation logic, and choosing badly is the most expensive mistake in the product. **Mapping Data Flows** are the no-code visual transformation surface — joins, aggregates, derived columns, pivots, surrogate keys — and they are genuinely capable. What people miss is what's underneath: a Mapping Data Flow is an activity in a pipeline, but the work executes on a **scaled-out Apache Spark cluster that ADF provisions and tears down for you**. Billing is on vCore-hours of that cluster, it includes cluster warm-up time and any debug session you leave open, the time-to-live setting keeps a cluster warm across runs but keeps billing while warm, and there is a meaningful minimum cluster footprint. The practical consequence: a trivially small data flow can be startlingly expensive relative to the work it does, because you're paying for a Spark cluster to transform four thousand rows.

**Copy plus stored procedure** is what most enterprise shops actually run, and in a SQL Server house it is usually the right answer. Land the raw data into a staging table with a Copy activity, then invoke a Stored Procedure activity that does the MERGE, the type conversion, the business rules. The transformation is then plain T-SQL: your DBAs can read it, it's version-controlled in the database project, it's testable outside ADF, it runs on compute you already pay for, and when it's wrong you debug it with a query window rather than a Spark job graph. The cost difference against Mapping Data Flows is frequently an order of magnitude.

The other two options are for when the work genuinely doesn't belong in SQL. A **Databricks or Synapse notebook activity** is right for real data-science-scale work or complex non-relational processing. An **Azure Function activity** is right for a small piece of bespoke logic — calling a vendor API, decrypting a file — that neither SQL nor Spark should be doing. The decision heuristic that survives interviews: *push the transform to where the data already lives and where the people who maintain it already work.* In a wealth-management shop with a strong SQL Server team and modest data volumes, that's almost always a stored procedure.

**Handle:** Take a transformation you'd naturally build as a Mapping Data Flow — a join plus an aggregate plus a type cleanup — and implement it both ways. Then write the two-paragraph memo you'd send your lead explaining which one you're shipping and why, in terms of cost, debuggability, and who maintains it.

---

## Rung 6 — [Intermediate] Incremental Loading for Real

**Cluster: watermarks, change tracking, CDC, upsert, idempotency, backfills, and late-arriving data.**

The theory of incremental loading is in [Data Engineering & Warehousing](../data-engineering-warehousing/_index.md); this rung is about how you actually wire it in ADF. The workhorse is the **watermark pattern**: a control table holds the last successfully loaded value per table (a `ModifiedDate`, an identity high-water mark), a Lookup reads it, the source query filters on it, and at the end of a successful load a Stored Procedure activity advances it. The crucial discipline is *advance the watermark only after the sink write has succeeded*, and take the new high-water mark from the source at the start of the run rather than using "now" — otherwise rows written during the run get skipped forever. For file sources, the equivalent is filtering on last-modified time.

Source-side **SQL Change Tracking** and **SQL CDC** give you a real changed-rows feed including deletes, which a `ModifiedDate` watermark cannot do — a soft-deleted or hard-deleted row simply stops appearing, and your warehouse keeps it forever. Separately, and this is the part candidates most often don't know, ADF now has a **top-level Change Data Capture factory resource**: a first-class artifact alongside pipelines and datasets, configured as a guided source → destination mapping with no pipeline authoring. It is notable as the one ADF construct that runs **continuously** rather than in discrete triggered batch runs, with a configurable latency for how often it wakes to look for changes. Don't conflate the two — source-database change tracking is an input mechanism; the CDC resource is an ADF artifact type.

On the sink side, an append-only load duplicates rows on re-run, so the correct pattern is an **upsert/MERGE** keyed on the business key. That's what makes the pipeline **idempotent** — re-runnable with the same parameters and the same result — which is the property that lets an ops person safely hit "rerun" at 2 a.m. without calling you. Backfills follow from the same design: if the pipeline takes a date-window parameter and merges on key, replaying August 3rd is a parameterized run, not a special script. Late-arriving and out-of-order data is where naïve watermarking quietly loses records, and the standard mitigations — a lookback overlap window on the watermark, or moving to change tracking — should be a reflex.

```mermaid
flowchart LR
  A[Lookup: read last watermark] --> B[Lookup: read current max from source]
  B --> C[Copy: rows between old and new watermark to staging]
  C --> D[Stored Procedure: MERGE staging into target]
  D --> E[Stored Procedure: advance watermark]
```
The watermark loop — note that the watermark advances last, only after the merge succeeds.

**Handle:** Build the full watermark loop above for one table, then deliberately kill the pipeline between the Copy and the MERGE and re-run it. If you end up with duplicates or a skipped day, the design is wrong — fix it until a mid-run failure is a non-event.

---

## Rung 7 — [Advanced] Triggers, Scheduling, and Dependency

**Cluster: schedule vs tumbling window vs event triggers, dependency chains, concurrency, and the batch window as a business constraint.**

Three trigger categories cover ADF's scheduling: **schedule triggers** (wall-clock recurrence — every night at 1:00), **tumbling window triggers** (fixed-size, non-overlapping, contiguous time windows, with state and retry semantics per window), and **event-based triggers** (fire on a blob created or deleted event via Event Grid, or on a custom event). The difference between the first two is the one to internalize: a schedule trigger fires and forgets, while a tumbling window trigger *owns a window of time* and knows whether that window succeeded — which is why it can backfill automatically when you set a start date in the past, and why re-running a specific window is a first-class operation.

Tumbling window triggers can also express **dependency**: a trigger can depend on up to five other triggers, including itself. Self-dependency is the pattern that says "the 2:00 window may not start until the 1:00 window has finished," which is exactly what you need when each run's output feeds the next run's input. This gives you a DAG across time windows without building a monolithic mega-pipeline.

Then there's the constraint that dominates everything in a financial shop: **the nightly batch window**. The custodian files land at 11 p.m., the reconciliation must be done and the reports must be on the advisors' desks by 6 a.m., and the source OLTP systems must be left alone by 5 a.m. when the traders arrive. That window is not a technical parameter, it is a business commitment, and it converts every optimization question ("should this ForEach run in parallel?") into a capacity question. The related operational failure to design for is **overrun**: run N is still going when run N+1 is triggered. ADF gives you pipeline **concurrency** limits and activity **timeouts** to control this, and you must decide the policy deliberately — queue the next run, skip it, or alert — because the default behavior is rarely the one the business wants. A pipeline that double-loads because two runs overlapped is a reconciliation break, and reconciliation breaks are what get escalated.

```mermaid
flowchart TD
  T[Tumbling window trigger 01:00 daily] --> P1[Extract custodian files]
  P1 --> P2[Load to staging]
  P2 --> P3[MERGE to warehouse]
  P3 --> P4[Reconciliation checks]
  P4 -->|pass| R[Publish reports by 06:00]
  P4 -->|fail| A[Alert ops - break report]
```
The overnight cycle: every box in this chain competes for the same fixed window.

**Handle:** Take one nightly pipeline and write its operational contract: trigger type and why, the window it must finish inside, its concurrency setting, what happens on overrun, and the timeout on the longest activity. Then compute how much slack you actually have.

---

## Rung 8 — [Advanced] CI/CD and Environments

**Cluster: Git integration, ARM templates, parameterization, Key Vault, and the pain of the factory being the deployment unit.**

A Git-connected factory works on a collaboration branch with feature branches, and the classic flow is that clicking **Publish** in the UI generates ARM templates into an **`adf_publish` branch** (default name, configurable), which a release pipeline then deploys to test and prod. That mechanism still exists and is still the default. But the **currently recommended pattern bypasses the manual Publish click**: a build pipeline uses the `@microsoft/azure-data-factory-utilities` (ADFUtilities) npm package to validate resources and generate the ARM templates **directly from the collaboration branch** as a build artifact, triggered automatically on commit to main; a release pipeline then runs ARM Template Deployment tasks (or the GitHub Actions equivalents — both are documented paths) against each environment. Knowing both — that `adf_publish` is the default and that generating from source is the recommendation — is a sharp differentiator, because most candidates only know the click.

Parameterization is the whole game for environments. Every environment-specific value — server names, storage account URLs, function endpoints, Key Vault secret names — must be an ARM template parameter, never a hardcoded string. **Global parameters** give you factory-scoped values you can reference in expressions, and they're one of the ADF features that Synapse Pipelines lacks. Secrets belong in **Azure Key Vault** referenced through a Key Vault linked service, so the ARM template ships a *reference* and never a credential. For deployment identity, prefer a user-assigned managed identity with workload identity federation over stored service-principal secrets. See [Secrets Management](../secrets-management/_index.md) and [CI/CD Pipelines](../cicd-pipelines/_index.md) for the general discipline; this rung is about the ADF-specific shape.

The pain point worth naming out loud, because it's what an experienced interviewer probes: **the factory is the deployment unit.** ARM deployment ships the whole factory's resource set, so one team member's half-finished pipeline in the collaboration branch can go out with your fix. There is no per-pipeline release. Teams cope by splitting into multiple factories along ownership or lifecycle boundaries, by disciplined feature-branch hygiene, and by keeping the collaboration branch always-deployable. Triggers add a second sharp edge: they must generally be stopped before deployment and restarted after, which is why real ADF release pipelines have pre- and post-deployment steps that most tutorials skip.

**Handle:** Stand up dev → test → prod for one factory: Git-connected dev, an ARM template generated from the collaboration branch by a build pipeline, every environment-specific value parameterized, secrets via Key Vault, and pre/post steps that stop and restart triggers. Then deploy a change end-to-end without touching the portal in test or prod.

---

## Rung 9 — [Expert] Monitoring, Failure Handling, and Operations

**Cluster: pipeline vs activity runs, retries, dependency conditions, alerting, Log Analytics, and building a run an operations owner can trust.**

ADF's monitoring model distinguishes **pipeline runs** from **activity runs**, and you navigate from the former to the latter. Crucially, ADF's own retained run history is limited — **45 days** by default — which means it is not your audit trail. Azure Monitor collects platform metrics automatically with no configuration, but for anything beyond basic health you must configure **diagnostic settings** on the factory to route logs and metrics to a **Log Analytics workspace** (or storage, or Event Hub). Once there you can write KQL across factories, retain for as long as compliance requires, and build the dashboards a regulated firm's audit will ask for. In a wealth-management shop, "we can only see 45 days" is not an acceptable answer to an auditor.

The mechanics of failure handling are more subtle than they look. Activities have **retry counts and intervals** and **timeouts**, and both need deliberate values: a transient network blip on the SHIR deserves retries, but a stored procedure that deadlocks 40 times deserves to fail loudly. The **dependency conditions** on the arrows between activities — Success, Failure, Completion, Skipped — form a small logic language, and the classic gotcha is that a pipeline with a Failure path leading to a successful "log the error" activity can report **overall success** when the real work failed. If you want the pipeline to fail after handling an error, you need an explicit failure step. Understanding how skipped branches propagate is the difference between a monitoring dashboard that tells the truth and one that lies green.

Operationally, **rerun from failed activity** is the feature that makes long pipelines survivable — it's why idempotency (Rung 6) is not academic. And the highest-value thing you can build in this whole guide is a run that a **non-technical operations owner can trust**: a status table or dashboard written by the pipeline itself showing per-table row counts loaded, reconciliation results, duration versus the batch window, and a single unambiguous red/green; alerts that fire on the *business* condition (the load finished but only brought 12 rows when it normally brings 400,000) rather than only on exceptions; and a documented runbook for "what to do when it's red." See [SLOs and Alerting](../slos-and-alerting/_index.md) and [Incident Response](../incident-response/_index.md) for the general discipline.

```mermaid
flowchart LR
  C[Copy activity] -->|Success| M[MERGE proc]
  C -->|Failure| L[Log error to control table]
  L --> F[Fail activity - explicit]
  M --> W[Advance watermark]
```
A Failure branch that only logs will report the pipeline as succeeded — the explicit fail step is what keeps the dashboard honest.

**Handle:** Instrument one nightly pipeline end to end: diagnostic settings to Log Analytics, retry/timeout values you can justify per activity, a Failure path that logs *and* fails, an Azure Monitor alert on a business condition rather than an exception, and a one-page runbook an ops person could follow at 2 a.m. without calling you.

---

## Rung 10 — [Master] Architecture and Judgment

**Cluster: ADF vs Synapse Pipelines vs Fabric Data Factory vs Airflow vs dbt vs Databricks Workflows; inherited SSIS estates; and designing for a regulated firm where reconciliation dominates.**

Start with the product landscape, because it is the most-confused thing in this space and getting it right is a credibility marker. **Synapse Pipelines share the same underlying orchestration engine as ADF** — same activity types, same visual designer, same data-flow expression language. It is ADF's pipeline engine embedded in a Synapse workspace, with a few ADF-only features missing (global parameters, some connector types). It is not a different orchestration model. **Microsoft Fabric Data Factory** is the SaaS-native next generation: it runs inside a Fabric workspace on Fabric capacity units rather than ADF's pay-per-activity/ARM model, and it is where Microsoft's active engineering is going — new connectors, Dataflow Gen2, Copilot integration land there first. ADF itself is **supported, generally available, billable, with no announced retirement date** — but investment has clearly shifted; Microsoft publishes guidance for migrating ADF and Synapse Pipelines *to* Fabric and none for the reverse. The honest, defensible framing is: **ADF is supported but not strategic. Existing estates aren't being forced off; net-new work is steered to Fabric. Expect a multi-year glide path, the same shape as SSIS → ADF a decade ago.** Do not claim an EOL date. Do not call it deprecated.

Against the non-Microsoft field: **Airflow** wins when orchestration logic is genuinely complex and your team writes Python — ADF's expression language is deliberately limited and fights you past a certain complexity. **dbt** wins for in-warehouse transformation with lineage and tests, and pairs with ADF perfectly well (ADF does the movement, dbt does the transform). **Databricks Workflows** wins when the center of gravity is already Spark and notebooks. ADF wins on breadth of connectors, on reaching into on-prem networks via SHIR, on being the thing the Azure-shop DBAs and the enterprise-agreement procurement process already accept, and on hosting SSIS. **ADF is the wrong tool** when your transforms are complex enough to want real code, when you need sub-minute latency across the board (batch triggers are the model; the CDC resource is the exception), or when your team has no Azure footprint and you'd be adopting a cloud to get an orchestrator.

On an **inherited SSIS estate**, the decision is per-package, not per-estate, and it follows a phased methodology: inventory → classify → architect → convert → validate → cutover. Lift to Azure-SSIS IR when the package works, is understood, has low change velocity, and the cost of rewriting exceeds the cost of hosting it. Rewrite when the package is already breaking, when nobody understands it, when it depends on components that won't survive the move, or when it sits on a critical path you'll need to change repeatedly. The strategic point to make out loud: lifting buys time but does not reduce the estate — you now have two ETL technologies to staff, and if the plan doesn't include a decommissioning path, you've made the problem permanent.

Finally, the shape of the thing for a **regulated wealth-management firm**. Here reconciliation, auditability, and the overnight cycle dominate every technical choice, and they push in a consistent direction: prefer boring, inspectable technology (stored procedures over Spark data flows) because auditors and DBAs must both read it; retain lineage and run history far past ADF's 45-day window (Log Analytics, plus a control/audit schema the pipeline writes to itself); make every load idempotent and every failure re-runnable, because the batch window has no room for a full restart; treat position and transaction counts tying out to the custodian file as a **pipeline-failing test**, not a downstream report; and be careful with PII and client data at every hop — staging blobs are a data-classification surface, not a scratch directory ([Data Privacy & PII Lifecycle](../data-privacy-pii-lifecycle/_index.md)). The politics matter too: in these shops the person who can explain the pipeline to a compliance officer has more influence than the person with the cleverest architecture, and "we can prove what this number came from" beats "it's faster" every single time.

**Handle:** Write the two-page architecture memo for a wealth-management firm modernizing an SSIS estate onto Azure: which packages lift and which rewrite and why, where transformation lives, the SHIR and network posture, the nightly cycle and its slack, the audit/lineage story, the CI/CD model, and an explicit paragraph on ADF versus Fabric Data Factory that neither overclaims ADF's future nor pretends it's dead.
