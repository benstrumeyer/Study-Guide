# The 6 R's as a real decision, not a slide

> The 6 R's aren't a taxonomy for a slide deck — they're six bets you place per application, with real money and real risk behind each one, and the wrong bet is invisible until month nine.

**Tier:** Novice
**Lesson handle:** `cloud-migration-modernization/lessons/L03-six-rs-real-decision`

## TL;DR

- Azure uses **six** R's: **Rehost, Replatform, Refactor/Re-architect, Repurchase, Retire, Retain.** That's it — don't import AWS's seventh ("Relocate"); Microsoft's own docs don't use it.
- The decision is made **per application**, never per portfolio. "We're rehosting everything" and "we're modernizing everything" are both symptoms of skipping assessment, not strategies.
- The two symmetric failure modes: **uniform rehosting** (every on-prem sin, now billed by the hour) and **uniform refactoring** (a program that rewrites four apps beautifully and migrates none on schedule).
- **Retire is the highest-ROI decision nobody proposes.** An app you kill is one you never migrate, test, cut over, secure, or pay a cloud bill for. It is not a technical decision — it's the one everyone is afraid to make first, so make it early and make it with data.
- **Retain is not failure.** Some apps are correctly finished where they stand. Saying so out loud, in a program built to move things, takes more nerve than saying "refactor."
- The inputs that actually drive the choice: remaining useful life, rate of change, coupling, licensing exposure, team capability, and the deadline someone handed you before discovery started.
- A sponsor who hears "refactor" hears "late." Your job is to reframe the timeline honestly, not to pick "rehost" to make the slide look calmer.

## Intuition

Picture six moving companies bidding on the same house move, and the house is a hoarder's house — decades of stuff, some of it load-bearing furniture, some of it a pile of newspapers nobody's touched since 2011.

- **Rehost** is the company that shows up, boxes everything exactly as it sits — newspapers, load-bearing furniture, the broken lamp you've meant to fix for years — and truck it to the new place. Fast, cheap to quote, and now you're paying rent on a bigger truck's worth of stuff you didn't need.
- **Replatform** is the same crew, but they'll swap the moving boxes for better ones and put the TV on a proper mount at the new house — small upgrades that don't touch what's inside the boxes.
- **Refactor/re-architect** is gutting the house before it moves: new floor plan, load-bearing walls reconsidered, maybe it's not a house anymore, it's three apartments. Correct for some rooms. A brutal, expensive idea for the whole house, and it will not be done by moving day.
- **Repurchase** is admitting IKEA sells this exact bookshelf assembled, cheaper than moving your rickety one, so you buy the SaaS/PaaS bookshelf instead.
- **Retire** is the skip in the driveway. Nobody wants to be the one who says "we should just throw this out," because it feels like admitting the newspapers mattered once. They didn't. Throwing them out is the single fastest, cheapest, lowest-risk action in the entire move, and it is almost always undersubscribed.
- **Retain** is leaving the shed exactly where it is, because moving it costs more than it's worth and nobody's using it for anything that requires it to move.

The mistake most programs make is hiring one moving company for the whole house and letting them apply their one technique to every room. The correct crew makes six separate decisions, room by room, informed by what's actually in each box — which means someone has to open the boxes first (that's <a href="./L02-discovery-and-assessment.md">discovery and assessment</a>, the lesson before this one).

## What's actually happening

### The lineage, briefly, because it explains the vocabulary drift you'll hit in the wild

Gartner published the original **five** R's in 2010 (Rehost, Refactor, Revise, Rebuild, Replace — different words, same shape). AWS adapted and expanded this to **six** R's in 2016 (Rehost, Replatform, Repurchase, Refactor, Retire, Retain), which is the vocabulary that stuck industry-wide. AWS later added a seventh, **Relocate**, for infrastructure-level moves (think: VMware workloads moved wholesale onto VMware Cloud on AWS) without any application-level replatforming.

**Azure never adopted the seventh.** Microsoft's own Cloud Adoption Framework documentation uses the six: Rehost, Replatform, Refactor/Re-architect, Repurchase, Retire, Retain. If you're pulling reference material from an AWS-flavored guide or a consultant's old deck that says "7 R's," drop "Relocate" when you're speaking Azure — there's no equivalent term Microsoft uses for Azure-native migrations, and inventing one in front of a client reads as not knowing the platform you're being paid to migrate them to. One sentence of lineage is enough to have in your pocket; don't turn this into a taxonomy debate in the room.

### The six, what they mean operationally

