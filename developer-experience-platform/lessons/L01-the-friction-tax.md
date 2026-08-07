# The friction tax
> Every point of friction in an engineer's workflow is a tax, charged every time, to every engineer, forever — until someone pays it off once.

**Tier:** 1/10 - The friction tax | **Lesson handle:** `the-friction-tax`

## Intuition

Picture two engineers at two companies, each asked to spin up a new backend service.

At Company A, this means: file a ticket for a repo, wait a day for it to be created, hand-copy a `Dockerfile` from a service that's "close enough," guess at which internal libraries are still maintained, ask in Slack how staging auth works, wait for a platform engineer to grant database credentials, and finally — three days later — push a first commit.

At Company B, this means: run `new-service checkout-api`, answer four prompts, and thirty seconds later there's a repo with CI wired up, a deploy pipeline, structured logging, a staging database, and a hello-world endpoint answering on a URL. First commit: eleven minutes later.

Nothing about the code is different. The feature the engineer eventually builds is the same feature either way. The only thing that changed is how much of their day got eaten before they could start doing the job they were hired for. That gap — three days versus eleven minutes — is friction, and friction is a tax.

It's a tax in the literal economic sense: a small deduction taken automatically, off the top, every single time a taxable event happens. The "taxable event" here isn't income, it's *any unit of developer work* — starting a service, running a test, deploying a change, debugging a flaky pipeline, onboarding a new hire. Every one of those events happens over and over, all year, across every engineer on the team. A five-minute tax paid once is nothing. A five-minute tax paid by 200 engineers, ten times a day, for a year, is over 60,000 hours — more than 30 person-years of pure overhead, spent on nothing anyone wanted.

This lesson is the foundation the entire guide stands on. Before you can talk about paved roads, self-service platforms, or golden-path docs, you need to see friction the way a platform engineer sees it: not as an annoyance, but as a *recurring, compounding cost* — and understand why removing it once at the source beats absorbing it forever at the edges.

## What's actually happening

**Friction is any gap between "I want to do X" and "X is done."** It shows up as:

