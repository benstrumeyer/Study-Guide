# L05 — Progressive Delivery in Practice

> **The synthesis lesson**: Deploy strategies move code onto servers; feature flags move exposure to users — and progressive delivery is what happens when you advance those two clocks independently, ring by ring, with a light meter in hand at every step.

**Tier:** Intermediate  ·  **Lesson handle:** A completed progressive rollout plan for one change, with at least three rings (e.g., 1% → 10% → 100%), per-ring bake time, named guardrail metrics with healthy ranges, and a written expand/hold decision recorded at each gate.

---

## Intuition

Picture a dimmer switch in a room you've never lit before. You don't know whether the new LED fixture is wired correctly, whether the breaker can handle the load, or whether the light color will clash with the paint. So you don't throw it to full brightness and walk away. You nudge the dial to ten percent, stand there, watch what happens — does anything flicker? Does anything smell warm? Does the room look the way you expected? If it does, you nudge it to thirty percent. You keep going, one notch at a time, reading the room at each level. And critically: you can dim back instantly. The dial moves in both directions with equal ease, and the cost of going back is exactly the same as the cost of going forward.

Now imagine the dimmer is your rollout percentage and the light meter is your monitoring dashboard. You deploy new code to your servers — that's the wiring job, it happens once and in the background. But you don't light the room yet. The new code sits dark, taking no real user traffic. Then you turn the dial to one percent: one user in a hundred is now routed to the new behavior. You wait. You look at the meter: error rate, latency percentiles, checkout completions. The room looks fine. You turn to ten percent. You wait again. Still fine. You go to fifty, then one hundred. At each notch you had an explicit decision — "the readings are within the healthy range I pre-agreed, so I proceed" — and at any notch you could have turned the dial back to zero in seconds without redeploying a single container.

That is progressive delivery. It is not a single tool. It is not a specific deploy strategy. It is the fusion of two mechanisms — a deploy strategy that moves code safely onto your infrastructure, and a flag system that moves exposure safely to your users — operating on two independent clocks, with a measurement gate between each ring. When you internalize that picture, the rest of this lesson is just filling in details.

---

## What's Actually Happening

### Two Clocks, Not One

Before progressive delivery, the mental model for shipping was: "the deploy is the release." You packaged a build, pushed it to production, users got the new behavior. The deploy clock and the exposure clock were the same clock.

Progressive delivery separates them. The deploy clock advances when you push new code to your infrastructure. A rolling deploy might spread that across ten pods over five minutes; a blue-green deploy flips a load balancer; a canary deploy routes a small slice of production traffic to the new build. Whatever strategy you use (rung 4), the point is that moving code onto servers is a purely operational concern — it affects infrastructure health, not user behavior, because the new code is gated behind a flag that's still off.

The exposure clock advances when you widen that flag. And it advances on your schedule, governed by your assessment of the signals you're watching, not by the mechanics of the infrastructure. These two timelines run independently and that independence is the whole point.

### Dark Deploys: Code on Servers, Invisible to Users

When you deploy new code behind a flag that's default-off, you are doing what the industry calls a dark launch or dark deploy. The binary is running on your servers. The new code paths exist in memory. But no real user sees the new behavior because every flag evaluation returns the old variant. This means you can push code to production continuously — even dozens of times a day — without any exposure risk. Deployment is boring. It's an operational plumbing job, not a moment of user-facing drama.

Dark deploys also give you a period to do infrastructure validation before any user is affected. You can confirm the new service starts correctly, responds to health checks, handles readiness probes, and doesn't immediately OOM. You're not releasing anything yet. You're just verifying that the wiring is intact before you touch the dimmer.

### Ring Expansion: The Exposure Half

Once the deploy is healthy, exposure begins. You change the flag configuration to route a small percentage of users to the new behavior. This is the same targeting and percentage-rollout machinery from rung 3: a stable bucketing key (typically user ID or session ID) fed into a consistent hash, producing a deterministic bucket number, compared against your rollout percentage. If a user's bucket falls within the range, they get the new variant; otherwise they get the old one.

The percentage you start with is a risk management decision. It is not a technical constraint. You can start at 0.1% if the change is high-stakes or you expect noisy metrics. You can start at 5% if you've got enough traffic to get statistical signal quickly and the downside risk is modest. The key discipline is that you choose the starting percentage before you begin, not in the moment of release-day pressure.

