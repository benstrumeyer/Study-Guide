---
title: Tools
---

# Tools

A migration engagement runs on maybe a dozen tools, and none of them is the hard part. The hard part is the org chart, the undocumented nightly job, and the sponsor who set the deadline before discovery finished. But you do need to know which tool answers which question, and — this is the part that trips people up in 2026 — which tools quietly died in the last eighteen months, because a good chunk of the internet's tutorials still point at a corpse. This file is the instrument panel: what's on the bench, what it's for, and where its blind spots are.

## Toolbox at a glance

| Tool | What it's for | When it's the right reach | When it isn't |
|---|---|---|---|
| Azure Migrate (appliance + assessment + Migration and modernization tool) | Discover, assess, and migrate servers/VMs at estate scale | You need an inventory, a right-sizing number, or you're moving VMs/physical boxes wholesale | You need row-level SQL migration (hands off to DMS) or app-code modernization (hands off to Copilot agent / manual rewrite) |
| SSMS (SQL Server Management Studio) migration component | Assess a SQL Server for Azure-target compatibility, drive the migration | Any SQL Server → Azure SQL target work, from first assessment through cutover | Non-SQL-Server sources, or you want a lightweight query tool (use VS Code + MSSQL extension instead) |
| Azure Database Migration Service (DMS) | Backend engine that actually moves schema + data, online or offline | You've picked a target (Azure SQL DB, Managed Instance, SQL on VM) and need the data moved with minimal fuss | You need continuous near-zero-downtime replication to Managed Instance specifically — reach for LRS or MI Link, which sit alongside DMS for that job |
| Log Replay Service (LRS) | Continuous log-replay migration to Managed Instance, sub-5-minute cutover | Most SQL Server → MI migrations, any MI tier | You're targeting Business Critical tier and need true online/near-real-time — use MI Link instead |
| MI Link | Distributed Always On AG replication to Managed Instance | Business Critical tier, or you want the shortest/most predictable cutover window | Simpler migrations where LRS's 5-minute window is already fine — MI Link is more setup for less tier flexibility elsewhere |
| VS Code + MSSQL extension | Query/dev work against SQL Server and Azure SQL, schema compare | Day-to-day querying, schema diffing, writing the reconciliation scripts | Estate-wide discovery or migration orchestration — it's a dev tool, not a migration engine |
| GitHub Copilot app-modernization agent | Analyzes a .NET Framework project, plans and applies upgrade steps | You're on a paid Copilot SKU and modernizing .NET Framework → modern .NET | Free-tier engagements — it's gated; budget for it or fall back to manual porting |
| .NET Upgrade Assistant (legacy) | Free CLI/VS-extension-based .NET upgrade tool | Small, low-budget jobs on VS 2022 where it's still enabled | VS 2026 default install (disabled by default) — treat as sunset, not the primary path |
| Azure Resource Graph | Query resources across subscriptions at scale (KQL-like) | "How many of X do we have, and where" across a big target estate | Deep single-resource diagnostics — that's Log Analytics/App Insights territory |
| Bicep (or Terraform) | Define the target Azure estate as code | Any landing zone or repeatable resource deployment — which is to say, always | One-off manual resource creation for a throwaway spike — still better to script it, but the discipline is the point, not the tool |
| Azure DevOps / GitHub Actions | CI/CD pipeline for the modernized app and the IaC | Automating build/deploy once the target platform is real | Discovery-phase work — there's nothing to pipeline yet |
| Application Insights | APM: request timing, dependency calls, exceptions, live metrics | Before/after performance comparison, catching a regression the business will notice before you do | Long-horizon log analytics or cross-resource querying — that's Log Analytics |
| Log Analytics + KQL | Centralized logs across resources, ad-hoc querying | "Did this happen, and how often, over the last month" | Real-time application tracing at the request level — App Insights is closer to that |
| Key Vault | Secrets, connection strings, certs | Every migrated app's config, day one | Application data of any kind — it's a secrets store, not a database |
| Azure Cost Management | Budget alerts, cost breakdown by resource/tag | Tracking spend from week one, catching the bill nobody owns | Real-time cost per request — cost data lags actuals by up to a day |
| Dependency mapping (Azure Migrate flow analysis, or manual) | Seeing what talks to what before you move it | Confirming an app's blast radius before choosing a wave | Catching things with no network signature — the quarterly job, the linked server, the file drop |
| The spreadsheet | The application inventory, the wave plan, the decision log | Literally the whole engagement's spine | Anything that needs concurrent multi-editor safety at scale — graduate to a proper tracker if the program gets big enough, but most don't |

