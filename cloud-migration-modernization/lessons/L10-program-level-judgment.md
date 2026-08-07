# Program-level judgment

> Sequencing a portfolio is a different discipline from executing an application, and by the time you're doing it, the platform you migrate onto has to already exist.

**Tier:** Master
**Lesson handle:** L10-program-level-judgment

## TL;DR

- Wave planning follows real dependency clusters (what actually talks to what, in production, today) — not a spreadsheet sorted by app name, business unit, or "easy ones first."
- The pilot is chosen for politics as much as technology: visible enough that a win registers, small enough that a stumble doesn't sink the program, and owned by someone who wants it to succeed.
- Landing zones — platform landing zone (tenant-wide) plus application landing zones (one per workload), management groups, subscription topology, policy guardrails, tagging — are a *prerequisite*, not a parallel workstream. Nothing lands cleanly on a platform that isn't ready.
- The Cloud Adoption Framework's lifecycle — Strategy → Plan → Ready → Adopt → Govern → Secure → Manage — puts landing zones inside **Ready**, before a single workload moves.
- The Well-Architected Framework's five pillars (Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency) are a design-review lens you apply to every wave, not a checklist you tick once.
- Cost is an ongoing operational discipline with a named human owner, not a one-time sizing exercise — and a stable, cheap, low-change application is not a migration candidate just because it's old.
- Your first two weeks on an inherited program are for finding where the plan is wrong, not for rewriting the plan.
- The honest timeline conversation happens in month two, with evidence and options. In month nine it's an excuse.

## Intuition

Executing a single application migration is like moving one family out of one house: pack the boxes, book the truck, hand over the keys, done. Program-level judgment is city planning. You're not moving a house, you're rezoning a neighborhood — and before anyone's furniture goes anywhere, the roads have to be paved, the utilities have to be trenched, the permits have to be pulled, and somebody has to decide which block moves first and why.

The reason this is a distinct skill, not just "the same thing but bigger," is that at portfolio scale the bottleneck stops being *can we technically migrate this app* and becomes *in what order, on what shared foundation, and who do we have to convince along the way*. An engineer who is excellent at cutovers can still sequence a portfolio badly, because sequencing is a political and dependency-graph problem wearing a technical costume.

## What's actually happening

### Wave planning from dependency clusters, not spreadsheet order

Every migration program produces a spreadsheet: one row per application, columns for owner, criticality, target R, estimated effort. The instinct — especially under deadline pressure — is to sort that spreadsheet and start at the top. Sort by size and you front-load the hardest apps before the team has practiced anything. Sort by business unit and you split apart three applications that share a database and a service account, and now two of your "independent" waves are secretly one wave wearing two name tags. Sort alphabetically and you've encoded no information at all.

The sequencing question is actually a graph problem: which applications share a database, a service account, a file share, a batch job, a message queue, or a network segment tight enough that migrating one without the other breaks something. This is exactly the dependency-mapping work from discovery (see [L02](./L02-discovery-and-assessment.md)) surfacing again at a different altitude — the tool that showed you a port-1433 connection between two servers during discovery is the same signal that tells you those two servers belong in the same wave now, months later, when you're building the plan.

A **wave** should be a cluster of applications that can move together and be verified together, sized so that:
- everything with a hard runtime dependency on everything else in the wave is *in* the wave (no wave should require "and this other app on the old side keeps working perfectly across the cutover boundary" as an assumption)
- the wave is small enough that if it goes wrong, you can roll it back or firefight it without holding the whole program hostage
- the wave has a plausible verification story — someone can look at it after cutover and say "yes, this is working" within a reasonable window, not "we'll know at month-end close"

The failure mode of "spreadsheet sort order" isn't usually catastrophic on day one. It's slow bleed: wave 3 quietly depends on something in wave 7, nobody notices until wave 3 goes live and a batch job starts failing at 2 a.m. against a database that hasn't moved yet, and now you're doing emergency dependency archaeology mid-cutover instead of during planning, which is the single most expensive time to discover a dependency.

