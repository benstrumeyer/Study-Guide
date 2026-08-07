# ADF Tools — The Instrument Panel

This is what you actually reach for once you're past the concept slides: the authoring surface, the places you look when a load fails at 6am, and the once-only setup that keeps you out of trouble later. Pair this with [concepts.md](./concepts.md) for the vocabulary and [../data-engineering-warehousing/_index.md](../data-engineering-warehousing/_index.md) for the ETL theory this guide doesn't re-teach.

## Toolbox at a glance

| Tool | What it's for | When it's the right reach | When it isn't |
|---|---|---|---|
| ADF Studio authoring canvas | Build/edit pipelines, datasets, linked services, data flows visually | Designing or modifying orchestration logic | Diagnosing a runtime failure — go to Monitor instead |
| Debug mode | Run a pipeline against live connections without deploying/triggering | Iterating on activity settings, checking a Lookup output shape | Confirming production timing/scale — debug runs aren't billed or scheduled the same way |
| Monitor blade | See pipeline/activity/trigger run history, status, duration, inputs/outputs | First stop when something failed or is running long | Anything older than ~45 days — that's gone unless you've routed to Log Analytics ([L09](./lessons/L09-monitoring-and-operations.md)) |
| Pipeline JSON + git | The real, reviewable artifact once the factory is Git-connected | Code review, diffing what changed, understanding exact activity config | Quick visual edits — round-trip through the designer instead |
| ARM template export/deploy | Move factory resources between environments | Manual one-off promotion, understanding what a release pipeline actually deploys | Routine CI/CD — that should be automated ([L08](./lessons/L08-cicd-and-environments.md)) |
| Self-hosted IR configuration manager | Register/monitor the on-prem Windows service that reaches behind the firewall | Setting up or troubleshooting on-prem connectivity, checking node health | Anything cloud-to-cloud — that's Azure IR, no SHIR involved |
| Azure Storage Explorer | Browse/inspect blob or ADLS containers directly | Confirming a staged file actually landed, checking file counts/sizes/timestamps | Querying structured data — that's SSMS/ADS territory |
| SSMS / Azure Data Studio | Query source and sink SQL databases directly | Verifying row counts, checking a control table, running the stored proc a pipeline calls, in isolation | Anything about ADF's own orchestration state |
| Log Analytics + KQL | Query pipeline/activity/trigger telemetry beyond the 45-day window | Cross-factory analysis, building an alert rule, an auditor asking "prove this ran" | Quick single-run debugging — Monitor blade is faster for that |
| Azure Key Vault | Hold linked-service secrets (connection strings, passwords, keys) | Every linked service that needs a credential | Non-secret config — those are ordinary parameters |
| Data Flow debug cluster | Warm Spark cluster for interactively testing a Mapping Data Flow | Building/testing data flow transformation logic | Letting it sit idle — it bills while warm, and forgetting to turn it off is a classic cost leak ([L05](./lessons/L05-transformation-options.md)) |
| Copy Data wizard | Guided UI to stand up a single Copy activity + its dataset/linked-service scaffolding | First-time connector setup, quick one-off copy | Building the metadata-driven pattern — that needs manual pipeline authoring ([L04](./lessons/L04-control-flow-metadata-driven.md)) |
| SSIS tooling (SSDT / SSMS catalog) | Author/inspect SSIS packages and the SSISDB catalog | Working an inherited SSIS estate lifted onto Azure-SSIS IR | Native ADF pipeline work — wrong toolchain entirely |
| Azure DevOps / GitHub Actions | Run the build + release pipeline that validates and deploys the factory | The actual CI/CD execution layer | Authoring pipeline logic — that still happens in ADF Studio |

## The core tools, deeply

### ADF Studio authoring canvas

The drag-and-drop designer: factory resources tree on the left (pipelines, datasets, data flows, linked services, the CDC resource type), a canvas in the middle, an activity/data-flow toolbox on the right, and a properties pane underneath whatever's selected. Every visual edit is writing JSON behind the scenes — the canvas is a front end over the object model from [L01](./lessons/L01-what-adf-is-object-model.md).

