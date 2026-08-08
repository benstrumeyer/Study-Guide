Cloud Migration Modernization. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/high-level-lesson.md)
5. [Why Migrate What Goes Wrong](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/lessons/L01-why-migrate-what-goes-wrong.md)
6. [Discovery And Assessment](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/lessons/L02-discovery-and-assessment.md)
7. [Six Rs Real Decision](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/lessons/L03-six-rs-real-decision.md)
8. [Migrating The Database](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/lessons/L04-migrating-the-database.md)
9. [Migrating The Application](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/lessons/L05-migrating-the-application.md)
10. [Identity Networking Hybrid](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/lessons/L06-identity-networking-hybrid.md)
11. [Strangler Fig Incremental](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/lessons/L07-strangler-fig-incremental.md)
12. [Dual Run And Reconciliation](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/lessons/L08-dual-run-and-reconciliation.md)
13. [Cutover](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/lessons/L09-cutover.md)
14. [Program Level Judgment](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/lessons/L10-program-level-judgment.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/cloud-migration-modernization/dictionary.md)


Part 1. Index.

Cloud Migration & Application Modernization.

This is a consultant's field manual for moving enterprise.NET and SQL Server workloads into Azure. It's for engineers who will sit in a migration program, as an implementer, a tech lead, or the person brought in to tell a sponsor the truth about a timeline, not for architects designing greenfield cloud systems from scratch. It assumes you can already read a.NET codebase and operate a SQL Server instance; what it adds is the judgment for moving those things live, under a deadline, without losing data or nerve.

The reasoning here is cloud general, discovery, the 6 R's, dual run reconciliation, cutover discipline, and program level sequencing apply whether the target is Azure, AWS, or GCP. The worked examples are Azure and.NET specifically, because that's the concrete case this guide commits to.

What this deliberately does not cover: it is not a tour of Azure services (that's./azure/ index.md) and it is not a database schema evolution guide (that's./database migrations schema evolution/ index.md). This guide is about the migration event and the program around it, the decisions, the tooling as of now, and the discipline that separates a migration from an incident.

Start here./rubric.md, how competence in this domain is actually assessed, tier by tier./concepts.md, the core ideas underpinning every lesson, named once so lessons can build on them./high level lesson.md, the whole guide compressed into one pass./dictionary.md, terms, acronyms, and tool names defined precisely./tools.md, the current tool landscape, including what was retired and when./debug.md, what goes wrong in practice and how to diagnose it.

The ladder.

Companion guides./azure/ index.md, the services tour this guide assumes; go there for depth on any specific Azure service mentioned here./csharp dotnet/ index.md, the language and framework mechanics behind L05's.NET Framework to modern.NET work./sql server/ index.md, SQL Server internals and administration underlying the database targets discussed in L04./database migrations schema evolution/ index.md, schema change discipline for ongoing operation, distinct from the one time platform migration covered here./zero downtime operations/ index.md, the operational patterns that L07 and L09 lean on for keeping a system live during change./incident response/ index.md, the response discipline that a botched cutover (L09) turns into./risk management/ index.md, the framing for treating a migration program as a risk bearing endeavor, referenced from L01./design docs adrs/ index.md, how to write down and defend the 6 R's decision from L03./reading codebases/ index.md, the skill discovery (L02) depends on when the tooling's picture runs out./cloud cost finops/ index.md, the ongoing cost discipline that L01's "optimize later" failure and L10's cost ownership both point back to.


Part 2. Rubric.

Rubric, Cloud Migration & Application Modernization.

Rate yourself honestly. The test at every level is what you can do unaided, on a real inherited system, with someone watching.

One thing to notice as you read upward: the lower levels are about technique, can you run the assessment, can you port the project, can you write the reconciliation query. The upper levels are almost entirely about judgment and stakeholder handling, choosing what not to do, sequencing a portfolio, pre committing a rollback trigger, telling a sponsor the date is wrong while it is still early enough to matter. That is not a softening of the standard; on a migration program, the organizational skill is the senior technical skill, because the decisions it governs are the ones that cannot be undone. A level 9 who can only do the technique is a level 5.

Pair this with concepts for the route up.

Level 1, Aware.

Can do unaided: Name the six R's (Rehost, Replatform, Refactor, Repurchase, Retire, Retain) and explain each in a sentence. Describe why an organization might move to the cloud, datacenter exit, capacity, resilience, licensing, and distinguish IaaS, PaaS, and SaaS. Recognize that Azure Migrate, Azure DMS, and App Service exist and roughly what each is for.

Cannot yet do: Apply any of it to a specific application. Every answer is generic.

Observable vs. below: You have vocabulary. Someone can say "we're rehosting that one" and you know what happened rather than nodding.

Level 2, Oriented.

Can do unaided: Read an existing migration plan and follow it, what wave, what target, what tool. Explain what a landing zone is and that the current split is platform landing zone plus workload landing zones. Recite the Cloud Adoption Framework stages (Strategy becomes Plan becomes Ready becomes Adopt becomes Govern becomes Secure becomes Manage) and the five Well Architected pillars. Describe the three Azure SQL target shapes (Azure SQL Database, Managed Instance, SQL on VM) at the level of "which one is most like my current server".

Cannot yet do: Produce any of these artifacts. Spot when a plan is wrong.

Observable vs. L1: You can navigate someone else's plan without asking what a column means. You are useful in a standup.

Level 3, Assisting.

Can do unaided: Run a discovery/assessment pass with the Azure Migrate appliance and read the output. Produce a one page fact sheet for a single application, hosts, runtimes, dependencies, data stores, auth mechanism, batch jobs, owner. Run a SQL Server assessment on current tooling (the SSMS migration component; you know DMA retired July 2025 and Azure Data Studio retired February 28, 2026, and you do not reach for either). Execute a lift and shift of a single VM under supervision.

Cannot yet do: Trust your own inventory. You still miss the undocumented integration.

Observable vs. L2: You generate primary evidence instead of consuming someone else's. You've read a blocking finding rather than a summary count.

Level 4, Contributing.

Can do unaided: Take a.NET Framework project to SDK style, migrate packages.config to PackageReference, run the analyzers, and categorize findings into ports cleanly / needs work / must be rewritten. Correctly identify the hard stops on sight, WebForms, server side WCF.NET Remoting, AppDomains, System.Drawing.Common off Windows, and say what replaces each. Know.NET 10 is the current LTS and that.NET 8 and 9 both end support in November 2026. Move web.config settings to IConfiguration. Migrate a database offline with DMS and run row count validation.

Cannot yet do: Estimate the rewrite category with any accuracy. Handle the parts that need cross team coordination.

Observable vs. L3: You can change an application, not just move a server. Given a codebase you produce a categorized findings list rather than "it's a.NET Framework app".

Level 5, Independent on a single application.

Can do unaided: Own one non trivial application end to end: assess, choose a target (App Service Windows Containers vs. Linux vs. VM vs. AKS, and you never propose Azure Container Apps for a Windows container, because it does not support them), port the code, migrate the data, wire identity and networking, test, and cut over during a maintenance window. Convert a domain service account to a managed identity and fix every downstream grant it breaks. Debug a Private Endpoint DNS resolution failure. Write and run a reconciliation query set.

Cannot yet do: Handle a cutover that cannot take downtime. Sequence more than one application.

Observable vs. L4: Someone hands you an app and walks away, and it lands. You find the undocumented integration before cutover rather than during it.

Level 6, Low downtime and hybrid competence.

Can do unaided: Design and execute a near zero downtime database cutover, pick Log Replay Service or the Managed Instance link on the actual criteria (service tier, cutover tolerance, whether Business Critical is in play) and explain the choice, not just the mechanics. Design the hybrid period: what runs where, which calls cross the boundary, what the latency does to a chatty ORM, and what breaks if the link drops. Drive an ExpressRoute/VPN, firewall, and DNS change through the network team with enough lead time that it isn't on the critical path. Write a runbook someone else can execute.

Cannot yet do: Modernize a system that cannot be stopped. Prove correctness beyond "it looks fine".

Observable vs. L5: Downtime tolerance has become a design input you engineer against rather than a constraint you request an exception to. Your runbook has per step verification and owners.

Level 7, Incremental modernization.

Can do unaided: Run a strangler fig migration on a live system: choose a seam with a genuinely narrow data footprint, stand up the routing facade, run two implementations concurrently, manage shared data ownership during the overlap, and control exposure with feature flags and progressive rollout. Recognize and refuse the seam that would produce a distributed monolith. Keep the effort alive across quarters while the business ships features into the thing you're dismantling. Say out loud when the remainder is fine and further strangling is not worth funding.

Cannot yet do: Guarantee, with evidence a regulator would accept, that nothing was lost.

Observable vs. L6: You modernize without a stop the world event, and you can name the specific seam you rejected and why. Stopping is a decision you make deliberately, not a thing that happens to you.

Level 8, Provable data safety.

Can do unaided: Design and operate a dual run: dual write or dual read with comparison, shadow traffic replay and response diffing, scheduled reconciliation with per table checksums and business level control totals. Negotiate the expected difference list and the tolerance with the business owner, in writing, before measuring. Write a rollback plan with a pre committed observable trigger and a named owner. Restore a backup on the target platform and know the measured restore time rather than the SLA. Produce the single number a sponsor can look at to believe the migration is safe.

Cannot yet do: Run the night. Sequence a portfolio.

Observable vs. L7: You can prove a migration was lossless to someone who is paid to disbelieve you. You define tolerance before you see the numbers, the tell that separates this from rationalizing a discrepancy after the fact.

Level 9, Owns the cutover.

Can do unaided: Own a high stakes cutover for a critical system in a regulated firm. Write the runbook, rehearse it against production like data until timings stabilize, negotiate the freeze, set the go/no go criteria in writing before the meeting, and chair it. Run the night: sequence, comms, per step verification, and the pre written decision tree for being two hours into a four hour window and behind. Call rollback on the trigger, against sunk cost pressure from people senior to you, without drama. Then hold the system through the first month end and quarter end and only then declare it done.

Cannot yet do: Set the program's shape. You execute a plan superbly; you did not choose the waves.

Observable vs. L8: Under time pressure at 3am you execute a written decision rather than improvising, and you are willing to be the person who says "we're rolling back" when everyone wants to press on. Your cutovers are boring, and that is on purpose.

Level 10, Program judgment.

Can do unaided: Shape a migration program. Sequence a portfolio into waves from real dependency clusters; pick a pilot that is visible enough to matter, small enough to survive, and owned by someone who wants it to succeed. Insist the platform and workload landing zones, subscription topology, policy guardrails, and tagging land before wave one, and defend that against pressure to start moving things. Give cost a named owner and treat it as an operating discipline rather than a business case that ends at signature. Say no to modernization that isn't worth it and make the case stick. Walk into an inherited program and be genuinely useful in two weeks, by finding the applications the plan is wrong about, not by rewriting the plan. And have the timeline conversation in month two with evidence, options, and a recommendation, rather than in month nine with an explanation.

Cannot yet do: Nothing within this guide's scope. The remaining growth is domain depth in the business you're migrating.

Observable vs. L9: Your best decisions are the ones you talk the organization out of, the app not migrated, the rewrite not funded, the date renegotiated early. You are measured on the program's outcome rather than on your applications, and a sponsor asks for your read before deciding, not after.


Part 3. Concepts.

Concepts, Cloud Migration & Application Modernization.

This is a guide about the work, not about a product. A migration program is a piece of applied engineering wrapped in a much larger piece of applied organizational politics: somebody above you signed a datacenter exit, somebody beside you owns an application nobody has documented since 2014, and somebody below you is going to be paged at 3am on cutover night. The technical skill is necessary and insufficient. What separates a person who is useful on a migration from a person who is merely present is the ability to look at a portfolio of inherited applications and say, with defensible reasoning, this one we retire, this one we lift as is, this one we take apart over six months, and here is the order, and here is what we do when it goes wrong.

The reasoning here is cloud general. The 6 R's, discovery and dependency mapping, the strangler fig, dual run reconciliation, cutover discipline, those transfer to any cloud, any decade. The worked examples are deliberately Azure and.NET, because that is the engagement this guide is written for: on prem Windows/IIS/.NET Framework applications and SQL Server databases inside a regulated wealth management firm, moving into Azure. Where a concept has an AWS analogue, you'll get a parenthetical, not a comparison chapter.

One vocabulary warning before you start, because it will make you look sloppy in a room: Microsoft uses six R's. AWS uses seven. AWS added Relocate (VMware style infrastructure moves). Microsoft's own guidance does not use that term for Azure native migrations. If you have read the AWS guide, do not carry Relocate across.

Companion guides. This guide leans hard on others and does not repeat them: SQL Server and database migrations & schema evolution for the data tier; zero downtime operations for cutover mechanics; C /.NET and IIS for the application tier; cloud native architecture, cloud design patterns, and cloud cost & FinOps for the target state; web auth and secrets management for identity plumbing; risk management, estimation, and engineering communication for the half of the job that isn't code. Start with the rubric, read the high level lesson for the shape of it, keep the dictionary open, and use tools and debug as references rather than reading them front to back.

Rung 1, Beginner Why organizations migrate, and what actually goes wrong.

Cluster: The stated driver versus the real driver. Datacenter lease expiry, hardware refresh cycles, licensing pressure, capacity ceilings, disaster recovery gaps, an acquisition, a regulator's comment, or an executive who wants "cloud" on a board slide. The gap between the business case as written and the constraint as lived. Why "lift and shift now, optimize later" is a reasonable strategy that almost always stalls at later, and what makes the difference. The external shape of a migration program: waves, a landing zone workstream, an application workstream, a data workstream, a network workstream, and a program manager holding a spreadsheet you will come to know intimately.

Handle: For any application you can name, write three sentences: what would actually happen to the business if this app were unavailable for a working day, who would be the first person to notice, and what the real reason is that it is on the migration list. If you cannot answer the third one honestly, you have found the first thing to go ask about.

Migrations fail in ways that have almost nothing to do with the cloud. They fail because the deadline was set by a lease expiry before anyone did discovery, so the plan is a countdown rather than a sequence. They fail because "lift and shift then optimize" moves the cost problem into a monthly bill nobody owns, and the optimization budget was never separately funded, so the organization now pays cloud prices for datacenter architecture and concludes cloud is expensive. They fail because a single undocumented nightly job on a server nobody inventoried was feeding a report the compliance team files quarterly.

Understanding this from the outside, before you touch a tool, is what lets you ask useful questions in week one instead of month four. A migration is a change program with a technical payload. If you only see the payload, you will be surprised by everything that actually determines the outcome. See risk management and occupational hazards.

becomes L01

Rung 2, Novice Discovery and assessment, you cannot migrate what you cannot see.

Cluster: Building an application inventory that is more than a spreadsheet of server names. Agent based versus agentless discovery. The Azure Migrate appliance: what it collects from VMware/Hyper V/physical/AWS/GCP estates, performance history based right sizing, readiness reporting, and cost projection. Dependency mapping, network flow based and its blind spots. The undocumented integrations that bite: scheduled tasks, file drops on a share, a linked server, a hard coded IP, an SSIS package, a service account with a password last rotated by someone who left. Classifying every application on two axes: business criticality and technical fitness for the cloud.

Handle: Take one application and produce a one page fact sheet: hosts, runtime versions, inbound and outbound dependencies, data stores, authentication mechanism, batch jobs, and named business owner. Then go find one thing on it you got wrong. There will be one.

Discovery is the rung where over confidence is most expensive and most invisible. Tooling gives you an excellent picture of servers and a mediocre picture of applications. Azure Migrate will tell you a VM talks to port 1433 on another VM; it will not tell you that the connection is a linked server used by exactly one month end process, which is precisely the fact that will blow up your wave plan. Automated discovery is the floor, not the ceiling, the ceiling is a human conversation with the person who has run the thing for nine years.

The classification step is where discovery turns into a plan. Business criticality decides your tolerance for downtime and how much reconciliation rigor you need. Technical fitness decides which of the 6 R's is even available. Without both, every subsequent decision is a guess. Note also that the current Azure Migrate hub has grown beyond servers, Azure Files assessments for SMB/NFS share planning and SAP system discovery have landed in recent releases, and that Movere, the separately acquired discovery service, was retired in March 2024; discovery now lives in the Azure Migrate appliance. See reading codebases for the same skill pointed at source.

becomes L02

Rung 3, Novice The 6 R's as a real decision, not a slide.

Cluster: Rehost, replatform, refactor/re architect, repurchase, retire, retain, Microsoft's six, and the historical lineage (Gartner's five in 2010, AWS's six in 2016, AWS later reaching seven with Retain and Relocate; Azure stayed at six). How to actually pick per application rather than per portfolio. The decision inputs: remaining useful life, rate of change, coupling, licensing exposure, team capability, and the deadline you were handed. Why retire is routinely the highest ROI outcome and almost nobody proposes it. Why retain is a legitimate engineering answer and not a failure. Documenting and defending the choice to a business sponsor who has heard the word "refactor" and thinks it means "late".

Handle: Take five applications from an inventory and assign an R to each, with a two line written justification and the one fact that would change your mind. Then present the retire recommendation to someone and survive the conversation.

The 6 R's are trivially memorized and routinely misapplied. The common failure is portfolio level uniformity: a program declares "we are rehosting everything" because it is schedulable, and inherits a decade of on prem architecture into a metered environment. The opposite failure is a program that declares "we are modernizing" and discovers eighteen months later that it has rewritten four applications and moved none.

The rung exists because the R is the contract between engineering and the business. Rehost buys speed and defers cost. Refactor buys running cost and agility and spends calendar. Repurchase changes the org's process, not just its infrastructure, and that is a business decision wearing an engineering hat. Retire is free capacity, every app you kill is one you never migrate, never test, never cut over, never pay for, and it is under proposed because nobody gets credit for deletion and someone always says "but what if we need it." Learn to make that case with data: last login, last write, last invocation. See design docs & ADRs and backend architecture tradeoffs.

becomes L03

Rung 4, Intermediate Migrating the database, the hardest and most consequential piece.

Cluster: Choosing a target: Azure SQL Database, SQL Managed Instance, or SQL Server on an Azure VM, and what each one costs you in compatibility (SQL Agent, cross database queries, CLR, linked servers, Service Broker, filestream). Compatibility assessment on the current tooling: the Data Migration Assistant retired July 2025 and the assessment now lives in the SSMS migration component; Azure Data Studio and its Azure SQL Migration extension retired February 28, 2026, so any guidance you read describing that path is stale. Azure Database Migration Service (DMS) as the surviving backend service, with Azure Data Factory and a Self Hosted Integration Runtime behind the schema+data workflows. Offline versus online migration. Log Replay Service (source stays online, continuous log replay, sub five minute cutover) versus the Managed Instance link (distributed Always On availability groups, near real time, the only online path to the Business Critical tier), two tools, chosen by tier and cutover tolerance. And then the part that matters most: proving that what arrived equals what left.

Handle: Run an assessment against a real SQL Server, read the blocking findings rather than the summary, pick a target tier with a written reason, and write the reconciliation queries, row counts, checksums per table, and a business level control total, that you would run at cutover.

This is the rung where a mistake is permanent. An application you migrate badly can be rolled back. A dataset you migrate badly and then accept writes against for two days cannot. In a regulated firm, a wealth manager, say, where every transaction is a client's money and a reportable record, "we lost a few rows" is not an incident, it is a regulatory event.

The tooling churn here is genuinely disorienting and worth learning precisely, because it is a live differentiator: most course material and most engineers still reach for DMA and Azure Data Studio, both of which are now gone. The defensible current posture is SSMS for assessment and migration tooling, Azure DMS for the service, VS Code with the MSSQL extension for query and development work, Azure Arc and Azure Migrate for the estate view, and LRS or MI link for low downtime cutover to Managed Instance. Depth on the underlying mechanics lives in SQL Server, database migrations & schema evolution, and database internals.

becomes L04

Rung 5, Intermediate Migrating the application.NET Framework to modern.NET.

Cluster: What "modernization" concretely means for most of this work: getting a.NET Framework 4.x app onto modern.NET. Target selection.NET 10 is the current LTS (released Nov 2025, supported through Nov 2028) and.NET 8 and.NET 9 both end support Nov 10, 2026, so.NET 10 is the only sane new target.NET 9 was never LTS. The tooling shift: the free.NET Upgrade Assistant is being deprecated and de emphasized in favor of the GitHub Copilot app modernization agent shipped with Visual Studio, which is gated behind paid Copilot SKUs, a genuine controversy and a real budget gotcha. packages.config to PackageReference, SDK style csproj, web.config to IConfiguration, and the analyzers that tell you what breaks. The hard stops that need a rewrite and not a shim: WCF server side (CoreWCF as an explicit bridge, or rewrite to gRPC / ASP.NET Core Web API), WebForms (no equivalent exists, a front end rewrite to Razor Pages, Blazor, or MVC), AppDomains (AssemblyLoadContext covers isolation, not the security/remoting model).NET Remoting (retire), and System.Drawing.Common, Windows only since.NET 6, replaced by SkiaSharp or ImageSharp. Hosting: App Service, containers, or VMs, and the hard negative that Azure Container Apps does not support Windows containers and has no roadmap commitment to. In proc session state, file system and registry assumptions, and Windows Services becoming background workers.

Handle: Take one.NET Framework project, convert it to SDK style, run the analyzers, and produce a categorized list: ports cleanly / needs work / must be rewritten. Then estimate the third category honestly.

The reason this rung is intermediate rather than advanced is that the mechanics are learnable in a week. The reason it defeats people is that the mechanics are only the visible half. The invisible half is the dependency you cannot upgrade because it is a vendor DLL, the COM interop that pins you to Windows, the "temporary" file share the app writes to, and the authentication model that assumes the process runs as a domain account.

The hosting decision follows directly from those findings. An app rewritten to ASP.NET Core and genuinely cross platform can target App Service (Linux) or Container Apps. An app that keeps IIS specific modules, full framework dependencies, COM interop, or Windows authentication quirks belongs on App Service Windows Containers, or a Windows VM, or AKS with Windows node pools, never Container Apps. Getting that negative wrong wastes a sprint and some credibility. See C /.NET, IIS, and Docker.

becomes L05

Rung 6, Intermediate Identity, networking, and hybrid connectivity.

Cluster: The plumbing that decides whether the migrated app can talk to anything at all. On prem Active Directory to Microsoft Entra ID (formerly Azure Active Directory): synchronization, hybrid join, Kerberos and Windows Authentication that does not follow the app to PaaS, and Entra Domain Services when it must. Service accounts to managed identities, and the SQL side grants that follow. Site to site VPN versus ExpressRoute and why the choice is usually the network team's, not yours. Private Endpoints, and the DNS resolution problem they create, private DNS zones, conditional forwarders, and split horizon resolution that works from Azure and not from the office, or the reverse. NSGs, route tables, firewall change tickets, and the lead time on each. The hybrid period, when half the system is in each place and every call crosses a boundary that used to be a backplane.

Handle: Draw the actual packet path for one call, user to app to database to the on prem service it still depends on, naming every hop, every name resolution step, and every firewall that must permit it. Then find the hop you forgot.

This rung produces the largest gap between "the migration is done" and "the migration works". Applications that ran happily on a flat corporate LAN with implicit Windows Authentication and unrestricted internal routing arrive in an environment where every one of those assumptions is now an explicit, ticketed, audited configuration. Nothing about this is intellectually hard. All of it is slow, cross team, and on the critical path, which is why it is the most common cause of a slipped cutover date.

Identity is the sharpest edge. Windows Authentication is not a thing you carry to App Service; the migration from a domain service account to a managed identity changes how the app authenticates to SQL, to storage, to queues, and to the next service along, and each of those is a separate grant, a separate test, and a separate way to be broken in production only. Latency is the second edge: a chatty ORM that made two hundred round trips over a 0.2ms LAN is a different application over a 15ms hybrid link. See web auth, authorization, secrets management, and distributed systems.

becomes L06

Rung 7, Advanced The strangler fig and incremental modernization.

Cluster: Modernizing a system you are not allowed to stop. The facade or routing layer that fronts old and new, reverse proxy, Application Gateway, Front Door, or an in process router, and how routing decisions get made (by path, by tenant, by user cohort, by header). Finding a seam worth extracting: a bounded capability with a narrow data footprint and a clear owner. Running two implementations of the same behavior simultaneously and keeping them correct, including shared state and shared database ownership during the overlap. Feature flags, dark launches, and progressive rollout as the control surface. The anti patterns: the distributed monolith you get by extracting the wrong seam, the facade that becomes permanent infrastructure, the migration that runs out of political capital at 60%. And the underrated skill of knowing when to stop, when the remaining monolith is stable, cheap, and fine, and further strangling is engineering as self expression.

Handle: For one real system, name the seam you would extract first, the routing rule that would send traffic to it, the data you would have to share during the overlap, and the specific condition under which you would revert.

The strangler fig is quoted constantly and executed rarely, because the hard part is not the pattern, it is sustaining it across quarters while the business keeps asking for features in the thing you are dismantling. Every extraction is a period during which the system is more complex than either the before or after state, and you must plan for that period to be long.

The judgment content of this rung is seam selection and stopping. Pick a seam with heavy shared data and you get two services that must coordinate on every write, worse than the monolith, and much harder to explain. Pick a low value seam and you spend six months proving nothing. Pick well, a genuinely separable capability with a real business boundary, and you get an early win that funds the rest, which matters more politically than technically. See domain driven design, microservices, feature flags & entitlements, and cloud design patterns.

becomes L07

Rung 8, Advanced Data safety, dual run, and reconciliation.

Cluster: The discipline that separates a migration from an incident. Dual write (and its failure modes, partial writes, ordering, idempotency, and the fact that two writes are not a transaction) versus dual read with comparison. Shadow traffic: replaying production reads against the new system and diffing responses without exposing users to them. Reconciliation as a first class deliverable, row counts, per table checksums, business level control totals (total positions, total market value, count of open orders), and reconciliation on a schedule rather than once. Defining tolerance before you measure: which differences are expected (timestamps, identity seeds, float formatting) and which are a break. The rollback plan written and rehearsed before cutover, with a trigger condition defined in advance and an owner named. And backups you have actually restored, on the target platform, with a measured restore time.

Handle: Write a reconciliation pack for one dataset: the queries, the expected difference list, the tolerance, the schedule, and the single number a business sponsor can look at to believe the migration is safe.

This is where an engineer becomes trustworthy with other people's money. Everything up to here is about moving things. This rung is about proving they moved intact, in a way that survives an auditor, a regulator, or a client asking why their statement changed. In a wealth management context, the reconciliation pack is often the most valuable artifact the migration produces, and the thing that gets you invited into the next room.

The most common real failure is not a corrupted migration, it is an undetected one. Data moves, nobody defines what "correct" means, dual run runs for two weeks producing green dashboards that measure availability rather than agreement, and a discrepancy surfaces at quarter end when the source system is already decommissioned. Tolerances defined after you see the numbers are not tolerances, they are rationalizations. Define them first, in writing, with the business owner's signature on the expected difference list. See zero downtime operations, test data management, testing strategy, and privacy & compliance law.

becomes L08

Rung 9, Expert Cutover.

Cluster: The runbook, every step, numbered, timed, owned, with a verification per step and no step whose instruction is "migrate the database". The rehearsal, run against production like data until the timings stop moving. The change freeze, and negotiating its length with people who don't want one. The go/no go meeting: who attends, what the criteria are, and the fact that the criteria must be written before the meeting or they will be argued during it. Sequence: quiesce, final sync, flip, verify, open. DNS TTLs lowered days ahead. Comms, who is told what, when, and by whom, including the client facing message. The rollback trigger defined in advance as an observable condition and a clock, not a judgment call at 2am. Zero downtime patterns where they apply, and honesty where they don't. What to do when you are two hours into a four hour window and behind schedule, the decision tree you wrote in advance for exactly this. And the week after, when the real bugs surface: the month end job, the quarterly report, the integration nobody tested because it only runs on the 15th.

Handle: Write a full cutover runbook for one system, rehearse it end to end against a copy, record the actual per step timings, and rewrite the plan around what the rehearsal told you instead of what you assumed.

Cutover is the rung where composure is a technical skill. The engineering is largely done; what is being tested is whether you built enough structure in advance that the night is boring. Boring is the goal. A cutover that requires improvisation was under planned, and the improvisation will happen at the hour when everyone is worst at it.

Two things distinguish people who are good at this. First, the rollback trigger is pre committed: "if the reconciliation control total does not match by 04:00, we roll back", a clock and a condition, not "we'll see how it looks", because at 04:00 everyone has sunk cost brain and will argue for pressing on. Second, they plan for the days after. The migration is not done at go live; it is done after the first month end, the first quarter end, and the first full cycle of every batch process the system participates in. Declaring victory at go live is how a successful cutover becomes a failed migration. See release management, incident response, and SRE reliability engineering.

becomes L09

Rung 10, Master Program level judgment.

Cluster: Sequencing a portfolio rather than executing an application. Wave planning driven by dependency clusters, not alphabetical order. Pilot selection, visible enough to matter, small enough to survive, owned by someone who wants it to work, and the political value of an early win. Landing zones as a prerequisite rather than a parallel workstream: the platform landing zone (typically one per Entra tenant) plus application/workload landing zones (many, one per workload), management groups, subscription topology, policy and guardrails, and the Cloud Adoption Framework lifecycle, Strategy becomes Plan becomes Ready becomes Adopt becomes Govern becomes Secure becomes Manage, with landing zones living in Ready. The Well Architected Framework's five pillars (Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency) as a design review instrument rather than a checklist. Cost as an ongoing operational discipline with a named owner, tagging enforced from day one, and reserved capacity and hybrid licensing decisions treated qualitatively because the terms change. When not to modernize. How to be genuinely useful in your first two weeks on an inherited program. And the honest conversation about timelines, delivered early enough to be useful rather than late enough to be an excuse.

Handle: Given a portfolio and a fixed end date, produce a wave plan: which applications, in which order, with the dependency reasoning, the pilot named and justified, the landing zone prerequisites that must land before wave one, and the specific assumption most likely to break the schedule.

This rung is where the job stops being technical. The decisions that determine whether a migration program succeeds are made before any application moves: whether the landing zone was designed or accreted, whether the waves respect real dependency clusters or a spreadsheet's sort order, whether cost has an owner, and whether the first thing you moved was chosen to build confidence or because it happened to be easy.

The hardest single skill here is the timeline conversation. Migration dates are usually set from an external constraint, a lease, a contract, a regulator, before anyone has done discovery, which means the plan is almost always optimistic and everyone half knows it. The valuable engineer is the one who converts that unease into a specific, evidenced statement early: these four applications will not make the date, here is the evidence, here are three options, and here is what I recommend. Delivered in month two that is leadership. Delivered in month nine it is an excuse. The same applies to when not to modernize: a stable, cheap, low change application that works is not a modernization candidate just because it is old, and being the person who says so, and can defend it, is worth more than another rewrite. See estimation, engineering communication, cloud cost & FinOps, and processes.

becomes L10


Part 4. High Level Lesson.

Cloud Migration & Application Modernization, High Level Lesson.

Orientation: what this guide is actually for.

You are prepping for a contract inside a Wealth Management firm whose job description says "support migration of existing enterprise applications to the Azure Cloud" and asks for "familiarity with enterprise scale application modernization initiatives." Translate that sentence honestly: somewhere in that firm there is a rack of Windows Server boxes running IIS and.NET Framework 4.x apps against SQL Server, a datacenter lease or hardware refresh forcing a decision, and a program manager with a spreadsheet trying to get all of it into Azure without losing a transaction, a client relationship, or a weekend.

This guide is about that work, not about a product. The reasoning ladder (the 6 R's, discovery and assessment, the strangler fig, cutover discipline, reconciliation) is cloud general; it applies whether the target is Azure, AWS, or GCP. But the worked examples are deliberately Azure and.NET, because that is the actual engagement. Where Azure has a direct AWS analogue worth knowing, you'll get one short parenthetical, this is not a cloud comparison guide.

A migration project is at least half organizational. You will inherit systems nobody fully documented, work for a business owner who is nervous about a system that has run unattended for eight years, operate against a deadline someone else set (often a datacenter lease expiry, not an engineering estimate), and answer to a regulated firm that cannot tolerate a lost or duplicated transaction. The technical skills in this guide, right sizing a SQL Managed Instance, porting a WCF service, matter. But the judgment calls around them (which app to retire, when to stop modernizing, how to run a go/no go meeting) are what actually separate someone useful on this kind of program from someone who just knows the tool names. Read for both.

Ten parts follow, one per rung. Read start to finish once, then use it for voice Q&A, ask yourself "what would I say if asked about the 6 R's on a call" and check your answer against Part 3.

Part 1, Why organizations migrate, and what actually goes wrong.

Nobody wakes up and decides to migrate to the cloud for its own sake. There is always a forcing function, and the forcing function is rarely the one written in the kickoff deck. The stated business case usually reads like "cloud enablement," "digital transformation," or "improved agility." The real driver is one or more of: the datacenter lease is expiring and the landlord won't renew on the old terms; the hardware under the racks is out of warranty and the vendor stopped selling parts for it; a software licensing model changed and staying on prem got dramatically more expensive; the applications are hitting a capacity ceiling nobody wants to solve with another rack; disaster recovery posture is inadequate and an auditor or regulator said so; the firm got acquired or is acquiring someone and needs one infrastructure instead of two; or an executive simply mandated it after reading about what a competitor did.

Why the gap matters to you as an engineer: the stated case tells you what slides get shown to the board. The real driver tells you what will actually break the schedule. If the real driver is a lease expiring on a fixed date, discovery, assessment, and remediation all have to fit inside a countdown that was set before anyone looked at what's actually running in that datacenter, the plan is a countdown, not a sequence. If the real driver is a regulatory finding about disaster recovery, the audit deadline will trump architectural elegance every time, and your best contribution is often the boring, provably compliant path rather than the interesting one.

"Lift and shift now, optimize later" is a legitimate strategy, moving a workload as is onto Azure infrastructure (an IaaS VM, usually) to get out of the datacenter fast, with the intent to refactor for cloud native cost and performance patterns afterward. It is defensible because discovery under deadline often leaves no time for anything else, and getting out of a closing datacenter on schedule is itself a win. Where it routinely goes wrong is "later." The optimization phase was never separately funded, it existed only as a bullet point in the original business case, with no line item, no assigned team, and no calendar date. Once the migration program declares victory and disbands, there is no one left whose job is to right size the VM, move the always on background job to a scheduled Function, or reserve capacity for a workload running 24/7. Six months later, someone in finance notices the Azure bill is larger than the old datacenter budget and concludes "cloud is expensive", without noticing that what's actually running is on prem architecture billed at metered, pay as you go rates instead of amortized hardware. That conclusion then poisons appetite for the next phase of the same program. If you take one thing from this section into an interview: lift and shift is a legitimate first move, but only if someone can point to the specific budget line, owner, and date for the optimization pass that follows. If nobody can, say so, that's a real risk, not pessimism.

Externally, a migration program has a recognizable shape regardless of company: it runs in waves (groups of applications migrated together, usually clustered by dependency or by business unit), and it splits into workstreams, a landing zone workstream building the Azure platform foundation, an application workstream doing the actual per app migration work, a data workstream handling databases and data pipelines, and a network workstream handling connectivity, DNS, and firewall changes. All of it rolls up to a program manager holding a spreadsheet tracking wave assignments, application status, and blocking dependencies across workstreams.

The failure modes that actually sink these programs are rarely technical in the way people expect. The deadline is set by a lease expiry before discovery even happens, so the "plan" is really a countdown with technical work stuffed in wherever it fits, and any surprise discovered mid program (a database with an undocumented dependency, an app nobody remembers the owner of) doesn't get more time, it gets less quality. The other classic: the undocumented nightly job that has quietly fed a quarterly compliance report for years, discovered only when it stops running after cutover and someone in compliance asks where their numbers went. Nobody owned it, nobody tested it, and it wasn't on any application inventory because it wasn't really "an application", it was a scheduled task on a file share that a departed employee set up once and never told anyone about.

The most useful frame to hold as an engineer: a migration is a change program with a technical payload, not a technical project with some change management bolted on. The org chart, the deadline pressure, the audit trail, and the nervous stakeholders are not distractions from the "real" engineering work, they are the actual shape of the job, and the technical work happens inside them.

See also: risk management, occupational hazards.

Part 2, Discovery and assessment: you cannot migrate what you cannot see.

Before you can decide anything about how to migrate an application, you have to know it exists, what it depends on, and how critical it actually is to the business, as opposed to how critical someone believes it to be from memory. An application inventory that is just a list of server names and IP addresses is worthless for migration planning. A usable inventory ties every server and service to a named business application, a named business owner, a criticality rating, and everything it talks to.

The primary Azure tool for this is the Azure Migrate appliance, a lightweight VM (or set of VMs) you deploy into the source environment that performs discovery. It supports both agentless discovery (reading configuration and performance data without installing anything on target machines, which matters when you can't touch production servers) and agent based discovery (installing a collector on each machine for deeper process and dependency level visibility) across VMware, Hyper V, physical servers, and even other clouds, AWS and GCP estates can be inventoried the same way if the firm is consolidating from multiple providers. Note that Movere, a separate discovery and analytics product Microsoft once sold alongside this, was retired March 1, 2024, its capability now lives inside Azure Migrate's own appliance; don't mention Movere as a current option on a call. Azure Migrate has also picked up newer capabilities worth knowing: Azure Files assessments, which plan SMB and NFS file share migrations, and import based SAP system discovery (currently in public preview), which lets a firm inventory an SAP estate without deploying live discovery agents against it.

Azure Migrate performs right sizing based on actual performance history rather than nameplate specs, it watches CPU, memory, disk, and network utilization over a collection window and recommends a target VM size or SQL tier based on what the workload actually uses, not what the original hardware happened to have installed. It produces readiness reports (will this VM boot and run on Azure as is, and what blocks it if not) and cost projections based on the right sized recommendation.

Dependency mapping, usually built from captured network flow data, tells you which machines talk to which other machines, on which ports, and how often. This is valuable and also has real blind spots you need to describe honestly on a call. The tool shows you a TCP connection on port 1433 between two servers; it does not tell you that connection is a linked server query that only fires once a quarter during month end close. Traffic based dependency mapping is a floor, not a ceiling, it tells you what happened during the observation window, and month end, quarter end, and year end processes routinely don't happen during a two week discovery window.

The integrations that actually bite during a migration are rarely the ones on an architecture diagram. Watch for: scheduled tasks (Windows Task Scheduler jobs running scripts nobody remembers writing), file drops on shares (a job writes a file, something else polls it, neither side shows up as a "dependency" unless both machines happen to be watched at the right moment), linked servers in SQL Server (a query on Server A silently pulling from Server B), hard coded IP addresses buried in config files or compiled into binaries, SSIS packages moving data on their own schedule, and service accounts whose human owner left the company two reorgs ago and whose password nobody has ever needed to know because it's just been running.

Classify every application on two independent axes: business criticality (how much does the business actually depend on this, measured by usage, revenue impact, or regulatory exposure, not by how loudly its owner talks about it) and technical fitness (how healthy is the codebase, how supportable is the platform, how much technical debt is baked in). You need both axes before any 6 R's decision makes sense, because they answer different questions. A high criticality, low fitness application is your best refactor candidate, it matters enough to justify the investment and needs the investment badly. A low criticality, low fitness application might be your best retirement candidate. A high criticality, high fitness application might just want a clean rehost. Skip either axis and you'll make a technically sound decision that's organizationally wrong, or vice versa.

Finally: tooling gives you the floor, not the ceiling. Human interviews with the people who actually operate and use an application surface the undocumented nightly job, the "oh, we stopped using that report six months ago but nobody deleted the process," and the "actually, Frank in accounting still emails that spreadsheet, we never automated it." No appliance discovers organizational memory. Budget real time for interviews, and treat what you learn there as at least as authoritative as anything the discovery tool produced.

Companion lesson: reading codebases.

Part 3, The 6 R's as a real decision, not a slide.

Microsoft's migration strategy framework for Azure names six options per application: Rehost (move it as is, "lift and shift", same OS, same app, new infrastructure), Replatform (move it with light modification to take advantage of a managed service, for example, moving a SQL Server database to Azure SQL Managed Instance without touching the application code), Refactor / re architect (meaningfully rework the application to be cloud native, breaking a monolith into services, moving to containers, adopting managed messaging), Repurchase (replace the application entirely with a SaaS or COTS product that does the same job), Retire (decommission the application because it no longer earns its keep), and Retain (leave it where it is, on purpose, because moving it isn't worth it right now).

Worth one sentence of lineage, because it comes up: Gartner published the original five R's in 2010; AWS adapted and expanded it to six in 2016 (adding Repurchase); AWS later expanded again to seven, adding Relocate, moving virtualized infrastructure (notably via VMware Cloud on AWS) without re platforming it. Azure has stayed at six. If you've studied an AWS flavored migration guide and it talks about "Relocate," do not carry that term into an Azure conversation as if it's shared vocabulary, Microsoft's own materials don't use it for Azure native migrations, and using it will read as having crossed your wires between clouds.

The decision is made per application, not per portfolio, and there are two symmetric ways to get this wrong. The first is uniform rehosting: moving every single application as a lift and shift because it's fast and defensible, which quietly imports a decade of on prem architectural assumptions, chatty database calls over a backplane, always on servers sized for peak load, licensing built for owned hardware, into an environment billed by the minute. The bill comes due later, exactly as in Part 1. The second failure is the mirror image: a program that brands itself "we are modernizing" and spends its entire budget refactoring four applications beautifully while sixty others never move, because refactoring sounds more interesting than migrating, and the program starves the boring apps of the resources that would have gotten them out the door.

The actual decision inputs, per application: remaining useful life (is this application getting replaced in two years anyway, if so, don't refactor it, rehost it and let it die on schedule), rate of change (a stable application that hasn't changed in three years doesn't need re architecting to enable a velocity nobody's asking for), coupling (how tightly bound is this to other systems, tight coupling makes refactor and repurchase both expensive and risky), licensing exposure (does the current licensing model become dramatically better or worse under a given target), team capability (do you have people who can actually operate a re architected version, or will refactoring hand off to a team that can't maintain what you built), and the handed down deadline from Part 1 (a lease expiring in four months doesn't leave time for a rewrite, full stop).

Retire is the highest ROI outcome on this list, and it is almost never the one anyone proposes, because nobody gets credit for suggesting we do less work. But the math is simple: every application killed here is one that never has to be migrated, tested, cut over, or paid for again, forever. Build the retirement case with evidence, not opinion, last login timestamps, last write timestamps on the data, last invocation logs on scheduled jobs or APIs. An application with no logins in eighteen months and no writes in a year is not a hard sell once you show the numbers; it's hard only when the case rests on someone's gut feeling that "nobody uses this anymore."

Retain is a legitimate engineering answer, not a failure to migrate. Some applications are stable, cheap to run, low risk, and simply not worth the migration effort right now, leaving them on prem (or migrating them last, in a final small wave) is the correct call, and you should be prepared to defend it as such rather than apologize for it.

The hardest part of this exercise is often not picking the right R, it's defending "refactor" to a sponsor who hears the word and mentally translates it to "late." The honest answer is that refactor usually is slower than rehost in the near term, and the case for it has to be made on total cost and risk over the application's remaining life, not this quarter's velocity. If you can't make that case with numbers, don't propose refactor, propose rehost now and revisit later, and say so plainly.

Companions: design docs adrs, backend architecture tradeoffs.

Part 4, Migrating the database: the hardest and most consequential piece.

Of everything in a migration program, the database is where a mistake actually costs money and trust, not just schedule. Get comfortable with this section; it is the piece most likely to come up in technical depth on a call, and it is also the piece where course material ages fastest, Microsoft has retired three separate tools in this space within about a year of each other, so precision about what's current matters.

Target selection. For a SQL Server workload moving to Azure, you're choosing among three targets, and the choice is priced in compatibility, not just cost. Azure SQL Database is the fully managed, most PaaS native option, least operational overhead, but the least compatible surface; things like SQL Agent jobs, cross database queries, and CLR integration either don't exist or work differently. Azure SQL Managed Instance sits in the middle: near complete SQL Server surface area compatibility (SQL Agent, cross database queries, CLR, Service Broker, linked servers with some caveats) with most of the operational benefits of PaaS, it exists specifically to make instance level migrations low friction. SQL Server on an Azure VM is effectively "rehost the database", you keep full compatibility including things Managed Instance still doesn't support well (certain filestream configurations, for instance), at the cost of managing the OS and SQL Server instance yourself, same as on prem. Walk through the specific features your source database actually uses, SQL Agent jobs, cross database queries, CLR assemblies, linked servers, Service Broker, filestream, and let that feature list drive the target, not a default assumption that "PaaS is always better."

Tooling, this is the part that has genuinely changed and where stale course material will burn you. The Data Migration Assistant, the classic standalone desktop tool for assessing SQL Server upgrade and migration readiness, was retired July 16, 2025, it is no longer downloadable, and its assessment functionality now lives in a Migration component built directly into SQL Server Management Studio (SSMS). Separately, and more disruptively, Azure Data Studio itself was retired February 28, 2026, taking its Azure SQL Migration extension down with it, so any guidance describing "use the Azure SQL Migration extension in Azure Data Studio" is now describing a dead workflow, full stop, even though it was the standard recommendation as recently as a couple of years before that retirement date.

The current, correct posture to describe on a call: use SSMS for assessment and migration tooling (this is where DMA's old job lives now); use Azure Database Migration Service (DMS) as the surviving backend migration service, which for many schema and data workflows now leans on Azure Data Factory with a Self Hosted Integration Runtime under the hood; use VS Code with the MSSQL extension for the query and development work Azure Data Studio used to cover (it has picked up schema compare, a schema designer, IntelliSense, Git/CI CD integration, and Copilot assisted features, a genuine replacement, not a downgrade); and use Azure Arc together with Azure Migrate for estate wide visibility across your SQL Server fleet. Naming Azure Data Studio as your migration tool on a call is the fastest way to signal you're working from outdated material.

Offline versus online migration. An offline migration takes the source down, migrates the data, and brings the target up, simple, but the downtime is the whole migration window, which is rarely acceptable for a transactional system a regulated firm depends on. Online (low downtime) migration keeps the source live and readable/writable while the target is populated and kept in sync, with cutover compressed down to a short, controlled window at the end.

For low downtime cutover specifically to Managed Instance, there are two current mechanisms, and the right frame is "two tools, chosen by tier and cutover tolerance," not "old tool versus new tool." Log Replay Service (LRS) keeps the source database fully online for both reads and writes while continuously replaying its transaction log against the target, and delivers a final cutover window under five minutes; it works across Managed Instance service tiers and is a reasonable default for most migrations. The Managed Instance link ("MI link") uses distributed Always On availability group technology to replicate in near real time; it was introduced in March 2022 and has matured since, and it is the only path that supports true online migration to the Business Critical tier, with a shorter and more predictable cutover than LRS. Pick LRS as your default, reach for MI link when you're targeting Business Critical or when cutover predictability matters more than simplicity.

Whichever path you use, migration is not finished when the data lands, validate it. Row counts per table are the cheapest check and the first thing to run. Per table checksums (or a hash aggregate over key columns) catch content drift that row counts miss, same number of rows, wrong values. And beyond either, compute business control totals: total dollar value of open positions, count of open orders, sum of account balances, numbers a business owner would recognize as "off" even without understanding a checksum. A short example of the kind of check you'd actually run after a table copies over:

Keep licensing discussion qualitative on a call, Azure Hybrid Benefit and SQL Server licensing terms change often enough that quoting specifics will date you immediately. Describe the shape (you can often apply existing on prem licenses toward Azure SQL costs under certain conditions) without quoting current rules as gospel.

Companions: sql server, database migrations schema evolution, database internals.

Part 5, Migrating the application.NET Framework to modern.NET.

The other half of the technical core is getting the application itself off.NET Framework 4.x and onto modern.NET (formerly.NET Core). As of this guide.NET 10 is the current long term support release, released November 11, 2025, supported through November 14, 2028, and it is the only sane target for new modernization work at this point in the guide's shelf life.NET 8 and.NET 9 both reach end of support November 10, 2026, so recommending either as a fresh migration target is recommending an aging out platform; and.NET 9 specifically was never an LTS release at all, it was a Standard Term Support (STS) release on an 18 month cycle, and it should never be the answer when someone asks "what should we target."

Tooling shift, teach this explicitly, it's a genuine controversy. For years the free, first party path was the.NET Upgrade Assistant, a CLI tool and Visual Studio extension that analyzed a.NET Framework project and applied automated upgrade steps. That tool is being deprecated and de emphasized: it still technically exists and can be re enabled in Visual Studio 2026's options, but it ships disabled by default and is clearly being sunset. Its replacement is the GitHub Copilot app modernization agent, bundled with Visual Studio 2026 (and VS 2022 17.14.16+), which analyzes a project, produces a step by step modernization plan, and applies automated fixes with more sophistication than the old tool. The catch, and the reason this is a real community controversy: the Copilot app modernization agent is gated behind paid Copilot SKUs (Pro, Pro+, Business, Enterprise), the free path that used to exist no longer exists in the same form. If you're estimating tooling budget for a modernization program, this is a genuine line item now, and a sponsor who assumes "the Microsoft tooling is free" is working from stale assumptions you should correct early, not discover mid program.

Mechanics that are mostly mechanical. Converting packages.config to PackageReference, moving to the SDK style format (shorter, implicit file globbing, easier to read), replacing web.config based configuration with IConfiguration and the options pattern, and running the modern.NET analyzers to catch API surface that no longer exists. None of this is conceptually hard; it's the volume of small changes across a large codebase that takes time, which is exactly the kind of work the modernization agent is built to accelerate.

Hard stops that need a rewrite, not a shim, know these cold, they come up constantly.
Server side WCF is not supported on modern.NET at all. Your options are CoreWCF, a community maintained compatibility layer that hosts WCF shaped services on ASP.NET Core, treat it explicitly as a bridge to buy time, not a permanent architecture, or a full rewrite of the service surface to gRPC, ASP.NET Core Web API, or minimal APIs.
WebForms has no equivalent on modern.NET, period. This is not a porting exercise; it's a front end rewrite to Razor Pages, Blazor, or MVC. If a migration plan describes WebForms as something the upgrade tooling will handle, that plan is wrong.
AppDomains have no direct equivalent. AssemblyLoadContext covers the assembly isolation and unload use cases AppDomains were sometimes used for, but it does not replicate the full AppDomain security boundary or remoting model, if the old code leaned on AppDomains for isolation as a security boundary, that design needs to be rethought, not ported.NET Remoting has no replacement path at all. Retire it and rebuild the communication on gRPC or an HTTP API.
System.Drawing.Common became Windows only starting with.NET 6, it throws PlatformNotSupportedException on Linux, because it depends on the native libgdiplus library and Microsoft has explicitly declined to keep maintaining cross platform support. The EnableUnixSupport compatibility switch is a stopgap some teams reach for; it is not a supported long term answer and shouldn't be presented as one. The real replacements are SkiaSharp or ImageSharp (Six Labors). Worth a footnote if it comes up: a third party (Ice Tea Group) shipped a managed, cross platform, API compatible shim over ImageSharp in November 2025, useful to know exists as a drop in option, but it's not a first party Microsoft recommendation.

Hosting arc. An application successfully rewritten to cross platform ASP.NET Core has real options: App Service (Linux) or Azure Container Apps, both good, both cost efficient, both Linux native. An application that keeps IIS specific modules, full framework dependencies, COM interop, or Windows authentication quirks it can't shed does not have that option, its home is App Service using Windows Containers, plain Windows VMs, or AKS with Windows node pools. Say this negative explicitly if it comes up, because it's a common and expensive mistake: Azure Container Apps does not support Windows containers, and Microsoft's own roadmap gives no commitment that it ever will. Don't let a plan assume Container Apps is a landing spot for an unported Windows dependent workload; it isn't, and there's no timeline for it becoming one.

A few smaller but real migration items round this out: in process session state (InProc session mode) doesn't survive a move to a horizontally scaled, stateless hosting model, plan for a distributed session store (Redis, SQL) before scaling out. File system and registry assumptions baked into legacy code (hardcoded paths, registry reads for config) need to be found and replaced with configuration and, where actual file storage is needed, something like Azure Files or Blob Storage. And a classic Windows Service, running as a background daemon on the box, maps cleanly onto a BackgroundService in modern.NET's hosted service model once it's decoupled from Windows specific service control APIs.

Companions: csharp dotnet, iis, docker.

Part 6, Identity, networking, and hybrid connectivity.

None of the application and database work in Parts 4 and 5 matters if the migrated pieces can't actually reach each other, or reach the systems still sitting on prem. This is the plumbing layer, and it's the layer most likely to surface a problem nobody anticipated, because it's invisible until it breaks.

Identity. On prem, most enterprise applications authenticate against Active Directory, often transparently via Kerberos or Windows Authentication baked into IIS. The cloud identity counterpart is Microsoft Entra ID (formerly Azure Active Directory), and getting from one to the other usually runs through directory synchronization (keeping Entra ID's user and group objects in sync with on prem AD) and hybrid join (letting devices and, in some configurations, authentication flows span both). The thing to say plainly on a call: Kerberos and Windows Authentication do not simply follow an application to a PaaS target. A web app that relied on IIS doing transparent Windows Authentication against AD, moved to App Service, loses that mechanism, it needs a real reauthentication strategy, whether that's Entra ID based auth, a claims based token flow, or, when an application genuinely cannot be changed to stop depending on classic domain semantics, Microsoft Entra Domain Services, which provides a managed, domain compatible service inside Azure for exactly that gap case.

Beyond user authentication, service to service identity has its own migration: domain service accounts (a SQL Server service running under a domain account, a scheduled task running as a service account) map to managed identities in Azure, an identity Azure manages for you, with no password to leak or rotate manually. But every downstream permission that service account used to have is a separate grant that has to be recreated deliberately: SQL access, storage access, queue access, whatever the next service down the chain needs. Each is its own grant, its own test, and its own way to silently fail only once you're in production and something the old account could reach, the new managed identity can't yet.

Network connectivity. Getting the on prem network and the Azure virtual network talking to each other during the hybrid period usually comes down to a site to site VPN (cheaper, simpler, higher latency, lower throughput ceiling) or Azure ExpressRoute (a private, dedicated circuit, more expensive, more predictable, higher bandwidth). In most organizations this choice belongs to the network team, not the application migration team, know the tradeoff well enough to have an informed opinion.

Private Endpoints and the DNS problem. Using Private Endpoints to expose an Azure PaaS resource (a SQL Managed Instance, a storage account) only on your private network rather than the public internet is good security practice, but it creates a name resolution problem that trips up almost every team encountering it for the first time: the resource's DNS name needs to resolve to the private IP from inside Azure, and often needs to resolve the same way from on prem clients too. This means standing up Azure Private DNS zones, potentially conditional forwarders on your on prem DNS servers, and living with split horizon DNS, the same name resolving differently depending on where the query originates. The classic bug: it works from every VM inside Azure and doesn't work from the office, and the reason is a missing conditional forwarder, not a code problem, chase this symptom in that order.

Firewalls and change control. Network Security Groups (NSGs) filtering traffic at the subnet or NIC level, route tables steering traffic paths, and firewall change tickets going through a change control process with its own lead time, days, sometimes weeks in a heavily regulated firm, are real blockers to plan around, not surprises to discover the week of cutover. Submit firewall change requests as soon as you know what ports and paths you'll need.

The hybrid period changes application behavior, not just topology. While an application's components are split across on prem and Azure, often the majority of a program's duration, every call that used to cross a backplane at fractions of a millisecond now crosses a hybrid link at maybe 15 milliseconds. A chatty ORM issuing two hundred round trips to build one page was invisible on a 0.2ms LAN and becomes a genuinely different, much slower application over a hybrid connection. This is a real cause of "it was fine before, now it's slow" complaints, and the fix is almost never "make the network faster", it's reducing round trips.

A useful exercise worth doing, and worth describing if asked how you'd approach this: draw the packet path. User, to application, to database, to whatever on prem service the application still depends on, name every hop, every name resolution step, every firewall it crosses. Doing this on paper before cutover surfaces missing DNS entries and firewall rules while they're still cheap to fix.

Companions: web auth, authorization, secrets management, distributed systems.

Caption: the packet path exercise, every hop, every name resolution step, every firewall crossing, drawn before cutover.

Part 7, The strangler fig and incremental modernization.

Sometimes rehosting a whole application in one cutover isn't an option, the system is too large, too critical, or too continuously in use to take offline, and rewriting it wholesale before cutting over is too risky to attempt in one shot. The strangler fig pattern (named for the vine that grows around a host tree and gradually replaces it) is the answer: you front the old and new implementations with a facade, route traffic between them piece by piece, and gradually "strangle" the old system down to nothing while it keeps running the whole time.

The facade is a routing layer sitting in front of both implementations, a reverse proxy, Azure Application Gateway, Azure Front Door, or a simple in process router inside the application itself, depending on scale and how much of the app you control. Routing decisions get made on some combination of request path ( goes to the new service, everything else stays on the old monolith), tenant (this client is on the new path, that one isn't yet), user cohort (a percentage of traffic, or a named beta group), or header (an internal testing header routes to the new path for verification before any real user sees it).

Choosing what to extract first matters more than almost anything else in this pattern. A good seam is a bounded capability with a narrow data footprint and a clear, single owner, something you can pull out, reimplement, and cut traffic to without needing five other teams to coordinate. The anti seam is the opposite: a capability with heavy shared data, especially shared database tables written by multiple parts of the system. Extract that and you don't get one clean new service, you get two services now forced to coordinate on every write to data they both still touch, which is strictly worse than the monolith you started with. If you can't describe a seam's data boundary cleanly in one sentence, it's probably the wrong seam to start with.

During the extraction, you are running two implementations of the same behavior concurrently, and both have to stay correct the whole time, including any shared state and any database tables both versions still write to during the overlap. Plan explicitly for that overlap period to be long, because it usually is: the system is genuinely more complex during the overlap than before you started or after you're done. Underestimating how long "for a while" lasts is one of the most common planning mistakes here.

The control surface for all of this is feature flags, dark launches (running the new path silently, with output discarded or only compared, never shown to a user), and progressive rollout, moving from zero traffic, to a small percentage, to a larger percentage, to all traffic, with the ability to dial back to zero instantly if something looks wrong.

Watch for three anti patterns specifically. The distributed monolith, born from a bad seam choice, two deployable units still deployed and reasoned about together, giving you the operational cost of microservices with none of the independence benefit. The facade that becomes permanent infrastructure, the routing layer meant as temporary scaffolding is still there years later because nobody scheduled its removal, quietly adding latency and maintenance burden forever. And the migration that runs out of political capital at sixty percent, the early wins got the program funded and trusted, the remaining forty percent is the hardest and least glamorous part, and by the time it's due the sponsor has moved on and the budget dries up.

Know when to stop, deliberately, rather than by attrition: once the remaining strangled portion of the old system is stable, cheap to run, and functionally fine as is, that's a legitimate place to declare the strangler fig effort complete and leave the remainder alone, this is the Retain call from Part 3, arrived at mid program instead of during initial assessment. And take the early wins seriously as political currency, not just technical progress: a visible early success is what buys the budget and patience for the harder seams later, and that matters more to whether the program survives than any individual architectural decision does.

Companions: domain driven design, microservices, feature flags and entitlements, cloud design patterns.

Caption: strangler fig routing, the facade splits traffic while both implementations stay correct against shared data during the overlap.

Part 8, Data safety, dual run, and reconciliation.

Everything in this section exists to answer one question with evidence instead of hope: how do you know the migration actually worked, beyond "the dashboard is green and nobody's complained yet"? In a regulated wealth management context this isn't a nice to have, it's frequently the single most valuable artifact the migration produces, because it's what you'd show an auditor or a nervous CFO who wants proof, not a demo.

Dual write means writing every change to both the old system and the new system during a transition period, so both stay populated and comparable. It sounds safe and is actually one of the riskier patterns here, because two writes are not a transaction, if the first write succeeds and the second fails, you now have divergent state with no built in mechanism to notice. Watch specifically for partial writes (one side updated, one side not), ordering problems (writes arriving at the two systems in different sequence under concurrency), and idempotency gaps (a retried write applying twice on one side and once on the other). Dual read with comparison is often the safer companion or alternative: read from both systems and diff the results, without necessarily writing to both, which sidesteps the two writes aren't a transaction problem entirely for the read path.

Shadow traffic takes this further on the read side: replay real production read requests against the new system in parallel with the old one, and diff the responses, without ever exposing the new system's output to an actual user. This is how you build confidence in a new system's correctness against real world query patterns before it's ever load bearing.

Reconciliation is a deliverable, not an afterthought, scope, build, and schedule it like any other feature, not something improvised the week before cutover. Row counts are the cheapest layer. Per table checksums catch content level drift that row counts miss. Business level control totals, total value of open positions, total market value across a portfolio, count of open orders, are the layer a business owner actually trusts, and they often catch a subtle bug the lower layers miss (say, a currency conversion applied twice on one side). Run all three on a schedule, repeatedly, a reconciliation that passes once at go live and is never run again gives you no signal about drift that develops afterward.

Define tolerance before you measure, not after. Decide in advance which differences are expected and acceptable, timestamp formatting differences, identity column seed value differences between old and new systems, floating point formatting artifacts, and which differences represent a real break. Critically, get that expected difference list signed off by the actual business owner before reconciliation runs, not after you've already seen the numbers. A tolerance defined after seeing a discrepancy is not a tolerance, it's a rationalization for a result you didn't want to explain, and everyone in the room will eventually recognize the difference, especially an auditor.

The rollback plan needs to be written down and rehearsed before cutover, with a pre committed trigger condition and a named owner responsible for pulling it, not a vague understanding that "we could roll back if we had to." And your backups on the target platform need to have actually been restored at least once, with a measured restore time you can quote, before you trust them as your safety net, an untested backup is a hope, not a plan.

The failure mode to fear most here isn't a corrupted migration, those tend to get noticed. It's an undetected one: dashboards showing green because they measure availability (is the service up) rather than agreement (does the new system's data match the old one's), with the actual discrepancy surfacing at quarter end, after the source system has already been decommissioned and there's nothing left to reconcile against. That is the single worst outcome in this entire guide, and reconciliation run on a schedule, with business level control totals, is the concrete defense against it.

Companions: zero downtime operations, test data management, testing strategy, privacy compliance law.

Caption: shadow traffic and reconciliation, comparing, not just running, before the source is ever decommissioned.

Part 9, Cutover: the runbook.

Cutover is where every other part of this guide either pays off or gets exposed. Everything up to this point was preparation; this is the part where the preparation is spent.

The runbook is the single artifact that matters most here, and it has a specific shape: every step numbered, timed, and owned by a named person, with a verification check after each step, and no step whose instruction is simply "migrate the database." That instruction is not a step, it's a category containing dozens of steps, each needing its own number, owner, and way to confirm it actually happened before the next one starts.

Rehearse the runbook against production like data, more than once, and keep rewriting the timing based on what actually happened in rehearsal rather than what you originally estimated. Run it until the timings stop moving between rehearsals, that's the signal the plan reflects reality rather than optimism. A runbook built entirely from estimates and never rehearsed is a guess wearing a schedule's clothing.

Negotiate the change freeze, the window during which no unrelated changes land on the systems involved, early and explicitly; a "small unrelated hotfix" landing on the source system mid cutover is a classic way to invalidate your carefully rehearsed timing.

The go/no go meeting needs its attendees and decision criteria decided and written down before the meeting happens, not during it, if the bar for "go" gets argued live in the room, it will get argued down under pressure by whoever wants to proceed most badly.

The cutover sequence itself follows a consistent shape: quiesce (stop new writes to the source, in a controlled way, communicated in advance), final sync (the last data movement, however small, closing the gap between source and target), flip (the actual switch, DNS change, connection string change, load balancer reroute, whatever the mechanism is), verify (run the reconciliation checks from Part 8, for real, against the live cutover, not a rehearsal), and open (let traffic and users back in). Lower DNS TTLs days ahead of the cutover window, not the day of, a long cached TTL means your "flip" doesn't actually take effect everywhere for however long that TTL was set, which quietly extends your outage window in a way that's invisible until someone notices.

Have a comms plan that includes what gets told to the client or end user, not just internally, a wealth management client whose portal is unavailable for a planned window needs a plausible, honest, calm message, decided in advance, not improvised by whoever picks up the phone.

The rollback trigger has to be an observable condition attached to a clock, decided in advance, "if the control total does not match by 4:00 AM, we roll back", never a judgment call made in the moment at 3 AM. By that hour everyone in the room has sunk cost brain: hours invested, adrenaline, and the natural desire to believe it'll resolve itself in twenty more minutes. A pre committed, observable trigger is the only thing that reliably overrides that instinct.

Be honest about zero downtime claims. Some patterns genuinely deliver near zero downtime, MI link and Log Replay Service from Part 4 are real examples. Others are marketed as zero downtime and are actually low downtime with careful sequencing; say which is which.

Have a pre written decision tree for the moment you're two hours into a four hour cutover window and running behind, what gets cut, what gets extended, who makes that call, and under what condition you invoke rollback instead of pushing forward. Writing this before you're in that position, tired and under pressure, is the whole point.

And the days after cutover matter as much as the cutover itself. The real bugs tend to surface after go live, not during it, the month end job, the quarterly report, the integration that only fires on the fifteenth. A migration is not done at go live; it's done after the first full cycle of every batch process the migrated system runs.

Composure under pressure is a technical skill in this phase, not a soft one, the goal of a well run cutover is for it to be boring, and boring is a genuine engineering achievement here, not a lack of ambition.

Companions: release management, incident response, sre reliability engineering.

Caption: the cutover sequence, quiesce, sync, flip, verify, open, each step timed, owned, and checked.

Part 10, Program level judgment.

Everything so far has been about executing one application's migration well. This part is about sequencing an entire portfolio, which is a different skill and the one that separates senior contributors on these programs from everyone else.

Wave planning groups applications for migration together based on real dependency clusters discovered in Part 2, not whatever order a spreadsheet happens to sort them in. Applications that talk to each other constantly, or share a database, generally need to move in the same wave or a carefully sequenced order; splitting them across waves without a real plan for the interim hybrid state (Part 6) invites the "chatty call over a hybrid link" problem described there.

Pilot selection deserves real thought. A good pilot is visible enough that success earns the program credibility, small enough to survive rough edges without becoming a program ending disaster, and owned by a sponsor who genuinely wants it to succeed. An early, visible win is worth more politically than its technical size suggests, it buys patience and budget for every harder wave that follows.

Landing zones are a prerequisite, not a parallel workstream, the platform has to exist before applications can land on it, and treating landing zone work as something that can happen "alongside" the first application wave is a common, expensive scheduling mistake. Use current vocabulary: a platform landing zone (typically one per Microsoft Entra tenant) provides the shared foundation, management groups, subscription topology, policy guardrails, tagging enforcement from day one, and application (or workload) landing zones sit on top of it, one per workload, inheriting that foundation. Older material sometimes uses "core" or "shared services" for the platform landing zone; recognize the correspondence but use the current terms out loud.

The Cloud Adoption Framework (CAF) describes the lifecycle this sits inside: Strategy, Plan, Ready, Adopt, Govern, Secure, Manage. Landing zones live inside the Ready stage, the output of getting ready to adopt, not a separate initiative next to the program.

The Well Architected Framework's five pillars, Reliability, Security, Cost Optimization, Operational Excellence, and Performance Efficiency, are most useful as a design review instrument applied during architecture and migration plan reviews, asking "how does this decision hold up against each pillar," rather than a static checklist ticked once at the end. (Worth a one liner if AI workloads come up: an Azure AI Landing Zone pattern now exists, built explicitly on CAF and WAF, for organizations standing up AI specific infrastructure.)

Cost is an ongoing operational discipline, not a one time projection. It needs a named owner after the migration program itself disbands, the direct fix for the "lift and shift now, optimize later" trap from Part 1, where nobody owned the optimization phase and the bill just sat there. Reserved capacity commitments and hybrid licensing benefits are worth knowing exist, described qualitatively, the specific terms and rates change often enough that quoting them precisely will date you.

When not to modernize: a stable, cheap, low change application is not automatically a modernization candidate just because it happens to be old. Age alone isn't a business case, this is the Retain call from Part 3 again, showing up at the program level as a discipline rather than a one off decision: resist the urge to touch something just because you can.

How to be useful in your first two weeks on an inherited migration program: find the specific applications the existing plan is wrong about, the one classified as low criticality that's actually load bearing, the one assumed independent that's actually tightly coupled to three others, the dependency the discovery tooling missed. Don't walk in and rewrite the whole plan; that reads as arrogance and ignores context you don't have yet. Flagging the two or three places where the plan doesn't match reality is more useful and more credible than a wholesale redesign.

The honest timeline conversation, when the schedule is genuinely at risk, needs to happen in month two of a program, with evidence, real options, and an actual recommendation, not a vague "we might be a bit behind." Delivered early with a data backed case, it reads as leadership. Delivered in month nine, after the countdown from Part 1 has nearly run out, it reads as an excuse, same information, radically different reception, purely from timing.

Companions: estimation, engineering communication, cloud cost finops, processes.

Closing: talking about this on a call, honestly.

You have not run an enterprise Azure migration program end to end. Do not claim you have. What you can say honestly, and what should carry real weight if said well: you understand the full shape of this work, discovery, the 6 R's, database migration mechanics and current tooling.NET Framework modernization boundaries, the strangler fig, reconciliation discipline, and cutover, well enough to be useful on day one without needing the fundamentals explained to you, and you have direct, transferable experience with the pieces that actually make up the job: C /.NET application code, SQL Server and query level work, and the careful, staged, verify before you proceed thinking a cutover runbook and a reconciliation pack both demand.

The honest move on a call is to name the adjacency plainly rather than overclaiming or underselling it. If asked directly whether you've done a cloud migration before, don't imply you have when you haven't, and don't undersell real, relevant strength out of excessive caution either. Something like: "I haven't run a full Azure migration program, but I've spent years in C /.NET and SQL Server, and the actual mechanics here, assessing a database for compatibility, thinking through what breaks when a WCF service or WebForms app has to move, being disciplined about verification before a cutover, those are muscles I already have. What I'd need to pick up fast is the Azure specific tooling and the program level rhythm of a project this size, and I learn tools quickly when the underlying reasoning isn't new to me." That's true and also a strong answer, and it holds up under a follow up question, which an inflated claim never does.

Where you can go deeper: the database section (Part 4) and the.NET modernization section (Part 5) are where your existing SQL Server and C depth genuinely overlaps with the job, be ready to talk through a specific compatibility question (CLR, linked servers, a WCF service) with real fluency. The organizational judgment in Parts 1, 3, 7, and 10, why lift and shift stalls, why Retire is underused, why a bad seam creates a distributed monolith, how to be useful in the first two weeks of an inherited program, is where you can show senior level thinking without direct migration program mileage, because that judgment transfers from any complex, high stakes engineering context you've actually worked in. Lean on real specifics from your own background that rhyme with this work rather than reaching for this guide's vocabulary as if it were your own war story. The vocabulary is a study aid. Your actual experience is the answer.


Part 5. Why Migrate What Goes Wrong.

Why organizations migrate, and what actually goes wrong.
A migration is a change program with a technical payload, the code is the easy part, and the deadline usually got set before anyone knew what was actually running.

Tier: Beginner
Lesson handle:

TL;DR.
The business case on the slide (agility, innovation, "cloud first strategy") is rarely the actual trigger. The actual trigger is almost always a hard external constraint: a datacenter lease expiring, hardware past end of life, a vendor licensing renewal that just tripled, a capacity ceiling, a disaster recovery gap an auditor flagged, an acquisition forcing two estates together, or a board mandate with a date attached.
The gap between the stated case and the real driver matters to you because it tells you what's actually non negotiable (the date) versus what's negotiable (almost everything about how you get there), and because the real driver, not the slide, is what determines whether "later" ever arrives.
"Lift and shift now, optimize later" is a legitimate sequencing strategy, not a mistake, the mistake is that "later" is almost never funded, staffed, or owned as its own workstream, so it quietly becomes never.
A migration program has a predictable external shape regardless of cloud provider: waves of applications, a landing zone workstream, an application workstream, a data workstream, a network workstream, and a program manager holding a spreadsheet that is the actual source of truth whether or not anyone admits it.
The failure modes that sink migrations are usually organizational, not technical: a deadline set before discovery finished, an undocumented nightly job that turns out to feed a regulator, an owner who left the company two reorgs ago.
Your job as the engineer in the room is to keep surfacing the gap between what the plan assumes and what the system actually does, not to silently absorb the gap and hope it doesn't matter at cutover.

Intuition.

Picture a family being told they have to move house because the landlord sold the building, and the closing date is already set. That's the deadline: real, external, non negotiable, and it arrived before anyone did an inventory of what's in the attic.

Now the family starts packing. The stated reason for the move, if you asked them at a dinner party, might be "we wanted a change" or "the new place has a better yard." That's the story. The actual reason is the lease. Both things can be true at once, the yard really is nicer, but only one of them explains why the boxes have to be taped shut by the 30th regardless of whether the good boxes are ready.

Then, halfway through packing, someone opens a box in the attic and it turns out to be full of grandma's tax records that the accountant needs every April, that nobody remembers agreeing to store, and that absolutely cannot go in the "donate" pile no matter how old and dusty it looks. That's the undocumented nightly job feeding the quarterly compliance report. It was never on anyone's list because it was never anyone's job to have a list.

Enterprise migration is that move, at the scale of hundreds of applications, with a wealth management firm's regulators standing in for the accountant. The lease is the datacenter contract. The good boxes are the apps everyone already knows about. The attic is everything nobody's looked at since the person who built it left the company.

What's actually happening.

The stated case vs. the real driver.

Every migration program ships with a business case, and the business case is usually true in the sense that none of its claims are false, cloud infrastructure genuinely does offer elasticity, managed services genuinely do reduce operational burden, "digital transformation" genuinely is a thing organizations want. But the business case explains why the organization is willing to migrate. It rarely explains why the organization is migrating now, on this timeline, in this order.

The actual triggers, in the rough order you'll meet them in a wealth management or other regulated enterprise context:
Datacenter exit. A lease is expiring, or the parent company decided to consolidate real estate, or the colo provider is being acquired and raising rates. This is the single most common hard trigger, and it comes with a date fixed at signature, long before anyone scoped what's actually in that datacenter.
Hardware refresh avoidance. The server refresh cycle comes due, new SANs, new blade chassis, new everything, and someone in finance asks "why are we buying more of this instead of just moving to the cloud." This is a capital expenditure decision dressed as a strategy decision.
Licensing pressure. An Enterprise Agreement renewal lands with a number nobody likes, or a vendor announces end of support for something core (an OS version, a database version, a hypervisor), and the cheapest path off unsupported software turns out to run through Azure.
Capacity ceilings. The on prem environment is out of room, physical rack space, power, or (quietly) out of runway on an aging virtualization platform, and buying more capacity has a longer lead time than migrating some of the load out.
DR gaps. An audit or a near miss surfaces that disaster recovery is inadequate, underfunded, or untested, and cloud is the fastest credible way to close the gap without building a second datacenter.
Acquisition or divestiture. Two estates need to become one, or one estate needs to be carved cleanly out of another, and cloud is the neutral ground both sides can move to without one side "winning."
Regulatory comment. An examiner or auditor notes a control gap, a concentration risk, or an outdated architecture, and remediation gets scoped as a migration.
Executive mandate. A new CTO/CIO arrives with a cloud first mandate, sometimes genuinely strategic, sometimes a resume building exercise, sometimes both.

Usually it's two or three of these stacked, and the stated business case is written afterward to make the combination sound like a plan rather than a scramble. None of that makes the case dishonest. It makes it derivative, and derivative facts have a habit of being wrong about the details even when they're right about the direction.

Why this matters to you, specifically, as the engineer: the stated case tells you the vocabulary leadership will use in steering committee meetings. The real driver tells you what's actually fixed (the date, usually) and what's actually flexible (almost everything about sequencing, architecture depth, and scope). If you only ever hear the stated case, you'll assume the whole thing is negotiable and get blindsided when the date doesn't move for a genuinely good technical reason. If you know the real driver is a lease expiring March 31st, you know exactly which conversations are worth having ("can we phase the network cutover") and which aren't ("can we push the whole program two months").

Why "lift and shift now, optimize later" stalls at "later".

Lift and shift, Rehost, in 6 R's terms, covered properly in L03, gets a bad reputation it doesn't fully deserve. As a sequencing strategy it's often correct: get out of the burning building first, remodel the new place once everyone's safely inside. The plan is usually stated honestly at the outset: move as is, then spend a second phase re architecting for the cloud's actual cost and scaling model.

The mechanism by which "later" fails to arrive is almost always the same, and it's worth internalizing because you'll watch it happen in real time:
The optimization phase was never separately funded. The migration program had a budget line, a program manager, a steering committee, and an end date. The optimization phase existed as a bullet point on a slide, not as a chartered project with its own budget owner. When the migration program hits its end date and declares victory, the org exhales, the program team disbands or moves to the next crisis, and there is no vehicle left to carry "optimize later" forward. It doesn't get killed. It just has nobody left to do it.
Nobody owns the monthly bill. On prem, the cost of running an inefficient architecture was buried in a capital line depreciated over five years and nobody's monthly problem. In the cloud, that same inefficiency shows up as a line item that arrives every single month, and, critically, often has no single named owner. Infrastructure owns the subscription. Application teams own the code. Finance owns the budget variance conversation. Nobody owns the specific decision "this app is provisioned at 4x what it needs because we rehosted the on prem sizing verbatim."
The org concludes cloud is expensive. With the bill visible and unowned, the natural organizational conclusion, sincerely believed, and not unreasonable given what they're looking at, is "cloud costs more than we were told." What actually happened is that they migrated a decade of on prem architectural assumptions (always on VMs sized for peak load, no autoscaling, chatty synchronous calls that were free on a LAN backplane) into an environment that is priced by the meter for exactly those assumptions. Running datacenter architecture at metered prices is close to the worst case outcome cloud economics can produce, and it's exactly what "rehost now, optimize later" produces by default when "later" doesn't happen.

None of this is an argument against Rehost. It's an argument for treating the optimization phase as a real, funded, owned project from day one, even if its start date is deliberately after go live, rather than a good intention. L10 covers cost as an ongoing operational discipline with a named owner in more depth, and cloud cost finops is the dedicated guide.

The external shape of a migration program.

Whatever the target cloud, a migration program at enterprise scale takes a recognizable shape from the outside, and recognizing it fast will help you figure out where you sit in it in your first week:

The program's shape, independent of cloud provider: one platform built once, applications moved in waves against it, with data and network as cross cutting workstreams.
Waves. Applications don't move one at a time in isolation, nor all at once. They're grouped into waves, batches sequenced by dependency, risk, and how much the org can absorb changing at once. Wave 1 is usually a deliberate pilot: important enough that success matters, small enough that failure is survivable. L10 covers pilot selection and wave sequencing from real dependency clusters rather than spreadsheet order.
Landing zone workstream. The platform the applications land on, subscriptions, management groups, networking topology, identity, policy guardrails, has to exist, at least in skeleton form, before the first real application wave moves. This is infrastructure as prerequisite, not a parallel track that can slip without slipping everything downstream of it. L10 covers landing zones properly.
Application workstream. The per application work: discovery, assessment, 6 R's decision, remediation, testing, cutover. This is where most of the individual contributor engineering effort lives, and it's covered across L02 through L09.
Data workstream. Database migration is frequently split out as its own track because it has its own tooling, its own risk profile, and its own timeline that rarely matches the application timeline cleanly. L04 is the dedicated lesson.
Network workstream. Connectivity, DNS, firewall rules, and the hybrid period where on prem and cloud have to talk to each other reliably. Usually owned by a team you don't control, with change ticket lead times that don't care about your sprint boundaries. L06 covers this.
A program manager with a spreadsheet. Somewhere, whether the org has invested in a proper migration tracking tool or not, the actual state of the program, which apps are in which wave, which are blocked, which owner hasn't responded in three weeks, lives in a spreadsheet somebody maintains by hand. Find that person and that spreadsheet in your first week. It is more current than any dashboard.

The non technical failure modes.

This is the part of the job nobody puts in the job description, and it's the part that actually determines whether the migration succeeds.

The deadline set before discovery happened. The datacenter lease expires March 31st. That date got signed off in a boardroom before anyone had inventoried what's actually running in that datacenter, which is a completely reasonable thing for a boardroom to do, because real estate decisions and application inventory decisions happen on different clocks and different desks. The consequence lands on engineering: the plan is a countdown from a fixed end date rather than a sequence built up from what discovery actually finds. When discovery later reveals more complexity than the schedule assumed, and it always does, there is no schedule slack to absorb it, because the schedule was never built from the complexity in the first place. This is the single most common structural cause of migration programs feeling perpetually behind: they were behind before they started, and nobody said so out loud until month six.

The undocumented nightly job. Somewhere in the estate is a scheduled task, or a SQL Agent job, or a service account running under a name nobody recognizes, that quietly produces a file a finance analyst uses to build a quarterly regulatory filing. It was set up years ago by someone who has since left. It's not in the CMDB. It's not on any architecture diagram, because it was never architected, it accreted. Nobody on the migration team knows it exists until either (a) a diligent human interview surfaces it, or (b) it breaks during cutover weekend and a business owner calls asking where their number went, three weeks before a regulatory deadline. L02 covers why tooling alone can't find this and why human interviews are the ceiling sitting on top of the discovery tooling floor.

The deadline versus the sequence, restated as a rule of thumb: if the plan reads like a countdown ("we have until March 31st, therefore we do X, Y, Z"), someone set the end date without input from whoever will do the discovery. If the plan reads like a sequence ("discovery informs assessment informs waves informs a schedule"), discovery came first. You can usually tell which one you've inherited by week two, and it changes how much slack you fight for, out loud, before commitments get made in front of the steering committee that you'll be held to later.

Framing it as a change program with a technical payload.

The single most useful reframe for a beginner walking into this work: a migration program is fundamentally an organizational change effort, it moves ownership boundaries, breaks habits, forces conversations between teams that haven't had to coordinate before, and creates real anxiety in people whose systems are about to be touched by strangers, and the cloud migration itself is the payload riding inside that change effort, not the other way around.

That reframe changes what "good engineering" looks like on this kind of work. Good engineering here includes: writing the assessment findings in language a nervous application owner can read without feeling like their years of undocumented workarounds are being held against them; flagging risk early and in writing rather than absorbing it quietly and hoping it doesn't surface at 2am during cutover; and treating "I don't know what this system does and neither does anyone else" as a completely normal, expected finding rather than a personal failure by whoever's asking.

risk management and occupational hazards are worth reading early for exactly this reason, the risks in this program are as much political and organizational as technical, and the hazards of the job (burnout from countdown driven schedules, blame absorption when undocumented systems surface late) are real and worth naming rather than white knuckling through.

The workflow (copy this).

This is the sequence a competent engineer actually runs through in the first weeks on a migration engagement, before any real technical work starts:
Find the real driver, not just the stated case. Ask directly: "what's the date, and what's forcing it?" A lease expiry, a licensing renewal, an audit finding, get the actual mechanism, not the slide language.
Find the program manager's spreadsheet. Whatever official tooling exists, there is a hand maintained tracker somewhere that is the actual current state. Get access to it and understand its columns before you trust any dashboard.
Map the workstreams and who owns each one. Landing zone, application, data, network, identify the actual humans, not just the org chart boxes, because the org chart box is often vacant or contested.
Ask whether the schedule was built from discovery or set before it. This single question tells you how much slack exists and how the program will feel to work inside for the next year.
Ask what the optimization phase after go live looks like, specifically, who's funded to do it. If the honest answer is "TBD" or "we'll figure that out later," treat that as a known risk, not a solved problem, and say so in writing.
Start building the human network for the discovery phase, in parallel with any tooling. The people who've been around long enough to know about the undocumented nightly job are more valuable in week one than any scanning appliance, because the appliance won't run for weeks and the humans are available today.
Write down what you've learned about the real driver, the schedule's origin, and the funding gap, and share it up. This is the single highest leverage thing a new engineer can do on a migration program: surface the gap between what the plan assumes and what you're actually finding, early, before it's load bearing for a commitment already made to a steering committee.

Produce the artifact.

Build a one page Program Reality Brief, the artifact you'd hand your own lead in week two to prove you actually understand what you've walked into. Keep it to one page; the point is legibility, not completeness.

Filling this in honestly, in your first two weeks, and sharing it with whoever's accountable above you, is worth more than any code you'll write in that same window.

Pitfalls.
Treating the stated business case as the actual constraint set. You'll negotiate the wrong things. The tell: someone asks "can we push the date two weeks to do this properly" and gets a flat no with no explanation, that's usually a sign the date is driven by something external (a lease, a contract) that the person you asked doesn't control and maybe doesn't even know about themselves.
Assuming "optimize later" is a plan rather than a hope. The tell: when you ask "who owns Phase 2 and what's its budget," you get a shrug, a "that's next year's conversation," or a confident answer that turns out, on follow up, to name a team that doesn't exist yet.
Believing the schedule reflects the actual scope of work. The tell: the plan has dates for every application but the discovery phase for those same applications hasn't started yet. That's a countdown wearing a sequence's clothing.
Not finding the real spreadsheet. The tell: the official dashboard says a wave is "green" while three people in the hallway are visibly stressed about that same wave. Somebody's tracking the truth somewhere that isn't the dashboard.
Mistaking the absence of documentation for the absence of the system. The tell: "we don't have anything running that old" said with total confidence by someone who joined eighteen months ago. Absence of institutional memory is not evidence of absence of the system, it's evidence you haven't found the person who remembers it yet.
Silently absorbing risk instead of naming it. The tell in yourself: you've noticed the schedule doesn't add up, or the optimization phase has no owner, and you've decided not to say anything because it's not your call to make. It doesn't have to be your call to still be your job to flag it, in writing, to someone whose call it is.

Common misconception.
"We're doing a cloud migration because we're modernizing our architecture."

Sometimes true, often the story rather than the reason. Check what happens to the date if the modernization goals get descoped, if the answer is "nothing, the date doesn't move," the date was never actually tied to the architecture goals in the first place, and you're looking at a datacenter exit, a licensing cliff, or a mandate wearing an architecture strategy costume. That's not cynicism, it's just useful information about what's real.
"Lift and shift is always the wrong answer, you should re architect for the cloud from day one."

Rehosting first is frequently the correct sequencing decision when the deadline is real and hard (see the lease expiry case above), the failure isn't in choosing to rehost, it's in never funding the optimization phase that was supposed to follow it. L03 covers the 6 R's decision properly, per application rather than as a portfolio wide dogma in either direction.
"The undocumented stuff will surface during discovery, that's what the tooling is for."

Discovery tooling finds what's running and what talks to what over the network. It does not tell you that a given SQL connection on port 1433 is a linked server invoked only during month end close by a job that feeds a report a regulator reads once a quarter. That distinction lives in a person's head, not in a network flow log. L02 covers exactly this gap between tooling and human interviews.

Check yourself.
A CIO announces a "cloud first strategy" as the reason for the migration. Name three questions you'd ask to find the actual driver underneath that statement.

Reasonable questions include: "What's the hard date, and what happens if we miss it?" "What contract, lease, or vendor agreement is expiring around that date?" "Did an audit or examiner finding trigger any part of this?" The goal is to distinguish the narrative (cloud first strategy) from the forcing mechanism (a lease, a licensing cliff, a mandate), both can be true, but only one explains the date.
Explain, in mechanism terms (no invented statistics), why "lift and shift now, optimize later" so often ends with the organization concluding "cloud is expensive."

The optimization phase is rarely chartered as its own funded project with a named owner, it exists as an intention, not a program. When the migration program hits its end date, the team disbands and the intention has nowhere to live. Meanwhile, the rehosted architecture (always on VM sizing, no autoscaling, chatty on prem assumption traffic patterns) now runs at metered cloud prices instead of buried capital depreciation, producing a visible, unowned monthly bill. The organization sees that bill, correctly observes it's high, and incorrectly concludes cloud itself is the expensive part, when the actual cause is running datacenter architecture at metered prices with nobody assigned to fix it.
Name the four workstreams that make up the external shape of a migration program, and which one typically has to exist, at least in skeleton form, before the first real application wave can move.

Landing zone, application, data, and network workstreams. The landing zone workstream is the prerequisite, it's the platform (subscriptions, networking, identity, policy) the applications land on, and it needs to exist in at least skeleton form before Wave 1 moves, not as a parallel track that can slip independently.
Why is "the deadline was set before discovery happened" specifically dangerous, as opposed to merely inconvenient?

When the schedule is built up from discovery findings, complexity discovered later can be absorbed by adjusting the plan. When the schedule is fixed first and discovery has to fit inside it, there is no slack to absorb the complexity discovery will inevitably find, the plan becomes a countdown that gets increasingly unrealistic as more is learned, rather than a sequence that incorporates what's learned. This is why programs built this way tend to feel perpetually behind almost from the start.
A business owner mentions offhand that "someone used to run a report every month, I think, not sure who." What should you do with that sentence, and why?

Treat it as a lead worth chasing down immediately, not a stray comment to file away. This is exactly the shape of the undocumented integration risk (a nightly job, a scheduled task, a linked server) that automated discovery tooling systematically misses because it shows network flows, not business purpose. Human interviews are the ceiling on top of the tooling floor precisely because of sentences like this one, chase it to a name, a job, and a downstream consumer before writing it off.
Why does this lesson frame the migration as "a change program with a technical payload" rather than "a technical program with change management considerations"?

Because the ordering reflects where the actual risk and effort live: the organizational dynamics (ownership shifts, nervous stakeholders, cross team coordination that didn't previously exist, deadlines set by forces outside engineering's control) are the load bearing structure the technical work has to succeed inside, not a soft layer wrapped around a technical core. Treating it as primarily technical leads engineers to under invest in exactly the things, stakeholder communication, honest risk surfacing, human discovery interviews, that determine whether the technical work can even proceed on schedule.

Terms used.
Rehost, Replatform, Refactor, Repurchase, Retire, Retain (the 6 R's), see./dictionary.md
Landing zone, see./dictionary.md
Wave (migration wave), see./dictionary.md
Discovery and assessment, see./dictionary.md
Cutover, see./dictionary.md

Going deeper.
L02 discovery and assessment.md, building the application inventory that finds the attic boxes before cutover weekend does.
L03 six rs real decision.md, turning "rehost vs. modernize" into a per application decision instead of a portfolio wide dogma.
L10 program level judgment.md, sequencing the whole portfolio, landing zones as prerequisite, and the honest timeline conversation delivered with evidence././risk management/ index.md, the discipline for naming and tracking exactly the kind of organizational risk this lesson describes././occupational hazards/ index.md, the human cost of countdown driven schedules and blame absorption, named honestly.


Part 6. Discovery And Assessment.

Discovery and assessment, you cannot migrate what you cannot see.
Before you can choose a strategy for an application, you have to prove it exists, prove what it talks to, and prove who would notice if it disappeared.

Tier: Novice
Lesson handle: L02 discovery and assessment

TL;DR.
Discovery is not "run a scanning tool and get a spreadsheet." It's building an inventory that answers three questions per app: what is it, what does it depend on, and who cares if it breaks.
The Azure Migrate appliance is the current, unified discovery mechanism, it replaced the standalone Movere product (retired March 1, 2024), and supports agentless discovery for VMware/Hyper V and agent based discovery for physical servers and other clouds (AWS, GCP).
Assessment gives you readiness (will this even run in Azure), right sizing (based on real performance history, not the label on the VM), and a cost projection, three different outputs, easy to conflate.
Network flow based dependency mapping shows you a connection exists. It cannot tell you what the connection means. A port 1433 line to a SQL Server could be the application's primary database or a linked server touched twice a year at month end, the tool draws the same line either way.
The integrations that actually cause incidents are the ones no discovery tool sees well: scheduled tasks, file drops on shares, linked servers, hard coded IPs, SSIS packages, and service accounts whose original owner left the company two reorgs ago.
Every app needs two independent scores, business criticality and technical fitness, because either one alone gives you a wrong answer. A business critical app with terrible technical fitness and a throwaway app with great technical fitness both look like "medium priority" if you only track one axis.
Tooling is the floor, not the ceiling. It tells you what's there. It never tells you why it's there, or who will be furious if you turn it off. That part is interviews.
This lesson feeds directly into L03 (the 6 R's), you cannot make a rehost/replatform/refactor/retire decision on an application you haven't actually characterized.

Intuition.

Picture being handed the keys to a building you've never entered, with an assignment to move everyone inside it to a new building across town, on a deadline someone else picked. You don't get a floor plan. What you get is a list of room numbers from the property manager's badge access system.

You could start knocking down walls based on the badge log. Room 214 shows heavy foot traffic during business hours, clearly important, move it early. Room 311 shows a single badge in on the last Friday of every month, looks abandoned, deprioritize it. Except room 311 is where the controller closes the books, and that "occasional" access is the only access it ever needed. Meanwhile room 214 is the break room.

The badge log is real data. It is also not the floor plan, not the org chart, and not the fire evacuation plan. It tells you traffic. It does not tell you purpose, ownership, or consequence.

Application discovery in a migration is the same instrument with the same blind spot. A network flow scanner sees traffic, bytes crossing a port between two IPs, with the same fidelity a badge reader sees foot traffic. It cannot see purpose. Purpose lives in a person's head, in a runbook nobody updated since 2019, or nowhere at all because the person who knew retired. Your job in this lesson's rung of the ladder is to build the floor plan: run the instrument, get the traffic data, and then go interview the building's actual occupants until the traffic data and the truth converge, or until you've documented exactly where they don't.

What's actually happening.

The Azure Migrate appliance, current shape.

Azure Migrate is the umbrella hub in the Azure portal for discovery, assessment, and migration, that hasn't changed. What has changed is what used to sit next to it. Movere, a separate discovery and analytics acquisition Microsoft folded in years ago, was retired March 1, 2024. If you see Movere referenced in older material, treat it as dead; its capability lives inside the Azure Migrate appliance now, not as a separate product you'd install.

The appliance is a VM (or set of VMs) you deploy into the source environment, on prem datacenter, another cloud, doesn't matter, that talks outward to the servers being assessed and phones home to the Azure Migrate project. Two discovery modes, and picking the wrong one for your environment is a classic first week mistake:
Agentless discovery, for VMware and Hyper V. The appliance talks to vCenter or the Hyper V hosts directly, pulls inventory and performance metadata without installing anything on the guest VMs. Fast to stand up, low blast radius (you're not touching production guests), but it depends on hypervisor level visibility, if a workload has been P2V'd oddly, or lives on infrastructure the appliance can't reach, you get gaps.
Agent based discovery, for physical servers, VMs on other hypervisors, and workloads sitting in AWS or GCP that you want folded into the same assessment. Requires installing a lightweight agent on each machine. More setup per box, but it's the only path when there's no cooperative hypervisor layer underneath.

You commonly run both in the same engagement: agentless against the VMware farm that's 80% of the estate, agent based against the physical SQL Server clusters nobody virtualized because "performance" (verify that reasoning before you believe it, sometimes it's true, sometimes it's inertia).

Two capabilities worth knowing exist, both because they're new enough that older training material and older colleagues won't mention them, and both currently narrower than the core VM discovery:
Azure Files assessments, SMB and NFS file share discovery and migration planning, useful when the estate includes file servers, not just application VMs. Wealth management shops accumulate these: shared drives full of PDFs, statements, scanned signature cards, that nobody catalogued because "it's just files."
SAP system discovery, import based, currently in public preview, for pulling SAP inventory into the same assessment picture. Narrow relevance unless the estate includes SAP, but worth knowing it exists rather than assuming SAP requires an entirely separate discovery exercise from scratch.

Assessment: readiness, right sizing, cost, three different questions.

Once discovery has populated the inventory, "assessment" is actually three distinct outputs people tend to run together in conversation:
Azure readiness, will this VM, as configured, actually run as an Azure VM or as a target PaaS service? This catches things like unsupported OS versions, disk configurations Azure doesn't support as is, or a boot configuration that won't lift cleanly.
Right sizing, and this is where the appliance earns its keep over a guess. Azure Migrate builds its VM size recommendation from actual collected performance history (CPU, memory, disk IOPS, network throughput over a real observation window), not from the label on the box. The on prem VM sized for a Black Friday style peak eight years ago that never recurred gets right sized to what it actually uses, not what its spec sheet claims it needs. This is one of the few places early in a migration where you can show a sponsor a concrete number ("this tier of VM, this monthly cost") instead of a vibe.
Cost projection, an estimate built from the right sized target and current Azure pricing, useful for portfolio level budgeting and utterly useless as a promise. Treat every number that comes out of this as a planning input for the business case, not a commitment, pricing and licensing shift, and this guide keeps that discussion qualitative on purpose (see the companion guides on cost).

Keep those three straight in your own head even when a sponsor conflates them. "Is it ready" and "what size" and "what will it cost" are three different reports answering three different worries, and a sponsor who only hears "the assessment says $4,200/month" hasn't heard the readiness caveats that number is standing on.

Dependency mapping and its blind spot.

Azure Migrate's dependency visualization draws its map from observed network flows, which server talked to which other server, on which port, how often. This is genuinely useful and genuinely incomplete, and the incompleteness is structural, not a bug you can configure away.

A flow map shows you, observed daily. It cannot tell you whether that connection is the application's primary read/write path, or a linked server query that fires once, at 11:58 PM on the last business day of the month, to pull a number into a compliance report nobody in engineering has ever opened. Both connections look identical in the flow data: same port, same protocol shape. The frequency differs, and if your observation window happens to straddle a month end, you'll catch it, if it doesn't, you won't, and the map will simply be silent about a dependency that will break the migration cutover.

This is the single most common way a "clean" discovery turns into a 2 AM incident: the flow map was accurate for everything it saw, and it never saw the thing that mattered because the thing that mattered doesn't run on a schedule discovery bothered to observe.

The integrations that actually bite.

In practice, on real engagements, the dependencies that cause pain cluster into a short, recognizable list, and every one of them is invisible or near invisible to network flow discovery:
Scheduled tasks, Windows Task Scheduler jobs, cron equivalents, SQL Agent jobs, sitting on a box with no entry in any architecture diagram, running a script that moves money, closes a batch, or triggers a downstream system. Nothing about a scheduled task shows up as a "dependency" until it fires.
File drops on shares, Application A writes a CSV to a UNC path; Application B, on a timer, polls that path and picks it up. No network connection between A and B exists in any meaningful sense the flow tool tracks, the coupling is a filesystem, and it is invisible to anything watching sockets.
Linked servers, SQL Server's cross server query feature. A database on Server X can query tables on Server Y as if they were local. This shows up in flow data as an ordinary SQL connection with no indication that it's structural, no indication of which stored procedures depend on it, and often no indication in the source app's own code, because the linked server reference is buried in a stored procedure nobody reads.
Hard coded IPs, connection strings, config files, and scripts that reference instead of a hostname. These survive server renames, survive documentation updates, and turn a routine "swap the database server" step into a grep the entire codebase exercise you discover you need at the worst possible moment.
SSIS packages, SQL Server Integration Services ETL jobs that move data between systems on schedules, frequently authored years ago by someone no longer at the company, frequently touching more source and destination systems than the package's name suggests.
Service accounts whose owner left, a domain account with a name like svc reporting that three applications authenticate as, that nobody currently employed can explain the full blast radius of resetting, disabling, or rotating.

None of these show up cleanly as "the tool found a dependency." They show up as the thing that breaks in week six, and the tell is almost always the same shape: something that ran fine for years suddenly can't find a file, can't reach a server, or can't authenticate, and the person who'd know why isn't in the room anymore.

Two axes, not one: business criticality and technical fitness.

Once you have an inventory and a dependency picture, the temptation is to sort applications into a single priority list. Resist it, you need two independent scores, because collapsing them into one produces the wrong ranking for the two categories that matter most.

Business criticality: how much does the organization care if this breaks, and how fast? Ask: revenue impact, regulatory exposure, customer facing visibility, number of people who'd escalate within the hour if it went down. A trade settlement system and an internal expense report tool sit at opposite ends of this axis even if their servers look identical in a CMDB.

Technical fitness: how healthy is the thing, independent of who cares about it? Ask: is the platform end of support, is the codebase understood by anyone currently employed, does it have tests, does it have a known architecture, is it coupled to a dozen other systems or basically self contained. A well architected app on a supported platform has high technical fitness even if almost nobody uses it; a business critical app running on an unsupported OS with no one left who understands it has terrible technical fitness despite mattering enormously.

The reason you need both, simultaneously, before touching the 6 R's (L03): a single "priority" score hides exactly the two combinations that most determine strategy.
High criticality + low fitness is your highest risk, highest attention application. It's also usually the one furthest along in "we've been meaning to deal with this" avoidance, precisely because it's scary. This is where refactor or replatform conversations belong, and where a rehost and hope approach fails hardest.
Low criticality + high fitness might be a legitimate Retire or Retain candidate, and if you only tracked one score you'd never surface that this app is cheap to leave alone, or cheap to kill outright, both genuinely useful outcomes that a single blended "priority" number obscures.

Score both axes independently, plot every app on a 2x2, and only then start reasoning about strategy per quadrant. This is the artifact for this lesson.

Interviews as the ceiling; tooling as the floor.

Everything above, the appliance, the flow maps, the two axis scoring, is the floor. It's mechanical, it's repeatable, and it's honest about only ever telling you what it directly observed. None of it will tell you that the "legacy reporting app" nobody's opened in the flow logs is actually opened once a year by an external auditor who will escalate to the CFO if it's gone. None of it will tell you that the service account behind that dusty SSIS package belongs to someone who left eighteen months ago and that the package has been quietly failing and silently retrying for the last six of those months.

That information lives in people, and getting it requires actual interviews, with the app owner if one still exists, with the DBA who's been there longest, with whoever handles the help desk tickets when something in this app's orbit breaks. The interview isn't a formality to check a box before the "real" assessment; it's where the tooling's floor gets raised toward an actual ceiling of understanding. Treat every interview finding as a correction to the tool's inventory, not a footnote next to it, update the dependency map, don't just note the conversation happened.

The workflow (copy this).
Scope the assessment project. Stand up an Azure Migrate project in the target subscription. Decide the environment boundary up front (this datacenter, this business unit, this application family), scope creep during discovery is real and it stalls the whole engagement.
Deploy the appliance. One or more Azure Migrate appliance VMs in the source environment, with network reachability to what you're discovering. Confirm outbound connectivity to Azure before you assume discovery is running, a firewalled appliance silently produces an empty inventory, not an error you notice immediately.
Choose discovery mode per source. Agentless against VMware/Hyper V where the hypervisor gives you visibility; agent based for physical boxes and any AWS/GCP workloads in scope. Don't default to one mode for the whole estate without checking which servers actually need the other.
Let performance data accumulate over a real window before you trust right sizing output, a snapshot of one Tuesday afternoon is not representative of month end batch load, quarter end reporting spikes, or the annual close. The longer the collection window, the more the right sizing reflects reality rather than a moment.
Run the readiness and cost assessments and separate the three outputs in your own notes and in what you present: what's Azure ready as is, what needs right sizing based on real usage, what the rough cost projection is. Don't hand a sponsor one number that quietly blends all three.
Pull the dependency/flow map and treat it as a first draft, not a finished picture. Cross reference it against every scheduled task list, every SSIS catalog, every linked server inventory (sys.servers on each SQL instance), every file share, and every service account's group membership you can pull directly from the source systems, these live outside network flow visibility entirely.
Interview the owners. For every application above a criticality threshold you set, and for every dependency the flow map found but couldn't explain, talk to a human. Ask specifically about monthly/quarterly/annual jobs, the discovery window almost never covers a full year, so anything on a longer cadence has to be asked about, not observed.
Score every application on both axes, business criticality and technical fitness, independently, and plot the portfolio on a 2x2.
Produce the inventory artifact (below) and get it reviewed by someone who's been at the company longer than the migration project has existed. They will correct entries. That's the process working, not a failure of step 1 8.

Discovery and assessment pipeline, tooling builds the floor, interviews raise it to a ceiling, both axes feed the 6 R's.

Produce the artifact.

Build an application inventory sheet, one row per application, not per server (a single application is often several servers; a single server sometimes hosts several unrelated applications, which is its own discovery finding worth flagging). Minimum columns:

The "open questions" column is not optional filler, an inventory that claims full confidence on every row is the tell that interviews were skipped. A field manual inventory has gaps marked as gaps, not silently filled with assumptions.

Once every row has both scores, plot the 2x2 (criticality no fitness) as a companion artifact. That plot, not the raw spreadsheet, is what you bring into the 6 R's conversation in L03, it's the thing a sponsor can look at for ten seconds and understand where the risk concentrates.

Pitfalls.
Trusting the flow map as complete. The tell: a migration wave goes smoothly for weeks, then a batch job that only runs on the 15th, or at quarter end, fails because a dependency the flow map never saw got severed. The fix isn't a better tool, it's explicitly asking, in every interview, "what runs on this monthly, quarterly, or annually that wouldn't have shown up in a few weeks of network traffic?"
Treating right sizing as a one time number. The tell: right sizing was based on a performance window that happened to be a quiet month, and the target VM falls over the first time month end batch processing hits it in production. Collect over a window long enough to include the cadence risks you're tracking.
Collapsing criticality and fitness into one priority score. The tell: the highest risk applications (high criticality, low fitness) get the same treatment as merely popular ones, and the cheap Retire/Retain candidates never surface because they look "medium priority" instead of "actually done, ship it."
Skipping interviews because the tooling output looks thorough. The tell: the inventory has no "open questions" column, or that column is empty everywhere. A completed looking spreadsheet is not the same as a completed discovery, it's often the sign discovery stopped one step too early.
Not asking who owns a service account. The tell: a migration cutover step involves rotating or reissuing a credential, and three unrelated applications go down because they were all quietly authenticating as the same forgotten service account. Ask about service account ownership explicitly; it will not surface on its own.
Confusing "discovered" with "understood." The tell: an app shows up cleanly in the inventory with servers, dependencies, and a right sized target, and everyone treats it as ready for a 6 R's decision, but nobody's actually looked at what the application does, who uses it, or why. Discovery inventories machines. Assessment scores health. Neither one is the same as knowing the business.
Assuming one server equals one application, or vice versa. The tell: a "simple" rehost turns out to involve untangling three unrelated applications sharing a box, or one application turns out to be spread across a dozen VMs nobody had connected. Verify the application to server mapping explicitly; don't inherit whatever grouping the CMDB happened to have.

Common misconception.
"The Azure Migrate appliance gives us a complete dependency map, if it's not in the flow data, it's not a dependency."

Network flow discovery only sees what crosses a monitored socket during the observation window. It cannot see filesystem based coupling (file drops on shares), it cannot distinguish a structural linked server dependency from routine SQL traffic, it cannot see a scheduled task that hasn't fired yet, and it cannot see anything on a cadence longer than the collection window. A "complete" flow map is complete only for what it observed, treat every flow map as a first draft that interviews and manual cross referencing (scheduled tasks, linked servers, SSIS catalogs, file shares, service accounts) are required to close out.
"Technical fitness and business criticality are basically the same thing, important apps get more engineering attention, so they end up healthier."

They're independent in practice, often inversely correlated. The most business critical apps are frequently the ones nobody has dared touch, running on unsupported platforms, understood by nobody currently employed, precisely because their criticality made every past attempt to modernize them feel too risky to start. Score both axes separately or you will misjudge exactly the applications that matter most.

Check yourself.

Why did Movere's retirement (March 1, 2024) matter to how you'd describe current Azure discovery tooling?
Movere was a separate discovery/analytics product Microsoft had acquired; it's retired now, and its capability has been folded into the Azure Migrate appliance itself rather than existing as a standalone tool. Describing Movere as a current option, or as a separate step from the Azure Migrate appliance, is describing a dead product.

You're discovering a mixed estate: a VMware farm, a handful of physical SQL Server boxes, and some workloads still running in AWS. Which discovery mode applies to each, and why?
VMware farm: agentless discovery, since the appliance can pull inventory and performance data directly from vCenter without touching the guest VMs. Physical SQL Server boxes and the AWS workloads: agent based discovery, since there's no cooperative hypervisor layer to query, an agent has to be installed on each machine directly.

A dependency flow map shows a daily connection from AppServer01 to SqlServer04 on port 1433. What does this tell you, and what does it not tell you?
It tells you a SQL Server connection exists and roughly how often it's used. It does not tell you whether that connection is the application's primary data path or something narrower and easy to miss the importance of, like a linked server query fired only during a specific business process. Frequency and protocol shape alone can't distinguish "this is core to the app" from "this fires rarely for a narrow purpose", that distinction requires asking a person.

Why do you need business criticality and technical fitness as two separate scores rather than one blended priority score?
Because the two most decision relevant combinations, high criticality with low fitness (your highest risk apps, candidates for serious refactor/replatform attention) and low criticality with high fitness (candidates for Retire or Retain, genuinely low effort good outcomes), both get hidden by a single blended score that averages them into "medium priority." You need the 2x2, not the average.

Name three dependency types that a network flow based discovery tool is structurally unlikely to surface, and why each is invisible to it.
Any three of: scheduled tasks (invisible until they fire, and may run on a cadence outside the observation window); file drops on shares (the coupling is filesystem based, not a socket connection); SQL linked servers (show up as ordinary SQL traffic with no marker that they're structurally load bearing); hard coded IPs in config/scripts (not a "dependency" the flow tool categorizes at all, just an address); SSIS packages (scheduled ETL jobs, same blind spot as scheduled tasks); service accounts whose owner left (an identity/ownership gap, not a network traffic pattern at all).

Why is "the inventory has no open questions left" a warning sign rather than a sign of a thorough discovery?
Because a real discovery, especially one that includes interviews probing for off flow map dependencies and long cadence jobs, almost always surfaces things you don't yet fully understand (an unexplained service account, a job whose full downstream impact nobody could confirm, an app owner who's unsure themselves). An inventory with zero open questions more often means interviews were skipped or discovery stopped early than that everything was genuinely resolved.

Terms used.
Azure Migrate appliance, see./dictionary.md
Agentless discovery / agent based discovery, see./dictionary.md
Right sizing, see./dictionary.md
Dependency/network flow mapping, see./dictionary.md
Linked server, see./dictionary.md
SSIS (SQL Server Integration Services), see./dictionary.md
Business criticality / technical fitness, see./dictionary.md

Going deeper.
L01 why migrate what goes wrong.md, the organizational pressures that determine why discovery is happening at all, and why the deadline was probably set before it started.
L03 six rs real decision.md, what you do with the inventory and the 2x2 you just built: choosing a strategy per application, not per portfolio././reading codebases/ index.md, companion guide for the technical fitness half of the scoring: how to actually assess code health on an app nobody currently on the team wrote.


Part 7. Six Rs Real Decision.

The 6 R's as a real decision, not a slide.
The 6 R's aren't a taxonomy for a slide deck, they're six bets you place per application, with real money and real risk behind each one, and the wrong bet is invisible until month nine.

Tier: Novice
Lesson handle:

TL;DR.
Azure uses six R's: Rehost, Replatform, Refactor/Re architect, Repurchase, Retire, Retain. That's it, don't import AWS's seventh ("Relocate"); Microsoft's own docs don't use it.
The decision is made per application, never per portfolio. "We're rehosting everything" and "we're modernizing everything" are both symptoms of skipping assessment, not strategies.
The two symmetric failure modes: uniform rehosting (every on prem sin, now billed by the hour) and uniform refactoring (a program that rewrites four apps beautifully and migrates none on schedule).
Retire is the highest ROI decision nobody proposes. An app you kill is one you never migrate, test, cut over, secure, or pay a cloud bill for. It is not a technical decision, it's the one everyone is afraid to make first, so make it early and make it with data.
Retain is not failure. Some apps are correctly finished where they stand. Saying so out loud, in a program built to move things, takes more nerve than saying "refactor."
The inputs that actually drive the choice: remaining useful life, rate of change, coupling, licensing exposure, team capability, and the deadline someone handed you before discovery started.
A sponsor who hears "refactor" hears "late." Your job is to reframe the timeline honestly, not to pick "rehost" to make the slide look calmer.

Intuition.

Picture six moving companies bidding on the same house move, and the house is a hoarder's house, decades of stuff, some of it load bearing furniture, some of it a pile of newspapers nobody's touched since 2011.
Rehost is the company that shows up, boxes everything exactly as it sits, newspapers, load bearing furniture, the broken lamp you've meant to fix for years, and truck it to the new place. Fast, cheap to quote, and now you're paying rent on a bigger truck's worth of stuff you didn't need.
Replatform is the same crew, but they'll swap the moving boxes for better ones and put the TV on a proper mount at the new house, small upgrades that don't touch what's inside the boxes.
Refactor/re architect is gutting the house before it moves: new floor plan, load bearing walls reconsidered, maybe it's not a house anymore, it's three apartments. Correct for some rooms. A brutal, expensive idea for the whole house, and it will not be done by moving day.
Repurchase is admitting IKEA sells this exact bookshelf assembled, cheaper than moving your rickety one, so you buy the SaaS/PaaS bookshelf instead.
Retire is the skip in the driveway. Nobody wants to be the one who says "we should just throw this out," because it feels like admitting the newspapers mattered once. They didn't. Throwing them out is the single fastest, cheapest, lowest risk action in the entire move, and it is almost always undersubscribed.
Retain is leaving the shed exactly where it is, because moving it costs more than it's worth and nobody's using it for anything that requires it to move.

The mistake most programs make is hiring one moving company for the whole house and letting them apply their one technique to every room. The correct crew makes six separate decisions, room by room, informed by what's actually in each box, which means someone has to open the boxes first (that's discovery and assessment, the lesson before this one).

What's actually happening.

The lineage, briefly, because it explains the vocabulary drift you'll hit in the wild.

Gartner published the original five R's in 2010 (Rehost, Refactor, Revise, Rebuild, Replace, different words, same shape). AWS adapted and expanded this to six R's in 2016 (Rehost, Replatform, Repurchase, Refactor, Retire, Retain), which is the vocabulary that stuck industry wide. AWS later added a seventh, Relocate, for infrastructure level moves (think: VMware workloads moved wholesale onto VMware Cloud on AWS) without any application level replatforming.

Azure never adopted the seventh. Microsoft's own Cloud Adoption Framework documentation uses the six: Rehost, Replatform, Refactor/Re architect, Repurchase, Retire, Retain. If you're pulling reference material from an AWS flavored guide or a consultant's old deck that says "7 R's," drop "Relocate" when you're speaking Azure, there's no equivalent term Microsoft uses for Azure native migrations, and inventing one in front of a client reads as not knowing the platform you're being paid to migrate them to. One sentence of lineage is enough to have in your pocket; don't turn this into a taxonomy debate in the room.

The six, what they mean operationally.

Rehost, "lift and shift." VM goes to VM (on prem Hyper V/VMware becomes Azure IaaS), largely unchanged. Fastest to execute, lowest engineering risk during the move itself, and the one most likely to be chosen by default because it requires the least up front thinking. That's exactly its danger: it is easy to sell to a sponsor who wants a date, and it silently inherits every on prem architectural decision, the app that scales by throwing a bigger box at it, the nightly batch job that assumes local disk, the license that assumes a fixed core count, into an environment that is metered by the hour and charges you for every one of those assumptions, forever, not once.

Replatform, "lift, tinker, and shift." Small, targeted changes that don't touch the app's architecture but do reduce operational burden: swap SQL Server on a VM for Azure SQL Managed Instance, move a web app's IIS instance into Azure App Service without rewriting it, containerize without redesigning. This is where most of the good migration decisions live, because it captures real operational upside (managed patching, managed backups, autoscale) without the cost and schedule risk of a rewrite. It's also the category most often skipped in favor of straight rehosting, because replatforming requires someone to actually understand the app well enough to know what's safe to swap out from under it.

Refactor / Re architect, genuine redesign: monolith to services.NET Framework to modern.NET with a real architecture change, database schema redesign, event driven rework. Highest potential payoff (cost, scalability, velocity), highest cost and schedule risk, and the only R where "we didn't finish" is a realistic outcome even with good management. Reserve it for applications with a long remaining useful life, active rate of change, and a team that can actually own the result afterward, refactoring something nobody will maintain post migration is building a museum piece.

Repurchase, replace the custom or legacy app with a SaaS or PaaS product that does the same job. The homegrown expense report tool becomes a licensed SaaS product. This trades engineering effort for a subscription and someone else's roadmap, a real and often underused option, especially for the boring line of business apps that were only ever custom because "that's what we built in 2003," not because they need to be custom.

Retire, decommission it. Doesn't move anywhere because it shouldn't exist anymore.

Retain, leave it where it is, on purpose, for now or indefinitely. Not every app needs to be in Azure. Some genuinely don't clear the bar (see below).

Per application, not per portfolio.

The failure that shows up in real programs is choosing the R at the portfolio level instead of the application level, and it happens in both directions:

Uniform rehosting. A program under deadline pressure (see L01, the lease expiring, the datacenter exit date) declares "we're lifting and shifting everything, full stop." This gets the wave numbers moving and produces a clean looking Gantt chart. Eighteen months later the organization has a cloud bill nobody understands, because the app that scaled by adding cores to one giant box now scales by adding a bigger, more expensive VM SKU every quarter; the on prem architecture that made sense when compute was a sunk capital cost is now a recurring operating expense with the same inefficiencies, metered. The org concludes "cloud is expensive", which is true, for the specific thing they built, which is a datacenter architecture wearing a cloud bill.

Uniform modernization. The opposite failure, usually born from an earnest architecture team that got the mandate and ran with it: "we are modernizing our estate." Four flagship apps get beautifully refactored to microservices with proper CQRS and event sourcing. The other one hundred and forty apps in the portfolio don't move, because the team spent the whole budget and timeline on the four, and the migration deadline (datacenter lease, hardware EOL) doesn't care that the refactor was well engineered. This is the failure mode that looks the most like good engineering from inside the room, which is exactly what makes it dangerous, nobody sounds the alarm on "we're doing this properly," until the bill for the datacenter you were supposed to have vacated arrives.

Both failures share a root cause: the R was chosen by program level policy instead of by looking at each application's actual shape. The six R's are a menu, not a mandate, and the entire point of discovery and assessment is to generate the per application evidence that makes the choice defensible instead of political.

The decision inputs.

For each application, weigh:
Remaining useful life. An app scheduled for replacement or sunset in eighteen months doesn't earn a re architect, rehost it or retain it and let the sunset do the rest of the work.
Rate of change. An app with an active backlog and a team shipping features monthly is a refactor candidate; an app that hasn't had a commit in two years almost never is, no matter how ugly its architecture looks, because there's no one left who'll benefit from the cleaner version.
Coupling. How many other systems touch this one, shared database, linked servers, file drops, a scheduled task that "just runs"? High coupling raises both the cost of leaving it alone (it drags the whole cluster's migration wave with it) and the cost of refactoring it in isolation (you can't safely change its contract without touching everyone downstream). This is precisely the blind spot named in L02: the tool sees a port 1433 connection, not that it's a linked server used only at month end.
Licensing exposure. An app running an end of life OS or database version, or paying for licensing that doesn't map cleanly to a cloud model, has a forcing function that favors action (replatform or refactor) over rehosting the same license problem into a new environment. Keep this qualitative in your own analysis and in front of the client, terms and hybrid benefit programs change; the shape of the exposure (unsupported OS, EOL SQL version, a license tied to physical core counts) doesn't.
Team capability. Refactoring to microservices with an event driven backbone is a real technical option and a fantasy if the team that owns the app post migration has never operated a distributed system. The R has to be one the inheriting team can actually run, not just one the migration team can build.
The handed down deadline. Someone above you has already picked a date, the datacenter lease expiry, an executive commitment, a board deadline. That date didn't come from application assessment; it came from a lease or a calendar. Your job is to fit the right R to the available time per application, which sometimes means "rehost now, replatform in wave two" is the honest answer for an app that deserves better than a rehost but doesn't have the runway for it before the deadline.

One application's path through the six R's, the same tree run once per app, not once for the portfolio.

Why Retire is the highest ROI outcome nobody proposes.

Every application that gets retired is one that never needs an assessment deep dive, a migration runbook, a cutover rehearsal, a reconciliation pack, a new set of firewall rules, an Entra ID app registration, or a monthly Azure bill. Retirement isn't a discount on the migration cost, it's the entire migration cost, avoided.

Nobody proposes it first because retiring an app someone owns feels like an accusation. The unspoken read is "you're telling me my system doesn't matter," and that's a political cost most engineers on a migration team aren't paid enough, or don't have the standing, to absorb early in an engagement. So Retire gets discovered late, if at all, usually by an outsider (you) willing to ask the question everyone internally has stopped asking.

Build the case with evidence, not opinion:
Last login, when did a human last authenticate to this application? Query the identity provider or app level session table.
Last write, when did the underlying database last receive an INSERT/UPDATE outside of scheduled maintenance? A read only app with no writes in a year is a strong retire signal even if people still glance at it.
Last invocation, for a service or API, when was it last called by anything other than a health check? IIS logs, App Insights, or a reverse proxy's access log will tell you.

A rough T SQL sketch for the last write half of that case, run against a candidate database:

Pair that with an honest caveat you say out loud to the business owner: DMV stats reset on service restart and don't survive a failover, so "no writes since restart" needs corroborating evidence (audit columns, application logs, a direct conversation with the team that's supposed to own it) before you present it as fact. The point of the query isn't proof, it's a lead that turns a vague "does anyone still use this?" into a specific, falsifiable claim you can bring to the human interview that closes the gap (see L02's point about interviews as the ceiling on top of tooling as the floor).

When you bring a retirement case to a sponsor, bring the evidence and the deletion isn't the ask, a formal decommission timeline with a fallback window is. "No logins in fourteen months, last write eleven months ago, here's the plan to freeze it, archive the data per the retention policy, and pull the plug in sixty days" is a proposal a nervous business owner can say yes to. "Can we just kill this?" is not.

Why Retain is a legitimate engineering answer.

In a program built entirely around the verb "migrate," saying "this one doesn't move" takes real professional nerve, it can read as you didn't get to it rather than you decided it correctly. Retain earns its place when:
The app is stable, cheap to run, and low rate of change, genuinely finished, not merely unloved.
It's tightly coupled to on prem infrastructure that isn't moving in this program (a physical instrument, a piece of hardware with a driver that only runs on that exact OS, a compliance boundary that keeps certain data on prem by policy).
The cost of moving it exceeds any plausible benefit, and nobody can articulate what "better" looks like once it's in Azure.
It's already correctly slated for retirement in a later, separate initiative, and re platforming it now is wasted motion.

The discipline here is the same one you bring to Retire: back it with the same last login/last write/rate of change evidence, not a shrug. "We looked and it doesn't clear the bar" is a defensible engineering conclusion. "We ran out of time so we're leaving it" is not, even if it's sometimes the honest truth, say that explicitly rather than dressing it up as a decision.

Defending the choice to a sponsor who hears "refactor" as "late".

This is the conversation that actually determines whether your 6 R's analysis survives contact with the org chart. A sponsor under a hard deadline hears the word "refactor" and translates it, correctly, into "this will take longer than rehosting." Your job is not to talk them out of that translation, it's accurate, but to make the tradeoff visible instead of letting "rehost everything" win by default because it's the only option that sounds fast.

What works in the room:
Show the bill, not just the timeline. A rehosted app that inherits an inefficient scaling model has a monthly number attached to it, forever. Put a rough shape of that number next to the one time cost of replatforming or refactoring. Sponsors who won't budge for engineering elegance will budge for a recurring cost line that compounds.
Split the app, not the program. You rarely need to refactor the whole application to get the win. Identify the one component actually driving the pain (the batch job, the reporting engine, the piece with the licensing exposure) and propose refactoring that, rehosting the rest, on the same timeline. This is a preview of the strangler fig approach covered in L07, you don't need the full pattern to borrow its instinct here.
Sequence it, don't cancel it. "Rehost now to hit the datacenter exit date, replatform in wave two once we're out of the burning building" is an honest, fundable plan. It gives the sponsor their date and gives the application its eventual right sized outcome. Write this down as a follow on commitment, not a vague someday, a wave two item with an owner is a plan; an unwritten intention is a wish.
Name the failure mode you're avoiding. Say the quiet part: "if we rehost this as is, in a year we'll be paying cloud rates for an on prem architecture, and the story becomes 'cloud didn't save us money', which will be true, and it won't be cloud's fault." Sponsors respond to a named, specific future regret far better than to an abstract architectural argument.

Keep a written record of every 6R decision and the reasoning behind it, a lightweight ADR per application, or per cluster of similar applications, following the same discipline as any other architecturally significant decision (see design docs adrs). Six months from now, when someone asks "why did we rehost the claims intake app instead of refactoring it," the answer needs to be a document, not a memory.

The workflow (copy this).
Start from the discovery inventory, not a blank spreadsheet, you need the business criticality and technical fitness classification from L02 before you can make a single 6R call responsibly.
Run the Retire pass first, across the whole portfolio, before touching any other R. Pull last login, last write, last invocation signals for every candidate. This is the highest leverage hour you'll spend on the whole engagement, every app you retire here shrinks every later phase.
Run the Retain pass second. Ask, per remaining app: is there any plausible reason this needs to move in this program? If the honest answer is no and it's cheap and stable, mark it Retain and write down why.
Run the Repurchase pass third. For the remaining commodity, non differentiating apps (expense tools, ticketing, generic CRUD line of business apps), check whether a SaaS/PaaS product already does the job.
For everything left, score against the decision inputs, remaining useful life, rate of change, coupling, licensing exposure, team capability, deadline runway, and sort into Rehost / Replatform / Refactor.
Cluster by dependency, not alphabetically. Apps that share a database or a service account move in the same wave regardless of which R they individually earned, a Retire decision on one app in a tightly coupled cluster can be blocked by three Rehost decisions on its neighbors, and you need to see that before you promise a date.
Write the per application (or per cluster) decision down with the reasoning, in the same lightweight ADR format the rest of the program uses.
Take the draft to the business/sponsor conversation before it's final. The evidence for Retire and Retain especially needs a human who owns the app to confirm or correct it, "nobody's logged in in a year" sometimes means "it's dead" and sometimes means "the one person who uses it logs in quarterly for close." Find out which before you put it in the plan.

Produce the artifact.

Build a 6R decision table, one row per application (or per tightly coupled cluster), as the actual working artifact you carry into the sponsor conversation and into the wave planning workstream. Minimum columns:

Every row needs an owner sign off column, because the artifact's real job is to convert a technical recommendation into something a business owner can read, dispute, and ultimately approve, not to be technically correct in a vacuum nobody signs.

Pitfalls.
Choosing the R before discovery finishes. A program pressured for a quick answer will sometimes pick R's off a gut feeling in week one. The tell: nobody can point to the last login/last write evidence behind a Retire or Retain call, or the coupling map behind a Rehost call, it's vibes with a spreadsheet around it.
Rehosting the licensing problem forward. Moving a SQL Server edition or an OS version that's already end of life onto an Azure VM without addressing it just moves the exposure into a more expensive box. The tell: the migration plan has no line item for OS/DB version remediation, and nobody's asked whether the current license even maps cleanly to the target.
Refactoring for the résumé, not the app. A well meaning architect proposes microservices for an app with two developers and a stable, boring feature set. The tell: the proposed target architecture is more sophisticated than anything the team currently operates, and nobody's asked who runs it after the migration team leaves.
Treating Retire as a technical decision you can make unilaterally. Killing an app without the business owner's explicit sign off, even when the usage data is unambiguous, creates the worst possible failure mode: the one time in five years someone needed it (month end, an audit, a regulator's request), and it's gone. The tell: the retirement plan has no named business approver, just an engineering conclusion.
Conflating "high criticality" with "must refactor." Some of the most business critical apps in a regulated shop are also the most stable and least in need of architectural change, they're critical because they're boring and correct, and a refactor introduces risk for no offsetting benefit. The tell: "it's mission critical" is used as the entire justification for a re architect, with no rate of change or team capability evidence attached.
Letting coupling get discovered during cutover instead of during the 6R exercise. The tell: a Retire or Refactor decision gets reversed mid migration because someone finds a linked server or a scheduled task nobody accounted for. This is the same blind spot L02 names for dependency mapping, it bites hardest right here, when it invalidates a decision you'd already sold to the sponsor.
No written reasoning behind the choice. Six months later, "why did we rehost this instead of refactoring it" gets answered with a shrug instead of a document, and the same debate happens twice. The tell: the 6R table has a "chosen R" column and nothing in the "reasoning" column beyond the R's name restated.

Common misconception.
"The 6 R's are a maturity ladder, Retire and Retain are what you do when you 'can't' modernize, and Refactor is the sophisticated, senior engineer choice."

This gets it backwards. Retire is frequently the most sophisticated call on the table, because it requires evidence gathering, political nerve, and the humility to conclude that the best engineering answer for this application is that it stop existing. Refactoring the wrong app, one with no remaining useful life, no active team, no runway before the deadline, isn't senior judgment, it's a well executed mistake. The six R's are a menu sorted by application fit, not a ladder sorted by prestige.
"We should pick one strategy and apply it consistently across the portfolio so the program is predictable."

Consistency at the process level (how you assess, how you document, how you sign off) is good. Consistency at the decision level, the same R for every app, is exactly the uniform rehost or uniform modernize failure this lesson names. Predictability comes from a repeatable per application process, not from a single answer applied to every application.

Check yourself.

How many R's does Microsoft's Azure guidance use, and which one from AWS's list should you not port over?

Six: Rehost, Replatform, Refactor/Re architect, Repurchase, Retire, Retain. Don't port over AWS's seventh, "Relocate", Azure's own Cloud Adoption Framework material stays at six, and using AWS specific vocabulary in an Azure engagement signals you're not speaking the platform's actual language.

Name the two symmetric portfolio level failures this lesson describes, and why each looks reasonable from inside the room while it's happening.

Uniform rehosting (looks reasonable because it hits the deadline and produces a clean looking schedule, but silently inherits on prem architecture into a metered environment) and a uniform modernization program that refactors a few flagship apps beautifully while missing the migration deadline for the rest of the portfolio (looks reasonable because it looks like good engineering, right up until the datacenter lease expires with most of the estate still sitting in it).

What three pieces of evidence build the case for retiring an application, and what's the one caveat you should always attach to that evidence before presenting it?

Last login, last write, last invocation (to the app/API). Caveat: tooling derived signals like SQL Server's DMV usage stats reset on service restart/failover and don't prove absence of use on their own, corroborate with application level audit data or a direct conversation with the business owner before treating the evidence as conclusive.

Why is Retire described as the highest ROI outcome, in mechanism terms rather than as an opinion?

Every app retired never needs an assessment, a migration runbook, a cutover rehearsal, a reconciliation pack, new access grants, or an ongoing Azure bill, it removes the entire downstream cost chain of a migration rather than discounting any single step in it.

A sponsor pushes back on a Refactor recommendation because it threatens the deadline. Name two concrete moves (not "explain the value of good architecture") that keep the recommendation alive without pretending the deadline doesn't matter.

For example: (1) split the application and refactor only the specific component driving the pain while rehosting the rest on the original timeline, or (2) sequence it, rehost now to hit the hard date, and write down a funded wave two commitment to replatform or refactor afterward, rather than letting the recommendation quietly disappear.

Why is "Retain" harder to say out loud in a migration program than "Refactor," even when Retain is the more defensible engineering answer?

The program's entire mandate is framed around the verb "migrate," so recommending that an application not move can read as having run out of time or given up, rather than as a deliberate conclusion, even when it's backed by the same kind of evidence (low rate of change, stable cost, no plausible benefit to moving) that would make Retire or Rehost easy to defend elsewhere.

Terms used.
Rehost, Replatform, Refactor/Re architect, Repurchase, Retire, Retain, see./dictionary.md
Remaining useful life, rate of change, coupling, see./dictionary.md
ADR (Architecture Decision Record), see./dictionary.md

Going deeper./L02 discovery and assessment.md, the inventory and dependency map this lesson's decisions depend on./L04 migrating the database.md, what a Replatform or Refactor decision looks like once it hits the database layer./L07 strangler fig incremental.md, the pattern behind "split the app, don't split the program."././design docs adrs/ index.md, how to write the per application decision record that survives being questioned six months later././backend architecture tradeoffs/ index.md, the broader discipline of weighing architectural options against real constraints, which the Refactor/Replatform choice is a specific instance of.


Part 8. Migrating The Database.

Migrating the database, the hardest and most consequential piece.
The application can be rewritten, restarted, and rolled back. The database is the one component where every mistake is a permanent, dated fact in someone's ledger.

Tier: Intermediate
Lesson handle:

TL;DR.
Pick the target first by compatibility, not by price: Azure SQL Database (PaaS, most restricted), SQL Managed Instance (near full SQL Server surface, PaaS operational model), or SQL Server on Azure VM (IaaS, everything works, you run Windows Update again). The feature gaps, SQL Agent, cross database queries, CLR, linked servers, Service Broker, FILESTREAM, decide the tier before cost ever gets a vote.
The tooling map changed under everyone's feet in the last twelve months: Data Migration Assistant retired July 16, 2025 and Azure Data Studio retired February 28, 2026, taking its Azure SQL Migration extension with it. If a blog post, a colleague, or your own memory says "open ADS and use the migration extension", that path is gone. Current posture: SSMS for assessment and migration, VS Code + the MSSQL extension for day to day query work, Azure Database Migration Service (DMS) as the backend engine, Azure Data Factory + Self Hosted Integration Runtime for schema/data workflows, Azure Arc and Azure Migrate for the estate wide view.
Offline migration is simpler and has real downtime; online migration is operationally heavier and buys you a small cutover window. Choose per database, not per program.
For low downtime moves to Managed Instance, there are two current mechanisms and they are complementary, not competing: Log Replay Service (LRS), source stays online read/write, continuous log replay, sub five minute cutover, works across MI tiers, and the MI link, distributed Always On availability groups, near real time, the only online path to Business Critical, shorter and more predictable cutover.
Validation is not a step at the end, it's a parallel workstream: row counts first (cheap, catches gross failures), per table checksums second (catches silent corruption), business control totals last and most important (catches the thing that technically migrated correctly but is wrong).
Licensing is real money and changes constantly, reason about it qualitatively (Azure Hybrid Benefit exists, reserved capacity exists, the math is a spreadsheet someone else owns) and don't let this guide's numbers go stale on you.

Intuition.

Migrating an application is like moving a business to a new office. You pack the desks, the whiteboards, the coffee machine, annoying, occasionally something breaks, but nothing you packed was authoritative. If the stapler doesn't survive the move, nobody's quarterly numbers are wrong.

Migrating the database is like moving the vault. The vault has to travel with everything in it, in the right order, with a receipt for every item, and there is a specific moment, the cutover, where you close one vault and open the other, and every transaction that happens in the gap between those two events is either lost or duplicated. You don't get to "mostly" move a vault. You get to move it completely and provably, or you haven't moved it.

That's why this is the lesson with the least room for improvisation. The application tier tolerates iteration, deploy, notice a bug, patch, redeploy. The database tier does not tolerate iteration in the same way, because the artifact you're moving is the record of what happened, and a wealth management firm's tolerance for "we think we got all the transactions" is exactly zero.

What's actually happening.

Choosing the target: compatibility first, cost second.

There are three Azure SQL targets, and the honest way to describe them is a spectrum from "managed platform, restricted surface" to "your VM, your problem, your freedom":

Azure SQL Database is the most PaaS of the three, single databases or elastic pools, fully managed, fastest to provision, cheapest to run at small scale. But it doesn't speak the full SQL Server dialect. No cross database queries in the classic sense (elastic query and Azure Synapse Link exist as workarounds, not replacements). No SQL Server Agent, you get Elastic Database Jobs or you rebuild the schedule in Azure Automation / ADF. No CLR integration in the general purpose sense you're used to (there's a newer in process CLR story for Hyperscale, but treat it as an exception to verify, not a default assumption). No linked servers. No Service Broker. No FILESTREAM. If your application's data layer was written assuming it's talking to a full SQL Server box, and after fifteen years of on prem.NET, most are, Azure SQL Database is usually a destination after refactoring, not a lift target.

SQL Managed Instance (MI) exists specifically to close that gap. It supports SQL Agent, cross database queries and transactions within the instance, Service Broker, linked servers (with caveats on non SQL Server linked servers), and it's the instance scoped model your DBAs already think in, logins, instance level jobs, msdb. It does not do CLR with unrestricted assemblies the way a VM does, and FILESTREAM support is still not there. For most enterprise.NET Framework on SQL Server estates doing a genuine lift and shift, MI is the default answer: it gets you off the hardware and onto a managed control plane without forcing an application rewrite first.

SQL Server on Azure VM is IaaS: it is SQL Server, full stop, running on a VM you patch, back up, and pay for as compute plus SQL license (unless you're using Hybrid Benefit, qualitative point, not a number). Every one of the exotic features works because it's the same engine you're running today. This is where FILESTREAM heavy document management schemas, CLR heavy computational databases, and Service Broker orchestrated integration layers land when nothing simpler will hold them.

The decision isn't "which is best," it's "what does this specific database actually use." Build a feature compatibility table per database before you pick, SQL Agent jobs (how many, what do they do), cross database queries (to what, how often), CLR assemblies (what do they do, are they trivial or load bearing), linked servers (to what, is it a monthly batch job or a live dependency), Service Broker (is it wired into the app's messaging), FILESTREAM (how much data, can it move to Blob Storage instead). A database with zero exotic dependencies is a same day Azure SQL Database candidate. A database with SQL Agent jobs and linked servers to two other databases in the same instance is an MI candidate. A database with CLR assemblies doing image processing and FILESTREAM storing the images is a VM candidate until someone budgets time to re architect it, and that re architecture is application work, not database migration work; don't let it block the database team's calendar.

The tooling map, read this section even if you've done this before.

This is the part of the lesson where stale knowledge will actively hurt you, because the tooling changed twice in the last year and both changes killed a tool a lot of existing material still describes as current.

Data Migration Assistant (DMA), the standalone desktop tool that generations of DBAs used to assess SQL Server to SQL Server and SQL Server to Azure compatibility, retired July 16, 2025. It is not downloadable anymore. If you find a runbook, a old blog post, or a colleague's muscle memory pointing at DMA, that path is closed. The assessment capability it provided didn't disappear, it moved into a migration component built into SSMS (SQL Server Management Studio). If your SSMS is old, update it; the assessment and migration workflow now lives there.

Azure Data Studio (ADS), the cross platform, VS Code like client Microsoft had been pushing as the modern SQL tooling story for years, complete with its own Azure SQL Migration extension for online migrations, retired February 28, 2026. Both ADS and its migration extension are gone. If you're reading a guide (including, ironically, earlier drafts of guides like this one) that says "install the Azure SQL Migration extension in Azure Data Studio," that guide is describing a tool that no longer exists. Microsoft's consolidated position: SSMS carries assessment and migration tooling; VS Code with the MSSQL extension carries day to day query and development work, schema compare, schema designer, IntelliSense, source control integration, and Copilot assisted features now live there instead.

Azure Database Migration Service (DMS) is the survivor and the thing everything is consolidating toward. It's the backend engine, the thing that actually performs schema and data migration into any of the three targets, and the current portal experience leans on Azure Data Factory with a Self Hosted Integration Runtime (SHIR) for the schema and data workflow, particularly relevant when your source database sits behind a firewall on prem and needs an agent bridging the two networks.

Azure Arc and Azure Migrate round out the estate view, Arc for bringing on prem SQL Server instances under Azure's management/inventory plane, Azure Migrate for the discovery and assessment layer across the whole server estate (see L02). None of this is exotic; it's the same "know your target list before you touch a single database" discipline from the discovery lesson, applied specifically to the data tier.

Practical framing to give a client or a teammate who learned this five years ago: "We assess and migrate through SSMS, we do our exploratory query work in VS Code with the MSSQL extension, DMS is the engine underneath, and ADF/SHIR handles the schema and data plumbing when there's a firewall in the way." That sentence is the entire current tooling story, and it will need re checking again in a year or two, because this space does not sit still.

Offline vs. online migration.

Offline migration: quiesce the source, migrate the data, validate, bring the app up against the target. Simple to reason about, simple to roll back (the source is untouched and still correct), and the downtime is real, measured in however long the data transfer and validation take, which for a large database is hours, not minutes. This is the right default for databases feeding internal tools, batch systems, or anything where a maintenance window is politically available.

Online migration: the source stays live and serving traffic while data continuously syncs to the target, and cutover becomes a short final step instead of the whole event. This is operationally heavier, you need a mechanism that keeps two copies of a changing dataset agreeing with each other, but it collapses the downtime window from hours to minutes. This is the right choice for anything client facing or transaction critical, which in a wealth management context is most of what you'll touch.

Don't default to online because it sounds more sophisticated. Online migration adds real complexity and real failure modes (see the pitfalls below); a batch reporting database with an acceptable Saturday night window should just take the simple offline path.

Low downtime cutover to Managed Instance: LRS and the MI link, as a pair.

When the target is Managed Instance and downtime tolerance is tight, there are two current mechanisms, and the right mental model is "two tools, pick by tier and cutover tolerance," not "old way vs. new way."

Log Replay Service (LRS) takes transaction log backups from the source SQL Server and continuously replays them against the target MI, keeping it in a constant state of near sync. The source stays fully online for both reads and writes throughout, you're not touching it, just shipping its log backups. When you're ready, you stop the source's writes, let the last log segment replay, and cut over, the actual cutover window is under five minutes. LRS works across MI service tiers and is the sensible default for most migrations to MI.

The MI link is a different mechanism entirely: it establishes a distributed Always On availability group between the source SQL Server instance and the target MI, giving near real time replication rather than log shipping and replay. It was introduced in March 2022 and has matured since. Its distinguishing value: it is the only online migration path to the Business Critical service tier, and because it's built on AG technology rather than log replay, its cutover is shorter and more predictable than LRS's.

The decision isn't "which is newer", it's tier and tolerance. General Purpose or Business Critical with a flexible cutover window and no AG infrastructure to stand up: LRS. Business Critical specifically, or an environment that wants the tighter predictability of AG based failover: the MI link. Some engagements run LRS for the bulk of an estate and reach for the MI link only on the handful of databases where Business Critical is a hard requirement, that's a completely reasonable portfolio level split, and worth deciding explicitly rather than picking one mechanism and forcing every database through it.

Low downtime cutover: the sync phase runs for as long as it takes, the cutover window is the only part measured in minutes.

Validation: the part that decides whether you believe the migration worked.

Validation isn't the last box on the checklist, it's the argument you're making to the business that the vault actually made the trip. Three layers, cheapest and least convincing first:
Row counts. per table, source vs. target. Catches truncated transfers, failed tables, timeout induced partial loads. It will not catch a table that has the right row count but wrong values in half the rows, which happens more often than anyone wants to admit, usually from a collation mismatch or a truncated column silently rounding data.
Per table checksums. or a rowversion based comparison per table gives you a cheap way to say "this table's contents, not just its count, match." Row counts and checksums together catch the overwhelming majority of technical migration failures.
Business control totals. This is the layer that actually matters to the client, and it's the one engineers skip because it requires talking to the business owner instead of writing more SQL. Total dollar value of open positions. Count of open orders. Sum of account balances. Number of trades settled yesterday. These numbers mean something to a human who will notice if they're wrong, and they catch the failure mode that row counts and checksums cannot: a technically correct migration of logically wrong data, a currency conversion applied twice upstream, a status flag that migrated as a different default, a timezone shift that moved a transaction across a reporting boundary. Get these totals from the business owner before migration, not after, and get their sign off on what "matches" means before anyone is staring at a number that's off by a rounding error and negotiating whether that's fine.

This three layer approach, count, checksum, control total, is the same reconciliation discipline covered in depth in L08; this lesson introduces it because you cannot responsibly call a database migration "done" without it, but L08 is where the scheduling, tolerance definition, and sign off process for reconciliation as an ongoing practice lives.

The workflow (copy this).
Inventory the database's exotic dependencies. SQL Agent jobs, cross database queries, CLR assemblies, linked servers, Service Broker usage, FILESTREAM. Don't trust the schema alone, grep the application code for connection strings pointing at other databases, and interview whoever owns the nightly jobs.
Run assessment in SSMS's migration component against the source. Fix what it flags as blocking before you schedule anything, deprecated syntax, unsupported features for your target tier.
Pick the target tier from the compatibility table you built in step 1, not from a price sheet.
Pick offline or online per database, driven by that database's actual downtime tolerance, not a program wide default.
Stand up the migration path: DMS as the engine, ADF + Self Hosted Integration Runtime if the source sits behind an on prem firewall (it usually does).
For online migrations to Managed Instance, choose LRS or the MI link based on target tier and cutover predictability needs, and start the continuous sync early, days ahead of the planned cutover, not hours.
Run a full validation pass against a test cutover before the real one: row counts, checksums, and get the business control totals from the actual business owner, sitting with them while you run the numbers.
Execute cutover: quiesce writes, let the final sync land, verify lag is zero, repoint the application, resume traffic.
Re run full validation immediately post cutover, then again after the first batch cycle that touches this data (see L09, the migration isn't done until the month end job has run once against the new target).
Decommission the source only after at least one full business cycle has run clean against the target, not at cutover+1 day.

Produce the artifact.

Build a per database migration decision sheet, one row per database in the estate, columns:

This sheet is the artifact that turns "we're migrating the database tier" into a set of individually defensible decisions, and it's the single most useful thing to hand a skeptical DBA or a nervous compliance officer, it shows you looked at their database specifically, not a generic playbook.

Pitfalls.
Assuming Azure SQL Database is the default target because it's cheapest. The tell: a migration stalls for weeks discovering SQL Agent jobs and linked servers one at a time, each one forcing an emergency re scope to MI. Do the feature inventory before picking, not after.
Following a guide (or your own memory) that says "use Azure Data Studio's migration extension." The tell: you try to install it and it's not there, or it installs but is clearly unmaintained. It retired February 28, 2026 along with ADS itself. Use SSMS.
Treating online migration as strictly superior and using it everywhere. The tell: a batch reporting database that had a perfectly good Saturday maintenance window instead gets a continuous sync setup that's one more thing that can silently fall behind and nobody notices until cutover, when the lag turns out to be hours, not minutes.
Skipping business control totals because row counts and checksums passed. The tell: everything green on the technical dashboard, and three weeks later finance flags that total portfolio value is off by a number nobody can explain, because a currency conversion job ran twice against the new environment during the parallel run period.
Decommissioning the source too early. The tell: the month end batch job fails on the third of the month referencing a linked server that pointed at the now deleted source database, because nobody's inventory caught that dependency and the source was the safety net.
Underestimating the on prem to Azure network path for continuous sync. The tell: LRS or the MI link falls behind during business hours because the log shipping traffic is competing with production traffic on a link nobody sized for this. Loop in networking (see L06) before committing to an online migration timeline.
CLR assemblies that "should just work" on the target tier. The tell: deployment fails or behaves subtly differently because the target's CLR support model doesn't match what the source had assumed. Test CLR dependent behavior explicitly against the actual target, not just against the assessment tool's pass/fail.

Common misconception.
"We ran the migration and the row counts matched, so the migration is validated."

Row counts matching is the floor, not the ceiling. A table can have exactly the right number of rows with systematically wrong values in half of them, a collation mismatch silently reordering string comparisons, a datatype narrowing quietly truncating decimals, a default constraint firing differently on the target. Checksums catch more of this; business control totals, signed off by the person who actually knows what the numbers should be, catch the rest.
"Data Migration Assistant is still the standard tool for this, it's what everyone uses."

DMA retired July 16, 2025. If your mental model of "the standard tool" hasn't been checked against Microsoft's current docs in the last year, it's very likely wrong, this space is one of the fastest moving parts of the whole migration story right now.

Check yourself.

Why would a database with SQL Agent jobs and cross database queries rule out Azure SQL Database as a target, and what does that leave you with?
Azure SQL Database doesn't support SQL Server Agent (you'd need Elastic Database Jobs or an external scheduler) or true cross database queries/transactions the way SQL Server does. A database depending on either needs SQL Managed Instance, which supports both natively, or SQL Server on Azure VM if it also needs features MI doesn't cover (CLR without restriction, FILESTREAM).

What replaced the Data Migration Assistant, and what replaced Azure Data Studio's Azure SQL Migration extension?
DMA's assessment capability moved into a migration component built into SSMS. ADS's migration extension has no direct successor product, the recommended path is SSMS for assessment/migration and VS Code with the MSSQL extension for the query/dev work ADS used to cover. Both DMA (July 2025) and ADS (February 2026) are fully retired.

You need a low downtime migration to Managed Instance, Business Critical tier. Which mechanism, and why can't you use the other one?
The MI link, it's the only online migration path to Business Critical. Log Replay Service works across MI tiers in general, but the MI link's distributed AG architecture is specifically what supports online migration into Business Critical.

Name the three layers of post migration validation, from least to most convincing, and what each one catches that the previous layer misses.
Row counts (catches gross failures, missing tables, truncated transfers), per table checksums (catches content level corruption within tables that still have the right count), business control totals (catches logically wrong data that is technically well formed, a currency conversion applied twice, a status default that changed meaning).

Why is decommissioning the source right after cutover risky, even once row counts and checksums both pass?
Validation immediately post cutover only proves the migration was correct as of that moment. Batch processes, month end jobs, quarterly reports, integrations that only fire on a specific day, haven't run yet against the new target, and some of those may reference dependencies (like a linked server pointing at the source) that validation didn't exercise. The migration isn't proven done until at least one full business cycle has run clean against the target.

A database has zero exotic SQL Server features but the team is nervous about downtime for an internal reporting tool with a generous Saturday maintenance window. Online or offline migration, and why?
Offline. Online migration adds real operational complexity (continuous sync infrastructure, lag monitoring, another thing that can silently fail) to buy a benefit, reduced downtime, that isn't needed here, since the maintenance window is already available and low stakes. Reserve online migration for databases where the downtime itself is the actual constraint.

Terms used.
SQL Managed Instance, see./dictionary.md
Log Replay Service (LRS), see./dictionary.md
MI link, see./dictionary.md
Azure Database Migration Service (DMS), see./dictionary.md
Self Hosted Integration Runtime (SHIR), see./dictionary.md
FILESTREAM, see./dictionary.md
Service Broker, see./dictionary.md
control total, see./dictionary.md

Going deeper.
L02 discovery and assessment.md, the dependency mapping (linked servers, scheduled jobs, SSIS packages) that feeds directly into the compatibility table this lesson builds.
L03 six rs real decision.md, the 6 R's decision that determines whether a database migration is even the right move for this application, versus retiring or retaining it.
L05 migrating the application.md, the application tier counterpart; a.NET Framework app's data access layer assumptions (linked server queries, CLR calls) often surface as application code that needs to change once the database target is fixed.
L06 identity networking hybrid.md, size the network path before committing to an online migration timeline; continuous log shipping or AG replication over an undersized hybrid link is a common cause of missed cutover windows.
L08 dual run and reconciliation.md, the full reconciliation discipline (tolerance definition, sign off, scheduled re validation) that this lesson's validation section previews.
L09 cutover.md, the runbook discipline for the cutover window itself, including the rollback trigger this lesson assumes is already defined././sql server/ index.md, SQL Server engine internals and administration, the prerequisite depth for reasoning about feature compatibility across targets././database migrations schema evolution/ index.md, schema change discipline for the ongoing evolution of a database, complementary to this lesson's one time platform move././database internals/ index.md, how the engine actually stores and replicates data, useful background for understanding why LRS and the MI link work the way they do.


Part 9. Migrating The Application.

Migrating the application.NET Framework to modern.NET.
The database migration is a weekend. The application migration is where you find out what the last ten years of shortcuts actually cost.

Tier: Intermediate
Lesson handle: L05 migrating the application

TL;DR.
The target is.NET 10, current LTS, released Nov 11 2025, supported through Nov 14 2028. Don't target.NET 8 or.NET 9: both end support Nov 10 2026, and.NET 9 was never LTS in the first place (18 month STS release).
Tooling just shifted under you: the free.NET Upgrade Assistant is being de emphasized in favor of the GitHub Copilot app modernization agent (bundled with Visual Studio 2026 / VS 2022 17.14.16+), which is gated behind paid Copilot SKUs. Know this before you scope the engagement's tooling budget.
Most of the mechanical work, packages.config becomes PackageReference, old style csproj becomes SDK style, web.config becomes IConfiguration, is genuinely mechanical, and increasingly automatable. Budget your judgment for the parts that aren't.
Some things don't port. They rewrite. WCF server side, WebForms, AppDomains.NET Remoting, and System.Drawing off Windows are the five you need to spot on day one, because they change the shape of the whole estimate.
Hosting target follows from how much of the app you actually modernized: fully cross platform ASP.NET Core goes to App Service (Linux) or Container Apps; anything still holding onto IIS modules, COM interop, or Windows auth quirks goes to App Service Windows Containers, Windows VMs, or AKS with Windows node pools.
Hard negative worth memorizing: Azure Container Apps does not support Windows containers, and Microsoft has made no roadmap commitment that it ever will. If someone hands you a Windows only app and asks for Container Apps, that's the moment to speak up.
The rewrite vs shim question is really a rewrite vs retire question in disguise for some apps. Don't let "modernize" become the automatic answer before you've asked whether the capability is still needed at all.

Intuition.

Think of the application migration like renovating a house built in the 1980s while a family still lives in it. Some of it is trivial, swap the light fixtures, repaint, replace the thermostat. New parts snap into old sockets, nobody notices, life goes on. That's packages.config becomes PackageReference, that's the analyzer warnings, that's most of the plumbing under web.config.

Then you get to the load bearing wall. The house has knob and tube wiring (WCF server side) that worked fine in 1985 and is now a fire code violation nobody will insure. You don't "port" knob and tube wiring to modern code, you rip it out and run new wire. The house has a room addition that was framed directly onto the foundation without a permit (WebForms' page lifecycle, ties into IIS at a level nothing else can replicate), there is no incremental fix, you tear that wing down and build a new one in its place, hopefully on the same footprint so the family barely notices the disruption.

And critically: the contractor's toolbox just changed. The free tool you always reached for is being retired to the back of the truck, and the shiny new automated tool that does more of the work for you costs a subscription. That's a real conversation to have with whoever's paying, not a footnote.

What's actually happening.

The target, and why it's not negotiable.NET 10 shipped November 11, 2025 as the current LTS, supported through November 14, 2028. That three year support window is the whole reason LTS releases exist, you migrate onto one, and you get years before you have to think about this again.NET 8 and.NET 9 both go end of support November 10, 2026, which by the time most engagements using this guide are underway is uncomfortably close.NET 9 in particular was never an LTS release, it's an 18 month Standard Term Support (STS) release meant for teams who want to stay current and don't mind upgrading every year and a half. Never recommend.NET 9 as a migration target. If someone on the client side proposes it because "it's newer," that's your signal to explain LTS vs. STS before the decision gets made for the wrong reason.

The tooling shift you need to know cold.

For years the answer to "how do I upgrade a.NET Framework project" was the free.NET Upgrade Assistant, a CLI tool and VS extension that analyzed a project, rewrote the csproj, and flagged incompatible APIs. That tool is being de emphasized. In Visual Studio 2026 it's still technically present and re enablable in options, but it ships disabled by default, which is a strong signal about where Microsoft wants you looking instead.

The replacement is the GitHub Copilot app modernization agent, bundled with Visual Studio 2026 and VS 2022 17.14.16+. It does more than the old tool: it analyzes the codebase, produces a step by step upgrade plan you can review before anything changes, and then applies and can commit the automated fixes. It's a genuinely more capable tool.

It is also gated behind paid Copilot SKUs (Pro, Pro+, Business, Enterprise), there is no free tier that gets you this workflow. This has been a real point of community friction: a capability that used to be free with Visual Studio now requires a subscription tier on top. For you as the person scoping the engagement, this is a line item, not a footnote. If the client's dev org doesn't already have Copilot seats provisioned for the team doing the modernization work, that's a procurement conversation that needs to happen before the timeline gets built, not discovered mid sprint when someone can't run the tool. Where the exact SKU gating lands (whether a given lower tier includes the agent) is something to verify against current Microsoft docs at engagement time rather than assume, this shifts.

Practically: plan to use both. The legacy Upgrade Assistant (re enabled) or the CLI can still get you through purely mechanical steps if budget is tight. The Copilot agent earns its cost on larger or messier codebases where the step by step plan and automated fix with review loop save real senior engineer hours.

The mechanical layer, genuinely mechanical, mostly.

Four things happen in a straightforward.NET Framework 4.x becomes modern.NET upgrade, and none of them require rewriting business logic:

packages.config becomes PackageReference. The old format lists NuGet packages in a separate XML file with no version resolution logic of its own; the new format lives inline in the csproj and understands transitive dependency resolution the way the SDK expects. This conversion is mechanical but not risk free, you will occasionally uncover a package that was pinned to an old version specifically to work around a bug that got fixed three major versions ago, and unpinning it changes behavior. Read the pin's git blame before you delete it.

Old style csproj becomes SDK style csproj. The old format enumerated every single file in the project explicitly ( times three hundred). SDK style uses implicit globbing, anything under the folder is included unless excluded. This is where you find the orphaned file someone left in the folder in 2019 that's about to get silently compiled into the build for the first time in years. Check the glob output against the old explicit list before you trust it.

web.config becomes IConfiguration. web.config's and sections map conceptually to appsettings.json plus the IConfiguration abstraction, but the shift is bigger than a file format change, it's a shift from a static, IIS owned configuration model to a layered, environment aware one (appsettings.json becomes becomes environment variables becomes user secrets becomes Key Vault). This is also your opportunity to get connection strings and secrets out of a config file that's been checked into source control since 2014 and into actual secret management, worth raising even if it's not strictly in scope, because you'll trip over it anyway.

Analyzers. The.NET SDK and the upgrade tooling both run analyzers that flag API usage that's obsolete, moved namespaces, or behaves differently on modern.NET. Don't just fix the ones that block compilation, read the ones that compile but warn. Those are usually where behavior quietly changed (string comparison culture defaults, DateTime handling, JSON serializer differences between Newtonsoft.Json and System.Text.Json) and where a "successful" migration ships a subtle correctness bug that a compiler can't catch but a test suite might, if you have one.

The hard stops, these are rewrites, not ports.

This is the part of the estimate that actually matters, because these five items don't compress with better tooling. No AI agent and no upgrade assistant makes these mechanical, because there is no equivalent API to map to, the capability itself doesn't exist on modern.NET, by design.

WCF, server side. Windows Communication Foundation's server side hosting model isn't supported on modern.NET, full stop, there's no Microsoft.WCF.Core waiting for you. You have two real paths. CoreWCF is a community maintained, ASP.NET Core hosted compatibility layer that lets existing WCF service contracts keep running with minimal code change, treat it explicitly as a bridge, not a destination. It buys you time to migrate callers off SOAP, it is not where you want to still be in three years. The real destination is gRPC (for internal service to service calls, when you control both ends) or ASP.NET Core Web API / minimal APIs (when you need broader interoperability or the caller can't easily consume gRPC). Decide which by asking who calls this service and whether you can coordinate a client side change with them.

WebForms. There is no modern.NET equivalent, period. WebForms' entire model, the page lifecycle, ViewState, server controls, the way postbacks work, has no runtime on modern.NET. This is a full front end rewrite to Razor Pages, Blazor, or MVC. Because it's a rewrite, it's the item most likely to make someone propose the strangler fig pattern (see L07) rather than a big bang cutover, you can put a routing layer in front and migrate page by page while the old WebForms app keeps serving what hasn't moved yet.

AppDomains.NET Framework used AppDomains for isolation, running untrusted or unstable code in a sandbox within the same process, with its own security boundary and its own remoting channel back to the host. Modern.NET's answer is AssemblyLoadContext, and it is not a drop in replacement, it covers assembly loading/unloading and version isolation, but not the security sandbox or the remoting model AppDomains provided. If your app used AppDomains for plugin isolation, you get an equivalent for "load and unload assemblies." If it used AppDomains as a security boundary, you don't get that back, and you need a different isolation strategy entirely (a separate process, a separate container).NET Remoting. No replacement path exists. This is old enough, and dangerous enough as a technology (it does a lot of implicit binary deserialization of arbitrary types, which is a security liability on its own), that the honest answer is: retire it and rebuild the calls it made on gRPC or HTTP APIs. Don't look for a shim. There isn't one, and you don't want one.

System.Drawing.Common off Windows. This one is sneaky because it doesn't fail at compile time, it fails at runtime, and only on the target platform. System.Drawing.Common became Windows only starting with.NET 6 (it depends on GDI+ via libgdiplus, and Microsoft made a deliberate call not to maintain cross platform support going forward). If your app does anything with Bitmap, Graphics, or image manipulation and you migrate it to run in a Linux container, it throws PlatformNotSupportedException the first time that code path executes, which, if it's an infrequently hit report generation feature, might be weeks after go live. There's an EnableUnixSupport app context switch that re enables the old behavior on Linux; treat it as a stopgap for a demo, not an answer for production, it's unsupported and fragile. The real fix is replacing the image handling code with SkiaSharp or ImageSharp (Six Labors), both of which are genuinely cross platform. Worth a footnote: a third party (Ice Tea Group) shipped a managed, ImageSharp backed shim in November 2025 that mimics the System.Drawing API surface for teams that can't afford to rewrite the calling code right now, useful as a bridge, but it's not a first party Microsoft answer, so validate it under your own load before trusting it in a regulated environment.

The quieter hard stops, worth naming even though they're not in the same league.

A few things don't make the "hard stop" list above but will bite you if you don't ask about them explicitly:
In proc session state. ASP.NET Framework apps default to storing session in the IIS worker process's memory. That's fine until you scale to more than one instance, at which point session affinity becomes a requirement you didn't have before, or you need to move session state to something out of process (Redis is the usual answer). Ask about session state early, it changes both the hosting story and the app code.
File system and registry assumptions. Framework apps that write to a local folder, read a mapped drive, or look something up in the registry will need that reworked for a stateless, containerized, horizontally scaled world. Grep for Registry., hardcoded drive letters, and HttpContext.Current.Server.MapPath before you estimate.
Windows Service becomes BackgroundService. If part of the estate is a Windows Service doing scheduled or long running work, the modern.NET equivalent is a hosted BackgroundService (or a proper Azure Function / WebJob, depending on trigger shape). This one's a genuinely clean port in most cases, flag it as a quick win, not a hard stop.

Where it lands: the hosting arc.

The hosting decision isn't really separate from the modernization decision, it's the other side of the same coin. How much of the app you actually modernized determines where it can run.

If you did the full job, cross platform ASP.NET Core, no lingering IIS module dependencies, no COM interop, no Windows auth specific code, you get to target App Service (Linux) or Azure Container Apps, both genuinely cheaper and more elastic than a Windows flavored host. This is the reward for doing the rewrite work on WebForms and WCF instead of shimming around it.

If the app still needs IIS modules, full Framework (because some dependency genuinely can't move to modern.NET yet), COM interop, or Windows authentication quirks that don't translate cleanly, you're on App Service Windows Containers, Windows VMs, or AKS with Windows node pools. None of these are a failure state; they're the correct, honest answer for an app that isn't fully modernized yet, and often the right interim step in a phased plan.

The one hard negative to memorize, because it's the mistake people make when they're pattern matching from "containers = Container Apps" without checking: Azure Container Apps does not support Windows containers, and there's no Microsoft roadmap commitment that it ever will, it's Linux/x86 64 images only. If an app still needs a Windows container image, Container Apps is off the table entirely, not "harder", off the table. Route it to App Service Windows Containers or AKS with Windows node pools instead.

Caption: the hosting target is a direct consequence of how completely the app was modernized, not an independent infrastructure choice.

The workflow (copy this).
Inventory the framework level dependencies before touching code. Grep the solution for System.ServiceModel (WCF), System.Web.UI (WebForms), AppDomain.CreateDomain, System.Runtime.Remoting, and System.Drawing. This ten minute pass tells you which hard stops you're actually facing, before you've committed to an estimate.
Decide your tooling posture up front. If the client has Copilot seats provisioned (or budget to get them), plan to run the app modernization agent for its analysis and plan step even on projects you'll finish by hand, the generated plan is a useful second opinion on scope. If not, the re enabled Upgrade Assistant or the CLI still gets you through the mechanical steps.
Run the mechanical conversion first, on a branch, before you touch any hard stop code. packages.config becomes PackageReference, old style csproj becomes SDK style, target framework bumped to net10.0. Get this compiling (with plenty of red squiggles from missing APIs) before you start rewriting anything, it isolates "things the tool can fix" from "things a person has to think about."
Triage every compiler error and analyzer warning into one of three buckets: mechanical fix (do it now), needs a real decision (defer to step 5), or "this code shouldn't exist anymore" (flag for the app owner, see L03 on Retire).
For each hard stop, make the replacement decision explicitly and write it down, CoreWCF as bridge vs. gRPC rewrite, WebForms strangler fig vs. big bang rewrite, SkiaSharp vs. ImageSharp. This is a design decision with tradeoffs, not a lookup table; don't let it get made implicitly by whoever happens to be typing.
Convert web.config to layered IConfiguration as its own step, and use the moment to move secrets out of source control if they aren't already out.
Pick the hosting target from the modernization outcome, not the other way around, don't let "we want Container Apps" drive a rewrite that isn't otherwise justified, and don't accept "we'll just keep it on a Windows VM forever" without asking whether that's actually cheaper than finishing the rewrite.
Get it running in a lower environment on the target hosting platform before declaring the app migration done. A green build is not evidence it runs under the new host's process model, session model, and file system assumptions.
Loop back to the database migration lesson (L04) for connection string and data access layer changes, Managed Instance vs. Azure SQL Database vs. SQL on VM affects connection resiliency patterns and sometimes ORM configuration.

Produce the artifact.

Build a modernization scoping sheet, one row per application (or per major dependency, if you're scoping a single large app), with these columns. This is the document that turns "we need to modernize the apps" into an estimate someone can defend to a sponsor.

Fill "Effort tier" from the hard stop count and type, not from lines of code, one WCF contract with three external callers is a bigger effort tier than ten thousand lines of mechanical config conversion. The last row is the one people skip: before you scope a rewrite for an old app with a hard stop, check whether it's actually still used. That's a five minute log check that can delete an entire line item from the estimate, see L03 on why Retire is the highest ROI outcome nobody proposes.

Pitfalls.
Treating the mechanical conversion as the whole job. packages.config becomes PackageReference compiling cleanly feels like progress, and it is, but it's the easy 60% of the effort covering maybe 20% of the risk. The hard stops are the reverse ratio. Don't let early green builds set expectations for the whole timeline.
Assuming the Upgrade Assistant is still the free path, because that's what every four year old blog post says. If you scope the engagement's tooling around the old free workflow and then discover the team needs paid Copilot seats to run the current recommended tool, that's a budget conversation happening after the plan was already sold. Have it first.
Shimming a hard stop instead of deciding to rewrite it. CoreWCF and the EnableUnixSupport switch both exist precisely so people can defer the real decision, and both are explicitly positioned by their own maintainers as bridges, not destinations. The tell: six months post migration, the "temporary" CoreWCF service is still there, nobody remembers it was supposed to be temporary, and it's now a permanent dependency on a community maintained compatibility layer for a protocol the rest of the org has moved away from.
Discovering System.Drawing.Common breaks in production, not in code review. Because it fails at runtime and only on the non Windows platform, it slides past a Windows dev machine, a Windows CI agent if you're not testing on the actual target, and a code review that doesn't know to look for it. The tell: an obscure PDF export or thumbnail generation feature throws PlatformNotSupportedException in production weeks after a successful looking Linux cutover.
Picking Container Apps for an app that still needs Windows, because "containers" sounds modern. The tell: someone writes "Container Apps" into the target architecture doc for an app you already know has IIS module dependencies, before anyone's checked whether Container Apps even supports the container image type you're going to build. Catch this in the design review, not the deploy pipeline.
Not checking whether an app with a hard stop is even still used before scoping its rewrite. A WebForms app with three active users and a WCF service nobody's called in a year both look identical in a dependency scan. The difference between "six week rewrite" and "confirm with the owner, then retire" is one conversation you have to remember to have.
Fixing compiler errors without reading the warnings. The migration that "just worked" and then produces subtly wrong output three weeks later, a date formatted in the wrong culture, a JSON payload serialized slightly differently because Newtonsoft.Json and System.Text.Json don't agree on every edge case, almost always traces back to an analyzer warning that got silenced or ignored during the crunch to get the build green.

Common misconception.
"The.NET Upgrade Assistant is the standard free way to do this, it's what everyone uses."

That was true until recently. It's being de emphasized in favor of the Copilot app modernization agent, which is more capable but gated behind paid Copilot SKUs. Scope the tooling cost explicitly rather than assuming the free path is still the current recommended one.
"If the old code compiles with a shim, the migration is done."

Compiling isn't the bar. CoreWCF, EnableUnixSupport, and third party System.Drawing shims all get you to a green build without answering the actual architectural question, whether that dependency belongs in the target architecture at all. A shim is a scheduling decision (do the rewrite later), not a completed migration.
"WCF and WebForms just need updated NuGet packages to run on modern.NET, like everything else."

They don't have a path at all on modern.NET, not a harder path, no path. This isn't a matter of finding the right package; the runtime support doesn't exist. Confusing "hard to upgrade" with "no equivalent exists" is exactly the mistake that blows up an estimate three weeks in, when what looked like a config change turns out to require a rewrite of the entire service layer.

Check yourself.

Why is.NET 9 disqualified as a migration target even though it's newer than.NET 8?.NET 9 was released as a Standard Term Support (STS) release, not LTS, it gets roughly 18 months of support rather than three years, and it goes end of support the same day as.NET 8 (Nov 10, 2026) despite being the newer release.NET 10 is the current LTS (through Nov 14 2028) and the only sane target for new migration work.

What's the practical difference between CoreWCF and a genuine WCF replacement, and why does it matter which one you pick?
CoreWCF is a community maintained compatibility layer that lets existing WCF service contracts keep running on ASP.NET Core with minimal code change, it's explicitly a bridge for buying time, not a long term architecture. A genuine replacement (gRPC, or ASP.NET Core Web API/minimal APIs) is a real rewrite of the service contract and its callers. Picking CoreWCF without a plan to eventually move off it means the "temporary" bridge quietly becomes permanent infrastructure nobody budgeted to maintain.

An app needs to keep running as a Windows container after modernization, can you deploy it to Azure Container Apps?
No. Azure Container Apps does not support Windows containers and has no roadmap commitment to add support, it's Linux/x86 64 images only. Route Windows container workloads to App Service Windows Containers, Windows VMs, or AKS with Windows node pools instead.

Why does System.Drawing.Common breaking on Linux tend to surface late, rather than immediately?
It's Windows only starting with.NET 6, but the failure is a runtime PlatformNotSupportedException, not a compile time error, so it passes a build done on a Windows dev machine or a Windows CI agent without any warning. It only surfaces when the actual code path executes on the Linux target, which for an infrequently used feature (report export, thumbnail generation) can be weeks after a migration that otherwise looked clean.

What determines whether a migrated app can target App Service (Linux) / Container Apps versus needing a Windows based host?
Whether it's fully cross platform after modernization, no lingering IIS module dependencies, no COM interop, no Windows authentication quirks that don't translate. That's a consequence of how completely you did the modernization work (especially on hard stops like WebForms and WCF), not an independent infrastructure choice made separately from the code migration.

Before scoping a rewrite for an app with a hard stop (say, WebForms or server side WCF), what should you check first?
Whether the app or that specific capability is still actually used. Last login, last write, or last invocation data can turn a multi week rewrite estimate into a Retire decision instead, see L03 on why Retire is routinely the highest ROI option nobody proposes.

Terms used.NET Framework /.NET (modern), see./dictionary.md
LTS / STS release cadence, see./dictionary.md
WCF (Windows Communication Foundation), see./dictionary.md
WebForms, see./dictionary.md
AppDomain / AssemblyLoadContext, see./dictionary.md
SDK style csproj, see./dictionary.md
Strangler fig pattern, see./dictionary.md
App Service / Container Apps / AKS, see./dictionary.md

Going deeper.
L03 six rs real decision.md, before you scope a rewrite, confirm the app should be migrated at all; Retire is a legitimate answer.
L04 migrating the database.md, the data access layer changes that follow from a database target decision feed back into this lesson's connection handling code.
L06 identity networking hybrid.md, what happens to Windows Authentication and domain service accounts once the app leaves the domain joined world.
L07 strangler fig incremental.md, the pattern for migrating a WebForms front end incrementally instead of as one large rewrite././csharp dotnet/ index.md, language and framework fundamentals underneath this migration././iis/ index.md, the hosting model you're migrating away from (or partially keeping)././docker/ index.md, containerization fundamentals for the Windows container and Linux container hosting paths.


Part 10. Identity Networking Hybrid.

Identity, networking, and hybrid connectivity.
The database migrated cleanly and the app runs, then nobody can log in, the app can't reach the file share it depends on, and it turns out "the network" was never anyone's job on the migration team until now.

Tier: Intermediate
Lesson handle: L06 identity networking hybrid

TL;DR.
On prem Active Directory and Microsoft Entra ID (formerly Azure Active Directory) are related, not identical, directory sync and hybrid join bridge them, but Kerberos and classic Windows Authentication do not travel to Azure PaaS. You either re architect auth or you stand up Entra Domain Services as a bridge.
Every domain service account the app used becomes a managed identity, and every grant that account silently accumulated over the years (SQL, file share, queue, the next service down the chain) has to be rediscovered and re granted one at a time, this is usually the single biggest source of "it worked in the test but broke in prod" surprises.
Site to site VPN vs. ExpressRoute is a network team decision, not an app team decision, but the app team lives with the latency and reliability characteristics the network team picks, so show up to that conversation anyway.
Private Endpoints solve the "PaaS resource on a private IP" problem and immediately create a DNS problem: you now need split horizon resolution that works identically from Azure and from the office network, and it rarely does on the first try.
NSGs, route tables, and firewall change requests have lead times measured in days, sometimes weeks, at a regulated firm, file them the day you know you need them, not the day before cutover.
The hybrid period turns every previously free LAN call into a metered network hop. An ORM doing 200 round trips at 0.2ms is invisible; the same 200 round trips at 15ms is a visibly slow page, and nobody budgeted for that math.
Draw the packet path before you migrate anything, literally draw it, naming every hop, every name resolution step, and every firewall it crosses. Half the "network issues" found in week one of a migration are things this exercise would have caught in week one of planning.

Intuition.

Think of the on prem network as a house where everyone already has a key, the doors are propped open during business hours, and half the "security" is just the fact that a stranger would need to physically walk in the front door past the receptionist. Moving to Azure is not moving the house, it's building a second house across town and starting to invite people to live in it while they still work at the first one. Some of them will commute between houses multiple times a day. The commute has a distance, a toll booth (network security), and a set of directions that has to be given correctly or people end up at the wrong address (DNS).

Identity is the key system. On prem, the key system is Active Directory, and it's deeply embedded, Windows Authentication is not so much "an auth method" as it is the operating system's own front door, and IIS apps have leaned on it for two decades without anyone thinking of it as a design decision. Entra ID is a different key system built for the internet, not for a LAN with a domain controller down the hall. Sync tools and hybrid join are the locksmith who makes sure a key that opens one house's doors also opens (some of) the other's. But the mechanism by which Windows Authentication actually works, a ticket granting exchange between a client, a domain controller, and a service, all assuming they can reach each other directly and quickly, does not survive the move to a PaaS service that was never a domain member and never will be.

Networking is the road system between the houses, and the toll booths are NSGs, firewalls, and change control tickets. Private Endpoints are the express lane that avoids the public highway entirely, but express lanes need their own signage, or the GPS (DNS) sends you to the regular highway anyway and you never notice you're not using the shortcut. And the hybrid link, VPN or ExpressRoute, is the actual road connecting the two houses. It has a fixed length (latency) that no amount of application tier cleverness will shorten. An app that was built assuming its neighbors were down the hall will feel every mile of that road.

What's actually happening.

Active Directory to Entra ID is not a lift and shift of identity. On prem AD is Kerberos/NTLM based, domain controller centric, and built around the assumption of a private, low latency network where every client can reach a DC to get a ticket. Entra ID is a cloud identity provider speaking modern protocols, OAuth 2.0, OpenID Connect, SAML, built around the assumption that clients and services are scattered across the internet and never share a network segment. Microsoft Entra Connect (or Entra Connect Sync) synchronizes on prem AD objects, users, groups, sometimes devices, into Entra ID, usually one way (on prem is the source of truth) with password hash sync or pass through authentication providing the sign in bridge. Hybrid Azure AD join / Entra hybrid join extends this to devices, so a domain joined workstation also has an Entra identity, letting conditional access and modern MFA apply to it.

None of this makes Kerberos work against an Azure PaaS resource. Windows Authentication, as IIS has always known it, requires a Kerberos ticket exchange with a domain controller the client and the service can both reach, and a domain controller is a very needy, chatty, low latency assuming piece of infrastructure that does not have an Azure PaaS native equivalent. App Service, Container Apps, and Azure SQL Database are not domain members and were never going to be. This is the fact that catches teams off guard: the app "just" moved to Azure, and the login page is suddenly broken, and the reflexive question, "did we configure Kerberos wrong?", is the wrong question. The right conclusion is usually: this app's auth model has to change, not get debugged. The paths forward are (a) migrate the app to modern auth against Entra ID (OpenID Connect / OAuth, via the Microsoft identity platform libraries), which is the real fix and the one that also gets you MFA, conditional access, and Zero Trust posture "for free" going forward, or (b) if the app's Windows Authentication dependency truly cannot be re architected in the migration window, stand up Microsoft Entra Domain Services, a managed, Azure native domain controller compatible service that gives PaaS adjacent VMs (and, with care, some services) something that speaks Kerberos/NTLM again. Entra Domain Services is explicitly a bridge, not a destination: it's there to buy time for apps that genuinely cannot be rewritten in this wave, and it comes with its own operational surface (a managed domain you still have to configure DNS and network access for). Don't let "we'll just stand up Domain Services" become the default answer for every app, that's how a migration program quietly recreates the on prem identity architecture inside Azure and never actually modernizes anything.

Domain service accounts become managed identities, and this is where the real archaeology happens. On prem, a legacy app almost always runs under a domain service account, because that account gave it a single identity it could use to authenticate to SQL Server (Windows Authentication again), read a file share, write to a queue, and call the next service down the chain, all without a password in a config file. That convenience is exactly what makes the migration hard: the service account accumulated grants for years, nobody wrote them down, and the account itself is often a black box even to the people currently running the app. A managed identity, system assigned or user assigned, is Azure's replacement: an identity tied to the Azure resource itself (the App Service, the VM, the Function App), with no credential to leak or rotate, authenticated via Entra ID under the hood.

The catch is that a managed identity starts with zero grants. Every single thing the old service account could touch has to be individually rediscovered and individually re granted: db datareader/db datawriter (or a proper contained database user mapping) on the target Azure SQL database, a role assignment on the storage account for blob or file access, a (or narrower) role for the queue it feeds, access to the Key Vault it now needs for the secrets it used to get from a config file the domain account could read off a share. Each of these is a separate Azure RBAC or SQL grant, a separate thing to test, and, this is the operationally important part, a separate way for the migration to look successful in every test you thought to run and then fail in production the first time a code path exercises a dependency nobody remembered to grant. The month end job that writes to a queue nobody touches the other 29 days of the month is the textbook example: it will pass every day of testing except the one day it actually needs to run, and by the time it fails, the on prem system it used to run against may already be decommissioned.

The practical answer is not cleverness, it's a checklist. Before cutover, get an actual list of every resource the service account currently has rights to (query AD group memberships, ACLs on file shares, SQL server level and database level permissions, and, quietly, ask the app owner and anyone who's touched the codebase, because tooling shows the port, not the intent). Build the managed identity's grants against that list, one line at a time, and test each one deliberately rather than trusting that "the app came up and the login page worked" means the identity story is done.

Networking: VPN vs. ExpressRoute is real but usually isn't your call. A site to site VPN is an encrypted tunnel over the public internet between the on prem network and an Azure virtual network gateway, cheaper, faster to stand up, and subject to public internet variability in latency and, rarely, availability. ExpressRoute is a private, dedicated circuit through a connectivity provider that never touches the public internet, more predictable latency, higher available bandwidth tiers, and a materially longer lead time to provision (think weeks, involving a carrier, not a portal click) and a materially higher ongoing cost. For most enterprise migrations of any size, this decision belongs to the network/infrastructure team, who are weighing it against other workloads sharing the same connectivity, existing carrier relationships, and a budget line you don't see. Your job as the app/migration engineer is not to make this call, it's to know which one you're getting, because it directly sets the latency budget your application has to survive, and to have an opinion ready if asked, because "either one, I don't care" from the app side is a missed opportunity to get ExpressRoute prioritized for a workload that actually needs the predictability.

Private Endpoints move the target PaaS resource onto your private IP space, and immediately create a DNS problem. By default, Azure SQL Database, Storage, and Key Vault resolve to public IP addresses reachable (with the right firewall rules) from anywhere; a Private Endpoint gives the resource a network interface inside your VNet with a private IP, so traffic never leaves your private network, good for security posture, good for compliance conversations with a regulated industry auditor. But the resource's public DNS name (yourserver.database.windows.net) still resolves publicly by default, to the public IP, unless you intervene. The intervention is a private DNS zone (Azure hosted, e.g. privatelink.database.windows.net) linked to your VNets, which overrides resolution for anything querying from inside Azure, so a VM or App Service in the VNet resolves the same name to the private IP automatically. The part that trips people up is the hybrid half: your on prem network doesn't use Azure's private DNS zones at all. On prem clients still query on prem DNS servers, which know nothing about privatelink.database.windows.net unless you set up a conditional forwarder on the on prem DNS server pointing queries for that zone to a DNS forwarder living in Azure (commonly an Azure hosted DNS resolver VM or Azure DNS Private Resolver). Get this wrong and you get the single most confusing hybrid symptom there is: the connection works from Azure and times out or gets refused from the office, or, worse, resolves to the public IP from the office and then gets blocked by a firewall rule that only allows the private path, so it looks like an intermittent, unexplainable outage instead of what it is, which is split horizon DNS that was never actually split correctly.

NSGs, route tables, and firewall tickets are the toll booths, and they have lead times. Network Security Groups (NSGs) are Azure's subnet/NIC level allow list; user defined route tables control whether traffic takes the expected path (through a firewall appliance, say) instead of a default route that bypasses it. In an enterprise with a real network security function, every new port, every new source/destination pair, every new private endpoint often requires a change ticket that goes through a review board, sometimes weekly, sometimes less often. This is not a technical constraint you can route around with cleverness, it's an organizational cadence, and the single most common way a migration cutover date slips by two weeks is that someone discovered a missing firewall rule during rehearsal and the ticket to fix it takes ten business days. File every network change request the moment you know you need it, not when you're blocked by it, and assume every rule was needed by an old system you don't fully understand, so removing one on prem is exactly as risky as it sounds and needs the same discipline as adding one in Azure.

The hybrid period changes the physics your application was built for. A chatty ORM issuing 200 small queries per page render is a common and largely invisible sin on a LAN, where round trip time between app server and database might be 0.1, 0.5ms, 200 round trips costs you tens of milliseconds, nobody notices, nobody profiles it, and it ships. Move the app to Azure while the database (or some dependency the app still calls) stays on prem, or vice versa, and that same round trip now crosses a hybrid link with 10, 30ms of latency depending on VPN vs. ExpressRoute and physical distance. 200 round trips at 15ms is 3 seconds, and it doesn't show up as "a bug", it shows up as "the app got slow when we moved it," which reads to a nervous business owner as "the migration broke something," even though the code never changed. This is why application inventory and dependency mapping (see L02) matters so directly here: an app whose database moves in the same wave it does is fine; an app whose database stays behind for a phase, or whose app moves before a dependency it calls does, is walking straight into this. The fix is architectural, not infrastructural, batch calls, cache more aggressively, move to a set based query instead of N+1, but you only get to choose the fix calmly if you found the chattiness in assessment, not in a war room after cutover.

The migrated app now has two identity systems, a private network hop with its own DNS, and a hybrid link with real latency, every arrow is a thing that can be misconfigured independently.

The workflow (copy this).
Inventory every identity the app currently uses. List the domain service account(s), any hard coded SQL logins, any "run as" scheduled task identities. For each, pull its actual current permissions, AD group memberships, file share ACLs, SQL server/database roles, don't assume you know; go look, and interview whoever's touched the code, because tooling won't show you the linked server used only at month end.
Decide the auth path per app, not per portfolio. For each app: does it use Windows Authentication directly (IIS integrated auth, SQL Windows auth)? If yes, can it be re pointed at Entra ID / modern auth in this wave, or does it need Entra Domain Services as a bridge? Write the answer down; don't let "we'll figure it out" survive past assessment.
Stand up Entra Connect sync (if not already present) and validate the user/group population before touching any app. This is program level infrastructure, usually already done by the time you're on an individual app, confirm it, don't assume it, and confirm hybrid join status for any device dependent conditional access policy the app will rely on.
Create the managed identity (system or user assigned) for the target compute resource, then grant it access one dependency at a time: SQL (contained database user mapped to the identity, appropriate role), Storage (RBAC role scoped to the specific container/queue, not the whole account), Key Vault (access policy or RBAC for secrets it needs). Test each grant in isolation, hit the SQL connection, hit the blob read, hit the queue write, before assuming the identity story is complete.
Get the network decision (VPN vs. ExpressRoute) confirmed early and in writing from the network team, and get the latency figure they expect, even as a rough estimate. You need this number before you can reason about whether the app's chattiness is a problem.
Stand up Private Endpoints for anything staying network private (SQL, Storage, Key Vault), then immediately build the private DNS zone and link it to every VNet that needs it.
Set up on prem conditional forwarding for the private DNS zone(s) so on prem clients resolve the same names to the same private IPs Azure resolves. Test resolution from both sides, an Azure VM and an on prem workstation, before you trust it.
File every NSG rule, route table change, and firewall ticket the moment you know you'll need it. Track lead times explicitly in the cutover plan; a network change with a two week lead time filed the week of cutover is a missed deadline, not a risk.
Run the packet path drawing exercise (see below) for every app before its migration wave, not after something breaks.
Load test the app across the actual hybrid link, not the LAN it was built on, before declaring the migration done, chattiness that was invisible on prem is often the single largest source of post migration performance complaints.

Produce the artifact.

Draw the packet path. For one representative application, produce a diagram and a table, together, before its migration wave:

The diagram: every hop from user to the last on prem dependency, with each arrow labeled: protocol, port, and which network boundary it crosses (public internet, VPN/ExpressRoute, VNet internal, on prem LAN).

The table, one row per hop:

For every row: name the specific DNS server or zone that resolves it, the specific firewall rule (existing or to be filed) that permits it, and the specific identity/credential presented. Any row you can't fill in completely is a row you haven't actually verified, go verify it before cutover, not during. This table, kept current, is also the fastest artifact to hand a network engineer when something breaks at 2am: it tells them exactly which hop to check first instead of "the app is slow, please look at the network."

Pitfalls.
Assuming Windows Authentication "just needs a config change" to work from Azure PaaS. It doesn't; PaaS compute isn't domain joined and never will be. The tell: someone says "we'll figure out the domain join for the App Service", App Services can't domain join. This is an auth re architecture, not a settings tweak.
Granting the managed identity broad access "to unblock testing" and never narrowing it. The tell: the managed identity has on the whole storage account when the app touches one container. This passes every test and fails every security review, usually the one right before go live.
Missing a downstream grant that only gets exercised rarely. The tell: everything works in UAT, the app has been live for three weeks, and then the month end batch job fails because nobody granted the identity access to the queue it only writes to on the last business day of the month. Build the grant list from the old service account's actual permissions, not from what the app "seems" to need based on daily traffic.
Standing up Entra Domain Services as a permanent architecture instead of a bridge. The tell: eighteen months post migration, Domain Services is still running, nobody remembers which apps still need it, and it's become exactly the on prem domain controller dependency the migration was supposed to remove, just billed hourly in Azure now instead of racked in a closet.
DNS resolving correctly from Azure and silently wrong from the office (or vice versa). The tell: "it works when I test it, but the help desk says users can't connect", nobody thought to test from both sides of the hybrid link, and split horizon DNS was only half configured.
Treating the VPN/ExpressRoute choice as invisible to the app team. The tell: nobody on the app team knows which one is in use, so nobody can explain why the app got slower after migration, and the postmortem burns a week rediscovering a latency number the network team could have supplied on day one.
Filing the firewall change ticket the week of cutover. The tell: the rehearsal surfaces a missing rule, the ticket queue has a stated lead time longer than the days remaining, and the cutover date moves, publicly, after a change freeze was already announced to the business.
Not accounting for hybrid latency in load testing. The tell: performance testing happens against a database that's already been migrated into the same region as the app, so the chatty ORM problem never surfaces until a later wave puts app and data on opposite sides of the hybrid link, and the "migration" that broke performance is actually a totally different migration two months later.

Common misconception.
"We migrated the app to Azure, Windows Authentication should just keep working, it's the same domain."

It is not the same domain, and Azure PaaS compute was never a domain member. The domain relationship that made Kerberos work on prem doesn't extend to App Service, Container Apps, or Azure SQL Database no matter how thoroughly Entra Connect syncs the directory. Sync makes the identities known to both worlds; it does not make the protocol Kerberos relied on reachable from a PaaS resource that has no domain controller to talk to.
"Private Endpoints are just a security setting, turn it on and the traffic goes private."

Turning on a Private Endpoint gives the resource a private IP; it does nothing to the DNS name everyone's connection string already points at, which by default still resolves publicly. Without a correctly linked and correctly forwarded private DNS zone, most traffic keeps finding the public IP, the Private Endpoint exists, and does nothing, and everyone believes the traffic is private when it isn't.
"The network team's VPN vs ExpressRoute decision doesn't affect the application."

It sets the latency budget every network call in the app has to survive. An app with a chatty data access pattern that was invisible on a sub millisecond LAN becomes visibly, measurably slow the moment that same pattern runs over a hybrid link, and that's an application design consequence of an infrastructure decision the app team often wasn't in the room for.

Check yourself.

Why doesn't Windows Authentication "follow the app" when it moves from an on prem IIS server to Azure App Service?
Windows Authentication depends on a Kerberos (or NTLM) ticket exchange with a domain controller that both the client and the service can reach directly. App Service is not domain joined and has no path to a domain controller, there's no equivalent mechanism for it to participate in. The app needs to move to modern auth (OpenID Connect/OAuth against Entra ID) or, as a bridging strategy only, run against Entra Domain Services, which provides a managed, Kerberos compatible domain for resources that genuinely can't be re architected in this wave.

A legacy app's domain service account is replaced by a managed identity. What's the single biggest operational risk in that swap, and why?
The managed identity starts with zero permissions, while the old service account had years of accumulated, undocumented grants (SQL roles, file share ACLs, queue access, etc.). The risk is granting only the permissions exercised by the paths you tested, and missing a rarely exercised one (like a month end batch job), which then fails in production, often after the on prem system it depended on has already been decommissioned, making it much harder to diagnose or recover from.

You've set up a Private Endpoint for Azure SQL Database. What second piece of infrastructure do you need before traffic actually stops using the public path, and why does the on prem side need special handling?
You need a private DNS zone (e.g. privatelink.database.windows.net) linked to the VNet so Azure side clients resolve the SQL server's name to its new private IP. On prem clients don't use Azure private DNS zones at all, they query on prem DNS, so you also need a conditional forwarder on the on prem DNS server routing queries for that zone to an Azure side resolver. Without both pieces, resolution can succeed from Azure and fail (or silently hit the public IP) from the office.

Why is VPN vs. ExpressRoute usually the network team's decision rather than the app team's, and why should the app team care anyway?
The choice weighs cost, provisioning lead time, and bandwidth/reliability tradeoffs across the whole portfolio of workloads sharing that connectivity, decisions the network/infrastructure team owns and budgets for. The app team should care because whichever one is chosen sets the latency the app's every network call has to survive; a chatty data access pattern that was invisible on a sub millisecond LAN can become a visible performance problem once that call crosses a 10 30ms hybrid link.

What is the packet path drawing exercise, and what does it catch that dependency mapping tools (from L02) typically miss?
It's drawing every hop from user to app to database to any remaining on prem dependency, naming the protocol/port, the exact name resolution step, and the specific firewall/NSG rule for each hop, then building a table with that same detail. Dependency mapping tools show that a connection exists (e.g., traffic on port 1433) but not whether DNS will resolve correctly from both Azure and on prem, or whether a firewall rule for that specific path has actually been requested and approved. The exercise forces you to verify each hop completely, surfacing missing DNS forwarders and unfiled firewall tickets before cutover instead of during it.

Terms used.
Microsoft Entra ID, see./dictionary.md
Entra Connect / directory sync, see./dictionary.md
Hybrid Azure AD join, see./dictionary.md
Entra Domain Services, see./dictionary.md
Managed identity, see./dictionary.md
Kerberos / Windows Authentication, see./dictionary.md
Site to site VPN, see./dictionary.md
ExpressRoute, see./dictionary.md
Private Endpoint, see./dictionary.md
Private DNS zone, see./dictionary.md
Conditional forwarder, see./dictionary.md
Split horizon DNS, see./dictionary.md
NSG (Network Security Group), see./dictionary.md
Route table (UDR), see./dictionary.md

Going deeper.
Previous: L05 migrating the application.md, the.NET Framework modernization this identity model has to support.
Next: L07 strangler fig incremental.md, running old and new side by side leans directly on the hybrid connectivity built here.
Companion guide././web auth/ index.md, the modern auth patterns (OIDC/OAuth) that replace Windows Authentication.
Companion guide././authorization/ index.md, designing the grant model a managed identity actually needs.
Companion guide././secrets management/ index.md, why managed identities exist: no credential to leak or rotate.
Companion guide././distributed systems/ index.md, the latency changes the application problem, generalized beyond migration.


Part 11. Strangler Fig Incremental.

The strangler fig and incremental modernization.
Modernizing a system you are not allowed to stop: build a facade, extract one seam at a time behind it, and accept that the messy in between state is where you'll spend most of your project.

Tier: Advanced
Lesson handle:

TL;DR.
A strangler fig migration puts a routing facade in front of a monolith, then moves capabilities behind it one at a time, old and new run concurrently, indefinitely, until the old system has nothing left to do.
The facade can be a reverse proxy, Azure Application Gateway, Azure Front Door, or an in process router inside the monolith itself, pick the cheapest one that can make the routing decision you actually need (path, header, tenant, cohort).
The whole strategy lives or dies on seam selection: a seam is a bounded capability with its own narrow data footprint and one clear owner. Pick a seam with shared writes across a shared database and you've built a distributed monolith, not a migration.
The overlap period, old and new both live, both correct, is not a brief transitional inconvenience. It is often the longest and most complex phase of the whole program, more complex than either the before or after state, and you should plan and staff for that, not apologize for it.
Feature flags and progressive rollout (5% becomes 25% becomes 100%, by cohort or tenant) are the actual control surface of a strangler migration, the facade routes, but flags decide who is exposed and how fast you can back out.
The two career limiting failure modes are the facade that quietly becomes permanent infrastructure nobody funded, and the migration that runs out of political capital around the 60% mark, leaving a portfolio that is worse than either extreme.
Know when to stop: if the remaining piece of the old system is stable, cheap to run, and rarely touched, migrating it further is a hobby, not a business case.
Sequence seams so the first one is a genuine, visible win, it funds the political capital for the rest, and political capital matters here more than the technical difficulty of the seam itself.

Intuition.

A strangler fig is a real plant, and the metaphor (coined by Martin Fowler in 2004) is exact, not decorative. The seed lands in the crown of a host tree, a bird drops it in a fork of the branches. The fig sends roots down the outside of the trunk, one at a time, wrapping the host without displacing it yet. Each root thickens on its own schedule. There is a long period, often the longest period in the tree's life, where the host is still fully alive, structurally sound, doing all the work it always did, and completely encased in a living lattice that is slowly taking over its job. Eventually enough roots have fused into a self supporting trunk that the original tree, now hollow and unnecessary, can rot away inside the fig's shell and the fig keeps standing without it.

Nobody kills the host tree on day one. That's the entire point, and it's the entire point of the pattern named after it. You are migrating a system that a business currently depends on for revenue, compliance reporting, or client trust, and it cannot go down for the two years it will take to rewrite it properly. So you don't rewrite it. You wrap it. You put a routing layer in front of it that can send any given request to either the old implementation or a new one, and you migrate one bounded piece at a time, always leaving the old system fully operational for everything you haven't gotten to yet. The old system keeps running in production the entire time you're building its replacement next to it, not before, not after, concurrently, for a period measured in quarters, sometimes years.

The uncomfortable part of the metaphor, and the part most retrospectives skip: for most of the fig's life, the tree looks worse than it did before the fig arrived, and worse than it will look once the fig is self supporting. It's got two root systems tangled together, competing for the same light and water. That is your migration at month eight. Two implementations, two operational surfaces, a routing layer to keep straight, reconciliation jobs, a support team who now has to know which system owns which client's data this month. If you promise a sponsor that the system will simplify steadily from day one, you are setting up a credibility crisis at the exact moment, mid migration, when they most need to trust the plan.

What's actually happening.

The facade / routing layer.

Everything in this pattern depends on a layer that can inspect an incoming request and decide, per request, whether it goes to the legacy system or the new one. In Azure terms you have three broad options, and the choice is really about where in the stack you can afford to put the decision:
A reverse proxy / API gateway in front of everything, Azure Application Gateway (Layer 7, path based and header based routing, integrates with a Web Application Firewall) or Azure API Management if the seam is API shaped and you want request transformation, versioning, and policy enforcement as part of the same layer. Good default when the legacy system and the new system are genuinely separate deployables reachable over HTTP.
Azure Front Door, when the facade needs to operate at the edge, across regions, in front of multiple backend pools, with URL path based routing rules and health probe driven failover. Reach for this when the legacy and new systems might live in different regions, or when you want the routing decision made before traffic even reaches your VNet.
An in process router inside the monolith itself, sometimes the cheapest and most honest option, especially early. If the monolith is a single ASP.NET Core app, the router can be a piece of middleware or a strategy resolved at the controller/handler level that decides, based on a flag or a cohort check, whether to call the legacy code path or delegate to a new service (in process or over the wire). No new infrastructure, no new hop, no new DNS entry, no new thing to explain to the network team. The tradeoff is that the router lives inside the deployable you're trying to strangle, so every future in process root has more surface area to keep straight.

The routing decision itself is usually one or a combination of:
Path, goes to the new order service, everything else stays on the monolith. Cleanest when the seam maps to a URL namespace that was already reasonably separable.
Header, an internal testing header, a version header, or a header set by an upstream gateway that already knows which cohort a request belongs to. Useful when path structure doesn't map to your seam boundaries and you don't want to touch the monolith's routes.
Tenant, in a multi tenant wealth management platform, route entire tenants to the new implementation, one firm at a time. This is often the safest axis in a regulated shop: a firm's data stays entirely on one implementation at a time, so you never have a single account split across two systems mid transaction. Ties directly into your entitlements/feature flag system (see the companion guide) because "which tenants are on new service X" is exactly the kind of state a flagging system is built to hold.
User cohort, internal staff first, then a pilot client group, then everyone. Standard progressive rollout shape, useful when the seam is user facing behavior rather than a backend capability, and when you want humans hitting the new path before its blast radius includes clients who didn't sign up to be testers.

Whichever axis you pick, the routing rule has to be data you can change without a deployment, a config value, a flag, a database row, because you will be dialing it up and down constantly, and "redeploy the gateway to adjust the rollout percentage" defeats the purpose.

The facade decides per request; the dotted line is the part that should shrink to zero as the seam matures.

Choosing a seam worth extracting.

This is where strangler fig projects actually succeed or fail, and it happens at the whiteboard, weeks before any code moves. A seam worth extracting has three properties:
A bounded capability, a piece of business behavior you can name in one sentence without an "and": "calculates settlement fees," not "handles orders and settlements and client notifications."
A narrow data footprint, ideally its own tables, or a small, well understood slice of shared tables that nothing else writes to. The narrower the footprint, the less coordination the two implementations need during overlap.
A clear owner, one team, one person even, who can say yes or no to a design decision about that capability without convening four other teams first. Ownership ambiguity is invisible on a diagram and lethal in a standup.

The anti seam, the thing that looks like a natural boundary but isn't, is a capability with a heavy shared data footprint: something that reads and writes the same core tables as three other capabilities you haven't touched yet. Extract that, and you don't get a service; you get two processes that now have to coordinate on every write to a table they both consider theirs. You've built a distributed monolith: two deployables, doing the coordination dance of a single database transaction, over a network, with none of the atomicity a single transaction gave you for free. This is the single most common seam selection mistake on real engagements, and it's usually made because the anti seam was the easiest one to name in a planning meeting ("everything touches Positions, let's just start there") rather than the one with the narrowest actual footprint.

Concretely, in a wealth management on prem to Azure context: "generate the quarterly compliance statement" is often a good seam, it reads from several places but writes almost nothing, has one business owner (compliance ops), and its failure mode is "the report is late," not "a trade settles twice." "Post a trade to the ledger" is usually a bad first seam, it's in the direct write path of the thing the whole firm cares most about, touches balances that a dozen other features also read and write, and any bug shows up as money being wrong. Start with the boring, low blast radius, well owned capability. Save the ledger for when you have a working pattern and a team that trusts it.

Running two implementations concurrently and keeping both correct.

Once a seam is behind the facade, you have two live implementations of the same behavior, and both have to stay correct for every request that could land on either. Three things make this hard:
Shared state. If both implementations read the same underlying tables, a write from either one has to be visible to the other, or you'll get divergent answers depending on which path served the last write. This often means the new service writes to the same database as the monolith during the overlap (not its "own" database yet), which feels like a step backward from clean service boundaries, it is, temporarily, and that's fine. Purity comes later, if at all.
Shared database ownership. During overlap, "who owns this table" stops being a clean answer. The honest posture is: the legacy system remains the schema owner until the seam is fully cut over; the new service is a tenant of that schema, not yet a landlord. Migrations to that schema during overlap need sign off from whoever still owns the legacy side, because a column rename that makes sense for the new service can silently break a legacy stored procedure nobody remembers exists.
Keeping both paths correct, not just the new one. It's tempting to treat the legacy path as "the old code, it already works, don't touch it" and pour all your verification effort into the new path. But the legacy path is still serving real traffic for the un migrated cohort, and if a routing bug sends the wrong tenant down the wrong path, or a shared table migration breaks a legacy query, you find out from a support ticket, not a test. Both paths need monitoring, both need to be in your reconciliation story (see L08), for the entire overlap period.

Why the overlap period is the hardest part, and why it's long.

The pitch to a sponsor is usually "we'll migrate this piece, verify it, cut over, repeat" as though each seam is a clean discrete event. In practice the system is running in a hybrid state, some traffic on legacy, some on new, a routing layer deciding, a set of shared tables with two writers, and monitoring that has to cover both, for most of the calendar time the migration takes. This hybrid state is genuinely more operationally complex than the "before" state (one system, one thing to reason about) or the eventual "after" state (one new system, one thing to reason about again). You have two of everything: two code paths to patch for a security fix, two on call runbooks, two places a bug can hide, and a routing layer whose failure mode ("everyone got routed to the wrong implementation") is a new incident class that didn't exist before you started.

Plan for this explicitly. Staff the overlap period like the demanding phase it is, not like a footnote between "old" and "new." Budget calendar time for it that assumes each seam's overlap lasts long enough to build real confidence, through at least one full business cycle relevant to that capability (a month end close, a quarter end statement run), not just "the sprint after we deployed it."

Feature flags, dark launches, and progressive rollout as the control surface.

The facade decides where a request can go; flags decide who actually goes there and how fast. The mechanics, layered:
Dark launch, call the new implementation on real traffic, but don't use its result yet, or expose it only to internal monitoring. This validates the new path can handle production load and produces plausible output before a single real client is exposed to it.
Shadow / dual read, serve the legacy response to the user, but also call the new path and diff the two, logging disagreements without acting on them. This is the bridge into the reconciliation discipline covered in L08.
Progressive rollout, once shadow results look clean, start actually serving the new path's answer, gated by a flag: internal staff first, then a small client cohort or a single low risk tenant, then a wider percentage, then everyone. Each step should have a defined bake time and defined rollback trigger before you take it, not a vibe check.
Kill switch, the flag that turns a cohort back to legacy in one action, no deployment, no code change. If flipping a percentage back down requires a release, you don't have a real control surface, you have a one way door with a label on it.

Tie the flag's axis to your seam's routing axis. If you routed by tenant, your flag state should be "which tenants are on new," not a global percentage, a global percentage rollout when your data model is tenant partitioned invites exactly the kind of mid migration inconsistency (some of a firm's data on old, some on new) that a tenant scoped flag avoids by construction.

The workflow (copy this).
Inventory the monolith's capabilities, not its code modules. Name each one in a sentence. This is a business capability list, not a class diagram, use the discovery/assessment work from L02 as raw material, but re cut it along "what does this do for the business," not "what package is it in."
Score each capability on data footprint and ownership clarity. Narrow footprint + one clear owner = candidate seam. Heavy shared writes or ambiguous ownership = defer, or flag as needing decomposition work before it's extractable at all.
Pick the first seam for political value, not just technical ease. Favor something visible enough that a win registers with the sponsor, small enough that it can actually ship in a reasonable window, and low risk enough that a rollback is boring rather than a fire drill. A perfect technical seam that nobody outside engineering notices getting migrated buys you nothing politically.
Stand up the facade before writing the new implementation. Prove the routing layer can send a known request down each path and log which path served it, using a dummy/no op new endpoint if necessary. You want the facade's plumbing de risked independent of the business logic behind it.
Build the new implementation against the shared data as a tenant, not a landlord. Assume the legacy schema owner has final say on any change to shared tables during overlap; get their sign off as a real step, not a courtesy CC.
Dark launch, then shadow, then progressively roll forward using flags scoped to your chosen routing axis (tenant, cohort, whatever you picked in step 3 4). Define the bake time and rollback trigger for each rollout step before you take it.
Reconcile continuously during overlap, not once at the end, row counts, checksums, business control totals comparing legacy and new outputs for the same inputs (full mechanics in L08). Treat unexplained disagreement as a stop condition, not noise.
Cut the seam over fully once a full relevant business cycle has run clean on the new path. Remove the routing branch for that seam, don't leave a permanent if/else "just in case."
Decommission the legacy code for that capability, and just as importantly, decommission or repurpose any shared table structures that existed only to serve it, once nothing else depends on them.
Repeat from step 3 for the next seam, reusing the facade and the flagging infrastructure, this is why building them well the first time pays for every seam after it.
Reassess the remaining legacy surface at each cycle. If what's left is stable, rarely changed, and cheap to run, stop. Migrating it further is optional work competing with real priorities, not a foregone conclusion.

Produce the artifact.

Build a seam scoring worksheet, the artifact that turns "which piece do we extract first" from a whiteboard argument into a documented decision a sponsor can see. One row per candidate capability:

Score = weighted read of the first three columns; the point of the worksheet isn't the arithmetic, it's forcing every candidate through the same explicit questions before anyone commits to a seam. Pair this with a one page routing decision record per seam once chosen: which axis (path/header/tenant/cohort), which flag key controls it, what the rollback trigger is, and who can pull it. That second document is what turns "we have feature flags" into an actual, exercised control surface instead of a config value nobody remembers how to use under pressure.

Pitfalls.
The anti seam trap. Picking the capability with the heaviest shared data footprint because it's the most "central" or because leadership wants the big scary thing solved first. The tell: your design doc for the new service has a section titled "coordination with legacy system on writes" that's longer than the section describing the new service's own logic.
The facade that becomes permanent infrastructure. Nobody ever schedules time to remove a routing rule once the seam behind it is fully migrated, it just sits there, an if branch or a gateway rule pointing at a legacy path that hasn't served traffic in eight months, until someone finally asks "wait, do we still need this?" during an unrelated incident. The tell: your routing config has more inactive rules than active ones, and nobody can say with confidence which.
Shared table drift. The legacy system's owner ships a schema change to "their" table without looping in the new service that's been quietly reading from it during overlap. The tell: a field that used to always be non null starts showing up null in the new service's logs, and nobody connected it to last week's legacy release.
Running out of political capital around 60%. The first two or three seams go well, get real wins, generate goodwill, and then the program hits the capability that's actually hard (the anti seam you deferred, now unavoidable), momentum stalls, the sponsor who championed this has moved to a different priority, and the portfolio ends up frozen half migrated: paying to operate two systems, capturing the benefit of neither. The tell: the migration roadmap hasn't had a completed seam land in two quarters, and the conversation about it has shifted from "when's the next one" to "do we still need to finish this."
Confusing "shipped the new code" with "cut over." Teams sometimes declare victory when the new implementation exists and passes its own tests, while the facade is still routing the overwhelming majority of production traffic to legacy. The tell: ask what percentage of real traffic the new path serves today, not whether it exists.
No defined rollback trigger before the rollout step, not during it. Deciding whether to roll back a cohort while you're two hours into watching it misbehave means you're deciding under sunk cost pressure. The tell: the rollback conversation starts with "let's give it a bit longer" instead of a pre written threshold being checked.
Treating shadow mode disagreements as noise because "the new system is probably right." Early in a seam's life the new system is unproven by definition; a disagreement is a signal to investigate, not a bug report against legacy. The tell: shadow diff alerts get silently muted because they're "expected" without anyone having actually characterized what's expected.

Common misconception.
"Once we stand up the new service, the migration for that piece is basically done, we just need to point traffic at it."

Pointing traffic at it is the start of the overlap period, not the end of the migration. The seam isn't done until the old implementation and its dedicated data structures are actually decommissioned, which typically requires a full relevant business cycle of clean reconciliation first. Treating cutover as completion is how programs end up quietly running two implementations of the same capability for years, paying the operational cost of both, having captured the benefit of neither.
"The routing layer is a temporary scaffold, we'll rip it out once everything's migrated."

Maybe. But scaffolds that aren't explicitly owned and scheduled for removal have a way of becoming load bearing. If the facade is doing real work, WAF policy, TLS termination, a routing decision that's now embedded in how clients discover the service, "rip it out" competes with every other backlog item and usually loses. Decide up front whether the facade is genuinely temporary or is becoming permanent platform infrastructure, and resource it accordingly either way; don't let the answer default by neglect.

Check yourself.

Why is a capability with a heavy shared data footprint a bad first seam, mechanically, not just "it's harder"?

Because extracting it means the new service and the legacy monolith both need to write to (or coordinate around) the same tables during overlap, and a network call plus two independent write paths cannot give you the atomicity a single in process transaction gave you for free. You end up building coordination logic, locking, compensating actions, careful ordering, between two services just to preserve guarantees the monolith already had implicitly. That's a distributed monolith: two deployables paying network and coordination cost for behavior that used to be free.

Name three concrete axes a facade can use to decide whether a request goes to legacy or new, and one situation where each is the natural choice.

Path (when the seam maps cleanly to a URL namespace, e.g. ), tenant (when the data model is multi tenant and you want to avoid a single firm's data split across two systems mid migration), and cohort/user (when the seam is user facing behavior and you want humans, internal staff, then a pilot group, exposed before the general client population). Header is a fourth valid axis for cases where path structure doesn't map to the seam boundary.

Why is the overlap period often more complex than either the "before" or "after" state, and what does that imply for staffing and schedule?

Because during overlap you're running two implementations, two data write paths sharing schema ownership questions, a routing layer with its own failure modes, and monitoring/reconciliation across both, genuinely more moving parts than either a single legacy system or a single fully migrated new system. It implies the overlap period needs to be staffed and scheduled as its own demanding phase, with real calendar time for reconciliation across a full business cycle, rather than treated as a brief, thin bridge between two "real" states.

What's the difference between dark launch, shadow/dual read, and progressive rollout, in the order you'd actually run them?

Dark launch: call the new implementation on real traffic but don't use or expose its result yet, to prove it can handle load and produce plausible output. Shadow/dual read: serve the legacy answer to users but also call the new path and diff the two, logging disagreements without acting on them, to build confidence in correctness. Progressive rollout: once shadow results are clean, start actually serving the new path's answer to an increasing, flag gated slice of real traffic (internal staff, then a pilot cohort, then wider), each step with a pre defined bake time and rollback trigger.

Give a concrete, mechanism based "tell" that a migration is running out of political capital around 60% complete, rather than just "things feel slow."

The migration roadmap hasn't had a completed seam land in a couple of quarters, the org is paying to operate two implementations of one or more capabilities with no completion date attached, and conversation about the program has shifted from "when's the next seam" to "do we actually still need to finish this", a sign the sponsor's attention (and the schedule/budget that attention protects) has moved on before the remaining, harder seams got done.

When is it correct to stop a strangler fig migration before every legacy capability has been extracted?

When the remaining legacy surface is stable (rarely changes), cheap to operate, and low risk, migrating it further would cost real engineering time to eliminate a system that isn't actually causing pain. Continuing to extract seams past that point is optional work justified by "we should finish what we started" rather than by any business case; recognizing that point and stopping deliberately is itself the sign of good program judgment, not of an incomplete migration.

Terms used.
Strangler fig pattern, see./dictionary.md
Seam, see./dictionary.md
Facade / routing layer, see./dictionary.md
Dark launch, see./dictionary.md
Shadow traffic / dual read, see./dictionary.md
Feature flag, see./dictionary.md
Progressive rollout, see./dictionary.md
Distributed monolith, see./dictionary.md
Bounded capability, see./dictionary.md

Going deeper.
Companion lesson L08 dual run and reconciliation.md covers the reconciliation mechanics (row counts, checksums, control totals, tolerance definitions) that make the overlap period trustworthy rather than just tolerated.
Companion lesson L09 cutover.md covers the discipline of the final cutover moment for a whole application, the same rollback trigger before not during the decision principle applies at the seam level here.
Companion lesson L10 program level judgment.md covers sequencing a whole portfolio of applications, including pilot selection for political value, the same logic this lesson applies to choosing a first seam, one level up././domain driven design/ index.md, bounded contexts are the conceptual tool for finding real seams; a strangler fig seam that isn't also a decent bounded context is usually the anti seam in disguise././microservices/ index.md, what you're building behind each extracted seam, and the distributed monolith failure mode this lesson warns about in miniature././feature flags and entitlements/ index.md, the mechanics of the flag system that gives progressive rollout its actual control surface././cloud design patterns/ index.md, the strangler fig sits alongside other structural patterns (gateway routing, anti corruption layer) worth knowing as a set.


Part 12. Dual Run And Reconciliation.

Data safety, dual run, and reconciliation.
The discipline that separates a migration from an incident is not the cutover, it's whether you can prove, in numbers, that both sides agree.

Tier: Advanced
Lesson handle:

TL;DR.
Dual write (application writes to old and new simultaneously) is tempting and dangerous, two writes are not a transaction, and every failure mode (partial write, reordering, duplicate retry) corrupts silently, not loudly.
Dual read with comparison, and shadow traffic (replaying real production reads against the new system without exposing users to it), find divergence without risking a write side incident.
Reconciliation is a deliverable, not a QA afterthought: row counts, per table checksums, and business control totals (total market value, count of open orders) run on a schedule, not once at cutover.
Tolerance, what counts as an expected difference versus a break, must be defined and signed off by the business owner before you run the comparison, or every explanation becomes a rationalization invented to make an uncomfortable number go away.
The rollback plan is written and rehearsed before cutover, with a pre committed trigger condition and a named owner who pulls it, not a judgment call made by whoever is awake at 3am.
Restore your backups on the target platform and time it, before you need it. An untested backup is a hypothesis, not a control.
The failure that ends careers is not the corrupted migration, that one gets caught. It's the undetected one: a green dashboard measuring uptime while the two systems have quietly disagreed since go live, discovered at quarter end after the source system is gone.
In a regulated wealth management shop, the reconciliation pack, signed tolerance sheet, control totals, sign offs, often outlives the migration itself as the artifact that proves to auditors nothing was lost.

Intuition.

Picture two accountants closing the same set of books independently, then comparing totals before either one is allowed to file. That's reconciliation. Nobody trusts either accountant's individual arithmetic, the trust comes from the fact that two independent processes landed on the same number, and where they didn't, someone can point at the specific line and say "that's the rounding convention, that's expected" or "that's a missing transaction, that's not."

Dual write is the opposite instinct, and it feels obviously right the first time someone proposes it: "just have the app write to both databases during the transition, then we're always in sync." It's the accounting equivalent of one bookkeeper trying to write the same entry into two ledgers at once, by hand, under time pressure, while the business keeps operating. Sometimes the pen skips on the second ledger. Sometimes the two ledgers are written in a different order and a report run at the wrong moment sees an entry in one but not the other. Sometimes the same entry gets written twice into the second ledger because the network hiccuped and the retry didn't know the first attempt had actually landed. None of this rings an alarm. The bookkeeper looks calm all day. The gap surfaces three months later when someone reconciles against a bank statement, which, in your world, is quarter end, after you've already decommissioned the on prem source and shredded the tapes.

That's the whole lesson: dual write is doing the risky thing twice and hoping. Dual read and compare, shadow traffic, and scheduled reconciliation are doing the safe thing, comparing, as the actual control, and treating "does it match" as a first class, monitored, escalating signal rather than a one time exit check.

What's actually happening.

Why dual write is a trap.

Dual write means the application, on every write path, issues a write to the legacy system and a write to the new system, either synchronously or via some fan out (a message, a trigger, a CDC feed). It looks like belt and suspenders. It is actually two independent points of failure glued together with an implicit assumption that they'll both succeed or both fail together. They won't, because there is no cross system transaction:
Partial writes. Write A to legacy succeeds; write B to the new system times out, or the connection drops, or the new system rejects it because a constraint that didn't exist in the legacy schema does exist in the new one. Now the two systems disagree about a fact, and neither one knows it disagrees, each thinks its own write succeeded (or failed) and moves on.
Ordering. Two writes hitting the same entity in quick succession (an order amended twice in one second) can arrive at the legacy system in one order and the new system in the other, because they took different code paths, queues, or network routes. If the new system doesn't enforce the same ordering guarantee (say, an event bus with at least once delivery and no per key sequencing), you get a last write wins race whose winner differs between the two systems.
Idempotency. Anything that retries, and everything retries, eventually, because networks are unreliable, must not double apply. A retried "credit $500" that isn't idempotent becomes "credit $1000" on whichever system saw the duplicate. This is a correctness bug independent of migration, but dual write doubles your surface area for it because now two systems must each independently get idempotency right, and they usually don't get it wrong in the same way, which is precisely what makes the divergence invisible to a same system audit.
Two writes are not a transaction. This is the sentence to actually say to a sponsor who's excited about dual write as "extra safety." A database transaction gives you atomicity within one engine's write ahead log. The moment the second write crosses a network boundary to a different engine, you have given up atomicity and you are now doing distributed writes without a distributed transaction coordinator (and even two phase commit across heterogeneous systems, if you built it, is its own reliability project you almost certainly don't want to take on for a temporary migration bridge).

None of this means dual write is never used, CDC based dual write pipelines are a real pattern for online cutover (see database migrations schema evolution for the mechanics). It means: if you use it, you assume it will silently diverge, and reconciliation is the only thing standing between that assumption and reality.

Dual read and shadow traffic: comparison without write risk.

The safer sibling is dual read with comparison: for a sampled or full set of read requests, query both the old and new systems and diff the results, without ever writing to the new system from the live application (the new system's data arrives via whatever one directional sync, CDC, scheduled ETL, log shipping, you've chosen as the actual migration mechanism). This tells you whether the new system, fed by your sync pipeline, is producing answers that agree with production, without introducing a new write path that can itself fail.

Shadow traffic takes this further: replay real production requests (or a sampled/anonymized copy of them) against the new system in parallel with production serving the real user, and diff the responses, without ever showing the shadow response to the user. This is how you load test correctness and performance under real traffic shape before the new system carries a single real user. The mechanics are usually a copy of inbound requests forked at a proxy or facade layer (see the routing facade in L07), fired at the new system asynchronously, with the response thrown away except for the comparison log. Latency of the shadow path must never block the real response, if shadow calls are synchronous and slow, you've just added latency to production for a system nobody is using yet.

The catch with both dual read and shadow traffic: they only tell you about reads, and only about the requests you actually exercised. A read comparison that only hits the happy path (view an account, view current positions) will not catch a divergence in a rarely hit batch calculation (month end accrual, a cost basis recompute triggered only on specific corporate actions). That gap is exactly why reconciliation has to operate at the data layer too, not just the API response layer.

Reconciliation as a first class deliverable.

Reconciliation means comparing the data, independent of any application code path, at multiple levels of granularity:
Row counts, per table, per day, per partition. Cheap, fast, catches gross failures (a batch job that silently dropped rows, a filter that excluded a status you didn't know existed).
Per table checksums, a hash or aggregate (CHECKSUM AGG, HASHBYTES over concatenated columns, or an application level digest) over each table's rows, compared old vs. new. Catches content drift that row counts miss, same number of rows, different values.
Business level control totals, the number that actually means something to the business owner, independent of table structure: total market value across all positions, total number of open orders, total cash balance by account, count of active client relationships. This is the level a compliance officer or portfolio accountant can actually sanity check against a source they trust (a custodian statement, a prior EOD report), and it's the level that survives a schema change between old and new, row counts and checksums assume comparable structure; control totals just assume comparable meaning.

Run all three on a schedule, not once. A single reconciliation run at cutover proves the systems agreed at that instant. It says nothing about whether the sync mechanism keeps them agreeing under real load, real edge cases, and real passage of time, a nightly batch job that recomputes something, a corporate action processed only on ex date, a leap second adjacent settlement date. Schedule the reconciliation to run daily (or per business cycle) throughout the dual run period, and keep running it for a defined soak period after cutover, before the old system is decommissioned.

Reconciliation runs continuously through dual run, not once at cutover, each run diffs against a pre signed tolerance sheet, and a break pages a named owner rather than just tinting a dashboard.

Tolerance defined before measurement.

This is the part that gets skipped under deadline pressure, and it's the part that makes the difference between a reconciliation pack that means something and one that's theater. Before you run the first real comparison, sit down with the business owner and enumerate every category of difference you expect to see and why it's harmless:
Timestamps that differ by the sync pipeline's replication lag (a few seconds to a few minutes, depending on mechanism).
Identity column values, if the new system regenerates surrogate keys or the identity seed restarts, the values differ even though the rows correspond one to one; reconcile on a business key, not the surrogate.
Floating point formatting or rounding differences introduced by a different numeric type or a different client library's serialization (a value stored as in SQL Server rendering with different trailing zero behavior through a different ORM).
Soft deleted or archived rows that the new schema represents differently (a status flag versus a separate archive table).

Write this down as an expected difference list and get the business owner to sign it, literally, a document with a signature block, dated before the first comparison run they see numbers from. The reason this order matters is not process theater: a tolerance defined after looking at the actual gap is not a tolerance, it's a rationalization. "Oh, that 0.3% variance in total market value is probably just rounding" said after seeing 0.3% is a guess dressed as an explanation. The same sentence said and signed before anyone has run the comparison, based on genuinely understanding the numeric type change, is an actual control. If a difference shows up that isn't on the pre signed list, that's not a rounding error until someone traces it to a specific, named cause and gets the owner to extend the sheet, it defaults to "break" until proven otherwise, not the reverse.

Rollback: written and rehearsed, not improvised.

The rollback plan is a companion document to the reconciliation pack, and it has three non negotiable properties:
Written before cutover, not drafted the night something goes wrong. It names the exact steps to reverse the flip, DNS back to the old endpoint, connection strings repointed, the sync pipeline reversed or paused, the old system re armed for read/write, in the same numbered, timed, owned format as the cutover runbook itself (see L09).
A pre committed trigger, defined as an observable condition, not a feeling: "if the control total reconciliation does not match within tolerance by 04:00, we roll back", not "we'll see how it feels at 4am." Sunk cost bias is real and predictable: the team that's been awake since midnight and is two hours from declaring victory will rationalize a borderline number in exactly the way the pre signed tolerance sheet was designed to prevent. Deciding the trigger in daylight, before anyone is tired or invested, is the entire point.
A named owner who has the authority to pull the trigger and is not the same person emotionally invested in the cutover succeeding on schedule, often a separate risk or operations sign off role, precisely so the decision doesn't get made by the person who most wants to avoid making it.

Rehearsal means actually running the rollback steps against a rehearsal environment, timing them, and finding out the DNS TTL you assumed was 300 seconds is actually cached for an hour somewhere upstream, or that repointing the connection string requires an app restart that itself takes eleven minutes you didn't budget. You want to learn that in a rehearsal, not during the one night it matters.

Backups you have actually restored.

A backup that has never been restored is an assertion, not a control. On this engagement specifically: take a backup of the source SQL Server database, restore it onto the target platform (Azure SQL Managed Instance, SQL Server on an Azure VM, whichever you landed on per L04), and measure how long that actually takes. This matters for two separate reasons. First, restore time is an input to your rollback and cutover timing, if db owner level restore from backup is part of any recovery path, you need the real number, not the vendor's marketing number, because target platform restore performance (storage tier, log throughput, network egress if restoring across regions) genuinely differs from on prem. Second, doing the restore at least once surfaces the boring failure modes early: a backup that was taken with a compatibility level the target doesn't support, a missing credential the restore job needs, a permission the automation account doesn't have yet. Better to find that in week three of the project than at 2am on cutover night.

The real failure mode: undetected, not corrupted.

Say this plainly to sponsors, because it's counterintuitive to people who think of migration risk as "did the data get corrupted": the migration that actually damages the firm is rarely the one that visibly breaks. A broken migration gets noticed, a report won't run, a login fails, someone calls the help desk. It gets fixed, possibly under duress, but it gets fixed.

The dangerous one is the migration that looks fine. Availability dashboards are green because they measure uptime and response time, not agreement between systems. The application works. Users log in, place orders, view balances, and everything renders. And underneath, some narrow but consequential slice of data has been quietly wrong since go live, a batch process that runs only on the 15th and silently double counts a corporate action, a currency conversion that rounds differently in a way that compounds over a quarter, a status flag that maps incorrectly for one product type that happens to be low volume. Nobody notices because nothing throws an error. It surfaces at quarter end, when someone reconciles the new system's numbers against a custodian statement or an audited external source, by which point the legacy system has been decommissioned, the team that built the migration has moved to the next engagement, and there's no independent second source left to explain the gap.

This is why reconciliation has to be scheduled and ongoing through the dual run period and into a defined soak window after cutover, and why it has to be the artifact you protect, not the one you skip when the deadline is tight. In a regulated wealth management context specifically, this reconciliation pack, the tolerance sheet, the signed sign offs, the scheduled run history, the named escalation owner, is very often the single most valuable deliverable to come out of the migration, more valuable to an auditor eighteen months later than the migration runbook itself, because it's the thing that proves, with evidence rather than assertion, that client assets were accounted for correctly through the transition.

The workflow (copy this).
Define the comparison surface. For each system in scope, list the tables, the business entities they represent, and which ones matter for control totals versus which are operational/log tables that don't need business level reconciliation.
Draft the expected difference list with the business owner, before any comparison runs. Cover timestamps, identity/surrogate keys, numeric formatting, and known structural differences. Get it signed and dated.
Choose your sync mechanism (CDC, DMS continuous sync, log shipping, scheduled ETL) as the one directional path keeping the new system current, don't default to application level dual write unless you've explicitly accepted its failure modes and built idempotent, ordered writes on both sides.
Stand up dual read comparison for a representative slice of read traffic, and shadow traffic replay for the highest value or highest risk endpoints, logging every divergence without exposing shadow responses to users.
Build the reconciliation job: row counts, per table checksums keyed on business key (not surrogate key), and business control totals, each run against both systems and diffed against the signed tolerance sheet.
Schedule it, daily at minimum during dual run, aligned to your busiest batch cycle (month end, quarter end) at least once before go live.
Restore a backup on the target platform and record the measured time. Feed that number into the rollback plan.
Write the rollback runbook: numbered steps, an owner per step, a pre committed trigger condition tied to the reconciliation job's output, and a named individual with authority to invoke it.
Rehearse the rollback against a non production environment and time it; update the plan with what you actually measured, not what you assumed.
Extend reconciliation into a post cutover soak window, run it through at least one full cycle of every batch process (see L09) before decommissioning the source system.
Archive the pack: signed tolerance sheet, reconciliation run history, rollback runbook and rehearsal notes, backup restore timing. This is the artifact that outlives the project.

Produce the artifact.

A minimal reconciliation query set and tolerance sheet, sized for a wealth management style domain (positions, orders, cash).

Tolerance sheet (fill in and get signed before first run):

T SQL, per table checksum comparison (run against source and target, compare results out of band):

T SQL, business control total (total market value):

T SQL, open order control total:

Run each pair (legacy, target) daily, diff programmatically against the tolerance sheet, and alert the named owner, not just a dashboard tile, on any result outside tolerance. Keep every run's output; the history is part of the deliverable, not just the current state.

Pitfalls.
Dual write sold as "extra safety." The tell: someone proposes writing to both systems from the app "just to be sure," and nobody has answered what happens when the second write fails after the first succeeds. Push back with the two writes are not a transaction framing before it's built, not after the first silent divergence.
Reconciling on the surrogate key. The tell: a table "doesn't match" but every actual business fact is correct, the new system just assigned different identity values. Reconcile on the business key; if there isn't one, that's a data modeling gap worth raising now.
Tolerance defined after seeing the numbers. The tell: an explanation appears suspiciously precisely shaped to justify whatever gap was found, with no supporting sign off predating the run. Insist on the dated, signed sheet before the first comparison anyone sees results from.
Reconciliation run once, at cutover, then forgotten. The tell: the reconciliation pack has exactly one entry, dated cutover night. Batch and quarter end processes haven't executed yet under the new system by that point, schedule reconciliation through at least one full cycle of every batch job.
Rollback trigger decided in the moment. The tell: the runbook says "assess and decide" instead of a specific condition and clock time. That sentence is where sunk cost bias lives; replace it with a number and a deadline, decided in daylight.
Backups never restored, only "confirmed to exist." The tell: someone says "we have backups" and can't tell you how long the last actual restore took. Restore one, on the target platform, and write the number down.
Dashboards measuring availability, not agreement. The tell: "everything's green" from an uptime/APM view while nobody can point to a reconciliation run from the last week. Uptime and correctness are different signals; you need both, and the correctness one needs its own dashboard.
Shadow traffic blocking the real response. The tell: latency creeps up on production after the shadow path is wired in. The shadow call must be fire and forget relative to the real response; if it isn't, you've turned a safety mechanism into a production risk.
Decommissioning the source before the soak period ends. The tell: someone wants to turn off the old system the day after cutover to stop paying for it twice. Keep it live, even read only, through the full reconciliation soak window, it's your only independent source of truth if something surfaces.

Common misconception.
"If the application is working and users aren't complaining, the migration succeeded."

Working application and correct data are different claims. An application can serve every request successfully, with normal latency, and still be answering questions from a dataset that silently diverged from the source weeks ago. Availability monitoring proves the pipes are open; it says nothing about whether what's flowing through them agrees with what used to flow through the old pipes. Only reconciliation proves that.
"We'll figure out the rollback plan if we actually need it."

By definition, you need the rollback plan at the exact moment you have the least composure and the least time to write one carefully, mid cutover window, hours or minutes from a deadline, with a room full of people who want to hear "we're fine." A rollback plan written under that pressure is not a plan, it's an improvisation with a runbook's formatting. Write and rehearse it while calm; that's the only time it can be done well.

Check yourself.

Why is dual write across two independently owned systems fundamentally different from a database transaction, even if you retry every failed write?

A database transaction gives atomicity through a single engine's write ahead log and commit protocol, either all changes in the transaction are visible or none are. Two writes to two separate systems have no shared commit point; a failure between the two writes leaves one system updated and the other not, and no retry mechanism restores atomicity after the fact, it can only reduce the frequency of divergence, not eliminate the possibility. True cross system atomicity would require a distributed transaction coordinator (two phase commit) across heterogeneous engines, which is its own significant reliability project and rarely justified for a temporary migration bridge.

Why should reconciliation tolerance be defined and signed off before the first comparison run, rather than after seeing the actual gap?

A tolerance explanation invented after seeing a specific number is shaped to justify that number, it's a rationalization, not an independent judgment. A tolerance sheet signed before anyone has seen results reflects genuine understanding of expected differences (replication lag, surrogate key regeneration, rounding behavior) rather than after the fact comfort with whatever value happened to show up. Any difference found later that isn't on the pre signed list should default to "investigate as a break," not "assume it's fine."

What's the difference between dual read comparison and shadow traffic, and what does neither of them catch?

Dual read comparison queries both systems for the same logical request and diffs the results, typically driven by real or sampled application read paths. Shadow traffic replays actual production requests against the new system in parallel with production serving the real user, discarding the shadow response after logging the comparison, it exercises real traffic shape and volume, not just a sampled query. Neither catches divergence in behavior that isn't exercised by the requests you replay, a rarely run batch job, a month end calculation, or an edge case tied to a specific date or corporate action won't show up unless you specifically test that path or wait for the scheduled data level reconciliation to catch it.

Why should a rollback trigger be a pre committed observable condition with a clock, rather than "the on call team's judgment on the night"?

By cutover night, the team is invested, tired, and under deadline pressure, exactly the conditions that produce sunk cost rationalization of a borderline result. A trigger decided in advance, in daylight, before anyone has skin in a specific outcome, removes that bias from the moment it would otherwise dominate. "If the control total doesn't match within tolerance by 04:00, we roll back" is a decision already made; at 04:00 there's nothing left to argue, only a status to report.

Why is an untested backup not actually a control?

A backup file's existence proves a write operation completed; it proves nothing about whether that file can be successfully restored, how long the restore takes, or whether the restore target (a different platform, potentially a different SQL Server version or compatibility level) will even accept it. Only an actual restore, performed and timed on the target platform, converts "we have a backup" from an assumption into a measured, load bearing fact you can plan a rollback window around.

Why is the "green dashboard, quiet divergence" failure mode more dangerous than a migration that visibly breaks?

A visible break, an error, a failed login, a report that won't run, gets reported and fixed, usually quickly, because someone notices immediately. Silent divergence produces no symptom: the application responds normally, monitoring shows healthy uptime and latency, and users have no reason to complain, because from their vantage point nothing is wrong. The gap is only detectable by an independent check against the data itself (reconciliation), and if that check isn't running, the divergence can compound for months before an external event, often a quarter end audit against a source outside your control, surfaces it, often after the original source system has already been decommissioned and the independent way to confirm what "correct" even was is gone.

Terms used.
Dual write, dual read, shadow traffic, see./dictionary.md
Reconciliation, control total, tolerance, see./dictionary.md
Change data capture (CDC), see./dictionary.md
Idempotency, see./dictionary.md
Rollback trigger, cutover window, see./dictionary.md

Going deeper.
L07, The strangler fig and incremental modernization, the routing facade that makes shadow traffic and dual read possible without exposing users to the new system.
L09, Cutover, the runbook this lesson's rollback plan and reconciliation schedule feed directly into.
L04, Migrating the database, the sync mechanisms (Log Replay Service, MI link, DMS) that keep the new system current without resorting to application level dual write.
Companion guide: zero downtime operations, general patterns for running two live implementations without a visible outage.
Companion guide: test data management, building the representative dataset your reconciliation and shadow traffic runs actually need.
Companion guide: testing strategy, where dual run comparison fits relative to unit, integration, and end to end testing.
Companion guide: privacy compliance law, handling real client data inside shadow traffic and reconciliation without creating a compliance exposure of its own.


Part 13. Cutover.

Cutover.
The night the migration actually happens, a numbered, timed, owned runbook; a rehearsal run until timings stop moving; a rollback trigger written down before anyone is tired enough to argue with it; and a definition of "done" that doesn't arrive until the first quarter end after go live.

Tier: Expert
Lesson handle: L09 cutover

TL;DR.
A cutover plan is a runbook, not a memo: every step numbered, timed, and owned, with a verification attached to each one. If a step reads "migrate the database," it isn't a step yet, it's a placeholder for the ten steps you haven't written.
You do not know the real timing until you've rehearsed against production scale data at least twice. The first rehearsal finds the plan's lies; the second confirms the fix. Rewrite the plan around the measured numbers, not the estimates.
The rollback trigger is an observable condition plus a clock, "if the control total does not reconcile by 04:00, we roll back", decided in the calm of a Tuesday planning session, not in the fog of a Saturday 3 a.m. when everyone has four hours of sunk cost and none of them are objective anymore.
Go/no go criteria are written before the meeting. If they get written during the meeting, the meeting becomes a negotiation over what "ready" means, held by the people least equipped to negotiate it under pressure.
Zero downtime patterns are real for some workloads and theater for others. Say which is which, a regulated firm's clearing job that must not overlap two data stores is not a candidate for blue green, and pretending otherwise is how you get an incident with a name.
The cutover isn't over at go live. It's over after the first full cycle of every batch process the app touches, nightly, weekly, month end, quarter end, because that's the diet of inputs that finds the bugs your test data never fed the system.
Composure is a technical skill. The plan's job is to make the night boring; if the room is calm, the plan worked.

Intuition.

Think of cutover like moving a hospital patient off one ventilator and onto another, mid surgery, without a heartbeat gap. Nobody does that improvisationally. There's a checklist, a second person reading it aloud, a third person watching the monitor, and everyone already agrees, before the first tube is touched, what "this isn't working" looks like and what happens the instant it's observed. Nobody debates it in the moment, because in the moment everyone in the room has a reason to keep going ("we're so close," "it'll probably settle," "switching back is scarier than pushing through"). That reasoning is available at 2 a.m. whether or not it's true. The whole discipline of cutover planning exists to take decisions away from 2 a.m. you and hand them to Tuesday afternoon you, who is rested, has time, and isn't emotionally invested in "just fifteen more minutes."

A wealth management firm's overnight batch is the ventilator. Positions, NAV calculations, custodial feeds, compliance reports, none of it can silently skip a night. The cutover plan is the checklist taped to the machine.

What's actually happening.

A cutover is the moment the system of record changes, the point after which reads and writes go to the new platform and the old one is either off, read only, or kept warm as an escape hatch. Everything before that moment (discovery, the 6 R's decision, database migration tooling, application porting, identity plumbing, the strangler fig, dual run reconciliation) exists to make this moment survivable. Everything the covered lessons built, LRS or MI link keeping a target database in sync, the dual write/dual read discipline, the reconciliation pack, gets exercised, not designed, during cutover. If you're inventing verification logic during the cutover window, something upstream was skipped.

Three properties define a good cutover plan, and each one is a discipline, not a document format:

It's decomposed past the point of comfort. "Migrate the database" is not a step. It's a chapter heading hiding a dozen real steps: stop the app's write path, confirm zero in flight transactions via a query against the source, kick off (or finish) log replay to the target, validate the target's LSN/log sequence position matches source, run the control total query, get a named person to eyeball the diff, flip the connection string, smoke test three specific transactions, watch the error rate for a fixed window. Each of those has an owner, an expected duration, and a pass/fail check that isn't "looks fine." The reason to decompose this far isn't paperwork, it's that a step without a verification is a step where failure is silent, and a step without an owner is a step where the fix waits for someone to notice nobody's doing it.

It's calibrated by rehearsal, not estimation. Your first draft's timings are guesses dressed as a schedule. "Final sync: 20 minutes" is a number someone typed because it sounded plausible. Run it for real, against a copy of production scale data, on hardware/network paths as close to cutover night reality as you can get, and the guesses will be wrong, usually in one direction: too optimistic. A log replay catch up that takes 4 minutes against a 2 GB test database can take 90 minutes against a 400 GB production one, because the bottleneck was never the tool, it was network throughput or transaction log volume that your sample data didn't have enough of to expose. Rehearse until timings stop moving between runs, that's the signal you've found the real bottleneck rather than a fluctuation. Then rewrite the runbook around what you measured. A runbook whose times came from imagination will fail exactly where imagination was worst: the part nobody had done before.

It has a decision already made for every branch, including the bad ones. The plan everyone writes covers the happy path. The plan that survives contact covers: what if step 6 takes three times as long as budgeted; what if the control totals don't reconcile; what if we're two hours into a four hour window and forty percent behind. Pre committing those decisions is the entire point, not because you can predict every failure, but because deciding under pressure with a clock running produces worse judgment than deciding on a whiteboard two weeks earlier with no clock at all.

The cutover sequence.

The shape is the same across almost every migration, because the physics is the same: you cannot have two systems both being the live system of record for the same data, so there is always a moment of exclusivity, however short.

The five beat sequence, quiesce, final sync, flip, verify, open, with the rollback branch as a first class output, not an afterthought.

Notice verification sits before the flip in the happy path, not after, you check the target is trustworthy before you send users to it, then you check again once real traffic hits it. Two verification gates, not one.

The decision tree for "behind schedule, window closing".

This is the artifact almost nobody pre writes, and the one that matters most, because it's the only step exercised exclusively under stress.

Every branch resolves to an action decided in advance. The only judgment call left on the night is "which branch am I in", never "what should we do."

The workflow (copy this).

This is the shape of a real cutover engagement, in the order you actually run it. Timescales assume a mid size application with an Azure SQL Managed Instance target and an App Service (Windows Containers or Linux, per L05) front end; adjust magnitudes, not the sequence.

T minus 4 to 6 weeks, negotiate the change freeze and book the window.
Every app the migrating system touches (upstream feeds, downstream consumers, the reporting job that reads its database directly at 6 a.m.) needs its owning team to agree to a freeze around the cutover date. This is a negotiation, not an announcement, the trading desk that "can't possibly" go dark on a Friday close will tell you that loudly and early if you ask early enough to route around it. Get the freeze window in writing, with named approvers, because "we discussed it in a hallway" evaporates the first time someone wants to ship a hotfix into the frozen window.

T minus 3 to 4 weeks, first rehearsal, against a production scale copy.
Restore a real backup (or run the equivalent data volume synthetic set) into a scratch environment and run the entire runbook, start to finish, timing every step with a stopwatch, not a guess. This rehearsal's job is to find out what's wrong with the plan. Expect it to be wrong. Common surprises: a step assumed serial that's actually blocked on a manual approval from a team in a different time zone; a "5 minute" schema validation that's 40 minutes because nobody accounted for index rebuild; a script that works against a laptop sized database and chokes on production volume. Write down every deviation from the plan as you hit it, don't fix and move on, log it, because the log becomes tomorrow's revised runbook.

T minus 1 to 2 weeks, revise the runbook around measured reality, then rehearse again.
Rewrite the plan using the actual observed durations, not the original estimates, and add buffer based on the variance you saw, not a flat percentage guess. Run the whole thing again. If timings are still moving significantly between runs, you haven't found the real bottleneck yet, keep rehearsing. If they've settled, you're ready to schedule the real thing and set the trigger times against real data.

T minus 5 to 7 days, lower DNS TTLs.
If the cutover flips DNS (custom domain repointing, Traffic Manager/Front Door profile change) rather than purely a connection string swap, drop the TTL on the relevant records days ahead, not hours ahead. A record cached at a 24 hour TTL means some fraction of users are still hitting the old endpoint a full day after you flipped, which turns "cutover" into "cutover, mostly, eventually" and makes your verification window meaningless for anyone behind a stale cache.

T minus 3 to 5 days, go/no go meeting.
Attendees: the technical cutover lead, the application owner, the DBA or platform engineer who ran the rehearsals, a business stakeholder who can speak to whether this week is actually safe from a business calendar standpoint (not month end week, not the week of a board report), and whoever owns the rollback decision if it isn't the technical lead. Criteria for "go" are read aloud from a document written before the meeting: rehearsal timings within tolerance, freeze window confirmed with all dependent teams, rollback plan tested (not just written), comms drafted and approved, on call coverage confirmed for the cutover window and the following business day. If a criterion isn't met, the meeting's only job is to say "no go, reconvene when it is", not to argue the criterion down in the room. That argument, if it happens, is the single clearest sign the criteria were written too late.

T minus 1 to 3 days, comms go out.
Internal: exact window, exact escalation path, exact rollback criteria restated for anyone who wasn't in the go/no go meeting. Client facing: plain language, no infrastructure jargon, a stated window with margin built in ("service may be briefly unavailable between 11 p.m. and 3 a.m. Saturday" when your real budget is 90 minutes), and, this part gets skipped constantly, an explicit statement of what does not change for the client (their login, their data, their reports) so the message doesn't read as bigger news than it is.

Cutover night, quiesce, final sync, flip, verify, open.
Run the runbook. Every step's owner confirms completion in the shared channel/doc as they finish it, not a chat message, a checked box against a timestamp, because the record of what happened and when is itself a deliverable (regulators and postmortems both want it). The rollback trigger's clock is visible to everyone, on a shared screen if you're doing this as a room, because the whole design intent is that nobody has to remember to check the time under stress.

T plus 0 to 24 hours, hypercare.
Elevated on call, tighter monitoring thresholds, a named person watching error rates and business control totals continuously rather than on alert only. This is not the same as "cutover is still happening", the flip already happened, it's active attention during the highest uncertainty period.

T plus 1 day to 1 full business cycle, the real acceptance window.
Don't declare victory at go live. Declare it after the first run of every batch process the app owns has completed and been checked: the nightly job, the week end job, the month end close, the quarterly report, the integration that only fires on the 15th. Each of these is a distinct rehearsal you cannot do in advance except synthetically, because each one exercises a code path and a data shape that daytime traffic never touches. Keep a checklist of every periodic job with its next scheduled run date, and don't mark the migration complete until each has run clean at least once on the new platform.

Produce the artifact.

Build the actual runbook skeleton you'd hand to a cutover room. A usable version has, per row: step number, description ending in a verifiable outcome (not an activity), owner, budgeted duration (from rehearsal, not estimate), verification method, and rollback implication if it fails.

Pair it with the rollback trigger, written as a standalone line the whole room can see:
Rollback trigger: If the control total diff (Step 5) is outside the pre approved tolerance list at any check after 04:00, OR if replication lag has not reached zero by 03:30, we roll back. This decision is pre made. No vote is taken at the time.

And the T plus batch cycle checklist:

The migration isn't "done" until every row is checked, not just the ones inside the first week.

Pitfalls.
A one line step hiding ten real ones. "Migrate the database" or "deploy the app" surviving into the final runbook is the tell that decomposition stopped too early. Ask "what does the person doing this actually type/click/run, and how do they know it worked?" of every line until the answer is a single action with a single check.
Rehearsing against toy data. A rehearsal against a 500 MB sample when production is 300 GB tells you the mechanism works, not how long it takes or where it breaks. The tell: rehearsal timings that feel suspiciously smooth and fast. Real production scale data surfaces the bottleneck that toy data can't, usually I/O, log volume, or index rebuild time.
Trusting the first rehearsal's numbers. One clean run isn't calibration, it's luck or a warm cache. Run it again. If the second run's timings match the first, you've found something real; if they moved by 30%, you haven't found the bottleneck yet, you found variance.
Writing go/no go criteria in the meeting itself. The tell is a go/no go meeting that runs long. If people are debating what "ready" means during the meeting, the criteria weren't written down beforehand, which means whoever argues best wins, not whoever is right.
DNS TTL dropped the same day as cutover. The tell: users still hitting the old endpoint hours after the flip, with no clear reason why, until someone remembers the TTL was still 24 hours at flip time. Drop it days ahead, always.
A rollback trigger defined as a feeling instead of a number and a clock. "We'll roll back if it feels too risky" is not a trigger, it's a permission slip for whoever's most tired to keep pushing forward at 3 a.m. because rolling back feels like admitting failure. Write the number and the time before the night starts.
Treating go live as the finish line. The tell: the team stands down hypercare and reassigns engineers the morning after cutover, then the month end job breaks three weeks later and nobody remembers which runbook step touched the reporting pipeline. Keep the batch cycle checklist open until every periodic job has run clean.
Promising zero downtime where the workload structurally can't have it. A workload with a single write path and a compliance requirement that no transaction be processed twice is not a blue green candidate, there is a real moment of exclusivity somewhere, and the honest move is to shrink that window with tools like LRS/MI link, not to sell a stakeholder on "zero downtime" you can't deliver and then improvise around the gap on the night.
No one owns "am I behind schedule" as a standing question during the window. Without a pre agreed check cadence (e.g., "reassess against the plan every 30 minutes"), a team can be quietly 90 minutes behind and not register it until the window is nearly closed and the decision tree has to be improvised instead of consulted.

Common misconception.
"We'll figure out the rollback decision if we need it, the team on the call is smart, they'll make the right call in the moment."

The team on the call at 3 a.m. is the same smart team, running on four hours of adrenaline and eight hours awake, with real sunk cost in every completed step behind them. That is precisely the condition under which good engineers make bad calls, not because they're less capable, but because "we're so close" and "surely it'll settle" are true feeling thoughts regardless of whether they're true. The fix isn't a smarter room at 3 a.m., it's a decision made by a calmer room weeks earlier and handed to the 3 a.m. room as a fact, not a choice.
"Zero downtime is always achievable with the right pattern, if we're taking an outage, we didn't try hard enough."

Some workloads genuinely support it (stateless web tier behind a load balancer, blue green with a fully synced read replica). Some don't, a workload with a single authoritative write path, strict ordering requirements, and a regulator who cares about "was any transaction processed against two systems simultaneously" has a real, physical moment where old and new cannot both be live. Selling "zero downtime" into that shape doesn't remove the exclusivity window, it just hides it from the plan, which means it surfaces uncontrolled during the cutover instead of controlled and small.
"The migration is done when the app is live on the new platform."
The app is live. The migration proved nothing yet about the systems that only run once a month or once a quarter. Those are still untested in production until they've actually run.

Check yourself.

Why is "migrate the database" not an acceptable runbook step, even though it's technically true?
Because it has no owner action and no verification attached, it's a chapter heading, not an instruction. A real step is something one person does (or one script executes) with a single defined check for success. "Migrate the database" hides at minimum: quiesce, confirm zero in flight transactions, final sync, verify LSN match, run control totals, each with its own timing and failure mode. If the runbook has a step like this, decompose it before the cutover, not during.

Why must the rollback trigger be defined as an observable condition plus a clock, rather than left to judgment on the night?
Because judgment on the night is systematically biased toward continuing, everyone in the room has invested hours and has a plausible sounding reason to push fifteen more minutes ("it's probably just catching up"). A trigger with a specific measurable condition ("control total mismatch") and a specific time ("04:00") removes the decision from that biased moment and hands it to whoever wrote it down earlier, when they weren't tired and had no sunk cost.

Why run the rehearsal against production scale data rather than a representative sample, and why run it more than once?
Bottlenecks in cutover steps are usually volume driven, log replay catch up time, index rebuild time, network transfer time, and a small sample hides them because the bottleneck simply hasn't appeared yet at that scale. One rehearsal establishes that the mechanism works; it doesn't establish the timing, because a single run could be an unusually fast or slow outlier. Run it until timings stop moving between runs, that convergence is the actual signal that you've found the real bottleneck rather than measured noise.

Why lower DNS TTLs days ahead instead of hours ahead?
DNS resolvers and clients cache records for up to the TTL duration. If the TTL is still 24 hours when you flip, a meaningful fraction of traffic keeps resolving to the old endpoint for up to a day after cutover, which means your post flip verification window doesn't actually represent all your users, and "cutover" quietly becomes a multi day partial state instead of a clean, verifiable moment.

Why isn't go live the end of the migration for a wealth management application specifically?
Because daily traffic doesn't exercise every code path the app has, the systems that compute NAV at month end, generate the quarterly compliance report, or push a custodial file on the 15th run on their own calendar and touch data volumes, aggregations, and integration points that nightly traffic never does. Those code paths are still functionally unverified in production until they've actually executed there. Calling the migration complete before that first full cycle means shipping untested behavior into the one part of the system a regulated firm can least afford to have silently wrong.

Give one honest example of where "zero downtime cutover" is a real pattern, and one where claiming it would be dishonest.
Real: a stateless web/API tier behind a load balancer or Front Door, cutting over via weighted traffic shifting while both old and new can correctly serve independent, idempotent reads/writes, genuine blue green is achievable because there's no single authoritative write path being torn in two. Dishonest: a workload with one write of record for financial transactions (e.g., position updates) where old and new both being live simultaneously risks double processing or ordering violations that a regulator cares about, there, a real (even if short) exclusivity window exists, and the honest move is to minimize it with mechanisms like Log Replay Service or the MI link, not to claim it away.

Terms used.
Cutover, quiesce, control total, rollback trigger, see./dictionary.md
Log Replay Service (LRS), Managed Instance link (MI link), see./dictionary.md
DNS TTL, hypercare, go/no go, see./dictionary.md
Blue green deployment, strangler fig, see./dictionary.md

Going deeper.
L04 migrating the database.md, the LRS/MI link mechanics this lesson's "final sync" step relies on.
L07 strangler fig incremental.md, when cutover is one seam in a longer incremental program rather than a single big bang night.
L08 dual run and reconciliation.md, where the control total queries and tolerance list used in Step 5 come from; read this one first if you haven't.
L10 program level judgment.md, sequencing cutovers across a portfolio of applications rather than one at a time././release management/ index.md, runbook discipline, change windows, and rollback planning in the general (non migration) case././incident response/ index.md, the muscle memory a cutover borrows: comms cadence, named roles, decisions pre made under a clock././sre reliability engineering/ index.md, error budgets and hypercare monitoring thresholds for the post cutover window.


Part 14. Program Level Judgment.

Program level judgment.
Sequencing a portfolio is a different discipline from executing an application, and by the time you're doing it, the platform you migrate onto has to already exist.

Tier: Master
Lesson handle: L10 program level judgment

TL;DR.
Wave planning follows real dependency clusters (what actually talks to what, in production, today), not a spreadsheet sorted by app name, business unit, or "easy ones first."
The pilot is chosen for politics as much as technology: visible enough that a win registers, small enough that a stumble doesn't sink the program, and owned by someone who wants it to succeed.
Landing zones, platform landing zone (tenant wide) plus application landing zones (one per workload), management groups, subscription topology, policy guardrails, tagging, are a prerequisite, not a parallel workstream. Nothing lands cleanly on a platform that isn't ready.
The Cloud Adoption Framework's lifecycle, Strategy becomes Plan becomes Ready becomes Adopt becomes Govern becomes Secure becomes Manage, puts landing zones inside Ready, before a single workload moves.
The Well Architected Framework's five pillars (Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency) are a design review lens you apply to every wave, not a checklist you tick once.
Cost is an ongoing operational discipline with a named human owner, not a one time sizing exercise, and a stable, cheap, low change application is not a migration candidate just because it's old.
Your first two weeks on an inherited program are for finding where the plan is wrong, not for rewriting the plan.
The honest timeline conversation happens in month two, with evidence and options. In month nine it's an excuse.

Intuition.

Executing a single application migration is like moving one family out of one house: pack the boxes, book the truck, hand over the keys, done. Program level judgment is city planning. You're not moving a house, you're rezoning a neighborhood, and before anyone's furniture goes anywhere, the roads have to be paved, the utilities have to be trenched, the permits have to be pulled, and somebody has to decide which block moves first and why.

The reason this is a distinct skill, not just "the same thing but bigger," is that at portfolio scale the bottleneck stops being can we technically migrate this app and becomes in what order, on what shared foundation, and who do we have to convince along the way. An engineer who is excellent at cutovers can still sequence a portfolio badly, because sequencing is a political and dependency graph problem wearing a technical costume.

What's actually happening.

Wave planning from dependency clusters, not spreadsheet order.

Every migration program produces a spreadsheet: one row per application, columns for owner, criticality, target R, estimated effort. The instinct, especially under deadline pressure, is to sort that spreadsheet and start at the top. Sort by size and you front load the hardest apps before the team has practiced anything. Sort by business unit and you split apart three applications that share a database and a service account, and now two of your "independent" waves are secretly one wave wearing two name tags. Sort alphabetically and you've encoded no information at all.

The sequencing question is actually a graph problem: which applications share a database, a service account, a file share, a batch job, a message queue, or a network segment tight enough that migrating one without the other breaks something. This is exactly the dependency mapping work from discovery (see L02) surfacing again at a different altitude, the tool that showed you a port 1433 connection between two servers during discovery is the same signal that tells you those two servers belong in the same wave now, months later, when you're building the plan.

A wave should be a cluster of applications that can move together and be verified together, sized so that:
everything with a hard runtime dependency on everything else in the wave is in the wave (no wave should require "and this other app on the old side keeps working perfectly across the cutover boundary" as an assumption)
the wave is small enough that if it goes wrong, you can roll it back or firefight it without holding the whole program hostage
the wave has a plausible verification story, someone can look at it after cutover and say "yes, this is working" within a reasonable window, not "we'll know at month end close"

The failure mode of "spreadsheet sort order" isn't usually catastrophic on day one. It's slow bleed: wave 3 quietly depends on something in wave 7, nobody notices until wave 3 goes live and a batch job starts failing at 2 a.m. against a database that hasn't moved yet, and now you're doing emergency dependency archaeology mid cutover instead of during planning, which is the single most expensive time to discover a dependency.

Pilot selection: political judgment disguised as a technical decision.

The first wave is not chosen on technical merit alone. A good pilot satisfies three constraints simultaneously, and missing any one of them tends to sink either the pilot or the program:
Visible enough that a win registers. If you migrate the internal timesheet app first and it goes perfectly, nobody outside the team notices or cares, and the program gets zero credibility deposit for the next ask. The pilot needs a sponsor who will notice, and ideally a business outcome someone above the program can point to.
Small enough to survive being wrong. The pilot is where the team is learning the landing zone, the tooling, the runbook discipline, the org's actual change control process (as opposed to the one written down), all for the first time. It will have friction nobody predicted. If the pilot is also mission critical, that learning happens under maximum stress, in public, with the CFO watching.
Owned by someone who wants it to work. This is the one people skip and it's the one that determines outcome more than the other two combined. An application owner who was never consulted, who sees the migration as being done to them, will find every reason the plan is wrong, some legitimate, some defensive, and will not volunteer the undocumented workaround that would have saved the cutover. An owner who asked for this, who has skin in the outcome, will actively help you find the landmines before they detonate.

The payoff of a good pilot isn't just "we learned the tooling." It's political capital. A visible, credible early win is what buys the program room to be slower and more careful on wave two, and it's the evidence you'll cite in month two when you need to have the honest timeline conversation (below). Programs that skip the pilot and go straight to a "big bang" first wave are usually running on borrowed time that a deadline created, not a technical judgment that a pilot was unnecessary.

Landing zones: prerequisite, not parallel workstream.

This is the mistake that costs the most calendar time and is the hardest to walk back once made: treating the landing zone as one more workstream running alongside the application waves, instead of the foundation the waves stand on.

An Azure landing zone is not a single thing, it's an architecture made of two layers:
Platform landing zone, typically one per Microsoft Entra ID (formerly Azure Active Directory) tenant. This is the shared, foundational layer: management group hierarchy, identity, connectivity (hub networking, ExpressRoute or VPN termination), policy assignment, logging and monitoring backbone, and the guardrails every workload inherits whether it asks for them or not.
Application landing zones (sometimes called workload landing zones), many, one per workload or workload group. Each is a subscription (or set of subscriptions) that inherits the platform layer's guardrails and adds whatever is specific to that application: its own resource groups, its own network segment peered to the hub, its own RBAC scoped to its own team.

If your source material still uses "core" and "shared services", that's the older vocabulary. The current standard is platform landing zone / application landing zone, and using the old terms in front of a client architect is a small tell that your material is stale.

Underneath both layers sit three things that have to exist before wave one, not evolve organically during it:
Management group hierarchy and subscription topology, the tree that determines which policies apply where, and how billing, RBAC, and blast radius are contained. Getting this wrong early means restructuring it later with live workloads attached, which is its own miniature migration.
Policy guardrails, Azure Policy assignments that enforce (not suggest) things like "no public IP on this tier," "these regions only," "these SKUs only for cost control," "encryption at rest mandatory." Enforced from day one, policy is invisible infrastructure. Retrofitted after fifteen workloads have landed without it, it's a remediation project with its own backlog and its own political fights.
Tagging, cost center, application owner, environment, data classification, retirement date. This sounds administrative until month six, when someone asks "what's our Azure spend by business unit" or "which resources belong to the app we're retiring next quarter" and the honest answer is "we don't consistently know," because tagging was left as a best effort convention instead of enforced by policy at creation time.

The reason this is called a prerequisite and not a workstream: every application wave that lands before the platform landing zone is stable either lands into an unfinished foundation (and has to be touched again when the foundation changes underneath it) or forces the platform team to freeze the foundation prematurely to avoid breaking what's already landed. Both outcomes cost more total effort than sequencing it correctly, and both are avoidable simply by treating "the landing zone is ready" as a gate wave one has to pass, not a checkbox that gets ticked in parallel and forgotten.

Every application landing zone inherits the platform layer's guardrails, the platform has to be stable before wave one lands, not built alongside it.

The Cloud Adoption Framework lifecycle.

Microsoft's Cloud Adoption Framework (CAF) frames the whole program as a lifecycle, not a project plan:

Strategy becomes Plan becomes Ready becomes Adopt becomes Govern becomes Secure becomes Manage
Strategy, why are we doing this, what's the business justification (this is the honest driver conversation from L01: datacenter exit, licensing pressure, DR gap, not the polished version in the kickoff deck).
Plan, the inventory, the assessment, the 6 R's decisions per application (L02, L03), the wave sequencing this lesson is about.
Ready, this is where landing zones live. The platform has to be built and validated here, before Adopt starts moving workloads onto it.
Adopt, the actual migration and modernization execution: the application level and database level work covered in L04 through L09 cutover.md.
Govern, Secure, Manage, three lifecycle stages that run continuously once workloads have landed, not one time closeout tasks. Govern is policy and cost discipline sustained over time; Secure is the ongoing security posture; Manage is day two operations.

The reason to know this lifecycle by name and in order, beyond it being interview answerable, is that it's the shared vocabulary you'll use to have the landing zone as prerequisite argument with a program manager who wants to start Adopt before Ready is finished. "Landing zones are part of Ready, and Ready comes before Adopt" is a sentence a CAF literate sponsor will recognize and respect; "we're not ready yet" without that framing sounds like foot dragging.

The Well Architected Framework as a design review instrument.

The Well Architected Framework's five pillars, Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency, are not a form you fill out once at project kickoff and file away. Used well, they're the lens a senior engineer applies at every design review, every wave readiness check, every "should this app go PaaS or IaaS" argument.

In practice this looks like asking, for every non trivial decision in a wave: what does this do to reliability (does the target tier have the availability characteristics the app actually needs, not the ones the old on prem box happened to have by accident), to security (does the migrated shape actually reduce attack surface or just relocate it), to cost (is this decision going to be cheap in the demo and expensive at scale), to operational excellence (can the team actually run this day two, or does it require tribal knowledge that only exists in one person's head), and to performance efficiency (does the new topology account for the network latency the app never had to deal with when everything lived on the same rack, see the hybrid connectivity discussion in L06).

Treated as a checklist, WAF becomes theater, five checkboxes ticked at sign off, ignored the moment the deadline gets tight. Treated as a lens, it's the set of five questions you ask out loud in every design conversation, which is a cheap habit that catches expensive mistakes before they're poured in concrete.

One adjacent note worth a single sentence, no more: Microsoft has published an Azure AI Landing Zone pattern, explicitly built on top of CAF and WAF, for organizations standing up AI workloads. If a portfolio includes AI initiatives, it's worth knowing this pattern exists; it is not a different framework, it's the same two frameworks applied to a specific workload class.

Cost as an ongoing discipline, not a sizing exercise.

The most common cost failure in a migration program isn't a bad estimate, it's treating cost as something you calculate once, during the business case, and then stop looking at. Cloud spend is metered and elastic in ways on prem capacity never was; a VM left running, an over provisioned SKU, a dev/test environment nobody spun down on a Friday, all show up on next month's bill in a way a fixed datacenter lease never did. This is exactly the "lift and shift now, optimize later" trap named in L01: the "later" optimization pass needs its own budget and its own named owner, or it never happens and the org quietly concludes "cloud is expensive" while actually running datacenter shaped architecture at metered prices.

Program level judgment means insisting, as part of the Govern stage, that:
someone is named as the cost owner for the estate, with actual authority to flag and remediate, not just a dashboard subscription
reserved capacity and hybrid licensing arrangements (Azure Hybrid Benefit style constructs) are evaluated as part of the ongoing discipline, described here only qualitatively, because the specific terms, eligibility, and pricing mechanics change and any specific numbers written into a study guide will be stale before the guide is read
tagging (from the landing zone work above) is enforced well enough that a cost by application or cost by business unit report is actually possible, because an ownerless, untagged estate cannot be optimized, it can only be complained about

This companion topic is covered in depth in the cloud cost finops guide; the point here is narrower: cost discipline has to be designed into the program from Ready onward, with a name attached, or it doesn't happen.

When NOT to modernize.

Age is not a business case. A stable, cheap, rarely touched application that has run without incident for a decade is not automatically a migration candidate just because it's old, and a program that treats "it's old" as sufficient justification burns budget and political capital on work that produces no return.

The honest question is the same one from the 6 R's decision in L03: what is this application's remaining useful life, its rate of change, its coupling to things that are moving, and its actual risk exposure sitting where it is? An app that's old, isolated, cheap to run, rarely changed, and not blocking a datacenter exit or a licensing deadline is a legitimate Retain, possibly forever, possibly until it naturally reaches end of life. The instinct to modernize everything because modernizing feels like progress is exactly the "we are modernizing" failure mode from L03: it feels productive and produces a portfolio of half finished rewrites instead of a migrated, working estate.

The program level version of this judgment is knowing which applications to actively exclude from every wave plan, and being able to defend that exclusion to a sponsor who assumes "old" and "in scope" are synonyms.

Your first two weeks on an inherited program.

Most engineers doing this work are not building the program from zero, they're walked into a program mid flight, handed an existing plan, a wave schedule already sold to leadership, and an assumption that they'll execute it. The temptation, especially for a strong senior engineer, is to spot the plan's flaws immediately and start rewriting it. Resist that for the first two weeks.

The useful work in weeks one and two is finding the applications the plan is wrong about, not rewriting the plan wholesale. Concretely:
Which applications in the existing wave assignments have dependencies the plan doesn't account for? (Pull the dependency data again yourself; don't trust the spreadsheet's dependency column, verify it against actual network flows and interviews, same as L02.)
Which application owners were never actually consulted, and are quietly planning to resist or slow walk?
Which "simple rehost" candidates are hiding a WebForms front end, a WCF service, or a linked server dependency that makes them a different R entirely?
Which wave has a hard external deadline (a lease expiry, a vendor contract lapse) driving it, versus one that was sequenced for a real technical reason?

This diagnostic pass produces a short, specific list: "these six applications are misclassified, these three waves have a hidden dependency across them, this application owner needs to be brought in before wave three." That list is credible precisely because it's narrow and evidence based, it demonstrates you understand the existing plan well enough to find its actual holes, rather than announcing on day three that everything needs to be redone your way. A wholesale plan rewrite delivered before you've earned trust reads as arrogance even when it's technically correct; a short list of specific, verified corrections reads as competence and gets you invited into the next planning conversation as a peer.

The honest timeline conversation: month two, not month nine.

Every migration program eventually runs into the gap between the schedule that was sold to leadership and the schedule the actual dependency graph and pilot results support. The judgment call is when you surface that gap.

Month two is early enough that the conversation is still useful: you have pilot data, you have real wave dependency information, and you have enough runway left to actually change course. Delivered in month two, with evidence (the pilot's actual timings, the dependency clusters that don't match the original wave boundaries, the applications the plan was wrong about), options (compress scope, add resourcing, extend the date, re sequence which waves happen first), and a recommendation, this conversation is leadership. It's exactly the kind of judgment a wealth management sponsor is paying a senior consultant for: not perfect prediction, but early, evidenced, actionable honesty.

Month nine, the same conversation, even if it's factually identical, reads as an excuse. The runway to change course is gone, the deadline is imminent, and "we should have told you this seven months ago" is the subtext whether anyone says it aloud. The information didn't get worse between month two and month nine in most cases; it just went unspoken until the cost of speaking it became unavoidable.

The discipline here is procedural, not just moral: build a checkpoint into the program plan, after the pilot, after the first real wave, where the team explicitly asks "does the sold timeline still hold, given what we now know," and answers it out loud to the sponsor whether the answer is comfortable or not. Waiting to be asked is how month nine happens.

The workflow (copy this).
Confirm the platform landing zone is stable before scheduling wave one. Verify management group hierarchy, subscription topology, policy assignments, and tagging enforcement are in place and tested, not "in progress in parallel."
Rebuild the dependency graph from real data, not the inherited spreadsheet's dependency column. Cross check network flow data, service account usage, and application owner interviews.
Cluster applications into waves by dependency, not convenience. Anything with a hard runtime coupling goes in the same wave. Size waves so a rollback is survivable.
Select the pilot deliberately, scoring candidates against all three constraints, visibility, survivability, willing ownership, not just technical simplicity.
Run the pilot, harvest the political win, and use it explicitly to buy patience and budget for the waves that follow.
Apply the WAF five pillars as a running design review lens at every wave readiness checkpoint, not as a one time signoff document.
Name a cost owner and a review cadence before the first wave lands, not after the first surprising invoice.
Explicitly exclude stable, cheap, low change applications from the modernization backlog, and be ready to defend each exclusion.
On an inherited program, spend the first two weeks finding what the plan gets wrong, produce a short, specific, evidence backed list, not a rewritten plan.
Build an explicit month two (and every wave) checkpoint to ask "does the sold timeline still hold" and answer it to the sponsor before they have to ask.

Produce the artifact.

A one page wave sequencing and readiness sheet, the artifact you'd actually bring into a program steering meeting. Build it as a table plus a short landing zone gate.

Part A, Landing zone readiness gate (must be green before Wave 1 is scheduled):

Part B, Wave plan:

Part C, WAF pass, one line per pillar, applied per wave:

Part D, Exclusion list (apps explicitly kept out of scope, and why):

This sheet is the thing that turns "we have a plan" into "we can defend this plan in the room," and it's reusable at every wave gate, not just wave one.

Pitfalls.
Sequencing by spreadsheet sort order. The tell: waves are named after business units or alphabetical groupings rather than dependency clusters, and nobody can explain why wave 4 comes before wave 5 except "that's the order it was in the sheet."
Choosing the pilot on technical ease alone. The tell: the pilot app has no real sponsor and nobody outside the immediate team will notice or care if it works, the "win" produces no political capital because nobody was watching.
Treating the landing zone as a parallel workstream. The tell: application waves are scheduled against a "landing zone: in progress" status, and the first wave lands into a platform that's still having its policy assignments argued over.
Using stale "core/shared services" vocabulary in front of a client architect. The tell: a client architect gently corrects the terminology, and the correction costs you credibility you didn't need to spend.
Running WAF as a one time signoff document. The tell: the WAF review lives in a slide from kickoff month and nobody has opened it since; decisions in month six are made without anyone asking the five questions out loud.
No named cost owner. The tell: a monthly spend spike gets discovered by finance before it gets discovered by engineering, and the response is a one time cleanup rather than a standing process.
Modernizing by age instead of by case. The tell: an application is on the roadmap with "it's old" as the only justification in the ticket, and nobody can name the business driver.
Rewriting the inherited plan wholesale in week one. The tell: you walk into week three having proposed a new wave structure before anyone on the existing team trusts your read of the dependency graph, and the room stops listening.
Delivering the honest timeline conversation late. The tell: the conversation happens for the first time in the same meeting where the deadline is announced as at risk, instead of weeks or months earlier when there was still room to act on it.

Common misconception.
"If the technical migration for each application is sound, the program will succeed."

The technical soundness of each individual application migration is necessary and nowhere near sufficient. Programs fail from bad sequencing (waves that ignore real dependencies), bad foundations (landing zones treated as parallel rather than prerequisite), bad politics (a pilot nobody was watching, or one whose owner didn't want it to work), and bad communication discipline (the honest timeline conversation delivered too late to matter). A portfolio of perfectly executed individual migrations, sequenced badly onto an unready platform, still produces a failed program.
"Landing zones are infrastructure setup, get to them when there's time between application waves."

Landing zones are not "setup," they're the foundation every application landing zone inherits. An application that lands before the platform layer's policy, network, and identity model are stable will need to be touched again when that layer changes, which is strictly more total work than sequencing the platform first.
"Modernization is inherently good, so old applications should be modernized."

Age is not a business case. A stable, cheap, low change application is often the correct Retain, see L03, and treating "old" as sufficient justification for inclusion in a modernization program burns budget and credibility on work with no return.

Check yourself.

Why does sequencing a program by dependency clusters beat sequencing it by spreadsheet sort order (alphabetical, by business unit, by size)?
Dependency clusters reflect what actually breaks if split apart, shared databases, service accounts, file shares, batch jobs, network segments. Sorting by any other criterion risks splitting a tightly coupled set of applications across separate waves, so that when an earlier wave moves, a dependency in a later, unmoved wave breaks, usually discovered mid cutover, the most expensive possible time.

Name the three constraints a good pilot has to satisfy simultaneously, and what happens if you drop each one.
Visible enough to matter (drop it: a technically perfect pilot produces no political capital because nobody was watching); small enough to survive (drop it: a pilot failure under maximum stakes damages the whole program's credibility); owned by someone who wants it to work (drop it: an unwilling owner hides the workarounds and landmines that would have surfaced during a cooperative pilot).

Where do landing zones sit in the CAF lifecycle, and why does that placement matter for scheduling?
Landing zones live inside the Ready stage, which comes before Adopt (the actual migration execution). That ordering means the platform landing zone should be stable before any application wave is scheduled, treating it as a parallel workstream instead of a Ready stage prerequisite is the scheduling mistake that costs the most rework.

What's the difference between using the Well Architected Framework as a "design review instrument" versus as a "checklist," and why does the distinction matter in practice?
As a checklist, the five pillars get ticked once at kickoff and filed away, decisions made months later never get re examined against them. As a design review instrument, the five questions (reliability, security, cost, operational excellence, performance efficiency) get asked out loud at every wave readiness checkpoint, catching mistakes before they're built rather than after.

Why is "it's old" not sufficient justification to put an application on the modernization roadmap?
Age alone says nothing about remaining useful life, rate of change, coupling to things that are actually moving, or real risk exposure. A stable, cheap, rarely touched old application is often a legitimate Retain. Modernizing by age instead of by case burns program budget and political capital for no return, and is the same instinct behind the "we are modernizing" failure mode where four apps get rewritten and none get migrated.

What should you actually produce in your first two weeks on an inherited migration program, and what should you avoid producing?
Produce a short, specific, evidence backed list of where the existing plan is wrong, misclassified applications, hidden dependencies across wave boundaries, unconsulted owners, deadlines that don't map to technical reality. Avoid producing a wholesale rewrite of the plan before you've earned the team's trust; that reads as arrogance even when it's technically correct and gets you excluded from, rather than invited into, the next planning conversation.

Terms used.
Landing zone (platform / application), see./dictionary.md
Management group, see./dictionary.md
Cloud Adoption Framework (CAF), see./dictionary.md
Well Architected Framework (WAF), see./dictionary.md
Microsoft Entra ID, see./dictionary.md
Policy guardrail, see./dictionary.md
Wave (migration wave), see./dictionary.md
6 R's, see./dictionary.md

Going deeper.
L01 why migrate what goes wrong.md, the real drivers behind a program, and why "lift and shift now, optimize later" stalls without a funded optimization budget.
L02 discovery and assessment.md, the dependency mapping work that wave planning reuses at a different altitude.
L03 six rs real decision.md, the per application decision that Retain and "when not to modernize" both draw on.
L07 strangler fig incremental.md, early wins funding the rest of a program, at the application level rather than the portfolio level.
L09 cutover.md, the execution discipline each wave's cutover ultimately depends on././estimation/ index.md, estimating wave effort and defending timeline conversations with evidence././engineering communication/ index.md, delivering the month two honest timeline conversation well././cloud cost finops/ index.md, cost as an ongoing discipline, in depth././processes/ index.md, program level process design beyond this single lesson.


Part 15. Debug.

Debug: when the migration goes wrong.

This is the field manual for the moment things stop going to plan, during cutover, and in the ugly week after. Everything upstream of this file is the plan. This file is what you do when the plan meets a live system at 2am.

One framing to hold onto: a migration bug is rarely a code bug. It is a hidden assumption that on prem infrastructure was quietly absorbing, a Kerberos ticket, a 0.2ms round trip, a collation, a scheduled job nobody wrote down. The cloud didn't break your application. It stopped hiding what was already fragile about it.

Failure taxonomy.

Each class below has a signature, the shape of the symptom that tells you which of these you're looking at before you've done any real diagnosis.

Connectivity / DNS / private endpoint failures
Signature: the app worked in the last environment and now times out or gets "server not found," but only from some callers. A Private Endpoint puts a private IP in your VNet, but the public DNS zone for that resource still resolves publicly unless you've wired a Private DNS Zone (or conditional forwarder) into the resolution path. Classic version: the app resolves correctly from a VM inside the VNet, and fails from a developer's laptop, from an on prem box, or from an Azure DevOps hosted agent, because each of those has a different resolution path to the same name.

Authentication that worked on prem and doesn't in the cloud
Signature: "Login failed for user," "Access is denied," or a 401 that never happened before, appearing right after cutover with no code change. Windows Integrated Authentication (Kerberos) depends on the app server and the resource being domain joined to the same (or trusting) Active Directory forest, with a Service Principal Name registered correctly. Move the app to PaaS, App Service, Azure SQL, and there is no domain to join. Managed identities and Entra ID replace the mechanism, but every downstream call that used to ride on the Windows token now needs an explicit grant: SQL needs a contained database user mapped to the identity, storage needs an RBAC role assignment, a queue needs its own grant. Miss one and that one call fails while everything else works, which makes it look like a narrower bug than it is.

Performance regression after migration
Signature: functionally correct, measurably slower, and slower in a way that doesn't match intuition ("we moved to bigger hardware, why is it worse"). Root causes cluster into: a different storage IO profile (on prem SAN with a big battery backed write cache vs. Azure managed disk IOPS/throughput ceilings), noisy neighbors on shared compute tiers, query plans that regressed because statistics didn't travel with the data, missing indexes that existed on prem and were dropped in a "clean" schema migration, and a DTU or vCore ceiling that the on prem box never had, on prem, a bad query burned CPU nobody billed for; in Azure DTUs/vCores, the same query throttles.

Data drift between source and target
Signature: reconciliation totals that were clean at cutover start drifting apart during a parallel run or dual write window. Usually a write landed on one side and not the other, or landed in a different order. This is why dual write is a genuinely hard pattern (see ), the fix is detection and a reconciliation cadence, not "just be more careful."

Encoding and collation mismatches
Signature: strings that look identical in a text editor fail an equality comparison, sort in a different order, or a JOIN that matched on prem returns zero rows in the target. SQL collation controls both. SQL Latin1 General CP1 CI AS vs Latin1 General 100 CI AS SC UTF8 (or any two different collations) will not implicitly compare across databases without an explicit COLLATE clause, and Azure SQL's default collation is not guaranteed to match a decade old on prem instance's server collation.

Time zone and DST assumptions
Signature: a batch job that ran at a certain wall clock hour on prem now runs at the wrong hour, or a timestamp comparison is off by exactly one or five hours. On prem Windows servers are usually set to the local business time zone; Azure resources default to UTC unless explicitly configured. Anything storing DATETIME instead of DATETIMEOFFSET, or comparing GETDATE across a mixed on prem/cloud topology, is exposed the moment one side changes zone.

Hardcoded paths / hostnames / IPs
Signature: a FileNotFoundException pointing at a UNC path, or a connection string with a literal IP address that no longer routes anywhere. Every, every SSIS package with a server name baked into a connection manager, every appsettings value that says is a landmine that detonates exactly once, at the worst time, because it never needed to change before.

Certificate and TLS version failures
Signature: or a handshake failure that didn't happen yesterday. Two common causes: an on prem app pinned to TLS 1.0/1.1 meeting an Azure service that now requires TLS 1.2+ (Azure retired 1.0/1.1 support broadly), or a certificate chain that resolved fine when an internal root CA was trusted domain wide and doesn't get trusted the same way from a PaaS sandbox.

Batch jobs that no longer fit the window
Signature: a nightly job that used to finish in 90 minutes now runs long enough to still be running when the business day starts, or gets killed by a maintenance window it never used to collide with. Usually a combination of a smaller compute/IO tier than the on prem box had, and a network hop (hybrid link) that didn't exist before, multiplied over however many rows the job processes.

Licensing and quota blocks
Signature: a deployment or scale out that simply refuses, a quota error, a SKU that isn't available in the target region, or a feature gated behind a tier the resource wasn't provisioned at. Not a bug in your code at all, but it presents exactly like one to whoever is watching a failed deployment.

An integration nobody knew existed
Signature: everything passes UAT, cutover goes clean, and three days (or three weeks) later a partner system, a report, or a scheduled task somewhere else entirely stops working, because it was pointed at the old host, the old file share, or the old database, and nobody who built the migration plan knew it existed. This is the single most common "we missed something" story in migration work, and the reason spends so much energy on dependency mapping's blind spots.

Triage sequence.

Live cutover triage is not ordinary debugging. Two things are running that don't run on a normal Tuesday: a clock (the change window) and a pre committed rollback trigger (see ). Your first ten minutes are about protecting the decision, not finding root cause.

The first ten minutes of a live cutover: protect the decision before you protect your curiosity.

In order:
Check the clock against the rollback trigger before anything else. If the symptom could plausibly blow the trigger condition ("control totals reconcile by 04:00"), tell the go/no go owner it exists now, while you still have time to be wrong about severity. Don't spend twenty minutes confirming it's real first, that's twenty minutes the owner didn't have to react.
Scope it. One user, one record, one feature, or everyone? A single user auth failure and an all users 500 are different incidents with different owners even if they look similar in a log.
Rule out the boring things, in this order, because they're the most common: Is the service actually running? Did a cert expire at midnight (a startlingly common coincidence with cutover weekends)? Is a firewall rule that was "supposed to be in the change" actually applied? Is DNS resolving to the address you think it is, from the caller's vantage point, not yours?
If not resolved in ten minutes, move to localization (next section) rather than continuing to guess.
Re check step 1 continuously. The clock doesn't pause while you debug.

The discipline here is the same discipline teaches for the rollback decision itself: the trigger is an observable condition plus a clock, decided in advance, not a judgment call made by whoever's awake at the time.

Localization and bisection.

Once you're past the first ten minutes, the question is: is it the app, the network, the database, or the data? Migrations introduce failure at every one of those layers simultaneously, which is exactly why a bug that "looks like the app" so often isn't.

A workable bisection, cheapest checks first:
Isolate the database. Run the failing query directly in SSMS or sqlcmd against the target, with the same parameters the app would use. If it fails there too, it's data or database, not app. If it succeeds, the app is doing something different than you think (wrong connection string, wrong identity, wrong query entirely).
Isolate the network. From the app's actual compute (not your laptop), can you reach the database's actual endpoint on the actual port? from an App Service Kudu console or a jump box in the same VNet tells you in seconds whether this is routing/firewall/DNS or something above the transport layer.
Isolate the identity. Strip auth out of the equation: can a known good account do the same operation? If a service account works but the app's managed identity doesn't, you have a grant that's missing, go check every downstream permission in 's list, not just the first one you find.
Isolate the data. Does the failure happen for one row, one table, all rows? A single row failure smells like drift or a type truncation problem from migration; an all rows failure smells like schema, collation, or a query plan regression.

The packet path exercise from is the same exercise here, run backwards from the failure: name every hop the failing request actually took, app, network boundary, name resolution step, firewall, database, and check each one, rather than assuming it's the layer you're most comfortable debugging.

The hard bugs.

These are the ones that eat days, not minutes, because the symptom looks like something else.

A query plan regressed because statistics didn't come across. Migrating a database via backup/restore or dbatools/DMS style copy does not always carry a warm, representative statistics histogram, sometimes you get default sampling, sometimes stale stats from a different data volume. The query that was fast on prem for years chooses a different plan on the target and is suddenly slow, with no code change anywhere. Confirm with sys.dm db stats properties and compare modification counter/last updated against the app's real workload; fix with (or sp updatestats) run explicitly post migration, not assumed.

A collation mismatch that only shows up on comparison. Data looks right, displays right, and then a JOIN or a returns nothing, or a unique constraint that should collide doesn't. Nobody notices until two systems compare data, which is exactly the moment reconciliation is trying to prove correctness, so this bug loves to hide inside your own verification step. Check with on both sides before you trust any cross database comparison.

An app that works fine until the first month end job. Everything's green through UAT, through go live, through two normal weeks, and then the batch process that only runs on the last business day of the month fails, because nobody tested it, because it wasn't due to run during the test window. This is the entire reason insists the migration isn't done until the first full cycle of every batch process has run clean. Build the list of "things that only happen on a schedule longer than your test window" during discovery, not after the failure.

A private endpoint resolving publicly. The Private Endpoint exists, the NIC has a private IP, the resource shows "private endpoint connection: approved", and the app still resolves to the public IP, because the Private DNS Zone was never linked to the VNet, or a split horizon DNS forwarder is only correctly configured from Azure and not from the on prem network the app is calling from during the hybrid period. nslookup from the actual caller, not from a jump box that happens to have the zone linked, or you'll "confirm" a fix that only works from your test machine.

An integration partner still pointed at the old host. The migration plan accounted for every system you control. It did not account for the vendor's SFTP job that drops a file to a hostname hardcoded in a config file on their side, that they haven't touched since 2019, that nobody on your discovery interviews thought to ask about because it's "their" integration. The fix isn't technical, it's a checklist item during discovery  and a comms task before cutover, not something you can grep your way out of after the fact.

Silent truncation on a type change. A schema "cleanup" during migration changes to, or to, because it looked like dead weight, and every value that exceeded the new bound got silently truncated or rounded on insert, with no error, because wasn't on or the client driver swallowed it. This one is the most dangerous item on this list in a wealth management context, because a truncated position value or a rounded market value is a compliance problem, not just a bug, and it will not throw. It has to be caught by reconciliation, not by testing.

False trails.

What looks like the cause, and usually isn't:
"It's the cloud." No specific mechanism named, just a vibe that things are slower or flakier since the move. This is almost never actionable and almost always means nobody has actually isolated app vs. network vs. database vs. data yet. Push past it, "the cloud" doesn't do anything; a specific NSG rule, a specific tier ceiling, or a specific query plan does.
"It's the network." The reflex explanation for anything intermittent, especially during the hybrid period when there genuinely is a new network boundary in the path. Sometimes true. But check it, a tracert/ from the real caller, before you let it become the default answer that stops anyone from looking at the query, the identity, or the data.
Blaming the tool that did the migration. DMS, the backup/restore, the SSMS migration component, these move data faithfully far more often than they corrupt it. A discrepancy found post migration is usually pre existing dirty data that reconciliation is now surfacing for the first time, or a config difference (collation, statistics, timeout, isolation level) between source and target defaults, not the migration tool inventing wrong data.
A code change that shipped in the same window. Migrations often get bundled with "while we're in there" fixes. When something breaks, the instinct is to blame the environment; check whether a code change rode along in the same deployment before you spend a day chasing an infrastructure ghost.

Reconciliation and proving correctness.

In a regulated wealth management engagement, this section is not optional diagnostics, it is very often the actual deliverable of the migration. "We moved the data" is a claim; a reconciliation pack that proves source equals target is evidence.

Three levels, cheapest to most meaningful:

Row counts, the floor, not the proof. Catches gross failures (a table that didn't copy, a filtered load that dropped rows) and nothing subtler.

Per table checksums, catches value level drift that row counts miss (truncation, encoding, collation driven corruption of a comparison, off by one type conversion).

Business control totals, the level that actually matters to the business owner, because it's expressed in the business's own vocabulary rather than row plumbing.

The discipline that makes any of this trustworthy: define tolerance before you run the comparison, not after. Some differences are expected and fine, a new identity seed range on the target, a timestamp that shifted because of collection time vs. write time, a float that formats with one more decimal place. Write that expected difference list down and get the business owner to sign off on it before the first comparison runs. A tolerance defined after looking at the numbers is not a tolerance, it's a rationalization for whatever the numbers happened to be, and it is the single easiest way to talk yourself into an undetected migration failure. See for the full discipline, including running this on a schedule rather than once.

When to roll back.

The rollback trigger is defined before cutover starts: an observable condition, plus a clock. "If the control total reconciliation in the previous section does not match within tolerance by 04:00, we roll back." Not "if it feels bad." Not "if the DBA is worried." A specific number, compared against a specific total, checked against a specific wall clock time, decided by a specific named owner, all agreed in the go/no go meeting, before anyone is tired.

Why teams blow past their own trigger anyway:
Sunk cost brain. At 4am, four hours into a six hour window, "we're so close" feels true even when the data says otherwise. The whole point of writing the trigger down in advance is that 4am you doesn't get a vote on whether the trigger was reasonable.
The rollback plan was never actually rehearsed. If restoring the source, re pointing DNS, and reopening on prem access is a document nobody has run, rolling back feels riskier than pushing forward into the unknown, even when it's objectively the safer path. Rehearse it. and both insist backups be restored, with a measured restore time, not just taken.
No named owner, or the named owner isn't in the room. If the trigger fires and the person authorized to call it is asleep or off a call, the default becomes "keep going," which is exactly backwards. The go/no go meeting exists to pin this down before it matters.
Diffuse responsibility. If five people could call the rollback, none of them will, because each assumes someone else has a better view of the situation. One named owner, decided in advance, closes that gap.

The failure mode to fear most is not the rollback itself, it's the migration that should have rolled back and didn't, discovered weeks later when a discrepancy surfaces at quarter end after the source system has already been decommissioned and there's nothing left to compare against.

After the cutover.

The migration is not done at go live. It's done after the first full cycle of every batch process, daily, weekly, monthly, quarterly, annual, has run clean on the new system. That's the honest definition, not the celebratory one.

The bugs that show up in this window have a specific shape: they're the ones that only fire on a schedule longer than whatever window the project tested in. The nightly job that ran fine for two weeks and then failed on month end. The quarterly compliance report that pulls from a source the migration plan didn't know fed it (see 's undocumented nightly job example). The integration that only runs on the 15th of the month, discovered when it silently fails on the 15th and nobody notices until someone asks where a file went.

Practically: keep the reconciliation cadence running (not a one time check) through at least one full cycle of the slowest batch process in the estate, keep the old environment available (read only, if licensing allows) until that cycle has run clean, and keep whoever ran the cutover on call through it, not the person who inherits the ticket queue afterward, the person who actually knows what "normal" looked like on the old system.

Composure through this stretch is a technical skill in its own right. The goal of a good migration is for the weeks after go live to be boring. Boring is the deliverable.

See also.
(./zero downtime operations/ index.md), cutover and rollback patterns in the broader zero downtime context
(./incident response/ index.md), triage discipline and severity/escalation structure this section borrows from
(./sre reliability engineering/ index.md), the operational excellence lens on the "after the cutover" stretch
(./test data management/ index.md), building the production like data that makes rehearsal and reconciliation meaningful
(./database migrations schema evolution/ index.md), schema change discipline that prevents the silent truncation class of bug
(./privacy compliance law/ index.md), why the reconciliation pack is a compliance artifact, not just an engineering one
(./lessons/L08 dual run and reconciliation.md), the full reconciliation discipline this file's queries are drawn from
(./lessons/L09 cutover.md), the runbook, the rollback trigger, and the go/no go meeting this file assumes


Part 16. Tools.

Tools.

A migration engagement runs on maybe a dozen tools, and none of them is the hard part. The hard part is the org chart, the undocumented nightly job, and the sponsor who set the deadline before discovery finished. But you do need to know which tool answers which question, and, this is the part that trips people up in 2026, which tools quietly died in the last eighteen months, because a good chunk of the internet's tutorials still point at a corpse. This file is the instrument panel: what's on the bench, what it's for, and where its blind spots are.

Toolbox at a glance.

The core tools, deeply.

Azure Migrate.

The umbrella discovery assessment migration hub in the Azure portal. You deploy an appliance (a VM, usually) into the source environment, VMware, Hyper V, physical, or even AWS/GCP, and it talks to the hosts, pulls inventory, and streams performance history back to Azure. From that history it builds right sizing recommendations (don't just lift and shift a box provisioned for a 2015 load pattern onto matching 2026 hardware) and a cost projection. It also runs readiness assessments, will this VM's OS and config even boot as is on Azure, and, when you're ready, the Migration and modernization tool actually replicates and cuts over the servers, agent based or agentless.

Two capabilities worth knowing exist, both newer: Azure Files assessments for planning SMB/NFS share migrations, and an import based SAP system discovery (public preview) for estates with SAP in the mix. Neither is likely to be your main event on a.NET/SQL engagement, but both show up in bigger estates and it's worth knowing Azure Migrate is where they live now rather than a separate tool.

Note for anyone whose mental model is a few years stale: Movere, the separate discovery/analytics acquisition, was retired March 1, 2024. If a colleague or an old deck mentions Movere, it's Azure Migrate now, full stop, nothing to reconcile.

Power move: run discovery for at least a full month before you trust the performance based right sizing. A two week window that happens to skip month end processing will under provision the target and you will not find out until the first quarter end job falls over.

Blind spot: the appliance sees network flows, not intent. It will show you a TCP connection on port 1433 and nothing about what that connection is for. That connection might be the primary application traffic, or it might be a linked server that only lights up once a quarter for a compliance rollup, and Azure Migrate cannot tell you which. Dependency mapping is a floor, not a ceiling; you still have to go ask the person who wrote the query.

SSMS's migration component (successor to DMA).

The Data Migration Assistant, the old standalone desktop tool everyone's mental model still defaults to, was retired July 16, 2025. It's not downloadable anymore. Its job, assess a SQL Server instance for compatibility issues against a target (deprecated features, breaking changes, blocking issues), now lives inside SQL Server Management Studio as a built in migration/assessment component. If your instinct is "let me go grab DMA," redirect: open SSMS, and look for the migration assessment workflow there instead.

This matters more than it sounds like it should, because a meaningful fraction of blog posts, StackOverflow answers, and even internal runbooks written before mid 2025 will send you looking for a tool that no longer exists. Flag it early with anyone else on the engagement who's working from older material.

Power move: run the SSMS assessment against production representative databases, not a stale dev copy, compatibility issues (deprecated syntax, unsupported CLR assemblies, cross database query patterns) often only show up in the paths real users actually exercise.

Blind spot: an assessment tells you what will break, not what will run slowly or differently under a new engine's resource governance (DTU/vCore limits, tempdb contention patterns). Compatibility and performance are different questions; the tool answers the first one.

Azure Database Migration Service (DMS), the backend, still the standard.

DMS is the service Microsoft is consolidating everything toward for actually moving schema and data into Azure SQL Database, Managed Instance, or SQL Server on an Azure VM. Think of SSMS as where you assess and plan, and DMS as the engine that does the moving, online or offline, depending on downtime tolerance. The current portal experience for DMS increasingly leans on Azure Data Factory with a Self Hosted Integration Runtime (SHIR) for the schema plus data workflow, which is a meaningful shift if your mental model is "DMS is its own standalone wizard", it's now more of an orchestrated pipeline under the hood.

The other tool retirement to burn into memory here: Azure Data Studio itself retired February 28, 2026, and its Azure SQL Migration extension went down with it. If a guide (including, frankly, some older drafts of guides like this one) tells you to fire up Azure Data Studio and install the migration extension, that path is gone. The consolidated recommendation is SSMS for assessment/migration tooling, DMS as the moving engine, and VS Code with the MSSQL extension for the query/dev work ADS used to cover, schema compare, IntelliSense, Git/CI integration, some Copilot assisted features now live there.

Power move: for the classic SQL Server becomes Managed Instance migration, treat DMS/SHIR as the batch data mover for the initial seed, then hand off to LRS or MI Link (below) for the low downtime tail, don't try to make DMS alone do the near zero downtime cutover job it wasn't built for.

Blind spot: SHIR based pipelines need a machine (or VM) with network line of sight to the source that stays up and healthy for the migration's duration. A flaky SHIR host mid migration is a surprisingly common and surprisingly boring way to lose a weekend.

Log Replay Service and the MI Link, low downtime cutover to Managed Instance.

These are two distinct current mechanisms, not old vs new, pick based on tier and tolerance.

Log Replay Service (LRS): the source stays fully online, read/write, while LRS continuously replays the transaction log against the target Managed Instance. When you're ready, you stop the source, let the last log segment replay, and cut over, typically under five minutes of actual downtime. It works across MI service tiers and is the sane default for most SQL Server becomes MI migrations.

MI Link: built on distributed Always On availability group technology (introduced March 2022, matured since), giving near real time replication rather than log replay then cutover. It is the only path to a true online migration for the Business Critical tier, and it generally gives a shorter, more predictable cutover window than LRS. The tradeoff is more setup complexity, you're standing up a distributed AG, not just pointing a replay service at a target.

Microsoft publishes a direct comparison of the two; the honest framing for a study guide (and for a client conversation) is "two tools, pick based on tier and cutover tolerance," not "the old way and the new way."

Power move: rehearse the cutover step, the actual "stop source, drain final log, cut" sequence, against a copy at least once before the real event, timed with a stopwatch. The five minutes or less number is a target, not a guarantee, and the only way to know your actual number is to have measured it.

Blind spot: both mechanisms replicate the database. Neither one replicates the SQL Agent jobs, linked server definitions, or server level logins that live outside the user database, those are a separate, easy to forget checklist item, and "the data's over, we're done" is exactly the kind of premature declaration that produces a broken quarter end job three weeks later.

The.NET Upgrade Assistant and the Copilot app modernization agent.

For years, "run the.NET Upgrade Assistant" was the answer to "how do I move a.NET Framework project forward." That's changing. The free, standalone Upgrade Assistant (CLI and VS extension) is being deprecated and de emphasized, in Visual Studio 2026 it's still technically re enablable in options, but it's disabled by default, which is a strong signal about where Microsoft's investment is going.

The replacement is the GitHub Copilot app modernization agent, bundled with VS 2026 / VS 2022 17.14.16+. It analyzes the project, produces a step by step upgrade plan, and applies (and can commit) automated fixes, genuinely more capable than the old Assistant's mechanical package and csproj transforms. The catch, and it's a real one worth surfacing to whoever owns the budget: it's gated behind paid Copilot SKUs (Pro/Pro+/Business/Enterprise). The old tool was free; the new one is a line item. This has been a legitimate community grievance, not a footnote, plan for it in the proposal, don't discover it mid engagement.

Both tools handle the mechanical stuff well: packages.config becomes PackageReference, converting to SDK style, web.config settings becomes IConfiguration, running analyzers that flag API incompatibilities. Neither tool, old or new, makes the following go away, these need a rewrite, not a shim:
WCF (server side), not supported on modern.NET. Bridge with CoreWCF (community maintained, explicitly a stopgap) or rewrite to gRPC / ASP.NET Core Web API / minimal APIs.
WebForms, no equivalent exists on modern.NET. This is a front end rewrite to Razor Pages, Blazor, or MVC, not a porting exercise.
AppDomains, AssemblyLoadContext covers isolation/unload scenarios but not the full AppDomain security/remoting model.NET Remoting, no replacement path. Retire it and rebuild on gRPC or HTTP APIs.
System.Drawing.Common, Windows only since.NET 6; throws PlatformNotSupportedException off Windows. Use SkiaSharp or ImageSharp. The EnableUnixSupport switch is a stopgap Microsoft itself doesn't stand behind long term (there's also a managed ImageSharp backed compatibility shim from a third party, Ice Tea Group, shipped Nov 2025, useful as a drop in bridge, not a first party answer).

Power move: run the free analyzers (whichever tool is available in your budget tier) before the estimate goes to the client, not after, the "hard stop" list above is exactly what turns a two week estimate into a two month one, and finding out early is the difference between a credible plan and an apology.

Blind spot: both tools are good at telling you a project compiles on the new target. Neither tells you it behaves the same, thread affinity assumptions, culture info defaults, and timing sensitive code all survive a clean compile and then misbehave in production. Compiling is not testing.

SSMS and Azure Data Studio (a note on the pair, since one half is gone).

Worth stating plainly since so much material still treats these as a pair: Azure Data Studio retired February 28, 2026. It is not "the lighter alternative to SSMS" anymore, it's gone, and its Azure SQL Migration extension went with it. SSMS absorbed the migration/assessment tooling; VS Code with the MSSQL extension absorbed the lightweight cross platform query/dev experience ADS used to own (schema compare, schema designer, decent IntelliSense, source control integration, some Copilot assisted features). If you're setting up a new team member's toolchain in 2026, the answer is SSMS + VS Code, not SSMS + ADS.

Power move: for engagements with a mixed team (some Windows only via SSMS, some on Mac/Linux via VS Code), standardize the reconciliation and validation scripts as plain files in source control rather than SSMS specific project files, both tools can run them, and neither locks the team into one OS.

Blind spot: the MSSQL extension's Copilot assisted features are genuinely useful for exploratory work, but treat any AI generated migration script the way you'd treat a junior engineer's first draft, read every line before it touches a production database, especially anything involving data movement or schema changes with data loss potential.

Azure Resource Graph.

A KQL like query surface across all your subscriptions and resource groups, "show me every VM tagged wave2 that doesn't have a backup policy attached," answered in seconds instead of clicking through the portal one subscription at a time. This is the tool for estate wide policy compliance checks and inventory questions once resources actually exist in Azure (as opposed to Azure Migrate, which answers the same shape of question about the source estate before anything's moved).

Power move: wire a scheduled query like the above into an alert the week you stand up the first landing zone, not the week before an audit, tag and policy drift is silent and compounds.

Blind spot: Resource Graph reflects Azure Resource Manager metadata, tags, SKUs, policy state. It has no idea what's running inside the VM or what the app actually does; that's Log Analytics and App Insights territory.

Bicep, ARM, or Terraform for the target estate.

However the source environment was built, by hand, by someone who left, by a decade of accumulated portal clicks, the target should not be. Bicep (Azure native, increasingly the path of least resistance for pure Azure estates) or Terraform (better if the client is also on AWS/GCP or already has Terraform expertise) define the landing zone, networking, and resource topology as code, reviewed and versioned like anything else.

Power move: stand up the landing zone's IaC before the first application wave starts, and treat any manual portal change afterward as a bug to be re imported into code, not a shortcut to be quietly kept. The whole value of IaC evaporates the moment "just this once" becomes a habit.

Blind spot: IaC defines infrastructure; it does not define data. A perfectly reproducible empty Managed Instance is not a migrated database, don't let a clean become evidence of migration progress it isn't.

Azure DevOps or GitHub Actions for the pipeline.

Once there's a real target platform, you need a pipeline to deploy to it, build, test, deploy the app; plan/apply the IaC; run the reconciliation queries on a schedule. Which of the two you use is usually decided by what the client already has, not by a feature comparison; both do this job adequately.

Power move: get the reconciliation queries (see the dual run lesson) running as a scheduled pipeline job well before cutover, so by the time cutover happens the "does the data match" check is a boring, already proven pipeline step, not a new script someone's debugging at 2am.

Blind spot: pipeline green does not mean migration safe. A pipeline can deploy a perfectly working application against a target database that's silently drifted from the source, the pipeline has no opinion on data correctness unless you've explicitly wired reconciliation into it as a gate.

Application Insights.

Your before/after instrument. Point it at both the legacy app (if it's instrumented) and the migrated one, and you get request timing, dependency call latency (that database round trip that used to take 0.2ms on a LAN and now crosses a hybrid link), and exception rates, comparable side by side.

Power move: instrument the legacy app with App Insights (or at minimum capture equivalent baseline metrics) weeks before migration, not just the new one, without a real baseline, "is it slower" is a debate, not a measurement.

Blind spot: App Insights samples under load by default, and default sampling can quietly hide the rare but real error that only shows up during month end processing. Turn sampling down (or off) around cutover windows and known high stakes batch runs.

Log Analytics + KQL.

The centralized log store behind App Insights and most other Azure diagnostic data. This is where you go for "how often has this happened over the last month", cross resource, cross time range queries that a single resource's blade in the portal can't answer.

Power move: write your reconciliation and health check queries in KQL early and save them as pinned queries or workbook tiles, during cutover week you want a dashboard someone can glance at every 15 minutes, not a query someone re writes from memory at 3am.

Blind spot: KQL answers questions about what got logged. Anything the source app never bothered to log, and old on prem.NET Framework apps are frequently under instrumented, is invisible here no matter how clever the query.

Key Vault.

Secrets, connection strings, certificates, the thing every migrated app should be reading from instead of a web.config block or a registry key. Migrated apps get managed identities and access secrets through those identities rather than embedded credentials.

Power move: move an application's secrets into Key Vault before migrating the app's compute, as a small, low risk, independently testable first step, it de risks the bigger cutover and forces the managed identity and permissions conversation early, when it's cheap to fix.

Blind spot: Key Vault access itself is gated by permissions that must be granted, tested, and can break in production just like any other grant. "We moved secrets to Key Vault" is not done until every consumer's access has actually been verified end to end, not just configured.

Azure Cost Management.

Budget alerts, cost by resource and tag breakdowns, forecasting. This is the tool for the conversation that keeps "lift and shift now, optimize later" programs honest, someone has to own the monthly number, or nobody does, and the org quietly concludes cloud is expensive while running datacenter shaped architecture at metered prices.

Power move: set a budget alert on day one of the first wave, scoped to the wave's resource group, at a threshold meaningfully below the projected number, not as a punishment, but so surprises show up as a Tuesday afternoon Slack ping instead of a end of quarter finance meeting.

Blind spot: cost data typically lags actual spend by up to a day, and reserved capacity or hybrid licensing discounts can make the displayed number misleading relative to the committed number. Treat it as directionally right, not to the dollar real time.

Dependency mapping.

Whether it's Azure Migrate's built in network flow analysis or a manual pass with netstat, firewall logs, and a whiteboard, this is how you find out what an application actually talks to before you move it. The tooling gives you a floor: real connections, real ports, real frequency.

Power move: for every dependency the tooling surfaces, ask the app owner "what is this, and what breaks if it's gone for an hour", turning a topology diagram into an actual risk conversation.

Blind spot: anything without a network signature is invisible to automated mapping, a scheduled task reading a file off a share, a linked server used only at month end, a service account whose owner left the company two years ago. These are exactly the things that surface as an outage weeks after go live, and the only way to find them is asking humans, which no tool replaces.

The spreadsheet.

Say it plainly: the application inventory, the wave plan, and the decision log are, in practice, spreadsheets. Pretending the program has some more sophisticated system of record when it's actually a shared Excel file everyone half trusts is a bigger risk than the spreadsheet itself. Own it, structure it, and version it deliberately instead of pretending it isn't the backbone.

Power move: give the spreadsheet a real schema from week one, app name, owner, business criticality, technical fitness, chosen R, wave, dependencies, decision rationale, last reviewed date, and treat "last reviewed date" as a real column that goes stale and gets audited, not decoration.

Blind spot: a spreadsheet has no history and no concurrency control. Two people editing the same row Friday afternoon is how a wave plan quietly diverges from what the sponsor thinks was agreed. If the program is big enough to have this problem, that's the signal to graduate the inventory into a real tracker (or, minimally, put it under version control), most engagements are not, in practice, big enough to need to.

Choosing under pressure.

"The client wants a T shirt size estimate for the whole portfolio by Friday, and discovery isn't done." Don't fabricate precision. Run Azure Migrate's assessment against whatever's already been discovered, hand classify the rest by asking the app owners two questions (business criticality, technical fitness), and present the estimate with an explicit confidence band per app, some rows will say "T shirt size: L, confidence: low, pending interview." That honesty is worth more than a false precision spreadsheet that gets quoted back at you in month six.

"Is the database going to fit the maintenance window this weekend?" If you haven't already, decide LRS vs MI Link now, and rehearse the actual cutover step against a copy of production scale data, timed. Don't estimate from documentation numbers, the five minutes claim for LRS is a target under good conditions, not a guarantee for your specific database size and change rate.

"Can this WebForms app just run on.NET 10 with a shim?" No, say so directly and immediately. There is no compatibility shim for WebForms. This is a front end rewrite, and the sooner that's on the table the less it looks like scope creep discovered in week six.

"Legal/compliance wants to know the app is reconciled before we decommission the source." This is not a "run one query" answer, pull up the dual run/reconciliation section of this guide's lessons, because the artifact that satisfies this ask (control totals, signed off tolerance list, a schedule of repeated checks) needs to exist before the question is asked, not improvised in response to it.

"We need to know if Container Apps can host this old ASP.NET Framework app." No, immediately, no further research needed, Azure Container Apps does not support Windows containers and has no roadmap commitment to. The options for a Windows dependent app are App Service Windows Containers, Windows VMs, or AKS with Windows node pools.

"Someone wants to fire up Azure Data Studio to do the SQL migration like last time." Redirect immediately, ADS retired February 28, 2026. SSMS for the migration assessment/workflow, VS Code + MSSQL extension for day to day query work.

Setup that pays rent.

Do these once, at the start of the engagement, and they keep paying for themselves through every subsequent wave:
An application inventory template with a fixed schema (owner, business criticality, technical fitness, chosen R, wave assignment, key dependencies, decision rationale, last reviewed date), a spreadsheet, deliberately, per the section above, but with the schema locked from day one so it doesn't organically drift app to app.
A tagging standard, enforced by policy from the first resource deployed, environment, wave, application, owner, cost center, at minimum. Retrofitting tags onto a hundred resources in month four is a miserable, error prone afternoon that a Bicep/Terraform policy assignment on day one prevents entirely.
A repeatable reconciliation query set, row counts, per table checksums, and business control totals, written once as parameterized SQL, checked into source control, and runnable against any source/target pair on demand. This is the single highest leverage artifact in the whole engagement; write it early, not the week before cutover.
A runbook template for cutover, numbered steps, an owner and estimated time per step, an explicit verification action per step, so that the first real cutover isn't also the first time anyone wrote one down.
Cost alerts scoped per wave/resource group, set before the first resource in that wave goes live, not after the first surprising bill.
A decisions log / ADR folder, every 6 R's call, every "we chose LRS over MI Link because," every "we're retaining this app because", dated and attributed. Six months in, nobody remembers why a decision was made, only that it was, and the log is what defends it to a new stakeholder or a skeptical auditor.

See also.
Why migrate, what goes wrong
Discovery and assessment
The 6 R's as a real decision
Migrating the database
Migrating the application
Data safety, dual run, and reconciliation
Cutover
SQL Server
C /.NET
Database migrations and schema evolution
Zero downtime operations
Cloud cost / FinOps


Part 17. Dictionary.

Cloud Migration & Application Modernization, Dictionary.

A migration engagement runs on two vocabularies at once: the cloud vendor's product nouns and the programme's organizational nouns. You need both in the same week, the DBA wants to talk about Managed Instance tiers, the PMO wants to talk about waves and go/no go, and the business sponsor wants to know what a "break" means for their quarter end report. This dictionary covers both, with worked examples in Azure and.NET because that's the engagement, and short parentheticals to AWS where the vocabulary genuinely diverges. See the lesson spine for the reasoning; see tools.md for hands on tool usage.

Programme & strategy.

Application landing zone.

See Landing zone. Listed here because programme people talk about "workload landing zones" as a planning unit, not just an infrastructure artifact, each one implies an owner, a budget line, and a slot in a wave.

Blast radius.

The scope of what breaks if a given change goes wrong, one app, one database, one shared service used by twelve apps. You size blast radius before you touch anything shared, because a bad change to a shared dependency (a linked server, a domain controller, a message bus) doesn't fail one migration, it fails all of them at once. The mistake is estimating blast radius from the org chart ("that's the auth team's problem") instead of from the dependency graph.

Brownfield.

An environment with existing, often undocumented, infrastructure and history, as opposed to greenfield, where you're building on empty ground. Nearly all enterprise migration work is brownfield: the landing zone gets built around systems that are already running, already have naming conventions nobody remembers deciding, and already have three different subscriptions because someone in 2019 needed one fast. Greenfield thinking (clean subscription topology, tagging enforced from day one) applied to a brownfield estate produces a beautiful plan that ignores the actual mess.

Bus factor.

The number of people who could disappear before a system becomes unmaintainable. In migration work you find this out the hard way: the nightly job that feeds the quarterly compliance report has a bus factor of one, and that one person left eighteen months ago. Discovery exists partly to find these before cutover, not during it.

Change freeze.

A negotiated window where no other changes land on the systems involved in cutover, so that if something breaks you know it was the migration and not an unrelated deploy. Freezes are unpopular, they block other teams' release trains, so they get negotiated, scoped tightly (which systems, which hours), and communicated well in advance. The mistake is declaring a freeze without the authority to enforce it, discovering mid cutover that another team pushed a config change anyway.

Cloud Adoption Framework (CAF).

Microsoft's lifecycle model for a cloud programme: Strategy becomes Plan becomes Ready becomes Adopt becomes Govern becomes Secure becomes Manage. It's a sequencing tool, not a checklist, "Ready" is where landing zones get built, "Adopt" is where migration and modernization actually happen, and "Govern"/"Secure"/"Manage" are ongoing, not one time gates you pass through. The mistake is treating CAF as documentation to produce rather than a set of decisions to make in order; teams write a beautiful Strategy deck and skip straight to Adopt with no Ready stage, then discover mid migration that there's no subscription topology to land workloads into.

Cutover.

The scheduled event where traffic, data writes, or both move from the old system to the new one, the moment the migration stops being reversible by default and starts being a live production system. Everything before cutover is preparation; cutover itself should be boring, because all the risk was supposed to be retired in rehearsal. See L09 for the full runbook discipline.

Discovery.

The activity of finding out what actually exists before you plan anything, servers, applications, dependencies, data flows, owners. It's the floor under any 6 R's decision: you cannot classify an app's criticality or fitness if you don't know it's there, what it talks to, or who runs it. See Application inventory and L02.

Go/no go meeting.

The formal decision point immediately before cutover where a named set of stakeholders confirms the migration proceeds, using criteria written down before the meeting. The value is entirely in the "written down before", criteria invented in the meeting get argued in the meeting, usually by whoever is most anxious about their own piece. A go/no go with no pre agreed criteria is just a vote, and votes taken under time pressure trend toward "go" because nobody wants to be the one who stopped the train.

Landing zone.

The pre built Azure environment a workload migrates into: subscriptions, networking, identity, policy, and monitoring already wired up, so the application team lands into something governed rather than a blank subscription. Current Microsoft vocabulary splits this into a platform landing zone (typically one per Entra tenant, the shared foundation: management groups, connectivity, identity, policy) and application landing zones (many, one per workload, built on top of the platform layer). Older material calls these "core" and "shared services"; use platform/application instead. The mistake is treating the landing zone as a parallel workstream to migration instead of a prerequisite, teams start moving apps into a subscription with no policy guardrails and spend the next year retrofitting tagging and network segmentation onto things already in production.

Migration wave.

A batch of applications migrated together, sequenced by real dependency clusters, not by alphabetical order or whatever's easiest to talk about in a status meeting. Good wave planning groups apps that talk to each other so you don't cut one half of a chatty pair over to Azure while the other half stays on prem for six more months. See L10.

Parallel run.

Operating the old and new systems side by side for a period after cutover (or before it, for a subset of traffic), comparing their outputs to build confidence before fully committing. Distinct from dual run/dual write in that a parallel run is often a scheduled, bounded exercise, run payroll through both systems for one cycle, rather than a continuous production posture.

Pilot.

The first application (or first wave) chosen to prove the migration approach works, before committing the rest of the portfolio. Good pilot selection wants an app visible enough that success matters to leadership, small enough that failure doesn't sink the programme, and owned by someone who actually wants it to succeed rather than someone assigned to tolerate it. A pilot chosen purely for technical convenience (smallest app, least users) often proves nothing politically, nobody was watching.

Program.

The umbrella structure over a migration: waves, workstreams (application, data, network, landing zone), a program manager, a spreadsheet, and a deadline someone else set. Distinguish this from a project, you as an engineer usually own an application or a workstream inside the program, not the program itself, and your credibility comes from being right about your slice, not from re litigating the program's overall shape.

Retrospective (migration).

A review after a wave or the whole program closes, looking at what discovery missed, what took longer than planned, and what the runbook didn't anticipate. Its value depends on happening at all, programs under deadline pressure tend to skip straight to the next wave, which means the same undocumented linked server surprise gets rediscovered by a different team three months later.

Runbook.

The step by step, numbered, timed, owned execution plan for cutover (or any other high stakes operation), no step whose instruction is "migrate the database." A good runbook has been rehearsed until the timings stop moving, and every step has an owner and a verification action, not just an action. See L09.

Sponsor.

The business side owner who is accountable for the migration succeeding and who you have to be able to explain technical tradeoffs to in terms of risk and timeline, not architecture. Defending a Refactor decision to a sponsor who hears "refactor" as "late" is a distinct skill from making the decision itself, see L03.

Workstream.

One of the parallel tracks a migration program divides into: application (moving the app), data (moving the database), network (connectivity, DNS, firewall), landing zone (the platform to land into). Each has its own pace and its own blockers, and the program manager's real job is noticing when one workstream's blocker silently becomes another's dependency, the network team's firewall ticket queue determines the application team's cutover date whether anyone said so out loud or not.

Assessment & discovery.

Agent based discovery.

Discovery using a lightweight agent installed on each server, giving deeper performance and dependency data than agentless scanning at the cost of installing something on every machine. Used in Azure Migrate when you need reliable performance history based right sizing or fine grained dependency mapping, and when agentless discovery's network level visibility isn't enough.

Agentless discovery.

Discovery that reads server metadata (VMware, Hyper V, physical) without installing anything on the target machines, faster to stand up across a large estate, weaker on dependency mapping and performance history than agent based. The typical shape: agentless for the initial inventory sweep across everything, agent based for the subset of applications getting close attention before a wave.

Application inventory.

The list of every application in scope, not just server names, but owners, business criticality, technical fitness, dependencies, and data flows. This is the artifact discovery produces and the 6 R's decision consumes. An inventory that's just a spreadsheet of hostnames is not an inventory; it's a start.

Azure Files assessment.

An Azure Migrate capability for planning migration of SMB and NFS file shares into Azure Files, sizing, performance profile, and target tier recommendation for shares that a discovery sweep turns up as dependencies (the scheduled job dropping a CSV on a share every night is a dependency, not an afterthought).

Azure Migrate.

The umbrella Azure service for discovery, assessment, and migration: an on prem appliance discovers VMware/Hyper V/physical/AWS/GCP servers, produces readiness and right sizing reports and cost projections, and the Migration and modernization tool actually moves servers (agent based or agentless), handing databases off to DMS and web apps to App Service migration tooling. Movere, the separate acquired discovery/analytics product, was retired March 1, 2024, don't mention it as a current option, its capability is inside the Azure Migrate appliance now. Newer capabilities include Azure Files assessments and import based SAP system discovery (preview).

Dependency mapping.

Building the graph of what talks to what, via network flow data from the discovery appliance, supplemented by human interviews. Network flow data shows you a connection on port 1433; it doesn't tell you that connection is a linked server invoked only during month end close. Tooling gives you the floor; interviews raise the ceiling. See L02.

Import based discovery.

Discovery fed by an exported inventory file rather than a live scan, the mechanism Azure Migrate's SAP discovery (preview) uses for on prem SAP systems where a live appliance sweep isn't the entry point.

Readiness report.

Azure Migrate's per server output on Azure suitability, flags configuration issues (unsupported OS version, disk layout) before you commit a target, alongside right sizing and cost projection. Read it as a starting hypothesis, not a verdict, it doesn't know about the quarterly job that spikes CPU for four hours once a quarter and would blow past whatever size it recommended from steady state history.

Right sizing.

Recommending a target VM or service SKU based on actual observed performance history rather than the source machine's provisioned capacity, the on prem box provisioned for a 2019 traffic peak that never returns doesn't need an equivalent sized Azure VM. Getting this wrong in either direction costs money: oversized inherits on prem waste at metered prices, undersized means a performance incident in week one.

Scheduled task / file drop / linked server integration.

The category of dependency that discovery tooling is worst at finding and that bites hardest during cutover: a Windows scheduled task invoking a batch file, a nightly file drop onto a share that another system polls, a SQL Server linked server used once a quarter, a hard coded IP in a config file, an SSIS package with a connection string nobody's opened in years, a service account whose owner left the company. None of these show up cleanly in a network flow scan or a server inventory. Finding them is why human interviews are not optional. See L02.

Technical fitness.

One of the two axes for classifying an application before a 6 R's decision, how well the app's current architecture, platform, and code health map onto a cloud target, independent of how important the app is to the business. A high criticality, low fitness app (the trading desk's decade old WebForms app) needs a very different plan than a high criticality, high fitness app (a modern.NET Core service already 12 factor ish). See Business criticality and L02.

Business criticality.

The other axis for classifying an application, how much the business depends on it, independent of its technical state. Needed alongside technical fitness because neither axis alone tells you what to do: a low criticality, low fitness app is a Retire candidate; a high criticality, low fitness app is where the program's real risk and budget concentrate.

Migration patterns (the R's).

Rehost.

Move the application to the cloud with minimal change, "lift and shift", typically an on prem VM becoming an Azure VM with the same OS, same app binaries, same architecture. Fast, low risk in the short term, and the most commonly overused pattern: applied uniformly across a portfolio, it inherits a decade of on prem architectural assumptions (chatty database calls over a LAN, always on capacity sized for a burst) into an environment billed by the hour, and "optimize later" routinely never gets separately funded. See L01 and L03.

Relocate (AWS term, not used in Azure material).

An AWS specific addition to their R's (moving VMware based infrastructure into VMware Cloud on AWS without re platforming). Microsoft's Azure guidance stays at six R's and does not use this term, don't port it into Azure planning material even if a companion AWS guide uses seven R's. Mentioned here only so you recognize it if a client or a recruiter uses AWS vocabulary in an Azure conversation.

Repurchase.

Replace the application with a SaaS or COTS equivalent rather than migrating the existing code, moving from a self hosted CRM to a SaaS CRM, for example. The migration effort shifts from "port the code" to "migrate the data and retrain the users," which is a different project with a different risk profile and often a procurement cycle attached.

Retain.

Leave the application where it is, on prem, unmigrated, for now or indefinitely. A legitimate engineering answer, not a failure to migrate: some applications are stable, cheap, low change, and genuinely not worth the migration cost, especially anything nearing planned retirement anyway or blocked by a hard dependency (specialized hardware, a vendor that won't support cloud). The mistake is treating Retain as an admission of defeat rather than a decision defensible on its own merits. See L03 and L10.

Retire.

Decommission the application instead of migrating it, the highest ROI outcome in the entire program and the one nobody proposes on their own, because nobody wants to be the person who kills something. Every app retired is one that never needs discovery follow up, a 6 R's decision, testing, cutover, or an ongoing Azure bill. Build the case with usage data, last login, last write, last invocation, not with a hunch that "nobody uses this anymore." See L03.

Refactor / Re architect.

Change the application's code or architecture to take real advantage of cloud native patterns, decomposing a monolith, moving to managed services, adopting horizontal scaling, as distinct from Replatform's smaller swaps. Highest effort and highest potential payoff of the six, and the pattern most likely to be either wrongly applied everywhere ("we are modernizing" becomes a program that rewrites four apps and migrates none) or wrongly avoided everywhere (rehosting something that will bleed money every month on a metered platform forever). See L03.

Replatform.

Make targeted changes during the move, swap SQL Server on a VM for Azure SQL Managed Instance, or a self managed message queue for Azure Service Bus, without rewriting the application's core architecture. Sits between Rehost and Refactor: more benefit than a pure lift and shift, less risk and effort than a rewrite.

Six R's.

Microsoft's classification for what to do with each application: Rehost, Replatform, Refactor/Re architect, Repurchase, Retire, Retain. Historical lineage in one line: Gartner's five R's (2010) becomes AWS expanded to six (2016) becomes AWS later added Retain and Relocate to reach seven. Azure stayed at six and Microsoft's own docs don't use "Relocate", if a companion AWS focused guide in this workspace uses seven R's, that's a real vocabulary difference between the two clouds, not an inconsistency to silently reconcile. The decision is made per application, not per portfolio, using inputs like remaining useful life, rate of change, coupling to other systems, licensing exposure, team capability, and whatever deadline got handed down from above. See L03 and, for the AWS side comparison, aws.

Database migration.

Azure Arc enabled SQL Server.

SQL Server instances outside Azure (on prem or other clouds) projected into Azure's management plane for inventory, policy, and monitoring purposes without moving the workload, part of the "estate view" alongside Azure Migrate for organizations still mid migration or with a permanent Retain footprint. Useful for keeping governance consistent across a hybrid estate, not a migration mechanism in itself.

Azure Database Migration Service (DMS).

The backend Azure service that actually performs SQL Server to Azure database migrations, to Azure SQL Database, Managed Instance, or SQL Server on Azure VM. DMS is the thing Microsoft is consolidating tooling toward as the standalone desktop and Data Studio based tools retire; its portal experience now leans on Azure Data Factory with a Self Hosted Integration Runtime for schema and data migration workflows. Treat DMS as the durable backend and SSMS/VS Code as the current front end tools that drive it.

Azure SQL Database.

The fully managed, single database (or elastic pool) PaaS target, least infrastructure to manage, but the least compatible with SQL Server features that assume instance level control (no SQL Agent, no cross database queries, no CLR by default, no Service Broker, no filestream). Right target when the app's data access is clean and self contained; wrong target when the app leans on any of those instance level features, in which case Managed Instance is the honest answer. See L04.

Azure SQL Managed Instance.

The PaaS target that trades a little management plane simplicity for near full SQL Server instance compatibility, SQL Agent, cross database queries, Service Broker, and (with caveats) linked servers and CLR mostly work. The common landing spot for enterprise apps that were never written with PaaS constraints in mind, and the target both Log Replay Service and the MI link exist to get you onto with low downtime. See L04.

Compatibility assessment (SQL).

Checking a source SQL Server database's features against a target's supported surface, SQL Agent jobs, cross database queries, CLR assemblies, linked servers, Service Broker, filestream, before choosing Azure SQL Database vs. Managed Instance vs. SQL Server on Azure VM. This assessment now lives in the SSMS Migration component, not in the standalone Data Migration Assistant, which retired July 16, 2025. Getting this step wrong means discovering the incompatibility in production, not in planning.

Data Migration Assistant (DMA), retired.

The classic standalone desktop assessment tool for SQL Server upgrades and Azure readiness. Retired July 16, 2025 and no longer downloadable. If a source, a resume, or a colleague mentions DMA as the current tool, it's stale guidance, the assessment capability moved into the Migration component inside SSMS.

Azure Data Studio (ADS), retired.

The lightweight, cross platform SQL client Microsoft had positioned as the home for its Azure SQL Migration extension. Retired February 28, 2026, taking that extension with it. Current guidance: use SSMS for assessment and migration tooling, and VS Code with the MSSQL extension for the query/dev work ADS used to cover (the MSSQL extension now carries schema compare, schema designer, IntelliSense, Git/CI CD integration, and Copilot assisted features). Any material describing "the Azure SQL Migration extension for Azure Data Studio" as current is describing a dead path.

Log Replay Service (LRS).

A low downtime migration mechanism to Azure SQL Managed Instance: the source database stays fully online for read and write while transaction logs are continuously replayed against the target, and final cutover, the moment you stop the source and point traffic at the target, takes under five minutes. Works across MI service tiers and is the reasonable default choice unless you specifically need Business Critical tier support, in which case see the MI link. See L04.

MI link (Managed Instance link).

The other low downtime migration mechanism to Managed Instance, built on distributed Always On availability group technology for near real time replication (introduced March 2022, matured since). It's the only online migration path that supports the Business Critical tier, and generally gives a shorter and more predictable cutover window than LRS. Choose between LRS and MI link based on target tier and cutover tolerance, treat them as a pair of tools for the same job, not old tool vs new tool. See L04.

Offline migration.

Migrating a database by stopping writes, moving the data, and cutting over, simpler to execute and verify than an online migration, at the cost of application downtime for the duration of the copy plus verification. The right default for databases where a maintenance window is tolerable; the wrong default for anything a regulated wealth management client expects to be available continuously.

Online migration.

Migrating a database while it keeps taking production traffic, using continuous replication (LRS, MI link, or equivalent) so the cutover window is a final short sync rather than the whole data transfer. Higher tooling and validation complexity than offline migration, but the standard expectation for anything with a real availability requirement. See L04.

SQL Server on Azure VM.

The migration target that preserves the most instance level control, full SQL Server, your patching cadence, your OS, at the cost of owning infrastructure management yourself. The honest choice when an application's dependencies (a specific SQL Server version's behavior, an unusual configuration, a third party agent that assumes instance level access) don't fit even Managed Instance's compatibility envelope.

SSMS Migration component.

The current home for SQL Server to Azure assessment and migration tooling inside SQL Server Management Studio, replacing the retired Data Migration Assistant. Paired with Azure DMS as the backend service that performs the actual migration once assessment is done. This is the current recommended entry point for "will this database work on Azure SQL, and how do I move it", not a standalone download, not Azure Data Studio.

Application modernization &.NET.NET Framework.

The original, Windows only.NET runtime (versions up through 4.8.x) that most enterprise line of business apps in a migration portfolio were built on. Distinct from modern ".NET" (formerly ".NET Core"), which is cross platform and the migration target. The distinction matters because the two aren't drop in compatible, moving off.NET Framework is a real porting effort, not a version bump.NET (current, formerly.NET Core).

The modern, cross platform runtime line Microsoft ships on an annual cadence.NET 10 is the current LTS (released November 11, 2025, supported through November 14, 2028) and the only sane target for new migration work as of this guide.NET 8 and.NET 9 both reach end of support November 10, 2026, close enough to this guide's shelf life that recommending either as a fresh target is a mistake.NET 9 in particular was never an LTS release (it was STS, an 18 month support cycle) and should never be recommended as a migration destination even while it's still supported. See L05 and csharp dotnet.

AppDomain.

A.NET Framework isolation mechanism (separate loading/unloading contexts within one process, with its own security and remoting semantics) that has no direct equivalent on modern.NET. AssemblyLoadContext covers the assembly isolation and unload use case but not the full AppDomain security/remoting model, an app that leans on AppDomains for security isolation, not just assembly loading, needs a rewrite of that boundary, not a find and replace.

AssemblyLoadContext.

The modern.NET replacement for AppDomain style assembly loading and unloading, covers "load this plugin, unload it later" scenarios cleanly, but does not reproduce AppDomain's security sandbox or cross domain remoting behavior. Know the gap before promising a client their plugin architecture "just ports over."

CoreWCF.

A community maintained, ASP.NET Core hosted compatibility layer that lets server side WCF services keep running on modern.NET without a full rewrite. Positioned explicitly by its own maintainers as a bridge/stopgap for getting off.NET Framework, not a permanent architecture, plan the eventual move to gRPC or ASP.NET Core Web API, and say so out loud to whoever's counting this as "done." See L05.

GitHub Copilot app modernization agent.

The tool Microsoft is now pushing as the primary path for.NET Framework to.NET porting, bundled with Visual Studio 2026 / VS 2022 17.14.16+, it analyzes a project, produces a step by step migration plan, and applies automated fixes. The genuine gotcha: it's gated behind paid Copilot SKUs (Pro/Pro+/Business/Enterprise), a real controversy in the community since the tool it's superseding was free. Budget for this before promising a client a free tooling modernization path. See L05.NET Upgrade Assistant, deprecated/de emphasized.

The free, first party CLI/Visual Studio extension that used to be the standard recommendation for automating packages.config becomes SDK style project conversion and framework target bumps. Still technically present and re enablable in Visual Studio 2026's options, but disabled by default and being sunset in favor of the Copilot app modernization agent. Any material that presents Upgrade Assistant as the current default free path is describing the outgoing recommendation, not the current one.

IConfiguration.

The modern.NET configuration abstraction (appsettings.json, environment variables, layered providers) that replaces web.config's / sections during a port to modern ASP.NET Core. Porting configuration is rarely just a file format change, code that reads ConfigurationManager.AppSettings directly throughout the codebase has to be found and redirected, and that search is exactly the kind of thing that's easy to underestimate in a project plan estimate.

packages.config becomes PackageReference.

The NuGet dependency format migration required to move a.NET Framework project to the SDK style csproj format modern tooling expects. Mechanical in the simple case (a script can convert most projects), but breaks on packages with framework specific behavior or transitive dependency assumptions that only surface once you try to build.

SDK style csproj.

The terse, modern project file format (as opposed to the old verbose MSBuild XML) that.NET tooling and analyzers expect. Converting a legacy csproj to SDK style is usually a prerequisite step before any framework target change, and is where a lot of "this should be quick".NET Framework ports first discover custom MSBuild targets or post build steps nobody documented.

System.Drawing.Common.

The.NET wrapper around GDI+ that many legacy apps use for server side image generation (thumbnails, charts, report rendering), made Windows only starting with.NET 6, throwing PlatformNotSupportedException anywhere else. The EnableUnixSupport compatibility switch is an explicit stopgap, not a supported answer, Microsoft's own guidance is to migrate to SkiaSharp or ImageSharp (Six Labors) for cross platform image work. Worth a footnote that a third party managed, ImageSharp backed shim (Ice Tea Group, Nov 2025) exists as a drop in compatibility layer, but that's a community mitigation, not first party guidance.NET Remoting.

A.NET Framework cross process/cross machine communication mechanism with no modern.NET equivalent at all. Applications depending on it need a genuine rebuild onto gRPC or an HTTP API, there is no shim, no bridge, no "mostly works" here. Treat any.NET Remoting dependency found in discovery as a Refactor decision, not a Rehost one.

WCF (server side).

Windows Communication Foundation's server hosting model is not supported on modern.NET. See CoreWCF for the bridge option and note the alternative is a rewrite onto gRPC, ASP.NET Core Web API, or minimal APIs, this is one of the genuine hard stops in a.NET Framework modernization, not a compatibility shim situation.

WebForms.

The ASP.NET Web Forms UI framework, which has no equivalent whatsoever on modern.NET, not a compatibility shim, not a porting tool, a full front end rewrite onto Razor Pages, Blazor, or MVC. This is usually the single biggest line item in a.NET Framework modernization estimate, and the one most likely to get underestimated by someone reading "upgrade the framework version" as a mechanical task.

web.config transforms.

The.NET Framework mechanism for environment specific configuration overlays, superseded in modern.NET by layered IConfiguration providers and environment specific appsettings files. Porting these is straightforward in concept and tedious in practice, every environment specific override has to be found, understood, and re expressed, and the ones nobody remembers the reason for are the ones that break something subtle post cutover.

Identity & networking.

Conditional forwarder / split horizon DNS.

The DNS mechanism (and the problem it exists to solve) when a name needs to resolve differently depending on whether the caller is inside Azure, on the corporate network, or elsewhere, the classic symptom being "this resolves fine from my laptop on the office network and fails from the Azure VM," or vice versa. Comes up constantly once Private Endpoints are in the picture, because a Private Endpoint's private IP is only the right answer from inside the network that has the private DNS zone wired up. See Private Endpoint and L06.

Entra Domain Services (formerly Azure AD Domain Services).

A managed service providing domain join, Kerberos, and NTLM authentication compatible with legacy on prem Active Directory patterns, for the applications that genuinely cannot leave Windows Authentication behind even once migrated. The honest last resort option when Kerberos dependent behavior can't be re architected away in the migration timeline, not the default answer, because it's carrying an on prem pattern forward rather than modernizing it.

ExpressRoute.

A private, dedicated network connection between on prem infrastructure and Azure, bypassing the public internet, higher cost and provisioning lead time than a VPN, chosen for latency sensitive or high throughput workloads, or where the client's security posture requires it. The choice between ExpressRoute and site to site VPN is usually the network team's call, made early, and an engineer showing up mid migration rarely gets to relitigate it, you plan around whichever one exists.

Kerberos / Windows Authentication.

The authentication mechanism most legacy on prem.NET apps assume is just available, and the thing that does not follow the app to PaaS. An app moved to App Service or Container Apps loses the domain joined machine identity Windows Auth depends on; the fix is either re architecting to a modern identity provider (Entra ID) or, when that's not feasible in the timeline, standing up Entra Domain Services. This is one of the most common "it worked on prem" surprises in application migration.

Managed identity.

An Azure identity automatically tied to a resource (a VM, an App Service, a Function) rather than a stored credential, the modern replacement for domain service accounts. Migrating an app's authentication to managed identity means every downstream grant the old service account had, SQL access, storage access, queue access, the next service down the line, needs to be individually re granted, tested, and is a distinct way to break something in production. The mistake is assuming "switch to managed identity" is one config change instead of N separate grants, each one a chance to miss something the old service account had that nobody remembered it needed.

Microsoft Entra ID (formerly Azure Active Directory).

Microsoft's cloud identity platform, the target for identity as apps move off on prem Active Directory, whether via directory sync, hybrid join, or a clean break. Use the current name on first mention with the legacy name in parentheses; a client's own staff will still say "Azure AD" out loud for years, and that's fine in conversation, just not in documentation you're producing fresh.

NSG (Network Security Group).

The Azure native firewall construct controlling traffic in and out of a subnet or NIC, the thing that quietly blocks a migrated app's calls to its database when nobody remembered to open the right rule. Every hop in a migrated application's traffic path needs its NSG rules verified, not assumed, especially during the hybrid period when a call might cross an NSG boundary it never used to.

Private Endpoint.

A private IP address, inside your virtual network, for an Azure PaaS resource (a SQL Database, a storage account) that would otherwise only have a public endpoint, used to keep traffic off the public internet. Creates a DNS problem as a direct consequence: resolving the resource's name to the private IP requires a private DNS zone wired up correctly, and that resolution can work from Azure while failing from the office network (or the reverse) if the DNS plumbing isn't complete on both sides. See Conditional forwarder / split horizon DNS.

Route table (UDR).

A set of custom routes overriding Azure's default network routing, used to force traffic through a firewall appliance or a specific path rather than the default route. Combined with NSGs, this is where "the app can't reach the database" gets debugged hop by hop, and where a route table entry someone added for a since decommissioned appliance silently blackholes traffic until someone traces the actual path.

Site to site VPN.

An encrypted connection over the public internet between on prem infrastructure and an Azure virtual network, cheaper and faster to provision than ExpressRoute, with correspondingly less predictable latency and throughput. The default choice unless the workload's requirements or the client's security posture pushes toward ExpressRoute.

Hybrid period.

The phase of a migration where some components are in Azure and some are still on prem, and every call between them crosses a network boundary that used to be a backplane. A chatty ORM doing two hundred round trips over a 0.2ms LAN connection becomes a fundamentally different, much slower application over a 15ms hybrid link, this is one of the most common sources of "it's slow now" surprises post migration, and it's a design problem, not a network problem, even though it shows up as one. The packet path exercise, draw user becomes app becomes database becomes the on prem service it still depends on, naming every hop, every name resolution step, and every firewall, is the concrete way to find these before they're a production incident. See L06.

Hosting & landing zones.

AKS with Windows node pools.

Azure Kubernetes Service configured with node pools running Windows containers, one of the few container orchestration paths that can host a workload still tied to Windows specific dependencies (IIS modules, COM interop, Windows auth quirks) that hasn't been ported to cross platform.NET. A heavier operational lift than App Service Windows Containers, appropriate when the org already runs Kubernetes and wants one platform rather than a separate App Service footprint just for Windows workloads.

App Service (Linux).

The PaaS hosting target for ASP.NET Core apps that have been successfully ported to cross platform.NET, no IIS specific dependencies, no Windows only libraries left. The default recommendation once an app clears the modernization bar in L05.

App Service Windows Containers.

The PaaS hosting target ("Web App for Containers" on Windows) for apps that keep Windows specific dependencies, full.NET Framework, IIS modules, COM interop, Windows auth quirks, and either can't or won't be ported to cross platform.NET in this phase. A real, currently supported, good default for lift and shift of legacy ASP.NET Framework apps that need containerization without a full rewrite.

Azure Container Apps.

A serverless container hosting platform, and a hard negative for legacy.NET Framework migration: Container Apps does not support Windows containers, only Linux/x86 64 images, and there's no roadmap commitment that it ever will. Do not recommend Container Apps as a target for an unported.NET Framework or other Windows container workload; the options for that workload are App Service Windows Containers, Windows VMs, or AKS with Windows node pools. This is a mistake worth calling out explicitly because it looks like it should just work.

BackgroundService.

The modern ASP.NET Core hosted service base class that replaces Windows Services as the pattern for long running background work once an app moves off.NET Framework, a Windows Service's OnStart/OnStop lifecycle becomes a BackgroundService's ExecuteAsync, and the app stops being something that needs sc.exe and a service account to run.

Cloud Adoption Framework, see Cloud Adoption Framework (CAF).

Management group.

The organizational container above subscriptions in Azure's resource hierarchy, used to apply policy and access control across many subscriptions at once, the mechanism that makes "policy guardrails enforced from day one" actually enforceable rather than aspirational. Part of the platform landing zone's structure, decided once, expensive to restructure later.

Platform landing zone.

See Landing zone, the shared foundation layer (typically one per Entra tenant): management groups, connectivity, identity, and policy that every application landing zone builds on top of.

Policy guardrail (Azure Policy).

An automated rule enforcing a standard across an Azure environment, required tags, disallowed resource types, mandatory encryption settings, applied at the management group or subscription level as part of the landing zone. The value is catching violations at deployment time instead of during an audit eighteen months later; the mistake is writing policies after the estate already has hundreds of untagged resources and treating remediation as a quick follow up task.

Subscription topology.

The plan for how workloads are organized across Azure subscriptions, by environment, by business unit, by workload, some mix, decided as part of the landing zone, not improvised per application as migrations land. A topology retrofitted after dozens of applications are already live in ad hoc subscriptions is one of the more expensive kinds of cloud technical debt to unwind.

Tagging strategy.

The convention for labeling Azure resources with metadata (owner, cost center, application, environment) used for cost allocation, access scoping, and just finding things later. Worth enforcing from day one via policy rather than retrofitting, because the alternative is a six month old estate where nobody can answer "whose is this" without opening a support ticket.

Well Architected Framework (WAF).

Microsoft's five pillar design review lens, Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency, used to evaluate an architecture or a migration decision, not as a one time checklist to tick off before sign off. Applied well, it's the tool you use in a design review to ask "what happens to Reliability if we choose Rehost here" before the decision is made; applied badly, it's a document produced after the architecture is already fixed, to justify what was already decided.

Windows VM (IaaS).

The fallback hosting target when an app's Windows dependencies are deep enough that even App Service Windows Containers isn't a fit, full infrastructure control, full infrastructure ownership, the most on prem like of the Azure hosting options and appropriate when that's genuinely what the app needs rather than a default reached for out of unfamiliarity with the PaaS options.

Cutover & operations.

Cutover window.

The bounded time slot allocated for the actual cutover event, long enough for the runbook's steps plus a margin, short enough that the business tolerated it. A cutover plan that's still executing steps when the window closes forces the two hours in and behind decision the runbook should have a pre written answer for. See L09.

DNS TTL.

Time to live on a DNS record, lowered days ahead of cutover so that when the record is flipped to point at the new environment, clients pick up the change quickly instead of caching the old answer for hours. Forgetting to lower TTLs ahead of time is one of the most common, entirely avoidable cutover day surprises: the cutover technically succeeded and half of traffic is still hitting the old system for the next six hours.

Quiesce.

Bringing a system to a stable, no new writes state in preparation for a final sync, the first step of the standard cutover sequence (quiesce, final sync, flip, verify, open). Quiescing badly (missing a background job that's still writing, an integration still polling) is how a "final" sync turns out not to be final.

Rollback plan.

The pre written, rehearsed plan for reversing a cutover if it fails, including a pre committed trigger condition and a named owner authorized to pull it, decided and written before cutover night, not improvised at 3am when sunk cost thinking makes everyone reluctant to admit the migration isn't working. A rollback plan that only exists as an assumption ("we could always just switch back") is not a rollback plan.

Rollback trigger.

The specific, observable condition plus a clock that triggers the rollback plan, "if the control total doesn't match by 04:00, we roll back", defined in advance precisely because a judgment call made in the moment, at 4am, by people who've invested the whole weekend in this cutover, systematically favors pushing forward over stopping. See L08 and L09.

RPO (Recovery Point Objective).

The maximum acceptable amount of data loss, measured as time, "we can lose up to five minutes of transactions", a number that has to come from the business, not be assumed by the engineer, because it directly determines whether an offline migration's downtime window or an online migration's replication lag is acceptable.

RTO (Recovery Time Objective).

The maximum acceptable time to restore service after a failure, distinct from RPO, which is about data loss, while RTO is about downtime. Both numbers should be pinned down before designing the cutover approach or the rollback plan, not treated as implicit "as fast as possible."

Zero downtime cutover.

A cutover designed so end users never see an outage, genuinely achievable for some architectures (blue green DNS flips with fully synced state, feature flag gated dark launches) and genuinely not for others (a database schema change that can't run concurrently with the old schema's writes). Be honest in the plan about which one this migration actually is; promising zero downtime and delivering a five minute blip erodes trust more than promising a five minute window and hitting it. See L09.

Data safety & reconciliation.

Break.

A discrepancy between the old and new system's data or behavior that exceeds the agreed tolerance, the word a wealth management business owner will use, and the word you should use back to them, because "bug" undersells the financial controls seriousness of a mismatched control total. Distinguishing a break from an expected difference (timestamp format, identity seed value, float rounding) is exactly what the tolerance definition exists to do. See L08.

Control total.

A business level aggregate, total positions, total market value, count of open orders, used as a reconciliation check that's meaningful to the business owner, not just to engineers. A row count match tells you the migration copied the right number of rows; a control total match tells the business owner their numbers are still right. Both matter, and a regulated wealth management engagement usually needs the control total signed off explicitly.

Dual read (shadow read / shadow traffic).

Replaying production reads against the new system alongside the old one and diffing the responses, without exposing the new system's output to real users, the lower risk sibling of dual write, because a read that produces a wrong answer just gets logged and compared, not committed anywhere. The standard way to build confidence in a new system's correctness before it takes any write traffic.

Dual write.

Writing to both the old and new systems during a migration's overlap period, and a genuinely hazardous pattern, because two writes are not a transaction: partial writes, ordering differences, and non idempotent operations can silently desynchronize the two systems in ways that look fine until reconciliation catches them, or worse, until it doesn't. Anyone proposing dual write as the default approach should be asked how they're handling partial failure, not just told to "make sure both writes happen." See L08.

Expected difference list.

The list of differences between old and new system output that are known, understood, and acceptable, timestamp precision, identity seed values, floating point formatting, defined and signed off by the business owner before reconciliation starts measuring anything. A tolerance defined after seeing the actual numbers is not a tolerance, it's a rationalization for whatever discrepancy already showed up; the order of operations here is the entire point.

Reconciliation.

The first class deliverable, not an afterthought, of comparing old and new systems for agreement: row counts, per table checksums, business level control totals, run on a recurring schedule rather than once at the end. In a regulated wealth management context, the reconciliation pack is frequently the single most valuable artifact the migration produces, because it's the evidence that nothing was silently lost or altered. See L08.

Dual run reconciliation: agreement is measured continuously, not assumed from uptime.

Restore test.

Actually restoring a backup on the target platform and measuring how long it took, not just confirming a backup job completed. A backup nobody has ever restored is a hope, not a recovery plan, and "we have backups" said in a go/no go meeting should always be followed by "when did we last restore one, and how long did it take."

Shadow traffic.

See Dual read (shadow read / shadow traffic), production derived traffic replayed against a system that isn't yet serving real users, purely to observe how it behaves under real shaped load and data.

Undetected migration failure.

The failure mode worse than a corrupted migration, a migration that silently produced wrong data while every operational dashboard stayed green, because those dashboards measure availability, not agreement between old and new. The discrepancy surfaces at quarter end, often after the source system has already been decommissioned and the easy comparison is gone. This is the argument for why reconciliation has to run on a schedule throughout the dual run period, not as a single sign off check before cutover. See L08.

Cost & licensing.

Azure Hybrid Benefit.

A licensing mechanism letting existing on prem Windows Server or SQL Server licenses (with Software Assurance) offset the cost of equivalent Azure resources. Mention its existence and shape when discussing cost with a client; don't quote specific terms or savings percentages in a study guide, because licensing programs change and a stale specific number is worse than a qualitative description.

Cost owner.

The named person or team accountable for a workload's ongoing Azure spend after migration, a role that has to exist, explicitly, or the organization ends up with nobody watching the monthly bill, concludes "cloud is expensive," and never diagnoses that the real problem is running datacenter era architecture at metered prices. See L01 and L10. Companion: cloud cost finops.

Optimization backlog.

The list of post migration cost and performance improvements deferred under "lift and shift now, optimize later", a defensible strategy in the moment that routinely stalls, because the optimization work was never separately funded or staffed and competes for attention against whatever's next on the roadmap. Treat this backlog as a real deliverable with an owner and a budget line, not a good intention.

Reserved capacity.

Committing to Azure compute or database capacity for a fixed term (one or three years) at a lower rate than pay as you go, in exchange for reduced flexibility. Describe the shape (commit for discount, applicable once usage is predictable post migration) qualitatively; specific discount percentages and terms change often enough that a study guide shouldn't commit to a number.

Risk, compliance & governance.

Change management (ITIL sense).

The formal process for proposing, approving, and scheduling changes to production systems, the process a migration cutover has to plug into, often producing the change freeze and the change ticket lead times that determine when a firewall rule can actually get opened. An engineer used to moving fast in a startup context has to recalibrate around this in an enterprise engagement; the ticket queue is not optional friction, it's how the client avoids uncontrolled changes to systems that move money.

Compliance comment / regulatory driver.

A migration driver originating from a regulator's finding or a compliance requirement (a data residency rule, an audit finding about DR posture) rather than a purely technical or cost motivation. Recognizing this as the real driver behind a stated business case matters because the acceptable tradeoffs are different, a regulatory driven migration usually has much less flexibility on timeline or on what counts as "done" than a cost driven one. See L01.

Datacenter exit.

A migration driver where a lease expiry or facility decommission sets the deadline before discovery has even happened, turning the project plan into a countdown rather than a sequence of dependent decisions. One of the most common real (versus stated) drivers behind a migration program, and one of the most common sources of a deadline that was never actually negotiable with the technical team. See L01.

Data residency.

The requirement that certain data stay within a specific geographic or jurisdictional boundary, a real constraint in wealth management and other regulated industries that shapes region selection, replication topology, and sometimes rules out certain PaaS services outright. Verify this requirement explicitly rather than assuming "Azure has a region near the client" satisfies it.

DR (Disaster Recovery) gap.

A finding that the current on prem environment can't actually meet its own stated recovery objectives, often one of the real, unstated drivers behind a migration mandate, distinct from the stated business case of cost savings or modernization. Surfacing this honestly during discovery is more useful to the client than accepting the stated business case at face value. See L01.

Occupational hazard (of migration work).

The category of risk to the engineer, not just the system, burnout from a countdown driven timeline, the political exposure of being the messenger for a delayed cutover, the toll of being on the hook for a 3am rollback decision. Naming this explicitly matters because migration engagements have a way of treating relentless urgency as normal instead of as a sign the plan itself is broken. See occupational hazards and L01.

Regulated industry constraint.

The general category of constraints a wealth management (or similarly regulated) client operates under, audit trails, data residency, transaction integrity guarantees, retention requirements, that shape acceptable migration approaches beyond pure technical feasibility. A dual write pattern that would be an acceptable risk at a consumer startup can be an unacceptable one at a firm that cannot lose or misstate a single client transaction; calibrate risk tolerance to the client's actual regulatory exposure, not to general engineering instinct. Companion: privacy compliance law.

Risk register.

The living list of identified migration risks, their likelihood, impact, and mitigation owner, a program management artifact worth actually maintaining rather than producing once for a steering committee deck and never updating. Companion: risk management.

Technical debt (migration context).

Architectural or code shortcuts inherited from the source system that a Rehost migration carries forward unchanged, versus what a Refactor migration gets a chance to address. Calling out technical debt honestly during the 6 R's decision, rather than discovering it mid migration, is part of what makes the choice defensible to a sponsor later. See L03.