### Pilot selection: political judgment disguised as a technical decision

The first wave is not chosen on technical merit alone. A good pilot satisfies three constraints simultaneously, and missing any one of them tends to sink either the pilot or the program:

1. **Visible enough that a win registers.** If you migrate the internal timesheet app first and it goes perfectly, nobody outside the team notices or cares, and the program gets zero credibility deposit for the next ask. The pilot needs a sponsor who will notice, and ideally a business outcome someone above the program can point to.
2. **Small enough to survive being wrong.** The pilot is where the team is learning the landing zone, the tooling, the runbook discipline, the org's actual change-control process (as opposed to the one written down) — all for the first time. It will have friction nobody predicted. If the pilot is also mission-critical, that learning happens under maximum stress, in public, with the CFO watching.
3. **Owned by someone who wants it to work.** This is the one people skip and it's the one that determines outcome more than the other two combined. An application owner who was never consulted, who sees the migration as being done *to* them, will find every reason the plan is wrong — some legitimate, some defensive — and will not volunteer the undocumented workaround that would have saved the cutover. An owner who asked for this, who has skin in the outcome, will actively help you find the landmines before they detonate.

The payoff of a good pilot isn't just "we learned the tooling." It's political capital. A visible, credible early win is what buys the program room to be slower and more careful on wave two, and it's the evidence you'll cite in month two when you need to have the honest timeline conversation (below). Programs that skip the pilot and go straight to a "big bang" first wave are usually running on borrowed time that a deadline created, not a technical judgment that a pilot was unnecessary.

### Landing zones: prerequisite, not parallel workstream

This is the mistake that costs the most calendar time and is the hardest to walk back once made: treating the landing zone as one more workstream running alongside the application waves, instead of the foundation the waves stand on.

An **Azure landing zone** is not a single thing — it's an architecture made of two layers:

- **Platform landing zone** — typically one per Microsoft Entra ID (formerly Azure Active Directory) tenant. This is the shared, foundational layer: management group hierarchy, identity, connectivity (hub networking, ExpressRoute or VPN termination), policy assignment, logging and monitoring backbone, and the guardrails every workload inherits whether it asks for them or not.
- **Application landing zones** (sometimes called workload landing zones) — many, one per workload or workload group. Each is a subscription (or set of subscriptions) that inherits the platform layer's guardrails and adds whatever is specific to that application: its own resource groups, its own network segment peered to the hub, its own RBAC scoped to its own team.

If your source material still uses "core" and "shared services" — that's the older vocabulary. The current standard is platform landing zone / application landing zone, and using the old terms in front of a client architect is a small tell that your material is stale.

Underneath both layers sit three things that have to exist before wave one, not evolve organically during it:

- **Management group hierarchy and subscription topology** — the tree that determines which policies apply where, and how billing, RBAC, and blast radius are contained. Getting this wrong early means restructuring it later with live workloads attached, which is its own miniature migration.
- **Policy guardrails** — Azure Policy assignments that enforce (not suggest) things like "no public IP on this tier," "these regions only," "these SKUs only for cost control," "encryption at rest mandatory." Enforced from day one, policy is invisible infrastructure. Retrofitted after fifteen workloads have landed without it, it's a remediation project with its own backlog and its own political fights.
- **Tagging** — cost center, application owner, environment, data classification, retirement date. This sounds administrative until month six, when someone asks "what's our Azure spend by business unit" or "which resources belong to the app we're retiring next quarter" and the honest answer is "we don't consistently know," because tagging was left as a best-effort convention instead of enforced by policy at creation time.

The reason this is called a *prerequisite* and not a workstream: every application wave that lands before the platform landing zone is stable either lands into an unfinished foundation (and has to be touched again when the foundation changes underneath it) or forces the platform team to freeze the foundation prematurely to avoid breaking what's already landed. Both outcomes cost more total effort than sequencing it correctly, and both are avoidable simply by treating "the landing zone is ready" as a gate wave one has to pass, not a checkbox that gets ticked in parallel and forgotten.