Each successive percentage is a ring. Ring 0 is your internal employees and staging environments (dogfooding). Ring 1 might be 1% of production users. Ring 2 might be 10%. Ring 3 might be 50%. Ring 4 is 100% — general availability. Some teams add named cohorts before percentage rings: beta users who've opted in, users in a low-risk geography, users on a specific client version. The shape of the ring ladder is specific to your team, your traffic volume, and the sensitivity of the change. The principle is the same regardless: incremental, instrumented, reversible.

```mermaid
stateDiagram-v2
    [*] --> DarkDeployed
    DarkDeployed --> Ring0Internal: enable for internal ring
    Ring0Internal --> Ring1: gate passes, bake time elapsed
    Ring1 --> Ring2: gate passes, bake time elapsed
    Ring2 --> Ring3: gate passes, bake time elapsed
    Ring3 --> GA: gate passes, bake time elapsed
    GA --> [*]: flag scheduled for cleanup

    Ring0Internal --> Killed: gate fails
    Ring1 --> Killed: gate fails
    Ring2 --> Killed: gate fails
    Ring3 --> Killed: gate fails
    Killed --> [*]: flag flipped to 0%
```

*A rollout is in exactly one ring at a time; a failed gate drops it straight to Killed, not back a ring.*

### The Two Questions Progressive Delivery Answers

There is a conceptual trap that catches intermediate practitioners: conflating infrastructure health with release readiness. Progressive delivery actually surfaces answers to two distinct questions, and it is important to keep them separate.

**Question one: Is the new code stable?** This is the canary/deploy health question. You are asking whether the new binary behaves correctly under production conditions — whether error rates are spiking, whether latency is degrading, whether the service is consuming unexpected memory. This question is mostly about your system's operational posture. A "yes" here means the code is safe to run.

**Question two: Should this feature be on?** This is the release decision. Even if the code is stable, maybe the feature is confusing users (your session depth drops), maybe conversion drops in a way that wasn't predicted, maybe a downstream partner isn't ready. This question is about user-facing value and business outcomes. A "yes" here means the change is worth delivering.

Progressive delivery answers both, but you should track them separately in your rollout plan. If question one fails (code is unstable), you flip the flag to zero or roll back the deploy — it's a fast operational decision. If question two fails (code is stable but the feature hurts), you have more options: you can disable the flag, iterate on the feature, or run an A/B test to understand the behavioral signal better.

Conflating these two questions is how teams rationalize ignoring soft signals. "The error rate is fine, so maybe the conversion drop is noise." Maybe it is. But the rigor of keeping the questions separate forces you to name which answer you're assessing before you look at the dashboard, which makes it much harder to cherry-pick.

### Guardrail Metrics: Defined Before the Dial Moves

The single most important discipline in progressive delivery is deciding what "healthy" looks like before you start, not while you're watching. The human brain is extremely good at finding reasons that an ambiguous signal is acceptable when you're under release pressure and the metrics are borderline. If you write down the thresholds in advance, you've pre-committed a future version of yourself who would rather rationalize their way to GA.

A useful guardrail set covers three layers:

**Infrastructure/system metrics.** Error rate (5xx responses as a percentage of all responses) is the canonical example. If your baseline error rate at the canary is 0.1% and your healthy range is anything below 0.5%, that is a written, documented threshold. A regression to 1.2% at ring 1 is unambiguous: hold or roll back. Alongside error rate, you want latency percentiles — specifically tail latency. The p99 or p99.9 (the 99th or 99.9th percentile of response times) captures the experience of your slowest users, the ones most likely to abandon or churn. The average (mean) is nearly useless for this purpose because it masks a long tail. If your mean response time is unchanged but your p99 doubles, something is deeply wrong — perhaps a new code path hits the database inefficiently on edge-case inputs, or perhaps a lock is occasionally contended.

**Business KPIs.** These are the metrics that measure user behavior, not system behavior. Checkout completion rate. Signup completion rate. Add-to-cart rate. Daily active feature usage. These metrics are slower-moving and noisier than system metrics, which is exactly why you need bake time: you need enough samples at each ring to be confident the signal you're seeing is real, not day-of-week variance or cache warm-up effects. Skipping business KPIs because system metrics look fine is one of the most common and most expensive rollout mistakes. A code change can be perfectly stable and simultaneously regress a key funnel metric. The system doesn't know that users are confused; only the funnel data knows.

