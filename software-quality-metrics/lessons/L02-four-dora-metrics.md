# The Four DORA Metrics and Why They Come in Pairs

> **The fastest car on the track is useless if it can't stop**: deploy frequency and lead time tell you how fast your team is moving; change failure rate and recovery time tell you whether they can stop — and elite teams score well on both pairs at once.

**Tier:** Beginner  ·  **Lesson handle:** A one-paragraph plain-English definition of each of the four metrics labeled throughput or stability, plus a sketch of a team that scores brilliantly on one metric from each pair while being miserable to work on.

---

## Intuition

Imagine you are shopping for a used car and the salesperson hands you a single sheet of paper with one number on it: top speed, 190 mph. That sounds impressive. But you immediately want to know: what is the braking distance? How often does it break down? If it does break down, how long does it take to fix? Top speed without braking distance is not a safety record — it is a liability waiting to happen. A car that can hit 190 mph but takes half a mile to stop, or that sheds a wheel every third highway on-ramp, is not a good car. It is a fast dangerous car, which is worse than a slow safe car in almost every situation you will actually encounter.

Software delivery teams have exactly the same problem. For years, the instinct was to measure a team by how much they shipped — how many deploys per week, how fast features went from idea to production. Those numbers feel good. They feel like momentum. Leadership likes momentum. And so teams optimized for them, sometimes by batching up enormous releases that went out once a month with two hundred changes crammed together, sometimes by deploying constantly while quietly ignoring the trail of incidents in their wake.

The DORA research program — run over many years by a team of researchers studying software delivery performance across thousands of organizations — identified the four metrics that together form a coherent picture of a team's delivery capability. They are not arbitrary. They emerged from studying what the highest-performing teams actually had in common, and what distinguished them from teams that felt productive but were actually burning their people out and delivering poor outcomes. The four metrics are: deployment frequency, lead time for changes, change failure rate, and failed-deployment recovery time. They come in two pairs. The first pair measures throughput — how much and how fast you are delivering. The second pair measures stability — how reliable that delivery is. And the finding that surprised almost everyone when it first emerged is that the best teams score well on both pairs simultaneously. Throughput and stability are not a tradeoff. They rise together.

---

## What's Actually Happening

### The Two Pairs

Think of the four metrics as two questions asked from two different angles.

**Throughput pair — the speed question:**
How much are you delivering, and how quickly does a change travel from creation to users?

**Stability pair — the safety question:**
When you deliver, how often does something go wrong, and how quickly do you recover when it does?

Neither question is sufficient alone. Together they describe a team that can move quickly without catching fire.

---

### Deployment Frequency

Deployment frequency is the most visible of the four metrics. It measures how often your team deploys code to production. Not how often you merge to a main branch, not how often you run your CI pipeline — how often a change actually reaches real users in a production environment.

The reason this matters is that deploy frequency is a proxy for batch size. A team that deploys once a month is almost certainly deploying large batches — hundreds of commits, dozens of features, a pile of dependency upgrades, several bug fixes, and maybe a schema migration all bundled together. A team that deploys many times a day is almost certainly deploying small, focused changes. Batch size is the hidden variable that drives a huge number of other outcomes, which is why deployment frequency shows up as a signal of overall delivery health.

High deployment frequency is not itself the goal. The goal is small batch sizes and fast feedback. Deployment frequency is a proxy for those things. A team can game deployment frequency — we will come back to this in the Pitfalls section — without achieving the underlying goal, which is why it must always be read alongside the stability pair.

---

### Lead Time for Changes

Lead time for changes measures the time elapsed from the moment a developer commits a change (or, in some definitions, from when the work begins, though commit-to-production is the more common starting point) to the moment that change is running in production and serving real traffic.

This number is important because it captures how much friction lives inside your delivery pipeline. A long lead time means code is sitting somewhere — waiting for code review, waiting in a merge queue, waiting for a slow test suite, waiting for a manual approval gate, waiting for a weekly deploy window. Every place code sits waiting is a place where context decays, where bugs pile up on top of each other, and where feedback arrives too late to be cheap to act on.

Short lead time does not mean skipping steps. It means the steps are fast. It means your test suite runs in minutes, not hours. It means code review happens same-day, not after a four-day queue. It means your deployment pipeline is automated and reliable rather than a manual ceremony performed by one person who holds all the tribal knowledge.

