# Azure Data Factory — Dictionary

Every term this guide uses, defined so you can look one up mid-interview-prep and instantly recover the meaning. Terms are grouped by the area of the product (or the surrounding enterprise-ETL culture) they belong to, alphabetical within each group. Where a term is pure ETL theory rather than an ADF noun, see [../data-engineering-warehousing/_index.md](../data-engineering-warehousing/_index.md) for the deeper conceptual treatment — this file defines the word, not the theory behind it.

## Core object model

### Activity
A single processing step inside a pipeline — one Copy, one Lookup, one Stored Procedure call. Activities fall into three documented classes: data movement (Copy), data transformation (Data Flow, Databricks Notebook, Stored Procedure), and control flow (ForEach, If Condition, Execute Pipeline). The mistake: treating "activity" as a synonym for "pipeline" — a pipeline is the container, the activity is the thing that actually runs. See [L01](./lessons/L01-what-adf-is-object-model.md).

### Dataset
A named pointer to a specific piece of data — a table, a file, a folder — built on top of a linked service. The dataset says *which* table or file; the linked service says *where the server is and how to log in*. The mistake: over-parameterizing one giant reusable dataset when two clear, differently-named datasets would read better in code review. See [L01](./lessons/L01-what-adf-is-object-model.md).

### Factory
The top-level Azure resource that contains everything else — pipelines, datasets, linked services, triggers. It is also, critically, the unit of deployment: there is no way to ship "just this one pipeline" to production independent of the rest of the factory. See [L08](./lessons/L08-cicd-and-environments.md).

### Linked Service
Connection information to an external system — server name, database, authentication — conceptually a saved connection string with a name. It answers "where and how do I connect," while a dataset answers "which specific thing at that connection." The mistake: creating a new linked service per table instead of one linked service per database plus many datasets. See [L01](./lessons/L01-what-adf-is-object-model.md).

### Pipeline
A logical grouping of activities that together accomplish one task — "load positions," "refresh client master." The orchestration unit you trigger, monitor, and version. See [L01](./lessons/L01-what-adf-is-object-model.md).

### Pipeline JSON
The underlying document the portal designer is a front end for. Once a factory is Git-connected, this JSON — not the canvas — is the real reviewable artifact in a pull request. The mistake: reviewing a PR by clicking through the portal designer instead of reading the diff, missing a subtle parameter change buried in JSON.

## Integration runtimes & connectivity

### Azure Integration Runtime (Azure IR)
The fully managed, serverless compute ADF provides by default for cloud-to-cloud data movement, activity dispatch, and Data Flow execution. No infrastructure to install or patch — the right choice whenever nothing on-prem is involved. See [L02](./lessons/L02-integration-runtimes.md).

### Azure-SSIS Integration Runtime (Azure-SSIS IR)
Dedicated managed compute that hosts the SSIS runtime in Azure so existing SSIS packages can run largely unmodified — the lift-and-shift path for inherited estates. Still supported in 2026 with no announced retirement date, but receiving no significant new functional investment: the defensible phrase is "supported, not strategic." The mistake: confusing this with Azure Database Migration Service (classic), an unrelated service retiring March 15, 2026. See [L02](./lessons/L02-integration-runtimes.md).

### High Availability (IR)
Running a self-hosted IR with 2 or more registered nodes so credentials and configuration stay synced across nodes and a node failure doesn't stop the pipeline. A side effect, not just insurance: a Copy activity can fan out across nodes past a single node's concurrency ceiling. See [L02](./lessons/L02-integration-runtimes.md).

### Integration Runtime (IR)
The compute infrastructure ADF actually uses to move data, dispatch activities, and execute Data Flows — the answer to "what machine is doing this work." Three types exist: Azure IR, Self-Hosted IR, Azure-SSIS IR. The mistake: assuming ADF itself is the compute; ADF is the orchestrator, the IR is the engine. See [L02](./lessons/L02-integration-runtimes.md).

### Self-Hosted Integration Runtime (SHIR)
A Windows service installed on-prem or on a VM so ADF can reach data sitting behind a corporate firewall — on-prem SQL Server, a file share, anything not internet-addressable. Makes outbound-only connections; no inbound firewall holes are needed. Registerable as a cluster of up to 4 nodes. The mistake: assuming SHIR needs an inbound port opened — it doesn't, and saying so out loud is a credibility signal with a network team. See [L02](./lessons/L02-integration-runtimes.md).