**Derived or downstream metrics.** Depending on your system: queue depth in a downstream consumer, cache hit rate, database connection pool utilization, third-party API error rates. These are often the earliest signals of a slow-burn problem because they change before user-facing metrics do.

The format matters. Write: "Error rate: baseline ± X, healthy range below Y." Do not write "error rate should be normal." Normal is not a number. Numbers are what let a tired engineer at 11pm make an unambiguous call.

### Bake Time: Letting Slow Problems Surface

Not all problems manifest immediately. A memory leak might take thirty minutes to push a pod's RSS past the threshold where the OOM killer fires. Cache poisoning might be invisible for the first twenty minutes while caches warm, then suddenly everything that hits the cache starts returning stale or corrupt data. A background job that the new code schedules might not run until the next cron window. A downstream API that the new code calls might work fine for light traffic but start timing out when a ring expansion doubles the call rate.

Bake time is the minimum duration you hold each ring before assessing the gate and deciding to proceed. It is not the time you wait and then look once. It is the time you let the system run at that exposure level while monitoring continuously, and only assess the gate after enough time has elapsed. The appropriate bake time varies enormously by system: a stateless API endpoint with fast, dense traffic might need only ten or fifteen minutes per ring to catch synchronous failures; a system with batch jobs, scheduled background workers, or deep caches might need hours.

The key discipline is that bake time is set per ring, not per rollout. It is tempting to say "we'll bake for an hour total." But if you move from ring 1 to ring 2 after forty minutes, your bake time at ring 2 is effectively zero — you just widened without any measurement window at the new exposure level. Each ring needs its own bake clock. The clock starts fresh when you widen, not when you first deployed.

### Automated Analysis vs. Manual Eyeballing

At this rung — intermediate practice — it is completely reasonable to run progressive delivery with a human watching a dashboard and making gate decisions manually. You set your thresholds, your bake time, your ring ladder, and at each gate a person (or a small group) looks at the current metrics, compares them to the pre-agreed healthy ranges, and records the decision. This is assisted analysis: the metrics are automated and objective; the decision is human.

The logical extension, covered in depth at rung 9, is automated canary analysis: a system that continuously compares the statistical distribution of your canary (new code) cohort against a baseline (old code) cohort, running hypothesis tests on error rate and latency data, and automatically failing the rollout if the canary is behaving worse than the baseline with sufficient statistical confidence. This eliminates the "I think it's probably fine" rationalization entirely. But it requires more infrastructure — a way to label and separate traffic cohorts in your metrics, a way to parameterize your analysis, and clear rules for what constitutes a statistically meaningful regression.

For this lesson, manual-with-pre-agreed-thresholds is the right level of rigor. Build the habit of writing down the numbers before you begin. The automation layer at rung 9 is just making a computer do what a disciplined human was already doing.

### The Strategic Payoff: Blast Radius Decoupled from Deploy Frequency

Here is the architectural insight that makes progressive delivery worth the setup cost. In a system without feature flags, deploy frequency and blast radius are coupled. Every deploy is a potential exposure event. Teams that deploy ten times a day are rolling the dice ten times a day on user-facing regressions. The natural response to that risk is to slow down: batch changes into bigger releases, hold for manual QA, institute Friday freezes. But bigger releases are harder to reason about, harder to roll back, and often scarier, which makes teams batch even more. This is the deploy fear spiral.

Progressive delivery breaks that coupling. When code is deployed dark — behind a default-off flag — the deploy frequency is effectively risk-free from a user-facing perspective. You can merge and deploy fifty times a day because each deploy just adds inert code to the servers. No user sees any new behavior until you consciously move the exposure dial. The blast radius of any individual deploy is zero. The blast radius of a ring expansion is bounded: if ring 1 is 1% of traffic and you have a quick kill-switch (the flag), your worst-case user-facing regression while at ring 1 affects 1% of users for the seconds it takes you to flip the flag back to zero.

The consequence is that deploy frequency becomes a practice question rather than a risk management question. You ship code continuously because it is safe to do so. You expand exposure deliberately because that is where care is warranted.

---

## The Workflow (Copy This)

The following sequence describes one complete progressive delivery cycle for a single change. It assumes you have a flag management service, a deploy pipeline, and a monitoring dashboard. Numbers are illustrative; calibrate to your traffic volume and risk tolerance.

