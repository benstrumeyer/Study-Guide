# Composing a Reliability Program That Funds Itself

> **The master move is not a new technique**: it is the judgment to assemble everything below into one coherent program where each piece is load-bearing for the next, scoped to the services that deserve the machinery, and defended to the business in the language of cost and trade.

**Tier:** Master  ·  **Lesson handle:** An end-to-end reliability-program dossier: which services get SLOs and which don't, per-service SLI/SLO/window/budget/policy-tier, the burn-rate alert and on-call/runbook/dashboard layer, and a VP-facing defense of what reliability the business is and isn't buying.

---

## Intuition

Imagine you are the city manager of a mid-sized city. You have a finite budget for emergency services — fire, ambulance, police. You cannot prevent every fire, every cardiac event, every crime. The city's voters know this, even if they don't say it out loud. What they expect is not a perfect city. What they expect is a defensible allocation: the highest-risk neighborhoods get more fire stations, the busiest intersections get more traffic enforcement, ambulances are stationed where response time matters most. If a council member asks why the east side has two fire stations and the west side has one, you can answer with data — incident rate, building density, drive time to the nearest hospital. The budget is not infinite, and it is not random. It is deliberate.

That is what a reliability program is. Not a promise of perfection. Not a moral commitment to never failing your users. A deliberate allocation of finite engineering attention, infrastructure cost, and on-call pain to the risks that matter most, defensible to the people who fund it.

The city analogy breaks down in exactly one place, and it is instructive: cities rarely get to tell taxpayers "we deliberately chose not to protect this neighborhood because the cost-benefit math didn't work." Reliability engineers do get to say this, and they should. An internal batch job that reruns cleanly if it fails does not need a pager, a burn-rate alert, a tiered error-budget policy, or a runbook. Forcing that machinery onto it wastes time and, worse, trains your team to see the alert and runbook system as bureaucratic noise. When everything has an SLO, nothing does.

Everything you have built on rungs one through nine — the SLI that measures what users feel, the target anchored to measured reality, the budget that flips the target into allowed failure, the policy that gives the budget teeth, the symptom-based alerts that watch the budget burn, the on-call rotation that is humane enough to stay sharp, the runbooks that tell on-call what to do, the dashboards that answer questions top-down, the postmortems that feed learning back — all of it coheres only when two master-level judgments frame it.

**Master move one: scope.** Decide which services even enter the program. Not everything. Fewer than you think.

**Master move two: defense.** Sit across from a skeptical VP and explain in their language — cost, risk, trade — what reliability the company is buying, what it is deliberately not buying, and how the error budget converts that into daily engineering behavior.

Without scope, you have a collection of locally sensible artifacts that produce no global outcome. Without defense, you have a program that no one funds, enforces, or respects. With both, you have a reliability program that funds itself — because the business can see exactly what it is paying for and why.

---

## What's actually happening

### The recurring failure: locally sensible, globally incoherent

Most reliability work fails not because any individual piece is wrong but because the pieces don't reference each other. You find a precise SLI with no target attached — someone thought carefully about what to measure, then stopped. You find an SLO with no watched budget — someone set a target, perhaps in a quarterly planning doc, then never computed the error budget or watched it drain. You find an error budget with no policy — the budget is displayed on a dashboard, occasionally noted in a standup, but no one has written down what happens when it reaches fifty percent. You find gorgeous burn-rate alerts pointing at no runbook — on-call is paged, sees the alert, and opens a browser tab to figure out what to do from scratch. You find a meticulous runbook for an alert that no longer fires.

The antidote is to treat each piece as explicitly load-bearing for the next.

**The coherence chain:**

