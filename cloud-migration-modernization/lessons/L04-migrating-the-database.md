# Migrating the database — the hardest and most consequential piece

> The application can be rewritten, restarted, and rolled back. The database is the one component where every mistake is a permanent, dated fact in someone's ledger.

**Tier:** Intermediate
**Lesson handle:** `L04-migrating-the-database`

## TL;DR

- Pick the target first by *compatibility*, not by price: Azure SQL Database (PaaS, most restricted), SQL Managed Instance (near-full SQL Server surface, PaaS operational model), or SQL Server on Azure VM (IaaS, everything works, you run Windows Update again). The feature gaps — SQL Agent, cross-database queries, CLR, linked servers, Service Broker, FILESTREAM — decide the tier before cost ever gets a vote.
- The tooling map changed under everyone's feet in the last twelve months: **Data Migration Assistant retired July 16, 2025** and **Azure Data Studio retired February 28, 2026**, taking its Azure SQL Migration extension with it. If a blog post, a colleague, or your own memory says "open ADS and use the migration extension" — that path is gone. Current posture: **SSMS** for assessment and migration, **VS Code + the MSSQL extension** for day-to-day query work, **Azure Database Migration Service (DMS)** as the backend engine, **Azure Data Factory + Self-Hosted Integration Runtime** for schema/data workflows, **Azure Arc** and **Azure Migrate** for the estate-wide view.
- Offline migration is simpler and has real downtime; online migration is operationally heavier and buys you a small cutover window. Choose per database, not per program.
- For low-downtime moves to Managed Instance, there are two current mechanisms and they are complementary, not competing: **Log Replay Service (LRS)** — source stays online read/write, continuous log replay, sub-five-minute cutover, works across MI tiers — and the **MI link** — distributed Always On availability groups, near-real-time, the only online path to Business Critical, shorter and more predictable cutover.
- Validation is not a step at the end, it's a parallel workstream: row counts first (cheap, catches gross failures), per-table checksums second (catches silent corruption), business control totals last and most important (catches the thing that technically migrated correctly but is wrong).
- Licensing is real money and changes constantly — reason about it qualitatively (Azure Hybrid Benefit exists, reserved capacity exists, the math is a spreadsheet someone else owns) and don't let this guide's numbers go stale on you.

## Intuition

Migrating an application is like moving a business to a new office. You pack the desks, the whiteboards, the coffee machine — annoying, occasionally something breaks, but nothing you packed was *authoritative*. If the stapler doesn't survive the move, nobody's quarterly numbers are wrong.

Migrating the database is like moving the vault. The vault has to travel with everything in it, in the right order, with a receipt for every item, and there is a specific moment — the cutover — where you close one vault and open the other, and every transaction that happens in the gap between those two events is either lost or duplicated. You don't get to "mostly" move a vault. You get to move it completely and provably, or you haven't moved it.

That's why this is the lesson with the least room for improvisation. The application tier tolerates iteration — deploy, notice a bug, patch, redeploy. The database tier does not tolerate iteration in the same way, because the artifact you're moving *is* the record of what happened, and a wealth management firm's tolerance for "we think we got all the transactions" is exactly zero.

## What's actually happening

### Choosing the target: compatibility first, cost second

There are three Azure SQL targets, and the honest way to describe them is a spectrum from "managed platform, restricted surface" to "your VM, your problem, your freedom":