**Step 1: Define the change and its flag.**
Write down exactly what behavior the flag controls. Give it a name that encodes its purpose and its expected lifecycle (e.g., `new-checkout-flow-2026-q3`). Set the default value to off (old behavior). Confirm the flag evaluates correctly in a staging environment.

**Step 2: Pre-agree on guardrail metrics and thresholds.**
Before any production deploy, write down:
- Which metrics you will watch (error rate, p99 latency, checkout completion rate, etc.)
- What the current baseline value of each metric is (measure it now, before any change)
- What "healthy" means for each metric (absolute threshold or relative to baseline)
- What the hold/abort trigger is (the value at which you stop and roll back, no discussion needed)
Do this in a shared, reviewable document. Not in your head. Not in Slack.

**Step 3: Define the ring ladder and bake time per ring.**
Write down every ring, the exposure percentage, and the bake time minimum. Example:
- Ring 0: internal employees only, 15-minute bake
- Ring 1: 1% of production users, 30-minute bake
- Ring 2: 10% of production users, 60-minute bake
- Ring 3: 50% of production users, 60-minute bake
- Ring 4: 100% (GA), monitor for 24 hours

**Step 4: Deploy dark.**
Push the new code to production behind the default-off flag. Monitor infrastructure health: pod startup, health checks, readiness probes, baseline error rate. If the deploy itself causes issues (the code panics on startup, a dependency is missing), roll back the deploy before any exposure begins. This is a purely operational gate.

**Step 5: Enable ring 0 (internal).**
Update the flag configuration to serve the new variant to your internal ring — typically an attribute-based targeting rule that matches employees or internal test accounts. Run the new experience yourselves. This is dogfooding: it catches glaring usability and functional problems before real users are affected, and it catches any issues with the flag wiring itself.

**Step 6: Expand to ring 1 (1%), start the bake clock.**
Widen the percentage rollout to 1%. Note the timestamp. Set a reminder for the bake duration. Do not proceed to ring 2 before the bake time has elapsed, even if metrics look perfect. The bake time is non-negotiable.

**Step 7: Assess the gate at ring 1.**
At bake-time expiry, open the dashboard. For each guardrail metric, record the current value and compare it to the pre-agreed healthy range. Write this down. If all metrics are within range: proceed. If any metric has crossed the hold/abort threshold: stop, investigate, and do not expand until the issue is understood and resolved. If a metric is ambiguous (within range but moving in the wrong direction): use judgment, but document your reasoning explicitly.

**Step 8: Repeat for each subsequent ring.**
Widen to 10%, restart the bake clock, assess the gate. Widen to 50%, restart, assess. At each gate, record the metric readings and the decision.

**Step 9: Reach GA (100%).**
Widen to 100%. Continue monitoring for the post-GA bake window (often longer than per-ring bake, because some slow-burn problems only surface at full scale). When you are satisfied the behavior is stable, mark the flag as scheduled for cleanup — it has served its purpose as a rollout mechanism.

**Step 10: Clean up the flag.**
Remove the flag from the codebase and the flag management service. Old flags that never get cleaned up become flag debt — dead conditional branches that confuse future engineers and that can interact unexpectedly with new changes.

---

## Produce the Artifact

This is the template you fill out before any progressive delivery rollout begins. Copy it into your team's change management document, incident tracker, or deployment checklist. Every blank must be filled before step 4 (dark deploy).

```
## Progressive Rollout Plan — [Change Name]
**Flag name:** 
**Description of new behavior:**
**Owner:**
**Target GA date:**

---

### Guardrail Metrics

| Metric | Current Baseline | Healthy Range | Hold / Abort Trigger |
|---|---|---|---|
| Error rate (5xx %) | | below X% | above Y% |
| p99 latency (ms) | | below X ms | above Y ms |
| p95 latency (ms) | | below X ms | above Y ms |
| [Business KPI 1] | | [range] | [threshold] |
| [Business KPI 2] | | [range] | [threshold] |

*(Fill in baseline values by measuring production now, before any exposure.)*

---

### Ring Ladder

| Ring | Audience / % | Bake Time | Expand After | Gate Assessed By |
|---|---|---|---|---|
| 0 | Internal employees | 15 min | [timestamp] | [name] |
| 1 | 1% production users | 30 min | | |
| 2 | 10% production users | 60 min | | |
| 3 | 50% production users | 60 min | | |
| 4 (GA) | 100% | 24 hr monitor | | |

---

### Gate Records (fill in during rollout)

**Ring 1 Gate**
- Assessed at: [timestamp, min bake elapsed: yes/no]
- Error rate: [value] — within range? [yes/no]
- p99 latency: [value] — within range? [yes/no]
- [Business KPI 1]: [value] — within range? [yes/no]
- Decision: [PROCEED / HOLD — reason]
- Signed: [name]

**Ring 2 Gate**
- Assessed at:
- Error rate: — within range?
- p99 latency: — within range?
- [Business KPI 1]: — within range?
- Decision: [PROCEED / HOLD — reason]
- Signed:

**Ring 3 Gate**
- (same format)

**GA Gate**
- (same format)

---

### Rollback Plan
- Flag kill-switch: [how to flip flag to 0% — UI path or CLI command]
- Code rollback: [how to redeploy previous build if needed]
- Estimated time to flip: [seconds]
- Irreversible side effects to be aware of: [list any — e.g., data written to new schema, emails sent]
```