1. The SLI measures what users actually feel (not what is convenient to instrument). Without this, the SLO is a guess.
2. The SLO target is set from measured baseline, not from aspiration. Without this, the error budget is fiction.
3. The error budget is computed directly from the SLO. Without this, the budget policy has nothing to enforce.
4. The error budget policy specifies pre-agreed behavior at each tier — healthy, low, exhausted. Without this, the budget is a number that everyone watches and no one acts on.
5. The burn-rate alerts watch the budget drain, both fast and slow. Without this, you learn about exhaustion after the fact.
6. The alerts point at runbooks that tell on-call exactly what the alert means and what to do. Without this, response time stretches and errors compound.
7. The runbooks and alerts feed postmortems when the budget takes a real hit. Without this, the same incident recurs.
8. Postmortems update the SLI spec, the SLO target, the runbooks, and the policy. Without this, the program is static and rots.

Each arrow in that chain is a dependency. Break any one of them and the pieces downstream become decorative.

```mermaid
flowchart TD
    SLI[SLI measures<br/>what users feel] --> SLO[SLO target<br/>anchored to baseline]
    SLO --> Budget[Error budget<br/>computed from SLO]
    Budget --> Policy[Budget policy<br/>tiers with teeth]
    Policy --> Alerts[Burn-rate alerts<br/>watch the budget]
    Alerts --> Runbook[Runbooks<br/>tell on-call what to do]
    Runbook --> Postmortem[Postmortems<br/>after real budget hits]
    Postmortem -.feeds back into.-> SLI
```

*Unlike the numbered list above, the loop-back at the end is the point — a program that doesn't feed postmortems back into the SLI spec just re-runs the same failure next quarter.*

### Scoping: which services enter the program

The word "critical" is overused and under-defined. For scoping purposes, a service earns the full reliability-program treatment when at least one of the following is true:

**A real user's experience is directly degraded.** If the service fails and a human sitting at a browser or mobile app immediately notices — a checkout fails, a search returns nothing, a message does not send — the service is user-facing and earns the full stack. The cost of getting this wrong is visible to the customer and, downstream, to revenue or trust.

**A downstream user-facing service has no tolerance for its failure.** Some internal services are invisible to users but are so deeply in the critical path that their failure immediately propagates to something users do feel. A payment-processing microservice, an authentication service, a pricing engine that every product page calls synchronously — these earn the full treatment even though no user ever sees their name.

**There is a contractual consequence.** If you have an SLA with a customer that references a particular service, that service earns the full program by definition. The SLA is the business's exposure.

Services that do not meet these criteria may still deserve basic monitoring and alerting, but they do not earn the full SLI-SLO-budget-policy-burn-rate-runbook stack. An internal reporting job that produces a CSV once a night, where the consumer simply reruns it if it fails — this gets a ticket if it misses its window, not a pager. An internal cache-warming job that degrades gracefully if skipped — monitored, not SLO'd.

The practical output of scoping is a two-column table: services in scope (with the full program) and services out of scope (with a brief rationale for why). This table is a living document. As your product changes, scope changes. A feature that was internal-only and rererunnable may become a user-facing critical path when a new product launches. When that happens, you add it to scope. When a service is retired or becomes fully redundant, you remove it.

### Different rigor for user-facing vs internal dependencies

Even among services that earn some SLO treatment, the depth of the program scales with exposure. A user-facing checkout service gets:

- An SLI measured from the real user's vantage point, ideally via real-user monitoring supplemented by synthetic probing.
- A latency SLI at the p99 or p99.9 level, not just availability.
- A tight error-budget policy with a defined feature-freeze trigger.
- Burn-rate alerting on both fast and slow burns, with defined escalation.
- A tested runbook with a named on-call rotation.
- A regular postmortem cadence even for near-misses.

An internal authentication service that user-facing services depend on might get:

- An availability SLI measured from an internal synthetic probe.
- A latency SLI at p95.
- An error-budget policy with a single tier (exhausted = freeze).
- A fast-burn alert only (a slow burn here is a product problem, not an incident).
- A lightweight runbook.

An internal batch pipeline that isn't time-sensitive might get:

- A completeness SLI (did the job finish within its allowed window?).
- No burn-rate alerting — a ticket-level alert if it misses the window three times in a row.
- No pager. No formal runbook. A wiki page.

