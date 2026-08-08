# L03 — Computing the Metrics Honestly From Real Events

> **Your ruler is part of the measurement**: every hidden judgment call in your definitions is a hidden thumb on the scale — pin them down or every number you report is an argument waiting to happen.

**Tier:** Novice  ·  **Lesson handle:** A measurement-definitions sheet: for each of the four DORA metrics, the exact definition with every judgment call pinned down and the chosen statistic (median/distribution/rate) with its justification.

---

## Intuition

Imagine two carpenters building the same cabinet from the same blueprint. One uses a steel tape measure. The other uses a rubber band they've stretched into roughly the right shape and are calling "a foot." At the end of the week, both report their progress in feet, both look about the same on paper, and nobody can figure out why the doors don't line up.

That is exactly what happens when a team starts measuring DORA metrics without writing down what they mean.

Deployment frequency sounds obvious until you ask: does a feature-flag flip count? What about a config-only change to a non-critical service? What about a hotfix that goes straight to production and skips the normal pipeline? Every one of those is a legitimate judgment call. But whichever way you land, you need to land the same way every single time — and so does the colleague who will be pulling the same report next quarter when you're on vacation.

The rubber-band ruler problem is sneaky because the distortion is invisible. If your ruler stretches a little every month, any upward trend in the numbers looks like improvement. You feel better. You report green. But you haven't moved; your ruler has. By the time anyone notices, months of decisions have been made on a foundation of noise.

This lesson is about becoming the carpenter with the steel tape. That means writing down, precisely and publicly, what each word in a DORA metric definition actually means for your specific context — and then defending that definition from drift.

---

## What's actually happening

### Deployment frequency: what counts as a deploy?

Deployment frequency measures how often you successfully release to production. The word "successfully" is already doing heavy lifting, and "production" is too.

The naive definition is "every time we push to prod." But in a system with feature flags, a code artifact can reach every production server in the world and still be invisible to users. Did that count? It depends on what you care about. If you care about delivery throughput — how often is working code flowing through the pipeline — then yes, the artifact deploy counts. If you care about value delivery to users, then no, the clock doesn't stop until the flag is on.

There is no universally correct answer. There is only the answer your team writes down and sticks to.

Other judgment calls baked into deployment frequency:

**What is a "service"?** A monolith with one deployment counts as one event. A microservices estate with forty services, each deploying independently, counts as up to forty events per day — for the same amount of user-facing value. If you compare your frequency to another team's without knowing their service count, you are comparing two different numbers with the same label.

**Do hotfixes count?** They are deploys. But they often travel a different path — direct from an engineer's branch, skipping CI, because something is on fire. If you count them the same as normal deploys, your frequency metric contains two different populations mixed together. The frequency looks fine; the signal is muddied.

**What about non-production environments?** Staging, UAT, and canary deployments are real deployments with real pipelines. DORA specifically focuses on production. Write "production" in your definition and mean it.

**What about rollbacks?** A rollback is a deploy. Some teams count it; some don't. Pick one. If you don't count rollbacks as deploys, separately track how often they happen — because a team that deploys twice a day but rolls back half the time is not as healthy as the raw frequency suggests.

The principle: name every kind of event that might plausibly be included, then explicitly include or exclude each one. If you can't articulate why something is in or out, you don't understand your own metric yet.

A raw deploy event, the thing your definition is ultimately deciding whether to count, tends to look something like this on the wire:

```json
{
  "eventType": "deploy",
  "service": "checkout-api",
  "environment": "production",
  "artifactVersion": "2026.07.14-3",
  "triggeredBy": "ci-pipeline",
  "isHotfix": false,
  "isRollback": false,
  "deployedAt": "2026-07-14T18:02:11Z"
}
```

### Lead time's two clocks

Lead time for changes measures how long it takes for a committed change to reach production. It is a measure of how fast your delivery system moves.

The trouble is that "a committed change" can mean at least three different things:
- The first commit to the branch that eventually shipped
- The moment a pull request was opened
- The moment the pull request was merged to the main branch

Each starting point measures something different.

**First commit** captures the full lifetime of the work, including all the time it sat waiting for review, was revised, was deprioritized, and sat in a queue. This is the most honest measure of end-to-end cycle time, but it requires correlating commits to deploys in a way your tooling may not support out of the box.

**PR opened** is a reasonable proxy if your team's commits-before-PR-open time is small and consistent. In teams where engineers work in long-lived branches for weeks before opening a PR, this understates the real lead time significantly.