Lead time and deployment frequency tend to move together. Small batches go through the pipeline faster and get deployed more often. Large batches take longer to review, longer to test, longer to deploy, and are deployed less frequently. This is one of the ways the metrics reinforce each other — they are measuring related aspects of the same underlying reality.

---

### Change Failure Rate

Change failure rate is the first metric in the stability pair. It measures the fraction of deployments that cause a degradation in production requiring remediation — meaning some form of rollback, hotfix, forward-fix, or emergency intervention.

Notice the precision in that definition. Not "deployments that had a bug," because every non-trivial deployment probably has at least one edge-case bug somewhere. Not "deployments that generated a support ticket," because that conflates user confusion with actual degradation. Change failure rate specifically counts deployments that caused a production problem serious enough to require your team to take action to fix it.

This metric is the braking distance in the car analogy. A team can have a very high deployment frequency — shipping dozens of times a day — but if every third deploy triggers an incident, that high frequency is not a sign of health. It is a fire hose pointed at your on-call rotation. Change failure rate is the check on deployment frequency. It asks: of all those deploys, what fraction went wrong in a way you had to scramble to fix?

A low change failure rate means your team has good test coverage, good observability, good deployment practices, and probably good code review. It means small changes are being validated before they reach users, and when something does go wrong, it tends to be caught before it causes user-visible degradation. A high change failure rate means something upstream in the process is broken — either changes are too large to test reliably, or the test suite is not catching real failure modes, or deployment practices are fragile.

---

### Failed-Deployment Recovery Time (MTTR)

The fourth metric goes by several names in different contexts: mean time to recovery, mean time to restore, MTTR, or failed-deployment recovery time. It measures how long it takes your team to restore normal service after a bad deploy causes a production incident.

This is the stability pair's companion to lead time. Lead time measures how long good changes take to reach production. Recovery time measures how long bad ones take to get cleaned up. Both are measures of pipeline velocity, just in opposite directions — one going in, one coming out.

Short recovery time reflects several capabilities: good observability (you notice the problem quickly), good rollback mechanisms (you can revert a deploy in minutes rather than hours), good on-call practices (the right person is paged immediately and is empowered to act), and probably small batch sizes (because rolling back a five-line change is trivial; rolling back a two-hundred-file deploy is a nightmare).

Long recovery time means incidents linger. Users experience degraded service for hours. On-call engineers spend their nights fighting fires. The organizational trust that comes from reliable software erodes. And the root cause is usually the same: changes are too large to understand quickly, the deployment pipeline lacks easy rollback, or the team does not have enough visibility into what is happening in production to diagnose the problem fast.

Put the four together and a monthly report is a small, dense object — not four separate charts to hunt across:

```json
{
  "window": "2026-07-01/2026-07-31",
  "deploymentFrequency": { "count": 47, "unit": "per_week", "value": 10.8 },
  "leadTimeForChanges": { "medianHours": 3.2, "p90Hours": 18.5 },
  "changeFailureRate": { "failed": 3, "total": 47, "rate": 0.064 },
  "recoveryTime": { "medianMinutes": 22, "p90Minutes": 210 }
}
```

---

### The Counterintuitive Core Finding

Here is the finding that surprised many people when it first appeared in the research: throughput and stability do not trade off against each other. The teams with the highest deployment frequency and lowest lead time are also, on average, the teams with the lowest change failure rates and the fastest recovery times.

This seems backwards if you think of speed and safety as naturally opposed — move fast and break things, or slow down and be careful. But that framing is wrong, and the data from thousands of teams is consistent on this point. High throughput and high stability are both products of the same underlying practices, and those practices reinforce each other.

The mechanism is small batches. A small change — a ten-line pull request, a single well-scoped feature, a targeted dependency upgrade — is easy to understand, easy to test, easy to review, easy to deploy, and easy to roll back if something goes wrong. It travels quickly through the pipeline (low lead time), it gets deployed frequently (high deploy frequency), it is unlikely to cause a complex cascade of failures (low change failure rate), and if it does cause a problem, the problem is easy to diagnose and fix (low recovery time).

A large change is the opposite on every dimension. A large batch is hard to understand, hard to test thoroughly, hard to review meaningfully (reviewers skim because there is too much to absorb), slow to move through the pipeline, and catastrophic to roll back because you would be reverting dozens of unrelated things at once. It takes a long time to reach production (high lead time), it goes out infrequently (low deploy frequency), it is more likely to cause failures because the interaction surface is enormous (high change failure rate), and when something goes wrong in a large change, the incident investigation takes hours because there are a hundred possible culprits (high recovery time).

