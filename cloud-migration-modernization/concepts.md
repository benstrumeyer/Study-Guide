# Concepts — Cloud Migration & Application Modernization

This is a guide about **the work**, not about a product. A migration program is a piece of applied engineering wrapped in a much larger piece of applied organizational politics: somebody above you signed a datacenter exit, somebody beside you owns an application nobody has documented since 2014, and somebody below you is going to be paged at 3am on cutover night. The technical skill is necessary and insufficient. What separates a person who is useful on a migration from a person who is merely present is the ability to look at a portfolio of inherited applications and say, with defensible reasoning, *this one we retire, this one we lift as-is, this one we take apart over six months, and here is the order, and here is what we do when it goes wrong.*

The reasoning here is cloud-general. The 6 R's, discovery and dependency mapping, the strangler fig, dual-run reconciliation, cutover discipline — those transfer to any cloud, any decade. The worked examples are deliberately **Azure and .NET**, because that is the engagement this guide is written for: on-prem Windows/IIS/.NET Framework applications and SQL Server databases inside a regulated wealth-management firm, moving into Azure. Where a concept has an AWS analogue, you'll get a parenthetical, not a comparison chapter.

One vocabulary warning before you start, because it will make you look sloppy in a room: **Microsoft uses six R's. AWS uses seven.** AWS added *Relocate* (VMware-style infrastructure moves). Microsoft's own guidance does not use that term for Azure-native migrations. If you have read the [AWS guide](../aws/_index.md), do not carry Relocate across.