### SHIR Node
A single installed instance of the self-hosted IR software, registered to a logical SHIR. Multiple nodes registered together form a cluster for HA and scale-out. See [L02](./lessons/L02-integration-runtimes.md).

## Copy & movement

### Binary Copy
Copying a file byte-for-byte with no format-aware parsing — used for images, PDFs, or any payload where ADF shouldn't try to interpret rows and columns. Contrast with tabular copy. See [L03](./lessons/L03-copy-activity.md).

### Bulk Load (PolyBase / COPY INTO)
A high-throughput load path into SQL-family sinks like Synapse SQL that ingests staged files directly rather than issuing row-by-row INSERT statements. The reason staged copy exists: land the data in blob first, then bulk-load it, instead of drip-feeding batched inserts. See [L03](./lessons/L03-copy-activity.md).

### Copy Activity
The single most-used activity in ADF once you get past demos — moves data from a source connector to a sink connector, with mapping, fault tolerance, and throughput settings all configurable per copy. Nearly every real pipeline has at least one. See [L03](./lessons/L03-copy-activity.md).

### Data Integration Units (DIUs)
A throughput knob for Copy activities — more DIUs means more parallel compute capacity on the movement side. The trap: throwing more DIUs at a slow copy when the actual bottleneck is the source server's ability to hand you rows, in which case extra DIUs buy nothing. See [L03](./lessons/L03-copy-activity.md).

### Explicit Mapping
Manually specifying which source column maps to which sink column, overriding implicit name-based mapping. Necessary whenever names differ or a type needs to be forced deliberately rather than inferred. See [L03](./lessons/L03-copy-activity.md).

### Fault Tolerance (Copy)
Copy activity settings that decide whether a row that fails to convert or insert is skipped-and-logged or fails the whole activity. A business decision, not a technical default: acceptable to skip a bad row in a marketing feed, unacceptable in a positions file that must reconcile to the penny. See [L03](./lessons/L03-copy-activity.md).

### Implicit Mapping
Column-by-column mapping inferred automatically by matching source and sink column names. Convenient, but silent about type mismatches — see type-mapping hazard. See [L03](./lessons/L03-copy-activity.md).

### Parallelism (Copy)
Running multiple partitions or files of a single copy concurrently to increase throughput. Like DIUs, only helps if the source and sink can actually sustain more concurrent load — otherwise it just adds contention. See [L03](./lessons/L03-copy-activity.md).

### Staged Copy
Landing data in an interim blob (or ADLS) location as a stepping stone before it reaches its final sink, specifically to unlock a bulk-load path into SQL-family destinations. Not staging in the data-warehouse-layer sense — a movement mechanic. See [L03](./lessons/L03-copy-activity.md).

### Tabular Copy
Copying data with ADF understanding it as rows and columns — enabling column mapping, type conversion, and schema-aware behavior. Contrast with binary copy. See [L03](./lessons/L03-copy-activity.md).

### Type-Mapping Hazard
The failure mode where a source's high-precision decimal silently degrades into a float (or a similar lossy conversion) on the sink side with no error raised — ADF completes "successfully" while quietly corrupting data. In a financial shop this is a reportable defect, not a shrug-worthy quirk. See [L03](./lessons/L03-copy-activity.md).

## Control flow & expressions

### @activity() Function
Expression syntax that reaches into a prior activity's output within the same pipeline run, e.g. `@activity('Lookup1').output.firstRow.Col`. The main way a Lookup's result flows into a later step. See [L04](./lessons/L04-control-flow-metadata-driven.md).

### @concat() Function
Expression function that joins strings together, e.g. `@concat('sale_', pipeline().parameters.Region)` — common for building dynamic file paths or names. See [L04](./lessons/L04-control-flow-metadata-driven.md).

### @pipeline() Function
Expression syntax that reads a pipeline's own metadata and parameters at runtime, e.g. `@pipeline().parameters.X` or `@pipeline().RunId`. See [L04](./lessons/L04-control-flow-metadata-driven.md).

### @variables() Function
Expression syntax that reads the current value of a pipeline variable, e.g. `@variables('Y')`. Paired with the Set Variable activity, which is the only way to change it mid-run. See [L04](./lessons/L04-control-flow-metadata-driven.md).