This is why the four metrics must be read as a set. High deployment frequency achieved by shipping large, infrequent batches is not actually high deployment frequency in the meaningful sense — it is cargo-culting the number. The point is not to deploy often; the point is to deploy small. Frequency is just the observable symptom of small batches and healthy automation.

---

### Why No Single Metric Tells the Story

Consider a few single-metric traps:

**Deployment frequency alone** rewards any behavior that increases deploy count, including deploying garbage, deploying empty commits, and deploying broken code that gets immediately rolled back. A team could deploy a hundred times a day and be completely dysfunctional.

**Change failure rate alone** is minimized by never deploying at all. If you ship once a quarter in a carefully orchestrated release ceremony, you can probably get your change failure rate quite low — not because your process is good, but because you are moving so slowly that you can paper over problems before they ship. Meanwhile your lead time is measured in months and your developers are miserable.

**Lead time alone** can be gamed by measuring only the fast part of the pipeline and calling the slow manual gates something else. It can also be high for perfectly good reasons — a team building safety-critical systems where every change requires extensive validation has a different context than a team running a consumer web app.

**Recovery time alone** becomes a metric about your incident response team, not your delivery process. You could have terrible deployment practices but a brilliant on-call team that fixes everything in fifteen minutes. That is not health — it is heroism covering up a broken system.

Only the four metrics together, read as the throughput balance and the stability balance, describe a delivery capability rather than an isolated number. Each metric provides a check on the others.

---

### Performance Bands: Use Them as a Trajectory, Not a Ranking

The DORA research grouped teams into performance tiers — commonly labeled elite, high, medium, and low — based on where they fell across the four metrics. These bands are useful as rough orientation: they tell you that teams exist who deploy multiple times per day with sub-hour lead times and very low failure rates, and that is not a fantasy. It is achievable.

What the bands are not useful for is cross-team ranking. A team building embedded firmware for medical devices will have different numbers than a team building a consumer social app, and comparing them directly is meaningless. Context — regulatory requirements, architecture, team size, domain risk — shapes what elite looks like for your specific situation.

Use the bands to understand your own trajectory. Are you improving on all four over time? Are you stuck on one while the others move? The bands give you a vocabulary for your own direction of travel. Rung 10 of this guide goes deeper into how to steward a measurement culture that uses performance data responsibly without turning it into a cross-team competition that destroys trust.

---

## The Workflow (Copy This)

1. **Instrument all four metrics.** Before you analyze anything, confirm that you have event data for all four. This means: a log of when each deploy reaches production, a log of when each commit (or work item) was created, a log of when incidents were opened and closed, and a label or tag on incidents that were caused by a deploy. If you are missing any of these, your first action is instrumentation, not analysis.

2. **Compute each metric independently.** Do not average them together. Do not combine them into a single score. Each one is a different lens. Treat them as four separate readings.

3. **Group them into their pairs and read each pair as a balance.** Look at deployment frequency and lead time together: is throughput high, and does it feel earned (small batches) or forced (gaming the count)? Look at change failure rate and recovery time together: when things go wrong, how often and how fast do you recover?

4. **Ask the pairing question.** Are your throughput numbers and your stability numbers moving in the same direction? If your deploy frequency is climbing but your change failure rate is also climbing, that is a warning: you may be increasing batch size or reducing validation, not genuinely improving. If stability is improving while throughput is flat, you may be reducing risk at the cost of momentum. Healthy improvement shows both pairs getting better over the same period.

5. **Never celebrate one metric in isolation.** When a team meeting includes someone saying "our deployment frequency hit an all-time high this quarter," immediately ask: and how did change failure rate and recovery time look over the same period? If nobody knows, that is a signal that the metric culture is incomplete.

6. **Document what each metric currently means in your context.** Rung 3 goes deep into this, but even at this stage: write down what you count as a "deploy," where your lead-time clock starts, and what qualifies as a "failure" requiring remediation. Without written definitions, the numbers will drift.

---

## Produce the Artifact

Your artifact for this lesson is two things: (a) a one-paragraph plain-English definition of each of the four metrics, labeled by pair, and (b) a brief sketch of a team that looks brilliant on one metric from each pair but is actually miserable to work on.

Here is a template you can fill in for your own team or context:

```
## Our Four DORA Metric Definitions

### Throughput Pair

**Deployment Frequency** [Throughput]
Deployment frequency measures how often we deploy code to production, meaning a change
is actively serving real users. We count a deploy as [your definition here]. Currently
we deploy approximately [cadence]. This metric tells us about our batch size and
automation health — high frequency indicates small, well-rehearsed changes.

**Lead Time for Changes** [Throughput]
Lead time for changes measures the elapsed time from [commit / work-item creation —
choose one and write it down] to the moment that change is running in production.
Currently our median lead time is approximately [duration]. This metric tells us how
much friction lives in our delivery pipeline — review queues, slow test suites, manual
gates, deploy windows.

### Stability Pair

**Change Failure Rate** [Stability]
Change failure rate is the percentage of our deploys that cause a production degradation
requiring remediation — meaning [rollback / hotfix / forward-fix — describe what counts
for your team]. Currently approximately [X]% of our deploys trigger remediation. This
metric tells us whether our validation and review processes are catching real failure
modes before they reach users.

**Failed-Deployment Recovery Time (MTTR)** [Stability]
Recovery time measures how long we take to restore normal service after a bad deploy
causes a production incident, from the moment we detect the problem to the moment
service is restored. Currently our median recovery time is approximately [duration].
This metric tells us about our observability, rollback capability, and on-call
effectiveness.

---

## The Single-Metric Trap: A Sketch

A team that has optimized deployment frequency to the exclusion of stability:
The team deploys thirty times a day. Every engineer has their feature-flag infrastructure
wired up, the CI pipeline is fast, and the deploy button is two clicks. Leadership loves
the number. But change failure rate is 40% — nearly half of all deploys trigger some
form of incident or rollback. On-call rotation burns through engineers like firewood.
Every week someone is paged three times in a night. The team is fast and broken, and
the deployment frequency number is covering up the damage. Recovery time is not tracked
formally, so nobody has named the problem yet.

A team that has optimized change failure rate to the exclusion of throughput:
This team ships once a month in a coordinated release ceremony with a twelve-person
sign-off chain. Change failure rate is near zero because the release process is so
thorough that almost nothing slips through — and also because so little ships that
there is not much to go wrong. Lead time is measured in weeks. Features sit in a
staging environment for twenty days waiting for the release window. Engineers have
learned not to ship ambitious changes because the risk of delaying the whole release
is too high. The stability numbers look excellent. The team has perfected the art
of not moving.
```

Fill in the bracketed fields with your real numbers or honest estimates. If you do not have the data yet, write "unknown — need to instrument" in the relevant field. That honest gap is itself important information.

---

## Pitfalls

**Pitfall 1: Cargo-culting "deploy 10x a day" as the goal**
The tell: A team is proud of its deployment frequency count but cannot tell you what the average change size was, or the change failure rate over the same period.
Fix: Reframe the goal from "deploy often" to "deploy small." Frequency is a symptom of small batches and healthy automation. Measure what a deploy actually contains — number of commits, number of files changed, number of services affected — and use that to evaluate whether the frequency is earned or synthetic.

**Pitfall 2: Treating MTTR as a hardware or infrastructure metric, not a delivery metric**
The tell: Recovery time is tracked by the SRE or platform team but never looked at alongside deployment practices. When it is high, the conversation is entirely about incident response process, not about deploy batch size or rollback tooling.
Fix: Plot recovery time against deploy size and deploy frequency. In most cases you will find that larger, less frequent deploys correlate with longer recoveries — because there are more potential culprits and rollback is more destructive. Recovery time is a delivery metric as much as an operations metric.

**Pitfall 3: Ignoring the stability pair because the throughput numbers are flattering**
The tell: Team retrospectives and quarterly reviews highlight deployment frequency and lead time improvements, but change failure rate and recovery time are not on the slide deck.
Fix: Make it a team norm that throughput metrics are never presented without their stability counterparts. If the stability numbers are unknown, that is the story — not the throughput numbers.

**Pitfall 4: Comparing raw numbers across teams with different contexts**
The tell: A leadership dashboard shows all teams ranked by deployment frequency, and the firmware team is at the bottom next to the consumer web team. The firmware team is demoralized.
Fix: The four metrics are for understanding your own trajectory over time. Cross-team comparison is only meaningful if the teams are operating in genuinely similar contexts — similar domain risk, similar architecture, similar regulatory environment. Use bands as vocabulary for your direction of travel, not as a league table.