---

## Pitfalls

**Pitfall 1: Choosing metrics after the rollout starts.**
The tell: a team watches a dashboard and, ten minutes into ring 1, starts debating which metrics matter. One engineer says "let's watch p95," another says "error rate is more important," and nobody has written anything down.
Fix: The guardrail table must be filled out and reviewed before the dark deploy, not before ring 1. If you can't agree on metrics before you start, you will rationalize whatever you see. Pre-agreement is the whole mechanism.

**Pitfall 2: Using averages to measure latency.**
The tell: "Latency looks fine — our average response time is unchanged." Meanwhile, one user in a hundred is waiting four seconds for a checkout page.
Fix: Always watch tail latency. The p99 or p99.9 is the metric that catches new slow code paths, new database queries on infrequent code branches, new external API calls with variable latency. The mean is hiding the pain. Include at least one tail percentile in every guardrail table.

**Pitfall 3: Bake time too short to catch slow-burn failures.**
The tell: ring 1 runs for eight minutes, metrics look clean, the team widens to ring 2. Four hours later, memory pressure starts causing pod restarts.
Fix: Think through the failure modes specific to your change. Does it write to a cache? Schedule background work? Call an external service that has rate limits? Add bake time that covers at least one full cycle of each mechanism. When in doubt, err on the side of more bake time — the cost of waiting an extra hour is almost always lower than the cost of a user-facing incident.

**Pitfall 4: Widening on a hunch despite a soft signal.**
The tell: the p99 is elevated but "probably just variance," the checkout rate is down slightly but "it could be a weekend effect," so the team proceeds to the next ring anyway. Internally, they know something looks off but nobody wants to hold the release.
Fix: The pre-agreed thresholds are not a recommendation — they are the decision function. If a metric is in the ambiguous zone (not in the healthy range, not yet at the abort trigger), the correct posture is HOLD, not PROCEED. Hold, investigate the signal, get a clearer picture, then decide. The cost of holding a rollout for two hours to investigate is almost never worse than the cost of widening into a problem.

**Pitfall 5: No automated stop, so a bad ring widens overnight.**
The tell: the rollout is at 10% when the team goes home for the evening. Someone had configured a scheduled auto-advance that widens to 50% at midnight. By 7am, a latency regression has been affecting 50% of users for seven hours.
Fix: Either have a human approve each ring expansion (even asynchronously via an approval gate in your pipeline), or configure your automated advances with circuit-breaker conditions: "widen only if all guardrail metrics are within range, otherwise alert and halt." Auto-advance without automated health checking is not progressive delivery — it is just a slow big-bang release.

**Pitfall 6: Business KPIs ignored because system metrics looked fine.**
The tell: error rate and p99 latency are healthy at ring 2. The team declares success and widens to 100%. Two days later, a product analyst flags that the checkout completion rate has dropped three percentage points since the rollout.
Fix: System metrics tell you whether the code is running correctly. Business KPIs tell you whether the change is working as intended. Both are required. Checkout completion, signup rate, session depth, feature adoption — whatever matters to your product — must be in the guardrail table. They move more slowly and are noisier, which is precisely why you need bake time: give them time to show a real signal before you declare victory.

---

## Terms Used