```mermaid
flowchart TB
    subgraph Platform["Platform landing zone (one per Entra tenant)"]
        MG["Management groups + subscription topology"]
        POL["Policy guardrails + tagging enforcement"]
        NET["Hub networking, identity, logging backbone"]
    end
    subgraph AppLZ1["Application landing zone — Wave 1 pilot"]
        A1["Workload subscription, scoped RBAC"]
    end
    subgraph AppLZ2["Application landing zone — Wave 2 cluster"]
        A2["Workload subscription, scoped RBAC"]
    end
    Platform --> AppLZ1
    Platform --> AppLZ2
```
*Every application landing zone inherits the platform layer's guardrails — the platform has to be stable before wave one lands, not built alongside it.*

### The Cloud Adoption Framework lifecycle

Microsoft's Cloud Adoption Framework (CAF) frames the whole program as a lifecycle, not a project plan:

**Strategy → Plan → Ready → Adopt → Govern → Secure → Manage**

- **Strategy** — why are we doing this, what's the business justification (this is the honest-driver conversation from [L01](./L01-why-migrate-what-goes-wrong.md): datacenter exit, licensing pressure, DR gap — not the polished version in the kickoff deck).
- **Plan** — the inventory, the assessment, the 6 R's decisions per application ([L02](./L02-discovery-and-assessment.md), [L03](./L03-six-rs-real-decision.md)), the wave sequencing this lesson is about.
- **Ready** — this is where landing zones live. The platform has to be built and validated here, before Adopt starts moving workloads onto it.
- **Adopt** — the actual migration and modernization execution: the application-level and database-level work covered in [L04](./L04-migrating-the-database.md) through [L09-cutover.md](./L09-cutover.md).
- **Govern, Secure, Manage** — three lifecycle stages that run continuously once workloads have landed, not one-time closeout tasks. Govern is policy and cost discipline sustained over time; Secure is the ongoing security posture; Manage is day-two operations.

The reason to know this lifecycle by name and in order — beyond it being interview-answerable — is that it's the shared vocabulary you'll use to have the landing-zone-as-prerequisite argument with a program manager who wants to start Adopt before Ready is finished. "Landing zones are part of Ready, and Ready comes before Adopt" is a sentence a CAF-literate sponsor will recognize and respect; "we're not ready yet" without that framing sounds like foot-dragging.

### The Well-Architected Framework as a design-review instrument

The Well-Architected Framework's five pillars — **Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency** — are not a form you fill out once at project kickoff and file away. Used well, they're the lens a senior engineer applies at every design review, every wave-readiness check, every "should this app go PaaS or IaaS" argument.