**Pitfall 5: Reducing the four metrics to a single average or composite score**
The tell: Someone proposes computing a "delivery health score" by averaging or weighting the four metrics into one number so it can go on a dashboard.
Fix: Resist this firmly. A composite score hides the structure of the problem. A team with perfect throughput and catastrophic stability gets the same composite score as a team with balanced but mediocre performance on both. The whole value of the framework is the pairing — keeping the four numbers separate preserves the diagnostic information that makes them useful.

**Pitfall 6: Accepting the numbers without pinning down the definitions**
The tell: Two engineers discuss the team's change failure rate and realize mid-conversation that one of them is counting feature-flag rollbacks as failures and the other is not.
Fix: Write the definitions down. This is so important that it is the entire subject of Rung 3. But even before you get there, agree on the basics: what is a deploy, what counts as a failure, where does the lead-time clock start. Without written definitions, the numbers will drift under you and you will be comparing apples to motorcycles quarter over quarter.

---

## Terms Used

- **DORA metrics**: The four software delivery performance metrics — deployment frequency, lead time for changes, change failure rate, and failed-deployment recovery time — identified through multi-year research into high- and low-performing software delivery organizations as the most predictive measures of delivery capability.

- **Deployment frequency**: How often a team deploys code to production, where production means real users are actively served. High deployment frequency is a proxy for small batch sizes and healthy automation.

- **Lead time for changes**: The elapsed time from when a change is committed (or in some definitions, when work begins) to when it is running in production and serving users. A measure of pipeline friction.

- **Change failure rate**: The fraction of production deployments that cause a degradation requiring remediation — rollback, hotfix, or forward-fix. Measures the quality of validation and review upstream of production.

- **Failed-deployment recovery time (MTTR)**: The time elapsed from when a bad deploy causes a production incident to when normal service is restored. Measures observability, rollback capability, and on-call effectiveness.

- **Throughput (delivery)**: The delivery throughput pair — deployment frequency and lead time — measuring how much and how quickly a team delivers changes to users.

- **Stability (delivery)**: The delivery stability pair — change failure rate and recovery time — measuring how reliably a team's deliveries behave in production.

- **Proxy metric**: A measurable quantity used to stand in for something you actually care about but cannot measure directly. Every DORA metric is a proxy for deeper capability; the gap between the proxy and the underlying goal is where gaming and distortion live.

- **Remediation**: The act of responding to a production degradation caused by a deployment — whether by rolling back, issuing a hotfix, or deploying a forward-fix. Change failure rate counts deploys that require remediation.

- **Performance bands**: Rough groupings of teams by DORA metric levels (commonly elite, high, medium, low) used as orientation for your own trajectory, not as a cross-team ranking system.

- **Vanity metric**: A number that looks impressive in a report but does not reflect underlying delivery capability. Deployment frequency reported without its stability counterparts often functions as a vanity metric.

- **Batch size**: The size of a change being deployed — number of commits, files, features, or services affected. Not one of the four DORA metrics, but the hidden variable most responsible for driving all four of them.

- **Outcome over metric**: The principle that the goal of measuring is to improve real outcomes — user value, system reliability, developer wellbeing — not to improve the metric numbers themselves. The DORA metrics are means to an end, not ends in themselves.

---

## Going Deeper

**Read:** The DORA State of DevOps reports (available from dora.dev) give qualitative descriptions of the research methodology and findings. Read the sections on metric definitions carefully — they contain important nuance about what counts and what does not.

**Practice:** Before your next team meeting, write down your team's current best estimate for all four metrics. Do not look anything up — just estimate from memory. Then find the actual numbers. The gap between your intuition and reality is diagnostic. If your estimates are wildly off, that tells you the metrics are not part of your team's regular vocabulary yet.

**Practice:** Sketch the two single-metric trap scenarios from the artifact template for your own team. Which trap are you closer to — optimizing throughput at the expense of stability, or playing it so safe on stability that throughput has stagnated? Most teams lean one way. Naming the lean is the first step to correcting it.

**Bridge to Rung 3:** You now have a clear mental model of what the four metrics are and why they must be read together. The next question is whether your numbers are honest. Every definition you have been reading here — deploy, failure, lead-time start, remediation — has edge cases in real systems, and teams frequently measure something subtly different from what they think they are measuring. Rung 3 walks through how to pin down each definition, where the hidden ambiguities live, and how to make your metrics reproducible across quarters and team members. The metrics are only as good as the events feeding them.