### @{} Interpolation
Syntax for embedding an expression inside a larger string literal, e.g. `'folder/@{pipeline().parameters.Date}/file.csv'`. Distinct from a bare `@expression` which evaluates the whole field. See [L04](./lessons/L04-control-flow-metadata-driven.md).

### Control Table
A SQL table with one row per unit of work — one row per source table to load, say — that a metadata-driven pipeline reads via Lookup and iterates via ForEach. Onboarding a new table becomes an INSERT into this table instead of a new pipeline and a pull request. See [L04](./lessons/L04-control-flow-metadata-driven.md).

### Execute Pipeline (activity)
A control activity that invokes another pipeline, optionally passing parameters, as a child call — the mechanism that lets a parent pipeline drive many parameterized child pipelines. See [L04](./lessons/L04-control-flow-metadata-driven.md).

### ForEach (activity)
A control activity that iterates over a collection — typically the rows returned by a Lookup — running its inner activities once per item. Parallel by default with a configurable batch count. See [L04](./lessons/L04-control-flow-metadata-driven.md).

### ForEach Parallelism Trap
Running a ForEach's iterations concurrently by default, which is fine when the target can absorb it and disastrous when twenty concurrent copies all hit one on-prem SQL Server through a single SHIR — slower and less predictable than running them one at a time. Parallelism here is really a resource-allocation decision about the source, not a free performance lever. See [L04](./lessons/L04-control-flow-metadata-driven.md).

### If Condition (activity)
A control activity that branches pipeline execution based on a boolean expression — the closest thing ADF has to an if/else statement. See [L04](./lessons/L04-control-flow-metadata-driven.md).

### Lookup (activity)
A control activity that runs a query (or reads a file) and returns its result set into the pipeline's expression context, most often used to read a control table's rows or fetch a single watermark value. See [L04](./lessons/L04-control-flow-metadata-driven.md).

### Metadata-Driven Pipeline
A pattern where one generic pipeline plus a control table replaces dozens of near-identical hand-built pipelines — fifty tables to load become one pipeline and fifty config rows. The payoff: onboarding table fifty-one is a data change, not a code change. See [L04](./lessons/L04-control-flow-metadata-driven.md).

### Parameter
A value set when a pipeline is invoked and fixed for the duration of that run — immutable during execution, unlike a variable. Used to make one pipeline definition serve many callers. See [L04](./lessons/L04-control-flow-metadata-driven.md).

### Switch (activity)
A control activity that branches on multiple discrete values of an expression, like a switch statement — cleaner than a chain of nested If Conditions when there are more than two branches. See [L04](./lessons/L04-control-flow-metadata-driven.md).

### Until (activity)
A control activity that loops its inner activities until a condition becomes true — used for polling patterns, e.g. waiting for an external job to finish. See [L04](./lessons/L04-control-flow-metadata-driven.md).

### Variable
A pipeline-scoped value that can change during a run via the Set Variable activity — unlike a parameter, which is fixed once the run starts. See [L04](./lessons/L04-control-flow-metadata-driven.md).

### Web / Webhook (activity)
Control activities that call an external HTTP endpoint — Web calls out and waits for a synchronous response; Webhook calls out and waits for the callee to call back, useful for long-running external processes. See [L04](./lessons/L04-control-flow-metadata-driven.md).

## Transformation

### Azure Function (activity)
An activity that invokes a small, bespoke piece of custom code — a vendor API call, a file-decryption step — without standing up a whole notebook or cluster for it. The right tool for logic too small and too custom for a data flow. See [L05](./lessons/L05-transformation-options.md).

### Databricks / Synapse Notebook (activity)
An activity that runs a Databricks or Synapse Spark notebook as a pipeline step — the right choice for genuine Spark-scale transformation or non-relational data, as opposed to routine relational MERGE logic that a stored procedure handles fine. See [L05](./lessons/L05-transformation-options.md).

### Mapping Data Flow
ADF's no-code visual transformation surface — joins, aggregates, derived columns, pivots, surrogate keys — authored visually but executed as a pipeline activity on scaled-out, ADF-managed Apache Spark clusters that ADF provisions and tears down per TTL settings. Billed by vCore-hour on the underlying cluster, with a real cost floor (roughly an 8-vCore minimum) that makes even a trivial flow non-free. Cross-reference [../data-engineering-warehousing/_index.md](../data-engineering-warehousing/_index.md) for transform-design theory this guide doesn't re-teach. See [L05](./lessons/L05-transformation-options.md).