**Power move**: use the canvas's "code" view (the `{ }` icon on most activity panes and the pipeline itself) to read or hand-edit the raw JSON directly, rather than clicking through a dozen property tabs. It's faster once you know roughly what an activity's shape looks like, and it's how you spot a copy-pasted mistake (wrong linked-service reference, a stray hardcoded value) that the visual view hides behind a friendly label.

**Blind spot**: the canvas shows you the pipeline you're editing, not the pipeline that's running in production right now, and not what happens when twenty of these run concurrently against one on-prem SQL Server. It has no opinion about the ForEach parallelism trap in [L04](./lessons/L04-control-flow-metadata-driven.md) — it will happily let you configure a batch count that saturates a single self-hosted IR node.

### Debug mode vs triggered runs

Debug mode runs the pipeline you're currently editing (unpublished changes included) against live connected systems, streaming output back into the canvas so you can inspect each activity's input/output as it finishes. Triggered runs execute the last-published version of the pipeline, kicked off by an actual trigger (schedule, tumbling window, event) or a manual trigger-now, and are what shows up in the Monitor blade as a governed, retained run.

**Power move**: use Debug with breakpoints (right-click an activity → "Debug Until") to run only the first N activities of a long pipeline — invaluable when you're iterating on activity #7 of a fifteen-activity pipeline and don't want to re-run the expensive Copy activities before it every single time.

**Blind spot**: debug runs use a debug-session integration runtime configuration and don't fully replicate production timing, concurrency, or the exact IR your triggered run will use — a debug run that completes in 30 seconds against a warm session tells you the logic works, not that the nightly batch window will hold.

### The Monitor blade

The operational cockpit: pipeline runs list, drill into activity runs, drill into trigger runs, with status, duration, and — critically — the actual input and output JSON for every activity in a run. Filterable by time range, status, pipeline name, and annotations.

**Power move**: from a failed pipeline run, click into the failed activity and read its `output` and `error` fields directly rather than guessing — for a Copy activity this includes rows read/written, throughput, and (if you enabled fault tolerance) a pointer to the skipped-row log. This is almost always faster than reproducing the failure in Debug mode.

**Blind spot**: this is a live operational view with roughly 45 days of retained history by default — it is not an audit trail and was never designed to be one ([L09](./lessons/L09-monitoring-and-operations.md)). A compliance officer asking "show me every run of the positions-file pipeline from Q1" cannot be answered from this blade alone; that requires diagnostic settings routed to Log Analytics, set up in advance.

### The underlying pipeline JSON + git

Once the factory has Git integration configured, every pipeline, dataset, linked service, and data flow is a JSON file in a repo, and the collaboration branch is the actual source of truth — the portal designer is just one way to edit it. This is what a code review actually reviews.

**Power move**: diff two versions of a pipeline's JSON directly in the git history when you need to know exactly what changed between "it worked last Tuesday" and "it's failing today" — this catches things the designer's visual diff (if you even open one) can miss, like a changed timeout value or a swapped linked-service reference.

**Blind spot**: editing the JSON by hand outside the designer and pushing it is possible but easy to get subtly wrong (a malformed expression, a missing required property) with no visual validation until you open it in ADF Studio or run a build validation — treat hand-edited JSON as a draft, not a final answer.

### ARM template export/deploy

The classic Git-integration flow: clicking Publish in ADF Studio generates ARM templates into the `adf_publish` branch (default name) for a release pipeline to consume. This mechanism is still the default behavior for a Git-connected factory, and understanding it matters even though the currently recommended pattern (below, and in [L08](./lessons/L08-cicd-and-environments.md)) generates the same kind of ARM template a different way — via the `@microsoft/azure-data-factory-utilities` npm package running against the collaboration branch directly, as part of an automated build.

**Power move**: know both paths and be able to say which one a given shop is running. A shop still clicking Publish manually is one generation behind current practice; recognizing that gap — and being able to propose the automated-build alternative — is a real differentiator in an interview and on the job.