- Waiting on a person (a ticket, an approval, a Slack reply)
- Waiting on a machine (a slow build, a flaky test suite, a stuck deploy)
- Not knowing something (undocumented tribal knowledge, "ask Dave")
- Doing something manually that could be automated (copy-pasting boilerplate, hand-editing YAML)
- Discovering a problem late that should have been caught early (a bug found in prod that local dev couldn't reproduce)

None of these individually feels like a big deal. That's exactly the trap. A four-minute CI queue doesn't feel like an emergency. A "just ask in #platform-help" onboarding step doesn't feel broken. But the defining property of a tax is that it's *charged on every transaction*, not once. The question is never "how bad is this one instance?" It's "how many times does this get paid, by how many people, and does it compound?"

**Multiplication, not addition.** The friction tax scales the way a tax does — across the whole population subject to it, on every transaction, indefinitely:

```
Total cost = (friction per instance) × (instances per engineer) × (number of engineers) × (time horizon)
```

Change any one of those four factors and the total moves a lot. A platform team that shaves 5 minutes off a task nobody does often (say, once a quarter) barely matters. A platform team that shaves 5 minutes off something done ten times a day by every engineer on a 100-person team is worth roughly 5min × 10 × 100 × ~250 workdays — over 20,000 hours a year — for a change that might take a single engineer a week to build.

This is the core insight: **fixing friction at the source is a one-time cost that keeps paying back, while absorbing friction at the edges is a recurring cost that never stops.** If a task is annoying, you have exactly two choices — pay the tax every time it happens, forever, spread across everyone who hits it, or pay an engineering cost once to eliminate the tax at the root. The first option looks cheap in any single instance and is disastrous in aggregate. The second looks expensive up front and is nearly always cheaper once you multiply out.

**Not all friction is equal — and not all friction should be removed.** Three things determine whether a given friction point deserves platform investment:

1. **Frequency.** How often does an engineer hit this? Something hit once per engineer-lifetime (initial laptop setup) is a different problem than something hit every single commit (CI feedback speed).
2. **Population.** How many engineers hit it? A friction point specific to one legacy service affects a handful of people. A friction point in "how do I add an environment variable" affects everyone.
3. **Blast radius / compounding.** Does the friction just cost time, or does it also cause *downstream* damage — bugs that ship because local dev didn't match prod, incidents caused by inconsistent deploy processes, senior engineers pulled into "how do I..." Slack threads instead of doing their own work?

A useful gut check: friction that is rare, narrow, and self-contained is not worth platform investment — it's cheaper to let the two people who hit it once a year just deal with it. Friction that is frequent, broad, and compounding is exactly the shape of problem an internal platform exists to eliminate. This is also the seed of a later idea in this guide (rung 10): a platform team that goes looking for problems to solve, rather than starting from real measured friction, ends up "solving" the rare/narrow kind and burns credibility solving problems nobody had.

**Where the tax hides.** Friction is often invisible to leadership because it's absorbed silently by individuals, not reported as an incident. Nobody files a ticket that says "I spent 40 minutes today waiting for CI." It just quietly becomes "engineering feels slow" — a vibe, not a metric — until someone starts measuring it directly (this is exactly what rung 9 of this guide, DORA metrics and developer satisfaction, exists to fix: turning the invisible tax into a visible, trackable number).

```mermaid
flowchart TD
    A["Engineer needs to do a task<br/>(new service, deploy, add a dependency...)"] --> B{Is there friction?}
    B -- No: paved road exists --> C["Task done in minutes<br/>Engineer back to real work"]
    B -- Yes: gap between want and done --> D{How often / how many people hit this?}
    D -- "Rare + narrow" --> E["Not worth platform investment<br/>Let it be manual"]
    D -- "Frequent + broad + compounding" --> F["Pay the one-time cost<br/>to remove it at the source"]
    F --> G["Tax removed for every future instance,<br/>for every future engineer"]
    E -.->|"tax paid quietly, forever,<br/>by whoever hits it"| A
```

**Take-away: friction is either paid once by a platform, or paid repeatedly, invisibly, and forever by every engineer who hits it — and the decision hinges on frequency, population, and blast radius, not on how bad any one instance feels.**

> **Common misconception:** "Friction removal is a 'nice to have' — a morale thing, not a real engineering priority." This gets the economics backwards. Morale is a *symptom* of the friction tax, not the reason to fix it. The reason to fix it is the same reason a business cares about a recurring cost line item: it is real, ongoing, quantifiable spend on your most expensive resource (engineer-hours) that produces zero product value. A CFO would not shrug off a tax that consumes 15% of payroll just because nobody is visibly upset about it. Treat developer time the same way.

## The workflow (copy this)

This is the mental checklist for deciding whether a piece of friction deserves platform-level fixing, and how to think about the fix. It's the diagnostic you'll reuse for every later rung in this guide.

1. **Name the friction concretely.** Not "onboarding is slow" — "a new engineer cannot make their first commit until they've manually requested database access, which takes 1-2 business days because it requires a human approval."
2. **Estimate frequency and population honestly.** Is this once-per-engineer (onboarding), or many-times-per-day-per-engineer (local build speed, CI wait time)? Don't round rare things up to sound urgent, and don't round frequent things down because they feel routine.
3. **Compute (or roughly estimate) the aggregate cost.** `friction time × instances × engineers × time horizon`. You don't need false precision — an order-of-magnitude estimate ("this is costing us roughly 10 hours a week across the team" vs. "this is costing one person 10 minutes a year") is enough to separate the two categories in the checklist below.
4. **Check blast radius, not just time.** Does this friction also cause downstream failures — bugs, incidents, inconsistent environments, senior engineers interrupted to unblock others? Add that in; it's often bigger than the raw time cost.
5. **Decide: fix at the source, or leave it manual.** If frequency × population × blast radius is large, it's a platform-investment candidate. If it's small, resist the urge to build tooling for it — that's its own kind of waste (see Pitfalls).
6. **If fixing: aim for elimination, not mitigation.** A Slack channel that answers "how do I get DB access" faster is a mitigation — it still charges the tax, just with a shorter wait. A self-service button that grants scoped, guardrailed DB access instantly *eliminates* the tax. This guide's later rungs (self-service, templates, CI/CD as a product) are all instances of "eliminate the source" rather than "staff a faster help desk."
7. **Verify the fix actually removed the tax for everyone, not just the reporter.** A fix tested against one team's workflow that doesn't generalize just moves the tax onto whoever's setup differs. Roll it out and watch for the friction resurfacing in a different form.

## Produce the artifact

Take one piece of friction from your own team's recent memory — something engineers grumble about but nobody has formally sized. Fill this out:

```
FRICTION LEDGER ENTRY

Friction:            <one concrete sentence — what has to happen before work can start/continue>
Frequency per eng:    <e.g., "once per PR", "once per onboarding", "3x/day">
Population affected:  <e.g., "all 40 engineers", "the 6 people on the payments team">
Time cost per event:  <rough estimate, e.g., "~8 min wait + ~5 min context-switch recovery">
Annualized cost:      <frequency × population × time cost × working days, rough order of magnitude>
Blast radius:         <does this cause downstream bugs/incidents/interruptions, beyond raw time?>
Verdict:              <FIX AT SOURCE  /  LEAVE MANUAL — one sentence why>
If FIX AT SOURCE:
  One-time cost to fix:     <rough estimate of eng-time to eliminate it>
  Payback period:           <one-time cost ÷ annualized cost, roughly>
```

Do this for real, with a real friction point from your team, not a hypothetical. The output is a one-page argument you could actually bring to a prioritization discussion — which is the point. Platform work competes for the same roadmap slots as features; a friction ledger entry is how you make the case in the same language a product proposal would use (cost, payback, priority), instead of "engineers say it's annoying."

## Pitfalls

- **Solving loud friction instead of expensive friction.** The friction someone complains about in a meeting is not always the friction costing the most in aggregate. A vocal senior engineer's pet annoyance (hit rarely, by them specifically) can crowd out a silent, high-frequency tax nobody bothers to mention because it's just "how things are." Use the ledger, not the loudest voice.
- **Building tooling for friction that doesn't meet the bar.** Not every annoyance deserves a platform investment. A one-off manual workaround for a rare edge case is often correctly left manual — building and *maintaining* a tool has its own ongoing cost, and under-used tooling becomes its own friction (another thing to learn, another thing that breaks). This is the seed of rung 10's "when a platform team is premature": the same math that justifies fixing high-frequency friction also argues against fixing low-frequency friction.
- **Mitigating instead of eliminating.** Faster human response to tickets, better documentation for a manual process, a wiki page explaining the workaround — these all reduce the tax rate but don't remove the tax. They feel like progress (support burden goes down) while the underlying recurring cost, multiplied across every future engineer and every future instance, keeps accruing. Always ask "does this event still have to happen at all?" before asking "can we make this event faster?"
- **Ignoring the compounding term.** A cost that recurs daily across a growing headcount doesn't stay constant — it grows with the team. Friction that was tolerable at 10 engineers can become a crisis at 100, because the population term in the multiplication grew 10x while the friction itself never got fixed. Treat unfixed high-frequency friction as a liability that compounds with headcount, not a static cost.
- **Estimating in isolation, per-person, instead of in aggregate.** "It only takes me 5 minutes" is true and irrelevant. The unit of analysis for a friction-tax decision is never one person's five minutes — it's everyone's five minutes, forever. Reasoning at the individual level systematically undercounts the case for fixing things.

## Terms used

- **Friction tax** — A recurring cost, in time and downstream damage, charged to every engineer every time they perform a routine task, caused by unnecessary gaps between "wanting to do X" and "X being done."
- **Paved road** — (previewed here, defined fully in rung 2) The supported, low-friction default path for doing a common task, built so it's easier to use than to avoid.
- **Blast radius** — The downstream damage a piece of friction causes beyond its direct time cost — bugs, incidents, interrupted teammates, inconsistent environments.
- **Mitigation vs. elimination** — Mitigation reduces how bad or how long a friction event is; elimination removes the need for the event to happen at all. Platform engineering targets elimination.
- **Inner loop** — The tight, frequent cycle of write-code → test → see result that an individual engineer runs many times a day (previewed here, central to rung 5).
- **Aggregate cost** — The total cost of a friction point once frequency and population are multiplied in, as opposed to its cost in any single instance.

## Going deeper

- **Team Topologies** (Skelton & Pais) is the canon reference for *why* a platform team exists at all: it frames a platform as a team topology whose job is to reduce the cognitive load carried by stream-aligned (feature) teams. The friction tax in this lesson is the economic argument for that cognitive-load reduction — every unit of friction removed from the platform is cognitive load a feature team no longer has to carry. Later rungs of this guide (paved road, self-service, platform-as-a-product) map directly onto Team Topologies' platform-team concept.
- **DORA** (DevOps Research and Assessment, the research program behind the *Accelerate* book and the State of DevOps reports) is the canon reference for *measuring* whether friction removal is working — this is where rung 9 of this guide goes deep. The four keys (deployment frequency, lead time for changes, change failure rate, time to restore) are, in the language of this lesson, ways to measure the aggregate friction tax an organization is paying on its delivery pipeline specifically.
- As you move through this guide, notice that every later rung is an answer to the question this lesson poses: rung 2 (paved road) is *how* you build the fix so people actually use it; rungs 3-8 are *specific categories* of high-frequency friction (provisioning, scaffolding, local dev, CI/CD, docs, discovery) worth fixing at the source; rung 9 is how you *know* it's working; rung 10 is how you avoid over-investing when the tax isn't actually large enough to justify a dedicated team.

## Check yourself

1. Why does a small, "not-that-bad" piece of friction (say, a 3-minute wait) deserve serious engineering investment, when a much larger one-off cost (say, a rare 2-hour manual process) often doesn't?
2. What are the three factors that determine whether a piece of friction is worth fixing at the platform level, and why does "how annoying does this feel in the moment" not appear as one of them?
3. Explain, in your own words, why "we added a Slack channel to answer DB-access questions faster" is a mitigation rather than a fix, and why that distinction matters for the friction tax specifically.
4. A junior engineer says "onboarding took me 3 days, that seems really expensive, we should fix it first." Using the frequency × population lens, what follow-up question would you ask before agreeing this is the top priority?
5. Why does unfixed high-frequency friction get *worse* over time even if nothing about the friction itself changes?

<details>
<summary>Answers</summary>

1. Because cost isn't about the size of a single instance — it's frequency × population × time horizon. A 3-minute friction point hit by everyone many times a day compounds into a huge aggregate cost over a year; a 2-hour cost hit by one person once is a small, bounded, one-time cost. Aggregate cost, not per-instance cost, is what should drive investment.
2. Frequency (how often it's hit), population (how many engineers hit it), and blast radius (downstream damage beyond raw time — bugs, incidents, interrupted teammates). "How annoying it feels" isn't on the list because perceived annoyance doesn't reliably track actual aggregate cost — loud, rare complaints can crowd out silent, high-frequency ones.
3. A faster Slack response still requires the event (asking, waiting, getting an answer) to happen every single time someone needs DB access — it lowers the tax rate but the tax is still charged on every transaction. A true fix (e.g., self-service, guardrailed instant access) removes the need for the event entirely, so the tax stops being charged at all, permanently.
4. Ask how many people go through onboarding and how often — if onboarding happens rarely (a handful of new hires a year) the population term is small even though the individual cost (3 days) feels large; it may still be worth fixing, but the case should be built by comparing its aggregate cost against a high-frequency, high-population friction point (like CI wait time hit by every engineer every day) rather than assumed to be the top priority because it feels dramatic.
5. Because population is a term in the multiplication. As headcount grows, the same unfixed per-instance friction gets paid by more people, more often in aggregate, even though the friction itself hasn't changed — so the total cost scales with team growth, turning a tolerable annoyance into a major recurring cost as the org scales.

</details>

## TL;DR

- Friction is any gap between "I want to do X" and "X is done" — waiting on people, waiting on machines, not knowing something, doing manually what could be automated, finding problems late.
- Friction behaves like a tax: a small cost charged repeatedly, on every transaction, to every engineer who hits it — not a one-time annoyance.
- Total cost = friction per instance × instances per engineer × number of engineers × time horizon. Small per-instance costs at high frequency and broad population dominate large one-off costs.
- Fixing friction at the source is a one-time engineering cost with a payback period; absorbing it at the edges (workarounds, faster help desks) is a recurring cost that never stops and grows with headcount.
- Decide what's worth fixing using frequency, population, and blast radius — not how loudly someone complains about it.
- Mitigation (make the tax event faster or better-documented) is not the same as elimination (remove the need for the event). Platform engineering targets elimination.
- Not all friction deserves platform investment — rare, narrow, self-contained friction is often correctly left manual; building tooling for it is its own waste.
- This lesson is the economic foundation for the rest of the guide: every later rung (paved road, self-service, templates, local/prod parity, CI/CD, docs, portal, metrics, platform-as-product) is either a category of high-frequency friction worth fixing, or a discipline for knowing when it's not.
