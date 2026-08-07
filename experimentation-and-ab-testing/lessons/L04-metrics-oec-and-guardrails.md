# Metrics, OEC & Guardrails

> Choosing what better means before launch: the OEC, primary/secondary/guardrail tiers, ratio metrics, and proxy-metric traps.

**Tier:** Intermediate  ·  **Lesson handle:** Write a metrics spec for a real or hypothetical experiment: one OEC with its exact numerator/denominator, 2-4 secondary metrics, at least three guardrails with their non-degradation thresholds, and a pre-registered decision rule that names the exact ship/kill/inconclusive outcomes before any data exists.

---

## Intuition

Picture a track meet with no finish line painted on the track. The runners take off, sprint, and after ninety seconds someone in the stands shouts "okay, that one looked fastest, they win." Nobody agreed in advance what winning meant — fastest at the ninety-second mark? First to a specific distance? Best average pace? Whoever shouted first got to retroactively define the race, and unsurprisingly they shouted for the runner they liked.

This is what running an experiment without a pre-agreed metric looks like, and it happens constantly, dressed up in dashboards and confidence intervals so it feels rigorous. The team ships a redesigned checkout flow, watches five different numbers move in five different directions over the following two weeks, and then someone picks the number that went the "right" way and writes "checkout conversion improved" in the launch email. Three other numbers went the wrong way. Nobody mentions them, not out of dishonesty exactly, but because nobody agreed beforehand which number was the judge.

The fix is almost insultingly simple to state and surprisingly hard to do in practice: before you launch, write down the one number that decides whether this ships, the handful of numbers you'll look at for context, and the numbers that are allowed to veto a win no matter how good it looks. Then you commit to reading it that way, even when the actual result disappoints you. This lesson is about doing that well — picking a measure that reflects your actual goal instead of something easy to move, defining exactly how it's computed, and deciding in advance what a win, a loss, and a shrug all look like.

---

## What's actually happening

### The OEC: one number the ship decision hangs on

The **Overall Evaluation Criterion (OEC)** is the single, pre-registered metric that the shipping decision is bound to. Not "the metrics that matter" — the metric, singular, chosen before the experiment runs. This term and the discipline behind it come from the practitioner literature on controlled experimentation (Kohavi, Tang & Xu, *Trustworthy Online Controlled Experiments*, Cambridge University Press, 2020), where it names exactly this idea: the operational definition of what "better" means for this specific test, translated into something you can compute from logged data.

The OEC is not the same thing as your company's north-star metric or its long-term mission. A company's north star might be "long-term customer value." But you cannot compute long-term customer value from a two-week experiment — the horizon is too long, and the noise is too high. The OEC is a short-run, computable proxy that you have deliberately chosen because you believe, based on your understanding of the business, that moving it in the observed direction is causally linked to moving the thing you actually care about. Picking the OEC is itself a judgment call, made by someone who understands both the product and the tradeoffs, and it should be written down with its exact definition before a single user is bucketed.