### Stored Procedure Activity
An activity that calls a SQL stored procedure — the backbone of the copy-to-staging-then-MERGE pattern that most enterprise SQL Server shops actually run: readable by DBAs, testable outside ADF, running on compute the org already owns, and typically an order of magnitude cheaper than a data flow. See [L05](./lessons/L05-transformation-options.md).

### Time-To-Live (TTL)
A setting on a Mapping Data Flow's Spark cluster controlling how long it stays "warm" and reusable after a run finishes, trading idle billing time for avoiding a cold-start warm-up on the next run. See [L05](./lessons/L05-transformation-options.md).

### Wrangling Data Flow
A Power Query-based data-prep surface inside ADF, still present in current docs with uncertain future investment — not confirmed deprecated, but not where active platform energy is going either. Don't call it dead; don't call it thriving. See [L05](./lessons/L05-transformation-options.md).

## Incremental & CDC

### Backfill
A deliberate re-run of a pipeline over a historical date range — using the same parameterized, idempotent logic as the regular run, just pointed at old windows instead of "now." A backfill that isn't idempotent risks double-counting on re-run. See [L06](./lessons/L06-incremental-loading.md).

### CDC Factory Resource
ADF's dedicated top-level "Change Data Capture" artifact — a factory-level resource alongside pipelines and datasets, not an activity inside a pipeline. Configured through a guided source→(optional transform)→destination experience with no pipeline authoring required. It is the one ADF construct that runs continuously rather than in discrete triggered batch runs, with a configurable latency for how often it looks for changes; while actively processing, only a small General Purpose data-flow compute footprint is billed. Do not conflate this with SQL Change Tracking/CDC on a source database — that's an input mechanism this resource can consume, not the same thing. See [L06](./lessons/L06-incremental-loading.md).

### High-Water Mark
Synonym for watermark — the highest value of an ordering column (usually a timestamp or an ever-increasing key) successfully loaded so far, used to decide where the next incremental load starts. See [L06](./lessons/L06-incremental-loading.md).

### Idempotency
The property that re-running a load with the same inputs produces the same end state rather than duplicating or corrupting data — usually achieved via MERGE/upsert on a business key. Idempotency is what makes rerun-from-failure and backfill safe operations rather than reconciliation landmines. See [L06](./lessons/L06-incremental-loading.md) and [L09](./lessons/L09-monitoring-and-operations.md).

### Incremental Loading
Loading only the rows that changed since the last successful run, instead of reloading an entire source every time — the standard pattern for any table too large or too slow to fully refresh nightly. The ADF wiring (watermark, Lookup, Copy, MERGE) is covered in [L06](./lessons/L06-incremental-loading.md); the underlying theory is in [../data-engineering-warehousing/_index.md](../data-engineering-warehousing/_index.md).

### Last-Modified Filtering
Using a file's last-modified timestamp (rather than a database column) to decide which files are new since the last run — the file-source equivalent of a watermark. See [L06](./lessons/L06-incremental-loading.md).

### Late-Arriving Data
A record that shows up in the source after the window that logically should have included it has already been processed — e.g., a transaction back-dated to yesterday but written to the source today. Handled by a lookback-overlap window rather than assuming every load window is perfectly clean. See [L06](./lessons/L06-incremental-loading.md).

### Lookback Overlap
Deliberately re-scanning a small trailing window of already-processed time on every incremental run, to catch late-arriving or out-of-order data — relies on idempotent MERGE to avoid duplicating what was already loaded. See [L06](./lessons/L06-incremental-loading.md).

### Out-of-Order Data
Records that arrive or are written to the source in a different sequence than the business event actually happened, complicating any watermark scheme that assumes strict chronological arrival. See [L06](./lessons/L06-incremental-loading.md).

### SQL Change Tracking / SQL CDC
SQL Server's own native mechanisms for recording which rows changed (and, for CDC, what the change was) at the source-database level. These feed into a Copy, Data Flow, or the ADF CDC Factory Resource as an input — and matter because a plain ModifiedDate watermark cannot see deletes, while Change Tracking/CDC can. See [L06](./lessons/L06-incremental-loading.md).

### Upsert / MERGE
A single operation that inserts a row if it doesn't exist and updates it if it does, keyed on a business key — the mechanism that actually makes incremental loading idempotent. Nearly always implemented via a SQL MERGE statement in the stored-procedure step of a copy-to-staging pattern. See [L05](./lessons/L05-transformation-options.md) and [L06](./lessons/L06-incremental-loading.md).