In practice this looks like asking, for every non-trivial decision in a wave: what does this do to reliability (does the target tier have the availability characteristics the app actually needs, not the ones the old on-prem box happened to have by accident), to security (does the migrated shape actually reduce attack surface or just relocate it), to cost (is this decision going to be cheap in the demo and expensive at scale), to operational excellence (can the team actually run this day two, or does it require tribal knowledge that only exists in one person's head), and to performance efficiency (does the new topology account for the network latency the app never had to deal with when everything lived on the same rack — see the hybrid-connectivity discussion in [L06](./L06-identity-networking-hybrid.md)).

Treated as a checklist, WAF becomes theater — five checkboxes ticked at sign-off, ignored the moment the deadline gets tight. Treated as a lens, it's the set of five questions you ask out loud in every design conversation, which is a cheap habit that catches expensive mistakes before they're poured in concrete.

One adjacent note worth a single sentence, no more: Microsoft has published an **Azure AI Landing Zone** pattern, explicitly built on top of CAF and WAF, for organizations standing up AI workloads. If a portfolio includes AI initiatives, it's worth knowing this pattern exists; it is not a different framework, it's the same two frameworks applied to a specific workload class.

### Cost as an ongoing discipline, not a sizing exercise

The most common cost failure in a migration program isn't a bad estimate — it's treating cost as something you calculate once, during the business case, and then stop looking at. Cloud spend is metered and elastic in ways on-prem capacity never was; a VM left running, an over-provisioned SKU, a dev/test environment nobody spun down on a Friday, all show up on next month's bill in a way a fixed datacenter lease never did. This is exactly the "lift and shift now, optimize later" trap named in [L01](./L01-why-migrate-what-goes-wrong.md): the "later" optimization pass needs its own budget and its own named owner, or it never happens and the org quietly concludes "cloud is expensive" while actually running datacenter-shaped architecture at metered prices.

Program-level judgment means insisting, as part of the Govern stage, that:
- someone is named as the cost owner for the estate, with actual authority to flag and remediate, not just a dashboard subscription
- reserved capacity and hybrid licensing arrangements (Azure Hybrid Benefit-style constructs) are evaluated as part of the ongoing discipline — described here only qualitatively, because the specific terms, eligibility, and pricing mechanics change and any specific numbers written into a study guide will be stale before the guide is read
- tagging (from the landing zone work above) is enforced well enough that a cost-by-application or cost-by-business-unit report is actually possible, because an ownerless, untagged estate cannot be optimized — it can only be complained about

This companion topic is covered in depth in the [cloud-cost-finops](../../cloud-cost-finops/_index.md) guide; the point here is narrower: cost discipline has to be designed into the program from Ready onward, with a name attached, or it doesn't happen.

### When NOT to modernize

Age is not a business case. A stable, cheap, rarely-touched application that has run without incident for a decade is not automatically a migration candidate just because it's old — and a program that treats "it's old" as sufficient justification burns budget and political capital on work that produces no return.

The honest question is the same one from the 6 R's decision in [L03](./L03-six-rs-real-decision.md): what is this application's remaining useful life, its rate of change, its coupling to things that *are* moving, and its actual risk exposure sitting where it is? An app that's old, isolated, cheap to run, rarely changed, and not blocking a datacenter exit or a licensing deadline is a legitimate **Retain** — possibly forever, possibly until it naturally reaches end of life. The instinct to modernize everything because modernizing feels like progress is exactly the "we are modernizing" failure mode from L03: it feels productive and produces a portfolio of half-finished rewrites instead of a migrated, working estate.

The program-level version of this judgment is knowing which applications to actively exclude from every wave plan, and being able to defend that exclusion to a sponsor who assumes "old" and "in scope" are synonyms.

### Your first two weeks on an inherited program

Most engineers doing this work are not building the program from zero — they're walked into a program mid-flight, handed an existing plan, a wave schedule already sold to leadership, and an assumption that they'll execute it. The temptation, especially for a strong senior engineer, is to spot the plan's flaws immediately and start rewriting it. Resist that for the first two weeks.

The useful work in weeks one and two is **finding the applications the plan is wrong about** — not rewriting the plan wholesale. Concretely:

- Which applications in the existing wave assignments have dependencies the plan doesn't account for? (Pull the dependency data again yourself; don't trust the spreadsheet's dependency column, verify it against actual network flows and interviews, same as [L02](./L02-discovery-and-assessment.md).)
- Which application owners were never actually consulted, and are quietly planning to resist or slow-walk?
- Which "simple rehost" candidates are hiding a WebForms front end, a WCF service, or a linked-server dependency that makes them a different R entirely?
- Which wave has a hard external deadline (a lease expiry, a vendor contract lapse) driving it, versus one that was sequenced for a real technical reason?

This diagnostic pass produces a short, specific list: "these six applications are misclassified, these three waves have a hidden dependency across them, this application owner needs to be brought in before wave three." That list is credible precisely because it's narrow and evidence-based — it demonstrates you understand the existing plan well enough to find its actual holes, rather than announcing on day three that everything needs to be redone your way. A wholesale plan rewrite delivered before you've earned trust reads as arrogance even when it's technically correct; a short list of specific, verified corrections reads as competence and gets you invited into the next planning conversation as a peer.

### The honest timeline conversation: month two, not month nine

Every migration program eventually runs into the gap between the schedule that was sold to leadership and the schedule the actual dependency graph and pilot results support. The judgment call is *when* you surface that gap.

**Month two** is early enough that the conversation is still useful: you have pilot data, you have real wave dependency information, and you have enough runway left to actually change course. Delivered in month two, with evidence (the pilot's actual timings, the dependency clusters that don't match the original wave boundaries, the applications the plan was wrong about), options (compress scope, add resourcing, extend the date, re-sequence which waves happen first), and a recommendation, this conversation is *leadership*. It's exactly the kind of judgment a wealth management sponsor is paying a senior consultant for: not perfect prediction, but early, evidenced, actionable honesty.

**Month nine**, the same conversation — even if it's factually identical — reads as an excuse. The runway to change course is gone, the deadline is imminent, and "we should have told you this seven months ago" is the subtext whether anyone says it aloud. The information didn't get worse between month two and month nine in most cases; it just went unspoken until the cost of speaking it became unavoidable.

The discipline here is procedural, not just moral: build a checkpoint into the program plan — after the pilot, after the first real wave — where the team explicitly asks "does the sold timeline still hold, given what we now know," and answers it out loud to the sponsor whether the answer is comfortable or not. Waiting to be asked is how month nine happens.

## The workflow (copy this)

1. **Confirm the platform landing zone is stable before scheduling wave one.** Verify management group hierarchy, subscription topology, policy assignments, and tagging enforcement are in place and tested — not "in progress in parallel."
2. **Rebuild the dependency graph from real data**, not the inherited spreadsheet's dependency column. Cross-check network flow data, service account usage, and application-owner interviews.
3. **Cluster applications into waves by dependency, not convenience.** Anything with a hard runtime coupling goes in the same wave. Size waves so a rollback is survivable.
4. **Select the pilot deliberately**, scoring candidates against all three constraints — visibility, survivability, willing ownership — not just technical simplicity.
5. **Run the pilot, harvest the political win, and use it explicitly** to buy patience and budget for the waves that follow.
6. **Apply the WAF five pillars as a running design-review lens** at every wave-readiness checkpoint, not as a one-time signoff document.
7. **Name a cost owner and a review cadence** before the first wave lands, not after the first surprising invoice.
8. **Explicitly exclude** stable, cheap, low-change applications from the modernization backlog, and be ready to defend each exclusion.
9. **On an inherited program, spend the first two weeks finding what the plan gets wrong** — produce a short, specific, evidence-backed list, not a rewritten plan.
10. **Build an explicit month-two (and every-wave) checkpoint** to ask "does the sold timeline still hold" and answer it to the sponsor before they have to ask.

## Produce the artifact

A one-page **wave-sequencing and readiness sheet** — the artifact you'd actually bring into a program steering meeting. Build it as a table plus a short landing-zone gate.

**Part A — Landing zone readiness gate** (must be green before Wave 1 is scheduled):

| Item | Status | Owner | Notes |
|---|---|---|---|
| Management group hierarchy finalized | | | |
| Subscription topology (platform + per-workload) defined | | | |
| Core policy guardrails (region, SKU, encryption, network) assigned | | | |
| Tagging schema defined and enforced by policy | | | |
| Hub connectivity (ExpressRoute/VPN) validated | | | |
| Identity model (Entra sync/hybrid join) validated | | | |

**Part B — Wave plan:**

| Wave | Applications in cluster | Coupling reason (shared DB / service acct / file share / batch job) | Pilot? | Owner willing? | Visibility | Rollback survivable? | Target R (per app) |
|---|---|---|---|---|---|---|---|
| 1 (pilot) | | | Y | | | | |
| 2 | | | N | | | | |
| 3 | | | N | | | | |

**Part C — WAF pass, one line per pillar, applied per wave:**

| Pillar | Question asked for this wave | Answer / risk flagged |
|---|---|---|
| Reliability | | |
| Security | | |
| Cost Optimization | | |
| Operational Excellence | | |
| Performance Efficiency | | |

**Part D — Exclusion list** (apps explicitly kept out of scope, and why):

| Application | Reason retained/excluded | Revisit date |
|---|---|---|

This sheet is the thing that turns "we have a plan" into "we can defend this plan in the room," and it's reusable at every wave gate, not just wave one.

## Pitfalls

- **Sequencing by spreadsheet sort order.** The tell: waves are named after business units or alphabetical groupings rather than dependency clusters, and nobody can explain why wave 4 comes before wave 5 except "that's the order it was in the sheet."
- **Choosing the pilot on technical ease alone.** The tell: the pilot app has no real sponsor and nobody outside the immediate team will notice or care if it works — the "win" produces no political capital because nobody was watching.
- **Treating the landing zone as a parallel workstream.** The tell: application waves are scheduled against a "landing zone: in progress" status, and the first wave lands into a platform that's still having its policy assignments argued over.
- **Using stale "core/shared services" vocabulary in front of a client architect.** The tell: a client architect gently corrects the terminology, and the correction costs you credibility you didn't need to spend.
- **Running WAF as a one-time signoff document.** The tell: the WAF review lives in a slide from kickoff month and nobody has opened it since; decisions in month six are made without anyone asking the five questions out loud.
- **No named cost owner.** The tell: a monthly spend spike gets discovered by finance before it gets discovered by engineering, and the response is a one-time cleanup rather than a standing process.
- **Modernizing by age instead of by case.** The tell: an application is on the roadmap with "it's old" as the only justification in the ticket, and nobody can name the business driver.
- **Rewriting the inherited plan wholesale in week one.** The tell: you walk into week three having proposed a new wave structure before anyone on the existing team trusts your read of the dependency graph, and the room stops listening.
- **Delivering the honest timeline conversation late.** The tell: the conversation happens for the first time in the same meeting where the deadline is announced as at risk, instead of weeks or months earlier when there was still room to act on it.

## Common misconception

> "If the technical migration for each application is sound, the program will succeed."

The technical soundness of each individual application migration is necessary and nowhere near sufficient. Programs fail from bad sequencing (waves that ignore real dependencies), bad foundations (landing zones treated as parallel rather than prerequisite), bad politics (a pilot nobody was watching, or one whose owner didn't want it to work), and bad communication discipline (the honest timeline conversation delivered too late to matter). A portfolio of perfectly executed individual migrations, sequenced badly onto an unready platform, still produces a failed program.

> "Landing zones are infrastructure setup — get to them when there's time between application waves."

Landing zones are not "setup," they're the foundation every application landing zone inherits. An application that lands before the platform layer's policy, network, and identity model are stable will need to be touched again when that layer changes — which is strictly more total work than sequencing the platform first.

> "Modernization is inherently good, so old applications should be modernized."

Age is not a business case. A stable, cheap, low-change application is often the correct **Retain** — see [L03](./L03-six-rs-real-decision.md) — and treating "old" as sufficient justification for inclusion in a modernization program burns budget and credibility on work with no return.

## Check yourself

<details><summary>Why does sequencing a program by dependency clusters beat sequencing it by spreadsheet sort order (alphabetical, by business unit, by size)?</summary>
Dependency clusters reflect what actually breaks if split apart — shared databases, service accounts, file shares, batch jobs, network segments. Sorting by any other criterion risks splitting a tightly coupled set of applications across separate waves, so that when an earlier wave moves, a dependency in a later, unmoved wave breaks — usually discovered mid-cutover, the most expensive possible time.
</details>

<details><summary>Name the three constraints a good pilot has to satisfy simultaneously, and what happens if you drop each one.</summary>
Visible enough to matter (drop it: a technically perfect pilot produces no political capital because nobody was watching); small enough to survive (drop it: a pilot failure under maximum stakes damages the whole program's credibility); owned by someone who wants it to work (drop it: an unwilling owner hides the workarounds and landmines that would have surfaced during a cooperative pilot).
</details>

<details><summary>Where do landing zones sit in the CAF lifecycle, and why does that placement matter for scheduling?</summary>
Landing zones live inside the Ready stage, which comes before Adopt (the actual migration execution). That ordering means the platform landing zone should be stable before any application wave is scheduled — treating it as a parallel workstream instead of a Ready-stage prerequisite is the scheduling mistake that costs the most rework.
</details>

<details><summary>What's the difference between using the Well-Architected Framework as a "design-review instrument" versus as a "checklist," and why does the distinction matter in practice?</summary>
As a checklist, the five pillars get ticked once at kickoff and filed away — decisions made months later never get re-examined against them. As a design-review instrument, the five questions (reliability, security, cost, operational excellence, performance efficiency) get asked out loud at every wave-readiness checkpoint, catching mistakes before they're built rather than after.
</details>

<details><summary>Why is "it's old" not sufficient justification to put an application on the modernization roadmap?</summary>
Age alone says nothing about remaining useful life, rate of change, coupling to things that are actually moving, or real risk exposure. A stable, cheap, rarely-touched old application is often a legitimate Retain. Modernizing by age instead of by case burns program budget and political capital for no return, and is the same instinct behind the "we are modernizing" failure mode where four apps get rewritten and none get migrated.
</details>

<details><summary>What should you actually produce in your first two weeks on an inherited migration program, and what should you avoid producing?</summary>
Produce a short, specific, evidence-backed list of where the existing plan is wrong — misclassified applications, hidden dependencies across wave boundaries, unconsulted owners, deadlines that don't map to technical reality. Avoid producing a wholesale rewrite of the plan before you've earned the team's trust; that reads as arrogance even when it's technically correct and gets you excluded from, rather than invited into, the next planning conversation.
</details>

## Terms used

- Landing zone (platform / application) — see [../dictionary.md](../dictionary.md)
- Management group — see [../dictionary.md](../dictionary.md)
- Cloud Adoption Framework (CAF) — see [../dictionary.md](../dictionary.md)
- Well-Architected Framework (WAF) — see [../dictionary.md](../dictionary.md)
- Microsoft Entra ID — see [../dictionary.md](../dictionary.md)
- Policy guardrail — see [../dictionary.md](../dictionary.md)
- Wave (migration wave) — see [../dictionary.md](../dictionary.md)
- 6 R's — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L01-why-migrate-what-goes-wrong.md](./L01-why-migrate-what-goes-wrong.md) — the real drivers behind a program, and why "lift and shift now, optimize later" stalls without a funded optimization budget.
- [L02-discovery-and-assessment.md](./L02-discovery-and-assessment.md) — the dependency-mapping work that wave planning reuses at a different altitude.
- [L03-six-rs-real-decision.md](./L03-six-rs-real-decision.md) — the per-application decision that Retain and "when not to modernize" both draw on.
- [L07-strangler-fig-incremental.md](./L07-strangler-fig-incremental.md) — early wins funding the rest of a program, at the application level rather than the portfolio level.
- [L09-cutover.md](./L09-cutover.md) — the execution discipline each wave's cutover ultimately depends on.
- [../../estimation/_index.md](../../estimation/_index.md) — estimating wave effort and defending timeline conversations with evidence.
- [../../engineering-communication/_index.md](../../engineering-communication/_index.md) — delivering the month-two honest timeline conversation well.
- [../../cloud-cost-finops/_index.md](../../cloud-cost-finops/_index.md) — cost as an ongoing discipline, in depth.
- [../../processes/_index.md](../../processes/_index.md) — program-level process design beyond this single lesson.