Why does the *order* matter — why must the OEC be fixed before you see data? Because choosing a metric after seeing results is a fundamentally different, and invalid, activity. If you look at ten metrics after the experiment closes and pick whichever one happened to move favorably, you have not run a controlled experiment — you have run a multiple-comparisons lottery and then reported only the winning ticket. The statistical guarantees (the confidence level, the p-value's meaning) are calculated under the assumption that you decided what you were testing before you looked. Break that assumption and the number on the dashboard stops meaning what it appears to mean, even though nothing about the math looks different. This is the same failure mode covered from the multiple-comparisons angle later in this ladder, but it starts here, at the point where the metric itself gets chosen.

A useful discipline: write the OEC's exact SQL-shaped definition — the event, the filter, the aggregation, the time window — in a document, timestamp it, and treat that document as frozen the moment traffic starts flowing. If someone proposes a "better" metric mid-experiment, the answer is "note it for the next experiment," not "let's switch."

### The three tiers: what each one is allowed to veto

Real experiments track more than one number, but not every number carries the same authority. It helps to think of metrics in three tiers, each with a different power over the final decision.

**Primary / OEC.** The one metric the ship decision is bound to. If it wins by a real, well-powered margin and nothing else vetoes, you ship. If it's flat or loses, you generally don't, regardless of what secondary metrics did.

**Secondary / supporting metrics.** A small set (typically two to five) of additional numbers you look at to understand *why* the primary moved, to catch effects on adjacent behavior, or to build a narrative for the launch report. Secondary metrics inform interpretation and future hypotheses. They do not, on their own, override the primary metric's verdict. If checkout conversion (primary) is flat but time-on-page (secondary) went up, that's an interesting fact about user behavior — it is not a reason to ship.

**Guardrails.** Metrics that must not get meaningfully worse, no matter how well the primary metric does. Guardrails represent things the organization has already decided it will not trade away for a marginal win on the primary metric: page load latency, server error rate, app crash rate, unsubscribe or opt-out rate, revenue or gross margin, and support-ticket or complaint volume are the recurring examples across most product organizations. A guardrail failure is a veto. It does not matter if the OEC improved by ten percent — if crash rate doubled, you do not ship, or you ship only after fixing the crash, and the launch decision waits.

The tiering exists because it encodes something true about organizations: not all costs are worth a given benefit. A five percent lift in signups is not worth a doubling of page-load time, even if nobody articulated that tradeoff explicitly during planning. Guardrails make the tradeoff explicit and, crucially, they make it *before* anyone has a stake in the outcome — nobody is emotionally invested in a guardrail threshold the way they might become invested in "my redesign worked."

```mermaid
flowchart TD
  Start["Experiment result is in"] --> P{"Primary / OEC:<br/>moved favorably,<br/>well powered?"}
  P -->|"no / flat"| NoShip["Do not ship<br/>(regardless of secondaries)"]
  P -->|"yes"| G{"Guardrails:<br/>all within<br/>non-degradation threshold?"}
  G -->|"any guardrail breached"| Veto["Veto — do not ship,<br/>even if OEC won big"]
  G -->|"all held"| S["Read secondary metrics<br/>for interpretation"]
  S --> Ship["Ship — decision matches<br/>the pre-registered rule"]

  classDef veto fill:#7a2020,stroke:#c94b4b,color:#fff
  classDef ship fill:#1f5c3a,stroke:#3fa36b,color:#fff
  class NoShip,Veto veto
  class Ship ship
```

### Proxy metrics diverge from the goal

Almost every metric you can measure in a two-week experiment is a **proxy** — a stand-in for something you actually care about but cannot measure that quickly. "Clicked the upgrade button" is a proxy for "found more value in the product." "Time on page" is a proxy for "engaged with the content." "Opened the app" is a proxy for "the app is useful to them." Proxies are necessary because the real target — retention, lifetime value, genuine satisfaction — takes months to observe and is contaminated by a thousand things outside the experiment.

The trap is that a proxy can move in the "right" direction while the actual thing it's supposed to represent moves the wrong way, because the treatment introduces a *mechanism* that satisfies the proxy without satisfying the goal. A classic version: you make an error message more alarming and harder to dismiss. Clicks on the "get help" link go up — great, more engagement! But the real story is that the confusing new error is producing more errors that need help, not that people are more engaged with support. Another familiar shape: a homepage redesign adds more visible links and increases page views per session. Page views went up; so did rage-clicking, because navigation actually got worse and users are hunting for the thing they used to find in one click. The proxy moved. The goal moved the opposite way. The mechanism connecting them was not "better product," it was "more friction," and friction happens to also generate more clicks.

The way to catch this is not a statistical technique — it's a discipline of asking, for every candidate metric, "what mechanism would make this go up *without* the underlying goal getting better?" If you can think of a plausible mechanism, that metric is at risk of being a false proxy, and you need either a better metric or a guardrail that would catch the failure mode (e.g., pairing "clicked get help" with "resolved without a second contact").

```mermaid
flowchart LR
  T["Treatment<br/>(the change you shipped)"] --> M["Mechanism"]
  M -->|"intended path"| Goal["Goal metric<br/>(what you actually care about,<br/>e.g. retained, satisfied)"]
  M -->|"unintended path"| Proxy["Proxy metric<br/>(what you measured,<br/>e.g. clicks, page views)"]

  Proxy -.->|"assumed to track"| Goal
  Proxy ==>|"actually diverges when<br/>mechanism is friction,<br/>confusion, or forced action"| Diverge["Proxy rises<br/>while goal falls"]

  classDef bad fill:#7a2020,stroke:#c94b4b,color:#fff
  class Diverge bad
```

The gap between the dotted "assumed to track" arrow and the bold "actually diverges" arrow is exactly where bad ship decisions come from. The only defenses are: prefer metrics closer to the real goal even when they're noisier, keep a guardrail on the thing the proxy could be gaming, and — where feasible — validate periodically that the proxy and the goal move together in normal (non-experimental) data, so you have some evidence the correlation is real rather than assumed.

### Per-user versus ratio metrics: the denominator changes the answer

Metrics come in a few structural shapes, and the shape you pick changes what the number means, sometimes dramatically.

A **per-user metric** (also called a summary metric) aggregates one value per randomization unit — typically per user — and then compares the distribution of that value between treatment and control. "Average revenue per user," "did this user convert at least once (yes/no)," "sessions per user during the experiment window" are all per-user metrics. The denominator is fixed: every bucketed user contributes exactly one data point, whether they used the product once or fifty times.

A **ratio metric** divides one aggregate quantity by another, where the denominator is *not* one-per-user — it's a count that itself depends on user behavior. "Click-through rate" (clicks divided by impressions) is the textbook example: the denominator (impressions) is something users generate by using the product, and the treatment can change how many impressions a user gets before you ever measure whether they clicked.

This distinction matters because the denominator choice can flip the story. Say a change makes search results more relevant, so users search less because they find what they want faster. If you measure "click-through rate per search" (clicks / searches), and each remaining search is more likely to succeed, the ratio can go *up* even though total value delivered — successful searches per user — could be flat or the total number of successful outcomes could even be down, because there are fewer searches happening at all. The ratio metric is answering "given that a search happened, how good was it?" The per-user metric is answering "how much value did this user get, period?" Both are legitimate questions, but they are different questions, and reporting the ratio's answer as though it settled the per-user question is a quiet way to make a result look better than it is.

The practical rule: decide the denominator by asking what population you actually want to make a claim about. If you want to say "this changed the value each *bucketed user* received," use a per-user metric with a fixed denominator (one row per user, defaulting to zero for users who never triggered the numerator event — do not silently drop non-participating users from the denominator, or you've turned a per-user metric into a ratio metric by accident). If you specifically want to understand conditional behavior — "of the searches that happened, how many succeeded" — a ratio metric is the right tool, but it needs to be paired with a metric that tracks the denominator's own volume, so a shrinking denominator doesn't get read as an unqualified win.

### Metric sensitivity: could this metric plausibly move enough to detect?

A metric can be perfectly well-defined, perfectly aligned with the goal, and still be the wrong choice for a given experiment if it has no realistic chance of showing a detectable effect in the traffic and time you actually have. This is the concept of **sensitivity**: whether a metric's typical variance and baseline rate make it plausible that a treatment effect of a realistic size will actually be visible above the noise, given your sample size.

A metric with low sensitivity in practice is often one of these: an outcome so rare that even a meaningful relative change produces only a handful of extra events over the experiment's duration (e.g., "made a purchase" for a product with a 0.3% weekly purchase rate and a two-week test); a metric with extremely high variance across users, where a few outliers dominate the average and swamp any real signal (raw revenue per user is notorious for this — one large order can move the average more than the entire treatment effect); or a long-horizon behavior (30-day retention) measured inside a window too short for it to have fully happened yet.

This isn't a statistics lesson (that's covered on power and sample size later in this ladder), but the metrics-selection step needs to anticipate it: don't build your OEC around a metric you already suspect can't move detectably in the traffic and time you're going to get. If the metric that best represents your actual goal is also one that's realistically too rare or too noisy to move in a two-week test at your traffic level, you have a real choice to make — run longer, choose a closer, higher-volume proxy and accept its proxy risk, or accept that this experiment can only answer a narrower question than you'd like. Deciding that up front is better than discovering it after the test comes back statistically flat and debating whether "flat" means "no effect" or "underpowered to see it."

---

## The workflow (copy this)

Run this before an experiment launches — ideally as part of the same design conversation where you're deciding on randomization unit and sample size, not after.

**Step 1: Write the one-sentence goal, in business language, that this experiment is meant to serve.**

Not the metric — the goal. "Make more users successfully complete their first order." "Reduce the number of support contacts caused by confusing settings." If you cannot state this without reaching for a metric name, you're not ready for step 2.

**Step 2: Propose 2-4 candidate OEC metrics, and for each one, name the mechanism by which the treatment could move it without moving the actual goal.**

This is the proxy-metric stress test from above. For each candidate, ask "how could a bad change make this go up?" If you can't think of a plausible failure mechanism, that candidate is a stronger choice. If every candidate has an obvious gaming mechanism, look for a metric closer to the real goal, or plan a guardrail specifically aimed at the failure mode you identified.

**Step 3: Pick one OEC and write its exact definition.**

State the triggering event, any filters (which users, which platforms, which date range relative to exposure), the aggregation (sum, mean, binary any-or-none), and whether it's a per-user or ratio metric — and if ratio, name both numerator and denominator explicitly. Write this in a form specific enough that two different analysts querying the same raw event data would compute the identical number.

**Step 4: List 2-4 secondary metrics and state, for each, what question it answers if the OEC comes back ambiguous.**

Secondary metrics earn their place by adding interpretive value, not just by being "also interesting." If a secondary metric wouldn't change what you'd write in the launch report, cut it — every extra metric you look at is an extra chance for noise to look like signal (this compounds with the peeking and multiplicity concerns covered later in this ladder).

**Step 5: List at least three guardrails with explicit non-degradation thresholds.**

Don't write "latency should stay okay" — write "p95 page load time must not increase by more than X ms (or Y%) versus control." Cover at minimum: a technical health signal (latency, error rate, or crash rate), a monetization or cost signal (revenue, margin, or infra cost if relevant), and a user-trust signal (unsubscribe rate, opt-out rate, complaint or support-contact volume, uninstall rate — whichever applies to your product). If your product genuinely has no plausible risk on one of these axes, say so explicitly rather than silently omitting it — an omitted guardrail should be a decision, not an oversight.

**Step 6: For any ratio metric on the list (OEC, secondary, or guardrail), pair it with a volume metric for its own denominator.**

If click-through rate is anywhere in your metric set, also track raw click count or raw impression count, so a shrinking denominator can't be mistaken for an unqualified win.

**Step 7: Sanity-check sensitivity before committing.**

For the OEC specifically, ask: given our expected traffic and planned duration, and the baseline rate/variance of this metric in our existing data, is it plausible we could detect an effect size we'd actually consider meaningful? If the honest answer is "probably not," go back to step 3 — either extend the duration, choose a higher-volume metric, or explicitly scope this experiment to answer a narrower question.

**Step 8: Write the decision rule — what result ships, what kills, what is inconclusive — before launch.**

This is the artifact below. Get it reviewed by someone who was not involved in designing the treatment, specifically so they can catch cases where the rule has been quietly shaped to favor a particular outcome.

**Step 9: Freeze it.**

Timestamp the document. If someone proposes a change to the OEC or the decision rule after traffic starts flowing, that is a new experiment design decision, not an edit — document why, and be honest in the writeup that the original plan changed mid-flight.

---

## Produce the artifact

### Worked example: onboarding checklist redesign

**Goal (step 1):** Get more new users to complete the actions that make the product useful to them in their first week, so they're more likely to still be around in a month.

**Candidate OEC metrics and their gaming mechanisms (step 2):**

| Candidate | Gaming mechanism |
|---|---|
| Checklist items marked complete | A more naggy, harder-to-dismiss checklist could inflate this without users deriving any value — they complete items to make the UI stop bothering them. |
| Clicked "next" through onboarding | Purely navigational; a shorter, less informative flow could increase this while leaving users less prepared. |
| Completed first key action (created a project) | Closer to real product value, but could be gamed by a treatment that force-walks users into creating a low-effort placeholder project just to clear the step. |
| Week-4 retention (returned and performed a key action) | Closest to the real goal, but 4-week horizon may be too slow for a fast decision cycle and needs a longer test. |

**Chosen OEC (step 3):** Completed first key action within 7 days of signup (binary, per-user: 1 if the user created at least one project with at least one saved item within 7 days of account creation, 0 otherwise; denominator is every user bucketed into the experiment, including those with zero sessions).

**Secondary metrics (step 4):**
- Number of onboarding steps completed (diagnoses *which* step in the flow is driving the OEC change).
- Time from signup to first key action, among those who completed it (diagnoses whether the flow is faster, not just more completed).
- Day-7 return rate (early read on whether the effect might persist past the completion event itself).

**Guardrails (step 5):**
- p95 page load time on the onboarding flow: must not increase by more than 150ms vs. control.
- Error rate on the project-creation endpoint: must not increase by more than 0.5 percentage points vs. control.
- Support contacts tagged "confused about onboarding" per 1,000 new signups: must not increase vs. control.
- Account deletion within 7 days of signup: must not increase vs. control (catches a treatment that pressures people into an action they resent).

**Ratio-metric pairing (step 6):** Not applicable — the chosen OEC and all listed metrics are per-user with a fixed denominator (every bucketed user).

**Sensitivity check (step 7):** Current baseline 7-day key-action completion rate is ~22%. At current signup volume (~4,000/week), a two-week test gives enough power to detect a relative lift of roughly 8-10% at conventional power/significance settings (per the sizing done in the L05 workflow) — judged sufficient, since the team would not consider a smaller lift worth the engineering cost of this redesign anyway.

**Decision rule (step 8):**

- **Ship** if the OEC shows a statistically significant improvement at the pre-agreed significance threshold, the confidence interval's lower bound represents a lift the team has already agreed is worth the added onboarding complexity, and all four guardrails hold within their stated thresholds.
- **Kill** (revert, do not ship as-is) if the OEC shows a statistically significant *decrease*, or if any guardrail is breached regardless of how the OEC performed.
- **Inconclusive — do not ship, consider extending or redesigning** if the OEC result is not statistically significant and the confidence interval is wide enough to include effects the team would consider meaningful in either direction. This is explicitly not treated as "no effect" — it's treated as "the test didn't tell us enough," which is a different, weaker claim.

### Blank template

```
## Metrics Spec — [experiment name]

**Goal (business language, no metric names):**


**Candidate OEC metrics considered, and the gaming mechanism ruled out or accepted for each:**

| Candidate | Gaming mechanism |
|---|---|
|           |                  |
|           |                  |

**Chosen OEC:**
- Definition (event, filter, aggregation, per-user or ratio):
- If ratio: numerator / denominator, and the paired volume metric:

**Secondary metrics (2-4), and what each answers if the OEC is ambiguous:**

-
-
-

**Guardrails (minimum 3), with explicit non-degradation thresholds:**

- Technical health:
- Monetization / cost:
- User trust:
- (any others relevant to this product):

**Sensitivity check:** given expected traffic and planned duration, can we plausibly
detect an effect size we'd consider meaningful? (yes/no + reasoning)


**Decision rule (write before launch, freeze before traffic flows):**

- Ship if:
- Kill if:
- Inconclusive if:

**Frozen on (date):**              **Reviewed by (name, not the treatment's designer):**
```

---

## Pitfalls

### Pitfall 1: Choosing the OEC after peeking at early results

Symptom: The metrics spec gets written "for the record" days after the experiment has already been running, and it suspiciously matches whichever metric is currently trending favorably.

Fix: Freeze the spec and timestamp it before traffic starts. If you genuinely didn't write one before launch, be honest that any metric chosen now is exploratory and cannot license a ship decision on its own — you'd need to re-run with the metric fixed in advance to make a valid claim.

### Pitfall 2: Treating a secondary metric's win as license to ship on a flat primary

Symptom: The OEC didn't move, but a secondary metric did, and the launch narrative quietly promotes the secondary metric to the role the OEC was supposed to play.

Fix: Hold the tier boundaries. A secondary metric's job is interpretation, not veto power or promotion power. If the team genuinely believes the secondary metric should have been the OEC, that's a lesson for the next experiment's design, not a reason to retroactively re-grade this one.

### Pitfall 3: A guardrail with no threshold, or a threshold nobody would actually enforce

Symptom: "Guardrail: latency should not get worse." No number. Or a number so loose ("must not 10x") that it would never actually block a launch.

Fix: Apply the same threshold discipline you'd apply to any requirement — put a specific, defensible number on it, sourced from an actual tolerance (a latency SLA, a support-team capacity limit, a margin floor), and ask whether the team would truly hold the line if that threshold were crossed. If not, it's not a guardrail, it's an aspiration — label it as a secondary metric instead.

### Pitfall 4: Building the OEC around a metric that's structurally a false proxy

Symptom: Clicks, page views, or "engagement" time chosen as the OEC for a change whose real goal is user value, without asking what mechanism could inflate the proxy while value drops.

Fix: Run the step-2 stress test explicitly. If you cannot name a plausible failure mechanism for your top candidate, you've earned some confidence in it. If every candidate has an easy failure mechanism, pair the closest proxy with a guardrail that specifically targets the failure mode you identified (e.g., pair "help-link clicks" with "contacts resolved without escalation").

### Pitfall 5: Confusing a ratio metric's denominator shift for a real win

Symptom: Click-through rate improved, and the launch report says engagement went up — without checking whether the number of opportunities to click (the denominator) also changed.

Fix: Whenever a ratio metric appears anywhere in the spec, always pair it with the raw denominator's own volume metric, and read both together. A rising ratio next to a falling denominator is often bad news dressed as good news.

### Pitfall 6: Silently dropping non-participating users from a per-user metric

Symptom: "Conversion rate" is computed only among users who "engaged," quietly shrinking the denominator to people who were already more likely to convert, and inflating the number.

Fix: A true per-user metric's denominator is every unit that was randomized into the experiment, full stop — including users who never opened the app again. If you find yourself filtering the denominator by any behavior that happened *after* assignment, you've turned it into a ratio metric (or worse, introduced selection bias), and you need to either fix the denominator or relabel and re-justify the metric as intentionally conditional.

### Pitfall 7: Picking an OEC that cannot plausibly move in the traffic and time available

Symptom: The experiment closes "not significant," and the team spends a meeting arguing about whether that means the treatment didn't work or the test never had a chance to see it.

Fix: Do the sensitivity check at design time (step 7), before this argument can happen. If a metric can't plausibly show a meaningful effect at your traffic and duration, that's information you want before you launch, not after — either change the metric, extend the test, or explicitly scope the experiment's claim to something narrower it actually can answer.

### Pitfall 8: Too many secondary metrics, each one a chance for noise

Symptom: The dashboard has fifteen metrics, and after the experiment closes, three of them happened to cross a significance threshold by chance, and those three get written up as findings.

Fix: Keep secondary metrics to the few that genuinely change the interpretation. Every extra metric examined is an extra opportunity for a false positive, and this compounds with the peeking and multiple-comparisons risks covered later in this ladder — the fix there (correction methods, pre-registration) works far better on a short, deliberate list than on an exploratory pile.

---

## Terms used

- **OEC (Overall Evaluation Criterion)**: The single, pre-registered metric the ship decision is bound to for a given experiment. A short-run, computable proxy for the real business goal, chosen and frozen before launch.

- **Primary metric**: Another name for the OEC — the metric with authority over the ship/kill decision.

- **Secondary / supporting metric**: A metric tracked for interpretation and context. Informs the narrative around a result but does not override the primary metric's verdict.

- **Guardrail metric**: A metric that must not degrade beyond a stated threshold, regardless of how well the primary metric performs. A guardrail breach vetoes a launch even when the OEC wins.

- **Proxy metric**: A measurable stand-in for a goal that cannot be directly or quickly measured. All short-run experiment metrics are proxies to some degree; the risk is a proxy that can be satisfied by a mechanism other than the intended one.

- **Per-user (summary) metric**: A metric with a fixed one-row-per-randomized-user denominator, aggregating a value (sum, mean, or binary) across every user in the experiment, including those with zero relevant activity.

- **Ratio metric**: A metric computed as one aggregate divided by another, where the denominator is itself a count that depends on user behavior (e.g., clicks / impressions). Should always be paired with a metric tracking the denominator's own volume.

- **Metric sensitivity**: Whether a metric's baseline rate and variance make it plausible that a realistic treatment effect would be detectable given the available traffic and test duration.

- **Decision rule**: The pre-registered statement of exactly what result ships, what kills, and what counts as inconclusive — written and frozen before the experiment launches.

- **Twyman's law**: Any figure that looks particularly interesting or surprising is usually wrong — a reflex worth applying to any metric result that seems too good, especially one chosen after the fact.

---

## Going deeper

**Practice:** Take a metric your team currently reports as a headline number — engagement, activation rate, whatever gets put in a slide. Run the step-2 stress test on it: name a plausible mechanism by which a genuinely bad product change could make that number go up anyway. If you can name one easily, that number is carrying more weight in decisions than its proxy quality deserves.

**Read:** Kohavi, Tang & Xu, *Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing* (Cambridge University Press, 2020) is the source for the OEC concept and treats metric selection as a first-class design problem, not an afterthought — the chapters on metrics and on organizational practices around them are directly relevant here.

**Next:** L05 — Power, MDE & Sample Size. Once the metric is fixed, the natural next question is whether you can even collect enough data to see an effect worth caring about — that's where the sensitivity check from this lesson gets turned into an actual number of users and days.