### Watermark
A control-table value recording the last-loaded point in a source, typically a max timestamp or an ever-increasing key, captured at the start of a run rather than at "now" so rows written mid-run aren't skipped. The single most important correctness detail in incremental loading — get the capture timing wrong and rows silently vanish forever. See [L06](./lessons/L06-incremental-loading.md).

## Triggers & scheduling

### Batch Window
The business-defined span of time in which the nightly load must run — e.g., "custodian files land at 11pm, reports must be out by 6am, source OLTP must be left alone by 5am." Every tuning and parallelism decision in an enterprise ADF estate is really a batch-window capacity question in disguise. See [L07](./lessons/L07-triggers-and-scheduling.md).

### Concurrency Limit (Pipeline)
A setting capping how many instances of a pipeline can run at once — the guardrail that prevents an overlapping run from double-loading a table when a previous run overruns its window. See [L07](./lessons/L07-triggers-and-scheduling.md).

### Event-Based Trigger
A trigger that fires off an external event — a blob created or deleted, delivered via Event Grid, or a custom event — rather than a fixed clock time. Natural fit for file-drop-driven ingestion. See [L07](./lessons/L07-triggers-and-scheduling.md).

### Overrun
A pipeline run that is still executing when its next scheduled or windowed run is supposed to start — the scenario that pipeline concurrency limits and activity timeouts exist to police, because an unhandled overrun risks a double-load and a reconciliation break. See [L07](./lessons/L07-triggers-and-scheduling.md).

### Schedule Trigger
The simplest trigger type — fires at a wall-clock recurrence (every night at 1am) and forgets; it has no memory of whether the run it kicked off actually succeeded. Contrast with a tumbling window trigger. See [L07](./lessons/L07-triggers-and-scheduling.md).

### Self-Dependency Chain
A tumbling window trigger configured to depend on its own prior window — "the 2:00 window waits for the 1:00 window to succeed" — giving a DAG across time without needing one giant monolithic pipeline. See [L07](./lessons/L07-triggers-and-scheduling.md).

### Tumbling Window Trigger
A trigger that owns a fixed-size, non-overlapping, contiguous slice of time, tracks whether that specific window succeeded, and can automatically backfill from a past start date. Unlike a schedule trigger, re-running one specific window is a first-class, targeted operation. Can depend on up to 5 other triggers, including itself. See [L07](./lessons/L07-triggers-and-scheduling.md).

## CI/CD & environments

### adf_publish Branch
The branch (default name, configurable) that receives ARM templates when someone clicks "Publish" in a Git-connected factory — the classic mechanism, still present and still the default, though the currently-recommended pattern generates ARM templates directly from the collaboration branch via ADFUtilities instead of relying on a manual Publish click. See [L08](./lessons/L08-cicd-and-environments.md).

### ADFUtilities (@microsoft/azure-data-factory-utilities)
An npm package used inside a build pipeline to validate a factory's resources and generate ARM templates directly from the collaboration branch as a build artifact — the currently-recommended replacement for manually clicking Publish and pointing a release pipeline at adf_publish. Knowing both the classic and current path is the differentiator in an interview. See [L08](./lessons/L08-cicd-and-environments.md).

### Collaboration Branch
The shared branch (commonly main) that a Git-connected factory treats as the source of truth for its current state — feature branches merge into it before anything is deployed. See [L08](./lessons/L08-cicd-and-environments.md).

### Factory-as-Deployment-Unit
The structural constraint that a whole ADF factory, not an individual pipeline, is the smallest thing you can deploy — meaning a teammate's unfinished work on the collaboration branch ships alongside your unrelated fix unless factories are deliberately split along ownership or lifecycle boundaries. See [L08](./lessons/L08-cicd-and-environments.md).

### Global Parameter
A factory-scoped parameter usable across every pipeline in that factory without being individually passed down — a feature ADF has that Synapse Pipelines currently lacks. See [L08](./lessons/L08-cicd-and-environments.md) and [L10](./lessons/L10-architecture-and-judgment.md).

### Key Vault Linked Service
A linked service pointing at Azure Key Vault so a pipeline resolves a secret (a connection string, an API key) at runtime by reference rather than storing it in plaintext — so ARM templates ship a secret's name, never its value. See [L08](./lessons/L08-cicd-and-environments.md). Cross-reference [../secrets-management/_index.md](../secrets-management/_index.md).