## The core tools, deeply

### Azure Migrate

The umbrella discovery-assessment-migration hub in the Azure portal. You deploy an appliance (a VM, usually) into the source environment — VMware, Hyper-V, physical, or even AWS/GCP — and it talks to the hosts, pulls inventory, and streams performance history back to Azure. From that history it builds right-sizing recommendations (don't just lift-and-shift a box provisioned for a 2015 load pattern onto matching 2026 hardware) and a cost projection. It also runs readiness assessments — will this VM's OS and config even boot as-is on Azure — and, when you're ready, the **Migration and modernization** tool actually replicates and cuts over the servers, agent-based or agentless.

Two capabilities worth knowing exist, both newer: **Azure Files assessments** for planning SMB/NFS share migrations, and an **import-based SAP system discovery** (public preview) for estates with SAP in the mix. Neither is likely to be your main event on a .NET/SQL engagement, but both show up in bigger estates and it's worth knowing Azure Migrate is where they live now rather than a separate tool.

Note for anyone whose mental model is a few years stale: **Movere**, the separate discovery/analytics acquisition, was retired March 1, 2024. If a colleague or an old deck mentions Movere, it's Azure Migrate now — full stop, nothing to reconcile.

**Power move:** run discovery for at least a full month before you trust the performance-based right-sizing. A two-week window that happens to skip month-end processing will under-provision the target and you will not find out until the first quarter-end job falls over.

**Blind spot:** the appliance sees network flows, not intent. It will show you a TCP connection on port 1433 and nothing about what that connection is *for*. That connection might be the primary application traffic, or it might be a linked server that only lights up once a quarter for a compliance rollup — and Azure Migrate cannot tell you which. Dependency mapping is a floor, not a ceiling; you still have to go ask the person who wrote the query.

### SSMS's migration component (successor to DMA)

The **Data Migration Assistant**, the old standalone desktop tool everyone's mental model still defaults to, was **retired July 16, 2025**. It's not downloadable anymore. Its job — assess a SQL Server instance for compatibility issues against a target (deprecated features, breaking changes, blocking issues) — now lives inside **SQL Server Management Studio** as a built-in migration/assessment component. If your instinct is "let me go grab DMA," redirect: open SSMS, and look for the migration assessment workflow there instead.

This matters more than it sounds like it should, because a meaningful fraction of blog posts, StackOverflow answers, and even internal runbooks written before mid-2025 will send you looking for a tool that no longer exists. Flag it early with anyone else on the engagement who's working from older material.

**Power move:** run the SSMS assessment against production-representative databases, not a stale dev copy — compatibility issues (deprecated syntax, unsupported CLR assemblies, cross-database query patterns) often only show up in the paths real users actually exercise.

**Blind spot:** an assessment tells you what will break, not what will run *slowly* or *differently* under a new engine's resource governance (DTU/vCore limits, tempdb contention patterns). Compatibility and performance are different questions; the tool answers the first one.

### Azure Database Migration Service (DMS) — the backend, still the standard

DMS is the service Microsoft is consolidating everything toward for actually moving schema and data into Azure SQL Database, Managed Instance, or SQL Server on an Azure VM. Think of SSMS as where you assess and plan, and DMS as the engine that does the moving — online or offline, depending on downtime tolerance. The current portal experience for DMS increasingly leans on **Azure Data Factory with a Self-Hosted Integration Runtime (SHIR)** for the schema-plus-data workflow, which is a meaningful shift if your mental model is "DMS is its own standalone wizard" — it's now more of an orchestrated pipeline under the hood.

The other tool retirement to burn into memory here: **Azure Data Studio itself retired February 28, 2026**, and its Azure SQL Migration extension went down with it. If a guide (including, frankly, some older drafts of guides like this one) tells you to fire up Azure Data Studio and install the migration extension, that path is gone. The consolidated recommendation is **SSMS for assessment/migration tooling, DMS as the moving engine, and VS Code with the MSSQL extension for the query/dev work ADS used to cover** — schema compare, IntelliSense, Git/CI integration, some Copilot-assisted features now live there.

**Power move:** for the classic SQL Server → Managed Instance migration, treat DMS/SHIR as the batch data-mover for the *initial* seed, then hand off to LRS or MI Link (below) for the low-downtime tail — don't try to make DMS alone do the near-zero-downtime cutover job it wasn't built for.

**Blind spot:** SHIR-based pipelines need a machine (or VM) with network line-of-sight to the source that stays up and healthy for the migration's duration. A flaky SHIR host mid-migration is a surprisingly common and surprisingly boring way to lose a weekend.

### Log Replay Service and the MI Link — low-downtime cutover to Managed Instance

These are two distinct current mechanisms, not old-vs-new — pick based on tier and tolerance.

**Log Replay Service (LRS):** the source stays fully online, read/write, while LRS continuously replays the transaction log against the target Managed Instance. When you're ready, you stop the source, let the last log segment replay, and cut over — typically **under five minutes** of actual downtime. It works across MI service tiers and is the sane default for most SQL Server → MI migrations.

**MI Link:** built on **distributed Always On availability-group technology** (introduced March 2022, matured since), giving near-real-time replication rather than log-replay-then-cutover. It is the **only path to a true online migration for the Business Critical tier**, and it generally gives a shorter, more predictable cutover window than LRS. The tradeoff is more setup complexity — you're standing up a distributed AG, not just pointing a replay service at a target.

Microsoft publishes a direct comparison of the two; the honest framing for a study guide (and for a client conversation) is "two tools, pick based on tier and cutover tolerance," not "the old way and the new way."

```powershell
# Illustrative: kicking off LRS restore-with-NORECOVERY loop against a target MI
# (actual cmdlets vary by current Az.Sql module version — check current syntax before running)
Invoke-AzSqlInstanceDatabaseLogReplay `
  -ResourceGroupName "rg-migration" `
  -InstanceName "sql-mi-prod" `
  -Name "Trading" `
  -NetworkSharePath "\\filesvr\backups\Trading" `
  -AutoCompleteRestore
```

**Power move:** rehearse the cutover step — the actual "stop source, drain final log, cut" sequence — against a copy at least once before the real event, timed with a stopwatch. The five-minutes-or-less number is a target, not a guarantee, and the only way to know your actual number is to have measured it.

**Blind spot:** both mechanisms replicate the database. Neither one replicates the SQL Agent jobs, linked server definitions, or server-level logins that live outside the user database — those are a separate, easy-to-forget checklist item, and "the data's over, we're done" is exactly the kind of premature declaration that produces a broken quarter-end job three weeks later.

### The .NET Upgrade Assistant and the Copilot app-modernization agent

For years, "run the .NET Upgrade Assistant" was the answer to "how do I move a .NET Framework project forward." That's changing. The free, standalone **Upgrade Assistant** (CLI and VS extension) is being deprecated and de-emphasized — in **Visual Studio 2026** it's still technically re-enablable in options, but it's **disabled by default**, which is a strong signal about where Microsoft's investment is going.

The replacement is the **GitHub Copilot app-modernization agent**, bundled with VS 2026 / VS 2022 17.14.16+. It analyzes the project, produces a step-by-step upgrade plan, and applies (and can commit) automated fixes — genuinely more capable than the old Assistant's mechanical package-and-csproj transforms. The catch, and it's a real one worth surfacing to whoever owns the budget: **it's gated behind paid Copilot SKUs** (Pro/Pro+/Business/Enterprise). The old tool was free; the new one is a line item. This has been a legitimate community grievance, not a footnote — plan for it in the proposal, don't discover it mid-engagement.

Both tools handle the mechanical stuff well: `packages.config` → `PackageReference`, converting to SDK-style `.csproj`, `web.config` settings → `IConfiguration`, running analyzers that flag API incompatibilities. Neither tool, old or new, makes the following go away — these need a rewrite, not a shim:

- **WCF (server-side)** — not supported on modern .NET. Bridge with **CoreWCF** (community-maintained, explicitly a stopgap) or rewrite to gRPC / ASP.NET Core Web API / minimal APIs.
- **WebForms** — no equivalent exists on modern .NET. This is a front-end rewrite to Razor Pages, Blazor, or MVC, not a porting exercise.
- **AppDomains** — `AssemblyLoadContext` covers isolation/unload scenarios but not the full AppDomain security/remoting model.
- **.NET Remoting** — no replacement path. Retire it and rebuild on gRPC or HTTP APIs.
- **System.Drawing.Common** — Windows-only since .NET 6; throws `PlatformNotSupportedException` off Windows. Use **SkiaSharp** or **ImageSharp**. The `EnableUnixSupport` switch is a stopgap Microsoft itself doesn't stand behind long-term (there's also a managed ImageSharp-backed compatibility shim from a third party, Ice Tea Group, shipped Nov 2025 — useful as a drop-in bridge, not a first-party answer).

```xml
<!-- Old style, packages.config era -->
<PropertyGroup>
  <TargetFrameworkVersion>v4.8</TargetFrameworkVersion>
</PropertyGroup>

<!-- SDK-style target, current LTS -->
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
  </PropertyGroup>
</Project>
```

**Power move:** run the free analyzers (whichever tool is available in your budget tier) *before* the estimate goes to the client, not after — the "hard stop" list above is exactly what turns a two-week estimate into a two-month one, and finding out early is the difference between a credible plan and an apology.

**Blind spot:** both tools are good at telling you a project *compiles* on the new target. Neither tells you it *behaves the same* — thread-affinity assumptions, culture-info defaults, and timing-sensitive code all survive a clean compile and then misbehave in production. Compiling is not testing.

### SSMS and Azure Data Studio (a note on the pair, since one half is gone)

Worth stating plainly since so much material still treats these as a pair: **Azure Data Studio retired February 28, 2026.** It is not "the lighter alternative to SSMS" anymore — it's gone, and its Azure SQL Migration extension went with it. SSMS absorbed the migration/assessment tooling; VS Code with the MSSQL extension absorbed the lightweight cross-platform query/dev experience ADS used to own (schema compare, schema designer, decent IntelliSense, source control integration, some Copilot-assisted features). If you're setting up a new team member's toolchain in 2026, the answer is SSMS + VS Code, not SSMS + ADS.

**Power move:** for engagements with a mixed team (some Windows-only via SSMS, some on Mac/Linux via VS Code), standardize the reconciliation and validation scripts as plain `.sql` files in source control rather than SSMS-specific project files — both tools can run them, and neither locks the team into one OS.

**Blind spot:** the MSSQL extension's Copilot-assisted features are genuinely useful for exploratory work, but treat any AI-generated migration script the way you'd treat a junior engineer's first draft — read every line before it touches a production database, especially anything involving data movement or schema changes with data loss potential.

### Azure Resource Graph

A KQL-like query surface across all your subscriptions and resource groups — "show me every VM tagged `wave2` that doesn't have a backup policy attached," answered in seconds instead of clicking through the portal one subscription at a time. This is the tool for estate-wide policy compliance checks and inventory questions once resources actually exist in Azure (as opposed to Azure Migrate, which answers the same shape of question about the *source* estate before anything's moved).

```
Resources
| where type =~ 'microsoft.compute/virtualmachines'
| where tags['wave'] == 'wave2'
| join kind=leftouter (RecoveryServicesResources | where type =~ 'microsoft.recoveryservices/vaults/backupfabrics/protectioncontainers/protecteditems') on $left.id == $right.properties.sourceResourceId
| where isnull(properties1)
| project name, resourceGroup, subscriptionId
```

**Power move:** wire a scheduled query like the above into an alert the week you stand up the first landing zone, not the week before an audit — tag-and-policy drift is silent and compounds.

**Blind spot:** Resource Graph reflects Azure Resource Manager metadata — tags, SKUs, policy state. It has no idea what's running inside the VM or what the app actually does; that's Log Analytics and App Insights territory.

### Bicep, ARM, or Terraform for the target estate

However the source environment was built — by hand, by someone who left, by a decade of accumulated portal clicks — the target should not be. Bicep (Azure-native, increasingly the path of least resistance for pure-Azure estates) or Terraform (better if the client is also on AWS/GCP or already has Terraform expertise) define the landing zone, networking, and resource topology as code, reviewed and versioned like anything else.

**Power move:** stand up the landing zone's IaC *before* the first application wave starts, and treat any manual portal change afterward as a bug to be re-imported into code, not a shortcut to be quietly kept. The whole value of IaC evaporates the moment "just this once" becomes a habit.

**Blind spot:** IaC defines infrastructure; it does not define data. A perfectly reproducible empty Managed Instance is not a migrated database — don't let a clean `terraform apply` become evidence of migration progress it isn't.

### Azure DevOps or GitHub Actions for the pipeline

Once there's a real target platform, you need a pipeline to deploy to it — build, test, deploy the app; plan/apply the IaC; run the reconciliation queries on a schedule. Which of the two you use is usually decided by what the client already has, not by a feature comparison; both do this job adequately.

**Power move:** get the reconciliation queries (see the dual-run lesson) running as a scheduled pipeline job well before cutover, so by the time cutover happens the "does the data match" check is a boring, already-proven pipeline step, not a new script someone's debugging at 2am.

**Blind spot:** pipeline green does not mean migration-safe. A pipeline can deploy a perfectly working application against a target database that's silently drifted from the source — the pipeline has no opinion on data correctness unless you've explicitly wired reconciliation into it as a gate.

### Application Insights

Your before/after instrument. Point it at both the legacy app (if it's instrumented) and the migrated one, and you get request timing, dependency call latency (that database round-trip that used to take 0.2ms on a LAN and now crosses a hybrid link), and exception rates, comparable side by side.

**Power move:** instrument the *legacy* app with App Insights (or at minimum capture equivalent baseline metrics) weeks before migration, not just the new one — without a real baseline, "is it slower" is a debate, not a measurement.

**Blind spot:** App Insights samples under load by default, and default sampling can quietly hide the rare-but-real error that only shows up during month-end processing. Turn sampling down (or off) around cutover windows and known high-stakes batch runs.

### Log Analytics + KQL

The centralized log store behind App Insights and most other Azure diagnostic data. This is where you go for "how often has this happened over the last month" — cross-resource, cross-time-range queries that a single resource's blade in the portal can't answer.

**Power move:** write your reconciliation and health-check queries in KQL early and save them as pinned queries or workbook tiles — during cutover week you want a dashboard someone can glance at every 15 minutes, not a query someone re-writes from memory at 3am.

**Blind spot:** KQL answers questions about what got logged. Anything the source app never bothered to log — and old on-prem .NET Framework apps are frequently under-instrumented — is invisible here no matter how clever the query.

### Key Vault

Secrets, connection strings, certificates — the thing every migrated app should be reading from instead of a `web.config` `<appSettings>` block or a registry key. Migrated apps get managed identities and access secrets through those identities rather than embedded credentials.

**Power move:** move an application's secrets into Key Vault *before* migrating the app's compute, as a small, low-risk, independently-testable first step — it de-risks the bigger cutover and forces the managed-identity-and-permissions conversation early, when it's cheap to fix.

**Blind spot:** Key Vault access itself is gated by permissions that must be granted, tested, and can break in production just like any other grant. "We moved secrets to Key Vault" is not done until every consumer's access has actually been verified end to end, not just configured.

### Azure Cost Management

Budget alerts, cost-by-resource-and-tag breakdowns, forecasting. This is the tool for the conversation that keeps "lift and shift now, optimize later" programs honest — someone has to own the monthly number, or nobody does, and the org quietly concludes cloud is expensive while running datacenter-shaped architecture at metered prices.

**Power move:** set a budget alert on day one of the first wave, scoped to the wave's resource group, at a threshold meaningfully below the projected number — not as a punishment, but so surprises show up as a Tuesday-afternoon Slack ping instead of a end-of-quarter finance meeting.

**Blind spot:** cost data typically lags actual spend by up to a day, and reserved-capacity or hybrid-licensing discounts can make the *displayed* number misleading relative to the *committed* number. Treat it as directionally right, not to-the-dollar real-time.

### Dependency mapping

Whether it's Azure Migrate's built-in network flow analysis or a manual pass with `netstat`, firewall logs, and a whiteboard, this is how you find out what an application actually talks to before you move it. The tooling gives you a floor: real connections, real ports, real frequency.

**Power move:** for every dependency the tooling surfaces, ask the app owner "what is this, and what breaks if it's gone for an hour" — turning a topology diagram into an actual risk conversation.

**Blind spot:** anything without a network signature is invisible to automated mapping — a scheduled task reading a file off a share, a linked server used only at month-end, a service account whose owner left the company two years ago. These are exactly the things that surface as an outage weeks after go-live, and the only way to find them is asking humans, which no tool replaces.

### The spreadsheet

Say it plainly: the application inventory, the wave plan, and the decision log are, in practice, spreadsheets. Pretending the program has some more sophisticated system of record when it's actually a shared Excel file everyone half-trusts is a bigger risk than the spreadsheet itself. Own it, structure it, and version it deliberately instead of pretending it isn't the backbone.

**Power move:** give the spreadsheet a real schema from week one — app name, owner, business criticality, technical fitness, chosen R, wave, dependencies, decision rationale, last-reviewed date — and treat "last-reviewed date" as a real column that goes stale and gets audited, not decoration.

**Blind spot:** a spreadsheet has no history and no concurrency control. Two people editing the same row Friday afternoon is how a wave plan quietly diverges from what the sponsor thinks was agreed. If the program is big enough to have this problem, that's the signal to graduate the inventory into a real tracker (or, minimally, put it under version control) — most engagements are not, in practice, big enough to need to.

## Choosing under pressure

**"The client wants a T-shirt-size estimate for the whole portfolio by Friday, and discovery isn't done."** Don't fabricate precision. Run Azure Migrate's assessment against whatever's already been discovered, hand-classify the rest by asking the app owners two questions (business criticality, technical fitness), and present the estimate with an explicit confidence band per app — some rows will say "T-shirt size: L, confidence: low, pending interview." That honesty is worth more than a false-precision spreadsheet that gets quoted back at you in month six.

**"Is the database going to fit the maintenance window this weekend?"** If you haven't already, decide LRS vs MI Link *now*, and rehearse the actual cutover step against a copy of production-scale data, timed. Don't estimate from documentation numbers — the five-minutes claim for LRS is a target under good conditions, not a guarantee for your specific database size and change rate.

**"Can this WebForms app just run on .NET 10 with a shim?"** No — say so directly and immediately. There is no compatibility shim for WebForms. This is a front-end rewrite, and the sooner that's on the table the less it looks like scope creep discovered in week six.

**"Legal/compliance wants to know the app is reconciled before we decommission the source."** This is not a "run one query" answer — pull up the dual-run/reconciliation section of this guide's lessons, because the artifact that satisfies this ask (control totals, signed-off tolerance list, a schedule of repeated checks) needs to exist *before* the question is asked, not improvised in response to it.

**"We need to know if Container Apps can host this old ASP.NET Framework app."** No, immediately, no further research needed — Azure Container Apps does not support Windows containers and has no roadmap commitment to. The options for a Windows-dependent app are App Service Windows Containers, Windows VMs, or AKS with Windows node pools.

**"Someone wants to fire up Azure Data Studio to do the SQL migration like last time."** Redirect immediately — ADS retired February 28, 2026. SSMS for the migration assessment/workflow, VS Code + MSSQL extension for day-to-day query work.

## Setup that pays rent

Do these once, at the start of the engagement, and they keep paying for themselves through every subsequent wave:

- **An application inventory template** with a fixed schema (owner, business criticality, technical fitness, chosen R, wave assignment, key dependencies, decision rationale, last-reviewed date) — a spreadsheet, deliberately, per the section above, but with the schema locked from day one so it doesn't organically drift app to app.
- **A tagging standard**, enforced by policy from the first resource deployed — environment, wave, application, owner, cost-center, at minimum. Retrofitting tags onto a hundred resources in month four is a miserable, error-prone afternoon that a Bicep/Terraform policy assignment on day one prevents entirely.
- **A repeatable reconciliation query set** — row counts, per-table checksums, and business control totals, written once as parameterized SQL, checked into source control, and runnable against any source/target pair on demand. This is the single highest-leverage artifact in the whole engagement; write it early, not the week before cutover.
- **A runbook template** for cutover — numbered steps, an owner and estimated time per step, an explicit verification action per step — so that the first real cutover isn't also the first time anyone wrote one down.
- **Cost alerts** scoped per wave/resource-group, set before the first resource in that wave goes live, not after the first surprising bill.
- **A decisions log / ADR folder** — every 6 R's call, every "we chose LRS over MI Link because," every "we're retaining this app because" — dated and attributed. Six months in, nobody remembers *why* a decision was made, only that it was, and the log is what defends it to a new stakeholder or a skeptical auditor.

## See also

- [Why migrate, what goes wrong](./lessons/L01-why-migrate-what-goes-wrong.md)
- [Discovery and assessment](./lessons/L02-discovery-and-assessment.md)
- [The 6 R's as a real decision](./lessons/L03-six-rs-real-decision.md)
- [Migrating the database](./lessons/L04-migrating-the-database.md)
- [Migrating the application](./lessons/L05-migrating-the-application.md)
- [Data safety, dual-run, and reconciliation](./lessons/L08-dual-run-and-reconciliation.md)
- [Cutover](./lessons/L09-cutover.md)
- [SQL Server](../sql-server/_index.md)
- [C# / .NET](../csharp-dotnet/_index.md)
- [Database migrations and schema evolution](../database-migrations-schema-evolution/_index.md)
- [Zero-downtime operations](../zero-downtime-operations/_index.md)
- [Cloud cost / FinOps](../cloud-cost-finops/_index.md)
