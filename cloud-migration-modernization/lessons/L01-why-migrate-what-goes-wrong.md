# Why organizations migrate, and what actually goes wrong

> A migration is a change program with a technical payload — the code is the easy part, and the deadline usually got set before anyone knew what was actually running.

**Tier:** Beginner
**Lesson handle:** `L01-why-migrate-what-goes-wrong`

## TL;DR

- The business case on the slide (agility, innovation, "cloud-first strategy") is rarely the actual trigger. The actual trigger is almost always a hard external constraint: a datacenter lease expiring, hardware past end-of-life, a vendor licensing renewal that just tripled, a capacity ceiling, a disaster-recovery gap an auditor flagged, an acquisition forcing two estates together, or a board mandate with a date attached.
- The gap between the stated case and the real driver matters to you because it tells you what's actually non-negotiable (the date) versus what's negotiable (almost everything about how you get there) — and because the real driver, not the slide, is what determines whether "later" ever arrives.
- "Lift and shift now, optimize later" is a legitimate sequencing strategy, not a mistake — the mistake is that "later" is almost never funded, staffed, or owned as its own workstream, so it quietly becomes never.
- A migration program has a predictable external shape regardless of cloud provider: waves of applications, a landing-zone workstream, an application workstream, a data workstream, a network workstream, and a program manager holding a spreadsheet that is the actual source of truth whether or not anyone admits it.
- The failure modes that sink migrations are usually organizational, not technical: a deadline set before discovery finished, an undocumented nightly job that turns out to feed a regulator, an owner who left the company two reorgs ago.
- Your job as the engineer in the room is to keep surfacing the gap between what the plan assumes and what the system actually does — not to silently absorb the gap and hope it doesn't matter at cutover.

## Intuition

Picture a family being told they have to move house because the landlord sold the building — and the closing date is already set. That's the deadline: real, external, non-negotiable, and it arrived before anyone did an inventory of what's in the attic.

Now the family starts packing. The stated reason for the move, if you asked them at a dinner party, might be "we wanted a change" or "the new place has a better yard." That's the story. The actual reason is the lease. Both things can be true at once — the yard really is nicer — but only one of them explains why the boxes have to be taped shut by the 30th regardless of whether the good boxes are ready.

Then, halfway through packing, someone opens a box in the attic and it turns out to be full of grandma's tax records that the accountant needs every April, that nobody remembers agreeing to store, and that absolutely cannot go in the "donate" pile no matter how old and dusty it looks. That's the undocumented nightly job feeding the quarterly compliance report. It was never on anyone's list because it was never anyone's job to have a list.

Enterprise migration is that move, at the scale of hundreds of applications, with a wealth-management firm's regulators standing in for the accountant. The lease is the datacenter contract. The good boxes are the apps everyone already knows about. The attic is everything nobody's looked at since the person who built it left the company.

## What's actually happening

### The stated case vs. the real driver

Every migration program ships with a business case, and the business case is usually true in the sense that none of its claims are false — cloud infrastructure genuinely does offer elasticity, managed services genuinely do reduce operational burden, "digital transformation" genuinely is a thing organizations want. But the business case explains why the organization is *willing* to migrate. It rarely explains why the organization is migrating *now*, on *this* timeline, in *this* order.

The actual triggers, in the rough order you'll meet them in a wealth-management or other regulated-enterprise context:

- **Datacenter exit.** A lease is expiring, or the parent company decided to consolidate real estate, or the colo provider is being acquired and raising rates. This is the single most common hard trigger, and it comes with a date fixed at signature, long before anyone scoped what's actually in that datacenter.
- **Hardware refresh avoidance.** The server refresh cycle comes due — new SANs, new blade chassis, new everything — and someone in finance asks "why are we buying more of this instead of just moving to the cloud." This is a capital-expenditure decision dressed as a strategy decision.
- **Licensing pressure.** An Enterprise Agreement renewal lands with a number nobody likes, or a vendor announces end-of-support for something core (an OS version, a database version, a hypervisor), and the cheapest path off unsupported software turns out to run through Azure.
- **Capacity ceilings.** The on-prem environment is out of room — physical rack space, power, or (quietly) out of runway on an aging virtualization platform — and buying more capacity has a longer lead time than migrating some of the load out.
- **DR gaps.** An audit or a near-miss surfaces that disaster recovery is inadequate, underfunded, or untested, and cloud is the fastest credible way to close the gap without building a second datacenter.
- **Acquisition or divestiture.** Two estates need to become one, or one estate needs to be carved cleanly out of another, and cloud is the neutral ground both sides can move to without one side "winning."
- **Regulatory comment.** An examiner or auditor notes a control gap, a concentration risk, or an outdated architecture, and remediation gets scoped as a migration.
- **Executive mandate.** A new CTO/CIO arrives with a cloud-first mandate, sometimes genuinely strategic, sometimes a resume-building exercise, sometimes both.

Usually it's two or three of these stacked, and the stated business case is written afterward to make the combination sound like a plan rather than a scramble. None of that makes the case dishonest. It makes it *derivative* — and derivative facts have a habit of being wrong about the details even when they're right about the direction.

Why this matters to you, specifically, as the engineer: the stated case tells you the vocabulary leadership will use in steering committee meetings. The real driver tells you what's actually fixed (the date, usually) and what's actually flexible (almost everything about sequencing, architecture depth, and scope). If you only ever hear the stated case, you'll assume the whole thing is negotiable and get blindsided when the date doesn't move for a genuinely good technical reason. If you know the real driver is a lease expiring March 31st, you know exactly which conversations are worth having ("can we phase the network cutover") and which aren't ("can we push the whole program two months").

### Why "lift and shift now, optimize later" stalls at "later"

Lift-and-shift — Rehost, in 6 R's terms, covered properly in [L03](./L03-six-rs-real-decision.md) — gets a bad reputation it doesn't fully deserve. As a *sequencing* strategy it's often correct: get out of the burning building first, remodel the new place once everyone's safely inside. The plan is usually stated honestly at the outset: move as-is, then spend a second phase re-architecting for the cloud's actual cost and scaling model.

The mechanism by which "later" fails to arrive is almost always the same, and it's worth internalizing because you'll watch it happen in real time:

1. **The optimization phase was never separately funded.** The migration program had a budget line, a program manager, a steering committee, and an end date. The optimization phase existed as a bullet point on a slide, not as a chartered project with its own budget owner. When the migration program hits its end date and declares victory, the org exhales, the program team disbands or moves to the next crisis, and there is no vehicle left to carry "optimize later" forward. It doesn't get killed. It just has nobody left to do it.
2. **Nobody owns the monthly bill.** On-prem, the cost of running an inefficient architecture was buried in a capital line depreciated over five years and nobody's monthly problem. In the cloud, that same inefficiency shows up as a line item that arrives every single month, and — critically — often has no single named owner. Infrastructure owns the subscription. Application teams own the code. Finance owns the budget variance conversation. Nobody owns the specific decision "this app is provisioned at 4x what it needs because we rehosted the on-prem sizing verbatim."
3. **The org concludes cloud is expensive.** With the bill visible and unowned, the natural organizational conclusion — sincerely believed, and not unreasonable given what they're looking at — is "cloud costs more than we were told." What actually happened is that they migrated a decade of on-prem architectural assumptions (always-on VMs sized for peak load, no autoscaling, chatty synchronous calls that were free on a LAN backplane) into an environment that is priced by the meter for exactly those assumptions. Running datacenter architecture at metered prices is close to the worst-case outcome cloud economics can produce, and it's exactly what "rehost now, optimize later" produces by default when "later" doesn't happen.

None of this is an argument against Rehost. It's an argument for treating the optimization phase as a real, funded, owned project from day one — even if its start date is deliberately after go-live — rather than a good intention. [L10](./L10-program-level-judgment.md) covers cost as an ongoing operational discipline with a named owner in more depth, and [cloud-cost-finops](../../cloud-cost-finops/_index.md) is the dedicated guide.

