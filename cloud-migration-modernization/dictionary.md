# Cloud Migration & Application Modernization — Dictionary

A migration engagement runs on two vocabularies at once: the cloud vendor's product nouns and the programme's organizational nouns. You need both in the same week — the DBA wants to talk about Managed Instance tiers, the PMO wants to talk about waves and go/no-go, and the business sponsor wants to know what a "break" means for their quarter-end report. This dictionary covers both, with worked examples in Azure and .NET because that's the engagement, and short parentheticals to AWS where the vocabulary genuinely diverges. See the [lesson spine](./high-level-lesson.md) for the reasoning; see [tools.md](./tools.md) for hands-on tool usage.

## Programme & strategy

### Application landing zone
See [Landing zone](#landing-zone). Listed here because programme people talk about "workload landing zones" as a planning unit, not just an infrastructure artifact — each one implies an owner, a budget line, and a slot in a wave.

### Blast radius
The scope of what breaks if a given change goes wrong — one app, one database, one shared service used by twelve apps. You size blast radius before you touch anything shared, because a bad change to a shared dependency (a linked server, a domain controller, a message bus) doesn't fail one migration, it fails all of them at once. The mistake is estimating blast radius from the org chart ("that's the auth team's problem") instead of from the dependency graph.

### Brownfield
An environment with existing, often undocumented, infrastructure and history — as opposed to greenfield, where you're building on empty ground. Nearly all enterprise migration work is brownfield: the landing zone gets built around systems that are already running, already have naming conventions nobody remembers deciding, and already have three different subscriptions because someone in 2019 needed one fast. Greenfield thinking (clean subscription topology, tagging enforced from day one) applied to a brownfield estate produces a beautiful plan that ignores the actual mess.

### Bus factor
The number of people who could disappear before a system becomes unmaintainable. In migration work you find this out the hard way: the nightly job that feeds the quarterly compliance report has a bus factor of one, and that one person left eighteen months ago. Discovery exists partly to find these before cutover, not during it.

### Change freeze
A negotiated window where no other changes land on the systems involved in cutover, so that if something breaks you know it was the migration and not an unrelated deploy. Freezes are unpopular — they block other teams' release trains — so they get negotiated, scoped tightly (which systems, which hours), and communicated well in advance. The mistake is declaring a freeze without the authority to enforce it, discovering mid-cutover that another team pushed a config change anyway.

### Cloud Adoption Framework (CAF)
Microsoft's lifecycle model for a cloud programme: Strategy → Plan → Ready → Adopt → Govern → Secure → Manage. It's a sequencing tool, not a checklist — "Ready" is where landing zones get built, "Adopt" is where migration and modernization actually happen, and "Govern"/"Secure"/"Manage" are ongoing, not one-time gates you pass through. The mistake is treating CAF as documentation to produce rather than a set of decisions to make in order; teams write a beautiful Strategy deck and skip straight to Adopt with no Ready stage, then discover mid-migration that there's no subscription topology to land workloads into.

### Cutover
The scheduled event where traffic, data writes, or both move from the old system to the new one — the moment the migration stops being reversible-by-default and starts being a live production system. Everything before cutover is preparation; cutover itself should be boring, because all the risk was supposed to be retired in rehearsal. See [L09](./lessons/L09-cutover.md) for the full runbook discipline.

### Discovery
The activity of finding out what actually exists before you plan anything — servers, applications, dependencies, data flows, owners. It's the floor under any 6 R's decision: you cannot classify an app's criticality or fitness if you don't know it's there, what it talks to, or who runs it. See [Application inventory](#application-inventory) and [L02](./lessons/L02-discovery-and-assessment.md).

### Go/no-go meeting
The formal decision point immediately before cutover where a named set of stakeholders confirms the migration proceeds, using criteria written down before the meeting. The value is entirely in the "written down before" — criteria invented in the meeting get argued in the meeting, usually by whoever is most anxious about their own piece. A go/no-go with no pre-agreed criteria is just a vote, and votes taken under time pressure trend toward "go" because nobody wants to be the one who stopped the train.

### Landing zone
The pre-built Azure environment a workload migrates into: subscriptions, networking, identity, policy, and monitoring already wired up, so the application team lands into something governed rather than a blank subscription. Current Microsoft vocabulary splits this into a **platform landing zone** (typically one per Entra tenant — the shared foundation: management groups, connectivity, identity, policy) and **application landing zones** (many — one per workload, built on top of the platform layer). Older material calls these "core" and "shared services"; use platform/application instead. The mistake is treating the landing zone as a parallel workstream to migration instead of a prerequisite — teams start moving apps into a subscription with no policy guardrails and spend the next year retrofitting tagging and network segmentation onto things already in production.

### Migration wave
A batch of applications migrated together, sequenced by real dependency clusters — not by alphabetical order or whatever's easiest to talk about in a status meeting. Good wave planning groups apps that talk to each other so you don't cut one half of a chatty pair over to Azure while the other half stays on-prem for six more months. See [L10](./lessons/L10-program-level-judgment.md).

### Parallel run
Operating the old and new systems side by side for a period after cutover (or before it, for a subset of traffic), comparing their outputs to build confidence before fully committing. Distinct from dual-run/dual-write in that a parallel run is often a scheduled, bounded exercise — run payroll through both systems for one cycle — rather than a continuous production posture.

### Pilot
The first application (or first wave) chosen to prove the migration approach works, before committing the rest of the portfolio. Good pilot selection wants an app visible enough that success matters to leadership, small enough that failure doesn't sink the programme, and owned by someone who actually wants it to succeed rather than someone assigned to tolerate it. A pilot chosen purely for technical convenience (smallest app, least users) often proves nothing politically — nobody was watching.

### Program
The umbrella structure over a migration: waves, workstreams (application, data, network, landing zone), a program manager, a spreadsheet, and a deadline someone else set. Distinguish this from a project — you as an engineer usually own an application or a workstream inside the program, not the program itself, and your credibility comes from being right about your slice, not from re-litigating the program's overall shape.

### Retrospective (migration)
A review after a wave or the whole program closes, looking at what discovery missed, what took longer than planned, and what the runbook didn't anticipate. Its value depends on happening at all — programs under deadline pressure tend to skip straight to the next wave, which means the same undocumented linked-server surprise gets rediscovered by a different team three months later.

### Runbook
The step-by-step, numbered, timed, owned execution plan for cutover (or any other high-stakes operation) — no step whose instruction is "migrate the database." A good runbook has been rehearsed until the timings stop moving, and every step has an owner and a verification action, not just an action. See [L09](./lessons/L09-cutover.md).

### Sponsor
The business-side owner who is accountable for the migration succeeding and who you have to be able to explain technical tradeoffs to in terms of risk and timeline, not architecture. Defending a Refactor decision to a sponsor who hears "refactor" as "late" is a distinct skill from making the decision itself — see [L03](./lessons/L03-six-rs-real-decision.md).

### Workstream
One of the parallel tracks a migration program divides into: application (moving the app), data (moving the database), network (connectivity, DNS, firewall), landing zone (the platform to land into). Each has its own pace and its own blockers, and the program manager's real job is noticing when one workstream's blocker silently becomes another's dependency — the network team's firewall ticket queue determines the application team's cutover date whether anyone said so out loud or not.

## Assessment & discovery

### Agent-based discovery
Discovery using a lightweight agent installed on each server, giving deeper performance and dependency data than agentless scanning at the cost of installing something on every machine. Used in Azure Migrate when you need reliable performance-history-based right-sizing or fine-grained dependency mapping, and when agentless discovery's network-level visibility isn't enough.

### Agentless discovery
Discovery that reads server metadata (VMware, Hyper-V, physical) without installing anything on the target machines — faster to stand up across a large estate, weaker on dependency mapping and performance history than agent-based. The typical shape: agentless for the initial inventory sweep across everything, agent-based for the subset of applications getting close attention before a wave.

### Application inventory
The list of every application in scope — not just server names, but owners, business criticality, technical fitness, dependencies, and data flows. This is the artifact discovery produces and the 6 R's decision consumes. An inventory that's just a spreadsheet of hostnames is not an inventory; it's a start.

### Azure Files assessment
An Azure Migrate capability for planning migration of SMB and NFS file shares into Azure Files — sizing, performance profile, and target tier recommendation for shares that a discovery sweep turns up as dependencies (the scheduled job dropping a CSV on a share every night is a dependency, not an afterthought).

### Azure Migrate
The umbrella Azure service for discovery, assessment, and migration: an on-prem appliance discovers VMware/Hyper-V/physical/AWS/GCP servers, produces readiness and right-sizing reports and cost projections, and the Migration and modernization tool actually moves servers (agent-based or agentless), handing databases off to DMS and web apps to App Service migration tooling. Movere, the separate acquired discovery/analytics product, was retired March 1, 2024 — don't mention it as a current option, its capability is inside the Azure Migrate appliance now. Newer capabilities include Azure Files assessments and import-based SAP system discovery (preview).

### Dependency mapping
Building the graph of what talks to what — via network flow data from the discovery appliance, supplemented by human interviews. Network flow data shows you a connection on port 1433; it doesn't tell you that connection is a linked server invoked only during month-end close. Tooling gives you the floor; interviews raise the ceiling. See [L02](./lessons/L02-discovery-and-assessment.md).

### Import-based discovery
Discovery fed by an exported inventory file rather than a live scan — the mechanism Azure Migrate's SAP discovery (preview) uses for on-prem SAP systems where a live appliance sweep isn't the entry point.

### Readiness report
Azure Migrate's per-server output on Azure suitability — flags configuration issues (unsupported OS version, disk layout) before you commit a target, alongside right-sizing and cost projection. Read it as a starting hypothesis, not a verdict — it doesn't know about the quarterly job that spikes CPU for four hours once a quarter and would blow past whatever size it recommended from steady-state history.

### Right-sizing
Recommending a target VM or service SKU based on actual observed performance history rather than the source machine's provisioned capacity — the on-prem box provisioned for a 2019 traffic peak that never returns doesn't need an equivalent-sized Azure VM. Getting this wrong in either direction costs money: oversized inherits on-prem waste at metered prices, undersized means a performance incident in week one.

### Scheduled task / file-drop / linked-server integration
The category of dependency that discovery tooling is worst at finding and that bites hardest during cutover: a Windows scheduled task invoking a batch file, a nightly file drop onto a share that another system polls, a SQL Server linked server used once a quarter, a hard-coded IP in a config file, an SSIS package with a connection string nobody's opened in years, a service account whose owner left the company. None of these show up cleanly in a network flow scan or a server inventory. Finding them is why human interviews are not optional. See [L02](./lessons/L02-discovery-and-assessment.md).

### Technical fitness
One of the two axes for classifying an application before a 6 R's decision — how well the app's current architecture, platform, and code health map onto a cloud target, independent of how important the app is to the business. A high-criticality, low-fitness app (the trading desk's decade-old WebForms app) needs a very different plan than a high-criticality, high-fitness app (a modern .NET Core service already 12-factor-ish). See [Business criticality](#business-criticality) and [L02](./lessons/L02-discovery-and-assessment.md).

### Business criticality
The other axis for classifying an application — how much the business depends on it, independent of its technical state. Needed alongside technical fitness because neither axis alone tells you what to do: a low-criticality, low-fitness app is a Retire candidate; a high-criticality, low-fitness app is where the program's real risk and budget concentrate.

## Migration patterns (the R's)

### Rehost
Move the application to the cloud with minimal change — "lift and shift" — typically an on-prem VM becoming an Azure VM with the same OS, same app binaries, same architecture. Fast, low-risk in the short term, and the most commonly overused pattern: applied uniformly across a portfolio, it inherits a decade of on-prem architectural assumptions (chatty database calls over a LAN, always-on capacity sized for a burst) into an environment billed by the hour, and "optimize later" routinely never gets separately funded. See [L01](./lessons/L01-why-migrate-what-goes-wrong.md) and [L03](./lessons/L03-six-rs-real-decision.md).

### Relocate (AWS term — not used in Azure material)
An AWS-specific addition to their R's (moving VMware-based infrastructure into VMware Cloud on AWS without re-platforming). Microsoft's Azure guidance stays at six R's and does not use this term — don't port it into Azure planning material even if a companion AWS guide uses seven R's. Mentioned here only so you recognize it if a client or a recruiter uses AWS vocabulary in an Azure conversation.

### Repurchase
Replace the application with a SaaS or COTS equivalent rather than migrating the existing code — moving from a self-hosted CRM to a SaaS CRM, for example. The migration effort shifts from "port the code" to "migrate the data and retrain the users," which is a different project with a different risk profile and often a procurement cycle attached.

### Retain
Leave the application where it is — on-prem, unmigrated, for now or indefinitely. A legitimate engineering answer, not a failure to migrate: some applications are stable, cheap, low-change, and genuinely not worth the migration cost, especially anything nearing planned retirement anyway or blocked by a hard dependency (specialized hardware, a vendor that won't support cloud). The mistake is treating Retain as an admission of defeat rather than a decision defensible on its own merits. See [L03](./lessons/L03-six-rs-real-decision.md) and [L10](./lessons/L10-program-level-judgment.md).

### Retire
Decommission the application instead of migrating it — the highest-ROI outcome in the entire program and the one nobody proposes on their own, because nobody wants to be the person who kills something. Every app retired is one that never needs discovery follow-up, a 6 R's decision, testing, cutover, or an ongoing Azure bill. Build the case with usage data — last login, last write, last invocation — not with a hunch that "nobody uses this anymore." See [L03](./lessons/L03-six-rs-real-decision.md).

### Refactor / Re-architect
Change the application's code or architecture to take real advantage of cloud-native patterns — decomposing a monolith, moving to managed services, adopting horizontal scaling — as distinct from Replatform's smaller swaps. Highest effort and highest potential payoff of the six, and the pattern most likely to be either wrongly applied everywhere ("we are modernizing" becomes a program that rewrites four apps and migrates none) or wrongly avoided everywhere (rehosting something that will bleed money every month on a metered platform forever). See [L03](./lessons/L03-six-rs-real-decision.md).

### Replatform
Make targeted changes during the move — swap SQL Server on a VM for Azure SQL Managed Instance, or a self-managed message queue for Azure Service Bus — without rewriting the application's core architecture. Sits between Rehost and Refactor: more benefit than a pure lift-and-shift, less risk and effort than a rewrite.

### Six R's
Microsoft's classification for what to do with each application: Rehost, Replatform, Refactor/Re-architect, Repurchase, Retire, Retain. Historical lineage in one line: Gartner's five R's (2010) → AWS expanded to six (2016) → AWS later added Retain and Relocate to reach seven. Azure stayed at six and Microsoft's own docs don't use "Relocate" — if a companion AWS-focused guide in this workspace uses seven R's, that's a real vocabulary difference between the two clouds, not an inconsistency to silently reconcile. The decision is made per application, not per portfolio, using inputs like remaining useful life, rate of change, coupling to other systems, licensing exposure, team capability, and whatever deadline got handed down from above. See [L03](./lessons/L03-six-rs-real-decision.md) and, for the AWS-side comparison, [aws](../aws/_index.md).

## Database migration

### Azure Arc-enabled SQL Server
SQL Server instances outside Azure (on-prem or other clouds) projected into Azure's management plane for inventory, policy, and monitoring purposes without moving the workload — part of the "estate view" alongside Azure Migrate for organizations still mid-migration or with a permanent Retain footprint. Useful for keeping governance consistent across a hybrid estate, not a migration mechanism in itself.

### Azure Database Migration Service (DMS)
The backend Azure service that actually performs SQL Server-to-Azure database migrations — to Azure SQL Database, Managed Instance, or SQL Server on Azure VM. DMS is the thing Microsoft is consolidating tooling toward as the standalone desktop and Data Studio-based tools retire; its portal experience now leans on Azure Data Factory with a Self-Hosted Integration Runtime for schema-and-data migration workflows. Treat DMS as the durable backend and SSMS/VS Code as the current front-end tools that drive it.

### Azure SQL Database
The fully-managed, single-database (or elastic pool) PaaS target — least infrastructure to manage, but the least compatible with SQL Server features that assume instance-level control (no SQL Agent, no cross-database queries, no CLR by default, no Service Broker, no filestream). Right target when the app's data access is clean and self-contained; wrong target when the app leans on any of those instance-level features, in which case Managed Instance is the honest answer. See [L04](./lessons/L04-migrating-the-database.md).

### Azure SQL Managed Instance
The PaaS target that trades a little management-plane simplicity for near-full SQL Server instance compatibility — SQL Agent, cross-database queries, Service Broker, and (with caveats) linked servers and CLR mostly work. The common landing spot for enterprise apps that were never written with PaaS constraints in mind, and the target both Log Replay Service and the MI link exist to get you onto with low downtime. See [L04](./lessons/L04-migrating-the-database.md).

### Compatibility assessment (SQL)
Checking a source SQL Server database's features against a target's supported surface — SQL Agent jobs, cross-database queries, CLR assemblies, linked servers, Service Broker, filestream — before choosing Azure SQL Database vs. Managed Instance vs. SQL Server on Azure VM. This assessment now lives in the SSMS Migration component, not in the standalone Data Migration Assistant, which retired July 16, 2025. Getting this step wrong means discovering the incompatibility in production, not in planning.

### Data Migration Assistant (DMA) — retired
The classic standalone desktop assessment tool for SQL Server upgrades and Azure readiness. **Retired July 16, 2025** and no longer downloadable. If a source, a resume, or a colleague mentions DMA as the current tool, it's stale guidance — the assessment capability moved into the Migration component inside SSMS.

### Azure Data Studio (ADS) — retired
The lightweight, cross-platform SQL client Microsoft had positioned as the home for its Azure SQL Migration extension. **Retired February 28, 2026**, taking that extension with it. Current guidance: use SSMS for assessment and migration tooling, and VS Code with the MSSQL extension for the query/dev work ADS used to cover (the MSSQL extension now carries schema compare, schema designer, IntelliSense, Git/CI-CD integration, and Copilot-assisted features). Any material describing "the Azure SQL Migration extension for Azure Data Studio" as current is describing a dead path.

### Log Replay Service (LRS)
A low-downtime migration mechanism to Azure SQL Managed Instance: the source database stays fully online for read and write while transaction logs are continuously replayed against the target, and final cutover — the moment you stop the source and point traffic at the target — takes under five minutes. Works across MI service tiers and is the reasonable default choice unless you specifically need Business Critical tier support, in which case see the MI link. See [L04](./lessons/L04-migrating-the-database.md).

### MI link (Managed Instance link)
The other low-downtime migration mechanism to Managed Instance, built on distributed Always On availability-group technology for near-real-time replication (introduced March 2022, matured since). It's the only online migration path that supports the Business Critical tier, and generally gives a shorter and more predictable cutover window than LRS. Choose between LRS and MI link based on target tier and cutover tolerance — treat them as a pair of tools for the same job, not old-tool-vs-new-tool. See [L04](./lessons/L04-migrating-the-database.md).

### Offline migration
Migrating a database by stopping writes, moving the data, and cutting over — simpler to execute and verify than an online migration, at the cost of application downtime for the duration of the copy plus verification. The right default for databases where a maintenance window is tolerable; the wrong default for anything a regulated wealth-management client expects to be available continuously.

### Online migration
Migrating a database while it keeps taking production traffic, using continuous replication (LRS, MI link, or equivalent) so the cutover window is a final short sync rather than the whole data transfer. Higher tooling and validation complexity than offline migration, but the standard expectation for anything with a real availability requirement. See [L04](./lessons/L04-migrating-the-database.md).

### SQL Server on Azure VM
The migration target that preserves the most instance-level control — full SQL Server, your patching cadence, your OS — at the cost of owning infrastructure management yourself. The honest choice when an application's dependencies (a specific SQL Server version's behavior, an unusual configuration, a third-party agent that assumes instance-level access) don't fit even Managed Instance's compatibility envelope.

### SSMS Migration component
The current home for SQL Server-to-Azure assessment and migration tooling inside SQL Server Management Studio, replacing the retired Data Migration Assistant. Paired with Azure DMS as the backend service that performs the actual migration once assessment is done. This is the current recommended entry point for "will this database work on Azure SQL, and how do I move it" — not a standalone download, not Azure Data Studio.

## Application modernization & .NET

### .NET Framework
The original, Windows-only .NET runtime (versions up through 4.8.x) that most enterprise line-of-business apps in a migration portfolio were built on. Distinct from modern ".NET" (formerly ".NET Core"), which is cross-platform and the migration target. The distinction matters because the two aren't drop-in compatible — moving off .NET Framework is a real porting effort, not a version bump.

### .NET (current, formerly .NET Core)
The modern, cross-platform runtime line Microsoft ships on an annual cadence. **.NET 10 is the current LTS** (released November 11, 2025, supported through November 14, 2028) and the only sane target for new migration work as of this guide. .NET 8 and .NET 9 both reach end of support November 10, 2026 — close enough to this guide's shelf life that recommending either as a fresh target is a mistake. .NET 9 in particular was never an LTS release (it was STS, an 18-month support cycle) and should never be recommended as a migration destination even while it's still supported. See [L05](./lessons/L05-migrating-the-application.md) and [csharp-dotnet](../csharp-dotnet/_index.md).

### AppDomain
A .NET Framework isolation mechanism (separate loading/unloading contexts within one process, with its own security and remoting semantics) that has no direct equivalent on modern .NET. `AssemblyLoadContext` covers the assembly-isolation and unload use case but not the full AppDomain security/remoting model — an app that leans on AppDomains for security isolation, not just assembly loading, needs a rewrite of that boundary, not a find-and-replace.

### AssemblyLoadContext
The modern .NET replacement for AppDomain-style assembly loading and unloading — covers "load this plugin, unload it later" scenarios cleanly, but does not reproduce AppDomain's security sandbox or cross-domain remoting behavior. Know the gap before promising a client their plugin architecture "just ports over."

### CoreWCF
A community-maintained, ASP.NET Core-hosted compatibility layer that lets server-side WCF services keep running on modern .NET without a full rewrite. Positioned explicitly by its own maintainers as a bridge/stopgap for getting off .NET Framework, not a permanent architecture — plan the eventual move to gRPC or ASP.NET Core Web API, and say so out loud to whoever's counting this as "done." See [L05](./lessons/L05-migrating-the-application.md).

### GitHub Copilot app-modernization agent
The tool Microsoft is now pushing as the primary path for .NET Framework-to-.NET porting — bundled with Visual Studio 2026 / VS 2022 17.14.16+, it analyzes a project, produces a step-by-step migration plan, and applies automated fixes. The genuine gotcha: it's gated behind paid Copilot SKUs (Pro/Pro+/Business/Enterprise), a real controversy in the community since the tool it's superseding was free. Budget for this before promising a client a free-tooling modernization path. See [L05](./lessons/L05-migrating-the-application.md).

### .NET Upgrade Assistant — deprecated/de-emphasized
The free, first-party CLI/Visual Studio extension that used to be the standard recommendation for automating packages.config → SDK-style project conversion and framework-target bumps. Still technically present and re-enablable in Visual Studio 2026's options, but disabled by default and being sunset in favor of the Copilot app-modernization agent. Any material that presents Upgrade Assistant as the current default free path is describing the outgoing recommendation, not the current one.

### IConfiguration
The modern .NET configuration abstraction (appsettings.json, environment variables, layered providers) that replaces web.config's `<appSettings>`/`<connectionStrings>` sections during a port to modern ASP.NET Core. Porting configuration is rarely just a file-format change — code that reads `ConfigurationManager.AppSettings` directly throughout the codebase has to be found and redirected, and that search is exactly the kind of thing that's easy to underestimate in a project-plan estimate.

### packages.config → PackageReference
The NuGet dependency format migration required to move a .NET Framework project to the SDK-style csproj format modern tooling expects. Mechanical in the simple case (a script can convert most projects), but breaks on packages with framework-specific behavior or transitive dependency assumptions that only surface once you try to build.

### SDK-style csproj
The terse, modern project file format (as opposed to the old verbose MSBuild XML) that .NET tooling and analyzers expect. Converting a legacy csproj to SDK-style is usually a prerequisite step before any framework-target change, and is where a lot of "this should be quick" .NET Framework ports first discover custom MSBuild targets or post-build steps nobody documented.

### System.Drawing.Common
The .NET wrapper around GDI+ that many legacy apps use for server-side image generation (thumbnails, charts, report rendering) — made Windows-only starting with .NET 6, throwing `PlatformNotSupportedException` anywhere else. The `EnableUnixSupport` compatibility switch is an explicit stopgap, not a supported answer — Microsoft's own guidance is to migrate to SkiaSharp or ImageSharp (Six Labors) for cross-platform image work. Worth a footnote that a third-party managed, ImageSharp-backed shim (Ice Tea Group, Nov 2025) exists as a drop-in compatibility layer, but that's a community mitigation, not first-party guidance.

### .NET Remoting
A .NET Framework cross-process/cross-machine communication mechanism with no modern .NET equivalent at all. Applications depending on it need a genuine rebuild onto gRPC or an HTTP API — there is no shim, no bridge, no "mostly works" here. Treat any .NET Remoting dependency found in discovery as a Refactor decision, not a Rehost one.

### WCF (server-side)
Windows Communication Foundation's server hosting model is not supported on modern .NET. See [CoreWCF](#corewcf) for the bridge option and note the alternative is a rewrite onto gRPC, ASP.NET Core Web API, or minimal APIs — this is one of the genuine hard stops in a .NET Framework modernization, not a compatibility-shim situation.

### WebForms
The ASP.NET Web Forms UI framework, which has no equivalent whatsoever on modern .NET — not a compatibility shim, not a porting tool, a full front-end rewrite onto Razor Pages, Blazor, or MVC. This is usually the single biggest line item in a .NET Framework modernization estimate, and the one most likely to get underestimated by someone reading "upgrade the framework version" as a mechanical task.

### web.config transforms
The .NET Framework mechanism for environment-specific configuration overlays, superseded in modern .NET by layered IConfiguration providers and environment-specific appsettings files. Porting these is straightforward in concept and tedious in practice — every environment-specific override has to be found, understood, and re-expressed, and the ones nobody remembers the reason for are the ones that break something subtle post-cutover.

## Identity & networking

### Conditional forwarder / split-horizon DNS
The DNS mechanism (and the problem it exists to solve) when a name needs to resolve differently depending on whether the caller is inside Azure, on the corporate network, or elsewhere — the classic symptom being "this resolves fine from my laptop on the office network and fails from the Azure VM," or vice versa. Comes up constantly once Private Endpoints are in the picture, because a Private Endpoint's private IP is only the right answer from inside the network that has the private DNS zone wired up. See [Private Endpoint](#private-endpoint) and [L06](./lessons/L06-identity-networking-hybrid.md).

### Entra Domain Services (formerly Azure AD Domain Services)
A managed service providing domain-join, Kerberos, and NTLM authentication compatible with legacy on-prem Active Directory patterns, for the applications that genuinely cannot leave Windows Authentication behind even once migrated. The honest last-resort option when Kerberos-dependent behavior can't be re-architected away in the migration timeline — not the default answer, because it's carrying an on-prem pattern forward rather than modernizing it.

### ExpressRoute
A private, dedicated network connection between on-prem infrastructure and Azure, bypassing the public internet — higher cost and provisioning lead time than a VPN, chosen for latency-sensitive or high-throughput workloads, or where the client's security posture requires it. The choice between ExpressRoute and site-to-site VPN is usually the network team's call, made early, and an engineer showing up mid-migration rarely gets to relitigate it — you plan around whichever one exists.

### Kerberos / Windows Authentication
The authentication mechanism most legacy on-prem .NET apps assume is just available — and the thing that does not follow the app to PaaS. An app moved to App Service or Container Apps loses the domain-joined machine identity Windows Auth depends on; the fix is either re-architecting to a modern identity provider (Entra ID) or, when that's not feasible in the timeline, standing up Entra Domain Services. This is one of the most common "it worked on-prem" surprises in application migration.

### Managed identity
An Azure identity automatically tied to a resource (a VM, an App Service, a Function) rather than a stored credential — the modern replacement for domain service accounts. Migrating an app's authentication to managed identity means every downstream grant the old service account had — SQL access, storage access, queue access, the next service down the line — needs to be individually re-granted, tested, and is a distinct way to break something in production. The mistake is assuming "switch to managed identity" is one config change instead of N separate grants, each one a chance to miss something the old service account had that nobody remembered it needed.

### Microsoft Entra ID (formerly Azure Active Directory)
Microsoft's cloud identity platform — the target for identity as apps move off on-prem Active Directory, whether via directory sync, hybrid join, or a clean break. Use the current name on first mention with the legacy name in parentheses; a client's own staff will still say "Azure AD" out loud for years, and that's fine in conversation, just not in documentation you're producing fresh.

### NSG (Network Security Group)
The Azure-native firewall construct controlling traffic in and out of a subnet or NIC — the thing that quietly blocks a migrated app's calls to its database when nobody remembered to open the right rule. Every hop in a migrated application's traffic path needs its NSG rules verified, not assumed, especially during the hybrid period when a call might cross an NSG boundary it never used to.

### Private Endpoint
A private IP address, inside your virtual network, for an Azure PaaS resource (a SQL Database, a storage account) that would otherwise only have a public endpoint — used to keep traffic off the public internet. Creates a DNS problem as a direct consequence: resolving the resource's name to the private IP requires a private DNS zone wired up correctly, and that resolution can work from Azure while failing from the office network (or the reverse) if the DNS plumbing isn't complete on both sides. See [Conditional forwarder / split-horizon DNS](#conditional-forwarder--split-horizon-dns).

### Route table (UDR)
A set of custom routes overriding Azure's default network routing — used to force traffic through a firewall appliance or a specific path rather than the default route. Combined with NSGs, this is where "the app can't reach the database" gets debugged hop by hop, and where a route table entry someone added for a since-decommissioned appliance silently blackholes traffic until someone traces the actual path.

### Site-to-site VPN
An encrypted connection over the public internet between on-prem infrastructure and an Azure virtual network — cheaper and faster to provision than ExpressRoute, with correspondingly less predictable latency and throughput. The default choice unless the workload's requirements or the client's security posture pushes toward ExpressRoute.

### Hybrid period
The phase of a migration where some components are in Azure and some are still on-prem, and every call between them crosses a network boundary that used to be a backplane. A chatty ORM doing two hundred round trips over a 0.2ms LAN connection becomes a fundamentally different, much slower application over a 15ms hybrid link — this is one of the most common sources of "it's slow now" surprises post-migration, and it's a design problem, not a network problem, even though it shows up as one. The packet-path exercise — draw user → app → database → the on-prem service it still depends on, naming every hop, every name-resolution step, and every firewall — is the concrete way to find these before they're a production incident. See [L06](./lessons/L06-identity-networking-hybrid.md).

## Hosting & landing zones

### AKS with Windows node pools
Azure Kubernetes Service configured with node pools running Windows containers, one of the few container-orchestration paths that can host a workload still tied to Windows-specific dependencies (IIS modules, COM interop, Windows auth quirks) that hasn't been ported to cross-platform .NET. A heavier operational lift than App Service Windows Containers, appropriate when the org already runs Kubernetes and wants one platform rather than a separate App Service footprint just for Windows workloads.

### App Service (Linux)
The PaaS hosting target for ASP.NET Core apps that have been successfully ported to cross-platform .NET — no IIS-specific dependencies, no Windows-only libraries left. The default recommendation once an app clears the modernization bar in [L05](./lessons/L05-migrating-the-application.md).

### App Service Windows Containers
The PaaS hosting target ("Web App for Containers" on Windows) for apps that keep Windows-specific dependencies — full .NET Framework, IIS modules, COM interop, Windows auth quirks — and either can't or won't be ported to cross-platform .NET in this phase. A real, currently-supported, good default for lift-and-shift of legacy ASP.NET Framework apps that need containerization without a full rewrite.

### Azure Container Apps
A serverless container hosting platform — and a hard negative for legacy .NET Framework migration: **Container Apps does not support Windows containers**, only Linux/x86-64 images, and there's no roadmap commitment that it ever will. Do not recommend Container Apps as a target for an unported .NET Framework or other Windows-container workload; the options for that workload are App Service Windows Containers, Windows VMs, or AKS with Windows node pools. This is a mistake worth calling out explicitly because it looks like it should just work.

### BackgroundService
The modern ASP.NET Core hosted-service base class that replaces Windows Services as the pattern for long-running background work once an app moves off .NET Framework — a Windows Service's `OnStart`/`OnStop` lifecycle becomes a `BackgroundService`'s `ExecuteAsync`, and the app stops being something that needs `sc.exe` and a service account to run.

### Cloud Adoption Framework — see [Cloud Adoption Framework (CAF)](#cloud-adoption-framework-caf)

### Management group
The organizational container above subscriptions in Azure's resource hierarchy, used to apply policy and access control across many subscriptions at once — the mechanism that makes "policy guardrails enforced from day one" actually enforceable rather than aspirational. Part of the platform landing zone's structure, decided once, expensive to restructure later.

### Platform landing zone
See [Landing zone](#landing-zone) — the shared foundation layer (typically one per Entra tenant): management groups, connectivity, identity, and policy that every application landing zone builds on top of.

### Policy guardrail (Azure Policy)
An automated rule enforcing a standard across an Azure environment — required tags, disallowed resource types, mandatory encryption settings — applied at the management group or subscription level as part of the landing zone. The value is catching violations at deployment time instead of during an audit eighteen months later; the mistake is writing policies after the estate already has hundreds of untagged resources and treating remediation as a quick follow-up task.

### Subscription topology
The plan for how workloads are organized across Azure subscriptions — by environment, by business unit, by workload, some mix — decided as part of the landing zone, not improvised per application as migrations land. A topology retrofitted after dozens of applications are already live in ad hoc subscriptions is one of the more expensive kinds of cloud technical debt to unwind.

### Tagging strategy
The convention for labeling Azure resources with metadata (owner, cost center, application, environment) used for cost allocation, access scoping, and just finding things later. Worth enforcing from day one via policy rather than retrofitting, because the alternative is a six-month-old estate where nobody can answer "whose is this" without opening a support ticket.

### Well-Architected Framework (WAF)
Microsoft's five-pillar design-review lens — Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency — used to evaluate an architecture or a migration decision, not as a one-time checklist to tick off before sign-off. Applied well, it's the tool you use in a design review to ask "what happens to Reliability if we choose Rehost here" before the decision is made; applied badly, it's a document produced after the architecture is already fixed, to justify what was already decided.

### Windows VM (IaaS)
The fallback hosting target when an app's Windows dependencies are deep enough that even App Service Windows Containers isn't a fit — full infrastructure control, full infrastructure ownership, the most on-prem-like of the Azure hosting options and appropriate when that's genuinely what the app needs rather than a default reached for out of unfamiliarity with the PaaS options.

## Cutover & operations

### Cutover window
The bounded time slot allocated for the actual cutover event — long enough for the runbook's steps plus a margin, short enough that the business tolerated it. A cutover plan that's still executing steps when the window closes forces the two-hours-in-and-behind decision the runbook should have a pre-written answer for. See [L09](./lessons/L09-cutover.md).

### DNS TTL
Time-to-live on a DNS record — lowered days ahead of cutover so that when the record is flipped to point at the new environment, clients pick up the change quickly instead of caching the old answer for hours. Forgetting to lower TTLs ahead of time is one of the most common, entirely avoidable cutover-day surprises: the cutover technically succeeded and half of traffic is still hitting the old system for the next six hours.

### Quiesce
Bringing a system to a stable, no-new-writes state in preparation for a final sync — the first step of the standard cutover sequence (quiesce, final sync, flip, verify, open). Quiescing badly (missing a background job that's still writing, an integration still polling) is how a "final" sync turns out not to be final.

### Rollback plan
The pre-written, rehearsed plan for reversing a cutover if it fails — including a pre-committed trigger condition and a named owner authorized to pull it, decided and written before cutover night, not improvised at 3am when sunk-cost thinking makes everyone reluctant to admit the migration isn't working. A rollback plan that only exists as an assumption ("we could always just switch back") is not a rollback plan.

### Rollback trigger
The specific, observable condition plus a clock that triggers the rollback plan — "if the control total doesn't match by 04:00, we roll back" — defined in advance precisely because a judgment call made in the moment, at 4am, by people who've invested the whole weekend in this cutover, systematically favors pushing forward over stopping. See [L08](./lessons/L08-dual-run-and-reconciliation.md) and [L09](./lessons/L09-cutover.md).

### RPO (Recovery Point Objective)
The maximum acceptable amount of data loss, measured as time — "we can lose up to five minutes of transactions" — a number that has to come from the business, not be assumed by the engineer, because it directly determines whether an offline migration's downtime window or an online migration's replication lag is acceptable.

### RTO (Recovery Time Objective)
The maximum acceptable time to restore service after a failure — distinct from RPO, which is about data loss, while RTO is about downtime. Both numbers should be pinned down before designing the cutover approach or the rollback plan, not treated as implicit "as fast as possible."

### Zero-downtime cutover
A cutover designed so end users never see an outage — genuinely achievable for some architectures (blue-green DNS flips with fully synced state, feature-flag-gated dark launches) and genuinely not for others (a database schema change that can't run concurrently with the old schema's writes). Be honest in the plan about which one this migration actually is; promising zero-downtime and delivering a five-minute blip erodes trust more than promising a five-minute window and hitting it. See [L09](./lessons/L09-cutover.md).

## Data safety & reconciliation

### Break
A discrepancy between the old and new system's data or behavior that exceeds the agreed tolerance — the word a wealth-management business owner will use, and the word you should use back to them, because "bug" undersells the financial-controls seriousness of a mismatched control total. Distinguishing a break from an expected difference (timestamp format, identity seed value, float rounding) is exactly what the tolerance definition exists to do. See [L08](./lessons/L08-dual-run-and-reconciliation.md).

### Control total
A business-level aggregate — total positions, total market value, count of open orders — used as a reconciliation check that's meaningful to the business owner, not just to engineers. A row-count match tells you the migration copied the right number of rows; a control-total match tells the business owner their numbers are still right. Both matter, and a regulated wealth-management engagement usually needs the control total signed off explicitly.

### Dual-read (shadow read / shadow traffic)
Replaying production reads against the new system alongside the old one and diffing the responses, without exposing the new system's output to real users — the lower-risk sibling of dual-write, because a read that produces a wrong answer just gets logged and compared, not committed anywhere. The standard way to build confidence in a new system's correctness before it takes any write traffic.

### Dual-write
Writing to both the old and new systems during a migration's overlap period — and a genuinely hazardous pattern, because two writes are not a transaction: partial writes, ordering differences, and non-idempotent operations can silently desynchronize the two systems in ways that look fine until reconciliation catches them, or worse, until it doesn't. Anyone proposing dual-write as the default approach should be asked how they're handling partial failure, not just told to "make sure both writes happen." See [L08](./lessons/L08-dual-run-and-reconciliation.md).

### Expected-difference list
The list of differences between old and new system output that are known, understood, and acceptable — timestamp precision, identity seed values, floating-point formatting — defined and signed off by the business owner before reconciliation starts measuring anything. A tolerance defined after seeing the actual numbers is not a tolerance, it's a rationalization for whatever discrepancy already showed up; the order of operations here is the entire point.

### Reconciliation
The first-class deliverable — not an afterthought — of comparing old and new systems for agreement: row counts, per-table checksums, business-level control totals, run on a recurring schedule rather than once at the end. In a regulated wealth-management context, the reconciliation pack is frequently the single most valuable artifact the migration produces, because it's the evidence that nothing was silently lost or altered. See [L08](./lessons/L08-dual-run-and-reconciliation.md).

```mermaid
flowchart LR
    A[Production traffic] -->|reads & writes| B[Old system]
    A -->|shadow reads / dual-write| C[New system]
    B --> D[Reconciliation job]
    C --> D
    D -->|within tolerance| E[Green: confirmed agreement]
    D -->|exceeds tolerance| F[Break: escalate to business owner]
```
*Dual-run reconciliation: agreement is measured continuously, not assumed from uptime.*

### Restore test
Actually restoring a backup on the target platform and measuring how long it took — not just confirming a backup job completed. A backup nobody has ever restored is a hope, not a recovery plan, and "we have backups" said in a go/no-go meeting should always be followed by "when did we last restore one, and how long did it take."

### Shadow traffic
See [Dual-read (shadow read / shadow traffic)](#dual-read-shadow-read--shadow-traffic) — production-derived traffic replayed against a system that isn't yet serving real users, purely to observe how it behaves under real-shaped load and data.

### Undetected migration failure
The failure mode worse than a corrupted migration — a migration that silently produced wrong data while every operational dashboard stayed green, because those dashboards measure availability, not agreement between old and new. The discrepancy surfaces at quarter-end, often after the source system has already been decommissioned and the easy comparison is gone. This is the argument for why reconciliation has to run on a schedule throughout the dual-run period, not as a single sign-off check before cutover. See [L08](./lessons/L08-dual-run-and-reconciliation.md).

## Cost & licensing

### Azure Hybrid Benefit
A licensing mechanism letting existing on-prem Windows Server or SQL Server licenses (with Software Assurance) offset the cost of equivalent Azure resources. Mention its existence and shape when discussing cost with a client; don't quote specific terms or savings percentages in a study guide, because licensing programs change and a stale specific number is worse than a qualitative description.

### Cost owner
The named person or team accountable for a workload's ongoing Azure spend after migration — a role that has to exist, explicitly, or the organization ends up with nobody watching the monthly bill, concludes "cloud is expensive," and never diagnoses that the real problem is running datacenter-era architecture at metered prices. See [L01](./lessons/L01-why-migrate-what-goes-wrong.md) and [L10](./lessons/L10-program-level-judgment.md). Companion: [cloud-cost-finops](../cloud-cost-finops/_index.md).

### Optimization backlog
The list of post-migration cost and performance improvements deferred under "lift and shift now, optimize later" — a defensible strategy in the moment that routinely stalls, because the optimization work was never separately funded or staffed and competes for attention against whatever's next on the roadmap. Treat this backlog as a real deliverable with an owner and a budget line, not a good intention.

### Reserved capacity
Committing to Azure compute or database capacity for a fixed term (one or three years) at a lower rate than pay-as-you-go, in exchange for reduced flexibility. Describe the shape (commit-for-discount, applicable once usage is predictable post-migration) qualitatively; specific discount percentages and terms change often enough that a study guide shouldn't commit to a number.

## Risk, compliance & governance

### Change management (ITIL sense)
The formal process for proposing, approving, and scheduling changes to production systems — the process a migration cutover has to plug into, often producing the change freeze and the change ticket lead times that determine when a firewall rule can actually get opened. An engineer used to moving fast in a startup context has to recalibrate around this in an enterprise engagement; the ticket queue is not optional friction, it's how the client avoids uncontrolled changes to systems that move money.

### Compliance comment / regulatory driver
A migration driver originating from a regulator's finding or a compliance requirement (a data-residency rule, an audit finding about DR posture) rather than a purely technical or cost motivation. Recognizing this as the real driver behind a stated business case matters because the acceptable tradeoffs are different — a regulatory-driven migration usually has much less flexibility on timeline or on what counts as "done" than a cost-driven one. See [L01](./lessons/L01-why-migrate-what-goes-wrong.md).

### Datacenter exit
A migration driver where a lease expiry or facility decommission sets the deadline before discovery has even happened — turning the project plan into a countdown rather than a sequence of dependent decisions. One of the most common real (versus stated) drivers behind a migration program, and one of the most common sources of a deadline that was never actually negotiable with the technical team. See [L01](./lessons/L01-why-migrate-what-goes-wrong.md).

### Data residency
The requirement that certain data stay within a specific geographic or jurisdictional boundary — a real constraint in wealth management and other regulated industries that shapes region selection, replication topology, and sometimes rules out certain PaaS services outright. Verify this requirement explicitly rather than assuming "Azure has a region near the client" satisfies it.

### DR (Disaster Recovery) gap
A finding that the current on-prem environment can't actually meet its own stated recovery objectives — often one of the real, unstated drivers behind a migration mandate, distinct from the stated business case of cost savings or modernization. Surfacing this honestly during discovery is more useful to the client than accepting the stated business case at face value. See [L01](./lessons/L01-why-migrate-what-goes-wrong.md).

### Occupational hazard (of migration work)
The category of risk to the engineer, not just the system — burnout from a countdown-driven timeline, the political exposure of being the messenger for a delayed cutover, the toll of being on the hook for a 3am rollback decision. Naming this explicitly matters because migration engagements have a way of treating relentless urgency as normal instead of as a sign the plan itself is broken. See [occupational-hazards](../occupational-hazards/_index.md) and [L01](./lessons/L01-why-migrate-what-goes-wrong.md).

### Regulated industry constraint
The general category of constraints a wealth-management (or similarly regulated) client operates under — audit trails, data residency, transaction integrity guarantees, retention requirements — that shape acceptable migration approaches beyond pure technical feasibility. A dual-write pattern that would be an acceptable risk at a consumer startup can be an unacceptable one at a firm that cannot lose or misstate a single client transaction; calibrate risk tolerance to the client's actual regulatory exposure, not to general engineering instinct. Companion: [privacy-compliance-law](../privacy-compliance-law/_index.md).

### Risk register
The living list of identified migration risks, their likelihood, impact, and mitigation owner — a program-management artifact worth actually maintaining rather than producing once for a steering committee deck and never updating. Companion: [risk-management](../risk-management/_index.md).

### Technical debt (migration context)
Architectural or code shortcuts inherited from the source system that a Rehost migration carries forward unchanged, versus what a Refactor migration gets a chance to address. Calling out technical debt honestly during the 6 R's decision — rather than discovering it mid-migration — is part of what makes the choice defensible to a sponsor later. See [L03](./lessons/L03-six-rs-real-decision.md).