**Rehost** — "lift and shift." VM goes to VM (on-prem Hyper-V/VMware → Azure IaaS), largely unchanged. Fastest to execute, lowest engineering risk during the move itself, and the one most likely to be chosen by default because it requires the least up-front thinking. That's exactly its danger: it is easy to sell to a sponsor who wants a date, and it silently inherits every on-prem architectural decision — the app that scales by throwing a bigger box at it, the nightly batch job that assumes local disk, the license that assumes a fixed core count — into an environment that is metered by the hour and charges you for every one of those assumptions, forever, not once.

**Replatform** — "lift, tinker, and shift." Small, targeted changes that don't touch the app's architecture but do reduce operational burden: swap SQL Server on a VM for Azure SQL Managed Instance, move a web app's IIS instance into Azure App Service without rewriting it, containerize without redesigning. This is where most of the *good* migration decisions live, because it captures real operational upside (managed patching, managed backups, autoscale) without the cost and schedule risk of a rewrite. It's also the category most often skipped in favor of straight rehosting, because replatforming requires someone to actually understand the app well enough to know what's safe to swap out from under it.

**Refactor / Re-architect** — genuine redesign: monolith to services, .NET Framework to modern .NET with a real architecture change, database schema redesign, event-driven rework. Highest potential payoff (cost, scalability, velocity), highest cost and schedule risk, and the only R where "we didn't finish" is a realistic outcome even with good management. Reserve it for applications with a long remaining useful life, active rate of change, and a team that can actually own the result afterward — refactoring something nobody will maintain post-migration is building a museum piece.

**Repurchase** — replace the custom or legacy app with a SaaS or PaaS product that does the same job. The homegrown expense-report tool becomes a licensed SaaS product. This trades engineering effort for a subscription and someone else's roadmap — a real and often underused option, especially for the boring line-of-business apps that were only ever custom because "that's what we built in 2003," not because they need to be custom.

**Retire** — decommission it. Doesn't move anywhere because it shouldn't exist anymore.

**Retain** — leave it where it is, on purpose, for now or indefinitely. Not every app needs to be in Azure. Some genuinely don't clear the bar (see below).

### Per application, not per portfolio

The failure that shows up in real programs is choosing the R at the *portfolio* level instead of the *application* level, and it happens in both directions:

**Uniform rehosting.** A program under deadline pressure (see <a href="./L01-why-migrate-what-goes-wrong.md">L01</a> — the lease expiring, the datacenter exit date) declares "we're lifting and shifting everything, full stop." This gets the wave numbers moving and produces a clean-looking Gantt chart. Eighteen months later the organization has a cloud bill nobody understands, because the app that scaled by adding cores to one giant box now scales by adding a bigger, more expensive VM SKU every quarter; the on-prem architecture that made sense when compute was a sunk capital cost is now a recurring operating expense with the same inefficiencies, metered. The org concludes "cloud is expensive" — which is true, for the specific thing they built, which is a datacenter architecture wearing a cloud bill.

**Uniform modernization.** The opposite failure, usually born from an earnest architecture team that got the mandate and ran with it: "we are modernizing our estate." Four flagship apps get beautifully refactored to microservices with proper CQRS and event sourcing. The other one hundred and forty apps in the portfolio don't move, because the team spent the whole budget and timeline on the four, and the migration deadline (datacenter lease, hardware EOL) doesn't care that the refactor was well-engineered. This is the failure mode that looks the most like *good engineering* from inside the room, which is exactly what makes it dangerous — nobody sounds the alarm on "we're doing this properly," until the bill for the datacenter you were supposed to have vacated arrives.

Both failures share a root cause: the R was chosen by program-level policy instead of by looking at each application's actual shape. The six R's are a menu, not a mandate, and the entire point of <a href="./L02-discovery-and-assessment.md">discovery and assessment</a> is to generate the per-application evidence that makes the choice defensible instead of political.

### The decision inputs

For each application, weigh:

- **Remaining useful life.** An app scheduled for replacement or sunset in eighteen months doesn't earn a re-architect — rehost it or retain it and let the sunset do the rest of the work.
- **Rate of change.** An app with an active backlog and a team shipping features monthly is a refactor candidate; an app that hasn't had a commit in two years almost never is, no matter how ugly its architecture looks, because there's no one left who'll benefit from the cleaner version.
- **Coupling.** How many other systems touch this one — shared database, linked servers, file drops, a scheduled task that "just runs"? High coupling raises both the cost of leaving it alone (it drags the whole cluster's migration wave with it) and the cost of refactoring it in isolation (you can't safely change its contract without touching everyone downstream). This is precisely the blind spot named in L02: the tool sees a port-1433 connection, not that it's a linked server used only at month-end.
- **Licensing exposure.** An app running an end-of-life OS or database version, or paying for licensing that doesn't map cleanly to a cloud model, has a forcing function that favors action (replatform or refactor) over rehosting the same license problem into a new environment. Keep this qualitative in your own analysis and in front of the client — terms and hybrid-benefit programs change; the shape of the exposure (unsupported OS, EOL SQL version, a license tied to physical core counts) doesn't.
- **Team capability.** Refactoring to microservices with an event-driven backbone is a real technical option and a fantasy if the team that owns the app post-migration has never operated a distributed system. The R has to be one the *inheriting* team can actually run, not just one the migration team can build.
- **The handed-down deadline.** Someone above you has already picked a date — the datacenter lease expiry, an executive commitment, a board deadline. That date didn't come from application assessment; it came from a lease or a calendar. Your job is to fit the *right* R to the *available* time per application, which sometimes means "rehost now, replatform in wave two" is the honest answer for an app that deserves better than a rehost but doesn't have the runway for it before the deadline.

```mermaid
flowchart TD
    A[Per-application inputs] --> B{Useful life short<br/>or Retire candidate?}
    B -- yes, low usage --> R1[Retire]
    B -- no --> C{Coupling / criticality<br/>too high to touch now?}
    C -- yes, stable & cheap --> R2[Retain]
    C -- no --> D{Commodity function,<br/>SaaS/PaaS exists?}
    D -- yes --> R3[Repurchase]
    D -- no --> E{Active rate of change<br/>+ capable owning team<br/>+ runway available?}
    E -- yes --> R4[Refactor / Re-architect]
    E -- no, but ops upside exists --> R5[Replatform]
    E -- no, deadline forces it --> R6[Rehost]
```
*One application's path through the six R's — the same tree run once per app, not once for the portfolio.*

### Why Retire is the highest-ROI outcome nobody proposes

Every application that gets retired is one that never needs an assessment deep-dive, a migration runbook, a cutover rehearsal, a reconciliation pack, a new set of firewall rules, an Entra ID app registration, or a monthly Azure bill. Retirement isn't a discount on the migration cost — it's the *entire* migration cost, avoided.

Nobody proposes it first because retiring an app someone owns feels like an accusation. The unspoken read is "you're telling me my system doesn't matter," and that's a political cost most engineers on a migration team aren't paid enough, or don't have the standing, to absorb early in an engagement. So Retire gets discovered late, if at all, usually by an outsider (you) willing to ask the question everyone internally has stopped asking.

Build the case with evidence, not opinion:

- **Last login** — when did a human last authenticate to this application? Query the identity provider or app-level session table.
- **Last write** — when did the underlying database last receive an INSERT/UPDATE outside of scheduled maintenance? A read-only app with no writes in a year is a strong retire signal even if people still glance at it.
- **Last invocation** — for a service or API, when was it last called by anything other than a health check? IIS logs, App Insights, or a reverse proxy's access log will tell you.

A rough T-SQL sketch for the last-write half of that case, run against a candidate database:

```sql
-- Approximate "is anyone still writing to this?" check using SQL Server's
-- built-in DMVs. Not a substitute for app-level audit columns where they exist,
-- but a fast first pass across a whole inventory.
SELECT
    OBJECT_NAME(ius.object_id) AS table_name,
    ius.last_user_update,
    ius.last_user_seek,
    ius.user_updates,
    ius.user_seeks + ius.user_scans + ius.user_lookups AS reads_since_restart
FROM sys.dm_db_index_usage_stats ius
WHERE ius.database_id = DB_ID('CandidateAppDb')
ORDER BY ius.last_user_update DESC;
```

