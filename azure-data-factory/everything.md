Azure Data Factory. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/high-level-lesson.md)
5. [What Adf Is Object Model](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/lessons/L01-what-adf-is-object-model.md)
6. [Integration Runtimes](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/lessons/L02-integration-runtimes.md)
7. [Copy Activity](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/lessons/L03-copy-activity.md)
8. [Control Flow Metadata Driven](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/lessons/L04-control-flow-metadata-driven.md)
9. [Transformation Options](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/lessons/L05-transformation-options.md)
10. [Incremental Loading](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/lessons/L06-incremental-loading.md)
11. [Triggers And Scheduling](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/lessons/L07-triggers-and-scheduling.md)
12. [Cicd And Environments](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/lessons/L08-cicd-and-environments.md)
13. [Monitoring And Operations](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/lessons/L09-monitoring-and-operations.md)
14. [Architecture And Judgment](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/lessons/L10-architecture-and-judgment.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/azure-data-factory/dictionary.md)


Part 1. Index.

Azure Data Factory.

This guide is for a senior.NET/SQL engineer with strong relational database instincts and zero prior Azure Data Factory (ADF) experience, headed toward defending an enterprise Azure ETL architecture in a regulated wealth management shop. It assumes you already know SQL, transactions, and batch processing tradeoffs cold, what it teaches is ADF's object model, its enterprise integration surface (SHIR, SSIS lift and shift, stored proc transforms), and the operational and CI/CD discipline a regulated shop demands.

This is the enterprise Microsoft ETL stack, not the modern startup ELT stack. Where./data engineering warehousing/ index.md covers the conceptual theory of extract/load/transform and the modern ELT plus dbt pattern, this guide covers the specific, real syntax mechanics of ADF pipelines, triggers, integration runtimes, and the nightly batch, on prem connected, audit and compliance bound world that a wealth management engagement actually lives in. Read that guide for the "why" of incremental loads and warehouse modeling; read this one for the "how" in ADF's object model and expression language.

Start here./rubric.md, how mastery at each rung is graded; check here before and after a lesson to know what "done" looks like./concepts.md, the core mental models (orchestrator not compute engine, linked service vs dataset, the factory as deployment unit) laid out on their own, without lesson pacing./high level lesson.md, a single pass overview of the whole ladder for a refresher or a pre interview skim./dictionary.md, quick lookup for ADF specific terms and real expression language syntax when you forget the exact form./tools.md, the portal, Git integration, ADFUtilities, and monitoring surfaces you'll actually click through./debug.md, common failure signatures (type mapping drift, ForEach concurrency stalls, silent success behind a Failure branch) and how to diagnose them.

The ladder.

Companion guides./data engineering warehousing/ index.md, the conceptual ETL/ELT and warehouse modeling theory this guide assumes and does not re teach./sql server/ index.md, the stored proc transform target and control table source that ADF orchestrates against in this stack./query optimization/ index.md, needed when a Copy or MERGE step is slow and the bottleneck is the SQL side, not ADF./data modeling/ index.md, for designing the staging and target schemas ADF pipelines load into./database migrations schema evolution/ index.md, for handling source or target schema drift that breaks a Copy or MERGE contract./cicd pipelines/ index.md, the general CI/CD discipline that L08 applies specifically to ADF's Git and ARM release flow./secrets management/ index.md, Key Vault linked services and managed identity patterns referenced in L08./reporting and analytics backend/ index.md, the downstream consumer of the data ADF loads, relevant when the nightly batch window is driven by a reporting deadline.


Part 2. Rubric.

Azure Data Factory, Self Assessment Rubric (1, 10).

Rate yourself by what you could build, debug, or defend in front of a skeptical lead ETL developer at a wealth management firm who has been running this stack for eight years and has been burned by consultants. Not by whether you've watched a demo. The single sharpest tell of real ADF experience is this: when a pipeline fails, does your hand go to the monitoring blade and the activity's error output before it goes to the designer? People who have only built ADF pipelines edit; people who have supported them investigate first.

Second tell, and it's the one that separates the top half of this rubric from the bottom: whether you instinctively ask "what happens when this re runs?" before you ask "does this work?" ADF's entire operational model, retries, rerun from failed activity, tumbling window backfills, the 2 a.m. ops person hitting the button, assumes idempotency. Someone who doesn't think in re runs will build pipelines that work perfectly in the demo and produce duplicate positions in production.

Score yourself honestly. Everything above your true rung is your curriculum, and in an interview the only fatal answer is one you delivered confidently at a level you haven't actually reached.


Part 3. Concepts.

Azure Data Factory, Concepts Ladder.

This guide is about the enterprise Microsoft data stack, and it is deliberately a different animal from Data Engineering & Warehousing. That guide teaches the modern startup pattern: ELT first, land raw data in Snowflake or BigQuery, transform with dbt, orchestrate with Airflow, everything code first in a Python repo. This guide teaches the world you walk into at a wealth management firm, an insurer, a hospital system, or a manufacturer: Azure Data Factory (ADF) orchestrating Copy activities that reach through a self hosted integration runtime into an on prem SQL Server behind a corporate firewall, transforms written as stored procedures because that's what the DBAs can read, a pile of inherited SSIS packages nobody wants to touch, a nightly batch window that is a hard business constraint rather than a nice to have, and a reconciliation culture where "the numbers must tie out to the custodian file" outranks every elegant architecture you might propose.

Read the companion guide for the theory, ETL vs ELT, dimensional modeling, star schemas, watermarks as a concept. This guide does not re teach any of that. It teaches the tool, its failure modes, its cost model, and the politics of the shops that run it. Where the two overlap I will point across rather than repeat. Adjacent guides that carry real load here: SQL Server for everything on the source and sink side, CI/CD Pipelines and Environments for the release story, Secrets Management for Key Vault, and Incident Response for the 3 a.m. pager.

One framing to carry the whole way up: ADF is an orchestrator, not a compute engine. It moves bytes and it tells other systems to do work. Almost every design mistake in ADF comes from forgetting that and trying to make the factory do the thinking.

Rung 1, Beginner What ADF Actually Is, and Its Object Model.

Cluster: factory, pipeline, activity, dataset, linked service, integration runtime, and the JSON underneath the drag and drop.

Azure Data Factory is Azure's managed data integration service. The mental model that unlocks everything else: a factory is the top level Azure resource, a management container. Inside it, a pipeline is a logical grouping of activities that together do a job. An activity is one step, a Copy activity, a Lookup, a ForEach, an Execute Pipeline, a Stored Procedure activity, a Data Flow activity, a Web activity. Microsoft still documents three broad classes of activity: data movement, data transformation, and control flow. A linked service is the connection string shaped object that says how to reach an external system, a SQL Server, a storage account, a REST endpoint. A dataset is a named pointer to specific data inside that system, a table, a folder, a file pattern, layered on top of a linked service with format and schema. And an integration runtime (IR) is the compute that actually executes the movement or dispatches the activity. Linked service = the address; dataset = the thing at that address; IR = the truck that drives there.

The visual designer in the Azure portal is a pleasant lie. Every object you drag is persisted as a JSON document, and once the factory is connected to Git those JSON documents are the actual artifact, reviewable in a pull request, diffable, deployable. Senior engineers who come from application code often try to fight the designer; the winning move is the opposite. Author in the UI because it validates expressions and gives you a debug run, but read the JSON because that's where you'll see the parameter binding you got wrong, and that's what your reviewer sees. This is also why "the factory is the deployment unit" (Rung 8) hurts later: everything lives in one resource, so everything ships together unless you plan for it.

What breaks without this rung: people build a pipeline that "works" and then cannot explain why moving it to another environment broke it, because they never internalized that the dataset's connection came from a linked service whose value is environment specific.

Handle: In a dev factory, build a pipeline with a single Copy activity that moves one CSV from Blob Storage into a SQL table. Then open the JSON view for the pipeline, the two datasets, and the two linked services, and be able to point at exactly which file would need to change to repoint this at a different server.

Rung 2, Novice Integration Runtimes, The Piece That Makes or Breaks the Engagement.

Cluster: Azure IR, self hosted IR, Azure SSIS IR, where the compute actually lives, and what the network team has to agree to.

There are three IR types and the distinction is not academic. Azure IR is fully managed serverless compute: cloud to cloud movement, activity dispatch, and Mapping Data Flow execution. Self hosted IR (SHIR) is a Windows service you install on a VM or physical box inside the customer's network, and it is the standard mechanism for reaching data behind a firewall, the on prem SQL Server, the file share, the legacy Oracle box. Azure SSIS IR is dedicated managed compute that hosts the SSIS runtime so existing SSIS packages can be lifted into Azure and run more or less as is.

On any real enterprise engagement, the SHIR is the thing that decides whether the project ships on time. It makes outbound connections to Azure, you do not open inbound firewall holes for it, but it still requires the network team's blessing, a service account with the right SQL permissions, a box with enough memory and disk for staging, a patching owner, and a monitoring story for "the SHIR node went offline and every pipeline silently queued." It can be registered as a cluster of multiple nodes (documented up to four) for high availability; going to two or more nodes syncs credentials and configuration across nodes and lets a single Copy activity fan out across nodes, which is the standard answer to the concurrency ceiling of a single node. Credentials can be stored encrypted on the node itself rather than in the cloud, which is a point regulated shops care about a lot.

Azure SSIS IR deserves a careful posture, because it's the most likely place to say something dated in an interview. It is still supported as of 2026, with no announced retirement date for it or for SSIS itself, SSIS continues to ship with SQL Server. But it receives essentially no new functional investment; it is the supported lift and shift path for an existing estate, not the place to start new ETL development. "Supported, not strategic" is the defensible phrasing.

Handle: Write the one page ask you would hand a network/infrastructure team to get a SHIR installed: which box, which OS, outbound connectivity requirements, the service account and its SQL permissions, node count and why, who patches it, and what alert fires when it goes offline.

Rung 3, Novice The Copy Activity in Earnest.

Cluster: the single most used activity in the product, and all the knobs that separate a demo from a production load.

The Copy activity reads from a source and writes to a sink. That sentence hides a lot. You choose connectors on both ends, and you decide how columns map, implicit mapping by name, or explicit mapping you author when the source's CUST NM needs to land in CustomerName. Type mapping is where silent damage happens: a source flowing into a sink float will not error, it will quietly lose money precision, and in a wealth management shop that is a reportable defect rather than a bug.

The knobs that matter in practice: staged copy, where data lands in an interim blob location before being loaded into the sink, which is what enables bulk load paths into SQL family sinks and is often dramatically faster than row by row inserts. Bulk load mechanisms (PolyBase and COPY INTO on the Synapse SQL side) exist precisely because inserting a hundred million rows one batch at a time is not a strategy. Parallelism and Data Integration Units (DIUs) control how much throughput ADF throws at the copy, more is not free, and more is not always faster when the bottleneck is the source server's ability to hand you rows. Fault tolerance lets you skip incompatible rows and log them to a file instead of failing the whole run, which is a business decision disguised as a checkbox: skipping is right for a marketing feed and catastrophically wrong for a positions file that must reconcile.

Binary copy (move the file, don't interpret it) versus tabular copy (parse rows and columns) is a distinction worth internalizing early, the fastest way to move a pile of files is to not parse them at all.

Handle: Build a Copy activity that loads a large table from on prem SQL Server to Azure SQL using staged copy, with explicit column mapping and fault tolerance writing skipped rows to blob. Then articulate, for your specific dataset, whether skipping rows is acceptable, and if not, what you do instead.

Rung 4, Intermediate Control Flow and the Metadata Driven Pipeline.

Cluster: parameters, variables, the expression language, and the pattern that replaces fifty hand built pipelines with one.

ADF's expression language is what turns a static pipeline into a program. Parameters are set at invocation and immutable during the run; variables are mutable within the run via a Set Variable activity. Expressions reference them with syntax, for a parameter, for a variable, to reach into a previous activity's output, and string interpolation inside a larger literal with. The control activities are the language's statements: Lookup to fetch a configuration row or a small result set, ForEach to iterate a collection, If Condition and Switch to branch, Until to loop, Execute Pipeline to call a child pipeline, Web and Webhook to reach out to HTTP endpoints.

The payoff is the metadata driven pipeline, the single most valuable pattern in enterprise ADF. Instead of building one pipeline per table, you build a control table in SQL, one row per table to load, with source name, sink name, load type, watermark column, and one pipeline that Lookups that table, ForEach's over the result, and passes each row's values as parameters into a parameterized child pipeline. Fifty tables become one pipeline plus fifty rows of configuration. Onboarding table fifty one becomes an INSERT statement, not a pull request.

The trap in ForEach is the parallelism setting. ForEach runs in parallel by default with a configurable batch count, and the sequential checkbox exists for a reason. Twenty parallel Copy activities all hammering the same on prem SQL Server through one SHIR node will not go twenty times faster, it will saturate the source, blow out the SHIR's memory, and produce a run that's slower and less predictable than the sequential version. Parallelism is a resource allocation decision about the source, not a speed dial.

Handle: Build the metadata driven skeleton: a dbo.EtlControl table, a parent pipeline with Lookup becomes ForEach becomes Execute Pipeline, and a parameterized child that copies any one table. Prove it by adding a new table with an INSERT and nothing else.

Rung 5, Intermediate Transformation Options and How to Choose.

Cluster: Mapping Data Flows, Copy plus stored procedure, notebook activities, Functions, and the cost and debuggability tradeoffs that decide it.

ADF gives you several places to put transformation logic, and choosing badly is the most expensive mistake in the product. Mapping Data Flows are the no code visual transformation surface, joins, aggregates, derived columns, pivots, surrogate keys, and they are genuinely capable. What people miss is what's underneath: a Mapping Data Flow is an activity in a pipeline, but the work executes on a scaled out Apache Spark cluster that ADF provisions and tears down for you. Billing is on vCore hours of that cluster, it includes cluster warm up time and any debug session you leave open, the time to live setting keeps a cluster warm across runs but keeps billing while warm, and there is a meaningful minimum cluster footprint. The practical consequence: a trivially small data flow can be startlingly expensive relative to the work it does, because you're paying for a Spark cluster to transform four thousand rows.

Copy plus stored procedure is what most enterprise shops actually run, and in a SQL Server house it is usually the right answer. Land the raw data into a staging table with a Copy activity, then invoke a Stored Procedure activity that does the MERGE, the type conversion, the business rules. The transformation is then plain T SQL: your DBAs can read it, it's version controlled in the database project, it's testable outside ADF, it runs on compute you already pay for, and when it's wrong you debug it with a query window rather than a Spark job graph. The cost difference against Mapping Data Flows is frequently an order of magnitude.

The other two options are for when the work genuinely doesn't belong in SQL. A Databricks or Synapse notebook activity is right for real data science scale work or complex non relational processing. An Azure Function activity is right for a small piece of bespoke logic, calling a vendor API, decrypting a file, that neither SQL nor Spark should be doing. The decision heuristic that survives interviews: push the transform to where the data already lives and where the people who maintain it already work. In a wealth management shop with a strong SQL Server team and modest data volumes, that's almost always a stored procedure.

Handle: Take a transformation you'd naturally build as a Mapping Data Flow, a join plus an aggregate plus a type cleanup, and implement it both ways. Then write the two paragraph memo you'd send your lead explaining which one you're shipping and why, in terms of cost, debuggability, and who maintains it.

Rung 6, Intermediate Incremental Loading for Real.

Cluster: watermarks, change tracking, CDC, upsert, idempotency, backfills, and late arriving data.

The theory of incremental loading is in Data Engineering & Warehousing; this rung is about how you actually wire it in ADF. The workhorse is the watermark pattern: a control table holds the last successfully loaded value per table (a ModifiedDate, an identity high water mark), a Lookup reads it, the source query filters on it, and at the end of a successful load a Stored Procedure activity advances it. The crucial discipline is advance the watermark only after the sink write has succeeded, and take the new high water mark from the source at the start of the run rather than using "now", otherwise rows written during the run get skipped forever. For file sources, the equivalent is filtering on last modified time.

Source side SQL Change Tracking and SQL CDC give you a real changed rows feed including deletes, which a ModifiedDate watermark cannot do, a soft deleted or hard deleted row simply stops appearing, and your warehouse keeps it forever. Separately, and this is the part candidates most often don't know, ADF now has a top level Change Data Capture factory resource: a first class artifact alongside pipelines and datasets, configured as a guided source becomes destination mapping with no pipeline authoring. It is notable as the one ADF construct that runs continuously rather than in discrete triggered batch runs, with a configurable latency for how often it wakes to look for changes. Don't conflate the two, source database change tracking is an input mechanism; the CDC resource is an ADF artifact type.

On the sink side, an append only load duplicates rows on re run, so the correct pattern is an upsert/MERGE keyed on the business key. That's what makes the pipeline idempotent, re runnable with the same parameters and the same result, which is the property that lets an ops person safely hit "rerun" at 2 a.m. without calling you. Backfills follow from the same design: if the pipeline takes a date window parameter and merges on key, replaying August 3rd is a parameterized run, not a special script. Late arriving and out of order data is where naïve watermarking quietly loses records, and the standard mitigations, a lookback overlap window on the watermark, or moving to change tracking, should be a reflex.

The watermark loop, note that the watermark advances last, only after the merge succeeds.

Handle: Build the full watermark loop above for one table, then deliberately kill the pipeline between the Copy and the MERGE and re run it. If you end up with duplicates or a skipped day, the design is wrong, fix it until a mid run failure is a non event.

Rung 7, Advanced Triggers, Scheduling, and Dependency.

Cluster: schedule vs tumbling window vs event triggers, dependency chains, concurrency, and the batch window as a business constraint.

Three trigger categories cover ADF's scheduling: schedule triggers (wall clock recurrence, every night at 1:00), tumbling window triggers (fixed size, non overlapping, contiguous time windows, with state and retry semantics per window), and event based triggers (fire on a blob created or deleted event via Event Grid, or on a custom event). The difference between the first two is the one to internalize: a schedule trigger fires and forgets, while a tumbling window trigger owns a window of time and knows whether that window succeeded, which is why it can backfill automatically when you set a start date in the past, and why re running a specific window is a first class operation.

Tumbling window triggers can also express dependency: a trigger can depend on up to five other triggers, including itself. Self dependency is the pattern that says "the 2:00 window may not start until the 1:00 window has finished," which is exactly what you need when each run's output feeds the next run's input. This gives you a DAG across time windows without building a monolithic mega pipeline.

Then there's the constraint that dominates everything in a financial shop: the nightly batch window. The custodian files land at 11 p.m., the reconciliation must be done and the reports must be on the advisors' desks by 6 a.m., and the source OLTP systems must be left alone by 5 a.m. when the traders arrive. That window is not a technical parameter, it is a business commitment, and it converts every optimization question ("should this ForEach run in parallel?") into a capacity question. The related operational failure to design for is overrun: run N is still going when run N+1 is triggered. ADF gives you pipeline concurrency limits and activity timeouts to control this, and you must decide the policy deliberately, queue the next run, skip it, or alert, because the default behavior is rarely the one the business wants. A pipeline that double loads because two runs overlapped is a reconciliation break, and reconciliation breaks are what get escalated.

The overnight cycle: every box in this chain competes for the same fixed window.

Handle: Take one nightly pipeline and write its operational contract: trigger type and why, the window it must finish inside, its concurrency setting, what happens on overrun, and the timeout on the longest activity. Then compute how much slack you actually have.

Rung 8, Advanced CI/CD and Environments.

Cluster: Git integration, ARM templates, parameterization, Key Vault, and the pain of the factory being the deployment unit.

A Git connected factory works on a collaboration branch with feature branches, and the classic flow is that clicking Publish in the UI generates ARM templates into an adf publish branch (default name, configurable), which a release pipeline then deploys to test and prod. That mechanism still exists and is still the default. But the currently recommended pattern bypasses the manual Publish click: a build pipeline uses the (ADFUtilities) npm package to validate resources and generate the ARM templates directly from the collaboration branch as a build artifact, triggered automatically on commit to main; a release pipeline then runs ARM Template Deployment tasks (or the GitHub Actions equivalents, both are documented paths) against each environment. Knowing both, that adf publish is the default and that generating from source is the recommendation, is a sharp differentiator, because most candidates only know the click.

Parameterization is the whole game for environments. Every environment specific value, server names, storage account URLs, function endpoints, Key Vault secret names, must be an ARM template parameter, never a hardcoded string. Global parameters give you factory scoped values you can reference in expressions, and they're one of the ADF features that Synapse Pipelines lacks. Secrets belong in Azure Key Vault referenced through a Key Vault linked service, so the ARM template ships a reference and never a credential. For deployment identity, prefer a user assigned managed identity with workload identity federation over stored service principal secrets. See Secrets Management and CI/CD Pipelines for the general discipline; this rung is about the ADF specific shape.

The pain point worth naming out loud, because it's what an experienced interviewer probes: the factory is the deployment unit. ARM deployment ships the whole factory's resource set, so one team member's half finished pipeline in the collaboration branch can go out with your fix. There is no per pipeline release. Teams cope by splitting into multiple factories along ownership or lifecycle boundaries, by disciplined feature branch hygiene, and by keeping the collaboration branch always deployable. Triggers add a second sharp edge: they must generally be stopped before deployment and restarted after, which is why real ADF release pipelines have pre and post deployment steps that most tutorials skip.

Handle: Stand up dev becomes test becomes prod for one factory: Git connected dev, an ARM template generated from the collaboration branch by a build pipeline, every environment specific value parameterized, secrets via Key Vault, and pre/post steps that stop and restart triggers. Then deploy a change end to end without touching the portal in test or prod.

Rung 9, Expert Monitoring, Failure Handling, and Operations.

Cluster: pipeline vs activity runs, retries, dependency conditions, alerting, Log Analytics, and building a run an operations owner can trust.

ADF's monitoring model distinguishes pipeline runs from activity runs, and you navigate from the former to the latter. Crucially, ADF's own retained run history is limited, 45 days by default, which means it is not your audit trail. Azure Monitor collects platform metrics automatically with no configuration, but for anything beyond basic health you must configure diagnostic settings on the factory to route logs and metrics to a Log Analytics workspace (or storage, or Event Hub). Once there you can write KQL across factories, retain for as long as compliance requires, and build the dashboards a regulated firm's audit will ask for. In a wealth management shop, "we can only see 45 days" is not an acceptable answer to an auditor.

The mechanics of failure handling are more subtle than they look. Activities have retry counts and intervals and timeouts, and both need deliberate values: a transient network blip on the SHIR deserves retries, but a stored procedure that deadlocks 40 times deserves to fail loudly. The dependency conditions on the arrows between activities, Success, Failure, Completion, Skipped, form a small logic language, and the classic gotcha is that a pipeline with a Failure path leading to a successful "log the error" activity can report overall success when the real work failed. If you want the pipeline to fail after handling an error, you need an explicit failure step. Understanding how skipped branches propagate is the difference between a monitoring dashboard that tells the truth and one that lies green.

Operationally, rerun from failed activity is the feature that makes long pipelines survivable, it's why idempotency (Rung 6) is not academic. And the highest value thing you can build in this whole guide is a run that a non technical operations owner can trust: a status table or dashboard written by the pipeline itself showing per table row counts loaded, reconciliation results, duration versus the batch window, and a single unambiguous red/green; alerts that fire on the business condition (the load finished but only brought 12 rows when it normally brings 400,000) rather than only on exceptions; and a documented runbook for "what to do when it's red." See SLOs and Alerting and Incident Response for the general discipline.

A Failure branch that only logs will report the pipeline as succeeded, the explicit fail step is what keeps the dashboard honest.

Handle: Instrument one nightly pipeline end to end: diagnostic settings to Log Analytics, retry/timeout values you can justify per activity, a Failure path that logs and fails, an Azure Monitor alert on a business condition rather than an exception, and a one page runbook an ops person could follow at 2 a.m. without calling you.

Rung 10, Master Architecture and Judgment.

Cluster: ADF vs Synapse Pipelines vs Fabric Data Factory vs Airflow vs dbt vs Databricks Workflows; inherited SSIS estates; and designing for a regulated firm where reconciliation dominates.

Start with the product landscape, because it is the most confused thing in this space and getting it right is a credibility marker. Synapse Pipelines share the same underlying orchestration engine as ADF, same activity types, same visual designer, same data flow expression language. It is ADF's pipeline engine embedded in a Synapse workspace, with a few ADF only features missing (global parameters, some connector types). It is not a different orchestration model. Microsoft Fabric Data Factory is the SaaS native next generation: it runs inside a Fabric workspace on Fabric capacity units rather than ADF's pay per activity/ARM model, and it is where Microsoft's active engineering is going, new connectors, Dataflow Gen2, Copilot integration land there first. ADF itself is supported, generally available, billable, with no announced retirement date, but investment has clearly shifted; Microsoft publishes guidance for migrating ADF and Synapse Pipelines to Fabric and none for the reverse. The honest, defensible framing is: ADF is supported but not strategic. Existing estates aren't being forced off; net new work is steered to Fabric. Expect a multi year glide path, the same shape as SSIS becomes ADF a decade ago. Do not claim an EOL date. Do not call it deprecated.

Against the non Microsoft field: Airflow wins when orchestration logic is genuinely complex and your team writes Python, ADF's expression language is deliberately limited and fights you past a certain complexity. dbt wins for in warehouse transformation with lineage and tests, and pairs with ADF perfectly well (ADF does the movement, dbt does the transform). Databricks Workflows wins when the center of gravity is already Spark and notebooks. ADF wins on breadth of connectors, on reaching into on prem networks via SHIR, on being the thing the Azure shop DBAs and the enterprise agreement procurement process already accept, and on hosting SSIS. ADF is the wrong tool when your transforms are complex enough to want real code, when you need sub minute latency across the board (batch triggers are the model; the CDC resource is the exception), or when your team has no Azure footprint and you'd be adopting a cloud to get an orchestrator.

On an inherited SSIS estate, the decision is per package, not per estate, and it follows a phased methodology: inventory becomes classify becomes architect becomes convert becomes validate becomes cutover. Lift to Azure SSIS IR when the package works, is understood, has low change velocity, and the cost of rewriting exceeds the cost of hosting it. Rewrite when the package is already breaking, when nobody understands it, when it depends on components that won't survive the move, or when it sits on a critical path you'll need to change repeatedly. The strategic point to make out loud: lifting buys time but does not reduce the estate, you now have two ETL technologies to staff, and if the plan doesn't include a decommissioning path, you've made the problem permanent.

Finally, the shape of the thing for a regulated wealth management firm. Here reconciliation, auditability, and the overnight cycle dominate every technical choice, and they push in a consistent direction: prefer boring, inspectable technology (stored procedures over Spark data flows) because auditors and DBAs must both read it; retain lineage and run history far past ADF's 45 day window (Log Analytics, plus a control/audit schema the pipeline writes to itself); make every load idempotent and every failure re runnable, because the batch window has no room for a full restart; treat position and transaction counts tying out to the custodian file as a pipeline failing test, not a downstream report; and be careful with PII and client data at every hop, staging blobs are a data classification surface, not a scratch directory (Data Privacy & PII Lifecycle). The politics matter too: in these shops the person who can explain the pipeline to a compliance officer has more influence than the person with the cleverest architecture, and "we can prove what this number came from" beats "it's faster" every single time.

Handle: Write the two page architecture memo for a wealth management firm modernizing an SSIS estate onto Azure: which packages lift and which rewrite and why, where transformation lives, the SHIR and network posture, the nightly cycle and its slack, the audit/lineage story, the CI/CD model, and an explicit paragraph on ADF versus Fabric Data Factory that neither overclaims ADF's future nor pretends it's dead.


Part 4. High Level Lesson.

Azure Data Factory: The Whole Ladder, One Sitting.

Orientation.

You already know SQL cold. You've never touched Azure Data Factory (ADF). This file is the entire study ladder compressed into one read aloud pass, in rung order, so you can absorb it on a walk and then quiz yourself against it. It exists because a specific job wants "hands on ADF experience" and "designing and supporting ETL processes" inside a Wealth Management shop, and that phrase is the sharpest filter standing between you and the next round.

One framing thing up front, because it will save you from sounding like you learned this from a five year old blog post. There is a sibling guide in this library called that teaches the modern startup data stack: ELT first pipelines, dbt for in warehouse transforms, Airflow for orchestration, Snowflake or BigQuery as the target. That guide is conceptually excellent and this one will not repeat its theory of dimensional modeling or the ETL vs ELT debate. Go there if you want that grounding. This guide is the other world: the enterprise Microsoft stack. ADF as the orchestrator, self hosted integration runtimes reaching through a firewall into an on prem SQL Server, inherited SSIS packages nobody wants to touch, stored procedure transforms that a DBA can actually read, nightly batch windows with a hard deadline, and the reconciliation culture of a regulated financial firm where "the numbers didn't tie out" is a bigger sin than "the job was slow." Different vocabulary, different failure modes, different politics. Same underlying instinct you already have from SQL, you're going to lean on it constantly.

Ten parts follow, one per rung. Then a closing section on how to actually talk about this on a screening call, which is the whole point of this file existing.

Part 1 (Beginner), What ADF Actually Is, and Its Object Model.

The single most important reframe: ADF is not a database, not a compute engine, not a transformation language. It is an orchestrator. It moves data from place to place and it triggers other systems to do work, on a schedule or in response to an event. If you're picturing something like a query engine that crunches numbers, delete that picture. Picture instead a very disciplined conductor who doesn't play any instrument themselves, they point at the violin section, then the brass, then cue the lighting board, and everything happens because they said "now."

There are six object types, and every one of them nests into the next in a fixed hierarchy. Learn this hierarchy cold, because every interview question about ADF is secretly a question about which of these six things is responsible for what.

At the top sits the factory, the actual Azure resource you provision. One factory per environment is typical (dev, test, prod), though we'll come back to why this single resource fact bites hard later in the ladder. Inside a factory live pipelines, a pipeline is a logical grouping of activities that together accomplish one task, like "load yesterday's trades into the warehouse." Inside a pipeline are activities, the actual steps. Microsoft still documents three broad classes of activity: data movement (the Copy activity, overwhelmingly, is the workhorse here), data transformation (Data Flow activities, stored procedure calls, Databricks notebook calls), and control flow (ForEach, If Condition, Lookup, Execute Pipeline, things that make decisions and route control rather than move bytes).

Two more objects sit alongside pipelines rather than inside them, and this is where beginners get tangled: the linked service and the dataset. The framing that will save you: a linked service is the address, a dataset is the specific thing sitting at that address. A linked service to a SQL Server holds the connection string, the auth mechanism, the server name, it's "how do I even get to this system." A dataset built on top of that linked service says "and specifically, I mean the dbo.Positions table" or "the file at this blob path with this delimiter." One linked service can back many datasets. If you've ever set up an ODBC connection and then pointed several different queries at it, you already have the right mental model, the connection is reusable infrastructure, the dataset is a specific query's worth of pointing.

The sixth object, integration runtime (IR), is the compute that actually executes the movement and dispatches the activities. It's the thing doing the physical work of hopping the network. We spend all of Part 2 on this because the IR choice is the single highest leverage decision on an enterprise engagement.

One more thing worth knowing before you ever open the portal: the visual designer you'll click around in is a front end over JSON. Every pipeline, dataset, and linked service is, underneath, a JSON document. Once a factory is Git connected, which any serious shop will do, that JSON is the real reviewable artifact. Code review on an ADF pipeline is JSON diff review. This matters because it means "designing ETL processes" in ADF, in practice, means authoring and reviewing JSON that happens to have a nice drag and drop skin over it, not clicking boxes and hoping.

And here's the seed of a constraint that will come back to bite you specifically at the CI/CD rung: the factory is a single Azure resource. That means it is also the unit of deployment. You cannot deploy "just this one pipeline." You deploy the whole factory. Hold that thought, it explains an entire category of enterprise pain later.

Caption: everything in ADF nests under the factory; the linked service is the address, the dataset is the thing at that address.

Part 2 (Novice), Integration Runtimes: Azure, Self Hosted, and SSIS.

If Part 1 was the map, this is the terrain that actually decides whether the project succeeds. Three integration runtime types exist today, and picking the wrong one, or more commonly, not realizing you need the self hosted one until week three, is the classic way an ADF engagement goes sideways.

Azure IR is the default: fully managed, serverless compute that Microsoft runs for you. It handles cloud to cloud data movement, dispatches activities, and executes Data Flows. If your source and sink both live in Azure, Blob Storage to Azure SQL Database, say, Azure IR is all you need, and you'll never think about it again. It's the boring, correct default.

Self hosted IR (SHIR) is the one that matters for a Wealth Management shop, because Wealth Management shops still run their book of record SQL Server on prem, or on a VM that ADF's managed compute cannot reach directly. SHIR is a literal Windows service you install on a machine that sits inside the corporate network, and it works by making outbound only connections back out to the Azure Data Factory control plane. No inbound firewall holes need to be punched, the corporate security team you'll be begging for that install will care about this fact more than almost anything else you tell them. Credentials for reaching the on prem source can be held encrypted locally on that node rather than passed around in the clear.

You can register a SHIR as a cluster of up to four nodes. Going to two or more nodes isn't just redundancy theater, it gives you real high availability (credentials and config sync automatically across nodes) and it lets a single Copy activity fan its work out across multiple nodes, which matters because a single node has a real concurrency ceiling on simultaneous jobs. If you're moving a lot of tables in parallel through one SHIR node and everything is crawling, "add a second node" is a legitimate, not hand wavy answer.

Azure SSIS IR is the third type, and it exists for one purpose: lift and shift. If a shop has years of inherited SSIS packages, and almost every enterprise financial shop does, Azure SSIS IR is dedicated managed compute that hosts the actual SSIS runtime so those packages can execute from inside ADF instead of on a dying on prem SSIS box. Here's the fact that will make you sound current rather than stale in an interview: as of today there is no announced retirement date for SSIS or for Azure SSIS IR, SSIS still ships as part of SQL Server itself. But it is also getting essentially no significant new functional investment; all the energy is going elsewhere in the Microsoft data platform. The honest, defensible phrase is "supported, not strategic." Say that phrase. It signals you know the landscape rather than repeating a rumor you half remember.

One landmine to sidestep explicitly, because it's an easy way to look sloppy: do not confuse Azure SSIS IR with Azure Database Migration Service (classic), which is a different product entirely and is retiring, on March 15, 2026. One is an ongoing execution host for ETL packages with no announced end date; the other is a migration tool with a hard, dated retirement. Conflating them in an interview answer is the kind of mistake that costs you the room.

The practical, hands on experience version of this section, the part that actually answers "have you designed ETL processes", is knowing what you hand to an infrastructure team when you need a SHIR stood up: box sizing (CPU/RAM appropriate to expected concurrency), the OS version, confirmation of outbound connectivity to Azure endpoints, a service account with the right SQL permissions on the source, the node count you want, who owns patching that box going forward, and who gets paged if the SHIR service silently stops and every downstream pipeline starts failing at 2am with a vague network timeout. That last one is not hypothetical, a SHIR node quietly falling over is one of the most common real world ADF incidents, and knowing to ask "who alerts us if this dies" is exactly the kind of operational maturity that separates someone who read the docs from someone who has run this in production.

Part 3 (Novice), The Copy Activity in Earnest.

Past the fifteen minute demo, almost everything an ADF engineer does day to day is variations on the Copy activity. It's the most used activity in the entire product by a wide margin, so it deserves real depth rather than a one line mention.

Every Copy activity has a source connector and a sink connector, and the mapping between them can be implicit (matched by column name, convenient, and dangerous if a source schema drifts) or explicit (you hand map every column, more verbose, but it fails loudly instead of silently when something changes, which is exactly the trade off you want in a regulated shop). The hazard worth internalizing by heart: type mapping problems that don't error. A column landing in a sink typed as float will copy every single row successfully, no exception, no red X in the monitoring view, while quietly discarding precision on every value. In a marketing dashboard that's a rounding error nobody notices. In a positions file for a wealth management client, that is a reportable defect, not a bug ticket. Explicit mapping combined with matching precision on both sides is how you prevent this, and being able to describe this exact failure mode unprompted is a strong signal in an interview.

Staged copy is the next concept: rather than streaming source rows directly into the sink, ADF lands the data first in an interim Blob Storage location, then loads from there into the final destination. Why add a hop? Because it unlocks bulk load paths into SQL family sinks, PolyBase, or the statement on the Synapse SQL side, which ingest from files in a genuinely bulk, set based way. Compare that to row by row or micro batched inserts, and the difference in throughput on a large load is not subtle. Staged copy plus bulk load is the standard pattern anytime you're moving serious volume into a SQL Server or Synapse target.

Parallelism and Data Integration Units (DIUs) are the throughput knobs. It is tempting to think "more DIUs, more parallelism, always faster", and this is the trap. If your bottleneck is the source system's ability to hand you rows, an on prem SQL Server already busy serving the trading desk during the day, reachable only through one SHIR node, throwing more parallelism at the copy just means more concurrent connections hammering an already constrained source, which can make things slower and, worse, less predictable. Throughput tuning in ADF is frequently not an ADF tuning problem at all; it's a "how much can the source actually give you" problem, and knowing to ask that question before touching a slider is the mark of someone who has actually operated one of these pipelines rather than read about them.

Fault tolerance settings, skip a bad row and keep going and log it, versus fail the whole activity on the first bad row, are not a technical default to accept blindly; they are a business decision you should be able to articulate as such. Skipping rows is completely fine for a low stakes marketing contact feed. Skipping rows on a daily positions file that has to tie out to a custodian statement is how you ship a reconciliation break that someone in operations discovers three weeks later during an audit. The right answer is almost always "fail loud" for anything that touches money, and "log and continue" for anything that doesn't.

Last, binary copy (moving files byte for byte with no schema awareness at all, useful for things like PDFs or already formatted extracts) versus tabular copy (schema aware, column mapped, the mode almost everything above this paragraph assumes) is a distinction worth knowing exists, even if you'll spend 95% of your time in tabular mode.

Part 4 (Intermediate), Control Flow and the Metadata Driven Pipeline.

This is where ADF stops being a series of static, hand built pipelines and starts behaving like an actual program. The mechanism is a small expression language plus a handful of control activities, and the payoff is the single most valuable pattern in the entire product for an enterprise shop: metadata driven, config table based pipelines.

First, vocabulary you must have exactly right, because interview questions on this topic are usually precision checks. A parameter is set once, at the moment a pipeline is invoked, and is immutable for the life of that run, think of it like a function argument. A variable is mutable during a run via the Set Variable activity, think of it like a local variable you can reassign as you go. Confusing these two in an answer is an immediate tell that you've only skimmed the docs.

The expression language itself uses real, specific syntax, memorize the shapes, not just the concept:

And string interpolation inside a larger literal uses the form, for example a dataset's file path might be built as, where everything outside the braces is literal text and everything inside is evaluated.

The control activities that matter most: Lookup (run a query or read a value and hand the result to the rest of the pipeline, this is how you read your control table), ForEach (iterate over a collection, typically the rows a Lookup just returned), If Condition and Switch (branch), Until (loop while a condition holds), Execute Pipeline (call another pipeline as a sub routine, passing parameters, this is how you build reusable "child" pipelines), and Web / Webhook (call an external HTTP endpoint and optionally wait for it to call back).

Now the payoff pattern, and this is worth being able to draw on a whiteboard from memory. You build one control table in SQL, one row per table you need to load, with columns like source name, target name, watermark column, load type. A parent pipeline does a Lookup against that table to get the full row set, then a ForEach iterates over each row, and inside the loop it calls Execute Pipeline against one generic, parameterized child pipeline that does the actual Copy, passing in that row's source/target/watermark values as parameters. The result: fifty separate table loading pipelines collapse into one parent, one child, and fifty rows of configuration. Onboarding table fifty one is no longer a new pipeline built by hand and a pull request through a release process, it's an INSERT into a config table. This is the pattern that experienced ADF engineers reach for by default, and being able to describe it unprompted, correctly, using the parameter/variable distinction and real syntax, is close to the single highest value thing you can demonstrate in this whole guide.

One trap inside that pattern deserves its own paragraph because it's exactly the kind of thing that only shows up once you've actually run this in anger: ForEach is parallel by default, with a configurable batch count capping how many iterations run concurrently. If your fifty rows fan out into fifty concurrent Copy activities all going through the same single self hosted IR node against the same on prem SQL Server, you have not built a fast pipeline, you've built a thundering herd that overwhelms one source connection pool and makes runtimes slower and wildly unpredictable compared to running sequentially, or with a small, deliberately capped batch count. Parallelism in ForEach is not a "make it faster" dial in isolation, it's a resource allocation decision about the thing you're hitting on the other end, exactly like the DIU point in Part 3.

Part 5 (Intermediate), Transformation Options and How to Choose.

Where you put the actual transformation logic, the joins, the aggregations, the business rules, is, in real enterprise ADF work, the single most expensive decision you'll make, and choosing badly is the most common way a shop ends up with an ADF bill and a set of pipelines nobody trusts.

Mapping Data Flows is ADF's no code visual transformation surface: you build joins, aggregates, derived columns, pivots, and surrogate key generation through drag and drop, and it executes as a normal pipeline activity. Under the hood, though, it is running on scaled out, ADF managed Apache Spark clusters that ADF provisions and tears back down according to Time To Live (TTL) settings you configure. This is still an actively maintained part of the product, it keeps receiving underlying platform updates, including newer Spark versions, so don't describe it as legacy. Describe its economics accurately instead, because that's the part candidates usually get wrong. Billing runs on a vCore hour basis against that managed Spark cluster, and the rate varies by cluster type and core count. Critically, billing includes cluster startup/warm up time and any time you spend in an interactive debug session, and there is a meaningful minimum footprint, roughly an 8 vCore floor, which means even a trivially small data flow carries a real, non trivial cost floor. Keep every cost statement qualitative; never quote a dollar figure you haven't verified, but do know the shape of the problem: a data flow someone spun up "just to test something" and left in debug mode overnight is a classic, avoidable cost surprise.

Against that backdrop, the pattern most enterprise SQL Server shops actually run in practice is Copy to staging plus a Stored Procedure activity doing the MERGE. Land the raw data in a staging table via Copy, then call a stored procedure that does the actual transform and upsert logic in T SQL. The case for this pattern is not nostalgia, it's genuinely the better engineering choice in this context: it's readable by the DBAs who already maintain the source systems, it's testable outside of ADF entirely (run the stored proc directly, step through it, unit test it like any other SQL), it runs on compute the organization already owns and has already paid for, and it is frequently an order of magnitude cheaper than spinning up a Spark cluster to do the same join. This is the decision heuristic worth internalizing and repeating verbatim in an interview: push the transform to where the data already lives and where the people who maintain it already work.

That doesn't mean Mapping Data Flows or Spark are wrong choices everywhere, for genuinely Spark scale transforms, or non relational data that doesn't fit neatly into "land it and MERGE it," a Databricks or Synapse notebook activity is the right tool, and it's worth knowing that's the escape hatch when the SQL shaped answer doesn't fit. For small, bespoke logic, calling a vendor's API, decrypting a file, some one off business rule that doesn't belong in either SQL or Spark, an Azure Function activity is the right sized tool: small, fast, cheap, purpose built.

One more thing worth mentioning without overclaiming: Wrangling Data Flows, a Power Query based data prep surface, is still present and documented in the current product. Its future investment level is genuinely uncertain, don't call it deprecated, because there's no confirmed signal either way, but also don't lean on it as a growth area. "Still there, uncertain investment" is the accurate, calibrated answer.

Part 6 (Intermediate), Incremental Loading, Idempotency, and Backfills.

The theory of incremental loading, why you don't reload a whole warehouse table every night, lives in the companion guide and isn't re taught here. What belongs here is how it's actually wired inside ADF, because the wiring is where the real bugs live.

The standard mechanism is the watermark loop, and the order of operations matters enough that getting it wrong is a classic, silent data loss bug. A control table holds the last successfully loaded value for a given source, call it LastLoadedID or LastModifiedDate. A Lookup activity reads that stored watermark at the start of the run. Separately, and this is the detail that trips people up, you must capture the source's current max value at the START of the run, not simply treat "now" as the boundary, because rows can be written to the source while your pipeline is still running, and if your upper bound is "whatever the max is when the Copy actually executes" rather than a value pinned at the start, you can either double count or, worse, permanently skip rows that landed mid run and fall between two watermark checkpoints. A Copy activity then moves everything between the old watermark and the new upper bound into a staging table. A stored procedure does the actual MERGE into the target on the business key. Only after that MERGE has succeeded does a final stored procedure step advance the stored watermark forward. If you advance the watermark before confirming the MERGE succeeded, and the MERGE step then fails, you've told the system those rows were loaded when they weren't, and nobody notices until reconciliation breaks. If you advance the watermark based on "now" rather than a value pinned at run start, rows written during the run's execution window silently never get picked up by any future run, because the next run's floor is already past them. Ordering here isn't pedantry, it's the difference between a pipeline that's actually idempotent and one that quietly loses money.

For file based sources, the equivalent mechanism is last modified filtering, only pick up files whose modified timestamp is newer than the last successful run.

A subtlety worth stating plainly because it's a real gap: a ModifiedDate watermark, by construction, cannot see deletes. If a row disappears from the source, there's no "modified" timestamp to trigger on, it's just gone. This is exactly where source side SQL Change Tracking or SQL CDC (Change Data Capture) on the source database earn their keep as an input mechanism feeding your Copy or Data Flow, they surface inserts, updates, and deletes as an explicit change stream rather than relying on a timestamp column that only tells half the story.

Separately, and keep this distinct in your head, because conflating it with the source side CDC above is a real interview trap, ADF has a top level Change Data Capture factory resource. This is not a Copy activity option or a checkbox on a dataset; it's its own first class artifact sitting alongside pipelines and datasets in the factory, configured through a guided source to optional transform to destination experience with no pipeline authoring at all. It is, notably, the one construct in all of ADF that runs continuously rather than in discrete triggered batch runs, every pipeline in ADF is fundamentally a batch thing that starts, runs, and finishes, but this CDC resource is an always on capture process with a configurable latency setting for how often it wakes up to look for new changes. While it's actively processing, it bills only a small General Purpose data flow compute footprint. Know both mechanisms exist, know they're different things, and never present them as the same feature with two names.

Upsert/MERGE on business key is what actually gives you idempotency, re running the same batch of rows through a MERGE should produce the identical end state as running it once, which is what lets you treat a backfill as nothing scarier than a parameterized re run of the same pipeline against a different date range. Last, late arriving and out of order data is a real operational fact of life, a record timestamped yesterday that doesn't actually show up at the source until today, and the standard mitigation is a small deliberate lookback overlap: instead of pulling strictly everything newer than the watermark, you pull everything newer than the watermark minus a small buffer window, re processing a slightly wider slice each time so late arrivals get caught on the next run rather than falling through a gap forever.

Caption: the watermark advances last, only after the MERGE confirms success, reorder this and you either double load or silently skip rows.

Part 7 (Advanced), Triggers, Windows, and the Nightly Batch Cycle.

ADF currently ships three trigger categories, and the distinction between the first two is the crux of this whole part. A schedule trigger is wall clock recurrence, "run at 2am every day", and it fires and forgets. It has no concept of whether the run it kicked off actually succeeded, no memory of past windows, nothing. A tumbling window trigger is a fundamentally different animal: it owns a fixed size, non overlapping, contiguous window of time, it tracks per window state, it knows whether that specific window's run succeeded or failed, and if you configure a past start date it will automatically backfill every window between then and now. Critically, re running one specific historical window is a first class, individually addressable operation with a tumbling window trigger, something a schedule trigger simply has no concept of. Then there's the event based trigger, which fires off Event Grid events, a blob being created or deleted, or a custom event you publish yourself.

The tumbling window trigger has one more piece of real power worth knowing cold: dependency chains. A tumbling window trigger can depend on up to five other triggers, and, this is the elegant part, one of those five can be itself. A self dependency lets you express "the 2:00am window may not start until the 1:00am window has completed," chaining windows into a dependency graph across time without needing one giant monolithic pipeline to enforce the ordering by hand. This is how you build a DAG like nightly cycle using nothing but trigger configuration.

Now the part that dominates real life in a Wealth Management shop: the nightly batch window is a business commitment, not an engineering preference. Custodian files land around 11pm. Reports have to be out the door by 6am. The source OLTP system, the actual trading or account system, has to be left alone (no heavy queries hammering it) by 5am so it's ready for the trading day. Every single tuning conversation in this world, should this run in parallel, should we add a SHIR node, should this data flow use a bigger cluster, is secretly a capacity conversation bounded by that fixed window, not an abstract "make it faster" conversation. This reframe is worth having ready verbatim, because it's exactly the kind of context a Wealth Management interviewer is listening for: do you understand that the batch window is a promise to a human, not a performance target you're free to slip.

Finally, overrun handling. Pipeline concurrency limits and per activity timeouts exist, and the default settings are rarely the policy the business actually wants, the default is usually "let it keep running" or "retry a few times," when the correct policy might be "kill it and page someone, because a run that started this late is never landing before the report deadline anyway." The failure mode to be able to name specifically: two overlapping runs of the same load (say, last night's run overran into tonight's scheduled start) can both fire against the same target table, producing a double load, and in a reconciliation driven shop, a double load isn't a performance hiccup, it's a break someone in operations has to explain to a client or an auditor.

Caption: every tuning question is bounded by fixed commitments on both ends of the window.

Part 8 (Advanced), CI/CD, Environments, and the Factory as Deployment Unit.

ADF's Git integration works the way you'd expect from any Azure DevOps or GitHub connected resource: a collaboration branch (commonly main) plus feature branches for in progress work. The classic, still documented mechanism is that clicking Publish in the portal generates ARM templates into a special branch, adf publish by default, though the name is configurable, for a release pipeline to pick up and deploy from. That mechanism still exists and is still the default behavior for a Git connected factory. Know it, because plenty of existing shops still run exactly this way.

But the currently recommended pattern bypasses the manual Publish click entirely, and knowing both, the classic click to publish flow and the modern automated one, is the differentiator that separates "read the getting started tutorial" from "actually current." The modern flow: a build pipeline uses the (ADFUtilities) npm package to validate the factory's resources and generate ARM templates directly from the collaboration branch, as an automated build artifact, triggered on every commit to main, no human ever clicks Publish. A release pipeline then runs standard ARM Template Deployment tasks against each target environment (or the equivalent GitHub Actions steps, that's also a fully documented, supported path, not an afterthought). Say both flows out loud in an interview if asked about CI/CD; naming the ADFUtilities package specifically is the kind of detail that signals you've actually set this up rather than read a summary of it.