**Merge to main** is the easiest to instrument because every CI system knows when a merge happened and when the resulting artifact deployed. But it hides all of the review and waiting time — the part that is often the biggest bottleneck. A team that merges immediately but sits in code review for three days has a great "merge-to-deploy" lead time and a terrible actual lead time.

The stopping point has its own subtleties:

**Artifact deployed** means the code is running in production. For simple deployments, this is clear. For blue-green or canary deployments, it might mean "50% of traffic is routed to the new version" — which may or may not match your intent.

**Released to users** is the right stopping point if you use feature flags. A change is not "done" until a user can exercise it. But instrumenting this requires your feature-flag system to feed data back to your metrics pipeline. This is almost always worth doing — a team with a healthy deploy frequency but a habit of shipping code behind flags for six weeks before turning them on has a fake throughput metric.

Pick your start, pick your stop, write them both down. When you change the definition later (and you will, as your tooling improves), treat it as a baseline reset.

```mermaid
sequenceDiagram
    participant Dev
    participant Repo as Git Repo
    participant CI as CI/CD Pipeline
    participant Prod as Production
    participant Flag as Feature Flag System

    Dev->>Repo: first commit
    Note over Repo: possible lead-time start #1
    Dev->>Repo: open pull request
    Note over Repo: possible lead-time start #2
    Repo->>Repo: merge to main
    Note over Repo: possible lead-time start #3
    Repo->>CI: trigger build and deploy
    CI->>Prod: artifact deployed
    Note over Prod: possible lead-time stop #1
    Prod->>Flag: flag turned on for users
    Note over Flag: possible lead-time stop #2
```

*Three plausible start points and two plausible stop points on the same clock — pick one pair and write it down.*

### Change failure rate: what is a failure?

Change failure rate measures the fraction of deployments that caused a production incident requiring remediation. It is the stability half of the DORA equation.

The ambiguity lives in two words: "incident" and "remediation."

**What severity counts as a failure?** If you count every bug report as an incident, your change failure rate includes a P3 cosmetic issue where a button looks slightly wrong in Safari. If you count only P1s where the system was fully down, you miss the P2 degraded-state incidents that were quietly costing users transactions for four hours. Teams that are too strict miss signal; teams that are too loose produce noise. A reasonable starting line: any incident that required on-call intervention or caused user-visible degradation lasting more than a threshold duration you define.

Write down the severity threshold. It is a business call, not a technical one.

**What is a "deployment that caused" the failure?** Causation is the hard part. If a deployment went out at 9 AM and an incident was filed at 2 PM, was it caused by the deploy? Maybe. Maybe the deploy exposed a latent bug in data from two weeks ago. Maybe it was a completely unrelated infrastructure issue. Teams typically use a time-window rule: an incident is attributed to the most recent deployment if it occurred within N hours of that deployment and there is no evidence of an unrelated cause. Write down N.

**What counts as remediation?** A rollback is remediation. A hotfix patch is remediation. Turning off a feature flag that introduced the problem is remediation — and this is important to capture, because if flag flips aren't tracked as remediations, you'll undercount the rate of incidents your flag-gated releases cause.

Some teams separate "deploy caused the incident" from "deploy resolved the incident" in their data model. That is ideal. If your tooling doesn't support it, a spreadsheet with manually tagged incident-to-deploy links is better than no record at all.

### Recovery time: detection versus restoration