Pair that with an honest caveat you say out loud to the business owner: DMV stats reset on service restart and don't survive a failover, so "no writes since restart" needs corroborating evidence (audit columns, application logs, a direct conversation with the team that's supposed to own it) before you present it as fact. The point of the query isn't proof — it's a lead that turns a vague "does anyone still use this?" into a specific, falsifiable claim you can bring to the human interview that closes the gap (see L02's point about interviews as the ceiling on top of tooling as the floor).

When you bring a retirement case to a sponsor, bring the evidence *and* the deletion isn't the ask — a formal decommission timeline with a fallback window is. "No logins in fourteen months, last write eleven months ago, here's the plan to freeze it, archive the data per the retention policy, and pull the plug in sixty days" is a proposal a nervous business owner can say yes to. "Can we just kill this?" is not.

### Why Retain is a legitimate engineering answer

In a program built entirely around the verb "migrate," saying "this one doesn't move" takes real professional nerve — it can read as *you didn't get to it* rather than *you decided it correctly*. Retain earns its place when:

- The app is stable, cheap to run, and low rate of change — genuinely finished, not merely unloved.
- It's tightly coupled to on-prem infrastructure that isn't moving in this program (a physical instrument, a piece of hardware with a driver that only runs on that exact OS, a compliance boundary that keeps certain data on-prem by policy).
- The cost of moving it exceeds any plausible benefit, and nobody can articulate what "better" looks like once it's in Azure.
- It's already correctly slated for retirement in a later, separate initiative, and re-platforming it now is wasted motion.

The discipline here is the same one you bring to Retire: back it with the same last-login/last-write/rate-of-change evidence, not a shrug. "We looked and it doesn't clear the bar" is a defensible engineering conclusion. "We ran out of time so we're leaving it" is not — even if it's sometimes the honest truth, say *that* explicitly rather than dressing it up as a decision.

### Defending the choice to a sponsor who hears "refactor" as "late"

This is the conversation that actually determines whether your 6 R's analysis survives contact with the org chart. A sponsor under a hard deadline hears the word "refactor" and translates it, correctly, into "this will take longer than rehosting." Your job is not to talk them out of that translation — it's accurate — but to make the tradeoff visible instead of letting "rehost everything" win by default because it's the only option that sounds fast.

What works in the room:

- **Show the bill, not just the timeline.** A rehosted app that inherits an inefficient scaling model has a monthly number attached to it, forever. Put a rough shape of that number next to the one-time cost of replatforming or refactoring. Sponsors who won't budge for engineering elegance will budge for a recurring cost line that compounds.
- **Split the app, not the program.** You rarely need to refactor the whole application to get the win. Identify the one component actually driving the pain (the batch job, the reporting engine, the piece with the licensing exposure) and propose refactoring *that*, rehosting the rest, on the same timeline. This is a preview of the strangler-fig approach covered in <a href="./L07-strangler-fig-incremental.md">L07</a> — you don't need the full pattern to borrow its instinct here.
- **Sequence it, don't cancel it.** "Rehost now to hit the datacenter exit date, replatform in wave two once we're out of the burning building" is an honest, fundable plan. It gives the sponsor their date and gives the application its eventual right-sized outcome. Write this down as a follow-on commitment, not a vague someday — a wave-two item with an owner is a plan; an unwritten intention is a wish.
- **Name the failure mode you're avoiding.** Say the quiet part: "if we rehost this as-is, in a year we'll be paying cloud rates for an on-prem architecture, and the story becomes 'cloud didn't save us money' — which will be true, and it won't be cloud's fault." Sponsors respond to a named, specific future regret far better than to an abstract architectural argument.

Keep a written record of every 6R decision and the reasoning behind it — a lightweight ADR per application, or per cluster of similar applications, following the same discipline as any other architecturally significant decision (see <a href="../../design-docs-adrs/_index.md">design-docs-adrs</a>). Six months from now, when someone asks "why did we rehost the claims-intake app instead of refactoring it," the answer needs to be a document, not a memory.

## The workflow (copy this)

1. **Start from the discovery inventory**, not a blank spreadsheet — you need the business-criticality and technical-fitness classification from <a href="./L02-discovery-and-assessment.md">L02</a> before you can make a single 6R call responsibly.
2. **Run the Retire pass first, across the whole portfolio**, before touching any other R. Pull last-login, last-write, last-invocation signals for every candidate. This is the highest-leverage hour you'll spend on the whole engagement — every app you retire here shrinks every later phase.
3. **Run the Retain pass second.** Ask, per remaining app: is there any plausible reason this needs to move *in this program*? If the honest answer is no and it's cheap and stable, mark it Retain and write down why.
4. **Run the Repurchase pass third.** For the remaining commodity, non-differentiating apps (expense tools, ticketing, generic CRUD line-of-business apps), check whether a SaaS/PaaS product already does the job.
5. **For everything left, score against the decision inputs** — remaining useful life, rate of change, coupling, licensing exposure, team capability, deadline runway — and sort into Rehost / Replatform / Refactor.
6. **Cluster by dependency, not alphabetically.** Apps that share a database or a service account move in the same wave regardless of which R they individually earned — a Retire decision on one app in a tightly coupled cluster can be blocked by three Rehost decisions on its neighbors, and you need to see that before you promise a date.
7. **Write the per-application (or per-cluster) decision down** with the reasoning, in the same lightweight ADR format the rest of the program uses.
8. **Take the draft to the business/sponsor conversation before it's final.** The evidence for Retire and Retain especially needs a human who owns the app to confirm or correct it — "nobody's logged in in a year" sometimes means "it's dead" and sometimes means "the one person who uses it logs in quarterly for close." Find out which before you put it in the plan.

## Produce the artifact

Build a **6R decision table**, one row per application (or per tightly coupled cluster), as the actual working artifact you carry into the sponsor conversation and into the wave-planning workstream. Minimum columns:

| App | Business criticality | Last login | Last write | Coupling (linked systems) | Rate of change | License exposure | Team capability to own post-migration | Deadline runway | **Chosen R** | One-line reasoning | Owner sign-off |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ClaimsIntake | High | 2 days ago | Continuous | 4 downstream (SQL linked server, 2 file shares, 1 SSIS job) | High (weekly releases) | SQL Server 2016, EOL-adjacent | Strong, active team | Tight (datacenter exit in 5 months) | Rehost now, Replatform wave 2 | Can't refactor before deadline; rehost buys time, DB moves to MI next wave | Pending |
| LegacyExpenseTool | Low | 11 months ago | 1 write/month (batch) | None found | None (no commits 2 yrs) | N/A | No owning team | N/A | **Retire** | No active users beyond one scheduled export; export logic moves to Finance's existing tool | Pending |
| RegionalReportingDB | Medium | Quarterly (close only) | Quarterly only | Shared DB with ClaimsIntake | None | SQL Server 2014 | No dedicated owner | N/A | Retain (for now) | Only used at quarter close; revisit after ClaimsIntake cluster settles | Pending |

Every row needs an owner sign-off column, because the artifact's real job is to convert a technical recommendation into something a business owner can read, dispute, and ultimately approve — not to be technically correct in a vacuum nobody signs.

## Pitfalls

- **Choosing the R before discovery finishes.** A program pressured for a quick answer will sometimes pick R's off a gut feeling in week one. The tell: nobody can point to the last-login/last-write evidence behind a Retire or Retain call, or the coupling map behind a Rehost call — it's vibes with a spreadsheet around it.
- **Rehosting the licensing problem forward.** Moving a SQL Server edition or an OS version that's already end-of-life onto an Azure VM without addressing it just moves the exposure into a more expensive box. The tell: the migration plan has no line item for OS/DB version remediation, and nobody's asked whether the current license even maps cleanly to the target.
- **Refactoring for the résumé, not the app.** A well-meaning architect proposes microservices for an app with two developers and a stable, boring feature set. The tell: the proposed target architecture is more sophisticated than anything the team currently operates, and nobody's asked who runs it after the migration team leaves.
- **Treating Retire as a technical decision you can make unilaterally.** Killing an app without the business owner's explicit sign-off, even when the usage data is unambiguous, creates the worst possible failure mode: the one time in five years someone needed it (month-end, an audit, a regulator's request), and it's gone. The tell: the retirement plan has no named business approver, just an engineering conclusion.
- **Conflating "high criticality" with "must refactor."** Some of the most business-critical apps in a regulated shop are also the most stable and least in need of architectural change — they're critical *because* they're boring and correct, and a refactor introduces risk for no offsetting benefit. The tell: "it's mission-critical" is used as the entire justification for a re-architect, with no rate-of-change or team-capability evidence attached.
- **Letting coupling get discovered during cutover instead of during the 6R exercise.** The tell: a Retire or Refactor decision gets reversed mid-migration because someone finds a linked server or a scheduled task nobody accounted for. This is the same blind spot L02 names for dependency mapping — it bites hardest right here, when it invalidates a decision you'd already sold to the sponsor.
- **No written reasoning behind the choice.** Six months later, "why did we rehost this instead of refactoring it" gets answered with a shrug instead of a document, and the same debate happens twice. The tell: the 6R table has a "chosen R" column and nothing in the "reasoning" column beyond the R's name restated.