**Azure SQL Database** is the most PaaS of the three — single databases or elastic pools, fully managed, fastest to provision, cheapest to run at small scale. But it doesn't speak the full SQL Server dialect. No cross-database queries in the classic sense (elastic query and Azure Synapse Link exist as workarounds, not replacements). No SQL Server Agent — you get Elastic Database Jobs or you rebuild the schedule in Azure Automation / ADF. No CLR integration in the general-purpose sense you're used to (there's a newer in-process CLR story for Hyperscale, but treat it as an exception to verify, not a default assumption). No linked servers. No Service Broker. No FILESTREAM. If your application's data layer was written assuming it's talking to a full SQL Server box — and after fifteen years of on-prem .NET, most are — Azure SQL Database is usually a *destination after refactoring*, not a lift target.

**SQL Managed Instance (MI)** exists specifically to close that gap. It supports SQL Agent, cross-database queries and transactions within the instance, Service Broker, linked servers (with caveats on non-SQL-Server linked servers), and it's the instance-scoped model your DBAs already think in — logins, instance-level jobs, `msdb`. It does not do CLR with unrestricted assemblies the way a VM does, and FILESTREAM support is still not there. For most enterprise .NET-Framework-on-SQL-Server estates doing a genuine lift-and-shift, MI is the default answer: it gets you off the hardware and onto a managed control plane without forcing an application rewrite first.

**SQL Server on Azure VM** is IaaS: it is SQL Server, full stop, running on a VM you patch, back up, and pay for as compute plus SQL license (unless you're using Hybrid Benefit — qualitative point, not a number). Every one of the exotic features works because it's the same engine you're running today. This is where FILESTREAM-heavy document-management schemas, CLR-heavy computational databases, and Service-Broker-orchestrated integration layers land when nothing simpler will hold them.

The decision isn't "which is best," it's "what does this specific database actually use." Build a feature-compatibility table per database before you pick — SQL Agent jobs (how many, what do they do), cross-database queries (to what, how often), CLR assemblies (what do they do, are they trivial or load-bearing), linked servers (to what, is it a monthly batch job or a live dependency), Service Broker (is it wired into the app's messaging), FILESTREAM (how much data, can it move to Blob Storage instead). A database with zero exotic dependencies is a same-day Azure SQL Database candidate. A database with SQL Agent jobs and linked servers to two other databases in the same instance is an MI candidate. A database with CLR assemblies doing image processing and FILESTREAM storing the images is a VM candidate until someone budgets time to re-architect it — and that re-architecture is application work, not database-migration work; don't let it block the database team's calendar.

### The tooling map — read this section even if you've done this before

This is the part of the lesson where stale knowledge will actively hurt you, because the tooling changed twice in the last year and both changes killed a tool a lot of existing material still describes as current.

**Data Migration Assistant (DMA)** — the standalone desktop tool that generations of DBAs used to assess SQL-Server-to-SQL-Server and SQL-Server-to-Azure compatibility — **retired July 16, 2025**. It is not downloadable anymore. If you find a runbook, a old blog post, or a colleague's muscle memory pointing at DMA, that path is closed. The assessment capability it provided didn't disappear — it moved into a **migration component built into SSMS (SQL Server Management Studio)**. If your SSMS is old, update it; the assessment and migration workflow now lives there.

**Azure Data Studio (ADS)** — the cross-platform, VS-Code-like client Microsoft had been pushing as the modern SQL tooling story for years, complete with its own Azure SQL Migration extension for online migrations — **retired February 28, 2026**. Both ADS and its migration extension are gone. If you're reading a guide (including, ironically, earlier drafts of guides like this one) that says "install the Azure SQL Migration extension in Azure Data Studio," that guide is describing a tool that no longer exists. Microsoft's consolidated position: **SSMS carries assessment and migration tooling; VS Code with the MSSQL extension carries day-to-day query and development work** — schema compare, schema designer, IntelliSense, source control integration, and Copilot-assisted features now live there instead.

**Azure Database Migration Service (DMS)** is the survivor and the thing everything is consolidating toward. It's the backend engine — the thing that actually performs schema and data migration into any of the three targets — and the current portal experience leans on **Azure Data Factory with a Self-Hosted Integration Runtime (SHIR)** for the schema-and-data workflow, particularly relevant when your source database sits behind a firewall on-prem and needs an agent bridging the two networks.

**Azure Arc** and **Azure Migrate** round out the estate view — Arc for bringing on-prem SQL Server instances under Azure's management/inventory plane, Azure Migrate for the discovery-and-assessment layer across the whole server estate (see L02). None of this is exotic; it's the same "know your target list before you touch a single database" discipline from the discovery lesson, applied specifically to the data tier.

Practical framing to give a client or a teammate who learned this five years ago: **"We assess and migrate through SSMS, we do our exploratory query work in VS Code with the MSSQL extension, DMS is the engine underneath, and ADF/SHIR handles the schema-and-data plumbing when there's a firewall in the way."** That sentence is the entire current tooling story, and it will need re-checking again in a year or two, because this space does not sit still.

### Offline vs. online migration

**Offline migration**: quiesce the source, migrate the data, validate, bring the app up against the target. Simple to reason about, simple to roll back (the source is untouched and still correct), and the downtime is real — measured in however long the data transfer and validation take, which for a large database is hours, not minutes. This is the right default for databases feeding internal tools, batch systems, or anything where a maintenance window is politically available.

**Online migration**: the source stays live and serving traffic while data continuously syncs to the target, and cutover becomes a short final step instead of the whole event. This is operationally heavier — you need a mechanism that keeps two copies of a changing dataset agreeing with each other — but it collapses the downtime window from hours to minutes. This is the right choice for anything client-facing or transaction-critical, which in a wealth management context is most of what you'll touch.

Don't default to online because it sounds more sophisticated. Online migration adds real complexity and real failure modes (see the pitfalls below); a batch-reporting database with an acceptable Saturday-night window should just take the simple offline path.

### Low-downtime cutover to Managed Instance: LRS and the MI link, as a pair

When the target is Managed Instance and downtime tolerance is tight, there are two current mechanisms, and the right mental model is "two tools, pick by tier and cutover tolerance," not "old way vs. new way."

**Log Replay Service (LRS)** takes transaction log backups from the source SQL Server and continuously replays them against the target MI, keeping it in a constant state of near-sync. The source stays fully online for both reads and writes throughout — you're not touching it, just shipping its log backups. When you're ready, you stop the source's writes, let the last log segment replay, and cut over — the actual cutover window is under five minutes. LRS works across MI service tiers and is the sensible default for most migrations to MI.

**The MI link** is a different mechanism entirely: it establishes a **distributed Always On availability group** between the source SQL Server instance and the target MI, giving near-real-time replication rather than log-shipping-and-replay. It was introduced in March 2022 and has matured since. Its distinguishing value: it is **the only online migration path to the Business Critical service tier**, and because it's built on AG technology rather than log replay, its cutover is shorter and more predictable than LRS's.

The decision isn't "which is newer" — it's tier and tolerance. General Purpose or Business Critical with a flexible cutover window and no AG infrastructure to stand up: LRS. Business Critical specifically, or an environment that wants the tighter predictability of AG-based failover: the MI link. Some engagements run LRS for the bulk of an estate and reach for the MI link only on the handful of databases where Business Critical is a hard requirement — that's a completely reasonable portfolio-level split, and worth deciding explicitly rather than picking one mechanism and forcing every database through it.

```mermaid
sequenceDiagram
    participant Src as Source SQL Server (on-prem)
    participant Mech as LRS or MI link
    participant Tgt as Managed Instance (target)
    participant App as Application

    Note over Src,Tgt: Continuous sync phase — hours to days
    Src->>Mech: Transaction log backups (LRS) or AG replication (MI link)
    Mech->>Tgt: Continuous replay / near-real-time apply
    App->>Src: Reads and writes continue normally

    Note over Src,Tgt: Cutover window — minutes
    App--xSrc: Writes quiesced
    Src->>Mech: Final log segment / final sync
    Mech->>Tgt: Last replay applied, lag reaches zero
    App->>Tgt: Connection string repointed
    App->>Tgt: Reads and writes resume
```
*Low-downtime cutover: the sync phase runs for as long as it takes, the cutover window is the only part measured in minutes.*

### Validation: the part that decides whether you believe the migration worked

Validation isn't the last box on the checklist — it's the argument you're making to the business that the vault actually made the trip. Three layers, cheapest and least convincing first:

1. **Row counts.** `SELECT COUNT(*)` per table, source vs. target. Catches truncated transfers, failed tables, timeout-induced partial loads. It will not catch a table that has the right row count but wrong values in half the rows — which happens more often than anyone wants to admit, usually from a collation mismatch or a truncated column silently rounding data.

2. **Per-table checksums.** `CHECKSUM_AGG(CHECKSUM(*))` or a rowversion-based comparison per table gives you a cheap way to say "this table's *contents*, not just its count, match." Row counts and checksums together catch the overwhelming majority of technical migration failures.

```sql
-- Per-table checksum comparison (run against source, then target, then diff the results)
SELECT
    t.name AS table_name,
    SUM(CAST(CHECKSUM(*) AS BIGINT)) AS table_checksum,
    COUNT(*) AS row_count
FROM dbo.YourTable AS src
CROSS APPLY (SELECT src.*) AS t2
GROUP BY t.name;

-- More practically, per table:
SELECT CHECKSUM_AGG(BINARY_CHECKSUM(*)) AS tbl_checksum, COUNT(*) AS row_count
FROM dbo.Positions;
```

3. **Business control totals.** This is the layer that actually matters to the client, and it's the one engineers skip because it requires talking to the business owner instead of writing more SQL. Total dollar value of open positions. Count of open orders. Sum of account balances. Number of trades settled yesterday. These numbers mean something to a human who will notice if they're wrong, and they catch the failure mode that row counts and checksums cannot: a technically-correct migration of logically-wrong data — a currency conversion applied twice upstream, a status flag that migrated as a different default, a timezone shift that moved a transaction across a reporting boundary. Get these totals from the business owner *before* migration, not after, and get their sign-off on what "matches" means before anyone is staring at a number that's off by a rounding error and negotiating whether that's fine.

This three-layer approach — count, checksum, control total — is the same reconciliation discipline covered in depth in [L08](./L08-dual-run-and-reconciliation.md); this lesson introduces it because you cannot responsibly call a database migration "done" without it, but L08 is where the scheduling, tolerance-definition, and sign-off process for reconciliation as an ongoing practice lives.

## The workflow (copy this)

1. **Inventory the database's exotic dependencies.** SQL Agent jobs, cross-database queries, CLR assemblies, linked servers, Service Broker usage, FILESTREAM. Don't trust the schema alone — grep the application code for connection strings pointing at other databases, and interview whoever owns the nightly jobs.
2. **Run assessment in SSMS's migration component** against the source. Fix what it flags as blocking before you schedule anything — deprecated syntax, unsupported features for your target tier.
3. **Pick the target tier** from the compatibility table you built in step 1, not from a price sheet.
4. **Pick offline or online per database**, driven by that database's actual downtime tolerance, not a program-wide default.
5. **Stand up the migration path**: DMS as the engine, ADF + Self-Hosted Integration Runtime if the source sits behind an on-prem firewall (it usually does).
6. **For online migrations to Managed Instance, choose LRS or the MI link** based on target tier and cutover-predictability needs, and start the continuous sync early — days ahead of the planned cutover, not hours.
7. **Run a full validation pass against a test cutover** before the real one: row counts, checksums, and get the business control totals from the actual business owner, sitting with them while you run the numbers.
8. **Execute cutover**: quiesce writes, let the final sync land, verify lag is zero, repoint the application, resume traffic.
9. **Re-run full validation immediately post-cutover**, then again after the first batch cycle that touches this data (see L09 — the migration isn't done until the month-end job has run once against the new target).
10. **Decommission the source only after at least one full business cycle has run clean against the target** — not at cutover+1 day.

## Produce the artifact

Build a **per-database migration decision sheet** — one row per database in the estate, columns:

| Database | SQL Agent jobs? | Cross-DB queries? | CLR? | Linked servers? | Service Broker? | FILESTREAM? | Target tier | Offline/Online | Mechanism (if online→MI) | Owner | Control totals to validate |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `TradingCore` | Yes, 6 jobs | Yes → `ReportingDB` | No | 1 (→`LegacyPricing`) | No | No | MI | Online | LRS | J. Alvarez | Open positions $ total, open order count |
| `DocStorage` | No | No | Yes (image proc.) | No | No | Yes, 40 GB | VM (interim) | Offline | — | R. Kim | Document count, checksum manifest |
| `AuditLog` | Yes, 1 job | No | No | No | No | No | Azure SQL DB | Offline | — | T. Nguyen | Row count only (append-only, low risk) |

This sheet is the artifact that turns "we're migrating the database tier" into a set of individually defensible decisions, and it's the single most useful thing to hand a skeptical DBA or a nervous compliance officer — it shows you looked at *their* database specifically, not a generic playbook.

## Pitfalls

- **Assuming Azure SQL Database is the default target because it's cheapest.** The tell: a migration stalls for weeks discovering SQL Agent jobs and linked servers one at a time, each one forcing an emergency re-scope to MI. Do the feature inventory before picking, not after.
- **Following a guide (or your own memory) that says "use Azure Data Studio's migration extension."** The tell: you try to install it and it's not there, or it installs but is clearly unmaintained. It retired February 28, 2026 along with ADS itself. Use SSMS.
- **Treating online migration as strictly superior and using it everywhere.** The tell: a batch-reporting database that had a perfectly good Saturday maintenance window instead gets a continuous-sync setup that's one more thing that can silently fall behind and nobody notices until cutover, when the lag turns out to be hours, not minutes.
- **Skipping business control totals because row counts and checksums passed.** The tell: everything green on the technical dashboard, and three weeks later finance flags that total portfolio value is off by a number nobody can explain, because a currency-conversion job ran twice against the new environment during the parallel-run period.
- **Decommissioning the source too early.** The tell: the month-end batch job fails on the third of the month referencing a linked server that pointed at the now-deleted source database, because nobody's inventory caught that dependency and the source was the safety net.
- **Underestimating the on-prem-to-Azure network path for continuous sync.** The tell: LRS or the MI link falls behind during business hours because the log-shipping traffic is competing with production traffic on a link nobody sized for this. Loop in networking (see L06) before committing to an online migration timeline.
- **CLR assemblies that "should just work" on the target tier.** The tell: deployment fails or behaves subtly differently because the target's CLR support model doesn't match what the source had assumed. Test CLR-dependent behavior explicitly against the actual target, not just against the assessment tool's pass/fail.

## Common misconception

> "We ran the migration and the row counts matched, so the migration is validated."

Row counts matching is the *floor*, not the ceiling. A table can have exactly the right number of rows with systematically wrong values in half of them — a collation mismatch silently reordering string comparisons, a datatype narrowing quietly truncating decimals, a default constraint firing differently on the target. Checksums catch more of this; business control totals, signed off by the person who actually knows what the numbers should be, catch the rest.

> "Data Migration Assistant is still the standard tool for this — it's what everyone uses."

DMA retired July 16, 2025. If your mental model of "the standard tool" hasn't been checked against Microsoft's current docs in the last year, it's very likely wrong — this space is one of the fastest-moving parts of the whole migration story right now.

## Check yourself

<details><summary>Why would a database with SQL Agent jobs and cross-database queries rule out Azure SQL Database as a target, and what does that leave you with?</summary>
Azure SQL Database doesn't support SQL Server Agent (you'd need Elastic Database Jobs or an external scheduler) or true cross-database queries/transactions the way SQL Server does. A database depending on either needs SQL Managed Instance, which supports both natively, or SQL Server on Azure VM if it also needs features MI doesn't cover (CLR without restriction, FILESTREAM).
</details>

<details><summary>What replaced the Data Migration Assistant, and what replaced Azure Data Studio's Azure SQL Migration extension?</summary>
DMA's assessment capability moved into a migration component built into SSMS. ADS's migration extension has no direct successor product — the recommended path is SSMS for assessment/migration and VS Code with the MSSQL extension for the query/dev work ADS used to cover. Both DMA (July 2025) and ADS (February 2026) are fully retired.
</details>

<details><summary>You need a low-downtime migration to Managed Instance, Business Critical tier. Which mechanism, and why can't you use the other one?</summary>
The MI link — it's the only online migration path to Business Critical. Log Replay Service works across MI tiers in general, but the MI link's distributed-AG architecture is specifically what supports online migration into Business Critical.
</details>

<details><summary>Name the three layers of post-migration validation, from least to most convincing, and what each one catches that the previous layer misses.</summary>
Row counts (catches gross failures — missing tables, truncated transfers), per-table checksums (catches content-level corruption within tables that still have the right count), business control totals (catches logically wrong data that is technically well-formed — a currency conversion applied twice, a status default that changed meaning).
</details>

<details><summary>Why is decommissioning the source right after cutover risky, even once row counts and checksums both pass?</summary>
Validation immediately post-cutover only proves the migration was correct as of that moment. Batch processes — month-end jobs, quarterly reports, integrations that only fire on a specific day — haven't run yet against the new target, and some of those may reference dependencies (like a linked server pointing at the source) that validation didn't exercise. The migration isn't proven done until at least one full business cycle has run clean against the target.
</details>

<details><summary>A database has zero exotic SQL Server features but the team is nervous about downtime for an internal reporting tool with a generous Saturday maintenance window. Online or offline migration, and why?</summary>
Offline. Online migration adds real operational complexity (continuous sync infrastructure, lag monitoring, another thing that can silently fail) to buy a benefit — reduced downtime — that isn't needed here, since the maintenance window is already available and low-stakes. Reserve online migration for databases where the downtime itself is the actual constraint.
</details>

## Terms used

- SQL Managed Instance — see [../dictionary.md](../dictionary.md)
- Log Replay Service (LRS) — see [../dictionary.md](../dictionary.md)
- MI link — see [../dictionary.md](../dictionary.md)
- Azure Database Migration Service (DMS) — see [../dictionary.md](../dictionary.md)
- Self-Hosted Integration Runtime (SHIR) — see [../dictionary.md](../dictionary.md)
- FILESTREAM — see [../dictionary.md](../dictionary.md)
- Service Broker — see [../dictionary.md](../dictionary.md)
- control total — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L02-discovery-and-assessment.md](./L02-discovery-and-assessment.md) — the dependency mapping (linked servers, scheduled jobs, SSIS packages) that feeds directly into the compatibility table this lesson builds.
- [L03-six-rs-real-decision.md](./L03-six-rs-real-decision.md) — the 6 R's decision that determines whether a database migration is even the right move for this application, versus retiring or retaining it.
- [L05-migrating-the-application.md](./L05-migrating-the-application.md) — the application-tier counterpart; a .NET Framework app's data-access layer assumptions (linked-server queries, CLR calls) often surface as *application* code that needs to change once the database target is fixed.
- [L06-identity-networking-hybrid.md](./L06-identity-networking-hybrid.md) — size the network path before committing to an online migration timeline; continuous log shipping or AG replication over an undersized hybrid link is a common cause of missed cutover windows.
- [L08-dual-run-and-reconciliation.md](./L08-dual-run-and-reconciliation.md) — the full reconciliation discipline (tolerance definition, sign-off, scheduled re-validation) that this lesson's validation section previews.
- [L09-cutover.md](./L09-cutover.md) — the runbook discipline for the cutover window itself, including the rollback trigger this lesson assumes is already defined.
- [../../sql-server/_index.md](../../sql-server/_index.md) — SQL Server engine internals and administration, the prerequisite depth for reasoning about feature compatibility across targets.
- [../../database-migrations-schema-evolution/_index.md](../../database-migrations-schema-evolution/_index.md) — schema-change discipline for the ongoing evolution of a database, complementary to this lesson's one-time platform move.
- [../../database-internals/_index.md](../../database-internals/_index.md) — how the engine actually stores and replicates data, useful background for understanding why LRS and the MI link work the way they do.