Failed-deployment recovery time (often called MTTR — mean time to restore, though we'll discuss the statistics problem with that name shortly) measures how long it takes to get from "something is broken" to "users are whole again."

Two hidden clocks:

**Detection start.** Does the clock start when the incident actually began (inferred from error-rate spike in logs), when the alert fired (which may lag by minutes or hours), or when an engineer acknowledged the page? Detection start matters because a team with bad alerting looks artificially better on MTTR — the clock starts late. If you care about actual user impact, start from the first anomalous signal in observability data, not from the moment a human noticed.

**Restoration end.** This one is surprisingly contentious. Options:
- The broken component is back to normal behavior
- Error rates return to baseline
- The on-call engineer closes the incident ticket
- A follow-up post-mortem is completed

The first two are the right answers if you care about user experience. The latter two are proxies that depend on human process compliance. Ticket-close time is easy to query but can be inflated by post-incident bureaucracy or deflated by engineers closing tickets the moment production stabilizes without waiting to verify. Define "restored" in terms of observable system state, not ticket state, if you can instrument it.

Note also: recovery time is not the same as time-to-detect plus time-to-fix. A complex incident might have detection, investigation, a failed fix attempt, a rollback, and then a hotfix — all before restoration. The clock runs the whole time. Report the full duration.

### Why you must write the definitions down

Here is the trap that catches almost every team eventually: if the definitions live in someone's head, they drift.

In month one, Alice pulls the deployment frequency report and counts flag flips. In month three, she's moved to a different project and Bob pulls the report. Bob doesn't think flag flips count. The number drops. Leadership calls a meeting. Everyone concludes that something must have broken. Nothing broke. The ruler stretched.

This is not a hypothetical. It is the normal outcome of undocumented metrics.

Writing the definitions down does two things. First, it forces you to surface every judgment call and actually make a decision rather than leaving it implicit. You will discover, in the act of writing, that you didn't actually know what your tool was counting. Second, it creates a stable ruler. The value of a metric comes almost entirely from comparing it to itself over time. A deployment frequency that is well-defined and consistently measured, even if the definition is imperfect, tells you whether you're getting faster or slower. A deployment frequency with definition drift tells you nothing — it is just noise with a label.

---

### Statistics: why medians and distributions beat means

Most dashboards report DORA metrics as means: average deployment frequency per week, average lead time in hours, mean time to restore. This is a mistake, and it is worth understanding why at a concrete level.

Suppose your team has ten deploys in a sprint. Nine of them are small changes that go from merge to production in forty minutes. One is a massive quarterly release that took three weeks of staging, sign-offs, and coordination before it shipped. The mean lead time for those ten deploys is somewhere around twenty-five hours — which does not describe any individual deploy accurately. Nine of them were fast. One was a very different kind of thing entirely.

Now report the median: forty minutes. Report the distribution: nine at thirty-five to fifty minutes, one at twenty-one days. Now you have a story. The story is that you have two populations mixed together — a fast-flow track and a big-batch track — and they need different interventions. The mean hid that entirely.

The same problem appears in recovery time. Nine incidents resolved in under an hour; one major outage took fourteen hours. The mean MTTR is inflated by the one big event to the point where it misrepresents the typical experience. The median is representative. The 95th-percentile tail tells you about your worst-case exposure.

**Use medians as your headline number.** The median is resistant to outliers and represents the typical case — what would a randomly sampled deploy or incident look like?

**Show the distribution, or at minimum percentiles.** A deployment frequency of "twelve per week" with all twelve happening on Thursday afternoon is not the same as twelve spread evenly across the week. The distribution reveals whether your process has batching behavior, slow periods, or approval bottlenecks that the headline number hides.

**For change failure rate**, the mean is actually fine because it is a proportion (failures divided by total deploys), which is inherently normalized. A rolling twenty-deploy window or a monthly rate are both reasonable.

**Never report "MTTR" without questioning whether it should be median time to restore.** The acronym has "mean" baked in, but that is a historical artifact from an era when people cared less about gaming-resistance. If you have a small incident population, compute both and show them.

**Percentile tables beat single statistics.** A table showing p50, p75, p90, p95 for lead time gives an engineer far more actionable information than a single average. It shows where the bulk of deploys cluster and how fat the tail is.

---

### Scope your metrics explicitly

A metric without a stated scope is a number without a unit.

**Which services?** If you have twenty microservices but only five of them ship user-facing features regularly, and the other fifteen are infrastructure plumbing that deploys once a quarter, you have a decision to make. Include all twenty and your frequency number is diluted by the slow services. Include only the five and your number looks better but doesn't reflect the team's full delivery picture. Neither is wrong — but you must write down which it is.

**Which environments?** DORA metrics focus on production. But some teams have a "pre-production" environment that is production in everything but name — it serves real internal users, real revenue-critical processes, just not external customers. Decide if that counts as production. Write it down.

**Which change types?** Dependency bumps with no code changes. Infrastructure-as-code changes. Database migration scripts. Database schema changes that don't touch application code. Scheduled batch job updates. All of these are deployments in some sense. Which ones are you counting? The answer affects frequency significantly in some architectures.

**Organizational scope.** Are you measuring one team, one product area, one platform, or the whole engineering organization? Comparisons across different scopes are meaningless. If leadership asks "how do we compare to the industry," the only honest answer is "we compare our trend against our own past baseline, not against someone else's differently-scoped number."

---

### Revising a definition: do it openly, reset the baseline

Your definitions will need to change. Your tooling will improve and you'll be able to measure things you couldn't before. You'll discover that what you were counting doesn't actually match what you care about. A new service architecture will make your old scope incoherent.

That is fine. The mistake is changing the definition quietly.

When you change a definition, announce it explicitly: "As of this quarter, we are changing the lead-time start from PR-open to first-commit. Numbers before this date are not comparable to numbers after." Set a new baseline. On your trend charts, mark the definitional change with a visible vertical line.

If you don't do this, the change will look like a sudden jump or drop in the metric. Someone will write a post-mortem about an incident that never happened. Or — worse — a bad definition change will look like an improvement and nobody will notice.

Definition changes should be rare enough that they are events, not routine. If you find yourself tweaking definitions quarterly to accommodate the latest organizational story, you've crossed from "improving measurement" into "adjusting the ruler to fit the desired number." That is the first stage of metric gaming, and it is the most insidious form because it feels principled.

---

## The workflow (copy this)

Follow this sequence for each of the four DORA metrics:

**Step 1: Draft the definition in plain language.**
Write one to three sentences describing what event you are counting (or timing) and what it means for that event to have occurred. Use concrete nouns. "A deploy is an automated pipeline execution that results in new application code running in the production Kubernetes cluster" is a definition. "We measure how often we ship" is not.

**Step 2: List every judgment call.**
For each definition, write down every word that could be interpreted more than one way. For deployment frequency: what is "new code" (does config count?), what is "production" (does staging count?), does a rollback count? For lead time: where does the clock start, where does it stop? Do this for all four metrics.

**Step 3: Make a decision on each judgment call.**
For each ambiguity, pick a side and write down why. The "why" is important — it is what lets future you, or a new team member, reconstruct the intent when they encounter an edge case you didn't anticipate.

**Step 4: Specify the statistic.**
For each metric, write down whether you will report median, mean, percentiles, or a combination — and why. For frequency metrics, specify the window (per day, per week). For rate metrics, specify the denominator window.

**Step 5: Specify the scope.**
Which services, environments, and change types are in scope. Who owns the scope decision and how it can be changed.

**Step 6: Document where the raw data comes from.**
What system emits the events (CI/CD pipeline logs, incident management system, deployment tracking tool). Who has access to it. How to reproduce the calculation.

**Step 7: Publish the definitions sheet.**
Put it somewhere everyone can find it. A wiki page, a README in your metrics repo, a pinned doc in your team's communication channel. The exact location matters less than the fact that it exists and is findable.

**Step 8: Apply the definition consistently for at least three months before drawing trend conclusions.**
One data point is not a trend. Three is barely a trend. Give yourself enough stable history that a real change in the underlying delivery system is distinguishable from noise.

**Step 9: If you must revise the definition, announce it and reset the baseline.**
See the section above.

---

## Produce the artifact

The measurement-definitions sheet for your team. Copy this template and fill it in.

```markdown
# DORA Measurement Definitions — [Team Name]
Last updated: [date]
Owner: [name or role]

---

## Deployment Frequency

**Definition:** A deployment is [exact description]. We count [what unit] per [time window].

**Included:**
- [event type 1] — included because [reason]
- [event type 2] — included because [reason]

**Excluded:**
- [event type 3] — excluded because [reason]
- [event type 4] — excluded because [reason]

**Scope:** Services: [list]. Environment: [production only / include X]. Change types: [all / exclude Y].

**Statistic reported:** Median deployments per [week/day] over a rolling [N]-week window.

**Data source:** [CI/CD system, pipeline name, query or dashboard link].

**Judgment calls made:**
- Feature flag flips: [included / excluded] — reason: [...]
- Hotfixes: [included / excluded] — reason: [...]
- Rollbacks: [counted / not counted] — reason: [...]
- Config-only changes: [included / excluded] — reason: [...]

---

## Lead Time for Changes

**Definition:** Lead time starts at [first commit / PR open / merge to main] and ends at [artifact deployed / released to users via flag / other].

**Clock start rationale:** [why this start point was chosen]
**Clock end rationale:** [why this end point was chosen]

**Scope:** Same as deployment frequency scope above.

**Statistic reported:** Median and p90 lead time in [hours/days] over a rolling [N]-week window.

**Data source:** [system, how start and stop events are recorded].

**Judgment calls made:**
- Feature-flag-gated releases: clock stops at [deploy / flag-on] — reason: [...]
- Long-lived branches: [how handled]

---

## Change Failure Rate

**Definition:** A failed deployment is one that caused a production incident meeting [severity threshold: P1 and P2 / all pages / other] and required [rollback / hotfix / flag-off] within [N] hours of the deployment.

**Attribution rule:** An incident is attributed to a deployment if it occurred within [N] hours of that deployment and [no conflicting evidence of unrelated cause / other rule].

**Remediation types counted:**
- Rollback: [yes/no]
- Hotfix: [yes/no]
- Feature flag turned off: [yes/no]

**Statistic reported:** Rate = (failed deployments) / (total deployments) over a rolling [N]-deployment window.

**Data source:** Incident data from [incident management system]. Deployment data from [CI/CD system]. How they are joined: [description].

---

## Failed-Deployment Recovery Time

**Definition:** Clock starts at [first anomalous signal in observability / alert fired / incident acknowledged]. Clock ends at [error rate returns to baseline / on-call closes incident / other].

**Clock start rationale:** [...]
**Clock end rationale:** [...]

**Statistic reported:** We report median and p90, NOT mean, because outlier incidents distort the mean significantly.

**Data source:** [incident management system, timestamp fields used].

**Judgment calls made:**
- Multiple incidents for one outage: [counted as one / counted separately] — reason: [...]
- Incidents not caused by a deployment: [included / excluded from this metric]

---

## Scope changes and definition history

| Date | Change | Reason | Baseline reset? |
|------|--------|--------|----------------|
| [date] | [what changed] | [why] | [yes/no] |
```

---

## Pitfalls

**Pitfall 1: Definition drift that flatters**
The tell: your metric has been improving steadily for eight months and nobody can point to a concrete delivery change that explains it. When you audit the calculation, you find that the team quietly started counting hotfixes as deploys (increasing frequency) or started using PR-merge instead of first-commit as the lead-time start (shortening apparent lead time).
Fix: Publish the definitions and version-control them. Require an explicit announcement and baseline reset whenever a definition changes. If the improvement cannot be explained by a real change in the delivery system, treat it as a measurement audit trigger.

**Pitfall 2: Counting trivial deploys to pump frequency**
The tell: deployment frequency looks excellent, but the vast majority of deploys are automated dependency bumps, certificate renewals, or documentation-only changes that never touch business logic.
Fix: Make the scope explicit. Decide whether you are measuring "artifacts deployed" (a pipeline health metric) or "features delivered to users" (a throughput metric). If the latter, filter the denominator to include only changes that modify application behavior. Document the filter rule.

**Pitfall 3: Reporting means instead of medians**
The tell: you report an average lead time of three days, which sounds reasonable, until someone asks about the distribution and it turns out most changes deploy in four hours but three large releases per quarter take weeks and are dragging the average up significantly.
Fix: Report medians as the headline. Add a percentile table. When leadership asks "what is our lead time," the correct answer is "median is four hours; p90 is two days; we have a long-tail population of large releases that we're handling differently."

**Pitfall 4: Mixing scopes across comparisons**
The tell: leadership asks you to compare your deployment frequency to another team's, or to an industry benchmark. Both numbers are labeled "deployment frequency." One team has three services; the other has forty. One team counts config changes; the other doesn't. The comparison is meaningless but nobody says so.
Fix: When asked to compare, first ask "are the definitions and scopes the same?" If not, say so explicitly. The only valid comparison for DORA metrics is your own trend over time with a stable definition.

**Pitfall 5: Using change failure rate without an attribution rule**
The tell: incidents pile up in the incident tracker but nobody is sure which deploys caused them, so either every deploy gets blamed (inflating the rate) or only the deploys where causation is obvious get attributed (deflating it), depending on whoever is doing the analysis.
Fix: Write down the attribution rule before any incident happens. The rule should be concrete: "an incident is attributed to a deployment if it was opened within four hours of the deployment, the incident was page-worthy, and no independent infrastructure cause was identified." Apply it consistently regardless of which team or which engineer was on call.

**Pitfall 6: Gaming via the definition itself**
The tell: a team realizes their change failure rate is bad. Instead of improving their deployment process, they raise the severity threshold for "failure" — so that only full outages count, not degradations. The rate improves. Nothing about their delivery changed.
Fix: Definition changes should require sign-off from someone outside the team being measured — a platform team, an engineering manager not directly accountable for the number, or an SRE function. This is a governance question, not just a technical one.

---

## Terms used

- **Proxy metric:** A measurable quantity used as a stand-in for something you actually care about but cannot measure directly. Lead time is a proxy for "how fast we respond to business needs."

- **DORA metrics:** The four delivery metrics defined by the DevOps Research and Assessment program: deployment frequency, lead time for changes, change failure rate, and failed-deployment recovery time. Together they characterize throughput and stability.

- **Deployment frequency:** How often a team successfully releases to production. Requires a precise definition of "release," "production," and the unit of counting.

- **Lead time for changes:** The elapsed time between the start of a code change and its arrival in production. Requires pinned start and stop clock definitions.

- **Change failure rate:** The proportion of deployments that result in a production incident requiring remediation. Requires defined failure severity and attribution rules.

- **Failed-deployment recovery time (MTTR):** How long it takes from incident detection to service restoration after a deployment-caused failure. "Mean" in the acronym is often a misnomer — median is usually more appropriate.

- **Throughput (delivery):** How much and how often working software flows to users. Deployment frequency and lead time measure throughput.

- **Stability (delivery):** How reliably deployments avoid causing incidents and how quickly incidents are resolved. Change failure rate and recovery time measure stability.

- **Deployment definition:** The precise, documented statement of what event counts as a deployment for a given team and scope.

- **Feature flag flip:** The act of enabling or disabling a feature in production by changing a flag value without deploying new code. May or may not count as a "deployment" depending on your definition.

- **Lead-time clock (start/stop):** The two pinned points in time between which lead time is measured. Common starts: first commit, PR open, merge to main. Common stops: artifact deployed, released to users.

- **Remediation:** Any action taken to resolve a production incident caused by a deployment — rollback, hotfix, or feature flag disablement. The scope of what counts as remediation affects change failure rate directly.

- **Median versus mean:** The median is the middle value when all measurements are sorted; the mean is the arithmetic average. Medians are resistant to outliers and usually more representative of typical experience in skewed distributions.

- **Distribution (of a metric):** The full spread of values a metric takes, often visualized as a histogram or summarized by percentiles (p50, p75, p90, p95). The distribution reveals structure that a single summary statistic hides.

- **Measurement scope:** The explicit statement of which services, environments, and change types are included in a metric calculation.

- **Definition drift:** The gradual, often unannounced change in how a metric is calculated over time, which invalidates trend comparisons by changing the ruler between measurements.

- **Vanity metric:** A metric that looks impressive but does not reflect meaningful outcomes or drive useful decisions. Deployment frequency that counts trivial deploys risks becoming vanity.

- **Proxy-goal correlation check:** A periodic review to assess whether a proxy metric still correlates with the underlying goal it was chosen to represent.

- **Baseline reset:** The act of acknowledging a definitional change, marking it on trend charts, and treating measurements before and after as non-comparable series.

---

## Going deeper

**Read:**
- The original DORA State of DevOps research reports describe the metric definitions used in their surveys — reading the methodology sections reveals how many judgment calls even a rigorous research program has to make.
- Nicole Forsgren's work on measurement in software delivery covers the statistical reasoning behind median versus mean for these metrics.
- Any introduction to descriptive statistics covering percentiles, distributions, and the conditions under which means mislead will make this material click faster.

**Practice:**
- Take one of your team's existing metrics and audit it: can you reproduce the number from raw events? If not, find out what the tool is actually counting. You will almost certainly discover at least one definition that isn't what you thought it was.
- Write a measurement-definitions sheet for one metric from scratch, going through every judgment call. Share it with a teammate and ask them to try to break it — to find an edge case the definition doesn't handle. You will find at least two.
- Pull three months of lead-time data and plot the distribution. Compare the mean and the median. If they are far apart, ask what the outlier deployments have in common.

**Bridge to Rung 4:**
The four DORA metrics look outward at your delivery pipeline — how fast does code flow, how often does it break. Rung 4 turns the lens inward onto the code itself. Static analysis — linters, complexity analyzers, duplication detectors — measures different qualities of the thing you are deploying: how readable it is, how tangled, how likely to hide bugs. The same discipline applies: every static analysis finding is a proxy, not a verdict; the tools are blind to intent; you need to understand what each class of finding actually detects before you trust it. The habit you are building here — "what exactly is this tool measuring, and is that what I care about?" — is exactly the habit you will need for rung 4.