## Common misconception

> "The 6 R's are a maturity ladder — Retire and Retain are what you do when you 'can't' modernize, and Refactor is the sophisticated, senior-engineer choice."

This gets it backwards. Retire is frequently the *most* sophisticated call on the table, because it requires evidence-gathering, political nerve, and the humility to conclude that the best engineering answer for this application is that it stop existing. Refactoring the wrong app — one with no remaining useful life, no active team, no runway before the deadline — isn't senior judgment, it's a well-executed mistake. The six R's are a menu sorted by application fit, not a ladder sorted by prestige.

> "We should pick one strategy and apply it consistently across the portfolio so the program is predictable."

Consistency at the *process* level (how you assess, how you document, how you sign off) is good. Consistency at the *decision* level — the same R for every app — is exactly the uniform-rehost or uniform-modernize failure this lesson names. Predictability comes from a repeatable per-application process, not from a single answer applied to every application.

## Check yourself

<details><summary>How many R's does Microsoft's Azure guidance use, and which one from AWS's list should you not port over?</summary>

Six: Rehost, Replatform, Refactor/Re-architect, Repurchase, Retire, Retain. Don't port over AWS's seventh, "Relocate" — Azure's own Cloud Adoption Framework material stays at six, and using AWS-specific vocabulary in an Azure engagement signals you're not speaking the platform's actual language.