### Workload Identity Federation
A way for a deployment pipeline to authenticate to Azure using a user-assigned managed identity trusted via federation, rather than a stored client secret — the currently-preferred credential model over embedding secrets in a release pipeline. See [L08](./lessons/L08-cicd-and-environments.md).

## Monitoring & operations

### Activity Dependency Condition
The logic (Success, Failure, Completion, Skipped) that decides whether the next activity in a chain runs, based on how the previous one ended — a small conditional-logic language layered on top of the pipeline graph. See [L09](./lessons/L09-monitoring-and-operations.md).

### Activity Run
The execution record of one specific activity within one specific pipeline run — the level of granularity you drill into from a pipeline run to see exactly which step failed and why. See [L09](./lessons/L09-monitoring-and-operations.md).

### Diagnostic Settings
The factory-level configuration that routes logs and metrics to a Log Analytics workspace, storage account, or Event Hub. Without this, you only get Azure Monitor's automatic basic health signals — anything resembling real querying or audit-grade history requires diagnostic settings to be turned on deliberately. See [L09](./lessons/L09-monitoring-and-operations.md).

### Honest-Failure-Branch Pattern
Designing a pipeline so that a Failure branch which successfully logs an error does NOT cause the overall pipeline to report SUCCESS — requires an explicit fail step after the logging activity, because ADF's default behavior (a successful "log the error" activity satisfying the Failure condition) will otherwise mask the underlying failure from anyone watching pipeline-level status. See [L09](./lessons/L09-monitoring-and-operations.md).

### KQL (Kusto Query Language)
The query language used against a Log Analytics workspace to analyze ADF logs/metrics across factories once diagnostic settings are routing data there — the tool for questions Azure Monitor's out-of-the-box view can't answer. See [L09](./lessons/L09-monitoring-and-operations.md).

### Pipeline Run
The execution record of one full invocation of a pipeline, containing the activity runs beneath it — the top-level unit you see in the Monitor tab. See [L09](./lessons/L09-monitoring-and-operations.md).

### Reconciliation Surface
A self-built status view — per-table row counts, durations measured against the batch window — that gives a non-technical operations owner something they can trust and act on at 2am, rather than forcing them to read raw ADF pipeline-run logs. See [L09](./lessons/L09-monitoring-and-operations.md).

### Rerun-From-Failed-Activity
An ADF feature that resumes a failed pipeline run starting at the activity that failed rather than from the beginning — only safe to use when every activity involved is idempotent, because it re-executes on top of whatever partial state the failed run already left behind. See [L06](./lessons/L06-incremental-loading.md) and [L09](./lessons/L09-monitoring-and-operations.md).

### Retention (Run History)
ADF's own retained run-history/monitoring data defaults to roughly 45 days — nowhere near long enough to serve as an audit trail for a regulated firm, which is why diagnostic settings routing to Log Analytics (or another sink) plus a self-written audit schema are treated as mandatory, not optional. See [L09](./lessons/L09-monitoring-and-operations.md) and [L10](./lessons/L10-architecture-and-judgment.md).

## Adjacent products & migration

### Airflow
A Python-native, code-first orchestration tool commonly reached for when orchestration logic is genuinely complex or the team is Python-first — a different tool for a different team shape than ADF's low-code, connector-heavy design. See [L10](./lessons/L10-architecture-and-judgment.md).

### Cutover
The point at which a migrated or newly built pipeline becomes the system of record, replacing whatever ran before it — the final step of both an incremental-loading backfill project and an SSIS-to-ADF (or ADF-to-Fabric) migration methodology. See [L10](./lessons/L10-architecture-and-judgment.md).

### Databricks Workflows
Databricks' own native orchestration layer, the natural choice for a shop that's already deeply Spark-centric and doesn't want a separate orchestrator on top. See [L10](./lessons/L10-architecture-and-judgment.md).

### dbt (data build tool)
An in-warehouse SQL transformation tool with built-in lineage and testing, commonly paired with ADF: ADF moves the data in, dbt transforms it once it's landed. Covered in depth in [../data-engineering-warehousing/_index.md](../data-engineering-warehousing/_index.md); this guide only notes where it fits alongside ADF. See [L10](./lessons/L10-architecture-and-judgment.md).

