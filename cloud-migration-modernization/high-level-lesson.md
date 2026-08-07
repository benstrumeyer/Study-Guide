# Cloud Migration & Application Modernization — High-Level Lesson

## Orientation: what this guide is actually for

You are prepping for a contract inside a Wealth Management firm whose job description says "support migration of existing enterprise applications to the Azure Cloud" and asks for "familiarity with enterprise-scale application modernization initiatives." Translate that sentence honestly: somewhere in that firm there is a rack of Windows Server boxes running IIS and .NET Framework 4.x apps against SQL Server, a datacenter lease or hardware refresh forcing a decision, and a program manager with a spreadsheet trying to get all of it into Azure without losing a transaction, a client relationship, or a weekend.

This guide is about that work — not about a product. The reasoning ladder (the 6 R's, discovery and assessment, the strangler fig, cutover discipline, reconciliation) is cloud-general; it applies whether the target is Azure, AWS, or GCP. But the worked examples are deliberately Azure and .NET, because that is the actual engagement. Where Azure has a direct AWS analogue worth knowing, you'll get one short parenthetical — this is not a cloud-comparison guide.

A migration project is at least half organizational. You will inherit systems nobody fully documented, work for a business owner who is nervous about a system that has run unattended for eight years, operate against a deadline someone else set (often a datacenter lease expiry, not an engineering estimate), and answer to a regulated firm that cannot tolerate a lost or duplicated transaction. The technical skills in this guide — right-sizing a SQL Managed Instance, porting a WCF service — matter. But the judgment calls around them (which app to retire, when to stop modernizing, how to run a go/no-go meeting) are what actually separate someone useful on this kind of program from someone who just knows the tool names. Read for both.

Ten parts follow, one per rung. Read start to finish once, then use it for voice Q&A — ask yourself "what would I say if asked about the 6 R's on a call" and check your answer against Part 3.

---

## Part 1 — Why organizations migrate, and what actually goes wrong

Nobody wakes up and decides to migrate to the cloud for its own sake. There is always a forcing function, and the forcing function is rarely the one written in the kickoff deck. The stated business case usually reads like "cloud enablement," "digital transformation," or "improved agility." The real driver is one or more of: the datacenter lease is expiring and the landlord won't renew on the old terms; the hardware under the racks is out of warranty and the vendor stopped selling parts for it; a software licensing model changed and staying on-prem got dramatically more expensive; the applications are hitting a capacity ceiling nobody wants to solve with another rack; disaster-recovery posture is inadequate and an auditor or regulator said so; the firm got acquired or is acquiring someone and needs one infrastructure instead of two; or an executive simply mandated it after reading about what a competitor did.

Why the gap matters to you as an engineer: the stated case tells you what slides get shown to the board. The real driver tells you what will actually break the schedule. If the real driver is a lease expiring on a fixed date, discovery, assessment, and remediation all have to fit inside a countdown that was set before anyone looked at what's actually running in that datacenter — the plan is a countdown, not a sequence. If the real driver is a regulatory finding about disaster recovery, the audit deadline will trump architectural elegance every time, and your best contribution is often the boring, provably-compliant path rather than the interesting one.

"Lift and shift now, optimize later" is a legitimate strategy — moving a workload as-is onto Azure infrastructure (an IaaS VM, usually) to get out of the datacenter fast, with the intent to refactor for cloud-native cost and performance patterns afterward. It is defensible because discovery-under-deadline often leaves no time for anything else, and getting out of a closing datacenter on schedule is itself a win. Where it routinely goes wrong is "later." The optimization phase was never separately funded — it existed only as a bullet point in the original business case, with no line item, no assigned team, and no calendar date. Once the migration program declares victory and disbands, there is no one left whose job is to right-size the VM, move the always-on background job to a scheduled Function, or reserve capacity for a workload running 24/7. Six months later, someone in finance notices the Azure bill is larger than the old datacenter budget and concludes "cloud is expensive" — without noticing that what's actually running is on-prem architecture billed at metered, pay-as-you-go rates instead of amortized hardware. That conclusion then poisons appetite for the next phase of the same program. If you take one thing from this section into an interview: lift-and-shift is a legitimate first move, but only if someone can point to the specific budget line, owner, and date for the optimization pass that follows. If nobody can, say so — that's a real risk, not pessimism.

Externally, a migration program has a recognizable shape regardless of company: it runs in waves (groups of applications migrated together, usually clustered by dependency or by business unit), and it splits into workstreams — a landing-zone workstream building the Azure platform foundation, an application workstream doing the actual per-app migration work, a data workstream handling databases and data pipelines, and a network workstream handling connectivity, DNS, and firewall changes. All of it rolls up to a program manager holding a spreadsheet tracking wave assignments, application status, and blocking dependencies across workstreams.

The failure modes that actually sink these programs are rarely technical in the way people expect. The deadline is set by a lease expiry before discovery even happens, so the "plan" is really a countdown with technical work stuffed in wherever it fits, and any surprise discovered mid-program (a database with an undocumented dependency, an app nobody remembers the owner of) doesn't get more time — it gets less quality. The other classic: the undocumented nightly job that has quietly fed a quarterly compliance report for years, discovered only when it stops running after cutover and someone in compliance asks where their numbers went. Nobody owned it, nobody tested it, and it wasn't on any application inventory because it wasn't really "an application" — it was a scheduled task on a file share that a departed employee set up once and never told anyone about.

The most useful frame to hold as an engineer: a migration is a change program with a technical payload, not a technical project with some change management bolted on. The org chart, the deadline pressure, the audit trail, and the nervous stakeholders are not distractions from the "real" engineering work — they are the actual shape of the job, and the technical work happens inside them.

See also: [risk-management](../risk-management/_index.md), [occupational-hazards](../occupational-hazards/_index.md).

---

## Part 2 — Discovery and assessment: you cannot migrate what you cannot see

Before you can decide anything about how to migrate an application, you have to know it exists, what it depends on, and how critical it actually is to the business — as opposed to how critical someone believes it to be from memory. An application inventory that is just a list of server names and IP addresses is worthless for migration planning. A usable inventory ties every server and service to a named business application, a named business owner, a criticality rating, and everything it talks to.

The primary Azure tool for this is the Azure Migrate appliance — a lightweight VM (or set of VMs) you deploy into the source environment that performs discovery. It supports both agentless discovery (reading configuration and performance data without installing anything on target machines, which matters when you can't touch production servers) and agent-based discovery (installing a collector on each machine for deeper process- and dependency-level visibility) across VMware, Hyper-V, physical servers, and even other clouds — AWS and GCP estates can be inventoried the same way if the firm is consolidating from multiple providers. Note that Movere, a separate discovery and analytics product Microsoft once sold alongside this, was retired March 1, 2024 — its capability now lives inside Azure Migrate's own appliance; don't mention Movere as a current option on a call. Azure Migrate has also picked up newer capabilities worth knowing: Azure Files assessments, which plan SMB and NFS file-share migrations, and import-based SAP system discovery (currently in public preview), which lets a firm inventory an SAP estate without deploying live discovery agents against it.

Azure Migrate performs right-sizing based on actual performance history rather than nameplate specs — it watches CPU, memory, disk, and network utilization over a collection window and recommends a target VM size or SQL tier based on what the workload actually uses, not what the original hardware happened to have installed. It produces readiness reports (will this VM boot and run on Azure as-is, and what blocks it if not) and cost projections based on the right-sized recommendation.

Dependency mapping — usually built from captured network flow data — tells you which machines talk to which other machines, on which ports, and how often. This is valuable and also has real blind spots you need to describe honestly on a call. The tool shows you a TCP connection on port 1433 between two servers; it does not tell you that connection is a linked server query that only fires once a quarter during month-end close. Traffic-based dependency mapping is a floor, not a ceiling — it tells you what happened during the observation window, and month-end, quarter-end, and year-end processes routinely don't happen during a two-week discovery window.

The integrations that actually bite during a migration are rarely the ones on an architecture diagram. Watch for: scheduled tasks (Windows Task Scheduler jobs running scripts nobody remembers writing), file drops on shares (a job writes a file, something else polls it — neither side shows up as a "dependency" unless both machines happen to be watched at the right moment), linked servers in SQL Server (a query on Server A silently pulling from Server B), hard-coded IP addresses buried in config files or compiled into binaries, SSIS packages moving data on their own schedule, and service accounts whose human owner left the company two reorgs ago and whose password nobody has ever needed to know because it's just been running.

Classify every application on two independent axes: business criticality (how much does the business actually depend on this, measured by usage, revenue impact, or regulatory exposure — not by how loudly its owner talks about it) and technical fitness (how healthy is the codebase, how supportable is the platform, how much technical debt is baked in). You need both axes before any 6 R's decision makes sense, because they answer different questions. A high-criticality, low-fitness application is your best refactor candidate — it matters enough to justify the investment and needs the investment badly. A low-criticality, low-fitness application might be your best retirement candidate. A high-criticality, high-fitness application might just want a clean rehost. Skip either axis and you'll make a technically sound decision that's organizationally wrong, or vice versa.

Finally: tooling gives you the floor, not the ceiling. Human interviews with the people who actually operate and use an application surface the undocumented nightly job, the "oh, we stopped using that report six months ago but nobody deleted the process," and the "actually, Frank in accounting still emails that spreadsheet, we never automated it." No appliance discovers organizational memory. Budget real time for interviews, and treat what you learn there as at least as authoritative as anything the discovery tool produced.

Companion lesson: [reading-codebases](../reading-codebases/_index.md).

---

## Part 3 — The 6 R's as a real decision, not a slide

Microsoft's migration strategy framework for Azure names six options per application: **Rehost** (move it as-is, "lift and shift" — same OS, same app, new infrastructure), **Replatform** (move it with light modification to take advantage of a managed service — for example, moving a SQL Server database to Azure SQL Managed Instance without touching the application code), **Refactor / re-architect** (meaningfully rework the application to be cloud-native — breaking a monolith into services, moving to containers, adopting managed messaging), **Repurchase** (replace the application entirely with a SaaS or COTS product that does the same job), **Retire** (decommission the application because it no longer earns its keep), and **Retain** (leave it where it is, on purpose, because moving it isn't worth it right now).

Worth one sentence of lineage, because it comes up: Gartner published the original five R's in 2010; AWS adapted and expanded it to six in 2016 (adding Repurchase); AWS later expanded again to seven, adding Relocate — moving virtualized infrastructure (notably via VMware Cloud on AWS) without re-platforming it. Azure has stayed at six. If you've studied an AWS-flavored migration guide and it talks about "Relocate," do not carry that term into an Azure conversation as if it's shared vocabulary — Microsoft's own materials don't use it for Azure-native migrations, and using it will read as having crossed your wires between clouds.

The decision is made per application, not per portfolio, and there are two symmetric ways to get this wrong. The first is uniform rehosting: moving every single application as a lift-and-shift because it's fast and defensible, which quietly imports a decade of on-prem architectural assumptions — chatty database calls over a backplane, always-on servers sized for peak load, licensing built for owned hardware — into an environment billed by the minute. The bill comes due later, exactly as in Part 1. The second failure is the mirror image: a program that brands itself "we are modernizing" and spends its entire budget refactoring four applications beautifully while sixty others never move, because refactoring sounds more interesting than migrating, and the program starves the boring apps of the resources that would have gotten them out the door.

The actual decision inputs, per application: remaining useful life (is this application getting replaced in two years anyway — if so, don't refactor it, rehost it and let it die on schedule), rate of change (a stable application that hasn't changed in three years doesn't need re-architecting to enable a velocity nobody's asking for), coupling (how tightly bound is this to other systems — tight coupling makes refactor and repurchase both expensive and risky), licensing exposure (does the current licensing model become dramatically better or worse under a given target), team capability (do you have people who can actually operate a re-architected version, or will refactoring hand off to a team that can't maintain what you built), and the handed-down deadline from Part 1 (a lease expiring in four months doesn't leave time for a rewrite, full stop).

Retire is the highest-ROI outcome on this list, and it is almost never the one anyone proposes, because nobody gets credit for suggesting we do less work. But the math is simple: every application killed here is one that never has to be migrated, tested, cut over, or paid for again, forever. Build the retirement case with evidence, not opinion — last-login timestamps, last-write timestamps on the data, last-invocation logs on scheduled jobs or APIs. An application with no logins in eighteen months and no writes in a year is not a hard sell once you show the numbers; it's hard only when the case rests on someone's gut feeling that "nobody uses this anymore."

Retain is a legitimate engineering answer, not a failure to migrate. Some applications are stable, cheap to run, low-risk, and simply not worth the migration effort right now — leaving them on-prem (or migrating them last, in a final small wave) is the correct call, and you should be prepared to defend it as such rather than apologize for it.

The hardest part of this exercise is often not picking the right R — it's defending "refactor" to a sponsor who hears the word and mentally translates it to "late." The honest answer is that refactor usually is slower than rehost in the near term, and the case for it has to be made on total cost and risk over the application's remaining life, not this quarter's velocity. If you can't make that case with numbers, don't propose refactor — propose rehost now and revisit later, and say so plainly.

Companions: [design-docs-adrs](../design-docs-adrs/_index.md), [backend-architecture-tradeoffs](../backend-architecture-tradeoffs/_index.md).

---

## Part 4 — Migrating the database: the hardest and most consequential piece

Of everything in a migration program, the database is where a mistake actually costs money and trust, not just schedule. Get comfortable with this section; it is the piece most likely to come up in technical depth on a call, and it is also the piece where course material ages fastest — Microsoft has retired three separate tools in this space within about a year of each other, so precision about what's current matters.

**Target selection.** For a SQL Server workload moving to Azure, you're choosing among three targets, and the choice is priced in compatibility, not just cost. Azure SQL Database is the fully managed, most PaaS-native option — least operational overhead, but the least compatible surface; things like SQL Agent jobs, cross-database queries, and CLR integration either don't exist or work differently. Azure SQL Managed Instance sits in the middle: near-complete SQL Server surface-area compatibility (SQL Agent, cross-database queries, CLR, Service Broker, linked servers with some caveats) with most of the operational benefits of PaaS — it exists specifically to make instance-level migrations low-friction. SQL Server on an Azure VM is effectively "rehost the database" — you keep full compatibility including things Managed Instance still doesn't support well (certain filestream configurations, for instance), at the cost of managing the OS and SQL Server instance yourself, same as on-prem. Walk through the specific features your source database actually uses — SQL Agent jobs, cross-database queries, CLR assemblies, linked servers, Service Broker, filestream — and let that feature list drive the target, not a default assumption that "PaaS is always better."

**Tooling — this is the part that has genuinely changed and where stale course material will burn you.** The Data Migration Assistant, the classic standalone desktop tool for assessing SQL Server upgrade and migration readiness, was retired July 16, 2025 — it is no longer downloadable, and its assessment functionality now lives in a Migration component built directly into SQL Server Management Studio (SSMS). Separately, and more disruptively, Azure Data Studio itself was retired February 28, 2026, taking its Azure SQL Migration extension down with it — so any guidance describing "use the Azure SQL Migration extension in Azure Data Studio" is now describing a dead workflow, full stop, even though it was the standard recommendation as recently as a couple of years before that retirement date.

The current, correct posture to describe on a call: use SSMS for assessment and migration tooling (this is where DMA's old job lives now); use Azure Database Migration Service (DMS) as the surviving backend migration service, which for many schema-and-data workflows now leans on Azure Data Factory with a Self-Hosted Integration Runtime under the hood; use VS Code with the MSSQL extension for the query and development work Azure Data Studio used to cover (it has picked up schema compare, a schema designer, IntelliSense, Git/CI-CD integration, and Copilot-assisted features — a genuine replacement, not a downgrade); and use Azure Arc together with Azure Migrate for estate-wide visibility across your SQL Server fleet. Naming Azure Data Studio as your migration tool on a call is the fastest way to signal you're working from outdated material.

**Offline versus online migration.** An offline migration takes the source down, migrates the data, and brings the target up — simple, but the downtime is the whole migration window, which is rarely acceptable for a transactional system a regulated firm depends on. Online (low-downtime) migration keeps the source live and readable/writable while the target is populated and kept in sync, with cutover compressed down to a short, controlled window at the end.

For low-downtime cutover specifically to Managed Instance, there are two current mechanisms, and the right frame is "two tools, chosen by tier and cutover tolerance," not "old tool versus new tool." **Log Replay Service (LRS)** keeps the source database fully online for both reads and writes while continuously replaying its transaction log against the target, and delivers a final cutover window under five minutes; it works across Managed Instance service tiers and is a reasonable default for most migrations. The **Managed Instance link** ("MI link") uses distributed Always On availability-group technology to replicate in near-real time; it was introduced in March 2022 and has matured since, and it is the only path that supports true online migration to the Business Critical tier, with a shorter and more predictable cutover than LRS. Pick LRS as your default, reach for MI link when you're targeting Business Critical or when cutover predictability matters more than simplicity.

Whichever path you use, migration is not finished when the data lands — validate it. Row counts per table are the cheapest check and the first thing to run. Per-table checksums (or a hash aggregate over key columns) catch content drift that row counts miss — same number of rows, wrong values. And beyond either, compute business control totals: total dollar value of open positions, count of open orders, sum of account balances — numbers a business owner would recognize as "off" even without understanding a checksum. A short example of the kind of check you'd actually run after a table copies over:

```sql
-- quick per-table sanity check: row count and a control total
SELECT COUNT(*) AS row_count, SUM(market_value) AS total_market_value
FROM dbo.Positions;
-- run the same query against source and target and diff the results
```

Keep licensing discussion qualitative on a call — Azure Hybrid Benefit and SQL Server licensing terms change often enough that quoting specifics will date you immediately. Describe the shape (you can often apply existing on-prem licenses toward Azure SQL costs under certain conditions) without quoting current rules as gospel.

Companions: [sql-server](../sql-server/_index.md), [database-migrations-schema-evolution](../database-migrations-schema-evolution/_index.md), [database-internals](../database-internals/_index.md).

---

## Part 5 — Migrating the application: .NET Framework to modern .NET

The other half of the technical core is getting the application itself off .NET Framework 4.x and onto modern .NET (formerly .NET Core). As of this guide, .NET 10 is the current long-term support release — released November 11, 2025, supported through November 14, 2028 — and it is the only sane target for new modernization work at this point in the guide's shelf life. .NET 8 and .NET 9 both reach end of support November 10, 2026, so recommending either as a fresh migration target is recommending an aging-out platform; and .NET 9 specifically was never an LTS release at all — it was a Standard Term Support (STS) release on an 18-month cycle, and it should never be the answer when someone asks "what should we target."

**Tooling shift — teach this explicitly, it's a genuine controversy.** For years the free, first-party path was the .NET Upgrade Assistant — a CLI tool and Visual Studio extension that analyzed a .NET Framework project and applied automated upgrade steps. That tool is being deprecated and de-emphasized: it still technically exists and can be re-enabled in Visual Studio 2026's options, but it ships disabled by default and is clearly being sunset. Its replacement is the GitHub Copilot app-modernization agent, bundled with Visual Studio 2026 (and VS 2022 17.14.16+), which analyzes a project, produces a step-by-step modernization plan, and applies automated fixes with more sophistication than the old tool. The catch, and the reason this is a real community controversy: the Copilot app-modernization agent is gated behind paid Copilot SKUs (Pro, Pro+, Business, Enterprise) — the free path that used to exist no longer exists in the same form. If you're estimating tooling budget for a modernization program, this is a genuine line item now, and a sponsor who assumes "the Microsoft tooling is free" is working from stale assumptions you should correct early, not discover mid-program.

**Mechanics that are mostly mechanical.** Converting `packages.config` to `PackageReference`, moving to the SDK-style `.csproj` format (shorter, implicit file globbing, easier to read), replacing `web.config`-based configuration with `IConfiguration` and the options pattern, and running the modern .NET analyzers to catch API surface that no longer exists. None of this is conceptually hard; it's the volume of small changes across a large codebase that takes time, which is exactly the kind of work the modernization agent is built to accelerate.

**Hard stops that need a rewrite, not a shim — know these cold, they come up constantly.**

- **Server-side WCF is not supported on modern .NET at all.** Your options are CoreWCF, a community-maintained compatibility layer that hosts WCF-shaped services on ASP.NET Core — treat it explicitly as a bridge to buy time, not a permanent architecture — or a full rewrite of the service surface to gRPC, ASP.NET Core Web API, or minimal APIs.
- **WebForms has no equivalent on modern .NET, period.** This is not a porting exercise; it's a front-end rewrite to Razor Pages, Blazor, or MVC. If a migration plan describes WebForms as something the upgrade tooling will handle, that plan is wrong.
- **AppDomains** have no direct equivalent. `AssemblyLoadContext` covers the assembly-isolation and unload use cases AppDomains were sometimes used for, but it does not replicate the full AppDomain security boundary or remoting model — if the old code leaned on AppDomains for isolation-as-a-security-boundary, that design needs to be rethought, not ported.
- **.NET Remoting** has no replacement path at all. Retire it and rebuild the communication on gRPC or an HTTP API.
- **`System.Drawing.Common`** became Windows-only starting with .NET 6 — it throws `PlatformNotSupportedException` on Linux, because it depends on the native `libgdiplus` library and Microsoft has explicitly declined to keep maintaining cross-platform support. The `EnableUnixSupport` compatibility switch is a stopgap some teams reach for; it is not a supported long-term answer and shouldn't be presented as one. The real replacements are SkiaSharp or ImageSharp (Six Labors). Worth a footnote if it comes up: a third party (Ice Tea Group) shipped a managed, cross-platform, API-compatible shim over ImageSharp in November 2025 — useful to know exists as a drop-in option, but it's not a first-party Microsoft recommendation.

**Hosting arc.** An application successfully rewritten to cross-platform ASP.NET Core has real options: App Service (Linux) or Azure Container Apps, both good, both cost-efficient, both Linux-native. An application that keeps IIS-specific modules, full-framework dependencies, COM interop, or Windows-authentication quirks it can't shed does not have that option — its home is App Service using Windows Containers, plain Windows VMs, or AKS with Windows node pools. Say this negative explicitly if it comes up, because it's a common and expensive mistake: **Azure Container Apps does not support Windows containers, and Microsoft's own roadmap gives no commitment that it ever will.** Don't let a plan assume Container Apps is a landing spot for an unported Windows-dependent workload; it isn't, and there's no timeline for it becoming one.

A few smaller but real migration items round this out: in-process session state (`InProc` session mode) doesn't survive a move to a horizontally-scaled, stateless hosting model — plan for a distributed session store (Redis, SQL) before scaling out. File-system and registry assumptions baked into legacy code (hardcoded paths, registry reads for config) need to be found and replaced with configuration and, where actual file storage is needed, something like Azure Files or Blob Storage. And a classic Windows Service, running as a background daemon on the box, maps cleanly onto a `BackgroundService` in modern .NET's hosted-service model once it's decoupled from Windows-specific service-control APIs.

Companions: [csharp-dotnet](../csharp-dotnet/_index.md), [iis](../iis/_index.md), [docker](../docker/_index.md).

---

## Part 6 — Identity, networking, and hybrid connectivity

None of the application and database work in Parts 4 and 5 matters if the migrated pieces can't actually reach each other, or reach the systems still sitting on-prem. This is the plumbing layer, and it's the layer most likely to surface a problem nobody anticipated, because it's invisible until it breaks.

**Identity.** On-prem, most enterprise applications authenticate against Active Directory, often transparently via Kerberos or Windows Authentication baked into IIS. The cloud identity counterpart is Microsoft Entra ID (formerly Azure Active Directory), and getting from one to the other usually runs through directory synchronization (keeping Entra ID's user and group objects in sync with on-prem AD) and hybrid join (letting devices and, in some configurations, authentication flows span both). The thing to say plainly on a call: Kerberos and Windows Authentication do not simply follow an application to a PaaS target. A web app that relied on IIS doing transparent Windows Authentication against AD, moved to App Service, loses that mechanism — it needs a real reauthentication strategy, whether that's Entra ID-based auth, a claims-based token flow, or, when an application genuinely cannot be changed to stop depending on classic domain semantics, Microsoft Entra Domain Services, which provides a managed, domain-compatible service inside Azure for exactly that gap case.

Beyond user authentication, service-to-service identity has its own migration: domain service accounts (a SQL Server service running under a domain account, a scheduled task running as a service account) map to managed identities in Azure — an identity Azure manages for you, with no password to leak or rotate manually. But every downstream permission that service account used to have is a separate grant that has to be recreated deliberately: SQL access, storage access, queue access, whatever the next service down the chain needs. Each is its own grant, its own test, and its own way to silently fail only once you're in production and something the old account could reach, the new managed identity can't yet.

**Network connectivity.** Getting the on-prem network and the Azure virtual network talking to each other during the hybrid period usually comes down to a site-to-site VPN (cheaper, simpler, higher latency, lower throughput ceiling) or Azure ExpressRoute (a private, dedicated circuit — more expensive, more predictable, higher bandwidth). In most organizations this choice belongs to the network team, not the application migration team — know the tradeoff well enough to have an informed opinion.

**Private Endpoints and the DNS problem.** Using Private Endpoints to expose an Azure PaaS resource (a SQL Managed Instance, a storage account) only on your private network rather than the public internet is good security practice, but it creates a name-resolution problem that trips up almost every team encountering it for the first time: the resource's DNS name needs to resolve to the private IP from inside Azure, and often needs to resolve the same way from on-prem clients too. This means standing up Azure Private DNS zones, potentially conditional forwarders on your on-prem DNS servers, and living with split-horizon DNS — the same name resolving differently depending on where the query originates. The classic bug: it works from every VM inside Azure and doesn't work from the office, and the reason is a missing conditional forwarder, not a code problem — chase this symptom in that order.

**Firewalls and change control.** Network Security Groups (NSGs) filtering traffic at the subnet or NIC level, route tables steering traffic paths, and firewall change tickets going through a change-control process with its own lead time — days, sometimes weeks in a heavily regulated firm — are real blockers to plan around, not surprises to discover the week of cutover. Submit firewall change requests as soon as you know what ports and paths you'll need.

**The hybrid period changes application behavior, not just topology.** While an application's components are split across on-prem and Azure — often the majority of a program's duration — every call that used to cross a backplane at fractions of a millisecond now crosses a hybrid link at maybe 15 milliseconds. A chatty ORM issuing two hundred round trips to build one page was invisible on a 0.2ms LAN and becomes a genuinely different, much slower application over a hybrid connection. This is a real cause of "it was fine before, now it's slow" complaints, and the fix is almost never "make the network faster" — it's reducing round trips.

A useful exercise worth doing, and worth describing if asked how you'd approach this: draw the packet path. User, to application, to database, to whatever on-prem service the application still depends on — name every hop, every name-resolution step, every firewall it crosses. Doing this on paper before cutover surfaces missing DNS entries and firewall rules while they're still cheap to fix.

Companions: [web-auth](../web-auth/_index.md), [authorization](../authorization/_index.md), [secrets-management](../secrets-management/_index.md), [distributed-systems](../distributed-systems/_index.md).

```mermaid
flowchart LR
    U[User] --> APP[App on Azure]
    APP -->|private endpoint + DNS zone| DB[(SQL Managed Instance)]
    APP -->|VPN or ExpressRoute| ONPREM[On-prem dependency]
    ONPREM -->|conditional forwarder| DNS1[On-prem DNS]
    APP -->|private DNS zone| DNS2[Azure Private DNS]
```
*Caption: the packet-path exercise — every hop, every name resolution step, every firewall crossing, drawn before cutover.*

---

## Part 7 — The strangler fig and incremental modernization

Sometimes rehosting a whole application in one cutover isn't an option — the system is too large, too critical, or too continuously in use to take offline, and rewriting it wholesale before cutting over is too risky to attempt in one shot. The strangler fig pattern (named for the vine that grows around a host tree and gradually replaces it) is the answer: you front the old and new implementations with a facade, route traffic between them piece by piece, and gradually "strangle" the old system down to nothing while it keeps running the whole time.

The facade is a routing layer sitting in front of both implementations — a reverse proxy, Azure Application Gateway, Azure Front Door, or a simple in-process router inside the application itself, depending on scale and how much of the app you control. Routing decisions get made on some combination of request path (`/checkout` goes to the new service, everything else stays on the old monolith), tenant (this client is on the new path, that one isn't yet), user cohort (a percentage of traffic, or a named beta group), or header (an internal testing header routes to the new path for verification before any real user sees it).

Choosing what to extract first matters more than almost anything else in this pattern. A good seam is a bounded capability with a narrow data footprint and a clear, single owner — something you can pull out, reimplement, and cut traffic to without needing five other teams to coordinate. The anti-seam is the opposite: a capability with heavy shared data, especially shared database tables written by multiple parts of the system. Extract that and you don't get one clean new service — you get two services now forced to coordinate on every write to data they both still touch, which is strictly worse than the monolith you started with. If you can't describe a seam's data boundary cleanly in one sentence, it's probably the wrong seam to start with.

During the extraction, you are running two implementations of the same behavior concurrently, and both have to stay correct the whole time — including any shared state and any database tables both versions still write to during the overlap. Plan explicitly for that overlap period to be long, because it usually is: the system is genuinely more complex during the overlap than before you started or after you're done. Underestimating how long "for a while" lasts is one of the most common planning mistakes here.

The control surface for all of this is feature flags, dark launches (running the new path silently, with output discarded or only compared, never shown to a user), and progressive rollout — moving from zero traffic, to a small percentage, to a larger percentage, to all traffic, with the ability to dial back to zero instantly if something looks wrong.

Watch for three anti-patterns specifically. The distributed monolith, born from a bad seam choice — two deployable units still deployed and reasoned about together, giving you the operational cost of microservices with none of the independence benefit. The facade that becomes permanent infrastructure — the routing layer meant as temporary scaffolding is still there years later because nobody scheduled its removal, quietly adding latency and maintenance burden forever. And the migration that runs out of political capital at sixty percent — the early wins got the program funded and trusted, the remaining forty percent is the hardest and least glamorous part, and by the time it's due the sponsor has moved on and the budget dries up.

Know when to stop, deliberately, rather than by attrition: once the remaining strangled portion of the old system is stable, cheap to run, and functionally fine as-is, that's a legitimate place to declare the strangler-fig effort complete and leave the remainder alone — this is the Retain call from Part 3, arrived at mid-program instead of during initial assessment. And take the early wins seriously as political currency, not just technical progress: a visible early success is what buys the budget and patience for the harder seams later, and that matters more to whether the program survives than any individual architectural decision does.

Companions: [domain-driven-design](../domain-driven-design/_index.md), [microservices](../microservices/_index.md), [feature-flags-and-entitlements](../feature-flags-and-entitlements/_index.md), [cloud-design-patterns](../cloud-design-patterns/_index.md).

```mermaid
flowchart TB
    Client --> Facade["Facade / Router\n(App Gateway, Front Door,\nor in-process)"]
    Facade -->|path/tenant/cohort/header| Old[Legacy monolith]
    Facade -->|extracted traffic| New[New extracted service]
    Old -.->|shared tables, overlap period| DB[(Shared database)]
    New -.->|shared tables, overlap period| DB
```
*Caption: strangler-fig routing — the facade splits traffic while both implementations stay correct against shared data during the overlap.*

---

## Part 8 — Data safety, dual-run, and reconciliation

Everything in this section exists to answer one question with evidence instead of hope: how do you know the migration actually worked, beyond "the dashboard is green and nobody's complained yet"? In a regulated wealth-management context this isn't a nice-to-have — it's frequently the single most valuable artifact the migration produces, because it's what you'd show an auditor or a nervous CFO who wants proof, not a demo.

**Dual-write** means writing every change to both the old system and the new system during a transition period, so both stay populated and comparable. It sounds safe and is actually one of the riskier patterns here, because two writes are not a transaction — if the first write succeeds and the second fails, you now have divergent state with no built-in mechanism to notice. Watch specifically for partial writes (one side updated, one side not), ordering problems (writes arriving at the two systems in different sequence under concurrency), and idempotency gaps (a retried write applying twice on one side and once on the other). **Dual-read with comparison** is often the safer companion or alternative: read from both systems and diff the results, without necessarily writing to both, which sidesteps the two-writes-aren't-a-transaction problem entirely for the read path.

**Shadow traffic** takes this further on the read side: replay real production read requests against the new system in parallel with the old one, and diff the responses — without ever exposing the new system's output to an actual user. This is how you build confidence in a new system's correctness against real-world query patterns before it's ever load-bearing.

**Reconciliation is a deliverable, not an afterthought** — scope, build, and schedule it like any other feature, not something improvised the week before cutover. Row counts are the cheapest layer. Per-table checksums catch content-level drift that row counts miss. Business-level control totals — total value of open positions, total market value across a portfolio, count of open orders — are the layer a business owner actually trusts, and they often catch a subtle bug the lower layers miss (say, a currency conversion applied twice on one side). Run all three on a schedule, repeatedly — a reconciliation that passes once at go-live and is never run again gives you no signal about drift that develops afterward.

**Define tolerance before you measure, not after.** Decide in advance which differences are expected and acceptable — timestamp formatting differences, identity-column seed value differences between old and new systems, floating-point formatting artifacts — and which differences represent a real break. Critically, get that expected-difference list signed off by the actual business owner before reconciliation runs, not after you've already seen the numbers. A tolerance defined after seeing a discrepancy is not a tolerance, it's a rationalization for a result you didn't want to explain — and everyone in the room will eventually recognize the difference, especially an auditor.

**The rollback plan** needs to be written down and rehearsed before cutover, with a pre-committed trigger condition and a named owner responsible for pulling it — not a vague understanding that "we could roll back if we had to." And your backups on the target platform need to have actually been restored at least once, with a measured restore time you can quote, before you trust them as your safety net — an untested backup is a hope, not a plan.

The failure mode to fear most here isn't a corrupted migration — those tend to get noticed. It's an undetected one: dashboards showing green because they measure availability (is the service up) rather than agreement (does the new system's data match the old one's), with the actual discrepancy surfacing at quarter-end, after the source system has already been decommissioned and there's nothing left to reconcile against. That is the single worst outcome in this entire guide, and reconciliation run on a schedule, with business-level control totals, is the concrete defense against it.

Companions: [zero-downtime-operations](../zero-downtime-operations/_index.md), [test-data-management](../test-data-management/_index.md), [testing-strategy](../testing-strategy/_index.md), [privacy-compliance-law](../privacy-compliance-law/_index.md).

```mermaid
flowchart LR
    Prod[Production reads] --> Old[Old system]
    Prod -.shadow traffic.-> New[New system]
    Old --> Diff{Diff / reconcile}
    New --> Diff
    Diff -->|within signed-off tolerance| OK[Pass]
    Diff -->|outside tolerance| Alert[Escalate before cutover]
```
*Caption: shadow traffic and reconciliation — comparing, not just running, before the source is ever decommissioned.*

---

## Part 9 — Cutover: the runbook

Cutover is where every other part of this guide either pays off or gets exposed. Everything up to this point was preparation; this is the part where the preparation is spent.

The runbook is the single artifact that matters most here, and it has a specific shape: every step numbered, timed, and owned by a named person, with a verification check after each step — and no step whose instruction is simply "migrate the database." That instruction is not a step, it's a category containing dozens of steps, each needing its own number, owner, and way to confirm it actually happened before the next one starts.

Rehearse the runbook against production-like data, more than once, and keep rewriting the timing based on what actually happened in rehearsal rather than what you originally estimated. Run it until the timings stop moving between rehearsals — that's the signal the plan reflects reality rather than optimism. A runbook built entirely from estimates and never rehearsed is a guess wearing a schedule's clothing.

Negotiate the change freeze — the window during which no unrelated changes land on the systems involved — early and explicitly; a "small unrelated hotfix" landing on the source system mid-cutover is a classic way to invalidate your carefully rehearsed timing.

The go/no-go meeting needs its attendees and decision criteria decided and written down before the meeting happens, not during it — if the bar for "go" gets argued live in the room, it will get argued down under pressure by whoever wants to proceed most badly.

The cutover sequence itself follows a consistent shape: **quiesce** (stop new writes to the source, in a controlled way, communicated in advance), **final sync** (the last data movement, however small, closing the gap between source and target), **flip** (the actual switch — DNS change, connection string change, load balancer reroute, whatever the mechanism is), **verify** (run the reconciliation checks from Part 8, for real, against the live cutover, not a rehearsal), and **open** (let traffic and users back in). Lower DNS TTLs days ahead of the cutover window, not the day of — a long-cached TTL means your "flip" doesn't actually take effect everywhere for however long that TTL was set, which quietly extends your outage window in a way that's invisible until someone notices.

Have a comms plan that includes what gets told to the client or end user, not just internally — a wealth management client whose portal is unavailable for a planned window needs a plausible, honest, calm message, decided in advance, not improvised by whoever picks up the phone.

The rollback trigger has to be an observable condition attached to a clock, decided in advance — "if the control total does not match by 4:00 AM, we roll back" — never a judgment call made in the moment at 3 AM. By that hour everyone in the room has sunk-cost brain: hours invested, adrenaline, and the natural desire to believe it'll resolve itself in twenty more minutes. A pre-committed, observable trigger is the only thing that reliably overrides that instinct.

Be honest about zero-downtime claims. Some patterns genuinely deliver near-zero downtime — MI link and Log Replay Service from Part 4 are real examples. Others are marketed as zero-downtime and are actually low-downtime with careful sequencing; say which is which.

Have a pre-written decision tree for the moment you're two hours into a four-hour cutover window and running behind — what gets cut, what gets extended, who makes that call, and under what condition you invoke rollback instead of pushing forward. Writing this before you're in that position, tired and under pressure, is the whole point.

And the days after cutover matter as much as the cutover itself. The real bugs tend to surface after go-live, not during it — the month-end job, the quarterly report, the integration that only fires on the fifteenth. A migration is not done at go-live; it's done after the first full cycle of every batch process the migrated system runs.

Composure under pressure is a technical skill in this phase, not a soft one — the goal of a well-run cutover is for it to be boring, and boring is a genuine engineering achievement here, not a lack of ambition.

Companions: [release-management](../release-management/_index.md), [incident-response](../incident-response/_index.md), [sre-reliability-engineering](../sre-reliability-engineering/_index.md).

```mermaid
sequenceDiagram
    participant Src as Source system
    participant Team as Cutover team
    participant Tgt as Target system
    Team->>Src: Quiesce (stop new writes)
    Team->>Tgt: Final sync
    Team->>Team: Verify sync complete
    Team->>Tgt: Flip (DNS / connection string)
    Team->>Tgt: Verify (reconciliation checks)
    Team->>Team: Go/no-go against pre-written trigger
    Team->>Src: Open traffic (or roll back)
```
*Caption: the cutover sequence — quiesce, sync, flip, verify, open — each step timed, owned, and checked.*

---

## Part 10 — Program-level judgment

Everything so far has been about executing one application's migration well. This part is about sequencing an entire portfolio, which is a different skill and the one that separates senior contributors on these programs from everyone else.

**Wave planning** groups applications for migration together based on real dependency clusters discovered in Part 2 — not whatever order a spreadsheet happens to sort them in. Applications that talk to each other constantly, or share a database, generally need to move in the same wave or a carefully sequenced order; splitting them across waves without a real plan for the interim hybrid state (Part 6) invites the "chatty call over a hybrid link" problem described there.

**Pilot selection** deserves real thought. A good pilot is visible enough that success earns the program credibility, small enough to survive rough edges without becoming a program-ending disaster, and owned by a sponsor who genuinely wants it to succeed. An early, visible win is worth more politically than its technical size suggests — it buys patience and budget for every harder wave that follows.

**Landing zones are a prerequisite, not a parallel workstream** — the platform has to exist before applications can land on it, and treating landing-zone work as something that can happen "alongside" the first application wave is a common, expensive scheduling mistake. Use current vocabulary: a platform landing zone (typically one per Microsoft Entra tenant) provides the shared foundation — management groups, subscription topology, policy guardrails, tagging enforcement from day one — and application (or workload) landing zones sit on top of it, one per workload, inheriting that foundation. Older material sometimes uses "core" or "shared services" for the platform landing zone; recognize the correspondence but use the current terms out loud.

The **Cloud Adoption Framework (CAF)** describes the lifecycle this sits inside: Strategy, Plan, Ready, Adopt, Govern, Secure, Manage. Landing zones live inside the Ready stage — the output of getting ready to adopt, not a separate initiative next to the program.

The **Well-Architected Framework's five pillars** — Reliability, Security, Cost Optimization, Operational Excellence, and Performance Efficiency — are most useful as a design-review instrument applied during architecture and migration-plan reviews, asking "how does this decision hold up against each pillar," rather than a static checklist ticked once at the end. (Worth a one-liner if AI workloads come up: an Azure AI Landing Zone pattern now exists, built explicitly on CAF and WAF, for organizations standing up AI-specific infrastructure.)

**Cost is an ongoing operational discipline, not a one-time projection.** It needs a named owner after the migration program itself disbands — the direct fix for the "lift and shift now, optimize later" trap from Part 1, where nobody owned the optimization phase and the bill just sat there. Reserved capacity commitments and hybrid licensing benefits are worth knowing exist, described qualitatively — the specific terms and rates change often enough that quoting them precisely will date you.

**When not to modernize:** a stable, cheap, low-change application is not automatically a modernization candidate just because it happens to be old. Age alone isn't a business case — this is the Retain call from Part 3 again, showing up at the program level as a discipline rather than a one-off decision: resist the urge to touch something just because you can.

**How to be useful in your first two weeks on an inherited migration program:** find the specific applications the existing plan is wrong about — the one classified as low-criticality that's actually load-bearing, the one assumed independent that's actually tightly coupled to three others, the dependency the discovery tooling missed. Don't walk in and rewrite the whole plan; that reads as arrogance and ignores context you don't have yet. Flagging the two or three places where the plan doesn't match reality is more useful and more credible than a wholesale redesign.

**The honest timeline conversation** — when the schedule is genuinely at risk — needs to happen in month two of a program, with evidence, real options, and an actual recommendation, not a vague "we might be a bit behind." Delivered early with a data-backed case, it reads as leadership. Delivered in month nine, after the countdown from Part 1 has nearly run out, it reads as an excuse — same information, radically different reception, purely from timing.

Companions: [estimation](../estimation/_index.md), [engineering-communication](../engineering-communication/_index.md), [cloud-cost-finops](../cloud-cost-finops/_index.md), [processes](../processes/_index.md).

---

## Closing: talking about this on a call, honestly

You have not run an enterprise Azure migration program end to end. Do not claim you have. What you can say honestly, and what should carry real weight if said well: you understand the full shape of this work — discovery, the 6 R's, database migration mechanics and current tooling, .NET Framework modernization boundaries, the strangler fig, reconciliation discipline, and cutover — well enough to be useful on day one without needing the fundamentals explained to you, and you have direct, transferable experience with the pieces that actually make up the job: C#/.NET application code, SQL Server and query-level work, and the careful, staged, verify-before-you-proceed thinking a cutover runbook and a reconciliation pack both demand.

The honest move on a call is to name the adjacency plainly rather than overclaiming or underselling it. If asked directly whether you've done a cloud migration before, don't imply you have when you haven't — and don't undersell real, relevant strength out of excessive caution either. Something like: "I haven't run a full Azure migration program, but I've spent years in C#/.NET and SQL Server, and the actual mechanics here — assessing a database for compatibility, thinking through what breaks when a WCF service or WebForms app has to move, being disciplined about verification before a cutover — those are muscles I already have. What I'd need to pick up fast is the Azure-specific tooling and the program-level rhythm of a project this size, and I learn tools quickly when the underlying reasoning isn't new to me." That's true and also a strong answer, and it holds up under a follow-up question, which an inflated claim never does.

Where you can go deeper: the database section (Part 4) and the .NET modernization section (Part 5) are where your existing SQL Server and C# depth genuinely overlaps with the job — be ready to talk through a specific compatibility question (CLR, linked servers, a WCF service) with real fluency. The organizational judgment in Parts 1, 3, 7, and 10 — why lift-and-shift stalls, why Retire is underused, why a bad seam creates a distributed monolith, how to be useful in the first two weeks of an inherited program — is where you can show senior-level thinking without direct migration-program mileage, because that judgment transfers from any complex, high-stakes engineering context you've actually worked in. Lean on real specifics from your own background that rhyme with this work rather than reaching for this guide's vocabulary as if it were your own war story. The vocabulary is a study aid. Your actual experience is the answer.