Whichever flow you use, the same discipline underneath applies. Parameterize every environment specific value, server names, storage account URLs, Function endpoints, secret names, none of it should be hardcoded per environment; it should flow in as deployment parameters so the same factory JSON deploys cleanly to dev, test, and prod. Global parameters are a factory scoped feature worth naming specifically, because it's one of the concrete feature gaps between ADF and Synapse Pipelines, Synapse Pipelines doesn't have them. Secrets should be referenced through a Key Vault linked service, so the ARM template ships a reference to a secret's location, never the credential itself. And the preferred identity mechanism for deployment credentials, currently, is a user assigned managed identity with workload identity federation, ahead of any stored secret or service principal password.

One operational step the tutorials routinely skip: stopping and restarting triggers around a deployment. If you deploy over a factory whose triggers are still active, you risk a trigger firing mid deployment against a half updated pipeline definition. Stop triggers, deploy, restart triggers, a small, unglamorous step that's exactly the kind of thing that only shows up once you've actually run a release into a live factory.

Now the structural pain worth naming out loud, because it's the direct payoff of the Part 1 seed: the factory is the deployment unit, there is no per pipeline release. You cannot cherry pick "deploy just my fixed pipeline" out of a factory that also contains a teammate's half finished, broken pipeline sitting on the same collaboration branch. If it's committed to main, it ships with everything else the next time anyone deploys. This is a real, structural constraint of the product, not a process failure, and the two coping strategies worth knowing: splitting factories along ownership or lifecycle boundaries (so one team's release cadence doesn't hostage another's), and enforcing the discipline that the collaboration branch is always deployable, meaning nothing half finished ever lands on main in the first place, because main is what ships, in its entirety, every time.

For the deeper mechanics of environments, secrets, and CI/CD pipelines generally, the companion guides, environments, and in this library go further than this ADF specific summary needs to.

Part 9 (Expert), Monitoring, Failure Handling, and Operations.

Everything you do inside ADF's monitoring view is either a pipeline run (the whole thing, start to finish) or an activity run (one step inside it), and knowing to navigate from the pipeline level failure down into the specific failed activity, rather than staring at a red pipeline icon, is basic fluency you should have automatic by now.

Azure Monitor collects the platform's basic metrics automatically with zero configuration, you get pipeline/activity/trigger health out of the box for free. But anything beyond that baseline requires you to configure diagnostic settings on the factory, routing detailed logs and metrics out to a Log Analytics workspace (or, alternatively, storage or an Event Hub). This isn't optional polish in a regulated shop, it's load bearing, because ADF's own built in run history retention is limited to roughly 45 days by default. Forty five days is not an audit trail. If an auditor at a wealth management firm asks "show me every run against the positions pipeline for the last two years," and your answer is "ADF only keeps 45 days," that is an unacceptable answer in that room, which is exactly why routing to Log Analytics for long term retention, queryable with KQL across factories, is a standard, expected piece of the architecture rather than a nice to have. Metrics available for alerting through this pipe include pipeline run, activity run, trigger run, and (where relevant) Azure SSIS IR operation and package execution metrics.

Retry settings, count, interval, timeout, exist per activity, and each one should have a stated reason behind its value, not a copy pasted default. Retrying is the right call for something transient, like a brief network blip through a SHIR node. Retrying is the wrong call for a stored procedure that's deadlocking against another process, retrying that just re triggers the same deadlock and burns time you don't have inside the batch window; that failure needs to surface loudly and immediately instead.

Activity dependency conditions, Success, Failure, Completion, Skipped, form a small logic language for wiring what happens next after any given activity, and there's a genuinely classic trap buried in here worth memorizing verbatim, because it's exactly the kind of "gotcha" question an interviewer who's actually run ADF in production will ask: if you wire a Failure branch off a Copy activity into a "log the error" activity, and that logging activity itself succeeds, the overall pipeline reports SUCCESS, because the failure was "handled" by a successfully completing downstream activity, and ADF has no innate concept of "this pipeline technically finished but something bad happened along the way." Unless you explicitly add a step after the error logging that forces the pipeline to fail, a dedicated Fail activity or equivalent, a pipeline that silently ate an error and merely logged it will look green on every dashboard while having actually failed to load the data it was supposed to load. That is precisely the kind of silent failure story that erodes trust in a batch system, and being able to describe this trap unprompted is a strong signal.

Rerun from failed activity is a genuinely useful operational feature, rather than re running an entire pipeline from scratch, you can resume from the point of failure. But it is only safe to lean on if the pipeline was built idempotently in the first place, per Part 6, rerunning a non idempotent step can double apply work that already partially succeeded before it failed.

Last, the piece that actually separates "I can build a pipeline" from "I can run this in production for people who depend on it": building operational surfaces a non technical operations person can trust at 2am. That means a self written status and reconciliation surface, per table row counts, duration against the batch window, whether the count looks sane, because raw ADF monitoring alone doesn't answer "did we load the right amount of data," only "did the activity throw an exception." Alerts should fire on business conditions, not only technical exceptions, a pipeline that "succeeds" but loads 12 rows instead of the expected 400,000 is a much scarier failure than a clean, loud exception, precisely because nothing in the platform's own view will flag it. And all of this should roll up into a runbook that's actually actionable by whoever's on call at 2am, not a wall of stack traces. The companion guides and go deeper on building that operational discipline generally.

Caption: a successfully logged failure still reports SUCCESS unless you force a Fail step, the classic silent failure trap.

Part 10 (Master), Architecture, Migration, and Judgment.

This is the part that most separates a candidate who's actually current from one who's reciting a two year old tutorial, because the ADF product landscape is genuinely the most confused topic in this entire space, and being precise about it is a credibility marker all by itself.

Synapse Pipelines shares ADF's underlying orchestration engine, literally the same activity types, the same visual designer, the same data flow expression language. It is not a separate orchestration model wearing a different name; it's ADF's pipeline engine embedded inside a Synapse workspace. The real differences are packaging, pricing, and a small number of feature parity gaps, no global parameters, fewer linked service connector types available. Say this precisely: same engine, different packaging and a few missing features, not "a whole different product."

Microsoft Fabric Data Factory is the actual next generation: a SaaS native product running on Fabric capacity units rather than ADF's pay per activity, ARM resource model, and it's where active engineering investment is visibly going, new connectors, Dataflow Gen2, Copilot integration are landing there first. ADF itself remains supported, generally available, and billable, with no announced retirement date and no official "maintenance mode" label, do not assert an end of life date for ADF; none has been published, and claiming otherwise is exactly the kind of overclaim that damages credibility rather than building it. But the investment shift is real and evidenced concretely: Microsoft has published migration guidance for moving from ADF and Synapse Pipelines to Fabric, and there is no equivalent published guidance for the reverse direction. That asymmetry is the clearest signal available of where the product is headed. The defensible framing, worth having ready verbatim: "supported but not strategic, existing estates aren't being forced off, but net new work is steered toward Fabric, and the realistic expectation is a multi year glide path, the same shape SSIS to ADF took a decade ago."

Positioned against the rest of the field: ADF versus Airflow, Airflow wins when the orchestration logic itself is genuinely complex and a team is Python native; ADF's expression language and visual designer are not trying to be a general purpose programming environment. ADF versus dbt, not really a competition; dbt handles in warehouse transforms with built in lineage and tests, and pairs perfectly well alongside ADF, which is still the thing moving data into the warehouse in the first place. ADF versus Databricks Workflows, Databricks wins for Spark centric shops doing heavy, code first data engineering; ADF wins on connector breadth, genuine on prem reach via self hosted IR, broad enterprise procurement acceptance (it's already an approved vendor line item at most large enterprises), and native SSIS hosting for shops that can't walk away from that estate overnight. Where ADF is flatly the wrong tool: transforms that really want to be written in real code with real test suites, anything requiring sub minute latency everywhere (ADF is fundamentally a batch oriented product, the CDC resource from Part 6 being the one deliberate exception), and greenfield shops with no existing Azure footprint at all, where starting in Fabric probably makes more sense today than starting in ADF.

Inherited SSIS estates deserve their own structured answer, because "what do you do with the pile of SSIS packages we already have" is a completely realistic interview question in this exact shop. The honest answer is a per package lift versus rewrite decision, inside a phased methodology: inventory what exists, classify each package by complexity and business criticality, architect the target state, convert the packages worth converting, validate against the original output, cut over. The strategic point worth stating explicitly: lifting a package into Azure SSIS IR buys you time and gets you off aging on prem hardware, but it does not reduce technical debt by itself, if there's no decommissioning plan attached, you've simply added a second ETL technology (ADF native pipelines plus lifted SSIS packages) that your team now has to staff and maintain indefinitely, rather than consolidating onto one.

Finally, designing for a regulated Wealth Management firm specifically, which is the whole reason this guide exists. The instincts that matter: favor boring, inspectable transforms, a stored procedure a DBA and an auditor can both read top to bottom beats a clever Spark data flow nobody but you can debug. Retain lineage and run history past that 45 day default via a self written audit schema, because "we don't have that record anymore" is not an acceptable answer to a compliance question. Build idempotent, re runnable loads, because the nightly batch window from Part 7 has no slack in it for "let's just restart from scratch and hope." Treat tie out to the custodian file as a pipeline failing test in its own right, not an afterthought reconciliation step run manually the next morning, if the totals don't match the custodian's numbers, the pipeline should fail loudly, not quietly succeed and let a human catch the discrepancy days later. And carry real PII discipline, treating every staging blob as a classification surface that needs the same access controls and retention thinking as the production data it's temporarily holding, the companion guide goes deeper here. Last, and this is genuinely underrated: the politics of this job matter as much as the architecture. Being able to explain your pipeline design, in plain language, to a compliance officer who doesn't know what a self hosted integration runtime is, and have them come away trusting it, beats having built the single cleverest architecture in the building.

How to Talk About ADF on a Screening Call.

You have no production ADF hours. That's fine, this section is about how to sound like an engineer who understands the shape of the system rather than one who's memorized vocabulary, because in a screening conversation, calibrated precision reads as more credible than false fluency, every time.

Lead with the orchestrator framing. If asked "what is ADF," don't recite the six objects like a glossary, say it moves data and triggers other systems, contrast it against a compute engine, then walk the object hierarchy naturally as supporting detail. That ordering signals understanding rather than memorization.

Volunteer the SHIR and on prem story unprompted. This job is explicitly about reaching into an on prem SQL Server from a cloud orchestrator. If the conversation drifts toward "have you worked with ADF" and you only talk about cloud to cloud Copy activities, you've missed the actual filter. Bring up self hosted integration runtimes, outbound only connectivity, and the "who owns patching this box" question before they have to drag it out of you.

Use the metadata driven pipeline pattern as your signature answer. If you get any version of "tell me about a scalable ETL pattern" or "how would you handle fifty similar table loads," the control table plus ForEach plus parameterized child pipeline pattern from Part 4 is the single strongest, most concrete thing in this whole guide. It's specific, it's real ADF syntax, and it demonstrates you understand parameters versus variables at the same time.

Be current, not just correct, on the ADF/Synapse/Fabric landscape. This is the single easiest place to either impress or embarrass yourself, because it's exactly where most candidates who "read a tutorial once" get caught out repeating stale framing. Never say ADF is deprecated. Never assert an EOL date, none exists. Do say, calmly, "supported but not strategic, Fabric is where new investment is going, expect a multi year glide path", that sentence alone outperforms most candidates in the room.

Reach for the reconciliation and idempotency instincts whenever the question smells financial. This is a Wealth Management shop; "the batch window is a business commitment," "watermark then MERGE only advances the watermark after success," and "tie out to the custodian file should be a pipeline failing test" are three sentences that will land specifically because they show you understand why this shop cares about ETL differently than a typical SaaS company would.

When you don't know something, say so precisely rather than guessing. "I haven't run Azure SSIS IR hands on, but I understand it as the lift and shift path for existing packages, still supported with no announced retirement, though investment has clearly moved elsewhere" is a strong answer. A confident, wrong, specific claim about a feature or a price you don't actually know is a much worse outcome than an honest "I'd want to verify that", interviewers in a regulated shop are listening for exactly that kind of calibrated honesty, because it's the same trait they need from you in production.

Last thing: you are not walking in as someone who has run ADF in anger for years, and pretending otherwise is both unnecessary and risky. You are walking in as someone who has run SQL Server, understands transactional integrity, understands why reconciliation matters, and has clearly done the work to understand ADF's actual shape rather than its marketing. That combination, genuine adjacent depth plus accurate, current knowledge of the new tool, is a completely legitimate and honestly quite strong story. Tell it straight.


Part 5. What Adf Is Object Model.

What ADF Actually Is, and Its Object Model.
Azure Data Factory doesn't transform your data, it's the thing that tells other systems when and how to move and transform it.

Tier: Beginner
Lesson handle: Given a plain English requirement ("copy last night's trades from the on prem SQL Server into a staging table in Azure SQL, then run a stored procedure"), name which of the six ADF objects you'd create, in what order, and why each one exists, without reaching for a tutorial.

TL;DR.
ADF is an orchestrator, not a compute engine. It has almost no processing muscle of its own, it schedules, sequences, and dispatches work to other systems (SQL Server, Spark clusters, Azure Functions, stored procedures) and moves bytes between stores.
Six objects, and they nest in one direction only: factory becomes pipeline becomes activity, with activities referencing datasets, datasets pointing at linked services, and everything that actually executes riding on an integration runtime.
Linked service = the address. Dataset = the specific thing at that address. One linked service to a SQL Server can back dozens of datasets, one per table or query.
Activities fall into three documented classes: data movement (Copy), data transformation (Data Flow, stored procedure, Databricks/Synapse notebook, Azure Function), and control (ForEach, If Condition, Lookup, Execute Pipeline, etc.).
The portal's drag and drop designer is a UI over JSON. Every pipeline, dataset, linked service, and trigger is a JSON document underneath, whether you ever open a JSON editor or not.
Once a factory is Git connected, that JSON in your repo, not whatever's rendered in the portal at the moment, is the artifact a reviewer actually reviews and a rollback actually restores.
A factory is a single Azure resource. That convenience (one thing to find in the portal) becomes a real constraint later: the factory is also the unit you deploy, which means everyone's unpublished work ships together. Filed here for now; it's the spine of Rung 8.
This guide assumes you already know what ETL/ELT is and why staging and dimensional modeling exist, that theory lives in././data engineering warehousing/ index.md. This guide is the enterprise Microsoft toolbox that implements those ideas against on prem SQL Server, inherited SSIS, and a regulated batch calendar.

Intuition.

Think of ADF as a dispatch office at a shipping company, not the trucks and warehouses themselves.

The dispatch office doesn't own a warehouse (it doesn't store or transform your data at rest). It doesn't drive the trucks (it doesn't run your business logic). What it has is a phone bank, a set of standing agreements with carriers, and a clipboard of instructions: pick up crate X from Warehouse A, drive it to Warehouse B, and while you're there, have the loading crew there repack it into pallets.
A linked service is a carrier's phone number and account number, "here is how you reach Warehouse A, and here are the credentials that let you in the gate."
A dataset is the specific crate at that address, "the pallet of size 10 boots sitting in Bay 12," not the warehouse in general.
An activity is one line item on the dispatch instructions, "pick this up," "run it through the repack line," "if the manifest says fragile, route through the careful handlers lane instead."
A pipeline is the whole dispatch ticket for one job, the ordered list of activities that together accomplish something a person actually asked for ("get last night's shipments reconciled and on the shelf by 6am").
The integration runtime is the truck and driver, the actual compute that shows up, executes the pickup, and (if the warehouse is behind a locked gate on private property) is specifically authorized and equipped to get past that gate.
The factory is the dispatch office itself, the one Azure resource that holds all of this: every carrier's phone number, every crate description, every dispatch ticket, every truck registration.

Nobody at the dispatch office loads a single box by hand. If a pallet genuinely needs repacking mid route, dispatch calls in the warehouse's own repack crew (a stored procedure, a Spark cluster, an Azure Function), dispatch just makes sure it happens in the right order and reports back whether it worked. That's the whole mental model. Everything else in this guide is detail on top of it.

What's actually happening.

The six objects, precisely.

1. Factory. The top level Azure resource, the thing you create with or in the portal, the thing that shows a resource ID, the thing billing and RBAC attach to. Every pipeline, dataset, linked service, trigger, and integration runtime you build lives inside exactly one factory. There is no cross factory sharing of these objects, a dataset in Factory A cannot be referenced by a pipeline in Factory B. That single resource boundary is worth remembering the first time you see it; it resurfaces hard in L08 when it becomes the unit CI/CD deploys as a whole.

2. Pipeline. A named, logical grouping of activities that together perform one unit of work, "load the daily positions file," "refresh the customer dimension." A pipeline is a container and a sequencer. It can accept parameters (see L04), and it can call other pipelines via an Execute Pipeline activity. Pipelines are the unit you'd point to on a whiteboard and call "a job."

3. Activity. A single step inside a pipeline. Microsoft's docs still group activities into three classes, and it's worth keeping the distinction crisp because it maps directly to "what kind of thing am I asking ADF to do":
Data movement, principally the Copy activity: read from a source, write to a sink. This is the workhorse; L03 is entirely about it.
Data transformation, activities that change the shape or content of data: a Mapping Data Flow activity, a Stored Procedure activity, a Databricks or Synapse notebook activity, an Azure Function activity. Note the pattern: several of these don't transform anything themselves, they invoke a system that does, and ADF's job is to launch it, hand it parameters, and wait for a result.
Control activities, the ones that make a pipeline a program instead of a fixed list: Lookup, ForEach, If Condition, Switch, Until, Execute Pipeline, Wait, Web, Webhook. Full treatment in L04.

4. Dataset. A named, reusable pointer to a specific piece of data, a table, a query result, a folder of files, a single file. A dataset always references exactly one linked service and adds the specifics on top: which table, which container and path, which file format, sometimes a schema. Datasets are what activities actually read from and write to.

5. Linked service. Connection information to an external resource, a database, a storage account, a SaaS API, a compute service. Structurally it's the thing that holds (or references, via Key Vault) a connection string, an account key, a service principal, or a managed identity reference, plus enough metadata to know what kind of system is on the other end. One linked service to "the on prem SQL Server" can be the address for a hundred different datasets, one per table you care about.

6. Integration runtime (IR). The compute infrastructure that actually executes data movement, dispatches transformation activities to their target compute, and runs Data Flow executions. This is the one object that doesn't show up in a pipeline diagram the way the others do, you don't drag an IR onto a canvas, but every linked service is configured to use one, and every activity runs on whichever IR its linked service points at. There are three current types (Azure IR, self hosted IR, Azure SSIS IR); the full comparison and the self hosted IR's on prem story is L02. For this lesson, the fact to hold onto is simpler: nothing in ADF executes without an IR underneath it. A pipeline with no reachable IR just fails to start.

The nesting, and the one relationship worth memorizing.

The factory contains everything; activities are the only object that touches both data (via datasets) and compute (via the IR).

The relationship that trips people up first: a linked service is not a dataset. A linked service says "here is how to get into this SQL Server", server name, auth. A dataset says "here is the dbo.Positions table, specifically, inside that server." You configure the connection once and then create as many datasets against it as you have tables, files, or queries you need to touch. If you find yourself creating a new linked service for every table, you've mixed the two concepts up, that's a real, common early mistake, and it makes environment promotion (dev becomes test becomes prod) much messier than it needs to be, because now server names are duplicated across dozens of objects instead of parameterized once. L08 covers parameterizing this properly for real deployments.

The portal designer is a JSON editor with a nice paint job.

Every object you build by dragging boxes and filling in text fields in the ADF portal is, underneath, a JSON document. A pipeline is JSON with an activities array. A dataset is JSON with a type, a linkedServiceName reference, and type specific properties. A linked service is JSON holding connection properties (with secrets ideally routed through a Key Vault reference rather than sitting in plaintext, see././secrets management/ index.md). You can view and hand edit this JSON directly in the portal's "code" view for almost every object, and experienced ADF developers do this constantly, it's often faster to fix a typo'd expression in the JSON than to click through five property panes to find the field again.

This matters for a reason beyond convenience. Once a factory is connected to Git, a collaboration branch plus feature branches, covered fully in L08, what lives in your repository is this same JSON, one file per object, organized into folders (, ). That repo is what a pull request diff shows you, what a code reviewer actually reads, and what CI validates and packages into a deployable ARM template. The portal canvas is a rendering of that JSON for humans; the JSON is the artifact of record. If you're used to thinking of "the code" as the source of truth and the UI as just a viewer, which is exactly how you already think about a database migration or a compiled binary, that instinct transfers directly to ADF once Git is wired in. Before Git is connected, there's no real source of truth at all beyond "whatever's currently saved in the portal," which is one of the reasons a Git disconnected factory is a red flag on any real engagement.

Why "orchestrator, not compute engine" is the load bearing sentence.