The rigor scales with the blast radius and the urgency of the response required.

### The VP defense: reliability as a costed trade

This is the piece that most reliability engineers skip, and it is the piece that determines whether the program actually runs. If the VP of Engineering or VP of Product cannot answer the following questions, your program is decorative:

1. What reliability are we buying for this service? (What is the SLO, and what does it mean in plain English — how many minutes of badness per month is acceptable?)
2. What reliability are we deliberately NOT buying? (Why not 99.99% instead of 99.9%? What is the cost difference, and why is that cost not worth it at current scale and user sensitivity?)
3. How does the error budget convert into daily engineering behavior? (What happens when the budget is healthy vs low vs exhausted? Who decides? How do engineers know which tier they're in today?)
4. What does a budget exhaustion event look like, and what happens next? (This is not a fire drill scenario. This is the business confirming it understands the trade it has made.)

If your VP cannot answer these questions, the error-budget policy cannot be enforced. When the budget drains and you come to the VP saying "we need to freeze feature work," the VP's instinct will be to override you unless they already bought in to the framework. The buy-in has to happen before the crisis, not during it.

The defense is not a one-time presentation. It is a recurring checkpoint — at product planning, at incident retrospectives, when the scope table changes. The program stays funded because the business keeps understanding what it is paying for.

The single most effective reframe for a skeptical VP is this: reliability is a product feature with a price and a budget, not an absolute or a moral virtue. When you frame it as "we owe our users 100% reliability," you have set yourself up to fail and to feel bad about it. When you frame it as "we are delivering 99.9% availability, which costs X in engineering time and Y in infrastructure, and we have chosen not to deliver 99.99% because the marginal cost is Z and user research shows users cannot distinguish the difference at our current scale," you have made a defensible business decision. The budget is the mechanism by which that decision governs daily behavior.

### Having SLOs vs running a reliability program

The difference between having SLOs and running a reliability program is the difference between owning a gym membership and having a training regimen. The gym membership is a precondition. The training regimen is what changes your fitness.

A reliability program has:

- An owner. Someone whose job includes maintaining the scope table, reviewing the SLO targets at defined intervals, enforcing the error-budget policy, and presenting the program's health to the business.
- A cadence. Postmortems happen. SLO reviews happen. Scope reviews happen. Not ad hoc — scheduled.
- A feedback loop. Information from postmortems changes SLI specs, SLO targets, runbooks, and policies. The program learns.
- Business integration. The error-budget policy is referenced in sprint planning. A low or exhausted budget is a first-class input to prioritization, not an afterthought.

Without these four things, what you have is a collection of documents and dashboards. The documents and dashboards may be excellent. They are not a program.

---

## The workflow (copy this)

This is the end-to-end workflow for composing a reliability program from scratch. Use it as a checklist or as a template for onboarding a new service.

**Step 1: Inventory all services.**
List every service your team owns or co-owns. Be complete — include batch jobs, internal APIs, and platform components, not just the obvious user-facing products. At this stage you are not deciding what gets SLOs. You are making sure nothing is invisible.

**Step 2: Apply the scoping criteria.**
For each service, answer: Does a real user feel its failure? Is it a critical dependency of something a real user feels? Is there a contractual consequence? Mark each service as in-scope (full program), in-scope-lightweight (basic monitoring and ticket-level alerts), or out-of-scope (operational monitoring only, no SLO machinery). Write a one-sentence rationale for each out-of-scope decision.

**Step 3: For each in-scope service, define the SLI.**
Write the SLI as a ratio: good events over valid events, with explicit thresholds (what counts as good?), explicit exclusions (what events are not valid?), the measurement vantage point, and the percentile if latency is involved. Validate that the SLI measures what a user actually experiences, not what is convenient to instrument.

**Step 4: Set the SLO target and window.**
Anchor the target to measured baseline — start with where you actually are, then decide whether to tighten. Choose a window (rolling 30-day is the most common starting point for operational use; calendar windows for contractual use). Document why you chose the specific target and why not higher.

**Step 5: Compute the error budget.**
The budget is the allowed failure implied by the SLO over the window. Express it in the unit that is most useful for the team — percentage, event count, and time are all valid, and the most useful expression is usually time because humans understand "we have 43 minutes of badness remaining this month" better than they understand "we have 0.042% of events remaining."

**Step 6: Write the error-budget policy.**
Define at minimum three tiers: healthy (budget > 50% remaining), low (budget 10–50% remaining), and exhausted (budget < 10% remaining or fully consumed). For each tier, specify: what changes in feature-work pacing, who is notified, what reliability investments are prioritized, and what the escape hatch is if the policy needs to be overridden in a specific quarter (and who can invoke it). Get explicit sign-off from Engineering and Product leads before the policy goes live.

**Step 7: Configure the burn-rate alerts.**
Implement multi-window multi-burn-rate alerting: a fast-burn alert (catches a sharp outage that will exhaust the budget within a few hours) and a slow-burn alert (catches a sustained degradation that will exhaust the budget over days). Confirm that each alert has a named owner and points to a runbook. Do not activate an alert without a runbook.

**Step 8: Write or validate the runbooks.**
For each alert, the runbook must answer: What is this alert? What does it mean about the user experience right now? What are the first three things on-call should do? What are the escalation steps if those don't resolve it? Where is the relevant dashboard? Test each runbook in a tabletop exercise before the alert goes live.

**Step 9: Wire up the on-call rotation and dashboard.**
Confirm the on-call rotation covers the service, escalation paths are defined, and the per-shift page expectation is reasonable (a rotation that gets paged eight times a shift is not a reliability program, it is an attrition engine). Confirm the dashboard is top-down: SLO health and budget remaining at the top, then the SLIs that feed them, then the symptoms, then the causes. The dashboard answers questions; it does not display everything.

**Step 10: Write the VP defense.**
Produce a one-page (or one-slide) summary for each in-scope service: the SLO in plain English (what we're promising, what that means in minutes of badness per month), the cost of delivering it (rough engineering time, infra spend), why we chose this target and not higher, and what happens in each budget tier in terms of team behavior. Present this before the program goes live. Revisit it at each quarterly planning cycle.

**Step 11: Schedule the feedback loop.**
Put the following on the calendar now: monthly SLO review (is the target still calibrated to reality?), quarterly scope review (has the product changed enough to change scope?), postmortem cadence (every significant budget draw triggers one), and annual policy review (does the budget policy still match how the business is making velocity-vs-reliability trades?).

---

## Produce the artifact

The artifact for this lesson is the reliability-program dossier. Below is the template. Fill it in for each service in your scope table.

```
# Reliability Program Dossier
## [Service Name]
Last reviewed: [date]
Program owner: [name or team]

---

### 1. Scope decision
In scope: [yes / lightweight / no]
Rationale: [one sentence]

---

### 2. SLI specification
Type: [availability / latency / correctness / freshness / throughput]
Numerator (good events): [definition]
Denominator (valid events): [definition, including exclusions]
Threshold: [what makes an event "good" — e.g., response < 500ms and HTTP status < 500]
Measurement vantage point: [RUM / synthetic probe / load balancer logs / server-side]
Percentile (if latency): [p99 / p99.9 / other]

---

### 3. SLO target and window
Target: [e.g., 99.9%]
Window: [rolling 30-day / calendar month]
Measured baseline at time of setting: [e.g., "trailing 90-day actual was 99.91%"]
Rationale for this target and not higher: [one sentence]

---

### 4. Error budget
Budget per window: [derived from SLO — e.g., 43.8 minutes for 99.9% over 30 days]
Budget expressed as: [time / event count / percentage]
Current remaining: [link to dashboard]

---

### 5. Error-budget policy
Policy owner (can invoke escape hatch): [name]
Sign-off: Engineering lead: [name / date]  Product lead: [name / date]

| Tier       | Condition              | Engineering behavior                         | Product behavior                       |
|------------|------------------------|----------------------------------------------|----------------------------------------|
| Healthy    | > 50% remaining        | Normal velocity                              | Normal roadmap                         |
| Low        | 10–50% remaining       | Reliability work enters sprint at 20%+ share | Product lead notified; roadmap flex    |
| Exhausted  | < 10% remaining        | Feature freeze; reliability sprint           | No new features until budget recovers  |

Escape hatch: [who can override, under what conditions, with what sign-off]

---

### 6. Burn-rate alerts
Fast-burn alert:
  - Condition: [e.g., budget burn rate > 14x over last 1 hour AND last 5 minutes]
  - Severity: [page]
  - Runbook: [link]

Slow-burn alert:
  - Condition: [e.g., budget burn rate > 3x over last 6 hours AND last 30 minutes]
  - Severity: [page or ticket, depending on tier]
  - Runbook: [link]

---

### 7. On-call and runbook layer
On-call rotation: [name or link to rotation]
Escalation path: [primary -> secondary -> manager]
Runbook index: [link]
Dashboard: [link — must be top-down: SLO health -> SLIs -> symptoms -> causes]

---

### 8. VP defense (plain-English summary)
What we are buying:
  [One sentence in plain English — e.g., "We are delivering 99.9% checkout availability,
   meaning users will experience at most 43 minutes of degraded checkout per month."]

What we are deliberately NOT buying:
  [One sentence — e.g., "We have not targeted 99.99% because the engineering effort to
   achieve it is estimated at [rough magnitude] and user research has not surfaced checkout
   reliability as a top-three satisfaction driver at our current traffic level."]

How the budget governs daily behavior:
  [Two to three sentences describing the policy tiers in plain English — what engineers
   do differently when the budget is healthy vs low vs exhausted, and who makes that call.]

Cost of this program:
  [Rough: infra cost of the SLO target, on-call burden in hours/week, reliability
   sprint allocation when low/exhausted — not precise numbers, honest magnitudes.]

---

### 9. Feedback loop
Monthly SLO review: [date / owner]
Quarterly scope review: [date / owner]
Postmortem trigger: [any incident consuming > X% of monthly budget]
Annual policy review: [date / owner]
```

Fill one of these for every in-scope service. The collection of filled dossiers is the reliability program. A program where every service's dossier is current and every link resolves is a healthy program. A program where three services have no policy owner, two runbook links are 404, and the last scope review was fourteen months ago is not a program. It is archaeology.

---

## Pitfalls

**Pitfall 1: SLOs on everything — the dilution trap**

The tell: your scope table has forty-seven services marked in-scope for the full program. On-call gets paged for a reporting cron job. Engineers roll their eyes during SLO review because half the services have never had a real incident and the SLO docs were written by an intern and never touched again.

Fix: apply the three scoping criteria strictly. When in doubt, start with lightweight scope and promote to full scope when the service actually causes user pain. It is easier to expand scope than to convincingly deprioritize a service that already has a full SLO stack — removing it feels like lowering standards, even when it is the right call.

**Pitfall 2: SLOs on nothing critical — the gap trap**

The tell: the payment service has had three outages this quarter, each causing a support flood, and there is no SLO, no burn-rate alert, and no runbook for it. Someone always says "we know it's important, we just haven't gotten to it."

Fix: if a service causes a customer support spike when it fails, it is in scope. Start with a rough SLI and a loose SLO, get the alert and runbook live, then iterate. An imperfect SLO that is watched and enforced is infinitely more valuable than a perfect SLO that doesn't exist yet.

**Pitfall 3: Incoherent pieces that don't reference each other**

The tell: the SLO is in a wiki page, the error budget is in a Grafana panel that nobody looks at, the budget policy is in a Notion doc that predates the current SLO target, the burn-rate alert fires into a Slack channel that the on-call rotation doesn't watch, and the runbook is a Google Doc that hasn't been updated since the service was rewritten six months ago.

Fix: the dossier format above exists specifically to force coherence. Every piece references every adjacent piece. Run a link audit before declaring the program live: every alert points to a runbook, every runbook points to a dashboard, every dashboard shows the SLO and budget, every policy references the SLO and is signed by the right owners.

**Pitfall 4: Reliability framed as a moral absolute, not a costed trade**

The tell: your VP says "of course we want five nines" and you say "yes, absolutely" and then you spend the next six months trying to achieve an SLO that no one actually costed, that your infrastructure cannot deliver without a major rebuild, and that your users cannot distinguish from four nines anyway.

Fix: the VP defense is not optional. It is the moment where you make the trade explicit and get agreement before the cost is incurred. The question to ask out loud: "Are we confident that the marginal user experience improvement from this additional nine justifies the engineering cost?" If the answer is uncertain, that uncertainty is the conversation to have now, not after the engineering work is done.

**Pitfall 5: No VP buy-in means the budget can't enforce**

The tell: the error budget exhausts, the error-budget policy says feature freeze, and the VP overrides it because there is a key customer demo next week. This happens once. Then it happens again. Then the policy is understood by everyone to be advisory, not binding. Burn-rate alerts stop being actioned. The program rots.

Fix: VP buy-in is not a presentation. It is a signed policy. The policy should be a living document with a named approver from Engineering leadership and Product leadership. When the VP overrides the policy, they are invoking the escape hatch — a documented, acknowledged exception, not an ad hoc veto. The escape hatch is fine. An undocumented veto kills the program.

**Pitfall 6: Copying another org's program without scoping to your services**

The tell: you read a published reliability post from a large tech company, adopt their SLO targets (99.9% for all services, because that's what they use), their burn-rate alert thresholds (because they published the math), and their policy tiers (because they described them in a talk). Six months later, your SLOs are consistently met without any engineering effort (they were set too loose), your burn-rate alerts fire constantly (the thresholds are tuned for traffic volumes very different from yours), and your policy tiers don't match how your company actually makes velocity-vs-reliability decisions.

Fix: every number in your program should be derived from your measured baseline, your traffic patterns, your user sensitivity, and your business context. Use published programs as structural inspiration, not as parameter templates.

**Pitfall 7: Never revisiting scope as the product changes**

The tell: you did a scope review eighteen months ago when the product was a single-tenant SaaS. Since then you launched a mobile app, a public API, and a white-label enterprise product. The scope table still reflects the original architecture. Three services that are now critical user-facing paths have no SLO. Two services that were deprecated eight months ago still have active burn-rate alerts and on-call runbooks.

Fix: the quarterly scope review is not optional. Product changes change the blast radius of service failures. The scope table must track the product, not the snapshot of the product at program inception.

---

## Terms used

- **Reliability program**: the complete, coherent assembly of SLIs, SLOs, error budgets, budget policies, burn-rate alerts, on-call rotation, runbooks, dashboards, and postmortems, operated with a named owner, a defined cadence, and business buy-in. Distinct from having individual reliability artifacts.

- **Service scoping (SLO eligibility)**: the decision process that determines which services enter the full reliability-program treatment and which receive lighter or no SLO machinery. Scoping decisions are based on user-facing impact, position in the critical path of user-facing services, and contractual exposure.

- **User-facing vs internal dependency**: a user-facing service is one whose failure is directly perceptible to a human user. An internal dependency is a service whose failure only matters because it propagates to a user-facing service. Both may earn SLO treatment; user-facing services typically earn deeper treatment.

- **Reliability as a product feature**: the framing that reliability has a cost (engineering time, infrastructure, on-call burden) and a benefit (user satisfaction, reduced churn, contractual compliance), and that the right level of reliability is determined by the cost-benefit trade at a given scale and user sensitivity — not by aspiration or moral obligation.

- **SLI (Service Level Indicator)**: the quantitative measurement that captures what the user actually experiences — expressed as a ratio of good events to valid events, with explicit thresholds and measurement vantage point.

- **SLO (Service Level Objective)**: the chosen target for the SLI, expressed as a percentage over a defined window. The internal commitment the team makes to itself. Sits above the SLA to preserve a margin.

- **SLA (Service Level Agreement)**: the external, contractual commitment to a customer, with defined consequences for breach. Set below the SLO to give the team a buffer.

- **Error budget**: the allowed failure implied by the SLO over its window. Computed as (1 - SLO target) × window length. Expressed in time, event count, or percentage depending on what is most actionable for the team.

- **Budget consumption**: the fraction of the error budget that has been spent over the current window by actual bad events.

- **Budget remaining**: the fraction of the error budget not yet spent. When this reaches zero, the SLO has been violated.

- **Error-budget policy**: the pre-agreed, tiered set of rules that govern how engineering and product behave at each budget tier (healthy, low, exhausted). Requires sign-off from both Engineering and Product leads to be enforceable.

- **Budget tier (healthy/low/exhausted)**: the three canonical states of the error budget, each triggering different behaviors. Healthy: normal velocity. Low: reliability work elevated. Exhausted: feature freeze.

- **Feature freeze**: the state in which no new feature work ships until the error budget recovers, triggered by the exhausted tier of the error-budget policy.

- **Escape hatch**: the documented mechanism by which an authorized leader can override the error-budget policy for a specific, time-bounded reason, with explicit acknowledgment that the normal policy is being suspended.

- **Policy owner**: the named person or role empowered to invoke the escape hatch and responsible for maintaining the error-budget policy document.

- **Burn rate**: the rate at which the error budget is being consumed relative to the rate it would need to be consumed to exactly exhaust at the end of the window. A burn rate of 1 means you are exactly on track. A burn rate of 14 means you are consuming the budget 14 times faster than sustainable.

- **Multi-window multi-burn-rate alerting**: an alerting approach that requires simultaneous confirmation of a high burn rate at both a short window (catches current spike) and a longer window (confirms it's not a transient noise spike) before firing. Reduces false-alarm rate dramatically.

- **Fast-burn alert**: fires when the burn rate is high enough that the entire error budget will exhaust in a matter of hours. Warrants an immediate page.

- **Slow-burn alert**: fires when the burn rate is elevated but not catastrophic — the budget would exhaust in days, not hours. May warrant a page or an urgent ticket depending on tier.

- **Symptom-based alert**: an alert that fires on a user-observable degradation (elevated error rate, slow responses) rather than on a cause (high CPU, unhealthy container). Symptoms are what on-call should be paged for; causes are what they diagnose after waking up.

- **Runbook**: the living document, attached to a specific alert, that tells on-call what the alert means, what the first steps are, where the relevant dashboard is, and how to escalate. Updated after every incident where it was inadequate.

- **On-call rotation**: the scheduled assignment of engineers to be available to respond to pages for a defined service, with defined escalation paths and per-shift page expectations.

- **Blameless postmortem**: a structured retrospective after a significant incident that focuses on what happened, why the system allowed it, and what changes will prevent recurrence — not on who made a mistake.

- **Top-down dashboard**: a dashboard organized from the user's experience down to the underlying causes: SLO health and budget remaining at the top, then the SLIs, then the symptoms, then the causes. Answers the question "are we meeting our SLO right now?" in the first glance.

- **Availability SLI**: an SLI that measures the fraction of requests that were served successfully (non-error response within a latency threshold, typically).

- **Latency SLI**: an SLI that measures the fraction of requests that were served within a defined time threshold, typically at a high percentile (p99, p99.9).

- **Correctness SLI**: an SLI that measures whether responses are accurate, not just returned. Used for data pipelines and APIs where returning a wrong answer is as bad as returning an error.

- **Freshness SLI**: an SLI that measures how current the data served is, relative to a defined staleness threshold. Used for data pipelines and caches.

- **Rolling window**: a measurement window that moves continuously — a rolling 30-day window at any given moment covers the trailing 30 days. Preferred for operational alerting because it avoids cliff effects at calendar boundaries.

- **Calendar window**: a measurement window aligned to a calendar period (calendar month, quarter). Preferred for contractual SLAs and planning cycles.

- **Alert fatigue**: the state in which on-call engineers stop treating alerts as meaningful signals because too many alerts fire for non-urgent, non-actionable, or noise-level events. Alert fatigue is the most common cause of real incidents going unnoticed.

- **Dev-versus-ops conflict**: the structural tension between engineering teams that want to ship features fast and operations or reliability teams that want to slow down to protect reliability. The error-budget policy resolves this conflict by making the trade explicit and pre-agreed, governed by data rather than negotiation.

- **Velocity vs reliability tradeoff**: the fundamental tension between moving fast (which consumes error budget through breakage) and moving reliably (which preserves error budget but slows delivery). The error budget is the mechanism by which this tradeoff is made explicit and governed.

- **Measurement vantage point**: where in the system the SLI is measured. Client-side (real-user monitoring) is closest to the user. Synthetic probes simulate user behavior from external points. Server-side or load-balancer measurement is farthest from the user but easiest to instrument. The choice affects what the SLI actually captures.

- **Real-user monitoring (RUM)**: instrumenting actual user sessions to measure what real users experience, as opposed to synthetic tests that simulate user behavior from controlled probes.

- **Number of nines**: the common shorthand for SLO target precision — 99% is two nines, 99.9% is three nines, 99.99% is four nines. Each additional nine costs roughly ten times more to achieve.

---

## Going deeper

**Read:**

The original Google SRE Book chapters on service level objectives and error budgets remain the clearest canonical exposition of why reliability is a ratio and how the error budget governs behavior. Read them not for the specific numbers but for the reasoning structure.

The follow-on Workbook (also from Google) is more practical: it includes worked examples of SLI and SLO specifications across different service types, and the policy and postmortem chapters are directly applicable.

For the business-defense framing — reliability as a costed product feature — the literature on service design and value stream thinking (particularly around product thinking for infrastructure) gives useful vocabulary. The concept of treating reliability the same way a PM treats a feature — with a cost, a benefit, a roadmap, and a prioritization framework — is relatively recent in the SRE world but is now the dominant framing in mature reliability programs.

**Practice:**

Take the scope inventory exercise seriously. If you work on a real service, list every service your team touches. Apply the three scoping criteria with a colleague. You will almost certainly find at least one service that is in-scope but has no SLO, and at least one service that has an SLO but probably doesn't deserve the full stack. That gap is the first thing to close.

Write the VP defense before you build the rest of the program, not after. The discipline of explaining in plain English what reliability the business is buying — and what it is not — will surface disagreements early. Disagreements surfaced early are features. Disagreements surfaced during a budget-exhaustion incident are disasters.

Run a link audit on any existing reliability program you have. For every burn-rate alert: does it point to a runbook? Is the runbook current? For every runbook: does it point to a dashboard? Does the dashboard answer the question "are we meeting our SLO right now?" in one glance? For every SLO: is there a budget policy? Does the policy have named owners and signatures? The audit will tell you whether you have a program or a collection of artifacts.

**Bridge:**

You have reached the capstone. The ten rungs of this ladder describe a complete discipline. Rung one told you that reliability is a number, not a vibe. Rung ten tells you that a number without a program is still just a vibe — a precise one, but unenforceable, unfunded, and impermanent.

The engineers who run the best reliability programs are not the engineers who know the most formulas. They are the engineers who can explain, to a skeptical VP on a Monday morning after a bad weekend, exactly what happened, why the program predicted it, what the business agreed to when it chose this SLO, and what changes will prevent recurrence — all without apologizing for the incident, all without promising perfection, and all while pointing to a living document that the VP signed six months ago.

That is reliability engineering at the master level. Not chasing perfect uptime. Composing a program that knows what it is buying, knows what it is not buying, and funds itself because the business can see exactly what the trade is worth.