**Companion guides.** This guide leans hard on others and does not repeat them: [SQL Server](../sql-server/_index.md) and [database migrations & schema evolution](../database-migrations-schema-evolution/_index.md) for the data tier; [zero-downtime operations](../zero-downtime-operations/_index.md) for cutover mechanics; [C#/.NET](../csharp-dotnet/_index.md) and [IIS](../iis/_index.md) for the application tier; [cloud-native architecture](../cloud-native-architecture/_index.md), [cloud design patterns](../cloud-design-patterns/_index.md), and [cloud cost & FinOps](../cloud-cost-finops/_index.md) for the target state; [web auth](../web-auth/_index.md) and [secrets management](../secrets-management/_index.md) for identity plumbing; [risk management](../risk-management/_index.md), [estimation](../estimation/_index.md), and [engineering communication](../engineering-communication/_index.md) for the half of the job that isn't code. Start with [the rubric](./rubric.md), read [the high-level lesson](./high-level-lesson.md) for the shape of it, keep [the dictionary](./dictionary.md) open, and use [tools](./tools.md) and [debug](./debug.md) as references rather than reading them front to back.

---

## Rung 1 — [Beginner] Why organizations migrate, and what actually goes wrong

**Cluster:** The stated driver versus the real driver. Datacenter lease expiry, hardware refresh cycles, licensing pressure, capacity ceilings, disaster-recovery gaps, an acquisition, a regulator's comment, or an executive who wants "cloud" on a board slide. The gap between the business case as written and the constraint as lived. Why "lift and shift now, optimize later" is a reasonable strategy that almost always stalls at *later*, and what makes the difference. The external shape of a migration program: waves, a landing zone workstream, an application workstream, a data workstream, a network workstream, and a program manager holding a spreadsheet you will come to know intimately.

**Handle:** For any application you can name, write three sentences: what would actually happen to the business if this app were unavailable for a working day, who would be the first person to notice, and what the real reason is that it is on the migration list. If you cannot answer the third one honestly, you have found the first thing to go ask about.

Migrations fail in ways that have almost nothing to do with the cloud. They fail because the deadline was set by a lease expiry before anyone did discovery, so the plan is a countdown rather than a sequence. They fail because "lift and shift then optimize" moves the cost problem into a monthly bill nobody owns, and the optimization budget was never separately funded, so the organization now pays cloud prices for datacenter architecture and concludes cloud is expensive. They fail because a single undocumented nightly job on a server nobody inventoried was feeding a report the compliance team files quarterly.

Understanding this from the outside — before you touch a tool — is what lets you ask useful questions in week one instead of month four. A migration is a *change program with a technical payload*. If you only see the payload, you will be surprised by everything that actually determines the outcome. See [risk management](../risk-management/_index.md) and [occupational hazards](../occupational-hazards/_index.md).

→ [L01](./lessons/L01-why-migrate-what-goes-wrong.md)

---

## Rung 2 — [Novice] Discovery and assessment — you cannot migrate what you cannot see

**Cluster:** Building an application inventory that is more than a spreadsheet of server names. Agent-based versus agentless discovery. The Azure Migrate appliance: what it collects from VMware/Hyper-V/physical/AWS/GCP estates, performance-history-based right-sizing, readiness reporting, and cost projection. Dependency mapping — network-flow-based and its blind spots. The undocumented integrations that bite: scheduled tasks, file drops on a share, a linked server, a hard-coded IP, an SSIS package, a service account with a password last rotated by someone who left. Classifying every application on two axes: business criticality and technical fitness for the cloud.

**Handle:** Take one application and produce a one-page fact sheet: hosts, runtime versions, inbound and outbound dependencies, data stores, authentication mechanism, batch jobs, and named business owner. Then go find one thing on it you got wrong. There will be one.

Discovery is the rung where over-confidence is most expensive and most invisible. Tooling gives you an excellent picture of *servers* and a mediocre picture of *applications*. Azure Migrate will tell you a VM talks to port 1433 on another VM; it will not tell you that the connection is a linked server used by exactly one month-end process, which is precisely the fact that will blow up your wave plan. Automated discovery is the floor, not the ceiling — the ceiling is a human conversation with the person who has run the thing for nine years.

The classification step is where discovery turns into a plan. Business criticality decides your tolerance for downtime and how much reconciliation rigor you need. Technical fitness decides which of the 6 R's is even available. Without both, every subsequent decision is a guess. Note also that the current Azure Migrate hub has grown beyond servers — Azure Files assessments for SMB/NFS share planning and SAP system discovery have landed in recent releases — and that **Movere, the separately acquired discovery service, was retired in March 2024**; discovery now lives in the Azure Migrate appliance. See [reading codebases](../reading-codebases/_index.md) for the same skill pointed at source.

→ [L02](./lessons/L02-discovery-and-assessment.md)

---

## Rung 3 — [Novice] The 6 R's as a real decision, not a slide

**Cluster:** Rehost, replatform, refactor/re-architect, repurchase, retire, retain — Microsoft's six, and the historical lineage (Gartner's five in 2010, AWS's six in 2016, AWS later reaching seven with Retain and Relocate; Azure stayed at six). How to actually pick per application rather than per portfolio. The decision inputs: remaining useful life, rate of change, coupling, licensing exposure, team capability, and the deadline you were handed. Why *retire* is routinely the highest-ROI outcome and almost nobody proposes it. Why *retain* is a legitimate engineering answer and not a failure. Documenting and defending the choice to a business sponsor who has heard the word "refactor" and thinks it means "late".

**Handle:** Take five applications from an inventory and assign an R to each, with a two-line written justification and the one fact that would change your mind. Then present the retire recommendation to someone and survive the conversation.

The 6 R's are trivially memorized and routinely misapplied. The common failure is portfolio-level uniformity: a program declares "we are rehosting everything" because it is schedulable, and inherits a decade of on-prem architecture into a metered environment. The opposite failure is a program that declares "we are modernizing" and discovers eighteen months later that it has rewritten four applications and moved none.

The rung exists because the R is the *contract* between engineering and the business. Rehost buys speed and defers cost. Refactor buys running cost and agility and spends calendar. Repurchase changes the org's process, not just its infrastructure, and that is a business decision wearing an engineering hat. Retire is free capacity — every app you kill is one you never migrate, never test, never cut over, never pay for — and it is under-proposed because nobody gets credit for deletion and someone always says "but what if we need it." Learn to make that case with data: last login, last write, last invocation. See [design docs & ADRs](../design-docs-adrs/_index.md) and [backend architecture tradeoffs](../backend-architecture-tradeoffs/_index.md).

→ [L03](./lessons/L03-six-rs-real-decision.md)

---

## Rung 4 — [Intermediate] Migrating the database — the hardest and most consequential piece

**Cluster:** Choosing a target: Azure SQL Database, SQL Managed Instance, or SQL Server on an Azure VM — and what each one costs you in compatibility (SQL Agent, cross-database queries, CLR, linked servers, Service Broker, filestream). Compatibility assessment on the **current** tooling: the Data Migration Assistant retired July 2025 and the assessment now lives in the **SSMS migration component**; Azure Data Studio and its Azure SQL Migration extension retired February 28, 2026, so any guidance you read describing that path is stale. Azure Database Migration Service (DMS) as the surviving backend service, with Azure Data Factory and a Self-Hosted Integration Runtime behind the schema+data workflows. Offline versus online migration. **Log Replay Service** (source stays online, continuous log replay, sub-five-minute cutover) versus the **Managed Instance link** (distributed Always On availability groups, near-real-time, the only online path to the Business Critical tier) — two tools, chosen by tier and cutover tolerance. And then the part that matters most: proving that what arrived equals what left.

**Handle:** Run an assessment against a real SQL Server, read the blocking findings rather than the summary, pick a target tier with a written reason, and write the reconciliation queries — row counts, checksums per table, and a business-level control total — that you would run at cutover.

This is the rung where a mistake is permanent. An application you migrate badly can be rolled back. A dataset you migrate badly and then accept writes against for two days cannot. In a regulated firm — a wealth manager, say, where every transaction is a client's money and a reportable record — "we lost a few rows" is not an incident, it is a regulatory event.

The tooling churn here is genuinely disorienting and worth learning precisely, because it is a live differentiator: most course material and most engineers still reach for DMA and Azure Data Studio, both of which are now gone. The defensible current posture is **SSMS for assessment and migration tooling, Azure DMS for the service, VS Code with the MSSQL extension for query and development work, Azure Arc and Azure Migrate for the estate view, and LRS or MI link for low-downtime cutover to Managed Instance.** Depth on the underlying mechanics lives in [SQL Server](../sql-server/_index.md), [database migrations & schema evolution](../database-migrations-schema-evolution/_index.md), and [database internals](../database-internals/_index.md).

→ [L04](./lessons/L04-migrating-the-database.md)

---

## Rung 5 — [Intermediate] Migrating the application — .NET Framework to modern .NET

**Cluster:** What "modernization" concretely means for most of this work: getting a .NET Framework 4.x app onto modern .NET. Target selection — **.NET 10 is the current LTS** (released Nov 2025, supported through Nov 2028) and **.NET 8 and .NET 9 both end support Nov 10, 2026**, so .NET 10 is the only sane new target; .NET 9 was never LTS. The tooling shift: the free **.NET Upgrade Assistant is being deprecated and de-emphasized** in favor of the **GitHub Copilot app-modernization agent** shipped with Visual Studio, which is gated behind paid Copilot SKUs — a genuine controversy and a real budget gotcha. `packages.config` to `PackageReference`, SDK-style csproj, `web.config` to `IConfiguration`, and the analyzers that tell you what breaks. The hard stops that need a rewrite and not a shim: **WCF server-side** (CoreWCF as an explicit bridge, or rewrite to gRPC / ASP.NET Core Web API), **WebForms** (no equivalent exists — a front-end rewrite to Razor Pages, Blazor, or MVC), **AppDomains** (`AssemblyLoadContext` covers isolation, not the security/remoting model), **.NET Remoting** (retire), and **System.Drawing.Common**, Windows-only since .NET 6, replaced by SkiaSharp or ImageSharp. Hosting: App Service, containers, or VMs — and the hard negative that **Azure Container Apps does not support Windows containers and has no roadmap commitment to.** In-proc session state, file-system and registry assumptions, and Windows Services becoming background workers.

**Handle:** Take one .NET Framework project, convert it to SDK-style, run the analyzers, and produce a categorized list: ports cleanly / needs work / must be rewritten. Then estimate the third category honestly.

The reason this rung is intermediate rather than advanced is that the mechanics are learnable in a week. The reason it defeats people is that the mechanics are only the visible half. The invisible half is the dependency you cannot upgrade because it is a vendor DLL, the COM interop that pins you to Windows, the "temporary" file share the app writes to, and the authentication model that assumes the process runs as a domain account.

The hosting decision follows directly from those findings. An app rewritten to ASP.NET Core and genuinely cross-platform can target App Service (Linux) or Container Apps. An app that keeps IIS-specific modules, full-framework dependencies, COM interop, or Windows-authentication quirks belongs on **App Service Windows Containers, or a Windows VM, or AKS with Windows node pools** — never Container Apps. Getting that negative wrong wastes a sprint and some credibility. See [C#/.NET](../csharp-dotnet/_index.md), [IIS](../iis/_index.md), and [Docker](../docker/_index.md).

→ [L05](./lessons/L05-migrating-the-application.md)

---

## Rung 6 — [Intermediate] Identity, networking, and hybrid connectivity

**Cluster:** The plumbing that decides whether the migrated app can talk to anything at all. On-prem Active Directory to **Microsoft Entra ID** (formerly Azure Active Directory): synchronization, hybrid join, Kerberos and Windows Authentication that does not follow the app to PaaS, and Entra Domain Services when it must. Service accounts to **managed identities**, and the SQL-side grants that follow. Site-to-site VPN versus ExpressRoute and why the choice is usually the network team's, not yours. Private Endpoints, and the DNS resolution problem they create — private DNS zones, conditional forwarders, and split-horizon resolution that works from Azure and not from the office, or the reverse. NSGs, route tables, firewall change tickets, and the lead time on each. The hybrid period, when half the system is in each place and every call crosses a boundary that used to be a backplane.

**Handle:** Draw the actual packet path for one call — user to app to database to the on-prem service it still depends on — naming every hop, every name-resolution step, and every firewall that must permit it. Then find the hop you forgot.

This rung produces the largest gap between "the migration is done" and "the migration works". Applications that ran happily on a flat corporate LAN with implicit Windows Authentication and unrestricted internal routing arrive in an environment where every one of those assumptions is now an explicit, ticketed, audited configuration. Nothing about this is intellectually hard. All of it is slow, cross-team, and on the critical path, which is why it is the most common cause of a slipped cutover date.

Identity is the sharpest edge. Windows Authentication is not a thing you carry to App Service; the migration from a domain service account to a managed identity changes how the app authenticates to SQL, to storage, to queues, and to the next service along — and each of those is a separate grant, a separate test, and a separate way to be broken in production only. Latency is the second edge: a chatty ORM that made two hundred round trips over a 0.2ms LAN is a different application over a 15ms hybrid link. See [web auth](../web-auth/_index.md), [authorization](../authorization/_index.md), [secrets management](../secrets-management/_index.md), and [distributed systems](../distributed-systems/_index.md).

→ [L06](./lessons/L06-identity-networking-hybrid.md)

---

## Rung 7 — [Advanced] The strangler fig and incremental modernization

**Cluster:** Modernizing a system you are not allowed to stop. The facade or routing layer that fronts old and new — reverse proxy, Application Gateway, Front Door, or an in-process router — and how routing decisions get made (by path, by tenant, by user cohort, by header). Finding a seam worth extracting: a bounded capability with a narrow data footprint and a clear owner. Running two implementations of the same behavior simultaneously and keeping them correct, including shared state and shared database ownership during the overlap. Feature flags, dark launches, and progressive rollout as the control surface. The anti-patterns: the distributed monolith you get by extracting the wrong seam, the facade that becomes permanent infrastructure, the migration that runs out of political capital at 60%. And the underrated skill of knowing when to stop — when the remaining monolith is stable, cheap, and fine, and further strangling is engineering as self-expression.

**Handle:** For one real system, name the seam you would extract first, the routing rule that would send traffic to it, the data you would have to share during the overlap, and the specific condition under which you would revert.

The strangler fig is quoted constantly and executed rarely, because the hard part is not the pattern — it is sustaining it across quarters while the business keeps asking for features in the thing you are dismantling. Every extraction is a period during which the system is *more* complex than either the before or after state, and you must plan for that period to be long.

The judgment content of this rung is seam selection and stopping. Pick a seam with heavy shared data and you get two services that must coordinate on every write — worse than the monolith, and much harder to explain. Pick a low-value seam and you spend six months proving nothing. Pick well — a genuinely separable capability with a real business boundary — and you get an early win that funds the rest, which matters more politically than technically. See [domain-driven design](../domain-driven-design/_index.md), [microservices](../microservices/_index.md), [feature flags & entitlements](../feature-flags-and-entitlements/_index.md), and [cloud design patterns](../cloud-design-patterns/_index.md).

→ [L07](./lessons/L07-strangler-fig-incremental.md)

---

## Rung 8 — [Advanced] Data safety, dual-run, and reconciliation

**Cluster:** The discipline that separates a migration from an incident. Dual-write (and its failure modes — partial writes, ordering, idempotency, and the fact that two writes are not a transaction) versus dual-read with comparison. Shadow traffic: replaying production reads against the new system and diffing responses without exposing users to them. Reconciliation as a first-class deliverable — row counts, per-table checksums, business-level control totals (total positions, total market value, count of open orders), and reconciliation on a schedule rather than once. Defining tolerance before you measure: which differences are expected (timestamps, identity seeds, float formatting) and which are a break. The rollback plan written and rehearsed *before* cutover, with a trigger condition defined in advance and an owner named. And backups you have actually restored, on the target platform, with a measured restore time.

**Handle:** Write a reconciliation pack for one dataset: the queries, the expected-difference list, the tolerance, the schedule, and the single number a business sponsor can look at to believe the migration is safe.

This is where an engineer becomes trustworthy with other people's money. Everything up to here is about moving things. This rung is about *proving* they moved intact, in a way that survives an auditor, a regulator, or a client asking why their statement changed. In a wealth-management context, the reconciliation pack is often the most valuable artifact the migration produces, and the thing that gets you invited into the next room.

The most common real failure is not a corrupted migration — it is an *undetected* one. Data moves, nobody defines what "correct" means, dual-run runs for two weeks producing green dashboards that measure availability rather than agreement, and a discrepancy surfaces at quarter-end when the source system is already decommissioned. Tolerances defined after you see the numbers are not tolerances, they are rationalizations. Define them first, in writing, with the business owner's signature on the expected-difference list. See [zero-downtime operations](../zero-downtime-operations/_index.md), [test data management](../test-data-management/_index.md), [testing strategy](../testing-strategy/_index.md), and [privacy & compliance law](../privacy-compliance-law/_index.md).

→ [L08](./lessons/L08-dual-run-and-reconciliation.md)

---

## Rung 9 — [Expert] Cutover

**Cluster:** The runbook — every step, numbered, timed, owned, with a verification per step and no step whose instruction is "migrate the database". The rehearsal, run against production-like data until the timings stop moving. The change freeze, and negotiating its length with people who don't want one. The go/no-go meeting: who attends, what the criteria are, and the fact that the criteria must be written before the meeting or they will be argued during it. Sequence: quiesce, final sync, flip, verify, open. DNS TTLs lowered days ahead. Comms — who is told what, when, and by whom, including the client-facing message. The rollback trigger defined in advance as an observable condition and a clock, not a judgment call at 2am. Zero-downtime patterns where they apply, and honesty where they don't. What to do when you are two hours into a four-hour window and behind schedule — the decision tree you wrote in advance for exactly this. And the week after, when the real bugs surface: the month-end job, the quarterly report, the integration nobody tested because it only runs on the 15th.

**Handle:** Write a full cutover runbook for one system, rehearse it end-to-end against a copy, record the actual per-step timings, and rewrite the plan around what the rehearsal told you instead of what you assumed.

Cutover is the rung where composure is a technical skill. The engineering is largely done; what is being tested is whether you built enough structure in advance that the night is boring. Boring is the goal. A cutover that requires improvisation was under-planned, and the improvisation will happen at the hour when everyone is worst at it.

Two things distinguish people who are good at this. First, the rollback trigger is pre-committed: "if the reconciliation control total does not match by 04:00, we roll back" — a clock and a condition, not "we'll see how it looks", because at 04:00 everyone has sunk-cost brain and will argue for pressing on. Second, they plan for the days *after*. The migration is not done at go-live; it is done after the first month-end, the first quarter-end, and the first full cycle of every batch process the system participates in. Declaring victory at go-live is how a successful cutover becomes a failed migration. See [release management](../release-management/_index.md), [incident response](../incident-response/_index.md), and [SRE reliability engineering](../sre-reliability-engineering/_index.md).

→ [L09](./lessons/L09-cutover.md)

---

## Rung 10 — [Master] Program-level judgment

**Cluster:** Sequencing a portfolio rather than executing an application. Wave planning driven by dependency clusters, not alphabetical order. Pilot selection — visible enough to matter, small enough to survive, owned by someone who wants it to work — and the political value of an early win. Landing zones as a prerequisite rather than a parallel workstream: the **platform landing zone** (typically one per Entra tenant) plus **application/workload landing zones** (many, one per workload), management groups, subscription topology, policy and guardrails, and the Cloud Adoption Framework lifecycle — **Strategy → Plan → Ready → Adopt → Govern → Secure → Manage** — with landing zones living in Ready. The Well-Architected Framework's five pillars (Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency) as a design review instrument rather than a checklist. Cost as an ongoing operational discipline with a named owner, tagging enforced from day one, and reserved-capacity and hybrid-licensing decisions treated qualitatively because the terms change. When *not* to modernize. How to be genuinely useful in your first two weeks on an inherited program. And the honest conversation about timelines, delivered early enough to be useful rather than late enough to be an excuse.

**Handle:** Given a portfolio and a fixed end date, produce a wave plan: which applications, in which order, with the dependency reasoning, the pilot named and justified, the landing-zone prerequisites that must land before wave one, and the specific assumption most likely to break the schedule.

This rung is where the job stops being technical. The decisions that determine whether a migration program succeeds are made before any application moves: whether the landing zone was designed or accreted, whether the waves respect real dependency clusters or a spreadsheet's sort order, whether cost has an owner, and whether the first thing you moved was chosen to build confidence or because it happened to be easy.

The hardest single skill here is the timeline conversation. Migration dates are usually set from an external constraint — a lease, a contract, a regulator — before anyone has done discovery, which means the plan is almost always optimistic and everyone half-knows it. The valuable engineer is the one who converts that unease into a specific, evidenced statement early: *these four applications will not make the date, here is the evidence, here are three options, and here is what I recommend.* Delivered in month two that is leadership. Delivered in month nine it is an excuse. The same applies to when *not* to modernize: a stable, cheap, low-change application that works is not a modernization candidate just because it is old, and being the person who says so — and can defend it — is worth more than another rewrite. See [estimation](../estimation/_index.md), [engineering communication](../engineering-communication/_index.md), [cloud cost & FinOps](../cloud-cost-finops/_index.md), and [processes](../processes/_index.md).

→ [L10](./lessons/L10-program-level-judgment.md)