- **Progressive delivery** — A release practice that separates deploy (moving code onto infrastructure) from release (exposing behavior to users), advancing exposure incrementally through rings with measurement gates between each step.
- **Dark launch / dark code** — A deploy where new code runs on production servers but is invisible to users because it is gated behind a default-off feature flag.
- **Feature flag (feature toggle)** — A runtime conditional that controls whether new behavior is exposed to a given user or request, evaluatable without redeployment.
- **Ring / cohort** — A defined subset of users that receives a new behavior at a given stage of a progressive rollout.
- **Ring expansion** — The act of increasing the exposure percentage (widening a flag) to include a larger ring of users.
- **Blast radius** — The scope of users or systems affected if a release has a defect; in progressive delivery, bounded by the current ring's exposure percentage.
- **Blast radius vs. deploy frequency** — The coupling (in naive systems) between how often you deploy and how large the risk surface is; progressive delivery decouples these.
- **Guardrail metric** — A pre-agreed, numerically defined signal (error rate, latency percentile, business KPI) used to decide whether a rollout gate passes or fails.
- **Error rate** — The proportion of requests that return an error response (typically 5xx HTTP status codes), expressed as a percentage of total requests.
- **Latency percentile (tail / p99)** — A measure of response time at the Nth percentile of all requests. The p99 describes the slowest one-in-a-hundred requests; tail latency percentiles expose regressions hidden by the mean.
- **Business KPI** — A metric measuring user behavior and product outcomes (checkout completion, signup rate, retention), distinct from system health metrics.
- **Bake time** — The minimum duration each ring runs at its exposure level before the gate is assessed; allows slow-burn problems (memory leaks, cache effects, downstream load) to surface.
- **Baseline vs. canary comparison** — Comparing the behavior of the old-code cohort (baseline) to the new-code cohort (canary) to detect regressions introduced by the new build.
- **Deploy (deploy strategy)** — The operational act of moving new code onto infrastructure; may use rolling, blue-green, canary, or other strategies.
- **Release** — The act of exposing new behavior to users; in progressive delivery, controlled via flag configuration independently of the deploy.
- **Deploy vs. release (decoupling)** — The principle that code deployment and user-facing exposure are separate events, controlled by separate mechanisms on independent schedules.
- **Canary deploy** — A deploy strategy that routes a small percentage of live traffic to the new build alongside the old build, enabling infrastructure-level health comparison before a full rollout.
- **Percentage rollout** — A targeting rule that exposes a flag's new variant to a specified fraction of the user population.
- **Consistent hashing / stickiness** — A technique ensuring the same user always evaluates to the same flag variant for a given percentage rollout, preventing a user from flickering between experiences.
- **Dogfooding (internal ring)** — The practice of routing a flag's new variant to internal employees before any external users, to catch glaring problems early.
- **General availability (GA)** — The state where a feature is exposed to 100% of users; the final ring.
- **Kill-switch** — A flag configured to disable a behavior instantly (flip to 0%) in an emergency, without requiring a code deploy.
- **Flag debt** — The accumulation of old, unreferenced feature flags in a codebase that were never cleaned up after their rollout completed.
- **Targeting rule** — A condition in a flag evaluation (attribute-based or percentage-based) that determines which variant a given user receives.
- **Automated canary analysis (ACA)** — A system that statistically compares canary and baseline cohorts on defined metrics and automatically fails a rollout if the canary is detectably worse.

---

## Going Deeper

**Read:**
- The SRE workbook's chapters on canarying and progressive rollouts describe the operational patterns in production systems with high traffic volume.
- Literature on statistical process control (SPC) is useful background for understanding why pre-agreed thresholds matter and how to set them without being arbitrary.

**Practice:**
- Take one change you shipped recently (or plan to ship) and write a retroactive rollout plan using the artifact template. Fill in what the guardrails would have been, what bake time would have been appropriate, and how many rings made sense given the traffic volume. This exercise usually reveals one or two gaps you didn't think about at the time.
- Deliberately set a bake time that feels uncomfortably long for your next rollout. Note whether any signal showed up in that extra time that you would have missed with your usual "it looks fine" instinct.

**Bridge to Rung 6 — Rollback, Kill-Switches, and Abort Criteria:**
This lesson asked you to watch pre-agreed metrics and hold if something looks wrong. Rung 6 asks a sharper question: what are the exact numbers at which you not only hold, but abort the entire rollout and trigger the kill-switch immediately? There is a difference between "this metric is elevated, let's investigate" and "this metric has crossed the abort threshold, we flip to zero right now and ask questions later." Rung 6 also examines what rollback actually means in a system with running state — what it cannot undo (emails sent, data written, charges processed) and how to design your changes to minimize irreversible side effects before you begin.