### The external shape of a migration program

Whatever the target cloud, a migration program at enterprise scale takes a recognizable shape from the outside, and recognizing it fast will help you figure out where you sit in it in your first week:

```mermaid
flowchart TB
    subgraph Program["Migration Program"]
        PM["Program Manager\n(the spreadsheet)"]
        LZ["Landing Zone workstream\nsubscriptions, networking, identity,\npolicy — built once, ahead of waves"]
        APP["Application workstream\nper-app assessment, 6 R's,\nremediation, cutover"]
        DATA["Data workstream\ndatabase migration,\nreconciliation, ETL"]
        NET["Network workstream\nVPN/ExpressRoute, DNS,\nfirewall changes"]
        PM --> LZ
        PM --> APP
        PM --> DATA
        PM --> NET
    end
    W1["Wave 1 (pilot)"] --> W2["Wave 2"] --> W3["Wave 3..N"]
    APP --> W1
    APP --> W2
    APP --> W3
```
*The program's shape, independent of cloud provider: one platform built once, applications moved in waves against it, with data and network as cross-cutting workstreams.*

- **Waves.** Applications don't move one at a time in isolation, nor all at once. They're grouped into waves — batches sequenced by dependency, risk, and how much the org can absorb changing at once. Wave 1 is usually a deliberate pilot: important enough that success matters, small enough that failure is survivable. [L10](./L10-program-level-judgment.md) covers pilot selection and wave sequencing from real dependency clusters rather than spreadsheet order.
- **Landing-zone workstream.** The platform the applications land on — subscriptions, management groups, networking topology, identity, policy guardrails — has to exist, at least in skeleton form, before the first real application wave moves. This is infrastructure-as-prerequisite, not a parallel track that can slip without slipping everything downstream of it. [L10](./L10-program-level-judgment.md) covers landing zones properly.
- **Application workstream.** The per-application work: discovery, assessment, 6 R's decision, remediation, testing, cutover. This is where most of the individual-contributor engineering effort lives, and it's covered across [L02](./L02-discovery-and-assessment.md) through [L09](./L09-cutover.md).
- **Data workstream.** Database migration is frequently split out as its own track because it has its own tooling, its own risk profile, and its own timeline that rarely matches the application timeline cleanly. [L04](./L04-migrating-the-database.md) is the dedicated lesson.
- **Network workstream.** Connectivity, DNS, firewall rules, and the hybrid period where on-prem and cloud have to talk to each other reliably. Usually owned by a team you don't control, with change-ticket lead times that don't care about your sprint boundaries. [L06](./L06-identity-networking-hybrid.md) covers this.
- **A program manager with a spreadsheet.** Somewhere, whether the org has invested in a proper migration-tracking tool or not, the actual state of the program — which apps are in which wave, which are blocked, which owner hasn't responded in three weeks — lives in a spreadsheet somebody maintains by hand. Find that person and that spreadsheet in your first week. It is more current than any dashboard.

### The non-technical failure modes

This is the part of the job nobody puts in the job description, and it's the part that actually determines whether the migration succeeds.

**The deadline set before discovery happened.** The datacenter lease expires March 31st. That date got signed off in a boardroom before anyone had inventoried what's actually running in that datacenter — which is a completely reasonable thing for a boardroom to do, because real-estate decisions and application-inventory decisions happen on different clocks and different desks. The consequence lands on engineering: the plan is a countdown from a fixed end date rather than a sequence built up from what discovery actually finds. When discovery later reveals more complexity than the schedule assumed — and it always does — there is no schedule slack to absorb it, because the schedule was never built from the complexity in the first place. This is the single most common structural cause of migration programs feeling perpetually behind: they were behind before they started, and nobody said so out loud until month six.