This is the single most common misunderstanding people bring in from other data tools, so it's worth being blunt about what ADF does and doesn't run:
ADF does not execute SQL queries itself, run Python/Spark code itself, or hold data in memory to transform it, except inside the narrow, purpose built exception of Mapping Data Flows (which, as covered in L05, is really "ADF provisions and tears down a Spark cluster on your behalf and hands it a visual designer generated job", still not ADF's own compute).
What ADF actually does at runtime is: read a pipeline definition, walk its activities in dependency order, and for each activity, either (a) move bytes from a source dataset to a sink dataset via an IR, or (b) call out to some other system, a stored procedure endpoint, a Databricks REST API, an Azure Function URL, a Spark job submission, and wait for that system to report success or failure.
This is precisely why the two "transformation" options enterprise SQL Server shops lean on hardest, a Stored Procedure activity and a Mapping Data Flow, sit at opposite ends of "whose compute is this really." The stored proc runs on SQL Server compute you already pay for and DBAs already know how to tune; the Data Flow spins up compute ADF manages and bills separately. Full tradeoff in L05.

Framed against the companion guide././data engineering warehousing/ index.md covers dbt and Airflow style stacks where compute and orchestration are more often separate, chosen tools (Airflow orchestrates, Snowflake/BigQuery/Spark compute). ADF collapses "orchestrator" and "the easiest button to click for a movement or transform" into one product, which is convenient for a lift and shift from SSIS shop and is exactly why so many ADF factories end up doing more actual transformation work inside Data Flows than a purist would recommend, not because it's the best architecture, but because it's the path of least resistance inside one tool. Recognizing that pull, and resisting it when a stored proc would be cheaper and more inspectable, is a running theme through this guide.

The factory as deployment unit constraint (first mention).

One consequence of "factory is a single Azure resource" won't bite you at this rung, but it's worth planting now because it explains a lot of enterprise ADF politics later: there is no such thing as deploying one pipeline. CI/CD for ADF deploys the whole factory's JSON as one ARM template. If your teammate has half finished, broken work sitting on the shared collaboration branch when you need to ship an urgent fix to your own pipeline, their unfinished work ships with you, in the same deployment, whether either of you wants that or not. L08 covers the coping strategies (always deployable collaboration branches, splitting factories along ownership boundaries). For now, just register that the factory being "one resource" is not a neutral organizational convenience, it is a real architectural constraint that a wealth management shop's release process has to design around.

The workflow (copy this).

The concrete sequence you'd actually follow in the portal to wire up "move a table from on prem SQL Server into Azure SQL":
Provision the factory (if one doesn't exist), one Azure resource, one region, one resource group. This is a one time step per environment.
Create the integration runtime(s) you need. For a cloud to cloud copy, the default Azure IR is already there and needs no setup. For anything touching an on prem SQL Server, you'll need a self hosted IR registered first (L02), do this before step 3, because the linked service will ask which IR to use.
Create the linked services, one for the on prem SQL Server (pointed at the self hosted IR), one for the Azure SQL Database sink (using the Azure IR). Enter connection details; route the password/connection string through a Key Vault linked service reference rather than typing a secret directly into the object.
Create the datasets, one dataset for the source table (referencing the on prem linked service), one for the sink table (referencing the Azure SQL linked service). Each dataset names the specific table (or parameterizes it, see L04 for why you'd want to).
Create a pipeline, drag a Copy activity onto the canvas, set its source to the source dataset and its sink to the sink dataset. Configure column mapping (explicit or implicit, L03 covers the hazards of leaving this implicit).
Debug run the pipeline from the portal to validate it end to end against real connections before attaching any trigger.
Attach a trigger (or leave it manually/Execute Pipeline invoked for now, trigger types are L07).
Publish (if not yet Git connected) or commit to a feature branch and open a PR (if it is, L08).

Produce the artifact.

Build exactly this, in a scratch/dev factory, and be able to point at each of the six objects by name when you're done:
One factory.
One linked service to any SQL Server you have access to (a local SQL Server instance is fine, or Azure SQL Database), do not create a second one for a second table.
Two datasets against that single linked service, pointing at two different tables (or one table and one query).
One pipeline containing a single Copy activity moving data from dataset A to dataset B.
Open the pipeline's code view in the portal and read the raw JSON. Find the line where the activity references the sink dataset by name, and the line in the dataset where it references the linked service by name. Confirm for yourself that these are just string references between separate JSON files (or separate JSON objects, if not yet Git split), not nested definitions.

If you can build this from memory and explain out loud why it's two datasets and one linked service rather than two linked services, you've cleared the rung.

Pitfalls.
Creating a new linked service per table. The tell: your factory has fifteen linked services all pointing at the same SQL Server with different names. This is almost always a sign someone confused "linked service" with "dataset." It multiplies the places a connection string or Key Vault reference has to be updated during environment promotion.
Building everything in the portal with no Git connection. The tell: there's no way to answer "what changed since last Tuesday" except by memory. Without Git, "Publish" writes directly into the live factory's ARM backed store with no diff, no review, and no rollback beyond whatever the portal's limited version history offers. Treat an ungitted factory as a demo environment only.
Assuming the portal canvas state is the source of truth once Git is connected. The tell: someone made changes on a feature branch, the portal now shows those changes, but the collaboration branch (and therefore what CI will actually deploy) hasn't merged them. What's live in the portal and what's true in Git can diverge; check the branch you're actually looking at.
Not registering an integration runtime before creating a linked service that needs one. The tell: a linked service to an on prem source lets you type in connection details, but "Test connection" fails or the field for choosing an IR is empty. The self hosted IR has to exist and be online before the linked service configuration makes sense, order matters (L02).
Treating "activity" as a single concept without noting which of the three classes it's in. The tell: describing a Stored Procedure activity and a Copy activity as "basically the same thing, they both move data." One moves bytes; the other invokes external compute and waits. The distinction matters the moment you're reasoning about cost, IR load, or failure modes, a Copy activity failing because DIU throughput was throttled is a completely different problem from a Stored Procedure activity failing because of a SQL deadlock.

Common misconception.
"ADF is basically SSIS in the cloud, it's a data transformation engine."

ADF can host SSIS (via Azure SSIS IR, L02) and can perform genuine transformation via Mapping Data Flows, but neither of those is what ADF fundamentally is. At its core it is an orchestration and movement layer that happens to offer a transformation feature, not a transformation engine that happens to orchestrate. Confusing the two leads directly to the expensive mistake covered in L05: defaulting to Data Flows for transforms that a cheap, DBA readable stored procedure would handle better.
"The portal is the factory. If it's not broken in the portal, it's fine."
Once Git integration exists, the portal shows you whichever branch you're viewing, not necessarily what's deployed, and not necessarily what a reviewer approved. The repo's JSON is the artifact; the portal is a viewer with an edit button attached.

Check yourself.

A vendor sends you a nightly CSV drop to a blob container, and you need it loaded into a SQL Server staging table. Name the minimum set of ADF objects you'd need to create, and how many of each.

At minimum: one factory (probably already exists), one linked service to the blob storage account, one linked service to the SQL Server (via whichever IR can reach it), one dataset for the CSV file(s), one dataset for the staging table, one pipeline containing a Copy activity referencing both datasets. That's 2 linked services, 2 datasets, 1 pipeline, inside the existing factory, plus an IR reachable for the SQL Server side if it's on prem.

Why can't a dataset in Factory A be referenced by a pipeline in Factory B?

Because the factory is the top level container and object boundary, every pipeline, dataset, linked service, and trigger belongs to exactly one factory's resource, with no cross factory reference mechanism. If two factories both need to read the same table, each needs its own linked service and dataset pointing at it; there's no sharing.

You have a SQL Server linked service and five datasets referencing it, one per table. A DBA renames the server. How many objects need to change?

Just the one linked service (or, better, just the parameterized value it references, ideally via Key Vault/global parameter rather than a hardcoded server name, see L08). None of the five datasets need to change, because they reference the linked service by name, not by embedding the server address themselves. This is the entire payoff of keeping linked service and dataset conceptually separate.

Classify each of these as data movement, data transformation, or control: Copy activity, ForEach, Stored Procedure activity, Lookup, Databricks notebook activity.

Copy = data movement. ForEach = control. Stored Procedure activity = data transformation. Lookup = control. Databricks notebook activity = data transformation.

What actually executes an activity, which of the six objects is "the compute"?

The integration runtime. Datasets and linked services describe what and where; pipelines and activities describe what to do and in what order; the IR is the only object that is actual compute doing the moving/dispatching/executing. No IR reachable from an activity's linked service(s) means the activity can't run at all.

Once a factory is Git connected, what is the "real" reviewable artifact, the portal canvas, or something else?

The JSON files in the connected repo (one per pipeline/dataset/linked service/trigger, organized by folder). The portal canvas is a rendering of whichever branch you're currently viewing; a pull request diff against that JSON, not a portal screenshot, is what an actual code reviewer works from and what CI validates and packages for deployment.

Terms used.
Factory, pipeline, activity, dataset, linked service, integration runtime, see./dictionary.md
ARM template, collaboration branch, see./dictionary.md
Data movement / data transformation / control activity classes, see./dictionary.md

Going deeper.
L02 integration runtimes.md, the compute layer this lesson only gestured at: Azure IR, self hosted IR, and Azure SSIS IR in depth.
L03 copy activity.md, the data movement activity in earnest, past the demo.
L04 control flow metadata driven.md, parameters, variables, and the control activities that turn a pipeline into a program.
L05 transformation options.md, where transformation logic should actually live, and why the wrong choice is expensive.
L08 cicd and environments.md, the factory as deployment unit constraint, in full, and how real teams cope with it././data engineering warehousing/ index.md, the conceptual companion: ETL/ELT theory, dimensional modeling, and the modern startup stack this guide deliberately does not re teach.


Part 6. Integration Runtimes.

Integration Runtimes, Azure, Self Hosted, and SSIS.
The Integration Runtime is the one decision in ADF that, if you get it wrong, no amount of clever pipeline design fixes later, it's the compute, and the compute has to physically be able to reach the data.

Tier: Novice
Lesson handle: Given a source list for a Wealth Management shop (a cloud SaaS API, an on prem SQL Server behind the corporate firewall, and a folder of inherited SSIS packages), name the correct IR for each, draw the network path in one sentence per source, and write the specific infrastructure team ask (box, OS, ports, service account, node count) for the self hosted case.

TL;DR.
ADF doesn't execute anything itself, every activity runs on an Integration Runtime (IR), and there are exactly three current types: Azure IR, Self Hosted IR (SHIR), and Azure SSIS IR.
Azure IR is fully managed serverless compute Microsoft owns, you point at it, you never provision it. Use it for cloud to cloud movement, dispatching activities to other compute, and running Mapping Data Flows.
Self hosted IR is a Windows service you install on a machine that lives inside (or with a path into) the corporate network, it's how ADF reaches a SQL Server sitting behind a firewall with no public endpoint. It only makes outbound connections; nobody opens an inbound hole for it.
SHIR scales by registering more nodes to the same logical IR, up to 4 nodes documented, where 2 or more nodes buys you high availability (synced credentials/config, automatic failover) and lets a single Copy activity fan out its work across nodes instead of being capped by one node's concurrency ceiling.
Azure SSIS IR is dedicated managed compute that hosts the actual SSIS execution engine, so you can lift and shift existing packages into Azure with minimal rewrite. It is still fully supported in 2026 with no announced retirement date, but it is not where Microsoft is investing further. The honest phrase is "supported, not strategic."
Do not confuse Azure SSIS IR (open ended support) with Azure Database Migration Service (classic), which has an actual retirement date: March 15, 2026. Different service, different fate, mixing these up in an interview is an instant credibility hit.
In an enterprise engagement, choosing and sizing the IR is an infrastructure conversation, not a pipeline design one, you're handing a real ask to a network/server team, and getting it wrong costs days of round tripping tickets.

Intuition.

Think of ADF's control plane as a dispatcher sitting in a call center that never leaves the building. The dispatcher (the factory/pipeline layer) decides what needs to happen, "move these rows from A to B", but it has no hands. It needs a driver to actually go pick up the cargo and deliver it. The Integration Runtime is the driver, and which driver you hire depends entirely on where the cargo is.

If the cargo (your data) lives entirely in the cloud, Blob Storage, an Azure SQL Database, a SaaS API with a public endpoint, you hire Azure IR: a driver Microsoft owns, fully insured, always available, you never see the truck, you just pay for the trip. Zero setup.

If the cargo lives inside a building with a locked loading dock, an on prem SQL Server sitting behind the corporate firewall with no public IP, which describes most Wealth Management back office systems, Microsoft's driver literally cannot get in. There's no public door for them to knock on. So you install your own driver inside the building: a Windows service (the self hosted IR) running on a VM or physical box that already has network access to the source system. That driver walks out the front door with the data (an outbound connection you initiate) and hands it off, nobody has to cut a new hole in the firewall for someone to walk in.

And if the cargo is already packed in old style crates, SSIS packages built over the last fifteen years, full of Control Flow tasks and Data Flow transforms your organization's DBAs already understand, you don't want to re pack everything into ADF's native format. Azure SSIS IR is a specialized moving truck that's literally built to carry those exact crates, unopened, and run them in Azure. It works, and it's not going away, but the moving company (Microsoft) has stopped designing new crate types for it. All the new engineering goes into a different kind of truck (Fabric Data Factory) instead.

What's actually happening.

The three current IR types, mechanically.

Azure Integration Runtime. This is the default. Every dataset/linked service that points at something reachable over the public internet, Azure Blob Storage, Azure SQL Database, Azure SQL Managed Instance with a public endpoint, most SaaS connectors, uses Azure IR unless you tell it otherwise. It's serverless: you don't provision a VM, you don't patch an OS, you don't size anything except (optionally) a region and the throughput knobs covered in L03 (parallelism, Data Integration Units). Azure IR is also what actually executes Mapping Data Flows, see L05 for the Spark cluster mechanics behind that.

Self hosted Integration Runtime (SHIR). This is a downloadable Windows service (Microsoft still ships it as an MSI installer) that you register against your factory using an authentication key generated in the ADF portal, then install on a VM or physical server that has network line of sight to whatever you need to reach. Two properties matter enormously in a regulated shop:
Outbound only. The SHIR node initiates HTTPS connections out to the Azure Data Factory service to poll for work and report status. Nobody on the network security team has to open an inbound port from the internet into the corporate network. This is the single fact that gets a self hosted IR approved by an infrastructure team that would otherwise say no on principle, you're not asking them to expose anything.
Credentials can live encrypted on the node itself, not just in ADF's control plane. When the SHIR connects to the on prem SQL Server, the credential material needed for that local hop can be held locally in encrypted form, which is part of why security teams tolerate it.

A SHIR isn't limited to one machine. You register additional nodes to the same logical self hosted IR, forming a cluster, documented as supporting up to 4 nodes. Node count buys you two different things depending on how many you add:
2+ nodes gives you high availability. Credentials and configuration are synced across the nodes automatically, so if one node goes down mid run (patching, reboot, hardware fault), another node in the cluster can pick up the work. This is the answer to "what happens if the box running the SHIR reboots at 2am during the batch window", a question every infrastructure reviewer in a financial shop will ask.
2+ nodes also raises your concurrency ceiling. A single SHIR node has a practical limit on how many concurrent copy jobs it can run well. Registering more nodes lets one Copy activity fan its work out across multiple nodes, so a single large copy operation isn't bottlenecked by what one Windows service on one box can push through.

These are related but distinct benefits, you can want HA without needing the extra throughput, or vice versa, but in practice a production SHIR serving a nightly batch load usually wants both.

Azure SSIS Integration Runtime. This is dedicated, provisioned compute (you do size and pay for this one, unlike Azure IR) that stands up a managed SSIS execution environment inside Azure. You point your existing package deployments at it and they run largely unmodified, using the SSIS engine that still ships as part of SQL Server. This exists specifically for lift and shift: a shop with fifteen years of accumulated SSIS packages doesn't want to rewrite them all as native ADF pipelines just to get off on prem hardware, Azure SSIS IR lets those packages keep running, hosted, with Azure handling the compute lifecycle instead of a DBA babysitting a physical SQL Server Integration Services install.

The "supported, not strategic" framing, and the trap next to it.

As of 2026, Azure SSIS IR has no Microsoft announced retirement date, and neither does SSIS itself, SSIS continues to ship as part of SQL Server releases. That's a genuinely defensible, factual statement. What's also true, and what you need to say in the same breath so you don't sound naive: Azure SSIS IR is receiving no significant new functional investment. Microsoft's active engineering effort on the "next generation of this stuff" is going into Fabric Data Factory and Dataflow Gen2 (see L10 for the full ADF/Synapse/Fabric landscape). So the honest, credibility building sentence is: "Azure SSIS IR is supported, not strategic, safe to keep running an inherited estate on, risky to build new work on top of."

The trap sitting right next to this fact, and one that will make you look sloppy if you conflate it: Azure Database Migration Service (classic), a different Azure service, aimed at migrating databases (not running SSIS packages), has an actual, dated retirement: March 15, 2026. It is easy to blur these together because both have "Azure," "Migration," and "legacy tooling" vibes. Say it precisely: Azure SSIS IR (no retirement date, diminishing investment) is not the same thing as Azure Database Migration Service classic (hard retirement, March 15 2026).

Why this is the make or break decision on the engagement.

Every other ADF decision, which activity to use, how to structure control flow, how to handle incremental loads, is reversible with a pipeline edit and a redeploy. The IR choice is not, because it's entangled with network topology and infrastructure ownership, not just ADF configuration:
If you point a pipeline at Azure IR for a source that's actually sitting behind a firewall, the connection simply fails, there's no partial credit, no slow but working state. You find out on day one, but you find out after the ADF work is already scoped.
If you provision a SHIR but undersize the box, or the infrastructure team firewalled outbound traffic more tightly than expected, you're now waiting on a different team's ticket queue to fix a networking problem, not an ADF problem, and that team doesn't report to your project timeline.
If you assume Azure SSIS IR will get you a modernization path "for free" because it's Microsoft's product too, you'll be unpleasantly surprised that new capability isn't coming, you inherited the packages, and you inherited whatever technical debt they carry, with a managed host under them but no rewrite happening automatically.

Getting the IR choice right, upfront, in the first design conversation, is what separates someone who's built real ADF pipelines from someone who's only clicked through the portal tutorial.

Caption: Azure IR and Azure SSIS IR live entirely in the cloud; the self hosted IR is the only piece of ADF that runs inside the corporate network, and it only ever calls out.

The workflow (copy this).

For a new source, walk this decision every time, don't default to whatever IR the last dataset used:
Ask: can Azure reach this source directly over the public internet, with credentials ADF can hold? If yes (Azure SQL DB, Blob/ADLS, most SaaS APIs with a public endpoint and API key/OAuth), use Azure IR. No provisioning step; it's the default IR already present in every factory.
Ask: does this source sit behind a corporate firewall, on a private network, or on a box with no public endpoint? (On prem SQL Server, a file share on an internal network, an internal API.) If yes, you need a self hosted IR.
a. In the ADF portal: Manage becomes Integration runtimes becomes New becomes Azure, Self Hosted becomes Self Hosted. Name it, and you'll be given an authentication key.
b. Install the self hosted IR MSI on the target machine (or machines, if you're building an HA cluster), and register it using that key.
c. Confirm outbound HTTPS connectivity from that machine to the Azure Data Factory service endpoints, this is the single most common install day failure, and it's a firewall rule problem, not an ADF problem.
d. If this is going into production for a nightly batch window (see L07), register a second node now, not later, retrofitting HA after a 3am outage is the wrong time to learn the process.
Ask: is this an inherited SSIS package, not a from scratch pipeline? If yes, provision an Azure SSIS IR, size it, and deploy the existing packages into the SSISDB catalog it hosts. Do not attempt to hand translate the package logic into native ADF activities unless you have a specific reason to (see L10 for the lift vs rewrite decision framework).
Write down which IR every linked service in the factory is using. This becomes documentation the infrastructure team will ask for later, and it's the fastest way to catch "someone pointed a new dataset at Azure IR by accident and it's silently failing against an on prem source" during code review.

Produce the artifact.

Write the actual infrastructure ticket you'd file to get a self hosted IR node stood up for a real on prem SQL Server source in a Wealth Management shop. This is the artifact that proves you understand the SHIR isn't just an ADF setting, it's a real ask against a real team's real backlog. Include:
Box sizing: CPU/RAM baseline (state it qualitatively, e.g., "a mid tier VM sized for moderate concurrent copy throughput, not a minimal utility box") and disk headroom for any local staging.
OS: Windows Server (the self hosted IR ships as a Windows service; state the supported OS family, don't guess a specific build number you haven't verified).
Outbound connectivity required: HTTPS out to the Azure Data Factory service, no inbound rule needed, say so explicitly since that's the line that gets this approved fast.
Service account and SQL permissions: a dedicated service account (not a shared admin login) with least privilege read access to only the specific databases/tables in scope, following the same discipline you'd want in any environments story.
Node count: state whether you're asking for 1 node (dev/test, no HA) or 2+ (production, HA + fan out), and say why.
Patching owner: who owns Windows Update and.NET runtime patching on this box long term, this is infrastructure debt that outlives the ADF project.
Offline alerting: who gets paged when the SHIR node goes offline mid batch, and how (tie this forward to the monitoring story in L09).

Keep it to one page. If you can't write this ticket crisply, you don't yet understand what you're asking for.

Pitfalls.
Assuming Azure IR "just works" for an on prem source and finding out at connection test time. The tell: a linked service test connection fails with a generic network/timeout error, not a permissions error, that's usually a sign you pointed it at the wrong IR entirely, not a credentials problem.
Standing up a single node SHIR for production and treating it as done. The tell: nobody can answer "what happens if that box reboots during the 2am load," and the honest answer is "the pipeline run fails and someone has to notice." One node with no HA is a fine dev/test setup and a liability in production.
Forgetting that SHIR concurrency is a real ceiling. A single node has a practical limit on concurrent jobs; if a design assumes twenty parallel copy activities all racing through one SHIR node, you'll get throttling and unpredictable run times, not error messages that clearly say why (see the ForEach parallelism trap in L04, which is the same underlying resource ceiling problem one level up).
Conflating Azure SSIS IR's open ended support with active investment. The tell: someone requests a new ADF native feature to be "added to SSIS" and is surprised it isn't happening, Azure SSIS IR runs what SSIS already does, it isn't gaining new capability.
Conflating Azure SSIS IR with Azure Database Migration Service (classic). The tell: someone says "isn't that the thing retiring in March 2026?" about SSIS, no, that's DMS classic, a different, unrelated service with an actual sunset date.
Letting the service account for the SHIR's SQL connection be a shared, over privileged login. The tell: nobody can name exactly which tables the SHIR's credential can read, which is an audit finding waiting to happen in a regulated shop.
Not budgeting time for the infrastructure team's own approval cycle. The tell: the ADF pipeline design is "done" in a sprint, but the SHIR box hasn't been provisioned yet because that ticket sat in a different team's queue for two weeks. The IR ask should go in on day one of the engagement, not after the pipelines are built.

Common misconception.
"ADF runs in the cloud, so it can reach anything my Azure subscription can see."

False, ADF's control plane reaching your subscription has nothing to do with it reaching your on prem network. Azure IR has no path into a private, firewalled network at all; that path only exists if you install a self hosted IR inside that network yourself.
"Self hosted IR means Microsoft needs an open port into our network."

Backwards. The self hosted IR only makes outbound connections to poll for work; this is precisely why network security teams approve it, there is no inbound hole to defend.
"SSIS is basically dead now that ADF exists."

Not what the record shows. SSIS still ships with SQL Server, and Azure SSIS IR has no announced retirement date. The accurate statement is that it's not receiving new investment, "supported, not strategic", which is a meaningfully different and more defensible claim than "deprecated."

Check yourself.

A source is an Azure SQL Database with a public endpoint and firewall rules allowing Azure services. Which IR, and why?
Azure IR. It's a fully managed, cloud reachable source with no on prem network involved, no self hosted component needed.

Why does a self hosted IR only need outbound connectivity, and why does that matter to a security review?
The SHIR node polls the Azure Data Factory service and initiates data movement connections itself; nothing calls into the corporate network from outside. This means the security team never has to open an inbound firewall rule, which is usually the difference between fast approval and a multi week network change request.

What two distinct benefits does registering a second node to a self hosted IR cluster provide, and are they the same thing?
High availability (credentials/config synced across nodes, so the cluster survives one node going down) and increased throughput (a single Copy activity can fan its work out across nodes past one node's concurrency ceiling). They're related but distinct, you could want one without needing the other, though production nightly batch scenarios usually want both.

Is Azure SSIS IR being retired? What is the accurate, defensible statement instead?
No, there is no announced retirement date for Azure SSIS IR or for SSIS itself, which still ships with SQL Server. The accurate framing is "supported, not strategic": it keeps running, but it isn't getting meaningful new functional investment, which is going to Fabric Data Factory instead.

What is Azure Database Migration Service (classic), and why must you never say it in the same breath as Azure SSIS IR without distinguishing them?
It's a separate, unrelated Azure service used for database migrations, and it has an actual scheduled retirement of March 15, 2026. Conflating it with Azure SSIS IR (which has no retirement date) is a factual error that reads as not knowing the current product landscape.

Name three items that belong in the infrastructure team ask for a production self hosted IR node.
Any three of: box sizing (CPU/RAM), OS (Windows Server), outbound only connectivity requirement, a least privilege service account with named SQL permissions, node count and HA rationale, a patching owner, and offline alerting/paging.

Terms used.
Integration Runtime, see./dictionary.md
Self Hosted IR (SHIR), see./dictionary.md
Azure SSIS IR, see./dictionary.md
High availability (HA), see./dictionary.md
Linked service, see./dictionary.md
Data Integration Units (DIU), see./dictionary.md

Going deeper.
L01, What ADF Actually Is, and Its Object Model, the linked service/dataset/IR relationship this lesson assumes.
L03, The Copy Activity in Earnest, where IR choice meets throughput controls like parallelism and DIUs.
L07, Triggers, Windows, and the Nightly Batch Cycle, why SHIR reliability matters most during the overnight batch window.
L09, Monitoring, Failure Handling, and Operations, alerting on a SHIR node going offline mid run.
L10, Architecture, Migration, and Judgment, the full ADF/Synapse Pipelines/Fabric landscape, and the SSIS lift vs rewrite decision././data engineering warehousing/ index.md, the conceptual companion guide for ETL/ELT theory this guide doesn't re teach././environments/ index.md, least privilege service account discipline referenced in the artifact section.


Part 7. Copy Activity.

The Copy Activity in Earnest.
Past the demo, the Copy activity is the workhorse of every ADF factory, and the place where a quiet type coercion turns into a reportable defect at a wealth management firm.

Tier: Novice
Lesson handle: Given a source table with a positions column and a destination you don't control the DDL for, you can name the exact failure mode if the sink type maps that column to a float, explain why ADF won't raise an error for it, and describe the staged copy + bulk load path you'd configure to move a multi million row nightly file into a SQL family sink without falling back to row by row inserts.

TL;DR.
The Copy activity moves data from a source dataset to a sink dataset. That's the entire job description, no transformation logic lives here beyond column mapping and type coercion.
Implicit mapping (by column name) is the default and is fine for stable, well known schemas. Explicit column mapping is the correct default for anything the business will reconcile against, because it fails loudly on drift instead of silently on drift.
Type mapping between source and sink is negotiated per connector pair, and a narrowing conversion, most dangerously decimal to float, can succeed with data loss and no error. That's a precision bug your monitoring will not catch unless you go looking for it.
Staged copy lands data in an interim Blob/ADLS location so the sink can use its own bulk load path (PolyBase or for Synapse SQL family sinks) instead of row by row inserts. This is a mechanism you configure, not a feature that turns on by itself.
Parallelism and Data Integration Units (DIUs) are the two throughput knobs. Turning them up doesn't help once the bottleneck moves to the source system's ability to hand you rows, and on an on prem SQL Server behind a self hosted IR, that ceiling arrives fast.
Fault tolerance / skip and log settings are a business decision disguised as a technical checkbox: fine for a marketing feed where 12 bad rows out of 400,000 is noise, unacceptable for a positions file that must foot to a custodian statement to the penny.
Binary copy moves files byte for byte with no schema awareness (fastest, dumbest); tabular copy understands rows and columns and is where all the mapping and type hazards above actually live.

Intuition.

Picture a moving crew hired to move furniture from one house to another. Binary copy is the crew that shows up, doesn't care what's in the boxes, and just moves boxes, fast, cheap, zero risk of "improving" anything, because they never open a box. That's fine for a couch. It is not fine when what you're moving is a filing cabinet full of numbered folders that need to land in the same numbered slots at the other end.

Tabular copy is the crew that unpacks each box, reads the label on every item, and re shelves it at the destination according to some scheme. Implicit mapping is: "put it wherever the shelf has the same label as the box." That's usually right, and it's fast to set up. But if the destination shelving unit was relabeled last week and nobody told you, your grandmother's china ends up in a shelf that quietly resizes it to a slightly off shape, no alarm goes off, because from the mover's point of view a china cabinet is a china cabinet and the resize is within tolerance. That resize is exactly what happens when a maps into a sink column: the numbers still look like numbers, ADF completes the run with green checkmarks, and three weeks later reconciliation flags a nine cent off cost basis figure that nobody can explain until someone diffs the DDL.

Staged copy is the loading dock trick a moving company uses for a container full of identical boxes: instead of walking each box up three flights of stairs one at a time (a row by row INSERT), they land the whole container on the driveway (Blob/ADLS staging) and then use the building's own freight elevator that's built for pallets (PolyBase / ) to bulk load the lot in one motion. It's a two hop trip that's dramatically faster than a thousand one hop trips, because the loading dock and freight elevator exist specifically to avoid the person carries one box model.

DIUs and parallelism are how many moving trucks and how many workers per truck you dispatch. More trucks help only while the house being emptied can produce boxes as fast as the trucks can take them. Past that point, adding trucks just means trucks idling in the driveway, the bottleneck moved to the source, and no amount of sink side throughput fixes a source side ceiling.

What's actually happening.

The shape of a Copy activity.

A Copy activity always has exactly one source (pointing at a dataset backed by a linked service) and one sink (same, on the destination side). Between them sit, at minimum:
a mapping, implicit or explicit, that decides which source column/field lands in which sink column/field
type conversion, driven by each connector's documented source type to sink type conversion matrix
optional settings: fault tolerance, staged copy, parallelism/DIU, and format specific options for binary vs. tabular movement

None of this is "transformation" in the L05 sense (joins, derived columns, aggregates). Copy activity logic is strictly: read rows/fields from here, optionally rename/reshape/retype them one for one, write rows/fields there.

Implicit vs. explicit mapping.

Implicit mapping means you configure nothing, ADF matches source fields to sink fields by name (case insensitive), and for tabular to tabular copies it falls through to ordinal position if names don't line up cleanly, depending on the connector. This is genuinely fine for the common case: a fixed, versioned schema copying from one known system to another known system where both sides are under change control together.

Explicit column mapping means you author the source to sink field list yourself in the Copy activity's mapping configuration (visually in the designer, or as an explicit mappings array in the underlying JSON). The value isn't stylistic, it's a fail fast property. With implicit mapping, if the source drops a column, renames one, or a new column shows up that happens to share a name with something unexpected on the sink side, the pipeline can still succeed, silently moving the wrong data into the wrong place or leaving a sink column null. With explicit mapping, a name in your mapping that no longer exists on the source or sink surfaces as a real activity failure, you get a SUCCESS you can trust or a FAILED you can triage, not a green checkmark hiding a landmine.

For a wealth management shop specifically: any pipeline whose output feeds reconciliation, regulatory reporting, or client facing statements should default to explicit mapping. The extra ten minutes of authoring cost buys you the property that schema drift becomes a pipeline failure at 1am instead of a discrepancy discovered at quarter end.

The type mapping hazard, in full.

Every ADF connector pair documents (or at least implies through its behavior) a conversion table: which source data types are compatible with which sink data types, and what happens on conversion. The dangerous zone is narrowing numeric conversions, a source or SQL Server landing in a sink column typed as float/double, or a sink whose schema was auto generated to a looser type than the source's true precision.

Why this matters: float and double are binary floating point types that cannot represent every decimal value exactly, the classic 0.1 + 0.2 problem, just at a scale most people don't notice until money is involved. A decimal value like copied into a float sink can come back as or similar. The Copy activity does not throw an error for this. From ADF's perspective the conversion succeeded, a valid decimal converted to a valid float. There's no data quality gate in the base Copy activity checking "did this round trip losslessly." The row count matches, the activity is green, and the discrepancy is now living silently in a downstream table waiting for someone doing a penny level tie out to notice the numbers don't foot.

This is precisely the kind of defect that reads as "a bug" to an engineer and reads as "a reportable control failure" to a compliance officer at a regulated firm, because positions, NAV, and cost basis figures are exactly the numbers regulators and auditors expect to reconcile exactly. The fix isn't a Copy activity setting, it's discipline: know the sink schema before you build the pipeline (don't let ADF or a downstream tool auto create sink tables from inferred types), match precision/scale deliberately, and treat any sink DDL you don't control as something to verify, not assume.

Staged copy and why bulk load exists.

By default, a tabular Copy activity writing to a database sink can insert data using the sink's native insert mechanism, which for many connectors means batched INSERT statements. That works, but it does not scale to enterprise nightly batch volumes: a custodian positions file with several million rows, inserted row by row (or even in modest batches), spends most of its wall clock time on transaction log overhead and network round trips rather than actual data transfer.

Staged copy changes the path: instead of writing source data directly into the sink table, ADF first lands the data in an interim storage location, Blob storage or ADLS, in a landing format (commonly compressed text or Parquet family). Once staged, the sink side pulls from that staged data using its own bulk load mechanism: for SQL Server family and Synapse SQL family sinks, this is PolyBase or (the modern, simpler successor Microsoft steers new work toward for Synapse SQL pools). Both bypass row by row insert semantics entirely, they treat the staged files as an external, bulk ingestible data source and load them as sets, which is an order of magnitude class difference in throughput for large volumes.

The mental model: staged copy exists because moving from an arbitrary source (an on prem SQL Server behind a SHIR, a SaaS API, a flat file) directly into a bulk load capable sink isn't always possible, the bulk load path usually expects to read from a specific staging shape (blob/ADLS) it's built to consume efficiently. Staging is the adapter that lets any source take advantage of a sink's fast path loader.

Parallelism and DIUs, throughput knobs, not free wins.

Data Integration Units (DIUs) are ADF's abstracted unit of compute power (CPU, memory, network) allocated to a single Copy activity run on the Azure Integration Runtime. You can let ADF auto determine DIUs or set them explicitly within the supported range for that connector pair. More DIUs generally means more parallel read/write threads and higher achievable throughput, up to the point where something else becomes the constraint.

Parallelism in Copy activity context (distinct from the ForEach level parallelism covered in L04) refers to how many concurrent read/write operations the activity itself issues against source and sink, partitioning the copy across multiple concurrent streams where the connector and data shape support it (e.g., partitioned reads off a SQL table).

The trap for someone new to ADF: treating DIUs like a universal "make it faster" dial. They don't help once the bottleneck is upstream of ADF's own execution. The clearest case is a single on prem SQL Server behind a self hosted IR (L02): that source server has a finite number of connections, a finite amount of I/O bandwidth, and, in a financial shop, its own OLTP workload it's trying to serve during business adjacent hours. Cranking DIUs and parallelism on the Copy activity in that scenario doesn't make the source server produce rows any faster; it just means ADF opens more connections against a server that was already the constraint, which can make things worse, contention, timeouts, or an angry DBA whose reporting queries just got starved. The throughput ceiling in an enterprise ADF estate is very often "how fast can the source system hand us rows," not "how much compute did we throw at the Copy activity." Tune DIUs and parallelism with the source's actual capacity in mind, not as a reflexive first response to a slow run.

Fault tolerance and skipped row logging: a business decision wearing a technical hat.

Copy activity fault tolerance settings let you configure what happens when individual rows fail, a type conversion error, a constraint violation, a malformed record. The options generally boil down to: fail the whole activity on the first bad row, or skip incompatible rows (optionally logging which rows were skipped and why to a specified location) and let the rest of the copy succeed.

This setting looks like an engineering knob. It is actually a business risk decision, and the correct answer depends entirely on what the data represents:
A marketing engagement feed where a handful of malformed email click records get skipped out of half a million rows: skip and log is exactly right. Blocking the whole pipeline over 12 unparseable rows in a non critical feed is worse than losing them.
A custodian positions file that must reconcile to the penny against an external statement: skip and log is a silent failure mode dressed as success. If three rows out of forty thousand get silently dropped because of a bad date format, the pipeline goes green, the load "completes," and the positions table is now wrong in a way nobody will notice until it fails a downstream tie out, at which point the investigation starts from zero, because the pipeline's own run history says everything succeeded.

The engagement takeaway: never accept a default fault tolerance setting without asking "what does a skipped row mean for this specific feed, and who is accountable if it happens silently." For anything that has to reconcile, fail loud, log everything, and make the skip count itself a monitored metric (L09) rather than a buried log file nobody reads.

Binary copy vs. tabular copy.

Binary copy treats the source as an opaque byte stream and writes it to the sink unchanged, no schema is read, no mapping happens, no type conversion occurs. It's used for moving files as files: PDFs, images, arbitrary blobs, or files you intentionally don't want ADF to interpret. It's the fastest and simplest mode precisely because it does the least.

Tabular copy treats the source as rows and columns (or nested fields, for formats like JSON/Parquet) and is where mapping, type conversion, and every hazard discussed above lives. If your source and sink are both structured data, SQL tables, delimited files with a schema, Parquet, you're doing tabular copy, and everything in this lesson about implicit/explicit mapping and type coercion applies. The decision between the two isn't really a decision most of the time, the nature of the data dictates it, but it matters to know which mode you're in so you know whether "the copy succeeded" implies "the schema was respected" (tabular) or says nothing at all about schema (binary).

Caption: one Copy activity, two very different paths depending on whether it's binary or tabular, with staging as the on ramp to bulk load.

The workflow (copy this).
Define source and sink datasets first, each pointing at its linked service. Confirm you know the actual sink DDL, column names, types, precision/scale, before you touch the mapping tab. If the sink table doesn't exist yet and something will auto create it from inferred types, stop and specify the DDL explicitly instead.
Add a Copy activity to a pipeline; wire in the source and sink datasets.
Decide binary vs. tabular based on what the data actually is, this is usually obvious from the source format, not a real choice.
On the Mapping tab, go explicit for anything reconciliation sensitive: pull the source schema, pull the sink schema, and map field by field by hand (or generate the default mapping once and then treat it as a reviewed artifact, not a rubber stamp). For low stakes, stable schema copies, implicit mapping is an acceptable, faster default, just know you've made that trade.
Inspect the type conversion result for every numeric/precision bearing column. Specifically check any decimal/numeric source column against its sink type. If the sink type is float/double/real, either fix the sink DDL to a matching or flag it to whoever owns that schema, do not ship a pipeline that silently narrows precision on a financial column.
For large tabular loads into a SQL family sink, enable staged copy: point it at a Blob/ADLS staging linked service and folder, and confirm the sink connector is using its bulk load path (PolyBase / ) rather than falling back to row by row insert.
Set DIUs and parallelism deliberately, not reflexively. Start from the source system's known capacity (how many concurrent connections/reads it can tolerate) and size up from there; don't max out DIUs as a first move, especially against an on prem source behind a self hosted IR.
Set fault tolerance explicitly, as a documented decision: name, for this specific feed, whether a skipped row is acceptable, and if so, where the skipped row log goes and who reviews it. Default to "fail on first error" unless you can articulate why skip and log is the right call for this data.
Run it, and check more than the green checkmark. Confirm rows read vs. rows written counts match expectations, spot check a precision bearing column's actual values on both sides, and confirm the staged files (if used) landed and were consumed as expected.

Produce the artifact.

Build a two pipeline pair against a scratch SQL Server (or Azure SQL) database you control on both ends:
A source table with at least one column holding values with real cents level precision (e.g., a mock positions table: AccountId, Symbol, ).
Pipeline A: Copy activity, implicit mapping, sink table auto created or pre created with MarketValue typed as float. Run it. Query both sides and diff the MarketValue values, capture at least one row where the round trip visibly lost precision.
Pipeline B: Copy activity, explicit mapping, sink table with MarketValue correctly typed, staged copy through a Blob container, sink using the bulk load path. Run it and confirm a lossless round trip.
Write up the diff between A and B in three sentences: what broke, why ADF didn't error on it, and what config choice fixed it. That write up, with the actual before/after values, is the artifact; it's also almost verbatim the answer to the interview question "tell me about a data quality issue you caught in an ETL pipeline."

Pitfalls.
Letting the sink table be auto created from inferred types. Auto generated DDL frequently picks a "reasonable looking" type that isn't the precise type you need. The tell: nobody on the team can point to where the sink DDL came from, and the numbers "look a little off" only under close inspection.
Trusting implicit mapping across a schema you don't control end to end. The tell: a source or sink change ships from a different team, the pipeline keeps succeeding, and a downstream consumer reports data that's subtly wrong or has unexpected nulls.
Treating skip and log as a safe default because it "keeps the pipeline green." The tell: the pipeline's success rate looks great in monitoring, but periodic manual reconciliation keeps finding small discrepancies nobody can trace to a specific run.
Maxing out DIUs/parallelism on a run that's slow, without first checking source side load. The tell: throughput doesn't improve (or gets worse) as DIUs go up, and the DBA on the source system reports connection pressure or blocking during the pipeline's window.
Skipping staged copy on "just a quick load" that turns out not to be quick. The tell: a Copy activity into a SQL sink that runs fine in dev against a few thousand rows falls over or crawls in production against millions, because row by row insert scales linearly at best while everyone assumed it'd scale like the dev test did.
Not checking rows read vs. rows written after enabling fault tolerance. The tell: the activity reports success, but nobody configured or ever looks at the skipped row count, so a real ongoing data loss problem has zero visibility.

Common misconception.
"If the Copy activity says the run succeeded, the data made it across correctly."

Success in ADF's run history means the activity completed its configured contract, read what it was told to read, wrote what it was told to write, following whatever mapping and fault tolerance settings you gave it. It says nothing about whether a narrowing type conversion silently degraded precision, whether skip and log quietly dropped rows you needed, or whether implicit mapping matched the wrong columns after an upstream schema change. "Succeeded" describes the plumbing; it does not certify the data.
"More DIUs / more parallelism always makes a Copy activity faster."

Only true up to the point where the source system's own capacity to produce rows becomes the constraint, which, for an on prem SQL Server behind a self hosted IR under its own OLTP load, arrives earlier than most people expect.

Check yourself.

Why can a column copied into a float sink column succeed with no error, and why is that dangerous specifically in a financial context?
Float/double are binary floating point types that cannot represent every decimal value exactly, so a decimal to float conversion is a valid, non erroring type coercion that can still lose precision. ADF's Copy activity only checks that the conversion is type compatible, not that it's lossless. In a financial context, positions, NAV, cost basis, even sub cent discrepancies are exactly the kind of thing regulators and auditors expect to reconcile exactly, so a silent precision loss becomes a reportable control failure, not just an engineering annoyance.

What does staged copy actually do, and why does bulk load (PolyBase / COPY INTO) need it?
Staged copy lands the source data in an interim Blob/ADLS location before the sink loads it. Bulk load mechanisms like PolyBase and COPY INTO are built to ingest data from external staged files as a set operation, not to accept an arbitrary inbound stream row by row, so staging is the adapter that lets any source take advantage of the sink's fast bulk load path instead of falling back to row by row inserts.

Your Copy activity from an on prem SQL Server (behind a self hosted IR) is running slower than expected. Why might increasing DIUs make no difference, or make things worse?
DIUs scale ADF side compute/parallelism, but if the bottleneck is the source server's own capacity to produce rows, limited connections, I/O bandwidth, or contention with the source system's live OLTP workload, adding DIUs just means ADF opens more concurrent demand against a server that was already the constraint, which can increase blocking or contention rather than improving throughput.

When is skip and log fault tolerance the right choice, and when is it dangerous?
It's reasonable for lower stakes, high volume feeds where a small number of malformed records (a marketing/engagement feed, for example) don't materially affect downstream use and blocking the whole load over them is worse than dropping them. It's dangerous for anything that must reconcile exactly, like a custodian positions file, because it lets the pipeline report success while silently dropping rows, and the resulting discrepancy typically surfaces much later during a manual tie out with no trail back to which run caused it.

What's the practical difference between implicit and explicit column mapping, in terms of failure behavior?
Implicit mapping matches source and sink fields by name (or ordinal position as a fallback) with no configuration, so schema drift on either side can silently produce wrong column matches or nulls while the activity still succeeds. Explicit mapping requires naming every source to sink field pairing up front, so if a mapped field disappears from the source or sink, the activity fails loudly instead of succeeding on stale assumptions.

What's the actual difference between binary copy and tabular copy, and why does it matter which one you're using?
Binary copy moves bytes with no schema awareness, fast, but it never reads or validates structure, so it's used for files like PDFs/images you intentionally don't want interpreted. Tabular copy reads rows/columns (or structured fields) and is where mapping and type conversion happen, and therefore where all the precision and schema drift hazards live. It matters because "the copy succeeded" only implies "the schema was respected" for tabular copy; for binary copy, success says nothing about content correctness at all.

Terms used.
Copy activity, see./dictionary.md
Implicit mapping / explicit mapping, see./dictionary.md
Data Integration Unit (DIU), see./dictionary.md
Staged copy, see./dictionary.md
PolyBase, see./dictionary.md
COPY INTO, see./dictionary.md
Fault tolerance (skip and log), see./dictionary.md
Binary copy / tabular copy, see./dictionary.md
Linked service, see./dictionary.md
Self hosted integration runtime (SHIR), see./dictionary.md

Going deeper.
Previous: L02, Integration Runtimes, the compute (especially the self hosted IR) that a Copy activity actually runs on, and why its ceiling caps what DIUs/parallelism can achieve.
Next: L04, Control Flow and the Metadata Driven Pipeline, how a single Copy activity becomes a parameterized, reusable pattern driven by a control table.
L05, Transformation Options and How to Choose, where real transformation logic belongs once data has landed via Copy, and why copy to staging plus a stored procedure MERGE is the common enterprise pattern.
L09, Monitoring, Failure Handling, and Operations, turning skipped row counts and reconciliation checks into something a non technical operations owner can trust.
Companion guide: data engineering warehousing, for the general ETL/ELT theory (type systems, batch design) this lesson deliberately doesn't re teach.


Part 8. Control Flow Metadata Driven.

Control Flow and the Metadata Driven Pipeline.
The expression language and control activities that turn ADF from "fifty hand built pipelines" into "one pipeline plus a table of rows", and the ForEach parallelism trap that bites almost everyone the first time.

Tier: Intermediate
Lesson handle: Given a control table schema (SourceTable, TargetTable, WatermarkColumn, IsActive), you can sketch, on a whiteboard, no ADF in front of you, the exact parent pipeline (Lookup becomes ForEach becomes Execute Pipeline) and child pipeline signature that loads every active row, explain in one sentence why the ForEach must not run at full parallelism against a single on prem SQL Server, and write the three or four expressions that wire the Lookup's output into the child pipeline's parameters.

TL;DR.
Parameters are set once at pipeline invocation and are immutable for the life of that run, think of them as the function signature. Variables are mutable scratch space inside a run, changed only via the Set Variable (or Append Variable) activity.
The expression language is JSON embedded: a whole field is an expression when it starts with (e.g. ); a literal string with an expression spliced inside it uses interpolation (e.g. or a string literal like ).
Lookup reads rows (or a single value) from a source and hands them to the pipeline as activity output, it's how you get external data (a control table) into the pipeline's expression context via or.
ForEach iterates an array (usually ) and runs its inner activities once per item, accessed inside the loop as, this is the mechanical heart of the metadata driven pattern.
The payoff pattern: one control table in SQL, one row per table to load; a parent pipeline Lookups the table and ForEaches over the rows, invoking one parameterized child pipeline per row via Execute Pipeline. Onboarding table fifty one becomes an INSERT, not a pull request.
ForEach is parallel by default with a configurable batch count (max 50). Parallelism is a decision about how much load the source can absorb, not about how fast you want the pipeline to finish, twenty concurrent copies hammering one on prem SQL Server through one self hosted IR node is usually slower and far less predictable than a sequential loop.
If Condition and Switch give you branching; Until gives you a bounded polling loop; Web and Webhook activities call out to arbitrary HTTP endpoints (Web fires and reads response synchronously; Webhook waits for a callback, useful for human approval or long running external jobs).

Intuition.

Picture the difference between a spreadsheet you fill in by hand, row by row, and a spreadsheet with a formula in every cell that recalculates when the inputs change. L01 through L03 taught you how to build one pipeline that moves one table well, that's the hand filled cell. This lesson is the formula.

A pipeline without control flow is a script with no variables: it does exactly the same thing every time it runs, and the only way to make it do something different is to open it and edit it. The moment you introduce parameters, the pipeline becomes a function, you can call the same JSON definition with different arguments and get different behavior. The moment you introduce Lookup + ForEach, the pipeline becomes a program: it can look at data at runtime and decide, based on what it finds, how many times to do something and with what inputs.

The payoff pattern this lesson builds toward is the single most valuable thing you can walk into a Wealth Management ADF shop already knowing. Most shops that haven't discovered it yet have fifty near identical pipelines, "Load Positions," "Load Trades," "Load Accounts", each a copy pasted clone of the last, differing only in a table name and a column list buried three activities deep. Every new source table is a full pipeline build, a code review, a deployment. The metadata driven version collapses all fifty into one parameterized child pipeline and a SQL table with fifty rows. Table fifty one is a single INSERT statement. This is the rung where you stop being someone who can build an ADF pipeline and become someone who can build an ADF platform.

What's actually happening.

Parameters vs. variables, the core distinction.

Parameters are declared on a pipeline (or a dataset, or a linked service, or a data flow) and are set by whoever or whatever invokes it, a trigger, a parent pipeline's Execute Pipeline activity, or a manual "Debug" run with values typed into a dialog. Once the run starts, a parameter's value is fixed for that run. You reference a pipeline parameter as:

Variables are declared inside a pipeline and are mutable scratch space for that run only, they don't survive between runs and they aren't passed in from outside. You change a variable's value with a Set Variable activity (replace the whole value) or an Append Variable activity (push onto an array typed variable, useful for accumulating a list across ForEach iterations). You read a variable with:

The mental model that keeps these straight: parameters are what you're told when you're called; variables are what you remember while you're running. A common early mistake is trying to use a variable to pass a value into a child pipeline, you can't; only parameters cross a pipeline boundary. If a child pipeline needs a value the parent computed at runtime (say, a watermark it just looked up), the parent sets a variable, then hands in as the argument on the Execute Pipeline activity's parameter binding.

Reading the expression language.

ADF's expressions live inside JSON, and there are two distinct forms:

A whole field is an expression. When a JSON property's value is a string that starts with, the entire value is evaluated as an expression and replaced with its result, the type of the result (string, number, array, object) becomes the type of the field. Example, a dataset parameter bound to a pipeline parameter:

An expression is spliced into a larger literal. When you need an expression's result embedded inside a bigger string, a file path, a dynamic query, a folder structure, you wrap the expression in inside a string that is not itself prefixed with a bare:

The functions you'll reach for constantly: concat for string building, formatDateTime for date formatting, utcnow for the current run timestamp, coalesce for defaulting a possibly null value, and, critically for the payoff pattern, the way an activity's output becomes addressable once it has run:

is the array of rows a Lookup returned (when not configured for "first row only"); is a shortcut object for just the first row when you only expect, or only want, one. Inside a ForEach, the current item is, and if the item is an object (a row), you drill into its columns the same way.

The control activities.
Lookup, runs a query (SQL) or reads a dataset (file, etc.) and returns either a single first row or an array of rows as JSON, available to every downstream activity in the same pipeline as. This is how external metadata gets pulled into the pipeline's runtime context. It has a row count and payload size ceiling worth knowing about qualitatively, it's built for control table sized reads, not for pulling a fact table.
ForEach, iterates an array (typically a Lookup's ) and executes its inner activities once per element, with the current element addressable as. Configurable as sequential or parallel with a batch count (how many iterations run concurrently), this is where the parallelism trap below lives.
If Condition, a single boolean expression branching into a True path and a False path of activities, evaluated once. Good for "does this table need a full load or an incremental load" style forks.
Switch, a single expression evaluated against multiple discrete cases (think of it as an that scales past two branches), useful when a control table row carries a LoadType column with several possible values, each needing a different downstream activity chain.
Until, repeats its inner activities until a boolean expression is true or a timeout is hit, evaluated after each iteration. The natural fit is polling something with eventual consistency, waiting for a vendor file to appear, or a Databricks job to report complete, where a fixed wait would be either too short (race) or too long (waste).
Execute Pipeline, invokes another pipeline (with its own parameters) as a step in this one. This is the mechanism that turns "parent Lookups and ForEaches" into "child does the actual work," and it's what lets the child pipeline be reused, tested, and versioned independently of how many rows the parent's control table has.
Web, makes a synchronous HTTP call and returns the response inline (a REST API call, a Logic App trigger, a status check), the pipeline waits for the response before moving on.
Webhook, calls an endpoint and then pauses the pipeline until that endpoint calls back to a special ADF callback URL (or times out), the standard shape for a human approval gate ("did a person actually check this batch before it goes downstream") or for kicking off a long running external process that reports back on its own schedule rather than being polled.

The workflow (copy this).

This is the sequence for standing up the metadata driven pattern for a set of source tables that all load the same shape (full truncate and load, for now, L06 covers incremental watermarks on top of this same skeleton).
Build the control table in the target SQL Server (or Azure SQL) database, one row per source table to onboard, columns something like TableId, SourceSchema, SourceTable, TargetSchema, TargetTable, IsActive. Keep it boring; a DBA should be able to read it and know exactly what will run tonight.
Build and parameterize the child pipeline first, in isolation, exactly as you already know how from L03, a Copy activity whose source dataset and sink dataset are both parameterized (SourceSchema, SourceTable, TargetSchema, TargetTable as pipeline parameters, threaded down into the dataset parameters). Debug it manually with hardcoded values for one table before it's ever called by anything else.
Build the parent pipeline. Add a Lookup activity pointed at the control table, query filtered to, configured to return all rows, not first row only.
Add a ForEach activity, Items set to.
Inside the ForEach, add an Execute Pipeline activity invoking the child pipeline. Bind each child parameter to the current item's column: SourceTable becomes, and so on for the rest.
Set the ForEach's concurrency deliberately, do not leave it on whatever the designer defaults to without thinking about it. Sequential, or a small batch count, when the source is a single on prem SQL Server behind one self hosted IR node (see the trap below); a higher batch count only when the source and the IR path can actually take it.
Debug the parent end to end against a control table with two or three rows before you trust it, then flip IsActive for the rest of the estate on once the pattern is proven.
Onboarding a new table from here on is a data change, not a code change, an INSERT into the control table. That sentence is the actual deliverable of this lesson.

Produce the artifact.

Build (in the ADF designer, or sketched as pipeline JSON if you don't have a subscription handy) the two pipeline skeleton described above against a toy control table of 3 4 fake tables, and write down:
The control table's statement.
The Lookup activity's query and its "first row only" setting (off).
The exact Items expression on the ForEach.
The exact parameter binding expressions on the Execute Pipeline activity (one per child parameter).
One paragraph, in your own words, explaining why you chose sequential vs. a specific batch count for the ForEach, tied to a stated assumption about the source (e.g., "on prem SQL Server, single self hosted IR node, business also runs OLTP traffic against it during the batch window, sequential, or batch count 2 3 at most").

If you can produce those five things without looking anything up, you own this rung.

Pitfalls.
Treating ForEach parallelism as a free speed dial. ForEach defaults to parallel execution with a configurable batch count (up to 50). Cranking it up looks like a win in a demo against a cloud source with plenty of headroom, and looks like a disaster against a single on prem SQL Server: twenty simultaneous Copy activities all queue for the same connection pool, the same disk I/O, the same self hosted IR node's concurrent job ceiling (see L02), and the same locks. The result is often slower and less predictable than running them one at a time, you get random timeouts on some iterations and inconsistent per table durations run to run. The tell: pipeline duration varies wildly between runs with the same data volume, and the on prem DBA starts asking why SQL Server's wait stats spiked at 1am. The fix isn't "more parallelism," it's asking how much concurrent load the source can actually absorb and setting the batch count to that number, not to "however fast ADF will let me go."
Confusing with. Grabbing firstRow when you meant to iterate the whole result set silently gives you a pipeline that only ever processes one row, no error, just quietly wrong, and it can pass a Debug run against a one row test table without anyone noticing.
Forgetting that variables don't cross pipeline boundaries. A child pipeline cannot read a parent's variable directly; the parent has to explicitly hand the value across as a parameter on the Execute Pipeline activity. Missing this shows up as an expression that resolves to null in the child with no obvious reason why.
Building "one big pipeline with fifty Copy activities" instead of the metadata driven pattern, because it feels more concrete and typing fifty near identical Copy activities feels like "just getting it done." This is the exact anti pattern the payoff pattern exists to kill, and it's the single most common thing a competent but inexperienced ADF builder does on their first real project.
Using Wait activities where an Until belongs, or vice versa. A hardcoded Wait guessing at how long a vendor file takes to land either races (too short, sometimes) or wastes the batch window (too long, always). An Until polling a condition is the honest version of "wait until this is actually true."
Letting a Switch or If Condition silently swallow an unexpected value. If a control table's LoadType column ever contains a value nobody wrote a Switch case for, know exactly what the default/no match path does, if it's "do nothing and report success," that's an invisible skipped load in a regulated shop, discovered three weeks later during a reconciliation break.
Overloading the Lookup activity as a data mover. Lookup is metadata plumbing, not a bulk transfer mechanism, it has a payload/row count ceiling that will bite you if you point it at anything bigger than a control table or a small reference set.

Common misconception.
"A variable and a parameter are basically the same thing, just different UI panels, I'll use whichever one is closer to where I'm typing."

They are not interchangeable, and the distinction is exactly the immutable vs. mutable line: a parameter is fixed for the run once the pipeline starts (set by whoever invoked it), a variable is the only thing you can change during the run. Reach for a parameter when a value must come from outside the pipeline (a caller, a trigger). Reach for a variable when the pipeline itself needs to compute or accumulate something as it goes (a row count, a running watermark, an array built up across ForEach iterations with Append Variable).
"More parallelism in ForEach is strictly better because it means the pipeline finishes faster."

Parallelism is a resource allocation decision about the source system, not a lever on the pipeline's own speed. A cloud native, horizontally scalable source can often absorb high concurrency happily. A single on prem SQL Server serving other traffic through one self hosted IR node cannot, and pushing concurrency past what it can serve makes the pipeline both slower and less predictable, the opposite of the intended effect.

Check yourself.

You need to pass a value the parent pipeline just looked up into a child pipeline via Execute Pipeline. Do you use a parameter or a variable for the hand off, and why?

A parameter. Variables are pipeline local and don't cross a pipeline boundary, you'd set a variable in the parent to hold the computed value, then bind that variable's value  to a parameter on the Execute Pipeline activity, because parameters are the only thing a child pipeline can receive.

Write the expression that would embed today's date, formatted as yyyy/MM/dd, inside a larger folder path string literal., note the interpolation form, used because the whole value is a literal string with an expression spliced inside it, as opposed to a field whose entire value is one bare prefixed expression.

Your ForEach's Items field reads and inside the loop you reference. What would break if the Lookup activity had "First row only" checked?

wouldn't exist in the shape ForEach expects (or the ForEach would only ever see a single implicit item depending on how it's wired), "First row only" returns a single row object via, not an array, so the ForEach would fail to iterate a proper list, or would silently process only one row instead of the whole control table.

Why would twenty concurrent Copy activities through one self hosted IR node against one on prem SQL Server likely be slower than running them sequentially?

Because parallelism at the ADF layer doesn't create more capacity at the source, the twenty copies all contend for the same SQL Server connection pool, disk I/O, and locks, and for the self hosted IR node's own concurrent job ceiling (L02). The result is queuing, timeouts, and lock contention rather than genuine concurrent throughput, making total wall clock time worse and run to run duration far less predictable than a modest batch count or sequential execution.

A control table row has a LoadType column that should route to different downstream activities per value. Which control activity fits, and what's the risk if you build it carelessly?

Switch, branching on. The risk is an unhandled value falling through to a default path that does nothing and still reports pipeline success, an invisible skipped load that surfaces later as a reconciliation break rather than as a pipeline failure anyone would have noticed that night.

You want a pipeline to pause until a vendor confirms (via callback) that a manual review is complete, rather than polling on a timer. Which control activity is built for this, and how does it differ from Web?

Webhook. A Web activity makes a synchronous call and returns as soon as it gets an HTTP response; a Webhook activity calls out and then waits, the pipeline stays paused until the called system calls back to ADF's own callback URL (or a timeout is hit), the right shape for human approval gates or long running external processes that report back on their own schedule.

Terms used.
Parameter, see./dictionary.md
Variable, see./dictionary.md
Lookup activity, see./dictionary.md
ForEach activity, see./dictionary.md
Execute Pipeline activity, see./dictionary.md
Self hosted integration runtime (SHIR), see./dictionary.md
Control table, see./dictionary.md

Going deeper./L02 integration runtimes.md, the self hosted IR concurrency ceiling that makes the ForEach parallelism trap real, not theoretical./L03 copy activity.md, the Copy activity this lesson's child pipeline wraps and parameterizes./L05 transformation options.md, what the child pipeline does once the row has landed, and how to choose where transformation logic lives./L06 incremental loading.md, builds directly on this skeleton, adding a watermark column to the control table and a Lookup driven incremental loop././data engineering warehousing/ index.md, the conceptual companion guide for ETL/ELT theory this lesson deliberately does not re teach././error handling discipline/ index.md, general discipline behind the "unhandled Switch case fails silently" pitfall above.


Part 9. Transformation Options.

Transformation Options and How to Choose.
ADF gives you four honest places to put transformation logic, pick the one where the data already lives and the people who own it already work, or you'll be explaining a surprise bill and an unreadable pipeline to two different audiences.

Tier: Intermediate
Lesson handle: Given a transformation requirement (a join + aggregate + type conversion + upsert into a SQL Server sink), you can name the two or three viable ADF native ways to implement it, state the cost/readability/maintainability tradeoff of each in plain sentences, and default to the one an enterprise SQL Server shop would actually choose, with a specific, correct reason, not a vibe.

TL;DR.
ADF gives you roughly four places to put transformation logic: Mapping Data Flows (visual, Spark backed), Copy to staging + Stored Procedure MERGE (SQL backed), a Databricks/Synapse notebook activity (code, Spark backed), or an Azure Function activity (code, small bespoke logic).
Mapping Data Flows are genuinely no code, joins, aggregates, derived columns, pivots, surrogate keys, but every run provisions an ADF managed Apache Spark cluster behind the scenes. You are never managing that cluster, but you are always paying for it.
Data Flow billing is vCore hour on that managed cluster, and it has a real floor: warm up time, TTL warm idle time, and forgotten debug sessions all bill, and the practical minimum footprint is around 8 vCores, so a data flow that transforms 200 rows can cost meaningfully more than one that transforms 20 million.
The pattern most enterprise SQL Server shops actually run for relational transforms is Copy activity landing raw data in a staging table, then a Stored Procedure activity running the MERGE, readable by the DBAs who already own the target schema, testable with EXEC outside of ADF entirely, and running on SQL Server compute the business already pays for.
Reach for a Databricks or Synapse notebook activity when the workload is genuinely Spark scale or genuinely non relational (semi structured JSON, large scale dedup, ML feature prep), not as a default.
Reach for an Azure Function activity for small, bespoke, code shaped logic that doesn't belong in SQL or Spark at all, a vendor API call, a file decryption step, a checksum validation.
Wrangling Data Flows (Power Query style interactive prep) still exist in the product docs. Their future investment level is unclear, treat them as present, not as deprecated, and don't build a load bearing pipeline around them without checking current docs.
The decision heuristic that resolves nearly every ambiguous case: push the transform to where the data already lives and where the people who maintain it already work.

Intuition.

Picture four contractors you could call to renovate a kitchen. The first is a design build firm that shows up with their own scaffolding, their own crew, and their own equipment truck, they can build almost anything, but the truck has a minimum call out fee whether they're moving one cabinet or gutting the whole room, and the truck has to roll up and park before anyone lifts a hammer. That's a Mapping Data Flow: a Spark cluster ADF spins up on your behalf, does real work, and tears down, but the truck shows up and idles even for a two cabinet job.

The second contractor is the electrician who already lives in your building, already has a key, already knows where every wire runs because they wired the place originally. You hand them a punch list and they do the work with tools they already own, using knowledge they already have. That's the Stored Procedure MERGE pattern: SQL Server compute you already pay for, executed by the DBAs who already understand the schema, in a language (T SQL) they can read and test without touching ADF at all.

The third is a specialist you fly in for something genuinely outside normal scope, structural engineering on a load bearing wall. Expensive to mobilize, but worth it because the electrician can't do it and shouldn't try. That's Databricks or Synapse notebooks: real Spark scale or non relational work that legitimately needs a distributed compute engine and a real programming language.

The fourth is the handyman for one weird, small, specific task, reprogram the garage door remote. Doesn't need a truck, doesn't need the building electrician, just needs fifteen minutes and the right tool. That's an Azure Function activity: a vendor API call, a decrypt step, a bit of glue logic.

The mistake that costs enterprise ADF shops real money is calling the design build firm, with the truck and the minimum call out fee, for the garage door remote. That's what happens when a team defaults to Mapping Data Flows for a routine join and MERGE into SQL Server because the visual designer felt approachable, without anyone doing the arithmetic on what "no code" actually costs to run.

What's actually happening.

Mapping Data Flows: real Spark, hidden behind a canvas.

A Mapping Data Flow is authored as a drag and drop canvas, source transformations, joins, conditional splits, aggregates, derived columns, pivots/unpivots, surrogate key generation, and a sink. It looks and feels like a no code tool, and for authoring purposes it is: you are not writing Spark code, you are wiring boxes together and writing expressions in ADF's data flow expression language.

But a Mapping Data Flow does not execute inside the ADF service itself. It compiles down to a Spark job and executes as a pipeline activity, the "Data Flow activity", dispatched to a scaled out, ADF managed Apache Spark cluster. ADF provisions that cluster on demand, runs your transformation across it, and tears it down according to a Time To Live (TTL) setting you configure. This is a real, current, actively maintained execution path, the underlying Spark engine keeps receiving platform version bumps (newer Spark releases land under the hood) even while ADF's overall feature velocity elsewhere has slowed. Mapping Data Flows are not legacy; they are a live, still invested in transformation surface. They are just not free, and they are not instant.

The billing model, described conceptually and without dollar figures: you are billed for vCore hours consumed by the managed Spark cluster while it exists. The rate varies by cluster type (general purpose, memory optimized, compute optimized) and by core count. Critically, the meter does not start only when your rows begin processing, it includes:
Cluster warm up/startup time, the minutes the cluster spends coming online before it can execute anything.
TTL warm idle time, if you set a TTL so the cluster stays warm for reuse between pipeline runs (to avoid paying startup cost on every single run), that warm but idle window still bills.
Debug sessions, the interactive "debug" mode used while authoring a data flow spins up its own cluster session, and it is trivially easy to leave a debug session running in a browser tab and keep paying for it long after you've stopped actively working.

And there is a cost floor under all of it: the practical minimum footprint for a Data Flow cluster is around 8 vCores. That floor doesn't scale down. A data flow that joins two ten row lookup tables and a data flow that joins two ten million row fact tables can be billed on roughly the same cluster class floor if both are configured similarly, the trivial one just wastes almost all of the capacity it's paying for. This is the single most common "why is our ADF bill higher than expected" surprise in shops that adopted Data Flows enthusiastically for routine relational work.

None of this means Data Flows are a bad choice, for genuinely large scale transforms, complex reshaping, or transformations that need to run against multiple heterogeneous sources in one pass (files, SQL, and a REST sourced dataset all joining together, say), a Data Flow is doing real distributed compute work that a stored procedure cannot do at all. The point is that the "no code, drag and drop" framing hides a real, metered, non trivial compute substrate underneath, and treating it as free because you didn't write any code is the trap.

Copy to staging + Stored Procedure MERGE: the enterprise SQL Server default.

The pattern that dominates real engagements at shops whose data already lives in SQL Server, which describes most enterprise Microsoft stack shops, and describes Wealth Management back office data in particular, looks like this:
A Copy activity moves source data, as is or lightly filtered, into a staging table in the target SQL Server database (or Azure SQL / Managed Instance). No transformation happens in this step, it's a landing.
A Stored Procedure activity in the same pipeline then calls a T SQL stored procedure that does the actual transformation logic: joins, aggregates, type casts, business rules, and, most importantly, the MERGE statement that reconciles the staged rows against the target table on a business key (insert new, update changed, optionally handle deletes).

Why this wins on real SQL Server engagements, concretely:
Readable by the people who own the schema. A DBA or a senior developer who has never opened ADF in their life can open the stored procedure in SSMS, read the T SQL, and understand exactly what the transform does. Nothing about the business logic is locked inside a proprietary visual canvas.
Testable outside ADF entirely. You can EXEC the stored procedure directly against a copy of the staging table, step through it, add a PRINT, wrap it in a transaction and roll it back, use SSMS's query plan tooling, the full arsenal of SQL Server tooling that already exists in the shop, with zero ADF dependency for the testing loop.
Runs on compute the business already owns. If the target is an on prem SQL Server or an already provisioned Azure SQL tier, the transform executes on capacity that is already paid for as a fixed or reserved cost. There is no incremental per run compute meter being started specifically for the transformation step.
Often an order of magnitude cheaper than doing the equivalent join/aggregate/upsert work in a Mapping Data Flow, precisely because it avoids spinning up a separate managed Spark cluster (with its vCore hour billing and 8 vCore floor) for logic that a relational database engine, built for exactly this kind of set based operation, was already going to do efficiently.
Fits the existing skill and review culture. In a shop where the data engineering bench is really "SQL developers who also use ADF for orchestration," code review of a stored procedure diff in source control is a familiar, fast process. Code review of a Data Flow's JSON diff is not.

The tradeoff is real and worth stating plainly: a Stored Procedure MERGE approach only works cleanly when both source and target are relational and the transformation logic is expressible in set based SQL. It is the wrong tool for genuinely non relational shapes (nested JSON needing real unpivoting logic across variable schemas, for instance) or for transformations that need distributed compute because the data volume genuinely exceeds what a single SQL Server instance should be asked to chew through inline.

Databricks / Synapse notebook activity: for genuine Spark scale or non relational work.

When the transformation is legitimately beyond what a stored procedure should be asked to do, large scale joins across billions of rows where distributed compute meaningfully outperforms a single SQL Server instance, machine learning feature engineering, complex processing of semi structured or unstructured data (JSON documents with wildly variable schema, log files, text), ADF can invoke a Databricks notebook activity or a Synapse notebook activity as a pipeline step. ADF is still the orchestrator here (it triggers the notebook, passes parameters, waits for completion, and wires the result into downstream activities) but the actual transformation is real code, running on a real Spark cluster you or the platform team manage more directly than the fully abstracted Mapping Data Flow cluster.

This is the right default when the honest answer to "could a stored procedure do this" is no, not when a Data Flow felt easier to demo.

Azure Function activity: for small bespoke logic.

For a step that is genuinely small, bespoke, and code shaped, calling a vendor's REST API to fetch an exchange rate, decrypting a PGP encrypted vendor file before it can be parsed, computing and validating a checksum, an Azure Function activity lets a pipeline invoke a purpose built function app and use its return value. This is not a transformation engine in the Data Flow or notebook sense; it's a way to embed a small piece of custom logic that doesn't belong inside SQL and doesn't justify spinning up Spark.

Wrangling Data Flows: present, uncertain trajectory.

Wrangling Data Flows, a Power Query, style interactive data prep experience inside the ADF designer, aimed at analysts doing exploratory shaping rather than engineers writing pipelines, still exists in the current product documentation. This lesson will not call it deprecated, because there is no confirmed deprecation signal as of this writing. What can be said honestly: it does not appear to be where current active investment is concentrated, and a candidate should treat it as "still present, uncertain investment level" rather than either "thriving" or "dead." If you inherit a pipeline that uses one, don't panic, but don't build new load bearing logic on it without checking current Microsoft Learn docs for its status first.

The decision heuristic.

When the choice isn't obvious, one heuristic resolves almost every real case: push the transform to where the data already lives, and to where the people who already maintain that system already work.
Data already lives in SQL Server, and the team maintaining the target schema is DBAs and SQL developers becomes Copy to staging + Stored Procedure MERGE.
Data genuinely needs distributed compute or is genuinely non relational, and there's a Spark/Databricks team already operating that estate becomes notebook activity.
The step is a small, isolated piece of bespoke code with no natural home in SQL or Spark becomes Azure Function activity.
The transformation is complex reshaping across heterogeneous sources at real scale, and no team already owns an equivalent SQL or Spark process to extend becomes Mapping Data Flow, with the cost floor priced in up front, not discovered on the first invoice.

The workflow (copy this).

Deciding between the Stored Procedure MERGE pattern and a Mapping Data Flow for a concrete requirement, say, joining a daily transactions file to a positions dimension, aggregating, and upserting into a SQL Server fact table:
Ask where the target lives. If the sink is SQL Server (on prem, Azure SQL, or Managed Instance), the Stored Procedure pattern is in play by default. If the sink is a data lake, Synapse dedicated pool at real scale, or something non relational, weight toward Data Flow or notebook.
Ask who owns the transform logic today. If DBAs already maintain equivalent SSIS packages or stored procedures doing similar joins/merges, keep the logic in T SQL, you inherit their review process and their trust.
Build the Copy activity that lands source rows, unmodified or lightly filtered (see L03 copy activity.md for source/sink mapping and staged copy mechanics), into a staging table scoped to this pipeline run (truncate and reload or a run ID partitioned staging table, depending on concurrency needs).
Write the stored procedure that does the real work: join staging to the dimension/reference tables already in the target database, apply business rules and type casts explicitly (don't rely on implicit conversion, see the type mapping hazards in L03), and end with a MERGE statement keyed on the business key.
Add a Stored Procedure activity to the pipeline immediately after the Copy activity, passing any needed parameters (batch/run identifiers, watermark values, see L06 incremental loading.md for the watermark driven variant of this same shape).
Test the stored procedure standalone first, in SSMS, against a snapshot of the staging table, before wiring it into the pipeline, this is the whole point of the pattern: you get a fast, ADF free test loop.
If, during design, you find the join/aggregate genuinely can't be expressed cleanly in set based SQL (deeply nested JSON reshaping, a machine learning scoring step, volumes that make single instance SQL Server processing impractical), that's your signal to reconsider, evaluate a Mapping Data Flow or notebook activity instead of forcing it into T SQL.
If you do reach for a Mapping Data Flow, set the TTL deliberately (not left at a default you haven't read), close debug sessions when you step away, and size the cluster type/core count to the actual workload rather than accepting whatever the designer defaults to, treat the vCore floor as a known, budgeted cost, not a surprise.

Produce the artifact.

Build a small pipeline, pl transform compare, that implements the same transformation twice so you can feel the tradeoff instead of just reading about it:
Version A: Copy activity landing a sample source table (a few thousand rows is plenty) into a staging table, then a Stored Procedure activity running a MERGE that joins staging to a reference table, computes one aggregate column, and upserts into a target table on a business key.
Version B: the identical join/aggregate/upsert logic authored as a Mapping Data Flow against the same source and target.

Run both, then write down, in one page:
The wall clock duration of each run (including the Data Flow's cluster startup time, don't discard it as "just warm up").
What each authoring surface looked like to build and to review, could you hand the Data Flow's logic to a DBA who has never opened ADF and have them understand it as fast as the stored procedure?
Where you'd point a teammate to test each in isolation, without touching ADF.

This artifact is what lets you answer "when would you use a Data Flow versus a stored procedure" in an interview with a story instead of a definition.

Pitfalls.
Defaulting to Mapping Data Flows because the visual designer felt approachable, for a transform that was really just a SQL join and an upsert. The tell: the pipeline's monthly compute cost line for Data Flow activities is disproportionate to the data volumes it's moving, and nobody on the team can explain why in one sentence.
Leaving a Data Flow debug session open in a browser tab overnight. The tell: a billing anomaly with no corresponding scheduled pipeline run to explain it, the debug cluster was live and billing the whole time nobody was looking at the tab.
Setting a long TTL "to make reruns faster" without noticing that TTL warm time bills too. The tell: the Data Flow activity's actual execution time is short, but the associated compute cost doesn't match, the warm window between runs is quietly eating the savings.
Building genuinely complex business logic inside a Mapping Data Flow's expression builder instead of a stored procedure, then discovering no one on the DBA team can review or maintain it. The tell: every change to that logic routes through the one person who authored the original Data Flow, because nobody else can read a Data Flow diff in source control the way they can read a T SQL diff.
Implicit type coercion inside a Data Flow's derived column or join logic silently changing precision, the same category of hazard covered for Copy activity mappings in L03, a decimal quietly losing precision through an intermediate Spark type is just as real a defect in a Data Flow as in a Copy activity, and just as unacceptable in a Wealth Management reconciliation context.
Reaching for an Azure Function activity for something that's really a bulk data transformation, because "just write some code" felt simple, Functions have execution time and payload size constraints that make them a poor fit for anything beyond small, bounded, per record or per file logic; using one to transform an entire dataset row by row instead of set based SQL or Spark is a performance and maintainability trap.
Assuming Wrangling Data Flows are either fully deprecated or fully strategic, neither claim is currently supportable. Building a new, load bearing pipeline around one without checking current docs, or ripping one out reflexively because "it must be dead," are both unearned conclusions.

Common misconception.
"Data Flows are the modern, code free way to do transformations in ADF, so they should be the default choice over writing stored procedures."

This gets the framing backwards. "No code to author" is not the same as "free or cheap to run", Data Flows still spin up a real, metered Apache Spark cluster with a meaningful cost floor, warm up time, and debug session exposure. For the relational join aggregate upsert shape that dominates enterprise SQL Server ETL, the Stored Procedure MERGE pattern is usually both cheaper and more maintainable, precisely because it reuses compute and expertise the shop already has rather than introducing a new, separately billed, separately reviewed execution engine.
"SSIS and stored procedure based transforms are the 'old way'; Mapping Data Flows are the 'new way' and therefore strictly better."

Newer is not automatically better fit. Mapping Data Flows are a legitimate, current, still invested in tool for genuinely complex or large scale reshaping, but "current" doesn't mean "correct for every transform." Choosing the transformation surface is an engineering decision driven by where the data lives and who maintains it, not a chronology of feature releases.

Check yourself.

Q1: A Mapping Data Flow is described as "no code." What compute actually executes it, and what does that imply for cost?
It compiles to a Spark job and runs on a scaled out, ADF managed Apache Spark cluster that ADF provisions per run and tears down according to a TTL setting. Cost implication: you're billed vCore hours on that managed cluster, including startup/warm up time, TTL warm idle time, and debug sessions, with a practical floor around 8 vCores, so even a trivial data flow carries a real, non zero cost floor.

Q2: Describe the Copy to staging + Stored Procedure MERGE pattern and name three concrete reasons enterprise SQL Server shops favor it.
A Copy activity lands source data unmodified into a staging table; a Stored Procedure activity then runs a T SQL MERGE that joins/transforms staging against reference/target tables and upserts on a business key. Reasons: (1) readable by DBAs who already own the schema, in a language they already know; (2) testable outside ADF via a direct EXEC in SSMS; (3) runs on SQL Server compute the business already owns, avoiding a separately metered compute engine, and is often an order of magnitude cheaper than an equivalent Data Flow.

Q3: When is a Databricks/Synapse notebook activity the right choice over a stored procedure, and when is an Azure Function activity the right choice over either?
Notebook activity: when the transform is genuinely Spark scale (volumes or joins beyond what a single SQL Server instance should handle inline) or genuinely non relational (semi structured/unstructured data, ML feature work), situations a stored procedure legitimately cannot do well. Azure Function activity: for small, bespoke, code shaped logic with no natural home in SQL or Spark, a vendor API call, file decryption, a checksum, not for bulk dataset transformation.

Q4: Name three specific things that cause a Mapping Data Flow to bill more than its actual transformation time would suggest.
Cluster warm up/startup time before any rows are processed; TTL warm idle time between runs (kept warm to speed up reuse, but still billing while idle); and forgotten/left open interactive debug sessions that keep a cluster session alive and billing after the author stopped actively working.

Q5: What is the current, honest status of Wrangling Data Flows, and what's the wrong thing to say about them in an interview?
Honest status: still present in current ADF documentation, with no confirmed deprecation signal, but also no confirmed strong current investment signal either. The wrong thing to say: flatly calling them "deprecated" (unverified) or flatly calling them a strategic, actively growing feature (also unverified). The defensible answer is "present, uncertain investment level."

Q6: State the one sentence decision heuristic for choosing a transformation surface, and apply it to a case where source and target are both on prem SQL Server tables maintained by a DBA team.
Heuristic: push the transform to where the data already lives and where the people who maintain it already work. Applied: since both source and target are SQL Server and a DBA team already owns that schema and tooling, the default choice is Copy to staging plus a Stored Procedure MERGE, not a Mapping Data Flow, because that's where the data already lives and who already maintains it.

Terms used.
Mapping Data Flow, see./dictionary.md
Apache Spark, see./dictionary.md
Time To Live (TTL), see./dictionary.md
vCore, see./dictionary.md
Stored Procedure activity, see./dictionary.md
MERGE (T SQL), see./dictionary.md
Staging table, see./dictionary.md
Databricks / Synapse notebook activity, see./dictionary.md
Azure Function activity, see./dictionary.md
Wrangling Data Flow, see./dictionary.md

Going deeper.
L03 copy activity.md, the Copy activity mechanics (staged copy, type mapping hazards, fault tolerance) that feed the staging step in the Stored Procedure MERGE pattern.
L04 control flow metadata driven.md, how a Stored Procedure activity's parameters get driven by the metadata driven control table pattern at scale.
L06 incremental loading.md, the watermark loop that this lesson's Copy to staging pattern feeds into for incremental, idempotent loads.
L10 architecture and judgment.md, where Data Flows, Databricks Workflows, and dbt sit relative to each other in the broader product/tooling landscape././data engineering warehousing/ index.md, the conceptual companion guide for ETL/ELT theory, dimensional modeling, and modern stack transformation patterns (dbt, Airflow) not re taught here././cloud cost finops/ index.md, general cloud cost management discipline that generalizes the Data Flow cost floor lesson beyond ADF specifically.


Part 10. Incremental Loading.

Incremental Loading, Idempotency, and Backfills.
The whole game is: capture "current" once, at the top of the run, and never trust "now" again, everything else in this lesson is enforcing that one rule.

Tier: Intermediate
Lesson handle: You can draw the four step watermark loop from memory, explain the exact ordering bug that silently drops rows, and state, without conflating them, the difference between a ModifiedDate column, SQL Change Tracking/CDC as a source side mechanism, and ADF's top level Change Data Capture factory resource.

The conceptual case for incremental over full loads (why you don't re read the whole source table every night, cost and window time tradeoffs, ETL vs ELT framing) lives in././data engineering warehousing/ index.md and is not repeated here. This lesson is about how the watermark loop is actually wired in ADF, the specific activities, the specific ordering, and the specific way that ordering breaks.

TL;DR.
Incremental loading in ADF is almost always a watermark loop: a control table holds "last value loaded," a Lookup reads it, a Copy pulls everything newer, a stored procedure MERGEs it in, and only after the MERGE succeeds does a second stored procedure advance the watermark.
The single most important design decision: capture the new watermark as the source's current max value at the START of the run, not as GETDATE/utcnow at the end. Get this backwards and you permanently skip rows written mid run.
MERGE (upsert) on a business key is what makes the whole pipeline idempotent, you can rerun the same window twice and get the same result, which is what makes retries, reruns, and backfills safe operations instead of terrifying ones.
A ModifiedDate watermark is blind to deletes and can be blind to hard to timestamp updates. Row level visibility into inserts/updates/deletes comes from SQL Change Tracking or SQL CDC on the source database, a source side mechanism, separate from anything ADF branded.
ADF also ships a top level Change Data Capture (CDC) factory resource, a first class object next to pipelines and datasets, configured with no pipeline authoring, and it is the one ADF construct that runs continuously instead of in discrete triggered batches. Don't conflate this with SQL CDC on the source, or with "CDC" used loosely to mean "any change detection mechanism."
Backfill is just a parameterized rerun of the same idempotent pipeline over an explicit date range, it's boring in a good pipeline and a nightmare in a pipeline that wasn't designed to be rerun.
Late arriving, out of order data is handled by deliberately overlapping the window you re pull (a lookback), relying on MERGE's idempotency to make re touching already loaded rows harmless.

Intuition.

Think of the watermark loop like a bookmark in a very long book that someone else keeps writing new pages into while you're reading.

You don't mark your page as "wherever I am right now" the instant you finish a chapter, because while you were reading, the author may have inserted three new pages behind your bookmark that you hadn't gotten to yet. If you move your bookmark to "the last page in the book as of this second," you will never go back and read those three pages. They're gone from your process forever, even though they exist in the book.

Instead, the correct move is: before you start reading, note down "the book currently ends at page 412." Read until page 412. Then move your bookmark to 412, not to "whatever page the book is on now," because more pages may have been added while you were reading chapters 380, 412.

That's the entire lesson. Capture the boundary before you start moving, move up to that boundary, then advance the bookmark to that same boundary, never to "now."

What's actually happening.

The four step loop, in order.
Lookup: read the watermark. A Lookup activity queries a small control table (commonly named something like WatermarkTable or ControlTable) for the last successfully loaded value for this source/table pair, typically a or a monotonically increasing key like an identity column or a RowVersion/ROWVERSION value that was captured last run.
Lookup: capture the new watermark, right now, before touching the source rows. A second Lookup (or the same one, restructured) queries the source for at this moment, this is the new candidate watermark. It is captured as one of the very first things the pipeline does, before the Copy activity below runs.
Copy: move the delta to staging. A Copy activity selects rows where the watermark column is greater than step 1's value and less than or equal to step 2's captured value, landing them in a staging table (or staging blob, for a copy to staging pattern). Bounding the query with an upper limit, not just, is what makes step 2's early capture actually matter; more on why below.
Stored procedure: MERGE on business key. A activity runs a MERGE statement against the real target table, matching staging rows to target rows on the business key (not an ADF generated surrogate, not the watermark column itself), updating matches, inserting new rows.
Stored procedure: advance the watermark, only after step 4 succeeds. A second, separate activity writes step 2's captured value into the control table as the new "last loaded" value, replacing what step 1 read.

Here's the loop as a picture:

The watermark loop: capture then copy then merge then advance, in that exact order.

Why the ordering is the whole lesson.

The bug that this lesson exists to prevent: a pipeline that captures the new watermark as GETDATE/utcnow taken after the Copy activity finishes (or worse, uses the trigger's scheduled time as the watermark). That looks harmless in testing because nothing is writing to the source concurrently. In production, at 2am, while your Copy activity is mid flight pulling last night's trades, a late batch job or an upstream OLTP write lands three new rows in the source table with a ModifiedDate a few seconds before your Copy activity finishes. If your new watermark is "whatever time it is when the pipeline wraps up," those three rows now have a ModifiedDate earlier than your new watermark, but they were never included in the Copy's result set, because the Copy's query already ran. Next run, your clause excludes them too, because the watermark you just wrote is now later than their timestamp. They are gone. Not delayed, permanently skipped, with no error, no failed activity, nothing in the monitoring pane to flag it. In a wealth management shop this is a position or a transaction that silently never reconciles, discovered (if you're lucky) by a human weeks later cross checking a custodian statement.

Capturing the watermark candidate as read from the source at the start of the run closes this gap: anything written after that capture point, even mid run, has a value greater than your new watermark and will simply be picked up cleanly on the next run. Nothing is lost, it's just one run later than you might have expected. That's the correct failure mode: a one run delay, not a permanent gap.

Idempotency comes from the MERGE, not from the Copy.

The Copy activity by itself has no opinion about duplicates, if you ran the same Copy twice, you'd get the delta rows landed in staging twice (or, depending on sink settings, an insert failure on a second run). Idempotency, the property that rerunning the same logical operation twice produces the same end state as running it once, comes entirely from the stored procedure's MERGE matching on a business key: customer ID plus effective date, account plus transaction ID, whatever uniquely identifies a real world fact. MERGE means "if a row with this business key already exists in the target, update it to match staging; if it doesn't, insert it." Run the same staging batch through that MERGE ten times and the target ends up identical to running it once.

This is precisely why rerun from failed activity (covered properly in./L09 monitoring and operations.md) is only safe to click when the underlying load is built this way. If your "incremental load" instead did a blind, rerunning it after a partial failure duplicates every row that made it through the first time. The MERGE is the entire reason a 2am on call rerun is a shrug instead of a data integrity incident.

File sources: last modified filtering instead of a watermark column.

For file based sources (a blob container, an SFTP drop, an on prem file share reached via the self hosted IR), there's usually no ModifiedDate column to query, but the file system itself has a last modified timestamp per file. ADF's file based datasets support filtering by a modified date range at the Copy activity level, so the same shape of loop applies: read the last processed cutoff from the control table, capture "now" (or more precisely, the max last modified timestamp actually observed among files at the start of the listing operation) as the new candidate, copy files whose last modified falls in that window, and only advance the control table cutoff after the downstream load succeeds. The ordering hazard is identical: a file that finishes uploading to the share mid run, with a last modified timestamp technically inside your window but discovered by the file listing after your candidate watermark was already fixed, needs to be safely deferred to next run rather than silently missed, which is exactly why the candidate is captured before the listing/copy step, not derived from it afterward.

Why a ModifiedDate watermark cannot see deletes.

A watermark column tells you about rows that were inserted or updated since last time. It says nothing about rows that were deleted. If a row existed with, got deleted at, your query never sees it, it's just gone from the source, with no trace in the column you're filtering on. Your target table will happily keep serving a row that no longer exists upstream, forever, unless something else tells you it was deleted.

This is a real and common gap even in shops that think they've "solved" incremental loading, a ModifiedDate based pipeline handles inserts and updates perfectly and quietly diverges from the source on deletes, sometimes for years, until a reconciliation report catches a row count mismatch.

The fix is to bring in a mechanism that captures row level change events, including deletes, as an input:
SQL Change Tracking, a lightweight, version number based feature on the source SQL Server/Azure SQL database that tracks which rows changed (insert/update/delete) since a given version, without storing full before/after values.
SQL CDC (Change Data Capture), a heavier feature on the source database that captures full before/after row images of changes into change tables, at the cost of more storage and overhead on the source.

Both of these are source database features, configured on SQL Server or Azure SQL itself, that a Copy activity (or Data Flow) can then query as an input, ADF is consuming their output, not implementing them. This is the piece that most candidates get fuzzy on, so keep the sentence sharp: SQL Change Tracking and SQL CDC are database side mechanisms that make deletes and precise change history visible; a ModifiedDate column is an application side convention that cannot.

The ADF level Change Data Capture (CDC) factory resource, a distinct thing.

Do not conflate the above with ADF's own Change Data Capture resource. This is a top level object in the factory, sitting alongside Pipelines, Datasets, Data Flows, and Triggers in the ADF authoring tree, not a checkbox inside a Copy activity. It is configured as a guided experience: pick a source, optionally add a light transform, pick a destination, and that's it, no pipeline authoring required. You are not building a watermark loop by hand for this pattern; the CDC resource is the pattern, packaged.

The property that makes it genuinely different from everything else in ADF: it is the one construct in the entire product that runs continuously, rather than firing as a discrete, triggered batch run. Every pipeline in ADF, no matter how it's triggered (schedule, tumbling window, event), executes as a run that starts, does its work, and ends. The CDC resource instead stays "on," polling for and forwarding changes at a configurable latency (how frequently it wakes up to check for new changes), closer to a continuously running micro batch/streaming process than to a triggered pipeline run. Billing follows that shape too: while it's actively processing, only a small General Purpose data flow compute footprint (on the order of a handful of vCores) is billed, qualitatively cheap relative to spinning up a full Mapping Data Flow cluster, but still a real, continuous cost line rather than a per run charge, which is worth flagging to whoever owns the Azure bill.

So, three distinct things, one word "change," and this is the sentence that separates them cleanly for an interview:
"ModifiedDate filtering is an application level convention I write myself. SQL Change Tracking/CDC is a source database feature that gives me row level change visibility including deletes, which I feed into my own pipeline as an input. ADF's Change Data Capture resource is a completely separate, top level factory object, a no code, continuously running source to destination artifact, not something I'd hand build a watermark loop inside of."

Backfill: the same idempotent pipeline, parameterized over a range.

A backfill is not a special pipeline. It's the same idempotent, MERGE based load, invoked with explicit start/end parameters instead of "read the watermark, copy to current max", because you already know the exact range you need re loaded (a source system was down for three days, a bug in a prior release corrupted two weeks of loads, a new table is coming online and needs twelve months of history). Concretely this usually means:
Adding pipeline parameters like /, defaulting to the watermark loop behavior when not supplied, but overridable for a manual/backfill invocation.
Driving the Copy activity's filter predicate off those parameters instead of the Lookup derived watermark when they're present.
Deliberately not touching the control table's stored watermark during a backfill run unless the backfill covers the most recent window, you don't want a historical backfill for January to accidentally rewind your "current" watermark backward.
Running the backfill as one or several invocations from a small driver (or via the metadata driven ForEach pattern from./L04 control flow metadata driven.md) iterating day by day or week by week over the historical range, rather than one giant single shot pull that risks timing out or overwhelming the source.

This is exactly why idempotency isn't a nice to have property, it's the thing that makes "just rerun January 3rd through January 17th" a five minute operation instead of a multi hour manual reconciliation exercise involving deleting rows by hand and hoping you got the boundaries right.

Late arriving and out of order data: overlap the window on purpose.

Some sources genuinely deliver rows late relative to their own logical timestamp, a custodian file processed at 11pm might contain a correction to a trade that logically happened three days ago, stamped with an old business date but a recent ModifiedDate; or a distributed upstream system commits out of strict timestamp order under load. A watermark loop that trusts a hard boundary with zero slack will occasionally miss rows that land just past where the previous run's watermark was fixed, if the source's write visibility isn't perfectly synchronized with its own timestamp column.

The standard mitigation is a deliberate lookback overlap: instead of querying strictly, subtract a small buffer, re pull, say, the last hour or the last day in addition to the new delta, and let the MERGE's business key matching harmlessly re update rows that were already loaded correctly. The overlap costs a bit of redundant I/O; it buys protection against a class of silent miss bugs that are otherwise very hard to detect, because nothing fails, nothing errors, a row is just quietly one run late or entirely absent. The size of the overlap is a judgment call informed by how badly out of order the specific source is known to be, a well behaved Azure SQL OLTP source might need none; a batch file drop from an external custodian with its own timezone quirks might justify a 24 hour lookback.

The workflow (copy this).
Design the control table first, before touching ADF. Minimum columns: TableName (or SourceKey), LastWatermarkValue, LastRunId, LastUpdatedUtc. One row per source table being incrementally loaded.
Build the "get last watermark" Lookup activity against the control table, filtered to the current table's row. Reference its output downstream as.
Build the "get new watermark" Lookup activity immediately after, querying (or the equivalent for a file source, a max last modified query). This must run, and its query must execute, before the Copy activity below, not be derived from the Copy's own output afterward.
Build the Copy activity, source query parameterized with both watermark values, e.g. a query like, sinking to a staging table (or staging blob if you're bulk loading per./L03 copy activity.md).
Build the MERGE stored procedure, invoked via a Stored Procedure activity, matching staging to target on the business key, handling insert or update in one statement.
Build the watermark advance stored procedure, invoked via a second Stored Procedure activity, writing the captured new watermark value (not a fresh GETDATE) into the control table, and wire it with a Success dependency condition off the MERGE step, so it only runs after the MERGE completes without error.
Parameterize the whole pipeline for table name / source query / target table so it slots into the metadata driven ForEach pattern from./L04 control flow metadata driven.md rather than being copy pasted per table.
Add backfill parameters (windowStart, windowEnd) with sensible defaults so the exact same pipeline definition serves both the nightly incremental run and a manual historical backfill invocation.
Decide, in writing, on lookback overlap for this specific source based on how out of order its writes are known to be, and bake the overlap into the Copy activity's lower bound expression.
If the source needs delete visibility, evaluate turning on SQL Change Tracking or SQL CDC on the source database (a DBA conversation, not an ADF only decision) and design a separate delete reconciliation step (comparing target keys against the change tracking output, or issuing deletes flagged by CDC) rather than assuming the MERGE alone handles it, MERGE without an explicit clause (used cautiously, and usually scoped tightly) will not remove rows on its own.

Produce the artifact.

Build (in a scratch SQL Server / Azure SQL database, or written out as SQL scripts if you don't have a sandbox) the three pieces of this loop end to end:
A ControlTable DDL script plus seed row.
A MergeStagingIntoTarget stored procedure that does a real MERGE on a business key you define (e.g., a fake Trades table keyed on ).
A written out (not necessarily executed) ADF pipeline JSON skeleton, or a plain English activity list if you don't have a live ADF factory to build in, showing the five activities in order with their dependency conditions: Lookup becomes Lookup becomes Copy becomes Stored Procedure (MERGE) becomes Stored Procedure (advance watermark), with the last step's dependency condition set to Success on the MERGE step.

Then write one paragraph, in your own words, answering: "If someone swapped step 2 to run after the Copy activity instead of before it, what specific rows get lost, and why would nothing in monitoring show it?" If you can answer that without looking back at this lesson, you own the rung.

Pitfalls.
Watermark captured after the Copy runs (or from the trigger's scheduled time). The tell: data quality audits occasionally find a row that exists in the source but never appears in the target, with no failed activity run anywhere in the pipeline's history, because nothing failed; the row was just excluded from every future query's WHERE clause. This is the ordering bug from "What's actually happening," and it's the most common real world incremental loading defect.
Advancing the watermark before confirming the MERGE succeeded. The tell: a pipeline run partially fails (the MERGE stored procedure errors out on a deadlock or a data type mismatch) but the control table still shows the run as complete, because the watermark advance step wasn't gated on the MERGE's success. The next run's delta query now silently skips exactly the rows that failed to load.
Treating the business key as the watermark column, or vice versa. The watermark column exists purely to bound which rows to pull; the business key exists purely to decide insert vs. update in the MERGE. Conflating them (e.g., MERGE matching on ModifiedDate) produces duplicate rows the moment two records share a timestamp, or update clobbering when a stale reload overwrites a business key with older data.
No lower bound on the delta query. A Copy filter of with no upper bound re reads everything written since last run up to whenever the query happens to execute, which reintroduces the exact race condition the watermark loop exists to prevent, just moved one layer down.
Assuming ModifiedDate filtering handles deletes. The tell: a reconciliation report shows the target has more rows than the source, growing slowly over time, with no obvious cause, rows deleted upstream just never get removed downstream because nothing in a pure watermark loop ever looks for them.
Backfill accidentally rewinds the "live" watermark. Running a historical backfill through logic that unconditionally writes to the control table can reset "last loaded" back to an old date, causing the next scheduled incremental run to re pull a huge unintended range. Backfill logic should update the control table only when it's explicitly extending the live watermark forward, not whenever it runs at all.
No lookback overlap on a source known to write out of order, or a "safety" overlap so large it triples the daily delta volume for no measured reason (an unmonitored guess rather than a sized decision), go back to the source system's actual observed lateness before choosing a window rather than picking a number that "feels safe."
ForEach fan out over many tables running this loop in full parallel against one on prem SQL Server through a single self hosted IR, covered in depth in./L04 control flow metadata driven.md, but worth flagging here too: an incremental loop's Lookup then Copy then Lookup then Copy pattern, multiplied by fifty tables running concurrently, is a source capacity problem before it's an ADF problem.

Common misconception.
"I have a ModifiedDate column and I filter on it, that's Change Data Capture."

No. A ModifiedDate filter is application level convention with no visibility into deletes and no formal guarantee of completeness. SQL Change Tracking / SQL CDC are actual database features that track row level changes including deletes. And ADF's Change Data Capture resource is a distinct, top level, continuously running factory object entirely separate from either. All three get called "CDC" casually in conversation; in an interview, keep them separated.
"Advancing the watermark to GETDATE/the pipeline's start time is basically the same as capturing the source's max value, it's close enough."

It is not close enough. GETDATE is a clock reading with no relationship to what's actually in the source table; the source's is a fact about the data itself. The gap between the two is exactly the window in which a row can be written, missed by the Copy, and then permanently excluded because the watermark moved past it. This gap can be seconds most nights and catastrophic on the one night it matters.
"Idempotency is an ADF feature I turn on."

Idempotency isn't a checkbox anywhere in ADF. It's a property of the MERGE logic you write, specifically that it matches on a real business key and treats every invocation as safe to repeat. ADF gives you the orchestration primitives (Copy, Stored Procedure, parameters) to build an idempotent loop; it doesn't provide idempotency for you.

Check yourself.

Why must the "new watermark" value be captured from the source at the start of the run, rather than computed as the current time when the pipeline finishes?

Because rows can be written to the source during the run, after the Copy activity's query has already executed. If the new watermark is set to "now" at the end of the run, those late arriving rows get a ModifiedDate earlier than the new watermark but were never included in this run's Copy, and the next run's filter will exclude them too, permanently skipping them with no error anywhere. Capturing the source's actual at the start, before the Copy runs, guarantees anything written after that point simply waits for the next run instead of disappearing.

What makes an incremental load pipeline "idempotent," and which specific activity is responsible for that property?

Idempotency, safely rerunnable, same result no matter how many times it runs, comes from the MERGE (upsert) logic in the stored procedure that loads staging into the target, matching rows on a business key. Insert if the key doesn't exist, update if it does. The Copy activity and the watermark Lookups have no opinion about duplicates on their own; the MERGE step is what absorbs a rerun without creating duplicate or corrupted rows.

Why can't a ModifiedDate based watermark ever detect a deleted row, and what two source side mechanisms fill that gap?

A watermark filter only ever asks "what changed since X," where "changed" means a row with a ModifiedDate greater than X exists in the source right now. A deleted row has no ModifiedDate to compare, it's simply absent from the result set, indistinguishable from a row that was never touched. SQL Change Tracking (lightweight, version based) and SQL CDC (heavier, captures before/after row images) are source database features that explicitly log deletes as change events, giving a downstream pipeline something concrete to act on.

Name three distinct things that all get casually called "CDC" in ADF conversations, and the one sentence difference between each.

(1) ModifiedDate/last modified filtering, an application level convention, no delete visibility, hand built by you. (2) SQL Change Tracking / SQL CDC, a source database feature giving row level change visibility including deletes, consumed by ADF as an input. (3) ADF's top level Change Data Capture factory resource, a no code, guided source becomes destination artifact and the one ADF construct that runs continuously rather than in discrete triggered batch runs.

What is a backfill, mechanically, and why does an idempotent pipeline make backfills low risk?

A backfill is the same watermark loop pipeline invoked with explicit start/end date parameters instead of deriving its range from the control table, e.g., "reload January 3rd through January 17th" as pipeline parameters driving the Copy activity's filter. Because the MERGE step is idempotent, rerunning that range as many times as needed produces the same correct end state every time, so a backfill is just "run this pipeline again with different parameters" rather than a bespoke, risky, hand checked operation.

What problem does a lookback overlap solve, and what property of the pipeline makes it safe to re pull rows you've already loaded?

It solves late arriving or out of order data, rows whose write visibility on the source doesn't line up cleanly with the timestamp the watermark filter trusts, which can otherwise slip past a hard watermark boundary and get missed. Deliberately re pulling a small overlapping window (e.g., the last hour or day, in addition to the new delta) catches those stragglers. It's safe specifically because the MERGE is idempotent on business key, re touching an already correctly loaded row just updates it to the same values, at the cost of a bit of redundant I/O.

Terms used.
Watermark, see./dictionary.md
MERGE / upsert, see./dictionary.md
Idempotency, see./dictionary.md
Business key, see./dictionary.md
Change Data Capture (CDC), see./dictionary.md
SQL Change Tracking, see./dictionary.md
Control table, see./dictionary.md
Backfill, see./dictionary.md
Staging table, see./dictionary.md

Going deeper./L04 control flow metadata driven.md, the Lookup/ForEach/parameter machinery this lesson's pipeline is built from, and the ForEach parallelism trap that bites hardest on exactly this kind of per table incremental loop./L05 transformation options.md, why the MERGE step is usually a Stored Procedure activity rather than a Mapping Data Flow, and when that choice flips./L07 triggers and scheduling.md, tumbling window triggers add their own per window state and rerun semantics, which interacts with (and can substitute for parts of) the watermark loop's bookkeeping./L09 monitoring and operations.md, rerun from failed activity is only a safe button to press on top of the idempotency this lesson builds././data engineering warehousing/ index.md, the conceptual companion guide: ETL vs ELT, dimensional modeling, and why incremental loading matters in the first place, none of which is re taught here.


Part 11. Triggers And Scheduling.

Triggers, Windows, and the Nightly Batch Cycle.
Schedule triggers fire and walk away; tumbling window triggers stay married to the job until every window is loaded, retried, or explicitly forgiven, and in a wealth management shop, that difference is the whole game.

Tier: Advanced
Lesson handle: You can look at a nightly batch requirement, "custodian files land at 11pm, reports go out at 6am, source system must be untouched after 5am", and translate it into a specific trigger choice, a concurrency policy, and a written answer for "what happens if last night's run is still going when tonight's window opens."

TL;DR.
ADF currently ships three trigger categories: schedule (wall clock recurrence, "every day at 2am"), tumbling window (fixed size, non overlapping, contiguous time slices that ADF tracks state for), and event based (a blob created/deleted in storage via Event Grid, or a custom event).
A schedule trigger is fire and forget: it kicks off a pipeline run and has no idea whether last night's run succeeded, is still running, or never ran at all. A tumbling window trigger owns a window of time, it knows the window's status, retries it per a configured policy, and can backfill automatically from a past start date.
Tumbling window triggers can depend on up to five other triggers, including themselves, a self dependency chain ("the 2:00 window doesn't start until the 1:00 window succeeds") gives you a dependency graph across time without building one giant pipeline.
In a regulated financial shop the nightly batch window is not a technical parameter, it's a business commitment with named actors on both ends: custodian files landing at a fixed time, a report deadline the business will hear about if missed, and an OLTP system that must be left alone before the trading day resumes. Every "can we make it faster" question is actually "do we have enough time and enough concurrency headroom before 5am."
Overrun handling, pipeline concurrency limits, activity timeouts, and what happens when a trigger fires again before the last run finished, is a policy decision, not a default you can leave alone. The default is rarely what the business wants, and an overlapping run producing a double load is a reconciliation break, which in this world is a Monday morning phone call.
This lesson is the scheduling layer; the idempotency that makes a rerun of a window safe is covered in L06 and the failure visibility layer that tells you a window broke is covered in L09. Read those two alongside this one, triggers, idempotent loads, and monitoring are three legs of the same stool.

Intuition.

Think of a schedule trigger as an alarm clock and a tumbling window trigger as a shift supervisor.

The alarm clock rings at 2am. It doesn't know or care whether you got up yesterday, whether you're still asleep from a late night, or whether the thing you were supposed to do at 2am yesterday actually got done. It just rings, on schedule, forever. If you want to know what happened after it rang, you have to go check yourself, the alarm clock keeps no state about outcomes.

The shift supervisor is different. She owns the 1am to 2am shift as a thing, not a moment. She knows whether that shift's work got done, half done, or not attempted. If the 1am shift didn't finish, she can hold the 2am shift back until it does (self dependency). If yesterday's Tuesday night shift got skipped because the building was closed, she can go back and run it later without disturbing tonight's shift (backfill). And when you ask "did the load for 1am 2am on August 3rd complete," she has a direct, specific answer, a status for that exact window, rather than "well, the alarm rang, so presumably."

Event based triggers are a third animal entirely: a doorbell, not an alarm clock or a supervisor. Something external happens, a file lands in a storage container, and Event Grid rings the bell. No clock involved at all.

The nightly batch window itself is the shift the supervisor is managing: a fixed span of hours between "the raw material shows up" (custodian files at 11pm) and "the output is due" (reports at 6am), bounded on the far end by "don't touch the live system after this hour" (5am cutoff before markets/OLTP resume). Every ADF trigger and concurrency decision in this lesson exists to protect that shift.

What's actually happening.

The three trigger types, mechanically.

Schedule trigger. A recurrence definition, frequency (minute, hour, day, week, month), an interval, a start time, optional end time, and optional advanced scheduling (specific days of week, specific hours/minutes). When the wall clock hits a matching time, ADF starts a run of every pipeline attached to that trigger. That's the entire contract. The trigger does not inspect whether the previous run finished, whether it succeeded, or whether there's a backlog. It is stateless with respect to outcomes, it only tracks "did I fire at this timestamp," which is why you'll see it used for the ordinary case: "run this ingestion pipeline every day at 6am" where a missed or overlapping run is tolerable or handled elsewhere.

Tumbling window trigger. This is a genuinely different object, not a fancier schedule. You configure a fixed window size (say, one hour) and a start date. ADF then owns a contiguous, non overlapping sequence of windows from that start date forward, 00:00, 01:00, 01:00, 02:00, 02:00, 03:00, and so on, forever, with no gaps and no overlaps. Each window is a first class entity with its own status (waiting, running, succeeded, failed) that you can see and act on individually in the monitoring UI. Two consequences fall out of this:
Backfill is automatic, not a special procedure. If you set the trigger's start date to a date in the past, ADF walks forward from that date generating and running every window between then and now (subject to a configurable concurrency limit on how many it runs at once). You don't write a separate "backfill script", you set a start date and the trigger does the historical catch up as ordinary window execution.
Rerunning one specific window is a first class, supported action. Because "the 2am, 3am window on August 3rd" is a distinct, addressable object with its own run history, rerunning just that one window, because a source file arrived late, or a downstream fix needs replaying, is a normal monitoring pane action, not a bespoke parameter passing exercise you have to engineer yourself. Contrast this with a schedule trigger, where "rerun just Tuesday's 2am load" means you manually re trigger the pipeline and manually supply whatever parameters recreate that time slice.

Tumbling window triggers pass the window's own boundaries into the pipeline as system variables, the pipeline can read its own window start and end and use them to bound a query (e.g., pull rows where the timestamp falls inside this specific window). That's what makes "the window is the unit of work" real rather than cosmetic.

Tumbling window dependency. A tumbling window trigger can declare dependencies on up to five other triggers, and critically, one of those five can be itself. A self dependency means window N will not start until window N 1 (of the same trigger) has succeeded. Chain that with cross trigger dependencies, "the aggregation trigger's window depends on the corresponding window of the raw load trigger", and you get a directed graph of time bounded work without writing one pipeline that does everything in sequence. This is the closest thing ADF has to "a DAG scheduler," except the graph nodes are windows in time rather than tasks, which is a subtly different and, for batch cycle work, more natural fit than a monolithic pipeline with fifteen sequential Execute Pipeline activities.

Event based trigger. Backed by Azure Event Grid, this fires a pipeline run when a blob is created or deleted in a specified storage account/container/path pattern, or when a custom event is published to an Event Grid topic. There's no clock involved, the trigger reacts to something happening in storage. This is the natural fit for "the custodian's SFTP drop lands a file whenever it lands, and I want to start processing the instant it arrives" rather than guessing a time and polling for it.

Why the distinction actually matters, not just as trivia.

The interview relevant reason a candidate needs to feel this distinction, not just recite it: a schedule trigger answers "when do I start," and nothing else. A tumbling window trigger answers "when do I start, did I finish, what do I do if I didn't, and what happened to every window before this one." In a shop where a missed load has to be explained to a controller doing daily reconciliation, that second set of questions is the actual job. Using a schedule trigger for the core nightly ingestion pipeline in that kind of shop is a common junior mistake, it "works" in the demo and in the first month, then someone asks "what ran on the night the file arrived late" and there's no clean answer because the schedule trigger never modeled "the night" as a thing with a status.

That said, tumbling window triggers are not free of cost: they carry more configuration (window size, dependency chains, retry policy, delay), they're a specific commitment to "batch cycle" thinking, and for pipelines that genuinely don't care about historical windows, a metadata refresh, a small lookup table sync, a schedule trigger is simpler and the added state tracking is pure overhead. Choose the tumbling window when the unit of time is meaningful to the business (a reconciliation period, a reporting cycle); choose schedule when only the cadence matters.

The nightly batch window as a business commitment.

This is the part of the lesson that has nothing to do with ADF's UI and everything to do with why the UI's settings exist. In a wealth management shop, a typical night looks like this:
11:00 pm, custodian files land (positions, transactions, prices) via SFTP or a landing storage account. This time is set by the custodian, not by you; you don't control it and often can't even move it much.
11:00 pm, 4:00/5:00 am, the actual batch: ingest, validate against expected file counts/row counts, transform, reconcile against prior day balances, load into the reporting/warehouse layer.
5:00 am, the hard stop. Whatever runs against the source OLTP system (if the pipeline touches operational systems at all, e.g., pulling reference data or writing back confirmations) must be finished, because the trading day's operational processing resumes and every cycle of contention with a nightly batch is a production incident waiting to happen.
6:00 am, reports must be in front of relationship managers, compliance, or clients. This deadline is frequently contractual or regulatory in spirit even when not literally in a contract, a wealth management client checking their statement and finding yesterday's numbers is a trust problem, not just a technical delay.

Once you frame it this way, every ADF tuning question stops being abstract and becomes a capacity question against that fixed six hour window:
"Should we add more Data Integration Units to this Copy activity?" becomes "does the source server have spare I/O to give us in that window, or are we just moving the bottleneck?" (This is the same point from L03 about DIUs not being free throughput, it resurfaces here as a scheduling constraint, not just a cost one.)
"Should the ForEach over fifty tables run in parallel?" becomes "how many of those fifty compete for the same on prem SQL Server connection pool the self hosted IR is funneling through, and does that leave headroom for the reconciliation step that has to run after all fifty finish?" (L04 covers the parallelism trap in general; here it's specifically about whether the parallel load finishes early enough to leave room for what comes after it in the same window.)
"Can we push the transform into a Mapping Data Flow instead of a stored procedure?" becomes "can we afford the Spark cluster warm up time inside a six hour window that's already tight," which is a scheduling argument for the stored procedure pattern in L05, not just a cost argument.

The nightly window turns architecture debates into scheduling debates. That reframing, being able to say "that's not a code quality question, that's a capacity planning question against an 11pm to 6am window", is what separates a candidate who's built demo pipelines from one who's run a real batch shop.

Overrun handling: concurrency limits and timeouts.

The unglamorous but load bearing settings:
Pipeline concurrency. Every pipeline has a concurrency setting controlling how many instances of it can run at the same time. Left at a permissive default, a trigger that fires again before the prior run finished will happily start a second, overlapping instance. For a nightly load pipeline, two instances of the same load running concurrently against the same target tables is exactly the double load scenario that breaks reconciliation, the same rows get counted twice, or a MERGE from one run collides with an in flight MERGE from another, and the positions file no longer ties out to the custodian's numbers. The fix is deliberate: set concurrency to 1 on pipelines where a second concurrent run is never valid, and decide explicitly what should happen to the trigger's next scheduled fire when that limit is hit (skip it, queue it, or alert someone, this is a choice you make, not a thing ADF decides for you by default).
Activity timeouts. Every activity has a timeout setting. Leaving this at whatever the default is means a single hung Copy activity, a stalled network connection to a custodian's SFTP server, a query that's waiting on a lock on the source, can sit there consuming the batch window until some very long default elapses, at which point you've burned hours you didn't have and blown the 6am deadline anyway. Setting timeouts deliberately, per activity, based on "how long should this realistically ever take," turns a silent multi hour hang into a fast, loud failure that a retry policy or an on call alert can act on while there's still time left in the window.
Retry policy. Retries on an activity are for genuinely transient failures, a self hosted IR node's network blip, a brief lock timeout on the source. A small number of retries with a short interval buys resilience against noise. Retrying a logical failure (bad data, a schema mismatch) just delays the loud failure you actually need, at the cost of window time you can't get back. This is a design decision made per activity with a stated reason, covered further in L09.

The throughline: ADF's defaults are permissive because the product doesn't know your business commitment. "Rarely the policy the business wants" is the honest framing, the tool will let a run overlap, let an activity hang, and let a retry mask a real problem unless you go configure it not to, and in a shop with a hard 6am deadline and an auditor asking "how do you know last night's numbers are right," leaving those at default is a gap you'll be asked about.

Diagram: the overnight cycle.

The batch window is bounded by two hard deadlines (5am cutoff, 6am delivery); the tumbling window trigger and concurrency guards exist to protect the middle from overrun.

The workflow (copy this).
Classify the trigger need before opening the ADF UI. Ask: does this pipeline need to know about a specific span of time as a first class thing (a reconciliation period, a reporting cycle)? If yes, tumbling window. Does it just need to run on a cadence with no meaningful concept of "which window," and overlap/miss is tolerable or handled elsewhere? Schedule trigger. Does it need to react to a file arriving with no fixed clock time? Event based trigger via Event Grid.
For the core nightly load, create a tumbling window trigger. Set window size to match the natural unit of the business cycle (often one day, sometimes finer if you're processing intraday custodian drops). Set the start date to when historical backfill should begin, set it in the past deliberately if you need ADF to walk forward and populate history, or set it to "now" if backfill isn't wanted.
Configure the retry policy on the trigger itself, number of retries and interval for a window that fails, separate from any activity level retry inside the pipeline.
Wire dependencies. If a downstream aggregation pipeline's window must wait for the raw load window to succeed, add that as a tumbling window dependency (up to five, including self). Add the self dependency on the raw load trigger if window N truly must not start before window N 1 succeeded, decide this deliberately; not every nightly pipeline needs strict window to window ordering, and forcing it where it isn't needed just serializes work that could safely run in parallel.
Set pipeline concurrency explicitly on every pipeline invoked by a nightly trigger, usually 1 for the core load pipeline, rather than accepting whatever the default is.
Set activity timeouts deliberately on the Copy/Lookup/Stored Procedure activities in the critical path, sized to "how long should this realistically take," not left at whatever default ships.
Publish and test with a real backfill run against a short historical range before trusting it against production data, confirm the concurrency limit on backfill windows won't itself blow past the batch window if run during business hours.
Document, next to the trigger, the three business timestamps it exists to serve, file arrival time, source system cutoff, report delivery deadline, so the next engineer (or the next you, at 2am on an incident call) doesn't have to reverse engineer why the window is sized the way it is.

Produce the artifact.

Build a two trigger mini pipeline that demonstrates the schedule versus tumbling window distinction concretely:
A schedule trigger on a trivial pipeline (e.g., a Lookup + a Set Variable) firing every 5 minutes, purely to observe that it has no memory of prior runs in the trigger monitoring pane beyond "fired at time T."
A tumbling window trigger with a 15 minute window size, self dependency enabled (window N waits on window N 1), and a start date 2 hours in the past, so on publish you can watch ADF backfill eight historical windows in sequence, respecting the self dependency, and observe each window's individual status in the monitor.
Deliberately fail one historical window (point it at a bad parameter or a Lookup that errors), watch the self dependency hold up every subsequent window behind it, then use the monitoring pane's rerun this window action to fix and replay just that one window, and confirm the windows behind it then proceed.
Write up, in your own words, the one paragraph you'd say in an interview: "here's a screenshot of a tumbling window trigger's per window status list, here's what happened when I broke one window on purpose, and here's how the self dependency and rerun one window feature are what a schedule trigger cannot give you." That paragraph, backed by the screenshot, is the artifact, it's the difference between "I read about tumbling windows" and "I made one fail and fixed it."

Pitfalls.
Using a schedule trigger for the core nightly load "because it's simpler," then discovering there's no clean way to answer "did last Tuesday's load succeed." The tell: someone asks for a status report on a specific past night and the answer requires digging through raw pipeline run history by timestamp instead of looking at one window's status.
Leaving pipeline concurrency at its permissive default on the nightly load pipeline. The tell: a run that's still executing at 11:05pm because a custodian file arrived late, colliding with the same trigger firing again, or firing a manual rerun on top of a still running scheduled run, and producing a double load that a downstream reconciliation catches (or worse, doesn't catch) the next morning.
Building a strict self dependency chain across every single window when only some windows actually depend on their predecessor. The tell: a pipeline that used to run in parallel batches now takes six hours instead of ninety minutes because every window is needlessly waiting on the one before it, and nobody remembers why the chain was set up that strict.
Treating backfill as something you engineer by hand (a script that loops over dates and re triggers manually) instead of setting the trigger's start date in the past and letting the tumbling window mechanism do it. The tell: a homegrown "replay the last 30 days" script exists next to a tumbling window trigger that was fully capable of doing that natively.
Confusing "the trigger retried and eventually succeeded" with "the data is correct." A retry on a transient network blip is fine; a retry that happens to succeed on attempt 3 because a race condition resolved itself is not a success you should trust without also checking the actual row counts. This is where L09's reconciliation surface discipline picks up.
Sizing activity timeouts by copying a default from a tutorial rather than from the actual expected duration of the step. The tell: a stalled SFTP connection to the custodian eats two hours of a six hour window before anything alerts anyone, because the timeout was left generous "to be safe."
Forgetting that event based triggers fire on the Event Grid event, not on "the file is fully written." A large file landing via multi part upload can, depending on the storage client and settings, generate a blob created event before the write is complete, triggering a Copy that reads a partial file. The tell: intermittent, unexplainable row count shortfalls that correlate with file size, not with any pipeline logic.

Common misconception.
"A tumbling window trigger is just a schedule trigger with a fancier name, same recurrence idea, no real functional difference."

This misses the entire point. A schedule trigger has no concept of a "window" as a status bearing object, it fires and forgets. A tumbling window trigger tracks the success/failure state of every window it has ever owned, supports rerunning one specific historical window as a first class monitoring action, and can backfill automatically from a past start date without any custom scripting. Those are structural capabilities a schedule trigger simply does not have, not a naming preference.
"Retries are always a safety net, more retries is always safer."

More retries on a genuinely transient fault (a network blip) is safer. More retries on a deterministic logical failure (bad data shape, a broken stored procedure) just burns batch window time before you get the loud failure you needed forty minutes ago, and can mask a real problem behind an eventual accidental "success."
"The nightly batch window is an engineering constraint we can push back on if we need more processing time."

In a regulated financial shop it is frequently the reverse: the window's edges (custodian delivery time, OLTP resumption time, report deadline) are set by parties outside engineering, the custodian, the trading desk, the client facing business, and engineering's job is to fit the work inside those edges, not negotiate them away. Treating the window as a soft target is a fast way to lose credibility with an operations owner who has already had that conversation with the business once.

Check yourself.
A trigger fires every night at 2am regardless of whether last night's run succeeded. What kind of trigger is this, and what's the one thing it fundamentally cannot tell you?

A schedule trigger. It cannot tell you the status of any specific past run/window, it has no per window state, only "did it fire at this timestamp." You'd have to go inspect raw pipeline run history to reconstruct what happened on any given night.
What does it mean for a tumbling window trigger to depend on itself, and why would you configure that?

Self dependency means window N will not start until the same trigger's window N 1 has succeeded, a chain across time. You'd configure it when the business logic genuinely requires strict in order processing (e.g., a running balance that must be computed on top of the previous period's confirmed balance), not just because it sounds safer by default.
A tumbling window trigger's start date is set two weeks in the past. What happens on publish, and what's this called?

ADF walks forward generating and executing every window from that start date to now, subject to a configurable concurrency limit on how many windows run at once, this automatic historical catch up is the trigger's backfill behavior, not a separate feature you build.
Why is "let's add more parallelism to the ForEach loading fifty tables" a scheduling question as much as a performance question in this context?

Because the ceiling isn't just throughput, it's whether the extra concurrent load against a shared on prem SQL Server (through a self hosted IR) finishes early enough to leave room for whatever runs after it, reconciliation, report generation, before the 5am OLTP cutoff and 6am report deadline. Parallelism that saturates the source can extend total wall clock time rather than shrink it, which directly threatens the window.
What's the concrete business consequence of leaving pipeline concurrency at a permissive default on the core nightly load pipeline?

If the trigger fires again (or is manually rerun) while a prior run is still executing, two instances can run concurrently against the same target tables, a double load. In a shop that reconciles daily positions/balances against a custodian, that surfaces as a reconciliation break, which is treated as a serious operational incident, not a shrug and rerun.
Name the three trigger categories and, for each, the situation where it's the natural fit.

Schedule (plain cadence, no meaningful concept of "which window," overlap/miss tolerable); tumbling window (the unit of time itself is business meaningful, a reconciliation period or reporting cycle, and you need per window status, dependency chains, and backfill); event based (there's no fixed clock time at all, and processing should start the instant an external event, like a file landing in storage, occurs).

Terms used.
Schedule trigger, see./dictionary.md
Tumbling window trigger, see./dictionary.md
Event based trigger / Event Grid, see./dictionary.md
Self hosted integration runtime (SHIR), see./dictionary.md
Data Integration Units (DIUs), see./dictionary.md
Backfill, see./dictionary.md
Pipeline concurrency, see./dictionary.md

Going deeper.
L04 control flow metadata driven.md, the ForEach parallelism trap this lesson's capacity question framing builds on.
L05 transformation options.md, why Mapping Data Flow warm up time is a scheduling cost, not just a billing one, inside a fixed batch window.
L06 incremental loading.md, the idempotency that makes rerunning one tumbling window safe in the first place.
L09 monitoring and operations.md, how you find out a window actually broke, retry policy with a stated reason, and building a reconciliation surface an operations owner trusts at 2am.
L10 architecture and judgment.md, designing the whole batch cycle for a regulated wealth management firm, including tie out to the custodian file as a pipeline failing test././data engineering warehousing/ index.md, the conceptual companion guide; this lesson intentionally does not re teach general batch vs streaming theory././time clocks timezones/ index.md, wall clock recurrence, daylight saving edge cases, and timezone handling that a schedule trigger's recurrence settings depend on././resilience failure handling/ index.md, general retry/timeout/backoff judgment that this lesson applies specifically to trigger and activity configuration.


Part 12. Cicd And Environments.

CI/CD, Environments, and the Factory as Deployment Unit.
A Git connected factory doesn't ship pipelines one at a time, it ships the whole factory, JSON and all, which means the deployment unit is bigger and blunter than most engineers expect coming from application code.

Tier: Advanced
Lesson handle: He can explain, without hedging, both the classic adf publish/manual Publish flow and the ADFUtilities based automated flow, say which one a shop is likely running and why, wire up parameterization and Key Vault references for a dev becomes test becomes prod promotion, and name the "factory is the deployment unit" problem as the reason a team splits factories along ownership lines, not as a surprise he discovers in production.

TL;DR.
A Git connected factory works off a collaboration branch (usually main) plus feature branches; the portal designer edits the collaboration branch's JSON, not a deployed factory.
The classic mechanism: clicking Publish in the portal validates all resources and writes ARM templates into an auto managed branch, adf publish by default (name configurable), which a release pipeline then deploys. This still exists and is still the documented default.
The currently recommended mechanism skips the manual click: a build pipeline runs the (ADFUtilities) npm package against the collaboration branch on every commit, validates the resources, and emits ARM templates as a build artifact, no adf publish branch involved. A release pipeline (or GitHub Actions workflow) then runs ARM Template Deployment tasks against each environment.
Knowing both paths, and which one a given shop is actually running, is the differentiator, plenty of teams are still on the classic flow and don't know the other exists.
Every environment specific value (server names, storage account URLs, Function endpoints, secret names) must be an ADF parameter, ideally sourced from global parameters, a factory scoped feature Synapse Pipelines does not have.
Secrets never travel in the ARM template as values, a Key Vault backed linked service means the template ships a reference (vault name, secret name), and the secret itself is resolved at runtime. Prefer a user assigned managed identity with workload identity federation for the deployment credential itself, over a stored service principal secret.
Stop and restart triggers around a deployment, this is the step tutorials routinely skip, and skipping it in real life causes overlapping runs and silent trigger drift.
Structurally: the factory is the deployment unit, not the pipeline, there is no way to ship "just my fix" without also shipping whatever else sits unfinished on the collaboration branch. The coping strategies are splitting factories along ownership/lifecycle boundaries and enforcing an always deployable collaboration branch.

Intuition.

Think about how a normal.NET web app ships. You merge your controller change to main, CI builds a DLL, and a release pipeline drops that DLL onto a server. If a teammate's half finished feature branch never got merged, it simply isn't in the build. Your fix ships alone.

Now imagine a coworker who insists everyone edit the same solution file, live, in a shared IDE session, and the "build" step packages the entire solution, every project in it, regardless of which project you actually touched. If your teammate left a project in a broken, half wired state on the shared main branch, your unrelated bug fix drags it along for the ride the next time anyone builds.

That's the ADF deployment model. There's no MyPipeline.dll, there's one factory, one Resource Manager deployment, one JSON tree checked out of one collaboration branch. When you deploy, you deploy the whole factory: every pipeline, dataset, linked service, trigger, and data flow that currently lives on that branch, finished or not. The factory is the unit of both authorship (the portal designer edits it directly) and the unit of release (ARM deploys it atomically). Coming from app code CI/CD, that's the single biggest mental adjustment.

What's actually happening.

Git integration and the two branches that matter.

When you connect a factory to a repo (Azure DevOps Git or GitHub), you configure a collaboration branch, commonly main, and the portal starts committing every save to a feature branch you're working on, with pull requests merging into collaboration as usual. Nothing about branch/PR mechanics is ADF specific here; it's ordinary Git. What's ADF specific is what the JSON on collaboration represents: the literal, authoritative definition of every pipeline, dataset, linked service, trigger, and data flow in the factory, as the portal designer's front end over that JSON (see L01). The moment a factory is Git connected, the JSON in the repo is the reviewable artifact, not whatever happens to be live in the "Data Factory (Live)" mode view of the portal.

The classic flow: Publish becomes adf publish becomes release pipeline.

This is the mechanism ADF shipped with and the one most tutorials still show first, because it requires no external tooling:
An author working in the portal, connected to a feature branch, makes changes and opens a PR into the collaboration branch.
Once merged, someone with access to the factory (in the portal, on the collaboration branch) clicks Publish.
Publish does two things: it validates every resource in the factory (broken references, missing required properties, invalid expressions) and, if validation passes, it generates ARM templates representing the entire factory's current state, then commits them to a dedicated branch, adf publish by default, but the name is configurable in the Git integration settings.
A release pipeline (Azure DevOps Classic Release or YAML) is pointed at adf publish as its artifact source. It runs an ARM Template Deployment task per target environment (test, then prod), typically with an incremental deployment mode.

This is still fully documented and still the default behavior for a newly Git connected factory. The catch that trips people up: Publish is a manual, portal driven action. There's no requirement that anyone click it on a schedule, no enforcement that it happens after every merge, and it's easy for a factory to drift, collaboration branch ahead of what's actually in adf publish, and therefore ahead of what's actually deployed anywhere.

The recommended flow: ADFUtilities, straight from source control.

The modern, Microsoft recommended pattern removes the manual Publish click from the critical path entirely:
A build pipeline triggers automatically on commit/merge to the collaboration branch, a normal CI trigger, no portal interaction required.
The build step installs and runs the npm package (referred to as "ADFUtilities" in Microsoft's own samples and docs) against the factory's JSON as it sits in the collaboration branch. This package validates the resources, same validation Publish would have run, and, on success, generates ARM templates directly from source control, publishing them as a build artifact.
A release pipeline (or the GitHub Actions equivalent, also a documented supported path) consumes that build artifact and runs ARM Template Deployment tasks against each environment in sequence, with approvals/gates between stages exactly as any other ARM based release would.

The load bearing difference: there is no adf publish branch anywhere in this flow, and no human clicking Publish in the portal. The collaboration branch is the source of truth for CI, full stop. This closes the drift problem above, every merge to main produces a validated build artifact automatically, and it's why this is the currently recommended approach for factories with any real release discipline.

Practically, this means when you're asked in an interview "how do you deploy ADF," the strong answer names both: "the classic path publishes ARM templates into adf publish for a release pipeline to pick up, but the pattern I'd actually set up runs ADFUtilities in a build pipeline against the collaboration branch directly, so validation and ARM generation happen on every commit without anyone needing to remember to click Publish." That sentence alone signals you've operated past the tutorial level.

Caption: same destination, two different sources of truth, a human's Publish click versus an automated build off the collaboration branch.

Parameterization: making one ARM template deployable to three environments.

Neither flow is useful if the generated ARM template hardcodes. ADF's default parameterization template already externalizes a broad set of connection relevant properties on linked services, but real engagements almost always extend it: storage account URLs, Function App endpoints, database names, and, critically, which Key Vault and which secret name to pull credentials from, since even "use Key Vault" needs to know which vault per environment.

Two mechanisms carry these values across environments:
ARM template parameters, populated per environment via a parameters file or override values in the release pipeline's ARM Template Deployment task (one parameters file per stage, or a single file with environment specific overrides supplied at release time).
Global parameters, a factory scoped construct, defined once at the factory level and referenceable from any pipeline as without threading a parameter through every single pipeline invocation. Global parameters flow into the ARM template as their own section and get overridden per environment the same way other parameters do. This is a genuine ADF only feature: Synapse Pipelines does not have global parameters, which is one of the concrete feature gaps between the two products (see L10 for the fuller product landscape picture).

Secrets: Key Vault reference, not Key Vault value.

The naive mistake is parameterizing a linked service's password field directly, which means the ARM template (and therefore the Git history, and the release pipeline logs) contains a real credential, or at minimum a parameter slot begging to be filled with one. The correct pattern is a linked service that points at Azure Key Vault, with the dataset or connection linked service referencing a secret by name inside that vault. What ships in the ARM template is the vault's identifier and the secret's name, a reference, never the secret's value. At runtime, ADF resolves the secret from the vault using its own identity.

That resolution identity is itself a design decision worth stating explicitly in an interview: prefer a user assigned managed identity granted access to the target Key Vault, using workload identity federation for the deployment pipeline's own credential (so the pipeline authenticates to Azure without a stored client secret or certificate rotting in a pipeline variable group), over a service principal with a stored secret. The credential a pipeline uses to deploy and the identity a pipeline run uses to read a secret at runtime are two different things, don't conflate them when describing the setup, but do note both should avoid long lived stored secrets.

The pre/post step tutorials skip: triggers.

Deployment tutorials tend to stop at "ARM template deployed successfully," which quietly ignores that triggers are stateful, running objects, not just JSON definitions. Deploying over a live factory while triggers are active risks a run kicking off mid deployment against half updated pipeline definitions, or a tumbling window trigger's state getting confused by a deployment that changes its window definition underneath it.

The disciplined sequence:
Stop the triggers that will be affected by this deployment (or all triggers, if the factory is small enough that this is simpler than scoping it) before the ARM deployment runs.
Run the ARM Template Deployment.
Restart the triggers afterward.

This is usually implemented as explicit pre deployment and post deployment steps in the release pipeline, a PowerShell or Az CLI/Az PowerShell step that stops named triggers before the ARM task, and a mirror step that starts them again after. It is not automatic, and it is exactly the kind of step that looks optional in a demo (nothing's running yet) and becomes an incident in production (a schedule trigger firing into a pipeline that's half way through being overwritten).

The structural pain: the factory is the deployment unit.

Everything above assumes you want to deploy the whole factory. Sometimes you very much do not. Because ARM deployment targets the factory as a single resource, there is no mechanism for deploying "just pipeline X." If a teammate has committed an unfinished, broken, or deliberately paused pipeline to the collaboration branch, and you need to ship an urgent fix to an unrelated pipeline today, the ARM template you generate, by either flow, contains both. Your fix and their unfinished work deploy together, atomically, because they're both baked into the one JSON tree that produced the one ARM template.

This is a real, recurring operational headache on multi team ADF estates, and it has exactly two structural coping strategies, not a config flag:
Split factories along ownership/lifecycle boundaries. If team A owns the custodian reconciliation pipelines and team B owns the marketing data pipelines, and they deploy on different cadences with different risk tolerances, put them in separate factories (with separate Git repos, separate collaboration branches, separate release pipelines) rather than one shared factory with two teams' work interleaved on the same branch. This is a genuine architecture decision made early, not a retrofit, splitting a live factory later means untangling shared linked services, datasets, and any cross pipeline calls.
Enforce an always deployable collaboration branch. If you can't split factories (single team, tightly coupled pipelines that legitimately belong together), the discipline shifts to the branch: nothing merges into collaboration unless it is deployable as is. Feature flags at the ADF level don't really exist the way they do in app code, so "half finished" work stays on a feature branch or behind a paused/disabled trigger, not on collaboration. This is a process control, not a technical one, and it needs to be a stated team norm, not an assumption.

Naming this constraint out loud, unprompted, before an interviewer asks "how do you handle partial deployments", is one of the clearest signals of real ADF operating experience versus tutorial level familiarity.

The workflow (copy this).

Setting up the recommended CI/CD path for a new factory, roughly in order:
Connect Git. In the factory's Manage hub, configure Git integration: repo type (Azure DevOps Git or GitHub), repository, and collaboration branch (main). Confirm the publish branch name if you're keeping the classic path available as a fallback, default adf publish, but note it either way.
Author on feature branches. Every change goes through a feature branch and a PR into collaboration, reviewed like any other code change, the JSON diff is genuinely readable in a PR view.
Parameterize environment specific values. Extend ADF's default parameterization template (or supply a custom one) so every server name, storage URL, Function endpoint, and Key Vault secret name is a parameter, not a literal. Define global parameters at the factory level for values shared across many pipelines.
Wire secrets through Key Vault. Create a Key Vault backed linked service per environment; reference secrets by name from other linked services rather than entering credential values directly. Grant the factory's identity (or the relevant managed identity) access to the vault.
Set up the build pipeline. In Azure DevOps (or GitHub Actions), create a build triggered on commit to the collaboration branch. Install Node, install, and run its validate and export step against the factory's repo path, publishing the resulting ARM template and parameters file as a build artifact.
Set up the release pipeline. Consume the build artifact; add a stage per environment (dev becomes test becomes prod) with approvals gating promotion. Each stage: a pre deployment step that stops the relevant triggers, an ARM Template Deployment task pointed at that environment's resource group/factory with the environment specific parameter overrides, then a post deployment step that restarts the triggers.
Validate after each deployment. Spot check that linked services resolve (test connection), that a low risk pipeline runs end to end, and that trigger state matches what you expect (started vs. stopped) before calling the stage done.
Decide the factory splitting question early, before the estate grows, is this one factory with disciplined always deployable collaboration, or does it need to be split by team/lifecycle now, while it's still cheap to do so.

Produce the artifact.

Build (on paper or in a scratch repo, real Azure access not required to demonstrate the shape) a short CI/CD runbook for a hypothetical two team ADF estate, team A owns nightly custodian reconciliation pipelines, team B owns weekly marketing data pipelines. The runbook should state, in your own words:
Whether you'd put these in one factory or two, and the specific reason (reference the deployment unit constraint, not just "best practice").
The exact build/release pipeline shape you'd stand up: which tool generates the ARM template (ADFUtilities vs. classic Publish, and why you picked one), what triggers the build, and what the release stages are.
A short list of the values you'd make ARM parameters vs. global parameters, and why each belongs where it does.
The Key Vault linked service setup: which vault(s), what gets referenced by name versus stored, and what identity resolves secrets at runtime.
The two explicit lines in the release pipeline that stop and restart triggers, and what would go wrong if they were omitted.

This is the artifact an interviewer's follow up question is testing for, not whether you've clicked through the portal once, but whether you can design the release process for a real multi team estate from a blank page.

Pitfalls.
Treating adf publish as "the" CI/CD story and stopping there. The tell: someone describes ADF deployment purely as "click Publish, then a release pipeline picks it up" with no mention of ADFUtilities or automated build triggers, accurate for the classic path, but it signals unfamiliarity with the currently recommended pattern, and in an interview it reads as tutorial level knowledge.
Shipping secret values in the ARM template. The tell: a linked service parameter named something like sqlPassword with a securestring type but no Key Vault reference anywhere near it, meaning the value still has to come from somewhere at release time, usually a pipeline variable, which is a worse place to keep a production credential than a vault.
Forgetting the trigger stop/start step. The tell: a deployment that "usually works" but occasionally produces a pipeline run with a stack trace that doesn't match any current pipeline definition, or a tumbling window trigger whose state looks subtly wrong after a release, both symptoms of a trigger firing against a factory mid update.
Assuming global parameters port to Synapse Pipelines. The tell: a migration plan or POC that references and then hits a wall moving the same pipeline into a Synapse workspace, global parameters are an ADF only surface, not shared with Synapse Pipelines.
Discovering the deployment unit problem in production instead of naming it up front. The tell: a team's retro after an incident says some version of "we didn't mean to ship that other pipeline, it just happened to be on main", this is a design failure to have split factories or enforced an always deployable branch, not a one off mistake.
Parameterizing connection info but not secret names. The tell: the Key Vault linked service itself is correctly parameterized per environment, but the secret name referenced inside it is hardcoded, which breaks the moment dev and prod name their secrets differently, a surprisingly common naming convention mismatch between environments set up at different times by different people.
No stage approvals between environments. The tell: prod gets whatever the last successful test deployment happened to contain, with no human gate, fine for a low stakes analytics factory, disqualifying for anything touching custodian reconciliation in a regulated shop.

Common misconception.
"Publishing in the portal is how you deploy ADF to production."
Publish, in a Git connected factory, only writes ARM templates to the adf publish branch, it does not deploy anything to another environment by itself. Deployment to test or prod is a separate step, done by a release pipeline (or the ADFUtilities/GitHub Actions equivalent) running an ARM Template Deployment task. Confusing the two means assuming a factory is "in prod" once someone clicked Publish, when in fact nothing has left the authoring factory yet.
"The adf publish branch is the modern best practice."
It's the long standing default, not the currently recommended one. Microsoft's documented modern pattern generates ARM templates directly from the collaboration branch via the ADFUtilities npm package in a build pipeline, bypassing adf publish and the manual Publish click entirely.
"Global parameters are just regular ADF parameters with a longer name."
They're a distinct, factory scoped construct available to every pipeline without being passed explicitly, and they don't exist at all in Synapse Pipelines, a genuine feature parity gap, not a naming difference.

Check yourself.

What does clicking Publish actually produce, and what does it not do?
It validates all resources in the factory and generates ARM templates representing the factory's current state, committing them to the adf publish branch (default name, configurable). It does not deploy anything to another environment, that's a separate release pipeline step.

What does the ADFUtilities based flow replace, and where does its input come from?
It replaces the manual Publish click and the adf publish branch as the CI source of truth. It reads the factory's JSON directly from the collaboration branch (via a build pipeline triggered on commit) and generates ARM templates as a build artifact, which a release pipeline then deploys.

Why can't a secret value just be an ARM parameter with type securestring?
Even as a securestring parameter, the value has to be supplied from somewhere at deployment time, a pipeline variable group, a manual entry, which still means a real credential sits in the deployment tooling. The Key Vault backed linked service pattern means the ARM template ships only a reference (vault + secret name); the actual secret value never travels through source control, build artifacts, or release logs.

Name one ADF feature relevant to CI/CD that Synapse Pipelines does not have.
Global parameters, a factory scoped parameter surface referenceable from any pipeline without being passed explicitly. It's one of the documented feature parity gaps between ADF and Synapse Pipelines (see L10).

Why do triggers need to be stopped before an ARM deployment and restarted after?
Triggers are live, stateful objects. Deploying over a factory while a trigger is active risks it firing mid deployment against a partially updated pipeline definition, or, for tumbling window triggers, having its window/state tracking get confused by a definition change happening underneath it. Stopping before and restarting after is a standard pre/post deployment step that basic tutorials tend to omit.

What is "the factory is the deployment unit" problem, and name both coping strategies.
Because ARM deployment targets the whole factory as one resource, there's no way to deploy a single pipeline in isolation, a teammate's unfinished or broken work on the collaboration branch ships alongside your unrelated fix. The two coping strategies: split factories along ownership/lifecycle boundaries so unrelated teams don't share a deployment unit, or enforce an always deployable collaboration branch so nothing half finished ever sits on it in the first place.

Terms used.
Collaboration branch, feature branch, adf publish, see./dictionary.md
ARM template, ARM Template Deployment task, see./dictionary.md
Global parameters, see./dictionary.md
Key Vault backed linked service, see./dictionary.md
User assigned managed identity, workload identity federation, see./dictionary.md
Tumbling window trigger, see./dictionary.md

Going deeper.
L01, What ADF Actually Is, and Its Object Model, first mention of the factory as single resource constraint that this lesson resolves in full.
L07, Triggers, Windows, and the Nightly Batch Cycle, the trigger mechanics behind why stop/restart around deployment matters, especially for tumbling windows.
L10, Architecture, Migration, and Judgment, the fuller ADF vs Synapse Pipelines vs Fabric landscape, including the global parameters gap named here././cicd pipelines/ index.md, general build/release pipeline concepts this lesson applies to ADF specifically././environments/ index.md, the dev/test/prod promotion model this lesson's parameterization approach plugs into././secrets management/ index.md, the broader secrets handling discipline behind the Key Vault reference pattern and managed identity preference.


Part 13. Monitoring And Operations.

Monitoring, Failure Handling, and Operations.
A pipeline that only your team can read is a liability at 2am; the job of this lesson is turning ADF's run history into something an auditor trusts and an on call human can act on without you.

Tier: Expert
Lesson handle: Given a failing nightly pipeline, navigate from the factory level alert down to the exact activity and root cause using pipeline runs, activity runs, and Log Analytics KQL, then explain, concretely, why the pipeline's own 45 day run history is not an audit trail and what you built instead to satisfy an auditor and a 2am operations owner.

TL;DR.
A pipeline run is the outer envelope (one row, one status); each pipeline run contains a set of activity runs, one per activity executed, each with its own status, duration, input, and output. You debug by drilling from the pipeline run down into the activity run that actually failed.
Azure Monitor collects platform metrics automatically, no configuration required, but that only gets you basic health. Anything past that (cross factory KQL, longer retention, alerting on custom conditions) requires diagnostic settings on the factory routing logs/metrics to a Log Analytics workspace (or storage account, or Event Hub).
ADF's own retained run history is roughly 45 days by default. That is a debugging convenience, not an audit trail, an unacceptable answer when a regulated firm's auditor asks "show me every run from Q1."
Retry count, interval, and timeout are policy decisions per activity, not defaults to leave alone, a transient self hosted IR network blip deserves retries; a stored procedure deadlocking repeatedly deserves a loud, fast failure, not three quiet retries that mask a real problem.
Activity dependency conditions (Success, Failure, Completion, Skipped) are a small logic language. The classic trap: a Failure branch that runs a "log the error" activity which itself succeeds makes the whole pipeline report SUCCESS, nobody gets paged, unless you add an explicit fail step after logging.
Rerun from failed activity is only safe if the activities from that point forward are idempotent (Lesson 6), otherwise a rerun can double load, double charge, or double count.
The artifact that actually earns operational trust isn't the ADF monitoring blade, it's a self written status/reconciliation surface with row counts and duration against the batch window, and alerts on business conditions (12 rows loaded instead of 400,000), not just on exceptions.

Intuition.

Think of ADF's monitoring blade as a hospital's shift change whiteboard. It's genuinely useful for the next twelve hours, you can see who's stable, who's crashing, what room they're in. But nobody archives the whiteboard. If a lawyer shows up eight weeks later asking for a full account of everything that happened to patient 4B, "the whiteboard from that day was erased at the end of the week" is not an answer that keeps you employed. The hospital's actual accountability mechanism is the permanent chart, a separate system, deliberately built to outlive the shift, that captures exactly what the whiteboard captured before it got wiped.

ADF's built in run history is the whiteboard. It's fast, it's free, it's automatically there, and it is completely adequate for "is tonight's load currently green or red." It is not adequate for "prove to the auditor that every file we received from the custodian in March was loaded, and if any weren't, show me why." That second question is what diagnostic settings, Log Analytics, and a self written reconciliation table are for, you are building the permanent chart on purpose, because the whiteboard was never meant to be one.

The second intuition, for the Failure branch trap: a pipeline's overall status is not "did anything go wrong," it's "did every branch that was supposed to run finish in the state its dependency condition said was OK." If you wire a Failure condition into a "send a Teams message" activity and that message sends successfully, you have told ADF "yes, this is the expected, successful outcome of a failure." The pipeline isn't lying to you, it's answering exactly the question you asked it, and the question you asked it was subtly wrong.

What's actually happening.

Pipeline runs vs. activity runs.

Every time a pipeline is triggered (or run manually), ADF creates one pipeline run record: a run ID, start/end time, overall status (InProgress, Succeeded, Failed, Cancelled), and the parameter values it was invoked with. Nested inside that pipeline run is one activity run per activity that executed, each with its own status, duration, and, critically, its own input JSON and output JSON (or error message). The Monitor blade in the portal lists pipeline runs first; clicking into one shows you its Gantt style activity timeline, and clicking into an individual activity shows you that activity's raw input/output payload. This is where you actually diagnose a failure: the pipeline run tells you that something broke and roughly when; the activity run tells you which activity, with what error text, against what input. A ForEach or Execute Pipeline activity adds another layer, each iteration or child pipeline invocation is its own set of activity/pipeline runs, so a failure inside a ForEach means drilling into the specific iteration, not just the ForEach shell.

What's free vs. what needs configuration.

Azure Monitor's platform metrics, pipeline succeeded/failed counts, activity succeeded/failed counts, trigger succeeded/failed counts, are collected automatically for every factory with zero setup. You can look at a basic health chart or set a simple metric alert (e.g., "alert if failed pipeline runs 0 in 15 minutes") without configuring anything.

The moment you want more than that, querying run details with a real query language, correlating across multiple factories, retaining data longer than the built in window, or building custom dashboards, you configure diagnostic settings on the factory resource. Diagnostic settings route ADF's logs (PipelineRuns, ActivityRuns, TriggerRuns, SSIS package/operation execution logs where Azure SSIS IR is in play) and metrics to one or more of: a Log Analytics workspace, a storage account (cheap, long term, but not queryable in place the way Log Analytics is), or an Event Hub (for streaming to external SIEM/monitoring tooling). For a regulated shop, Log Analytics is usually the right target because it gives you KQL (Kusto Query Language) across factories, joinable against other Azure resource logs, with a retention period you control, independent of, and typically far longer than, ADF's own 45 day window.

Why the 45 day default is the whole reason this lesson exists.

ADF retains its own pipeline/activity/trigger run history for roughly 45 days by default. That's plenty for operational debugging, "why did last Tuesday's load fail" is well within range. It is not plenty for "produce evidence of every load that ran in Q1 for the SOC 2 audit" or "show a six month trend of late arriving custodian files." Once you say the word "auditor" in a wealth management context, the 45 day window stops being a limitation you work around and becomes the reason diagnostic settings becomes Log Analytics (or storage, for pure archival) is not optional. This is the single most testable fact in this lesson, and it's also the fact that turns "I know ADF" into "I know what ADF doesn't do for you by default, and what I'd stand up to cover it."

KQL across factories.

Once logs land in Log Analytics, you query them with KQL, the same query language used across Azure Monitor, Sentinel, and Application Insights. A representative query shape:

The load bearing point isn't the exact query, it's that Log Analytics workspaces can ingest from multiple factories (dev, test, prod; or factories split by ownership boundary per Lesson 8), so one KQL query can answer "across every environment, which pipelines have failed most this month" in a way no single factory's Monitor blade can.

Metrics available for alerting.

Azure Monitor alert rules can be built on top of: pipeline run metrics (succeeded/failed counts, duration), activity run metrics, trigger run metrics, and, where Azure SSIS IR is part of the estate, Azure SSIS IR operation and package execution metrics. Practically, this means you can alert not just on "did the whole pipeline fail" but on more specific signals like a single activity's failure count or an SSIS package's execution failures, which matters when one factory is fronting both native ADF pipelines and lifted SSIS packages (Lessons 2 and 10).

Retry, interval, timeout, as policy, not defaults.

Every activity has a policy block: retry count, retry interval, and timeout. Treating these as "leave at the default" is a tell of someone who's never operated a real batch estate. The right approach is to set them per activity, for a stated reason:
A Copy activity moving data through a self hosted IR reaching an on prem SQL Server, where the failure mode is an occasional transient network blip or a brief SQL Server connection pool exhaustion, a small retry count (2 3) with a short interval is appropriate. The blip resolves itself; retrying quietly is correct behavior, not a hidden problem.
A Stored Procedure activity whose failure mode is a deadlock with another process, or a MERGE that's failing because of a genuine data integrity violation, this should fail loud, fast, with zero or minimal retries. A deadlock that resolves on retry once might be transient contention; a deadlock that happens on every attempt is a real concurrency bug, and retrying it three times before surfacing just delays the page by fifteen minutes and hides the pattern from whoever's watching.

The interview ready framing: retries are for transient, self healing conditions at the infrastructure layer (network, connection pool, throttling); they are the wrong tool for deterministic failures (bad data, a broken query, a real deadlock pattern) where retrying just delays discovery of a real problem.

Activity dependency conditions, a small logic language, with a trap.

Every arrow between two activities in the ADF designer carries a dependency condition: Success, Failure, Completion (ran regardless of outcome), or Skipped (the upstream activity itself was skipped due to its own upstream conditions). Chaining these lets you build real branching logic, "on success, continue the load; on failure, run a cleanup step", without a general purpose scripting layer.

The trap, stated precisely: a pipeline's overall status is Succeeded if every activity that executed finished in a state its outbound dependency conditions expected. If Activity A fails, and its Failure conditioned downstream activity B ("log the error to a table" or "post a Teams message") runs and itself succeeds, then as far as ADF is concerned every activity that ran did what it was supposed to do, A failed as expected, B succeeded as expected, and the pipeline run reports Succeeded. Nobody watching only pipeline level success/failure metrics gets paged. The fix is an explicit step: after the Failure branch logging/notification activity, add another activity (commonly a Fail activity, which exists specifically to let a pipeline deliberately report failure) so the overall pipeline run is forced to Failed once the failure has been logged. "Log it, then still fail", not "log it instead of failing."

Rerun from failed activity.

The Monitor blade lets you rerun a pipeline starting from the activity that failed rather than from the top. This is a genuine operational convenience on a long pipeline, you don't want to re run forty successful upstream steps to retry the one that broke. But it is only safe when everything from that point forward is idempotent (Lesson 6's watermark/MERGE discipline). If the failed activity is a Copy that landed a batch and a downstream Stored Procedure MERGE already partially ran before the true failure point, or if upstream state (a watermark, a control table row) was already advanced, rerunning from the failure point can silently duplicate rows, double count, or skip the reconciliation step that would have caught the discrepancy. The rule to say out loud in an interview: rerun from failed activity is a UI convenience sitting on top of an idempotency guarantee you have to have designed in, it does not create that guarantee.

Building a run an operations owner can trust.

None of the above, Monitor blade, Log Analytics, KQL, alert rules, is written in language a non technical operations owner reads at 2am. The artifact that actually earns their trust is usually self written: a small reconciliation table or dashboard, populated by the pipelines themselves (a logging Stored Procedure activity at the end of each load), showing per table row counts loaded, run duration, and where that lands relative to the committed batch window (Lesson 7). Critically, alerting should include business condition alerts, not only exception alerts: a pipeline that "succeeds" but loaded 12 rows instead of the expected 400,000 is a silent catastrophe that no exception based alert will ever catch, because nothing threw. That means a row count against expectation check (even a crude one, "yesterday's count times 0.5 as a floor") belongs in the same reconciliation layer as the exception alerting. Pair this with a runbook written for 2am: what this alert means, what to check first (is the source file present? did the custodian's file arrive late? is this a real data problem or a known once a quarter blip?), who to escalate to, and what NOT to do (e.g., "do not manually re run the MERGE step without checking watermark state first").

The workflow (copy this).
Turn on diagnostic settings on the Data Factory resource (Azure portal becomes factory becomes Diagnostic settings becomes Add diagnostic setting). Select the log categories you want (Pipeline runs, Activity runs, Trigger runs, SSIS package/operation logs if applicable) and route them to a Log Analytics workspace. Do this before you need it, it does not retroactively capture history.
Confirm retention on the Log Analytics workspace matches what compliance actually needs (often well past ADF's 45 day default), this is a workspace level setting, separate from ADF.
Set activity level policies deliberately. For each Copy/Lookup/Stored Procedure/etc. activity, set retry count/interval/timeout with a one line rationale in the pipeline's documentation or annotations, transient infrastructure activities get retries, deterministic failure activities (stored proc logic, data validation) get fast loud failure.
Wire dependency conditions with the trap in mind. For every Failure branch that logs or notifies, add an explicit Fail activity downstream so the pipeline reports overall failure even after the error was handled gracefully.
Build the reconciliation layer. At the end of each child pipeline (or the parent orchestrator), call a logging Stored Procedure activity that writes run ID, table name, row count, start/end time, and expected vs actual variance into a self owned audit/reconciliation table.
Set alert rules in two tiers: exception based (pipeline/activity failed, via Azure Monitor metric alerts on the routed logs) and business condition based (row count outside expected band, duration exceeding the batch window, via a scheduled query alert against the reconciliation table or Log Analytics).
Write the runbook. One page per common alert: what it means, first three things to check, who to page, what not to do (e.g., don't blind rerun a MERGE without checking the watermark).
When debugging a specific failure, start at the pipeline run in Monitor, drill into the failing activity run, read its input/output/error payload, and only escalate to KQL over Log Analytics when you need history older than 45 days or a cross factory view.

Produce the artifact.

Design (on paper or in a short doc, doesn't require a live Azure subscription) a one page reconciliation dashboard spec for a hypothetical nightly custodian file load with five source tables. Include: the columns of the audit table each pipeline writes to (run ID, table name, expected row count band, actual row count, start time, end time, status), two example alert rules in plain English (one exception based, one business condition based, with the actual threshold you'd pick and why), and a half page runbook entry for "row count came in at 3% of expected", what the on call person checks first, in order, before escalating. This is the artifact that demonstrates you understand monitoring isn't the Monitor blade, it's the thing you build on top of it.

Pitfalls.
Treating the 45 day run history as sufficient evidence for compliance. The tell: someone says "we can just look it up in ADF" when asked how far back audit evidence goes, and nobody has checked what the actual retention window is.
Alerting only on pipeline/activity failure, never on business outcome. The tell: a pipeline reports green for weeks while the loaded row counts have been quietly wrong, and nobody notices until month end reconciliation blows up.
The Failure branch reports success trap. The tell: an incident postmortem where the pipeline monitoring dashboard shows all green the night something clearly broke downstream, check whether a Failure conditioned logging activity is the last thing that ran.
Blanket retry policies copy pasted across every activity. The tell: a stored procedure activity has a retry count of 3, and every failure takes three deadlock cycles (and three alert suppression windows) before anyone is told.
Rerunning from a failed activity on a non idempotent pipeline. The tell: a "quick rerun" after a transient failure produces duplicate rows or a reconciliation break, because a downstream MERGE or watermark advance already partially executed before the real failure point.
No runbook, or a runbook that assumes ADF fluency. The tell: the person who gets paged at 2am is a business operations owner, not an ADF engineer, and the alert email just says "Pipeline Load 03 Failed" with a run ID and nothing else.
Diagnostic settings never configured until the audit request arrives. The tell: "we'll turn on Log Analytics logging" said in response to an auditor's request, which means there is no history to actually hand over.

Common misconception.
"ADF's monitoring tab is our audit trail, we can just export it if compliance ever asks."

ADF's built in run history is a debugging convenience with a roughly 45 day retention window by default. It was never designed as a compliance grade audit trail, and it will not survive an auditor's request for six months of run history. The audit trail is something you build, diagnostic settings feeding a Log Analytics workspace (or storage) with retention set to what compliance actually requires, plus a self written reconciliation table that captures row counts and outcomes in your own schema, independent of ADF's internal retention policy entirely.
"If the pipeline shows green, the load worked."

Green means every activity that ran finished in a state its dependency conditions expected, including a Failure branch that successfully logged an error. It says nothing about whether the row counts were sane. A pipeline can be green and have loaded twelve rows instead of four hundred thousand.

Check yourself.

What's the difference between a pipeline run and an activity run, and which one do you drill into to find the actual error message?

A pipeline run is the outer envelope, one record per triggered/manual execution, with overall status and the parameters it ran with. An activity run is one record per activity executed inside that pipeline run, each carrying its own status, duration, and input/output (or error) payload. You find the actual error by drilling from the pipeline run into the specific failing activity run and reading its output/error JSON.

Why is ADF's own run history retention (roughly 45 days by default) not an acceptable answer to a regulated firm's auditor, and what do you configure instead?

45 days covers operational debugging but not multi month compliance evidence requests. You configure diagnostic settings on the factory to route pipeline/activity/trigger logs and metrics to a Log Analytics workspace (or storage account, or Event Hub) with a retention period set independently to whatever compliance actually requires, plus typically a self written reconciliation/audit table that survives regardless of ADF's own retention.

Explain the Failure branch trap: how can a pipeline with a genuinely failed activity still report overall Succeeded?

If the failed activity's downstream Failure conditioned activity (e.g., "log the error") itself completes successfully, every activity that ran did what its dependency condition expected, the failure happened as expected, and the logging step succeeded as expected, so the pipeline run reports Succeeded. The fix is adding an explicit Fail activity after the logging step so the pipeline is forced to report overall failure.

Give one concrete example of when you'd set a high retry count on an activity, and one where you'd set retries near zero, with the reasoning.

High retry, short interval: a Copy activity through a self hosted IR hitting an on prem SQL Server, where the failure mode is a transient network blip or momentary connection pool exhaustion, the condition is expected to self heal. Near zero retry: a Stored Procedure activity whose failure mode is a deadlock with another process or a genuine data integrity violation, retrying repeatedly just delays surfacing what is likely a real, non transient problem.

Why is "rerun from failed activity" only safe on top of idempotent pipeline design, and what could go wrong if it isn't?

Rerun from failed activity re executes the pipeline starting partway through, skipping already succeeded upstream steps. If a downstream MERGE partially executed, or a watermark/control table value was already advanced before the true failure point, rerunning from that point can duplicate rows, double count, or silently skip the state a reconciliation check depended on. Idempotent, upsert based design (Lesson 6) is what makes a partial rerun safe; without it, a rerun can cause exactly the kind of silent data problem the monitoring layer is supposed to catch.

Why does an alert on row count (e.g., "loaded 12 rows instead of 400,000") matter more, in practice, than most exception based alerts?

A pipeline can complete with a Succeeded status, no exception thrown anywhere, while still loading drastically fewer (or more) rows than expected, e.g., because an upstream source file was truncated, empty, or a filter condition silently matched almost nothing. Exception based alerting will never catch this because nothing failed; only a business condition check against an expected row count band catches it, which is why the self written reconciliation layer matters as much as Azure Monitor's exception alerting.

Terms used.
Pipeline run, activity run, see./dictionary.md
Diagnostic settings, Log Analytics workspace, KQL, see./dictionary.md
Activity policy (retry, interval, timeout), see./dictionary.md
Dependency condition (Success/Failure/Completion/Skipped), see./dictionary.md
Idempotency, watermark, see./dictionary.md

Going deeper./L06 incremental loading.md, the idempotency and watermark discipline that makes rerun from failed activity safe./L07 triggers and scheduling.md, the batch window this lesson's reconciliation surface measures duration against./L10 architecture and judgment.md, designing for a regulated wealth management firm end to end, including audit retention and tie out testing././slos and alerting/ index.md, the general discipline of alerting on business signal, not just exceptions././incident response/ index.md, runbooks, escalation, and the 2am actionable framing this lesson borrows.

The honest failure branch pattern: logging and notifying on failure is not enough, an explicit Fail activity after them is what keeps the pipeline's overall status truthful.


Part 14. Architecture And Judgment.

Architecture, Migration, and Judgment.
Knowing exactly where ADF sits in Microsoft's product line, and being able to defend a boring architecture to an auditor, is what separates someone who has used ADF from someone who owns it.

Tier: Master
Lesson handle: You can draw the ADF / Synapse Pipelines / Fabric Data Factory relationship correctly on a whiteboard without hedging into nonsense, you can lay out a phased SSIS estate migration plan that doesn't quietly double the team's ETL surface area forever, and you can explain to a compliance officer, in their language, not yours, why a given pipeline is trustworthy.

TL;DR.
Synapse Pipelines is not a different product from ADF, it's the same orchestration engine (same activity types, same designer, same data flow expression language) repackaged inside a Synapse workspace, with a few feature gaps like no global parameters.
Microsoft Fabric Data Factory is the SaaS native next generation, billed on Fabric capacity units, and it's where active engineering investment is going, new connectors, Dataflow Gen2, Copilot land there first.
ADF itself has no announced retirement date and is fully supported and billable today, but Microsoft publishes migration guidance from ADF/Synapse to Fabric and nothing for the reverse. That asymmetry is the tell. The honest framing is "supported, not strategic."
Inherited SSIS estates get migrated per package through a phased methodology (inventory becomes classify becomes architect becomes convert becomes validate becomes cutover), never as a single big bang rewrite.
Lifting a package into Azure SSIS IR buys time, not resolution, every package left un converted is a second ETL technology your team carries indefinitely unless the plan names a decommissioning date.
In a regulated wealth management shop, the pipeline that wins is the boring, inspectable one: a DBA or auditor can read what it does without you in the room.
Idempotent re runnable loads and tie out to the custodian file are not nice to haves, they are the actual acceptance criteria of a financial ETL pipeline.
The best architecture in the world loses to the clearest explanation, delivered calmly, to the person who has to sign off on it.

Intuition.

Picture three restaurants owned by the same parent company, all run out of the same central commissary kitchen. The commissary is the orchestration engine, chops the same vegetables, runs the same ovens, follows the same recipes. Restaurant one is the original diner (ADF): full menu, open every day, nobody's closing it, but the corporate test kitchen stopped inventing new dishes for it years ago. Restaurant two is the food court outpost (Synapse Pipelines): same kitchen, same recipes, but a smaller menu because the counter has less room. Restaurant three is the new flagship across town (Fabric Data Factory): same commissary, brand new dining room, and every new dish debuts there first. If someone asks "which restaurant should I open," the honest answer is "the flagship, unless you already have a lease at the diner", and that's the entire ADF vs Fabric conversation.

Now picture the SSIS estate: a filing cabinet of a few hundred manila folders (packages), each one a contract someone wrote years ago and nobody has fully read since. You are not asked to retype the whole cabinet overnight. You are asked to open each folder, decide if it's worth retyping or just fine photocopied as is, and to have an actual plan for when the photocopier gets unplugged, because if you never unplug it, you now run two filing systems forever.

And the regulated firm angle: imagine explaining your pipeline not to another engineer but to an auditor who has never seen a data flow canvas and doesn't care how clever it is. The pipeline that wins her trust is the one that reads like a boring flowchart, copy this, load that, check this row count, not the one with the most impressive branching logic she can't follow.

What's actually happening.

The product landscape, precisely.

There are, as of today, three things in this family and people routinely confuse all three:
Azure Data Factory (ADF), the original standalone product. A supported, GA, billable Azure resource. No Microsoft announced end of life, no official "maintenance mode" label. Existing estates are not being forced off it.
Synapse Pipelines, the same orchestration engine (same activity types, same visual designer, same data flow expression language) embedded inside an Azure Synapse Analytics workspace. It is not architecturally different from ADF; it is ADF's pipeline engine wearing a different Azure resource's clothes, with a handful of feature parity gaps, no global parameters (see L08 on why global parameters matter for CI/CD), and fewer linked service connector types than standalone ADF.
Microsoft Fabric Data Factory, the SaaS native next generation. It runs on Fabric capacity units rather than ADF's pay per activity/ARM billing model, and it is where Microsoft's active engineering effort is visibly going: new connectors, Dataflow Gen2, Copilot integration land there first.

The evidence for "where this is headed" isn't a leaked roadmap slide, it's simpler and more defensible than that: Microsoft has published migration guidance for moving from ADF/Synapse Pipelines to Fabric Data Factory, and no equivalent guidance exists for the reverse direction. Nobody writes a migration guide toward the product they're deprecating. That asymmetry, not a rumor, is the evidence a candidate should cite.

The defensible sentence to say out loud in an interview: "ADF is supported but not strategic, existing estates aren't being forced off, but net new work is steered toward Fabric, and I'd expect a multi year glide path shaped like the SSIS to ADF transition a decade ago." Do not go further than that. Do not assert a retirement date for ADF, none has been announced, and inventing one is the single fastest way to sound like you read a blog post instead of the docs. Do not quote a specific Fabric capacity unit price; describe the billing model shape only ("consumption against a shared capacity pool" versus ADF's "pay per activity run and Integration Runtime hour") and move on.

ADF versus the other orchestrators people actually compare it to.

An interviewer testing judgment, not memorization, will ask "why not just use X." The honest comparison:
Apache Airflow, wins when the orchestration logic itself is complex and best expressed as code by a team that already thinks in Python (dynamic DAG generation, rich custom operators, deep programmatic control flow). ADF's visual designer and expression language get unwieldy once branching logic gets sufficiently intricate; Airflow's DAGs as Python don't. Airflow loses on native on prem reach (nothing like the Self Hosted IR's zero inbound hole story out of the box) and on enterprise procurement, a Microsoft shop's security and compliance function has usually already blessed ADF.
dbt, not actually a competitor; it's a companion. dbt owns in warehouse transforms with built in lineage, tests, and documentation generation. A very common and sane architecture is ADF (or its successor) moving raw data into the warehouse and dbt owning everything that happens to it after landing. Don't frame this as either/or in an interview, frame it as "ADF for movement and orchestration, dbt for in warehouse transformation with testing," which is exactly the kind of answer that signals you've actually built something instead of read a comparison chart.
Databricks Workflows, wins in Spark centric shops already living in the Databricks/Lakehouse world, where notebooks are the native transformation unit and the team already owns Spark cluster management as a skill. ADF can still call into Databricks (a notebook activity, discussed in L05) as one step in a broader pipeline, so this is rarely all or nothing either.

Where ADF wins outright: connector breadth (hundreds of documented source/sink connectors covering both cloud SaaS and on prem systems), genuine on prem reach via the Self Hosted Integration Runtime with outbound only connectivity (see L02), enterprise procurement and compliance acceptance because it's already inside the Azure boundary the security team has already approved, and native hosting of an inherited SSIS estate via Azure SSIS IR, nobody else on this list will run your legacy SSIS packages for you.

Where ADF is the wrong tool: any transformation that genuinely wants to be code, complex string/regex logic, iterative algorithms, anything a data scientist would reach for a notebook to write, is miserable to express in the Mapping Data Flow canvas and should go to a notebook activity or a Function instead. Sub minute end to end latency across the board is not ADF's game; it's a batch and micro batch orchestrator, and even its closest to real time construct (the CDC factory resource from L06) is measured in configurable latency windows, not milliseconds. And if there's no existing Azure footprint at all, greenfield, no Azure subscription, no reason to be in this ecosystem, there's no argument for starting here over a lighter weight cloud native tool.

Migrating an inherited SSIS estate.

This is the single most common real world ADF engagement in an enterprise.NET/SQL Server shop, and it is never "rewrite everything." It's a per package decision inside a phased methodology:
Inventory, catalog every SSIS package in the estate: what it does, what it touches, how often it runs, who owns it, and, critically, whether anyone actually knows what it does anymore. Packages with no known owner are exactly the ones nobody wants to touch and exactly the ones most likely to be quietly load bearing.
Classify, for each package, decide: retire (nobody needs this anymore, confirm and kill it), lift and shift as is into Azure SSIS IR, or convert into a native ADF pipeline (Copy activities, control flow, a Stored Procedure activity doing the transform per L05). The classification driver is usually: how much does this package matter, how often does it change, and how much would it cost to leave it as SSIS forever?
Architect, for the packages slated to convert, design the target ADF pattern before touching anything: what's the parameterized metadata driven shape (L04), what's the watermarking strategy (L06), what's the CI/CD story (L08).
Convert, do the actual rebuild, package by package, in priority order (usually highest change frequency or highest risk packages first, since those are where staying on legacy SSIS costs the most ongoing).
Validate, run old and new side by side against the same inputs and diff the outputs, row for row where feasible, before cutting over. This is where the tie out discipline described below earns its keep even during migration, not just in steady state operation.
Cutover, retire the SSIS package (or leave it correctly parked in Azure SSIS IR if it was classified as lift only), update the runbook, and make sure monitoring (L09) is watching the new pipeline from day one.

The strategic point that separates a competent answer from a great one: lifting a package into Azure SSIS IR buys time, it does not resolve anything. Every package left running as lifted SSIS is a second ETL technology stack the team now staffs and maintains indefinitely, SSIS skills, SSIS deployment tooling, SSIS specific monitoring, layered on top of native ADF development for everything else. That's fine as a deliberate, time boxed bridge. It's a slow motion staffing problem if the plan doesn't name a decommissioning path, a date, or a trigger condition, by which every lifted package is either converted or formally accepted as permanent legacy with an owner. An interviewer asking about SSIS migration is really asking "will you let this fester," and the answer that lands is naming the decommissioning path unprompted.

Designing for a regulated wealth management firm.

Everything in this guide up to now has been mechanism. This is where mechanism meets the actual client. A wealth management shop's ETL isn't graded on cleverness, it's graded on whether it survives an audit and a bad night.

Boring, inspectable transforms. A Mapping Data Flow with twelve chained transformation steps and nested conditional splits is a technical accomplishment and an audit liability, nobody but you can review it in five minutes. A staged copy into a landing table followed by a single, well commented Stored Procedure doing the MERGE (the pattern from L05) is boring, and boring is exactly the point: a DBA can read the T SQL, an auditor can be walked through it in one sitting, and a new hire can maintain it without you.

Lineage and run history past the 45 day default. ADF's own retained run history is roughly 45 days by default (L09), nowhere near long enough for financial recordkeeping obligations, which routinely run to years. Two things have to exist on top of the platform default: diagnostic settings routing run history to Log Analytics (or storage) for long term retention, and a self written audit schema in SQL, your own table of "pipeline X ran at time Y, moved Z rows, watermark advanced to W", because the platform's telemetry was built for operational debugging, not for an examiner's records request eighteen months later.

Idempotent, re runnable loads. The nightly batch window (L07) has no slack for "let's just restart it and see." If a load fails at 3am, the on call engineer needs to be able to re run it, the whole pipeline or the specific failed activity, and get the correct end state whether it ran once or three times. This is the payoff of the MERGE on business key discipline from L06; without it, a rerun after a partial failure either double counts or silently drops rows, and either one is a reconciliation break discovered by someone downstream, not by you.

Tie out to the custodian file as a pipeline failing test. In wealth management, the custodian (the institution that actually holds the assets) sends a file of positions or transactions that is the ground truth. The pipeline's job is not merely to load data, its job is to load data that matches the custodian's numbers, and the reconciliation check against that file should be a step that can fail the pipeline, not a report someone glances at the next day. A pipeline that "succeeds" while quietly loading 40,000 rows instead of an expected 400,000 has produced a reportable discrepancy dressed up as a green checkmark.

PII discipline on staging. Every staging blob or table touched during a Copy activity (L03) is holding client PII, names, account numbers, SSNs, balances, for however long it sits there before the next step consumes it. Treat every staging location as a classification surface: it needs the same access controls, encryption, and retention/cleanup discipline as the production system it's feeding, not a "well, it's just a temporary landing spot" exemption. See./data privacy pii lifecycle/ index.md for the fuller lifecycle treatment of this, classification, retention, and deletion obligations don't pause just because the data is mid flight.

The politics. All of the above is necessary but not sufficient. The engagement that actually succeeds is the one where you can sit across from a compliance officer who has never opened the ADF portal and explain, in plain language, what the pipeline does, what happens when it fails, and how you'd prove to an examiner that a number is right. That conversation, done well, beats the most elegant Mapping Data Flow in the building. Judgment at this tier is knowing that the audience for your architecture is not always another engineer.

The arrows Microsoft actually documents only point toward Fabric, that asymmetry is the evidence, not a leaked roadmap.

Lift and shift is a valid classification outcome only if it carries a decommission path back to this diagram, otherwise it's a second ETL stack forever.

The workflow (copy this).

This lesson is judgment more than click path, but here's the concrete sequence for the two situations that come up on a real engagement:

Landscape conversation (interview or client kickoff):
State what ADF, Synapse Pipelines, and Fabric Data Factory each are, in one sentence each, without hedging or inventing a date.
Name the evidence for where investment is going (migration guidance points one direction only) rather than asserting a belief.
Give the "supported, not strategic" framing as your recommendation for an existing ADF estate; give "start in Fabric" as your recommendation for genuinely greenfield work.

SSIS estate migration (real engagement):
Pull an inventory of every package: name, schedule, source/sink systems touched, last modified date, known owner.
For each package, sit down with whoever's closest to it and classify: retire / lift / convert. Write the reason down, not just the verdict.
For "convert" packages, prioritize by change frequency and business risk, not by ease.
Architect the target pattern (metadata driven control table, watermark loop, stored procedure MERGE) before writing a single pipeline.
Convert, then validate old vs new output side by side before ever pointing production traffic at the new pipeline.
Cut over, and for every "lift" package, write down the decommission trigger, a date or a condition, in the same document. No undated lifts.

Regulated firm design checklist (apply per pipeline, before it ships):
Can a DBA who has never seen ADF before read the transform logic and understand it? If not, simplify.
Where does this pipeline's run history live past 45 days, and is there a self written audit schema row per run?
If this pipeline is re run from a partial failure, does the output end up correct regardless of how many times it ran?
Is there a step that fails the pipeline if the loaded totals don't tie out to the custodian file?
What touches PII in staging, and is that location under the same access/retention discipline as production?

Produce the artifact.

Write a one page "ADF Estate Position Paper" as if you were handing it to a new engineering manager at a wealth management firm on day one. It should contain, in your own words:
A three sentence, dated statement of where ADF/Synapse Pipelines/Fabric Data Factory currently stand relative to each other and to Microsoft's investment, citing the migration guidance asymmetry as your evidence, not a specific EOL date.
A short table of 4 5 hypothetical inherited SSIS packages (invent plausible names, LoadDailyPositions.dtsx, ArchiveClosedAccounts.dtsx) each with a retire/lift/convert classification and one sentence of reasoning.
A five bullet "what makes a pipeline audit ready here" checklist, using the five items from the workflow section above as your seed but written in your own language.

This is the artifact that proves you can operate one level above "I can build a pipeline", you can tell a room full of non engineers where the technology is going and why a given migration decision is sound.

Pitfalls.
Asserting an ADF retirement date. None has been announced. Saying "ADF is being deprecated in year " in an interview is worse than not knowing the landscape at all, it signals you're repeating a rumor, not reading documentation. The tell: if you can't name the source for a date, you don't have one.
Treating Synapse Pipelines as a wholly separate product to learn from scratch. It shares ADF's engine. The tell: if someone describes needing to relearn activities, expressions, or the designer for Synapse Pipelines, they've misunderstood the relationship, the real gaps are narrow (global parameters, some connectors), not architectural.
Big bang SSIS rewrite plans. A plan that says "we will rewrite all 200 packages in six months" ignores that some of those packages haven't been touched in years for a reason, and some are one missed edge case away from a reconciliation break. The tell: no per package classification step, no retire option offered at all.
Undated lift and shift. Lifting every package into Azure SSIS IR and calling the migration "done" quietly commits the team to running two ETL technologies forever. The tell: a migration plan with a "lift" column and no decommission column next to it.
Clever transforms that no one else can read. A Mapping Data Flow with deeply nested conditional splits and nine derived column stages might be a fine technical solution and a terrible audit artifact. The tell: you're the only person on the team who can explain what a given pipeline does without opening it.
Treating the 45 day run history as sufficient audit trail. It's an operational debugging window, not a compliance record. The tell: when asked "how would you prove this pipeline moved these exact rows fourteen months ago," the honest answer without a Log Analytics/audit schema plan is "I can't."
Presenting cost cutting cleverness as the win. In this domain, the pipeline that's slightly more expensive but explainable to an auditor beats the cheaper one nobody can walk through. The tell: an architecture decision justified purely on compute cost with no mention of who has to sign off on it.

Common misconception.
"Synapse Pipelines and Fabric Data Factory are Microsoft's attempt to replace ADF because it's being deprecated."

This gets the relationship backwards on two counts. First, ADF has no announced retirement, it remains supported, GA, and billable, and existing estates aren't being forced off it. Second, Synapse Pipelines isn't a replacement at all; it's the same orchestration engine wearing different packaging. The real, defensible story is investment migration, not deprecation: new engineering effort goes to Fabric Data Factory, evidenced by Microsoft publishing migration guidance in one direction only, toward Fabric, never back toward ADF or Synapse.
"Lift and shift into Azure SSIS IR is the end of the SSIS migration project."

Lift and shift is a checkpoint, not a destination. It removes the on prem SSIS server as a dependency, but it doesn't remove SSIS as a technology the team maintains. Without a named decommission path, "lifted" quietly becomes "permanent," and the team now staffs SSIS expertise and native ADF expertise side by side indefinitely.

Check yourself.

What's the actual relationship between ADF and Synapse Pipelines, same product, competing products, or something else?
Same underlying orchestration engine, identical activity types, the same visual designer, the same data flow expression language, packaged differently inside a Synapse workspace, with a handful of feature parity gaps (no global parameters, fewer connector types). Not a competing or separate architecture.

What is the single strongest piece of evidence that Microsoft's investment has shifted toward Fabric Data Factory, short of an announced EOL for ADF?
Microsoft has published migration guidance for moving from ADF/Synapse Pipelines to Fabric Data Factory, and no equivalent guidance exists for the reverse direction. Nobody publishes a migration guide toward the thing they're deprecating.

Name the six phases of a sound SSIS to ADF migration methodology, in order.
Inventory becomes classify becomes architect becomes convert becomes validate becomes cutover.

Why does lifting an SSIS package into Azure SSIS IR not fully solve the migration problem on its own?
It buys time by removing the on prem dependency, but every lifted package is still SSIS, the team now maintains two ETL technologies (SSIS and native ADF) side by side. Without a named decommission path or date, "lifted" becomes permanent by default.

Why is ADF's default 45 day run history not an acceptable audit trail for a regulated wealth management firm?
It's built for operational debugging, not long term compliance recordkeeping, which typically needs to span months to years. The fix is routing diagnostic settings to a Log Analytics workspace (or storage) for retention, plus a self written audit schema recording what each run actually did.

What makes tie out to the custodian file different from an ordinary data quality check, in how it should be implemented?
It should be a pipeline failing test, not an informational report reviewed after the fact, a pipeline that "succeeds" while its totals don't match the custodian's ground truth file has produced a reportable discrepancy dressed up as a green checkmark.

Terms used.
Integration Runtime, see./dictionary.md
Self Hosted Integration Runtime (SHIR), see./dictionary.md
Mapping Data Flow, see./dictionary.md
Watermark, see./dictionary.md
Tumbling window trigger, see./dictionary.md
Global parameters, see./dictionary.md

Going deeper.
L02 integration runtimes.md, the Azure SSIS IR mechanics behind any lift and shift decision.
L05 transformation options.md, the copy to staging plus stored procedure pattern that underlies "boring, inspectable transforms."
L06 incremental loading.md, the idempotency and watermark mechanics that make re runnable loads possible.
L07 triggers and scheduling.md, the batch window constraint that makes idempotency non negotiable.
L08 cicd and environments.md, why Synapse Pipelines lacking global parameters is a real, not cosmetic, gap.
L09 monitoring and operations.md, the 45 day retention limit and building an audit grade monitoring surface./data engineering warehousing/ index.md, the modern ELT/dbt/Airflow stack this guide deliberately contrasts against./data privacy pii lifecycle/ index.md, full treatment of staging blob PII classification and retention obligations.


Part 15. Debug.

Debugging Azure Data Factory: The 9am Explanation Playbook.

The overnight load failed. Someone in Wealth Management operations needs to know by 9am whether the custodian file loaded, whether positions reconcile, and if not, why not and what you're doing about it. This is the discipline for getting from "run is red" to "here's exactly what happened and the fix" without guessing.

Assumes you know a Copy activity, a self hosted IR (SHIR), and a watermark loop, see concepts.md. Pairs most directly with L09; incremental load mechanics referenced throughout are from L06.

Failure taxonomy.

Each class has a signature, the shape of error, timing, or symptom that tells you which bucket you're in before reading a line of code.

Self hosted IR offline or unreachable. Fails fast (seconds, not minutes) with an error naming the IR, "integration runtime not reachable" or a connectivity failure. Everything routed through that SHIR fails at once; Azure IR activities keep working. Check first: is the Windows service running, did a Windows Update reboot the VM overnight, did outbound connectivity (SHIR only needs outbound) get blocked by a firewall/proxy change.

Credential / Key Vault failures. Immediate auth flavored error, "cannot retrieve secret," "access denied," "login failed." Distinguish from IR offline by scope: hits specific linked services (the ones pointing at the affected vault or rotated account), not everything behind a given IR. Common cause: a password rotated in Key Vault or Active Directory and the linked service reference or the SHIR's locally encrypted credential wasn't refreshed.

Source schema drift. A Copy or Data Flow that ran fine for months errors on "invalid column name" or column count mismatch, or, worse, succeeds while silently dropping a column under implicit name mapping when a source column was removed. Explicit mapping surfaces this loudly; implicit mapping can omit a new column without failing at all.

Type mapping and truncation errors. Either a hard failure (conversion error, string truncated) or, the dangerous version, no failure at all, just wrong numbers. A position value copied into a float sink column doesn't error; it quietly loses precision. In a positions file that must reconcile to the penny, this is a reportable defect, not a bug ticket, see Reconciliation as debugging.

Sink deadlocks and blocking. A Copy or Stored Procedure that normally takes minutes hangs, then times out or throws a SQL deadlock/lock timeout. Almost always sink concurrency: two pipelines (or two ForEach iterations) writing the same table, or a reporting query hitting it mid load.

Timeout vs. throttle. Timeout: fails cleanly at almost exactly the configured duration, every time. Throttle: intermittent slowness or rate limit errors, worse under concurrent load, inconsistent run to run, usually against a REST based endpoint. Timeout is a setting you own; throttle is the far end telling you to back off. Raising a timeout doesn't fix a throttle, and retrying doesn't fix a timeout, it just makes the failure slower.

Watermark gaps and silent data loss. Nothing fails, the pipeline reports SUCCESS. Weeks later a reconciliation break traces back to rows written to the source during a run that no run since ever picked up. The scariest class here precisely because there's no red run to alert on, see The hard bugs for the exact ordering mistake.

Duplicate rows from a non idempotent rerun. A reconciliation break in the other direction, counts or sums too high, right after a failed pipeline was rerun. The sink pattern is a straight INSERT, not a MERGE/upsert. Check the sink pattern before rerunning anything.

Expression / parameter evaluation errors. Fails at validation or immediately, referencing an expression, a bad property path, a null in, an unsupplied parameter. Usually dev/test catches these; in production it's typically a Lookup that returned zero rows and a downstream firstRow access blew up.

ForEach concurrency overload. Many child pipeline or Copy failures at once, all against the same source or SHIR, all connection refused or timeout flavored, right after a ForEach kicked off at a high batch count. The source server or SHIR node choked on concurrency it was never sized for. See L04, ForEach parallelism is a source capacity decision, not a "more is faster" dial.

Data Flow (Mapping Data Flow) cluster startup failures. Fails or hangs during a "starting cluster" phase, elapsed time dominated by minutes of nothing before any transform logic runs. Cold start Spark provisioning, worse under regional capacity pressure, worse if TTL means every run pays a cold start. Good moment to reconsider whether the transform belongs in a Data Flow at all vs. copy to staging plus stored procedure (see L05).

Trigger misfires and time zone / DST bugs. A reliable nightly pipeline suddenly runs an hour early, an hour late, twice, or not at all, near a DST transition. A trigger authored assuming a fixed offset instead of an explicit time zone drifts across the boundary.

Upstream file never arrived. No ADF error at all, an event trigger never fired, or a Lookup/GetMetadata found nothing. Not an ADF bug, it's a vendor/partner failure, but you're the one who has to notice before the business does, the 11pm file / 6am report commitment from L07 needs its own "did the file arrive" check, not just "did the pipeline succeed."

Triage sequence.

The first ten minutes when a run is red. Do these in order, resist jumping straight to the activity that "looks wrong."
Open the pipeline run, not the alert. Monitor becomes Pipeline runs, look at the activity status grid before reading error text. Want the shape first: one red activity with everything after skipped; many red at once (shared dependency, an IR, a linked service); or everything green but the business result is wrong (silent data loss, no red run at all).
Read the actual error on the first failed activity, not a summary. The real exception from the source/sink system sits underneath the ADF level wrapper.
Check IR health before assuming pipeline logic is at fault. A dead SHIR node produces symptoms that look like a dozen different bugs.
Check whether the source data was there at all. A row count or GetMetadata check, or simply "did the custodian file land," answers most overnight failures in one step.
Check for concurrent runs. Did the trigger fire twice, or did a rerun overlap a scheduled run? Overlap against the same sink is a common deadlock/duplicate cause, and the fix is process discipline, not pipeline code.
Check the time. Ran early/late/twice, check the trigger's time zone and whether today straddles DST before assuming a code bug.
Correlate in Log Analytics once you're past "which activity" and into "why did three pipelines start failing at 2am" (see KQL).
Only now read pipeline JSON / expressions, go to Localization and bisection.
Decide reconciliation status before calling it fixed. Green does not mean correct, run the checks in Reconciliation as debugging.
Write down what you did and why, even in a scratch note, the thing that gets skipped at 2am and saves the next person from re diagnosing from zero.

Localization and bisection.
Which activity: the Monitor grid tells you the first Failed activity. Don't assume it's the root cause if it's downstream of a Skipped or Succeeded with warnings activity, check dependency conditions (Success/Failure/Completion/Skipped) for a non obvious routing.
Which partition, inside a ForEach: expand individual iteration runs rather than treating the ForEach as one unit. One failure out of fifty means one specific table or file, not a systemic problem, pull that iteration's control table row and see what's different (bigger, different schema, different source system).
Which row, inside a Copy: if fault tolerance / skipped row logging is on (see L03), the skipped row log names the row and error directly. If off, narrow with a filtered Lookup using the Copy's own predicate until you isolate the row.
Which run, when a watermark is involved: compare the control table's last loaded value to the source's actual max. If behind, that gap span is your bisection window, query before assuming a rerun fixes it.
Isolate ADF from the downstream system: run the exact query/proc directly against source or sink (SSMS, Azure Data Studio) with the same parameters. If it fails identically standalone, the bug is in the SQL, not ADF's orchestration, saves a lot of misdirected pipeline JSON archaeology.

The hard bugs.

A watermark that advanced past unprocessed data. The pipeline captures "now" as the new watermark after the copy finishes, instead of capturing the source's max value at the start. Rows written mid run get skipped by every run thereafter, permanently. Invisible, the pipeline reports SUCCESS every night, and surfaces weeks later as an unexplained gap with dozens of "successful" runs in between. Fix going forward: capture max at the start, advance the stored watermark only in a final step after the MERGE commits. Fix for the damage already done: a manual backfill for the exact range, which requires first proving the gap exists (see reconciliation queries) since there's no error pointing at it.

DST breaking a tumbling window trigger. Start time and recurrence configured without an explicit time zone, or assuming fixed offsets. Across DST the trigger fires an hour off, disastrous specifically because a tumbling window owns a contiguous, non overlapping slice of time; a shifted window can overlap the prior day's or leave a gap, and because tumbling windows auto retry and track state, the failure can be a window silently processing the wrong slice rather than a clean red run. Eats days because "data looks slightly off" doesn't obviously point at a trigger's time zone setting, and DST transitions are infrequent enough to forget.

A self hosted IR that works from one node and not another. In a 2+ node cluster, one node has different local state, an unsynced cached credential, a different patch level, a firewall rule, a driver/ODBC mismatch. Because ADF dispatches across the cluster, the symptom is intermittent failure with no apparent pattern, really an alternation between a healthy node and a broken one. Eats days because "intermittent, no pattern" points people at network or source side issues long before anyone checks whether the nodes are actually configured identically. Diagnostic: correlate failure to node identity (visible in IR monitoring), not to time.

A copy that succeeds but writes the wrong types. Loose column mapping lets a numeric source column land in a sink column of the wrong precision, classically decimal into float. Copy reports success, row count matches, nothing looks wrong. Only surfaces via a downstream consumer noticing numbers don't tie out, or a proactive checksum/sum comparison. Eats days because the instinct is to re read pipeline logic when the bug is a schema/type mismatch between source and sink DDL that predates the run entirely.

Duplicates from rerun from failed activity. An activity fails partway through; someone (correctly, per the docs) reruns from failed activity, but the failed activity itself was a Copy that had partially written rows via plain INSERT before erroring, and resuming rewrites the same rows again. This is why idempotency (L06) matters operationally, not just theoretically: rerun from failed activity is only safe on top of a load pattern that MERGEs on business key end to end, not just at the final step.

A pipeline that passes in dev because dev data is small. Dev/test runs against a scaled down copy, thousands of rows, not tens of millions. ForEach concurrency, Data Flow partitioning, timeouts, and DIU settings fine at dev scale become the exact overload conditions from the ForEach concurrency and Data Flow cluster startup classes above, but only at production volume. Surfaces not as a mysterious bug but as "this worked in every test" followed by a production incident, with the postmortem taking a while to land on "we never tested at realistic scale."

False trails.
"The pipeline failed, so the IR must be down." A credential failure, sink deadlock, or bad expression all produce failed activities unrelated to IR health. Check IR status directly.
"It's slow, so add more DIUs / parallelism." If the bottleneck is the source server's ability to hand you rows, more concurrency doesn't help and can make it worse, you're asking an already strained source to serve more concurrent readers.
"The Data Flow is slow, so scale up the cluster." Sometimes cost and time are dominated by cold start/TTL provisioning, not the transform logic, check the timing breakdown first.
"Row counts matched, so the load is correct." Necessary, not sufficient, see the decimal/float case above. A row count check with no value level control total is false confidence.
"It failed once, must be transient, add a retry." A repeated deadlock, a genuinely bad row, or a schema mismatch fails identically on retry; blind retries delay diagnosis and can create duplicates if the failure happened after a partial write.
"The trigger didn't fire, ADF must be broken." More often an event trigger waiting on a blob that never arrived, or a schedule trigger correctly not firing due to a disabled state or a wrong time zone assumption. Check the trigger's own run history before escalating to a platform issue.
"Rerun from failed activity is always safe." Only on top of an idempotent (MERGE on key) load. On plain INSERTs, it's how duplicates get created.

Reconciliation as debugging.

In a wealth management shop this section IS the debugging discipline. SUCCESS is a necessary condition, not proof the load is correct, the watermark gap and type truncation bugs above both produce a green run with wrong or missing data.

Row count comparison, source vs. sink, for a load window:

Fastest signal, but only catches missing/extra rows, not wrong values in rows that are present.

Control total comparison (catches the decimal to float truncation bug):

Compare with a tight tolerance, not exact float equality, legitimate rounding is small; a truncation bug produces a difference far larger than rounding noise. Row counts match here but the sum won't, which is exactly what catches the taxonomy's silent truncation case.

Checksum comparison, to detect column level drift without diffing every value by hand:

A mismatch is a signal to go do the row by row comparison, not proof of what's wrong.

Tie out to the custodian file (referenced in L10 as a pipeline failing test, not a nice to have): compare loaded row count and control total against the custodian's own file level trailer/summary, or a hash of the file if it's been seen before. This check belongs in the pipeline as a Stored Procedure or Lookup and fail step, not something a human runs after the fact, a load that doesn't tie out should fail the pipeline loudly before anyone downstream trusts the numbers.

Duplicate detection, useful right after any rerun:

Any rows returned mean the business key isn't unique for that date, either the sink pattern isn't actually MERGE on key, or a rerun landed on top of a partially committed non idempotent write.

KQL and queries you will reuse.

Run against the Log Analytics workspace that diagnostic settings route ADF logs/metrics into, necessary because ADF's own retained run history is roughly 45 days by default, not sufficient for a regulated firm's audit needs.

All failed pipeline runs, across the factory:

Answers: what failed overnight, across every pipeline, in one view, the first query at 6am.

Activity level failures for a specific run:

Answers: within this failed run, which activity broke and what did it say.

Failure frequency by pipeline, to spot a chronically flaky one:

Answers: which pipeline has been quietly failing 1 in 10 nights for a month.

Trigger runs, to check for misfires or a no fire:

Answers: did the trigger actually fire, the check for DST misfires and "the file never arrived so nothing fired."

Self hosted IR node level errors, to catch the one node is broken pattern:

(Confirm the exact table/field names against your own Log Analytics schema, they vary by what diagnostic settings route.) Answers: is one specific SHIR node the common thread across intermittent failures.

Duration trend, to catch a slow creep toward the batch window edge:

Answers: is this pipeline's runtime creeping up night over night, early warning before it actually misses the batch window.

When to stop debugging.

Not every red run deserves a full root cause investigation before 9am. The judgment call is rerun vs. backfill vs. escalate, and what you tell the person waiting on the data.
Rerun when the cause is clearly transient (a SHIR blip now confirmed healthy, a cleared deadlock) and the load pattern is confirmed idempotent end to end. If you're not sure it's idempotent, don't rerun blind, you'd be trading a missing data problem for a duplicate data problem, and duplicates in a positions table are arguably worse because they don't look wrong at a glance.
Backfill once you've established a genuine gap, an advanced watermark, a DST shifted window, a dropped night from an IR outage. It's a parameterized rerun for a known range, not a guess; use the reconciliation queries above to pin the exact start/end first.
Escalate when the root cause is outside ADF (the custodian file never arrived, a vendor escalation, not a pipeline fix), when the fix needs infrastructure changes you can't make yourself (a SHIR box resize, a firewall rule, see the infra team ask in L02), or when the batch window clock is running out and holding the 6am report is a business call, not a technical one.
What to tell a non technical operations owner: lead with the business fact, "last night's position file for custodian X did not load; today's report will be missing/stale for those accounts; here's when we expect it corrected", then the cause in one plain sentence, then the ETA. A 2am actionable runbook is built the same way: the alert condition itself should already read in business terms ("loaded 12 rows instead of the expected 400,000," see L09) so on call doesn't have to translate a stack trace under pressure.
Close the loop. Whatever caught it (or you wish had caught it sooner) belongs back in the pipeline as an automated check, not just in your notes, the honest failure branch and self written status surface material in L09 covers how that gets built.

See also.
concepts.md, the object model and vocabulary this file assumes
lessons/L06 incremental loading.md, the watermark loop and why ordering matters
lessons/L07 triggers and scheduling.md, tumbling windows, the nightly batch commitment
lessons/L09 monitoring and operations.md, retry policy, dependency conditions, honest failure branch trap
lessons/L10 architecture and judgment.md, designing for a regulated wealth management firm./incident response/ index.md, general incident response discipline this playbook specializes for ADF./slos and alerting/ index.md, alerting design that turns these signatures into pages, not just dashboards./data engineering warehousing/ index.md, the conceptual companion guide for ETL/ELT theory not re taught here


Part 16. Tools.

ADF Tools, The Instrument Panel.

This is what you actually reach for once you're past the concept slides: the authoring surface, the places you look when a load fails at 6am, and the once only setup that keeps you out of trouble later. Pair this with concepts.md for the vocabulary and./data engineering warehousing/ index.md for the ETL theory this guide doesn't re teach.

Toolbox at a glance.

The core tools, deeply.

ADF Studio authoring canvas.

The drag and drop designer: factory resources tree on the left (pipelines, datasets, data flows, linked services, the CDC resource type), a canvas in the middle, an activity/data flow toolbox on the right, and a properties pane underneath whatever's selected. Every visual edit is writing JSON behind the scenes, the canvas is a front end over the object model from L01.

Power move: use the canvas's "code" view (the icon on most activity panes and the pipeline itself) to read or hand edit the raw JSON directly, rather than clicking through a dozen property tabs. It's faster once you know roughly what an activity's shape looks like, and it's how you spot a copy pasted mistake (wrong linked service reference, a stray hardcoded value) that the visual view hides behind a friendly label.

Blind spot: the canvas shows you the pipeline you're editing, not the pipeline that's running in production right now, and not what happens when twenty of these run concurrently against one on prem SQL Server. It has no opinion about the ForEach parallelism trap in L04, it will happily let you configure a batch count that saturates a single self hosted IR node.

Debug mode vs triggered runs.

Debug mode runs the pipeline you're currently editing (unpublished changes included) against live connected systems, streaming output back into the canvas so you can inspect each activity's input/output as it finishes. Triggered runs execute the last published version of the pipeline, kicked off by an actual trigger (schedule, tumbling window, event) or a manual trigger now, and are what shows up in the Monitor blade as a governed, retained run.

Power move: use Debug with breakpoints (right click an activity becomes "Debug Until") to run only the first N activities of a long pipeline, invaluable when you're iterating on activity number 7 of a fifteen activity pipeline and don't want to re run the expensive Copy activities before it every single time.

Blind spot: debug runs use a debug session integration runtime configuration and don't fully replicate production timing, concurrency, or the exact IR your triggered run will use, a debug run that completes in 30 seconds against a warm session tells you the logic works, not that the nightly batch window will hold.

The Monitor blade.

The operational cockpit: pipeline runs list, drill into activity runs, drill into trigger runs, with status, duration, and, critically, the actual input and output JSON for every activity in a run. Filterable by time range, status, pipeline name, and annotations.

Power move: from a failed pipeline run, click into the failed activity and read its output and error fields directly rather than guessing, for a Copy activity this includes rows read/written, throughput, and (if you enabled fault tolerance) a pointer to the skipped row log. This is almost always faster than reproducing the failure in Debug mode.

Blind spot: this is a live operational view with roughly 45 days of retained history by default, it is not an audit trail and was never designed to be one (L09). A compliance officer asking "show me every run of the positions file pipeline from Q1" cannot be answered from this blade alone; that requires diagnostic settings routed to Log Analytics, set up in advance.

The underlying pipeline JSON + git.

Once the factory has Git integration configured, every pipeline, dataset, linked service, and data flow is a JSON file in a repo, and the collaboration branch is the actual source of truth, the portal designer is just one way to edit it. This is what a code review actually reviews.

Power move: diff two versions of a pipeline's JSON directly in the git history when you need to know exactly what changed between "it worked last Tuesday" and "it's failing today", this catches things the designer's visual diff (if you even open one) can miss, like a changed timeout value or a swapped linked service reference.

Blind spot: editing the JSON by hand outside the designer and pushing it is possible but easy to get subtly wrong (a malformed expression, a missing required property) with no visual validation until you open it in ADF Studio or run a build validation, treat hand edited JSON as a draft, not a final answer.

ARM template export/deploy.

The classic Git integration flow: clicking Publish in ADF Studio generates ARM templates into the adf publish branch (default name) for a release pipeline to consume. This mechanism is still the default behavior for a Git connected factory, and understanding it matters even though the currently recommended pattern (below, and in L08) generates the same kind of ARM template a different way, via the npm package running against the collaboration branch directly, as part of an automated build.

Power move: know both paths and be able to say which one a given shop is running. A shop still clicking Publish manually is one generation behind current practice; recognizing that gap, and being able to propose the automated build alternative, is a real differentiator in an interview and on the job.

Blind spot: an ARM template deploy applies to the whole factory (see L08 on the factory as deployment unit problem), there's no way to deploy "just this one pipeline" through this mechanism, so a teammate's half finished work on the same collaboration branch ships alongside your fix unless the branch discipline prevents it.

The Self hosted IR configuration manager.

The Windows application installed on the on prem VM or box that registers the node with the factory, shows connectivity/health status, holds (optionally encrypted) credentials locally, and is where you configure the node as part of a cluster for HA or scale out (L02).

Power move: use its built in connectivity test (test a specific linked service's connection from this exact node) before ever running a pipeline, it isolates "can this box reach that SQL Server on this port" from "does the pipeline logic work," which saves a lot of wrong tree debugging when a Copy activity fails.

Blind spot: the configuration manager tells you about this node's health, not about the SHIR node's queue depth or concurrency ceiling under production load, a node can report "healthy" while quietly throttling every Copy activity queued behind the 20 concurrent job limit per node (L02). That shows up in Monitor as slow activities, not as an unhealthy IR.

Azure Storage Explorer.

A standalone (or portal embedded) file browser for blob containers and ADLS Gen2 filesystems, see what's actually in a staging container, when it landed, how big it is.

Power move: when a pipeline reports success but the downstream numbers look wrong, check the staged blob directly before touching anything else, confirming "the file that landed has 12 rows, not 400,000" in thirty seconds is far faster than re running the pipeline in Debug mode to reach the same conclusion.

Blind spot: it shows you files, not row level data quality, a file with the right row count can still have the wrong values in it. It's a location/existence check, not a validation tool.

SSMS / Azure Data Studio against source and sink.

Ordinary SQL tooling pointed at the actual source and sink databases, the control table, the staging table, the destination table, the stored procedure a pipeline calls.

Power move: run the stored procedure that a Stored Procedure activity calls directly in SSMS, with the same parameter values ADF would have passed, before assuming the failure is in ADF at all. This is the single fastest way to separate "the ADF orchestration is broken" from "the SQL is broken", and it's the tool a DBA on the team already knows, which is exactly the point of the copy to staging plus stored proc pattern in L05.

Blind spot: it has no visibility into ADF's orchestration state at all, trigger status, pipeline run history, IR health are all invisible from here. It answers "is the data right," not "did the pipeline run."

Log Analytics + KQL for pipeline telemetry.

The destination for diagnostic settings configured on the factory: pipeline run, activity run, trigger run, and (if applicable) Azure SSIS IR operation/package execution logs and metrics, queryable with KQL and retained on whatever schedule the workspace is configured for, well past ADF's own 45 day default.

Power move: write a KQL query that answers "how many times did this specific pipeline fail in the last quarter, and what was the error each time" and save it, this is the query a regulated shop's auditor will eventually ask for, and having it ready beats reconstructing it live (L09). See also./slos and alerting/ index.md for building alert rules on top of these metrics.

Blind spot: it's only as good as the diagnostic settings you configured, if nobody wired the factory to send logs here, there's nothing to query, and by the time you notice, the 45 day window may already have rolled past the incident you need.

Azure Key Vault for linked service secrets.

A Key Vault linked service lets other linked services reference a secret by name instead of embedding it, so a connection string, password, or API key never appears in plaintext in the pipeline JSON or an ARM template parameter file.

Power move: prefer a user assigned managed identity with workload identity federation for the deployment pipeline's own access to Key Vault and target resources, rather than a stored service principal secret, this is the currently recommended posture in L08 and it means there's no long lived secret to rotate or leak in the first place. Cross link./secrets management/ index.md.

Blind spot: Key Vault protects the secret value, not the fact that a linked service exists and what it's allowed to touch, access control on the vault itself (which identities can read which secrets) is a separate decision that's easy to leave too permissive.

Data Flow debug clusters.

A warm, ADF managed Spark cluster kept alive (per your configured TTL) specifically so you can iterate on a Mapping Data Flow interactively, see data previews, inspect intermediate transformation results column by column, without waiting for a fresh cluster spin up on every test.

Power move: turn it off the moment you're done for the session. It bills for warm time regardless of whether you're actively using it, and a forgotten debug session left running overnight is one of the most common and most avoidable line items in a Mapping Data Flow bill (L05), remember the cost floor is real (a meaningful minimum vCore footprint) even for a trivial flow.

Blind spot: a debug cluster session validates transformation logic, not production timing or cost at scale, a data flow that previews instantly against a debug sample can still be the most expensive activity in the pipeline once it's processing full production volumes on a per run cluster.

The Copy Data wizard.

A guided, step by step UI for standing up a single Copy activity end to end: pick source, pick sink, map columns, choose schedule, and it generates the linked services, datasets, and pipeline for you.

Power move: use it for the first connection to a brand new source or sink type, purely to get the linked service and dataset scaffolding right without hand authoring the connection properties from scratch, then take over from the generated pipeline in the full designer.

Blind spot: it's built for the one off, hardcoded case. It has no concept of the metadata driven, parameterized pattern from L04, following it literally for fifty tables produces fifty hand generated pipelines, exactly the outcome the control table pattern exists to avoid.

SSIS tooling (SSDT / SSMS catalog) for inherited packages.

SQL Server Data Tools (SSDT) for authoring/editing packages, and the SSISDB catalog (browsable in SSMS) for the deployed packages, their execution history, and environment configurations, once those packages are lifted onto Azure SSIS IR (L02).

Power move: use the SSISDB catalog's execution reports to understand what an inherited package actually does and how often it's failing before deciding whether it's a lift candidate or a rewrite candidate in the per package migration decision from L10, don't guess from the package name alone.

Blind spot: this toolchain has no awareness of native ADF pipeline constructs at all, a package that calls a script task doing something exotic won't show you an equivalent ADF activity; that mapping is a judgment call you make, not something the tooling surfaces for you.

Azure DevOps or GitHub Actions for the release.

The CI/CD execution layer: a build pipeline (running ADFUtilities validation and ARM template generation, or consuming the adf publish branch in the classic flow) followed by a release pipeline running ARM Template Deployment tasks against each target environment, or the GitHub Actions equivalent, a documented, current alternative path.

Power move: parameterize every environment specific value (server names, storage URLs, function endpoints, secret names, global parameters) so the same build artifact deploys unchanged to dev, test, and prod, the release pipeline's job is substituting values per environment, never hand editing JSON per environment. Stop the affected triggers before deploying and restart them after, as a deliberate pre/post step most tutorials skip. Cross link./cicd pipelines/ index.md./github actions/ index.md, and./environments/ index.md.

Blind spot: the release pipeline deploys the factory as a single unit, it has no native concept of "just this pipeline changed." Splitting factories along ownership/lifecycle boundaries, discussed in L08, is an architecture decision this tooling can't paper over.

Choosing under pressure.

The load failed overnight. Which tool do you open first?
Monitor blade, first, always. Find the failed pipeline run, drill into the failed activity, read its error output. This takes under a minute and usually tells you the failure category: a connectivity error (network/credential), a data error (type mismatch, constraint violation), a timeout, or a downstream stored proc failure surfaced as an activity error.
If it's a connectivity error reaching an on prem source becomes the Self hosted IR configuration manager, to check node health and run a connectivity test from that specific node. A cluster with one unhealthy node can silently degrade throughput before it fully fails.
If it's a data error or the numbers look wrong even though the run reports success becomes Azure Storage Explorer to check what actually landed in staging, then SSMS/Azure Data Studio against source and sink to check row counts and constraint violations directly. Don't trust "success" alone, a pipeline that copied 12 rows instead of 400,000 still reports success (L09).
If the run itself is missing or older than the retention window becomes Log Analytics + KQL, assuming diagnostic settings were configured in advance. If they weren't, that's the incident review action item, not something you can fix retroactively tonight.
If the failure is inside a stored procedure the pipeline calls becomes run it directly in SSMS with the same parameters. Isolate "ADF orchestration problem" from "SQL problem" before touching pipeline configuration at all.
Only once the root cause is understood becomes Rerun from failed activity, and only because the watermark/MERGE pattern from L06 makes it safe to do so. Rerunning blind, without knowing why it failed, risks a double load and a reconciliation break the business will notice before you do.

Setup that pays rent.

These are the once only investments that make every future incident, review, and onboarding cheaper. None of them are optional in a regulated shop; all of them are cheap relative to the first incident they prevent.
Git integration on the factory. Connect to Azure DevOps or GitHub from day one, with a clear collaboration branch and a convention for feature branches. Without this, every change is an unreviewed click in the portal and there is no diffable history, the single highest leverage setup step in this list.
Key Vault linked service. Set this up before the first credential is entered anywhere, not after. Every subsequent linked service should reference a Key Vault secret by name; retrofitting this after secrets are already scattered across linked service JSON is real work that gets skipped under deadline pressure.
Diagnostic settings to Log Analytics. Configure this before you need it, the 45 day default retention means the gap is invisible until an auditor or an incident review asks for something older, at which point it's unrecoverable. This is the difference between "we have an audit trail" and "we have a promise."
Naming and folder conventions. A factory with fifty pipelines and no folder structure or naming pattern (source system, frequency, purpose) is unreadable to the next engineer and to you in six months. Decide the pattern before pipeline count grows past a dozen.
A parameterized linked service pattern. Every linked service that will ever need a different value per environment (server name, database name, storage account) should be parameterized from the start, with values supplied via factory scoped global parameters or ARM template parameters, not hardcoded and fixed later during the first environment promotion.
Alert rules on pipeline failure. Wire Azure Monitor alert rules on pipeline run failed (and ideally trigger run failed) to a real notification channel before the first production trigger goes live. A pipeline failing silently overnight, discovered only when the business notices the report didn't arrive, is the exact failure mode a nightly batch window in a wealth management shop can't absorb (L07).

See also./data engineering warehousing/ index.md, the conceptual companion for ETL/ELT theory this guide builds on top of rather than re teaching./cicd pipelines/ index.md./github actions/ index.md./environments/ index.md, the release engineering side of L08./secrets management/ index.md, Key Vault and credential handling in depth./slos and alerting/ index.md./incident response/ index.md, building the operational discipline in L09 past a single factory
concepts.md, dictionary.md, vocabulary for everything named above


Part 17. Dictionary.

Azure Data Factory, Dictionary.

Every term this guide uses, defined so you can look one up mid interview prep and instantly recover the meaning. Terms are grouped by the area of the product (or the surrounding enterprise ETL culture) they belong to, alphabetical within each group. Where a term is pure ETL theory rather than an ADF noun, see./data engineering warehousing/ index.md for the deeper conceptual treatment, this file defines the word, not the theory behind it.

Core object model.

Activity.

A single processing step inside a pipeline, one Copy, one Lookup, one Stored Procedure call. Activities fall into three documented classes: data movement (Copy), data transformation (Data Flow, Databricks Notebook, Stored Procedure), and control flow (ForEach, If Condition, Execute Pipeline). The mistake: treating "activity" as a synonym for "pipeline", a pipeline is the container, the activity is the thing that actually runs. See L01.

Dataset.

A named pointer to a specific piece of data, a table, a file, a folder, built on top of a linked service. The dataset says which table or file; the linked service says where the server is and how to log in. The mistake: over parameterizing one giant reusable dataset when two clear, differently named datasets would read better in code review. See L01.

Factory.

The top level Azure resource that contains everything else, pipelines, datasets, linked services, triggers. It is also, critically, the unit of deployment: there is no way to ship "just this one pipeline" to production independent of the rest of the factory. See L08.

Linked Service.

Connection information to an external system, server name, database, authentication, conceptually a saved connection string with a name. It answers "where and how do I connect," while a dataset answers "which specific thing at that connection." The mistake: creating a new linked service per table instead of one linked service per database plus many datasets. See L01.

Pipeline.

A logical grouping of activities that together accomplish one task, "load positions," "refresh client master." The orchestration unit you trigger, monitor, and version. See L01.

Pipeline JSON.

The underlying document the portal designer is a front end for. Once a factory is Git connected, this JSON, not the canvas, is the real reviewable artifact in a pull request. The mistake: reviewing a PR by clicking through the portal designer instead of reading the diff, missing a subtle parameter change buried in JSON.

Integration runtimes & connectivity.

Azure Integration Runtime (Azure IR).

The fully managed, serverless compute ADF provides by default for cloud to cloud data movement, activity dispatch, and Data Flow execution. No infrastructure to install or patch, the right choice whenever nothing on prem is involved. See L02.

Azure SSIS Integration Runtime (Azure SSIS IR).

Dedicated managed compute that hosts the SSIS runtime in Azure so existing SSIS packages can run largely unmodified, the lift and shift path for inherited estates. Still supported in 2026 with no announced retirement date, but receiving no significant new functional investment: the defensible phrase is "supported, not strategic." The mistake: confusing this with Azure Database Migration Service (classic), an unrelated service retiring March 15, 2026. See L02.

High Availability (IR).

Running a self hosted IR with 2 or more registered nodes so credentials and configuration stay synced across nodes and a node failure doesn't stop the pipeline. A side effect, not just insurance: a Copy activity can fan out across nodes past a single node's concurrency ceiling. See L02.

Integration Runtime (IR).

The compute infrastructure ADF actually uses to move data, dispatch activities, and execute Data Flows, the answer to "what machine is doing this work." Three types exist: Azure IR, Self Hosted IR, Azure SSIS IR. The mistake: assuming ADF itself is the compute; ADF is the orchestrator, the IR is the engine. See L02.

Self Hosted Integration Runtime (SHIR).

A Windows service installed on prem or on a VM so ADF can reach data sitting behind a corporate firewall, on prem SQL Server, a file share, anything not internet addressable. Makes outbound only connections; no inbound firewall holes are needed. Registerable as a cluster of up to 4 nodes. The mistake: assuming SHIR needs an inbound port opened, it doesn't, and saying so out loud is a credibility signal with a network team. See L02.

SHIR Node.

A single installed instance of the self hosted IR software, registered to a logical SHIR. Multiple nodes registered together form a cluster for HA and scale out. See L02.

Copy & movement.

Binary Copy.

Copying a file byte for byte with no format aware parsing, used for images, PDFs, or any payload where ADF shouldn't try to interpret rows and columns. Contrast with tabular copy. See L03.

Bulk Load (PolyBase / COPY INTO).

A high throughput load path into SQL family sinks like Synapse SQL that ingests staged files directly rather than issuing row by row INSERT statements. The reason staged copy exists: land the data in blob first, then bulk load it, instead of drip feeding batched inserts. See L03.

Copy Activity.

The single most used activity in ADF once you get past demos, moves data from a source connector to a sink connector, with mapping, fault tolerance, and throughput settings all configurable per copy. Nearly every real pipeline has at least one. See L03.

Data Integration Units (DIUs).

A throughput knob for Copy activities, more DIUs means more parallel compute capacity on the movement side. The trap: throwing more DIUs at a slow copy when the actual bottleneck is the source server's ability to hand you rows, in which case extra DIUs buy nothing. See L03.

Explicit Mapping.

Manually specifying which source column maps to which sink column, overriding implicit name based mapping. Necessary whenever names differ or a type needs to be forced deliberately rather than inferred. See L03.

Fault Tolerance (Copy).

Copy activity settings that decide whether a row that fails to convert or insert is skipped and logged or fails the whole activity. A business decision, not a technical default: acceptable to skip a bad row in a marketing feed, unacceptable in a positions file that must reconcile to the penny. See L03.

Implicit Mapping.

Column by column mapping inferred automatically by matching source and sink column names. Convenient, but silent about type mismatches, see type mapping hazard. See L03.

Parallelism (Copy).

Running multiple partitions or files of a single copy concurrently to increase throughput. Like DIUs, only helps if the source and sink can actually sustain more concurrent load, otherwise it just adds contention. See L03.

Staged Copy.

Landing data in an interim blob (or ADLS) location as a stepping stone before it reaches its final sink, specifically to unlock a bulk load path into SQL family destinations. Not staging in the data warehouse layer sense, a movement mechanic. See L03.

Tabular Copy.

Copying data with ADF understanding it as rows and columns, enabling column mapping, type conversion, and schema aware behavior. Contrast with binary copy. See L03.

Type Mapping Hazard.

The failure mode where a source's high precision decimal silently degrades into a float (or a similar lossy conversion) on the sink side with no error raised, ADF completes "successfully" while quietly corrupting data. In a financial shop this is a reportable defect, not a shrug worthy quirk. See L03.

Control flow & expressions.

@activity Function.

Expression syntax that reaches into a prior activity's output within the same pipeline run, e.g. The main way a Lookup's result flows into a later step. See L04.

@concat Function.

Expression function that joins strings together, e.g., common for building dynamic file paths or names. See L04.

@pipeline Function.

Expression syntax that reads a pipeline's own metadata and parameters at runtime, e.g. or. See L04.

@variables Function.

Expression syntax that reads the current value of a pipeline variable, e.g. Paired with the Set Variable activity, which is the only way to change it mid run. See L04.

@ Interpolation.

Syntax for embedding an expression inside a larger string literal, e.g. Distinct from a bare which evaluates the whole field. See L04.

Control Table.

A SQL table with one row per unit of work, one row per source table to load, say, that a metadata driven pipeline reads via Lookup and iterates via ForEach. Onboarding a new table becomes an INSERT into this table instead of a new pipeline and a pull request. See L04.

Execute Pipeline (activity).

A control activity that invokes another pipeline, optionally passing parameters, as a child call, the mechanism that lets a parent pipeline drive many parameterized child pipelines. See L04.

ForEach (activity).

A control activity that iterates over a collection, typically the rows returned by a Lookup, running its inner activities once per item. Parallel by default with a configurable batch count. See L04.

ForEach Parallelism Trap.

Running a ForEach's iterations concurrently by default, which is fine when the target can absorb it and disastrous when twenty concurrent copies all hit one on prem SQL Server through a single SHIR, slower and less predictable than running them one at a time. Parallelism here is really a resource allocation decision about the source, not a free performance lever. See L04.

If Condition (activity).

A control activity that branches pipeline execution based on a boolean expression, the closest thing ADF has to an if/else statement. See L04.

Lookup (activity).

A control activity that runs a query (or reads a file) and returns its result set into the pipeline's expression context, most often used to read a control table's rows or fetch a single watermark value. See L04.

Metadata Driven Pipeline.

A pattern where one generic pipeline plus a control table replaces dozens of near identical hand built pipelines, fifty tables to load become one pipeline and fifty config rows. The payoff: onboarding table fifty one is a data change, not a code change. See L04.

Parameter.

A value set when a pipeline is invoked and fixed for the duration of that run, immutable during execution, unlike a variable. Used to make one pipeline definition serve many callers. See L04.

Switch (activity).

A control activity that branches on multiple discrete values of an expression, like a switch statement, cleaner than a chain of nested If Conditions when there are more than two branches. See L04.

Until (activity).

A control activity that loops its inner activities until a condition becomes true, used for polling patterns, e.g. waiting for an external job to finish. See L04.

Variable.

A pipeline scoped value that can change during a run via the Set Variable activity, unlike a parameter, which is fixed once the run starts. See L04.

Web / Webhook (activity).

Control activities that call an external HTTP endpoint, Web calls out and waits for a synchronous response; Webhook calls out and waits for the callee to call back, useful for long running external processes. See L04.

Transformation.

Azure Function (activity).

An activity that invokes a small, bespoke piece of custom code, a vendor API call, a file decryption step, without standing up a whole notebook or cluster for it. The right tool for logic too small and too custom for a data flow. See L05.

Databricks / Synapse Notebook (activity).

An activity that runs a Databricks or Synapse Spark notebook as a pipeline step, the right choice for genuine Spark scale transformation or non relational data, as opposed to routine relational MERGE logic that a stored procedure handles fine. See L05.

Mapping Data Flow.

ADF's no code visual transformation surface, joins, aggregates, derived columns, pivots, surrogate keys, authored visually but executed as a pipeline activity on scaled out, ADF managed Apache Spark clusters that ADF provisions and tears down per TTL settings. Billed by vCore hour on the underlying cluster, with a real cost floor (roughly an 8 vCore minimum) that makes even a trivial flow non free. Cross reference./data engineering warehousing/ index.md for transform design theory this guide doesn't re teach. See L05.

Stored Procedure Activity.

An activity that calls a SQL stored procedure, the backbone of the copy to staging then MERGE pattern that most enterprise SQL Server shops actually run: readable by DBAs, testable outside ADF, running on compute the org already owns, and typically an order of magnitude cheaper than a data flow. See L05.

Time To Live (TTL).

A setting on a Mapping Data Flow's Spark cluster controlling how long it stays "warm" and reusable after a run finishes, trading idle billing time for avoiding a cold start warm up on the next run. See L05.

Wrangling Data Flow.

A Power Query based data prep surface inside ADF, still present in current docs with uncertain future investment, not confirmed deprecated, but not where active platform energy is going either. Don't call it dead; don't call it thriving. See L05.

Incremental & CDC.

Backfill.

A deliberate re run of a pipeline over a historical date range, using the same parameterized, idempotent logic as the regular run, just pointed at old windows instead of "now." A backfill that isn't idempotent risks double counting on re run. See L06.

CDC Factory Resource.

ADF's dedicated top level "Change Data Capture" artifact, a factory level resource alongside pipelines and datasets, not an activity inside a pipeline. Configured through a guided source becomes (optional transform) becomes destination experience with no pipeline authoring required. It is the one ADF construct that runs continuously rather than in discrete triggered batch runs, with a configurable latency for how often it looks for changes; while actively processing, only a small General Purpose data flow compute footprint is billed. Do not conflate this with SQL Change Tracking/CDC on a source database, that's an input mechanism this resource can consume, not the same thing. See L06.

High Water Mark.

Synonym for watermark, the highest value of an ordering column (usually a timestamp or an ever increasing key) successfully loaded so far, used to decide where the next incremental load starts. See L06.

Idempotency.

The property that re running a load with the same inputs produces the same end state rather than duplicating or corrupting data, usually achieved via MERGE/upsert on a business key. Idempotency is what makes rerun from failure and backfill safe operations rather than reconciliation landmines. See L06 and L09.

Incremental Loading.

Loading only the rows that changed since the last successful run, instead of reloading an entire source every time, the standard pattern for any table too large or too slow to fully refresh nightly. The ADF wiring (watermark, Lookup, Copy, MERGE) is covered in L06; the underlying theory is in./data engineering warehousing/ index.md.

Last Modified Filtering.

Using a file's last modified timestamp (rather than a database column) to decide which files are new since the last run, the file source equivalent of a watermark. See L06.

Late Arriving Data.

A record that shows up in the source after the window that logically should have included it has already been processed, e.g., a transaction back dated to yesterday but written to the source today. Handled by a lookback overlap window rather than assuming every load window is perfectly clean. See L06.

Lookback Overlap.

Deliberately re scanning a small trailing window of already processed time on every incremental run, to catch late arriving or out of order data, relies on idempotent MERGE to avoid duplicating what was already loaded. See L06.

Out of Order Data.

Records that arrive or are written to the source in a different sequence than the business event actually happened, complicating any watermark scheme that assumes strict chronological arrival. See L06.

SQL Change Tracking / SQL CDC.

SQL Server's own native mechanisms for recording which rows changed (and, for CDC, what the change was) at the source database level. These feed into a Copy, Data Flow, or the ADF CDC Factory Resource as an input, and matter because a plain ModifiedDate watermark cannot see deletes, while Change Tracking/CDC can. See L06.

Upsert / MERGE.

A single operation that inserts a row if it doesn't exist and updates it if it does, keyed on a business key, the mechanism that actually makes incremental loading idempotent. Nearly always implemented via a SQL MERGE statement in the stored procedure step of a copy to staging pattern. See L05 and L06.

Watermark.

A control table value recording the last loaded point in a source, typically a max timestamp or an ever increasing key, captured at the start of a run rather than at "now" so rows written mid run aren't skipped. The single most important correctness detail in incremental loading, get the capture timing wrong and rows silently vanish forever. See L06.

Triggers & scheduling.

Batch Window.

The business defined span of time in which the nightly load must run, e.g., "custodian files land at 11pm, reports must be out by 6am, source OLTP must be left alone by 5am." Every tuning and parallelism decision in an enterprise ADF estate is really a batch window capacity question in disguise. See L07.

Concurrency Limit (Pipeline).

A setting capping how many instances of a pipeline can run at once, the guardrail that prevents an overlapping run from double loading a table when a previous run overruns its window. See L07.

Event Based Trigger.

A trigger that fires off an external event, a blob created or deleted, delivered via Event Grid, or a custom event, rather than a fixed clock time. Natural fit for file drop driven ingestion. See L07.

Overrun.

A pipeline run that is still executing when its next scheduled or windowed run is supposed to start, the scenario that pipeline concurrency limits and activity timeouts exist to police, because an unhandled overrun risks a double load and a reconciliation break. See L07.

Schedule Trigger.

The simplest trigger type, fires at a wall clock recurrence (every night at 1am) and forgets; it has no memory of whether the run it kicked off actually succeeded. Contrast with a tumbling window trigger. See L07.

Self Dependency Chain.

A tumbling window trigger configured to depend on its own prior window, "the 2:00 window waits for the 1:00 window to succeed", giving a DAG across time without needing one giant monolithic pipeline. See L07.

Tumbling Window Trigger.

A trigger that owns a fixed size, non overlapping, contiguous slice of time, tracks whether that specific window succeeded, and can automatically backfill from a past start date. Unlike a schedule trigger, re running one specific window is a first class, targeted operation. Can depend on up to 5 other triggers, including itself. See L07.

CI/CD & environments.

adf publish Branch.

The branch (default name, configurable) that receives ARM templates when someone clicks "Publish" in a Git connected factory, the classic mechanism, still present and still the default, though the currently recommended pattern generates ARM templates directly from the collaboration branch via ADFUtilities instead of relying on a manual Publish click. See L08.

ADFUtilities (@microsoft/azure data factory utilities).

An npm package used inside a build pipeline to validate a factory's resources and generate ARM templates directly from the collaboration branch as a build artifact, the currently recommended replacement for manually clicking Publish and pointing a release pipeline at adf publish. Knowing both the classic and current path is the differentiator in an interview. See L08.

Collaboration Branch.

The shared branch (commonly main) that a Git connected factory treats as the source of truth for its current state, feature branches merge into it before anything is deployed. See L08.

Factory as Deployment Unit.

The structural constraint that a whole ADF factory, not an individual pipeline, is the smallest thing you can deploy, meaning a teammate's unfinished work on the collaboration branch ships alongside your unrelated fix unless factories are deliberately split along ownership or lifecycle boundaries. See L08.

Global Parameter.

A factory scoped parameter usable across every pipeline in that factory without being individually passed down, a feature ADF has that Synapse Pipelines currently lacks. See L08 and L10.

Key Vault Linked Service.

A linked service pointing at Azure Key Vault so a pipeline resolves a secret (a connection string, an API key) at runtime by reference rather than storing it in plaintext, so ARM templates ship a secret's name, never its value. See L08. Cross reference./secrets management/ index.md.

Workload Identity Federation.

A way for a deployment pipeline to authenticate to Azure using a user assigned managed identity trusted via federation, rather than a stored client secret, the currently preferred credential model over embedding secrets in a release pipeline. See L08.

Monitoring & operations.

Activity Dependency Condition.

The logic (Success, Failure, Completion, Skipped) that decides whether the next activity in a chain runs, based on how the previous one ended, a small conditional logic language layered on top of the pipeline graph. See L09.

Activity Run.

The execution record of one specific activity within one specific pipeline run, the level of granularity you drill into from a pipeline run to see exactly which step failed and why. See L09.

Diagnostic Settings.

The factory level configuration that routes logs and metrics to a Log Analytics workspace, storage account, or Event Hub. Without this, you only get Azure Monitor's automatic basic health signals, anything resembling real querying or audit grade history requires diagnostic settings to be turned on deliberately. See L09.

Honest Failure Branch Pattern.

Designing a pipeline so that a Failure branch which successfully logs an error does NOT cause the overall pipeline to report SUCCESS, requires an explicit fail step after the logging activity, because ADF's default behavior (a successful "log the error" activity satisfying the Failure condition) will otherwise mask the underlying failure from anyone watching pipeline level status. See L09.

KQL (Kusto Query Language).

The query language used against a Log Analytics workspace to analyze ADF logs/metrics across factories once diagnostic settings are routing data there, the tool for questions Azure Monitor's out of the box view can't answer. See L09.

Pipeline Run.

The execution record of one full invocation of a pipeline, containing the activity runs beneath it, the top level unit you see in the Monitor tab. See L09.

Reconciliation Surface.

A self built status view, per table row counts, durations measured against the batch window, that gives a non technical operations owner something they can trust and act on at 2am, rather than forcing them to read raw ADF pipeline run logs. See L09.

Rerun From Failed Activity.

An ADF feature that resumes a failed pipeline run starting at the activity that failed rather than from the beginning, only safe to use when every activity involved is idempotent, because it re executes on top of whatever partial state the failed run already left behind. See L06 and L09.

Retention (Run History).

ADF's own retained run history/monitoring data defaults to roughly 45 days, nowhere near long enough to serve as an audit trail for a regulated firm, which is why diagnostic settings routing to Log Analytics (or another sink) plus a self written audit schema are treated as mandatory, not optional. See L09 and L10.

Adjacent products & migration.

Airflow.

A Python native, code first orchestration tool commonly reached for when orchestration logic is genuinely complex or the team is Python first, a different tool for a different team shape than ADF's low code, connector heavy design. See L10.

Cutover.

The point at which a migrated or newly built pipeline becomes the system of record, replacing whatever ran before it, the final step of both an incremental loading backfill project and an SSIS to ADF (or ADF to Fabric) migration methodology. See L10.

Databricks Workflows.

Databricks' own native orchestration layer, the natural choice for a shop that's already deeply Spark centric and doesn't want a separate orchestrator on top. See L10.

dbt (data build tool).

An in warehouse SQL transformation tool with built in lineage and testing, commonly paired with ADF: ADF moves the data in, dbt transforms it once it's landed. Covered in depth in./data engineering warehousing/ index.md; this guide only notes where it fits alongside ADF. See L10.

Microsoft Fabric Data Factory.

The SaaS native next generation of Microsoft's data integration story, running on Fabric capacity units rather than ADF's pay per activity/ARM model. Where Microsoft's active engineering investment is currently going, new connectors, Dataflow Gen2, Copilot integration land here first. Not a replacement that forces ADF off; a strategic pull toward net new work. See L10.

Supported, Not Strategic.

The defensible framing for ADF's current status: it remains a supported, billable, generally available product with no announced retirement date, but Microsoft's engineering investment has clearly shifted toward Fabric Data Factory. Never assert a specific EOL date for ADF or Azure SSIS IR, none has been published. See L02 and L10.

Synapse Pipelines.

ADF's pipeline engine embedded inside an Azure Synapse Analytics workspace, the same underlying orchestration engine, same activity types, same designer, same Data Flow expression language as ADF, differing in packaging, pricing, and a few feature parity gaps (no global parameters, fewer linked service connector types). Not a separate orchestration model, this confusion is one of the most common (and most easily corrected) gaps in this space. See L10.

Enterprise ETL vocabulary.

Backfill.

See the entry under Incremental & CDC, a deliberate historical re run using the same idempotent logic as the regular load.

Batch Window.

See the entry under Triggers & Scheduling, the business committed span of time the nightly load must complete inside.

Break (Reconciliation Break).

A discrepancy discovered during reconciliation, a total that doesn't tie out, a row count that's off, that must be investigated and resolved before downstream reports (or a regulator) can be trusted. A double load from an overlapping trigger run is a classic cause. See L07 and L10.

Cutover.

See the entry under Adjacent Products & Migration, the point a new system becomes the system of record.

Idempotency.

See the entry under Incremental & CDC, re running produces the same end state rather than duplicating data.

Landing Zone.

The raw, as received storage area a source file or extract lands in before any transformation touches it, deliberately kept as close to the source's native shape as possible, partly so a reconciliation can always tie back to something untouched. See L06.

Lineage.

The traceable path data took from its original source through every transformation to its final resting place, what an auditor asks for when they want to know where a number on a report actually came from. A driving requirement in a regulated wealth management shop, and a reason ADF's default 45 day retention isn't sufficient on its own. See L09 and L10. Cross reference./data privacy pii lifecycle/ index.md.

Replay.

Re executing a previously run window or batch with the same inputs, the general term backfill and rerun from failed activity are both specific instances of, always predicated on idempotent downstream logic. See L06.

Slowly Changing Dimension (SCD).

A dimension table whose attributes change over time (a customer's address, an account's risk tier) and a documented family of strategies (overwrite, versioned rows, etc.) for handling that change. Theory lives in./data engineering warehousing/ index.md; this guide only notes that a stored procedure MERGE step is the typical place SCD logic gets implemented in an ADF pipeline. See L05.

Staging.

An intermediate landing table or location data passes through before its final MERGE into a target, distinct from staged copy (a movement mechanic) though the two often physically overlap. Staging exists so a MERGE can compare incoming rows to existing target rows without touching the target table until the comparison is done. See L05 and L06.

Tie Out.

The act of confirming a loaded total (row count, dollar sum) matches its source of truth counterpart, e.g., confirming the sum of a loaded positions file matches the custodian's own reported total. A tie out check that can fail a pipeline is standard practice in a regulated financial shop, not a nice to have. See L10.

Upsert / MERGE.

See the entry under Incremental & CDC, insert if new, update if existing, keyed on a business key.

Watermark / High Water Mark.

See the entry under Incremental & CDC, the recorded high point of what's already been loaded from a source.