**Blind spot**: an ARM template deploy applies to the whole factory (see [L08](./lessons/L08-cicd-and-environments.md) on the factory-as-deployment-unit problem) — there's no way to deploy "just this one pipeline" through this mechanism, so a teammate's half-finished work on the same collaboration branch ships alongside your fix unless the branch discipline prevents it.

### The Self-hosted IR configuration manager

The Windows application installed on the on-prem VM or box that registers the node with the factory, shows connectivity/health status, holds (optionally encrypted) credentials locally, and is where you configure the node as part of a cluster for HA or scale-out ([L02](./lessons/L02-integration-runtimes.md)).

**Power move**: use its built-in connectivity test (test a specific linked service's connection from this exact node) before ever running a pipeline — it isolates "can this box reach that SQL Server on this port" from "does the pipeline logic work," which saves a lot of wrong-tree debugging when a Copy activity fails.

**Blind spot**: the configuration manager tells you about this node's health, not about the SHIR node's queue depth or concurrency ceiling under production load — a node can report "healthy" while quietly throttling every Copy activity queued behind the ~20-concurrent-job limit per node ([L02](./lessons/L02-integration-runtimes.md)). That shows up in Monitor as slow activities, not as an unhealthy IR.

### Azure Storage Explorer

A standalone (or portal-embedded) file browser for blob containers and ADLS Gen2 filesystems — see what's actually in a staging container, when it landed, how big it is.

**Power move**: when a pipeline reports success but the downstream numbers look wrong, check the staged blob directly before touching anything else — confirming "the file that landed has 12 rows, not 400,000" in thirty seconds is far faster than re-running the pipeline in Debug mode to reach the same conclusion.

**Blind spot**: it shows you files, not row-level data quality — a file with the right row count can still have the wrong values in it. It's a location/existence check, not a validation tool.

### SSMS / Azure Data Studio against source and sink

Ordinary SQL tooling pointed at the actual source and sink databases — the control table, the staging table, the destination table, the stored procedure a pipeline calls.

**Power move**: run the stored procedure that a Stored Procedure activity calls directly in SSMS, with the same parameter values ADF would have passed, before assuming the failure is in ADF at all. This is the single fastest way to separate "the ADF orchestration is broken" from "the SQL is broken" — and it's the tool a DBA on the team already knows, which is exactly the point of the copy-to-staging-plus-stored-proc pattern in [L05](./lessons/L05-transformation-options.md).

**Blind spot**: it has no visibility into ADF's orchestration state at all — trigger status, pipeline run history, IR health are all invisible from here. It answers "is the data right," not "did the pipeline run."

### Log Analytics + KQL for pipeline telemetry

The destination for diagnostic settings configured on the factory: pipeline run, activity run, trigger run, and (if applicable) Azure-SSIS IR operation/package execution logs and metrics, queryable with KQL and retained on whatever schedule the workspace is configured for — well past ADF's own ~45-day default.

**Power move**: write a KQL query that answers "how many times did this specific pipeline fail in the last quarter, and what was the error each time" and save it — this is the query a regulated shop's auditor will eventually ask for, and having it ready beats reconstructing it live ([L09](./lessons/L09-monitoring-and-operations.md)). See also [../slos-and-alerting/_index.md](../slos-and-alerting/_index.md) for building alert rules on top of these metrics.

**Blind spot**: it's only as good as the diagnostic settings you configured — if nobody wired the factory to send logs here, there's nothing to query, and by the time you notice, the 45-day window may already have rolled past the incident you need.

### Azure Key Vault for linked-service secrets

A Key Vault linked service lets other linked services reference a secret by name instead of embedding it — so a connection string, password, or API key never appears in plaintext in the pipeline JSON or an ARM template parameter file.

**Power move**: prefer a user-assigned managed identity with workload identity federation for the deployment pipeline's own access to Key Vault and target resources, rather than a stored service-principal secret — this is the currently recommended posture in [L08](./lessons/L08-cicd-and-environments.md) and it means there's no long-lived secret to rotate or leak in the first place. Cross-link [../secrets-management/_index.md](../secrets-management/_index.md).

**Blind spot**: Key Vault protects the secret value, not the fact that a linked service exists and what it's allowed to touch — access-control on the vault itself (which identities can read which secrets) is a separate decision that's easy to leave too permissive.

### Data Flow debug clusters

A warm, ADF-managed Spark cluster kept alive (per your configured TTL) specifically so you can iterate on a Mapping Data Flow interactively — see data previews, inspect intermediate transformation results column-by-column, without waiting for a fresh cluster spin-up on every test.

**Power move**: turn it off the moment you're done for the session. It bills for warm time regardless of whether you're actively using it, and a forgotten debug session left running overnight is one of the most common and most avoidable line items in a Mapping Data Flow bill ([L05](./lessons/L05-transformation-options.md)) — remember the cost floor is real (a meaningful minimum vCore footprint) even for a trivial flow.

**Blind spot**: a debug cluster session validates transformation logic, not production timing or cost at scale — a data flow that previews instantly against a debug sample can still be the most expensive activity in the pipeline once it's processing full production volumes on a per-run cluster.

### The Copy Data wizard

A guided, step-by-step UI for standing up a single Copy activity end-to-end: pick source, pick sink, map columns, choose schedule — and it generates the linked services, datasets, and pipeline for you.

**Power move**: use it for the first connection to a brand-new source or sink type, purely to get the linked-service and dataset scaffolding right without hand-authoring the connection properties from scratch — then take over from the generated pipeline in the full designer.

**Blind spot**: it's built for the one-off, hardcoded case. It has no concept of the metadata-driven, parameterized pattern from [L04](./lessons/L04-control-flow-metadata-driven.md) — following it literally for fifty tables produces fifty hand-generated pipelines, exactly the outcome the control-table pattern exists to avoid.

### SSIS tooling (SSDT / SSMS catalog) for inherited packages

SQL Server Data Tools (SSDT) for authoring/editing `.dtsx` packages, and the SSISDB catalog (browsable in SSMS) for the deployed packages, their execution history, and environment configurations — once those packages are lifted onto Azure-SSIS IR ([L02](./lessons/L02-integration-runtimes.md)).

**Power move**: use the SSISDB catalog's execution reports to understand what an inherited package actually does and how often it's failing before deciding whether it's a lift candidate or a rewrite candidate in the per-package migration decision from [L10](./lessons/L10-architecture-and-judgment.md) — don't guess from the package name alone.

**Blind spot**: this toolchain has no awareness of native ADF pipeline constructs at all — a package that calls a script task doing something exotic won't show you an equivalent ADF activity; that mapping is a judgment call you make, not something the tooling surfaces for you.

### Azure DevOps or GitHub Actions for the release

The CI/CD execution layer: a build pipeline (running ADFUtilities validation and ARM template generation, or consuming the `adf_publish` branch in the classic flow) followed by a release pipeline running ARM Template Deployment tasks against each target environment — or the GitHub Actions equivalent, a documented, current alternative path.

**Power move**: parameterize every environment-specific value (server names, storage URLs, function endpoints, secret names, global parameters) so the same build artifact deploys unchanged to dev, test, and prod — the release pipeline's job is substituting values per environment, never hand-editing JSON per environment. Stop the affected triggers before deploying and restart them after, as a deliberate pre/post step most tutorials skip. Cross-link [../cicd-pipelines/_index.md](../cicd-pipelines/_index.md), [../github-actions/_index.md](../github-actions/_index.md), and [../environments/_index.md](../environments/_index.md).

**Blind spot**: the release pipeline deploys the factory as a single unit — it has no native concept of "just this pipeline changed." Splitting factories along ownership/lifecycle boundaries, discussed in [L08](./lessons/L08-cicd-and-environments.md), is an architecture decision this tooling can't paper over.

## Choosing under pressure

**The load failed overnight. Which tool do you open first?**

1. **Monitor blade, first, always.** Find the failed pipeline run, drill into the failed activity, read its error output. This takes under a minute and usually tells you the failure category: a connectivity error (network/credential), a data error (type mismatch, constraint violation), a timeout, or a downstream stored-proc failure surfaced as an activity error.
2. **If it's a connectivity error reaching an on-prem source** → the Self-hosted IR configuration manager, to check node health and run a connectivity test from that specific node. A cluster with one unhealthy node can silently degrade throughput before it fully fails.
3. **If it's a data error or the numbers look wrong even though the run reports success** → Azure Storage Explorer to check what actually landed in staging, then SSMS/Azure Data Studio against source and sink to check row counts and constraint violations directly. Don't trust "success" alone — a pipeline that copied 12 rows instead of 400,000 still reports success ([L09](./lessons/L09-monitoring-and-operations.md)).
4. **If the run itself is missing or older than the retention window** → Log Analytics + KQL, assuming diagnostic settings were configured in advance. If they weren't, that's the incident-review action item, not something you can fix retroactively tonight.
5. **If the failure is inside a stored procedure the pipeline calls** → run it directly in SSMS with the same parameters. Isolate "ADF orchestration problem" from "SQL problem" before touching pipeline configuration at all.
6. **Only once the root cause is understood** → Rerun-from-failed-activity, and only because the watermark/MERGE pattern from [L06](./lessons/L06-incremental-loading.md) makes it safe to do so. Rerunning blind, without knowing why it failed, risks a double-load and a reconciliation break the business will notice before you do.

## Setup that pays rent

These are the once-only investments that make every future incident, review, and onboarding cheaper. None of them are optional in a regulated shop; all of them are cheap relative to the first incident they prevent.

- **Git integration on the factory.** Connect to Azure DevOps or GitHub from day one, with a clear collaboration branch and a convention for feature branches. Without this, every change is an unreviewed click in the portal and there is no diffable history — the single highest-leverage setup step in this list.
- **Key Vault linked service.** Set this up before the first credential is entered anywhere, not after. Every subsequent linked service should reference a Key Vault secret by name; retrofitting this after secrets are already scattered across linked-service JSON is real work that gets skipped under deadline pressure.
- **Diagnostic settings to Log Analytics.** Configure this before you need it — the 45-day default retention means the gap is invisible until an auditor or an incident review asks for something older, at which point it's unrecoverable. This is the difference between "we have an audit trail" and "we have a promise."
- **Naming and folder conventions.** A factory with fifty pipelines and no folder structure or naming pattern (source system, frequency, purpose) is unreadable to the next engineer and to you in six months. Decide the pattern before pipeline count grows past a dozen.
- **A parameterized linked-service pattern.** Every linked service that will ever need a different value per environment (server name, database name, storage account) should be parameterized from the start, with values supplied via factory-scoped global parameters or ARM template parameters — not hardcoded and fixed later during the first environment promotion.
- **Alert rules on pipeline failure.** Wire Azure Monitor alert rules on pipeline-run-failed (and ideally trigger-run-failed) to a real notification channel before the first production trigger goes live. A pipeline failing silently overnight, discovered only when the business notices the report didn't arrive, is the exact failure mode a nightly batch window in a wealth-management shop can't absorb ([L07](./lessons/L07-triggers-and-scheduling.md)).

## See also

- [../data-engineering-warehousing/_index.md](../data-engineering-warehousing/_index.md) — the conceptual companion for ETL/ELT theory this guide builds on top of rather than re-teaching
- [../cicd-pipelines/_index.md](../cicd-pipelines/_index.md), [../github-actions/_index.md](../github-actions/_index.md), [../environments/_index.md](../environments/_index.md) — the release-engineering side of [L08](./lessons/L08-cicd-and-environments.md)
- [../secrets-management/_index.md](../secrets-management/_index.md) — Key Vault and credential handling in depth
- [../slos-and-alerting/_index.md](../slos-and-alerting/_index.md), [../incident-response/_index.md](../incident-response/_index.md) — building the operational discipline in [L09](./lessons/L09-monitoring-and-operations.md) past a single factory
- [concepts.md](./concepts.md), [dictionary.md](./dictionary.md) — vocabulary for everything named above