### Microsoft Fabric Data Factory
The SaaS-native next generation of Microsoft's data-integration story, running on Fabric capacity units rather than ADF's pay-per-activity/ARM model. Where Microsoft's active engineering investment is currently going — new connectors, Dataflow Gen2, Copilot integration land here first. Not a replacement that forces ADF off; a strategic pull toward net-new work. See [L10](./lessons/L10-architecture-and-judgment.md).

### Supported, Not Strategic
The defensible framing for ADF's current status: it remains a supported, billable, generally-available product with no announced retirement date, but Microsoft's engineering investment has clearly shifted toward Fabric Data Factory. Never assert a specific EOL date for ADF or Azure-SSIS IR — none has been published. See [L02](./lessons/L02-integration-runtimes.md) and [L10](./lessons/L10-architecture-and-judgment.md).

### Synapse Pipelines
ADF's pipeline engine embedded inside an Azure Synapse Analytics workspace — the same underlying orchestration engine, same activity types, same designer, same Data Flow expression language as ADF, differing in packaging, pricing, and a few feature-parity gaps (no global parameters, fewer linked-service connector types). Not a separate orchestration model — this confusion is one of the most common (and most easily corrected) gaps in this space. See [L10](./lessons/L10-architecture-and-judgment.md).

## Enterprise ETL vocabulary

### Backfill
See the entry under Incremental & CDC — a deliberate historical re-run using the same idempotent logic as the regular load.

### Batch Window
See the entry under Triggers & Scheduling — the business-committed span of time the nightly load must complete inside.

### Break (Reconciliation Break)
A discrepancy discovered during reconciliation — a total that doesn't tie out, a row count that's off — that must be investigated and resolved before downstream reports (or a regulator) can be trusted. A double-load from an overlapping trigger run is a classic cause. See [L07](./lessons/L07-triggers-and-scheduling.md) and [L10](./lessons/L10-architecture-and-judgment.md).

### Cutover
See the entry under Adjacent Products & Migration — the point a new system becomes the system of record.

### Idempotency
See the entry under Incremental & CDC — re-running produces the same end state rather than duplicating data.

### Landing Zone
The raw, as-received storage area a source file or extract lands in before any transformation touches it — deliberately kept as close to the source's native shape as possible, partly so a reconciliation can always tie back to something untouched. See [L06](./lessons/L06-incremental-loading.md).

### Lineage
The traceable path data took from its original source through every transformation to its final resting place — what an auditor asks for when they want to know where a number on a report actually came from. A driving requirement in a regulated wealth-management shop, and a reason ADF's default 45-day retention isn't sufficient on its own. See [L09](./lessons/L09-monitoring-and-operations.md) and [L10](./lessons/L10-architecture-and-judgment.md). Cross-reference [../data-privacy-pii-lifecycle/_index.md](../data-privacy-pii-lifecycle/_index.md).

### Replay
Re-executing a previously run window or batch with the same inputs — the general term backfill and rerun-from-failed-activity are both specific instances of, always predicated on idempotent downstream logic. See [L06](./lessons/L06-incremental-loading.md).

### Slowly Changing Dimension (SCD)
A dimension table whose attributes change over time (a customer's address, an account's risk tier) and a documented family of strategies (overwrite, versioned rows, etc.) for handling that change. Theory lives in [../data-engineering-warehousing/_index.md](../data-engineering-warehousing/_index.md); this guide only notes that a stored-procedure MERGE step is the typical place SCD logic gets implemented in an ADF pipeline. See [L05](./lessons/L05-transformation-options.md).

### Staging
An intermediate landing table or location data passes through before its final MERGE into a target — distinct from staged copy (a movement mechanic) though the two often physically overlap. Staging exists so a MERGE can compare incoming rows to existing target rows without touching the target table until the comparison is done. See [L05](./lessons/L05-transformation-options.md) and [L06](./lessons/L06-incremental-loading.md).

### Tie-Out
The act of confirming a loaded total (row count, dollar sum) matches its source-of-truth counterpart — e.g., confirming the sum of a loaded positions file matches the custodian's own reported total. A tie-out check that can fail a pipeline is standard practice in a regulated financial shop, not a nice-to-have. See [L10](./lessons/L10-architecture-and-judgment.md).

### Upsert / MERGE
See the entry under Incremental & CDC — insert-if-new, update-if-existing, keyed on a business key.

### Watermark / High-Water Mark
See the entry under Incremental & CDC — the recorded high point of what's already been loaded from a source.