**The undocumented nightly job.** Somewhere in the estate is a scheduled task, or a SQL Agent job, or a service account running under a name nobody recognizes, that quietly produces a file a finance analyst uses to build a quarterly regulatory filing. It was set up years ago by someone who has since left. It's not in the CMDB. It's not on any architecture diagram, because it was never architected — it accreted. Nobody on the migration team knows it exists until either (a) a diligent human interview surfaces it, or (b) it breaks during cutover weekend and a business owner calls asking where their number went, three weeks before a regulatory deadline. [L02](./L02-discovery-and-assessment.md) covers why tooling alone can't find this and why human interviews are the ceiling sitting on top of the discovery-tooling floor.

**The deadline versus the sequence, restated as a rule of thumb:** if the plan reads like a countdown ("we have until March 31st, therefore we do X, Y, Z"), someone set the end date without input from whoever will do the discovery. If the plan reads like a sequence ("discovery informs assessment informs waves informs a schedule"), discovery came first. You can usually tell which one you've inherited by week two, and it changes how much slack you fight for, out loud, before commitments get made in front of the steering committee that you'll be held to later.

### Framing it as a change program with a technical payload

The single most useful reframe for a beginner walking into this work: a migration program is fundamentally an organizational change effort — it moves ownership boundaries, breaks habits, forces conversations between teams that haven't had to coordinate before, and creates real anxiety in people whose systems are about to be touched by strangers — and the cloud migration itself is the payload riding inside that change effort, not the other way around.

That reframe changes what "good engineering" looks like on this kind of work. Good engineering here includes: writing the assessment findings in language a nervous application owner can read without feeling like their years of undocumented workarounds are being held against them; flagging risk early and in writing rather than absorbing it quietly and hoping it doesn't surface at 2am during cutover; and treating "I don't know what this system does and neither does anyone else" as a completely normal, expected finding rather than a personal failure by whoever's asking.

[risk-management](../../risk-management/_index.md) and [occupational-hazards](../../occupational-hazards/_index.md) are worth reading early for exactly this reason — the risks in this program are as much political and organizational as technical, and the hazards of the job (burnout from countdown-driven schedules, blame absorption when undocumented systems surface late) are real and worth naming rather than white-knuckling through.

## The workflow (copy this)

This is the sequence a competent engineer actually runs through in the first weeks on a migration engagement, before any real technical work starts:

1. **Find the real driver, not just the stated case.** Ask directly: "what's the date, and what's forcing it?" A lease expiry, a licensing renewal, an audit finding — get the actual mechanism, not the slide language.
2. **Find the program manager's spreadsheet.** Whatever official tooling exists, there is a hand-maintained tracker somewhere that is the actual current state. Get access to it and understand its columns before you trust any dashboard.
3. **Map the workstreams and who owns each one.** Landing zone, application, data, network — identify the actual humans, not just the org chart boxes, because the org chart box is often vacant or contested.
4. **Ask whether the schedule was built from discovery or set before it.** This single question tells you how much slack exists and how the program will feel to work inside for the next year.
5. **Ask what the optimization phase after go-live looks like — specifically, who's funded to do it.** If the honest answer is "TBD" or "we'll figure that out later," treat that as a known risk, not a solved problem, and say so in writing.
6. **Start building the human network for the discovery phase, in parallel with any tooling.** The people who've been around long enough to know about the undocumented nightly job are more valuable in week one than any scanning appliance, because the appliance won't run for weeks and the humans are available today.
7. **Write down what you've learned about the real driver, the schedule's origin, and the funding gap, and share it up.** This is the single highest-leverage thing a new engineer can do on a migration program: surface the gap between what the plan assumes and what you're actually finding, early, before it's load-bearing for a commitment already made to a steering committee.

## Produce the artifact

Build a one-page **Program Reality Brief** — the artifact you'd hand your own lead in week two to prove you actually understand what you've walked into. Keep it to one page; the point is legibility, not completeness.

