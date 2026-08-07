# Rubric — Cloud Migration & Application Modernization

Rate yourself honestly. The test at every level is **what you can do unaided, on a real inherited system, with someone watching**.

One thing to notice as you read upward: the lower levels are about *technique* — can you run the assessment, can you port the project, can you write the reconciliation query. The upper levels are almost entirely about **judgment and stakeholder handling** — choosing what not to do, sequencing a portfolio, pre-committing a rollback trigger, telling a sponsor the date is wrong while it is still early enough to matter. That is not a softening of the standard; on a migration program, the organizational skill *is* the senior technical skill, because the decisions it governs are the ones that cannot be undone. A level 9 who can only do the technique is a level 5.

Pair this with [concepts](./concepts.md) for the route up.

---

### Level 1 — Aware
**Can do unaided:** Name the six R's (Rehost, Replatform, Refactor, Repurchase, Retire, Retain) and explain each in a sentence. Describe why an organization might move to the cloud — datacenter exit, capacity, resilience, licensing — and distinguish IaaS, PaaS, and SaaS. Recognize that Azure Migrate, Azure DMS, and App Service exist and roughly what each is for.

**Cannot yet do:** Apply any of it to a specific application. Every answer is generic.

**Observable vs. below:** You have vocabulary. Someone can say "we're rehosting that one" and you know what happened rather than nodding.

---

### Level 2 — Oriented
**Can do unaided:** Read an existing migration plan and follow it — what wave, what target, what tool. Explain what a landing zone is and that the current split is platform landing zone plus workload landing zones. Recite the Cloud Adoption Framework stages (Strategy → Plan → Ready → Adopt → Govern → Secure → Manage) and the five Well-Architected pillars. Describe the three Azure SQL target shapes (Azure SQL Database, Managed Instance, SQL on VM) at the level of "which one is most like my current server".

**Cannot yet do:** Produce any of these artifacts. Spot when a plan is wrong.

**Observable vs. L1:** You can navigate someone else's plan without asking what a column means. You are useful in a standup.

---

### Level 3 — Assisting
**Can do unaided:** Run a discovery/assessment pass with the Azure Migrate appliance and read the output. Produce a one-page fact sheet for a single application — hosts, runtimes, dependencies, data stores, auth mechanism, batch jobs, owner. Run a SQL Server assessment on current tooling (the SSMS migration component; you know DMA retired July 2025 and Azure Data Studio retired February 28, 2026, and you do not reach for either). Execute a lift-and-shift of a single VM under supervision.

**Cannot yet do:** Trust your own inventory. You still miss the undocumented integration.

**Observable vs. L2:** You generate primary evidence instead of consuming someone else's. You've read a blocking finding rather than a summary count.

---

### Level 4 — Contributing
**Can do unaided:** Take a .NET Framework project to SDK-style, migrate `packages.config` to `PackageReference`, run the analyzers, and categorize findings into ports-cleanly / needs-work / must-be-rewritten. Correctly identify the hard stops on sight — WebForms, server-side WCF, .NET Remoting, AppDomains, `System.Drawing.Common` off Windows — and say what replaces each. Know .NET 10 is the current LTS and that .NET 8 and 9 both end support in November 2026. Move `web.config` settings to `IConfiguration`. Migrate a database offline with DMS and run row-count validation.

**Cannot yet do:** Estimate the rewrite category with any accuracy. Handle the parts that need cross-team coordination.

**Observable vs. L3:** You can change an application, not just move a server. Given a codebase you produce a categorized findings list rather than "it's a .NET Framework app".

---

### Level 5 — Independent on a single application
**Can do unaided:** Own one non-trivial application end-to-end: assess, choose a target (App Service Windows Containers vs. Linux vs. VM vs. AKS — and you never propose Azure Container Apps for a Windows container, because it does not support them), port the code, migrate the data, wire identity and networking, test, and cut over during a maintenance window. Convert a domain service account to a managed identity and fix every downstream grant it breaks. Debug a Private Endpoint DNS resolution failure. Write and run a reconciliation query set.

**Cannot yet do:** Handle a cutover that cannot take downtime. Sequence more than one application.

**Observable vs. L4:** Someone hands you an app and walks away, and it lands. You find the undocumented integration *before* cutover rather than during it.