</details>

<details><summary>Name the two symmetric portfolio-level failures this lesson describes, and why each looks reasonable from inside the room while it's happening.</summary>

Uniform rehosting (looks reasonable because it hits the deadline and produces a clean-looking schedule, but silently inherits on-prem architecture into a metered environment) and a uniform-modernization program that refactors a few flagship apps beautifully while missing the migration deadline for the rest of the portfolio (looks reasonable because it looks like good engineering, right up until the datacenter lease expires with most of the estate still sitting in it).

</details>

<details><summary>What three pieces of evidence build the case for retiring an application, and what's the one caveat you should always attach to that evidence before presenting it?</summary>

Last login, last write, last invocation (to the app/API). Caveat: tooling-derived signals like SQL Server's DMV usage stats reset on service restart/failover and don't prove absence of use on their own — corroborate with application-level audit data or a direct conversation with the business owner before treating the evidence as conclusive.

</details>

<details><summary>Why is Retire described as the highest-ROI outcome, in mechanism terms rather than as an opinion?</summary>

Every app retired never needs an assessment, a migration runbook, a cutover rehearsal, a reconciliation pack, new access grants, or an ongoing Azure bill — it removes the entire downstream cost chain of a migration rather than discounting any single step in it.

</details>

<details><summary>A sponsor pushes back on a Refactor recommendation because it threatens the deadline. Name two concrete moves (not "explain the value of good architecture") that keep the recommendation alive without pretending the deadline doesn't matter.</summary>

For example: (1) split the application and refactor only the specific component driving the pain while rehosting the rest on the original timeline, or (2) sequence it — rehost now to hit the hard date, and write down a funded wave-two commitment to replatform or refactor afterward, rather than letting the recommendation quietly disappear.

</details>

<details><summary>Why is "Retain" harder to say out loud in a migration program than "Refactor," even when Retain is the more defensible engineering answer?</summary>

The program's entire mandate is framed around the verb "migrate," so recommending that an application not move can read as having run out of time or given up, rather than as a deliberate conclusion — even when it's backed by the same kind of evidence (low rate of change, stable cost, no plausible benefit to moving) that would make Retire or Rehost easy to defend elsewhere.

</details>

## Terms used

- Rehost, Replatform, Refactor/Re-architect, Repurchase, Retire, Retain — see [../dictionary.md](../dictionary.md)
- Remaining useful life, rate of change, coupling — see [../dictionary.md](../dictionary.md)
- ADR (Architecture Decision Record) — see [../dictionary.md](../dictionary.md)

## Going deeper

- [./L02-discovery-and-assessment.md](./L02-discovery-and-assessment.md) — the inventory and dependency map this lesson's decisions depend on.
- [./L04-migrating-the-database.md](./L04-migrating-the-database.md) — what a Replatform or Refactor decision looks like once it hits the database layer.
- [./L07-strangler-fig-incremental.md](./L07-strangler-fig-incremental.md) — the pattern behind "split the app, don't split the program."
- [../../design-docs-adrs/_index.md](../../design-docs-adrs/_index.md) — how to write the per-application decision record that survives being questioned six months later.
- [../../backend-architecture-tradeoffs/_index.md](../../backend-architecture-tradeoffs/_index.md) — the broader discipline of weighing architectural options against real constraints, which the Refactor/Replatform choice is a specific instance of.