```markdown
# Program Reality Brief — [Program Name] — Week [N]

## The real driver (not the slide)
- Stated business case: ____
- Actual forcing mechanism: ____ (datacenter exit / licensing / capacity / DR / acquisition / regulatory / mandate)
- Hard date, and where it came from: ____
- What is actually flexible vs. fixed given the above: ____

## Program shape
- Landing-zone workstream owner: ____
- Application workstream owner: ____
- Data workstream owner: ____
- Network workstream owner: ____
- Program tracker (system of record vs. the spreadsheet that's actually current): ____

## Schedule origin
- [ ] Built up from discovery
- [ ] Set before discovery, discovery is now fitting inside it
- Evidence for the above: ____

## The optimization-later gap
- Is Phase 2 (optimize) a chartered project with a budget and an owner? Y/N
- If N, who is the risk owner for "this becomes never"? ____

## Open questions I need answered before I commit to anything
1. ____
2. ____
3. ____
```

Filling this in honestly, in your first two weeks, and sharing it with whoever's accountable above you, is worth more than any code you'll write in that same window.

## Pitfalls

- **Treating the stated business case as the actual constraint set.** You'll negotiate the wrong things. The tell: someone asks "can we push the date two weeks to do this properly" and gets a flat no with no explanation — that's usually a sign the date is driven by something external (a lease, a contract) that the person you asked doesn't control and maybe doesn't even know about themselves.
- **Assuming "optimize later" is a plan rather than a hope.** The tell: when you ask "who owns Phase 2 and what's its budget," you get a shrug, a "that's next year's conversation," or a confident answer that turns out, on follow-up, to name a team that doesn't exist yet.
- **Believing the schedule reflects the actual scope of work.** The tell: the plan has dates for every application but the discovery phase for those same applications hasn't started yet. That's a countdown wearing a sequence's clothing.
- **Not finding the real spreadsheet.** The tell: the official dashboard says a wave is "green" while three people in the hallway are visibly stressed about that same wave. Somebody's tracking the truth somewhere that isn't the dashboard.
- **Mistaking the absence of documentation for the absence of the system.** The tell: "we don't have anything running that old" said with total confidence by someone who joined eighteen months ago. Absence of institutional memory is not evidence of absence of the system — it's evidence you haven't found the person who remembers it yet.
- **Silently absorbing risk instead of naming it.** The tell in yourself: you've noticed the schedule doesn't add up, or the optimization phase has no owner, and you've decided not to say anything because it's not your call to make. It doesn't have to be your call to still be your job to flag it, in writing, to someone whose call it is.

## Common misconception

> "We're doing a cloud migration because we're modernizing our architecture."

Sometimes true, often the story rather than the reason. Check what happens to the date if the modernization goals get descoped — if the answer is "nothing, the date doesn't move," the date was never actually tied to the architecture goals in the first place, and you're looking at a datacenter exit, a licensing cliff, or a mandate wearing an architecture-strategy costume. That's not cynicism, it's just useful information about what's real.

> "Lift and shift is always the wrong answer — you should re-architect for the cloud from day one."

Rehosting-first is frequently the *correct* sequencing decision when the deadline is real and hard (see the lease-expiry case above) — the failure isn't in choosing to rehost, it's in never funding the optimization phase that was supposed to follow it. [L03](./L03-six-rs-real-decision.md) covers the 6 R's decision properly, per application rather than as a portfolio-wide dogma in either direction.

> "The undocumented stuff will surface during discovery — that's what the tooling is for."

Discovery tooling finds what's running and what talks to what over the network. It does not tell you that a given SQL connection on port 1433 is a linked server invoked only during month-end close by a job that feeds a report a regulator reads once a quarter. That distinction lives in a person's head, not in a network flow log. [L02](./L02-discovery-and-assessment.md) covers exactly this gap between tooling and human interviews.

## Check yourself

<details><summary>1. A CIO announces a "cloud-first strategy" as the reason for the migration. Name three questions you'd ask to find the actual driver underneath that statement.</summary>

Reasonable questions include: "What's the hard date, and what happens if we miss it?" "What contract, lease, or vendor agreement is expiring around that date?" "Did an audit or examiner finding trigger any part of this?" The goal is to distinguish the narrative (cloud-first strategy) from the forcing mechanism (a lease, a licensing cliff, a mandate) — both can be true, but only one explains the date.
</details>