---

### Level 6 — Low-downtime and hybrid competence
**Can do unaided:** Design and execute a near-zero-downtime database cutover — pick Log Replay Service or the Managed Instance link on the actual criteria (service tier, cutover tolerance, whether Business Critical is in play) and explain the choice, not just the mechanics. Design the hybrid period: what runs where, which calls cross the boundary, what the latency does to a chatty ORM, and what breaks if the link drops. Drive an ExpressRoute/VPN, firewall, and DNS change through the network team with enough lead time that it isn't on the critical path. Write a runbook someone else can execute.

**Cannot yet do:** Modernize a system that cannot be stopped. Prove correctness beyond "it looks fine".

**Observable vs. L5:** Downtime tolerance has become a design input you engineer against rather than a constraint you request an exception to. Your runbook has per-step verification and owners.

---

### Level 7 — Incremental modernization
**Can do unaided:** Run a strangler-fig migration on a live system: choose a seam with a genuinely narrow data footprint, stand up the routing facade, run two implementations concurrently, manage shared data ownership during the overlap, and control exposure with feature flags and progressive rollout. Recognize and refuse the seam that would produce a distributed monolith. Keep the effort alive across quarters while the business ships features into the thing you're dismantling. Say out loud when the remainder is fine and further strangling is not worth funding.

**Cannot yet do:** Guarantee, with evidence a regulator would accept, that nothing was lost.

**Observable vs. L6:** You modernize without a stop-the-world event, and you can name the specific seam you *rejected* and why. Stopping is a decision you make deliberately, not a thing that happens to you.

---

### Level 8 — Provable data safety
**Can do unaided:** Design and operate a dual-run: dual-write or dual-read with comparison, shadow traffic replay and response diffing, scheduled reconciliation with per-table checksums and business-level control totals. Negotiate the expected-difference list and the tolerance **with the business owner, in writing, before measuring**. Write a rollback plan with a pre-committed observable trigger and a named owner. Restore a backup on the target platform and know the measured restore time rather than the SLA. Produce the single number a sponsor can look at to believe the migration is safe.

**Cannot yet do:** Run the night. Sequence a portfolio.

**Observable vs. L7:** You can prove a migration was lossless to someone who is paid to disbelieve you. You define tolerance before you see the numbers — the tell that separates this from rationalizing a discrepancy after the fact.

---

### Level 9 — Owns the cutover
**Can do unaided:** Own a high-stakes cutover for a critical system in a regulated firm. Write the runbook, rehearse it against production-like data until timings stabilize, negotiate the freeze, set the go/no-go criteria in writing *before* the meeting, and chair it. Run the night: sequence, comms, per-step verification, and the pre-written decision tree for being two hours into a four-hour window and behind. Call rollback on the trigger, against sunk-cost pressure from people senior to you, without drama. Then hold the system through the first month-end and quarter-end and only then declare it done.

**Cannot yet do:** Set the program's shape. You execute a plan superbly; you did not choose the waves.

**Observable vs. L8:** Under time pressure at 3am you execute a written decision rather than improvising, and you are willing to be the person who says "we're rolling back" when everyone wants to press on. Your cutovers are boring, and that is on purpose.

---

### Level 10 — Program judgment
**Can do unaided:** Shape a migration program. Sequence a portfolio into waves from real dependency clusters; pick a pilot that is visible enough to matter, small enough to survive, and owned by someone who wants it to succeed. Insist the platform and workload landing zones, subscription topology, policy guardrails, and tagging land *before* wave one, and defend that against pressure to start moving things. Give cost a named owner and treat it as an operating discipline rather than a business case that ends at signature. Say no to modernization that isn't worth it and make the case stick. Walk into an inherited program and be genuinely useful in two weeks — by finding the applications the plan is wrong about, not by rewriting the plan. And have the timeline conversation in month two with evidence, options, and a recommendation, rather than in month nine with an explanation.

**Cannot yet do:** Nothing within this guide's scope. The remaining growth is domain depth in the business you're migrating.

**Observable vs. L9:** Your best decisions are the ones you talk the organization *out of* — the app not migrated, the rewrite not funded, the date renegotiated early. You are measured on the program's outcome rather than on your applications, and a sponsor asks for your read before deciding, not after.