<details><summary>2. Explain, in mechanism terms (no invented statistics), why "lift and shift now, optimize later" so often ends with the organization concluding "cloud is expensive."</summary>

The optimization phase is rarely chartered as its own funded project with a named owner — it exists as an intention, not a program. When the migration program hits its end date, the team disbands and the intention has nowhere to live. Meanwhile, the rehosted architecture (always-on VM sizing, no autoscaling, chatty on-prem-assumption traffic patterns) now runs at metered cloud prices instead of buried capital depreciation, producing a visible, unowned monthly bill. The organization sees that bill, correctly observes it's high, and incorrectly concludes cloud itself is the expensive part — when the actual cause is running datacenter architecture at metered prices with nobody assigned to fix it.
</details>

<details><summary>3. Name the four workstreams that make up the external shape of a migration program, and which one typically has to exist, at least in skeleton form, before the first real application wave can move.</summary>

Landing-zone, application, data, and network workstreams. The landing-zone workstream is the prerequisite — it's the platform (subscriptions, networking, identity, policy) the applications land on, and it needs to exist in at least skeleton form before Wave 1 moves, not as a parallel track that can slip independently.
</details>

<details><summary>4. Why is "the deadline was set before discovery happened" specifically dangerous, as opposed to merely inconvenient?</summary>

When the schedule is built up from discovery findings, complexity discovered later can be absorbed by adjusting the plan. When the schedule is fixed first and discovery has to fit inside it, there is no slack to absorb the complexity discovery will inevitably find — the plan becomes a countdown that gets increasingly unrealistic as more is learned, rather than a sequence that incorporates what's learned. This is why programs built this way tend to feel perpetually behind almost from the start.
</details>

<details><summary>5. A business owner mentions offhand that "someone used to run a report every month, I think, not sure who." What should you do with that sentence, and why?</summary>

Treat it as a lead worth chasing down immediately, not a stray comment to file away. This is exactly the shape of the undocumented-integration risk (a nightly job, a scheduled task, a linked server) that automated discovery tooling systematically misses because it shows network flows, not business purpose. Human interviews are the ceiling on top of the tooling floor precisely because of sentences like this one — chase it to a name, a job, and a downstream consumer before writing it off.
</details>

<details><summary>6. Why does this lesson frame the migration as "a change program with a technical payload" rather than "a technical program with change-management considerations"?</summary>

Because the ordering reflects where the actual risk and effort live: the organizational dynamics (ownership shifts, nervous stakeholders, cross-team coordination that didn't previously exist, deadlines set by forces outside engineering's control) are the load-bearing structure the technical work has to succeed inside, not a soft layer wrapped around a technical core. Treating it as primarily technical leads engineers to under-invest in exactly the things — stakeholder communication, honest risk surfacing, human discovery interviews — that determine whether the technical work can even proceed on schedule.
</details>

## Terms used

- Rehost, Replatform, Refactor, Repurchase, Retire, Retain (the 6 R's) — see [../dictionary.md](../dictionary.md)
- Landing zone — see [../dictionary.md](../dictionary.md)
- Wave (migration wave) — see [../dictionary.md](../dictionary.md)
- Discovery and assessment — see [../dictionary.md](../dictionary.md)
- Cutover — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L02-discovery-and-assessment.md](./L02-discovery-and-assessment.md) — building the application inventory that finds the attic boxes before cutover weekend does.
- [L03-six-rs-real-decision.md](./L03-six-rs-real-decision.md) — turning "rehost vs. modernize" into a per-application decision instead of a portfolio-wide dogma.
- [L10-program-level-judgment.md](./L10-program-level-judgment.md) — sequencing the whole portfolio, landing zones as prerequisite, and the honest timeline conversation delivered with evidence.
- [../../risk-management/_index.md](../../risk-management/_index.md) — the discipline for naming and tracking exactly the kind of organizational risk this lesson describes.
- [../../occupational-hazards/_index.md](../../occupational-hazards/_index.md) — the human cost of countdown-driven schedules and blame-absorption, named honestly.
