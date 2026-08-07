# Flags, Guarded Rollouts, Targeting & the Landscape

> Picking the right mechanism: flags deliver, experiments measure, guarded rollouts sit between; plus targeting, holdouts and the current vendor landscape.

**Tier:** Architect | **Lesson handle:** `flags-guarded-rollouts-and-targeting`

## Intuition

Imagine three different jobs, all done with the same physical object: a valve on a pipe.

A plumber installing a new water heater turns the valve to let water flow to the new unit. That's *delivery* — the valve decides who gets water. A safety inspector turns the same valve open a crack, watches the pressure gauge, and is ready to slam it shut the instant the gauge does something wrong. That's *guarded release* — the valve is open, but something is watching a number and can reverse the decision. A researcher testing whether a new pipe lining reduces mineral buildup routes half the building's water through the new lining and half through the old one, on purpose, for a fixed six months, so they can measure the difference at the end. That's an *experiment* — the valve position isn't about safety or convenience, it's about producing a comparison.

Same valve. Three completely different reasons to be turning it.

Software people run this mistake constantly: they see one boolean in one flag-management UI, called `new_checkout_flow`, being flipped from `false` to `true` for an increasing percentage of users, and they assume that one boolean is doing one job. It's rarely doing one job. It might be doing delivery this week (getting code in front of anyone at all, safely), guarded release next week (open further, being watched against a metric, ready to auto-revert), and if someone bolts a comparison onto it, an experiment the week after that — three different jobs, three different owners, three different lifetimes, wearing the same UI toggle. Lesson 9 of this guide is about learning to tell which job a given piece of traffic-splitting machinery is actually doing, because using the wrong one for the job you actually have produces either false confidence (you thought you learned something causal, you didn't) or unnecessary risk (you thought you were safe, you weren't watching the right thing).

This lesson also widens the lens past the two-arm test that's occupied lessons 1 through 8. Not every population split is trying to answer "which is better, on average, across everyone." Some are trying to answer "what's best for *this* segment" (personalization/targeting) or "what's our cumulative footprint over months" (holdouts) or "is this safe to keep shipping" (guarded rollout) — and conflating any of those with a classic A/B test produces a subtly wrong mental model of what the data can tell you.

## What's actually happening

### Three questions, three mechanisms

Every population-splitting decision starts with one question: **what do you actually need to know or do?**

- **"Who gets this code?"** — that's a **delivery** question. The answer is a **feature flag**: a lookup that returns a value (on/off, or a variant) given some context. It doesn't need randomization to be unbiased, it doesn't need an exposure log for statistical purposes, and it doesn't need a pre-declared metric. It needs to be reliable, fast, and reversible.
- **"Is this safe to keep shipping, and can something automatically stop it if not?"** — that's a **guarded rollout** (also called guarded release) question. You still deliver code via a flag, but now the flag's ramp is coupled to live monitoring of guardrail metrics, with an automatic (or human-gated) rollback if something regresses.
- **"Did this change *cause* an improvement, and by how much?"** — that's an **experiment** question, the subject of lessons 1 through 8: fixed random split, exposure logging, a metric decided in advance, a stopping rule, an analysis.

The trap is thinking these are stages of maturity, where every flag should "graduate" from plain flag to guarded rollout to experiment. Some should. Most shouldn't. A flag that hides a backend refactor with no user-visible behavior change has no business being an experiment — there's nothing to measure, because both arms should be indistinguishable to the user. A flag that changes copy on a settings page nobody looks at twice doesn't need guarded-rollout monitoring — the blast radius is too small to justify the machinery. Matching the mechanism to the actual question is the skill; defaulting to "just make it an experiment, more data is always good" is how organizations end up with hundreds of registered "experiments" that never got analyzed, because most of them were never really experiments to begin with.

A useful discipline: **every experiment needs a flag (or equivalent assignment mechanism) — almost no flag needs to be an experiment.** The flag is necessary infrastructure for the experiment (it's how the two arms actually get served), but it is nowhere near sufficient, and most flags that exist in a codebase are not trying to produce a causal estimate at all — they're doing delivery, or a guarded release, and that's a completely legitimate, complete job on its own.

```mermaid
flowchart TD
    Q["What do you need to learn or do?"] --> Q1{"Do you need a causal<br/>estimate of effect size?"}
    Q1 -->|"No — just ship it"| Q2{"Is the blast radius large<br/>enough to want a live<br/>metric tripwire?"}
    Q2 -->|"No"| F["Plain feature flag<br/>ramp on trust + eyeballing,<br/>then delete"]
    Q2 -->|"Yes"| G["Guarded rollout<br/>ramp watched against guardrail<br/>metrics, auto-rollback on regression/SRM"]
    Q1 -->|"Yes — need a number,<br/>with confidence"| Q3{"Is this a one-shot<br/>question or a standing<br/>program-level check?"}
    Q3 -->|"One-shot, bounded window"| E["Full experiment<br/>fixed split, exposure log,<br/>pre-declared metric + analysis"]
    Q3 -->|"Ongoing, cumulative<br/>impact of many changes"| H["Holdout<br/>a slice permanently withheld<br/>from a stream of changes"]
```
**The branch point is always "what do I need to know," not "how confident do I feel about this change."**

### Guarded rollout: the hinge between the two poles

A guarded rollout is worth naming precisely because it sits exactly between "just a flag" and "a real experiment," and conflating it with either side causes real damage.

Mechanically, a guarded rollout looks like a rollout: a flag ramps from a small percentage toward 100%. What makes it *guarded* is that the ramp is coupled to live measurement of guardrail metrics — error rates, latency, crash rates, a core business metric that must not regress — and the system either alerts a human or automatically reverts the flag if those metrics move the wrong way. LaunchDarkly's current name for this is **guarded rollouts**: a rollout monitored against metrics during the release, with automatic rollback available on regression, and also on **sample ratio mismatch (SRM)** — if the population arriving at the new code path isn't matching the intended split, that's flagged as untrustworthy on its own, independent of whether any business metric moved. (SRM detection and its root causes are covered in depth in [L07](./L07-sample-ratio-mismatch-and-trust-checks.md); a guarded rollout is one of the places that same SRM check gets used operationally, not just as an experiment-trust check.)

The reason this needs its own name, rather than just being called "an experiment with a safety net," is that **the goal of a guarded rollout is not a causal estimate.** Nobody is trying to learn "how much better is the new checkout flow, quantified, with a confidence interval" from a guarded rollout. The goal is narrower and more urgent: *don't let this thing hurt anyone while it ships.* That means a guarded rollout can legitimately ramp — 5% today, 25% tomorrow, 100% next week — in a way a real experiment never should, because a ramping population isn't a stable, comparable population for statistical inference (this is the same reason a plain progressive rollout can't be read as an experiment, covered from the flags side in [../../feature-flags-and-entitlements/_index.md](../../feature-flags-and-entitlements/_index.md)'s Lesson 8). A guarded rollout is allowed to move the goalposts because it was never trying to hold them still — it's trying to catch a regression as fast as possible and back out.

Where teams get this wrong in both directions:

- **Treating a guarded rollout's dashboard numbers as if they were an experiment result.** "We ramped to 100% over two weeks and conversion looks up 3%, therefore the change caused a 3% lift" — no. The population wasn't fixed, there was no pre-declared metric or stopping rule, and self-selection by ramp timing (early adopters vs. laggards can differ systematically) contaminates the comparison. If you want that causal number, run an actual experiment, potentially *after* the guarded rollout has already proven the change is safe.
- **Treating a real experiment as if it doesn't need a safety net.** A fixed 50/50 split held for two weeks can still ship a bug that spikes error rates in the treatment arm. Guardrail metrics belong in experiments too (see [L04](./L04-metrics-oec-and-guardrails.md)) — the difference is that in an experiment, guardrail monitoring is a parallel safety check running alongside a statistical analysis that's holding still, whereas in a guarded rollout, the metric monitoring *is* the whole point and there's no separate statistical analysis waiting at the end.

```mermaid
flowchart LR
    subgraph Delivery["Delivery — owner: the shipping engineer"]
        F1["Flag OFF by default<br/>lives days to weeks"]
    end
    subgraph Guarded["Guarded release — owner: on-call / release manager"]
        F2["Same flag, ramping %<br/>watched against guardrails<br/>lives hours to days"]
    end
    subgraph Exp["Experiment — owner: PM / data scientist"]
        F3["Same flag, fixed split<br/>exposure-logged, pre-declared metric<br/>lives weeks, then deleted"]
    end
    F1 -->|"passes smoke test"| F2
    F2 -->|"proven safe at 100%,<br/>or re-flagged as a fixed split"| F3
    F3 -->|"result read, winner shipped"| Done["Flag deleted"]
```
**One flag, three lifetimes stapled end to end — but note the arrows are optional, not mandatory: plenty of flags stop after stage one, and plenty of guarded rollouts never become an experiment at all.**

### Targeting and personalization: a different question entirely

Experimentation asks "on average, across the population, which arm wins." **Targeting** (also called personalization when it's automated and per-user) asks a different question: "what's best *for this segment*, and can we just serve each segment its optimum directly, no comparison needed once we know the answer." These aren't competing techniques — targeting is usually downstream of experimentation. You run an experiment, discover the effect differs by segment (new users respond differently than returning users, mobile differs from desktop, a pricing tier responds differently than another), and then you use targeting rules to serve the winning variant only to the segment where it actually wins, rather than shipping a single population-average "winner" that's secretly a loss for some segment and a bigger-than-average win for another that just average out to positive.

The place this goes wrong is when segment-level slicing gets treated as more experiments than were actually run. If you split your experiment results by ten different segments after the fact, looking for "which segment is this actually a win for," you've reopened the multiple-comparisons problem from [L08](./L08-peeking-sequential-and-multiple-comparisons.md) — ten comparisons, each with its own chance of a false positive, and "it won in the segment I checked" is a very different statement from "it won, and we pre-declared we'd check that segment." Legitimate segment-level personalization is planned in advance (you decide *before* the test that segment is a variable you care about, ideally with a large enough sample in each segment to have power to detect an effect there) — not discovered by slicing after the fact and picking the slice that looks good.

### Holdouts: measuring cumulative impact, not one change

A single experiment measures one change's isolated effect. But teams ship dozens of small changes over a quarter, and a natural question emerges that no single experiment answers: **what was the total effect of all this work, combined?** Each individual change might have shown a small, barely-significant lift — but do those lifts actually compound, or do some of them cancel each other out, or was the whole quarter's work actually a wash once interaction effects and regression-to-the-mean are accounted for?

A **holdout** answers this by carving out a slice of the population — often small, like 1-5% — and withholding an entire stream of changes from it for an extended period (a quarter, sometimes longer), while everyone else gets each change as it ships and wins. At the end of the period, you compare the holdout group (frozen at the old experience) against everyone else (who's received the accumulated stream of shipped changes) to get a real, compounding, cumulative-impact number — a very different thing from summing up each experiment's individually reported lift.

This has become a shipped, first-class primitive rather than a purely manual practice. Optimizely shipped **local holdouts** in 2026 — a holdout scoped to specific flag rules rather than an entire project, meaning a team can hold back a slice of traffic from *one feature area's* rollout stream without having to withhold that slice from every other feature shipping across the whole product. Amplitude Experiment lists holdouts, alongside **mutual-exclusion groups**, among its built-in primitives.

Mutual exclusion is the companion concept: when two experiments are running concurrently and could plausibly interact (a checkout-flow test and a pricing-display test both touching the same purchase funnel, for instance), you don't want the same user landing in both, because then you can't tell whether an effect came from one change, the other, or their interaction. A mutual-exclusion group guarantees a user assigned into one experiment in the group is excluded from the others in that group — trading some statistical power (fewer users available per experiment) for a clean guarantee that concurrent experiments aren't contaminating each other. Where interaction between two changes is actually the *interesting* question (does the new checkout flow perform differently under the new pricing display?), a full factorial design — deliberately crossing both treatments and measuring the interaction term — is the right tool, and it's a genuinely different design decision than either running them independently or mutually excluding them; which one to reach for is a judgment call worth involving someone with real experimentation-design experience in, not something to improvise on a whim.

```mermaid
stateDiagram-v2
    [*] --> DarkDeploy: code merged, flag OFF
    DarkDeploy --> GuardedRollout: flag ON, ramping,<br/>watched against guardrails
    GuardedRollout --> RolledBack: guardrail regression<br/>or SRM detected
    RolledBack --> DarkDeploy: fix, re-deploy dark
    GuardedRollout --> FixedExperiment: proven safe,<br/>re-flagged to fixed split
    FixedExperiment --> HoldoutMeasurement: winner ships to ~95-99%,<br/>small slice held back
    HoldoutMeasurement --> [*]: cumulative impact<br/>read at period end
```
**A single change's journey from silent code to a number that answers "did this quarter's work, in aggregate, actually help."**

## The workflow (copy this)

1. **Ask "what do I need to know or do" before picking a mechanism.** Write it down in one sentence: "I need to ship this safely" vs. "I need to prove this is better" vs. "I need to know what a whole stream of changes added up to."
2. **If the answer is delivery only** — a plain feature flag, ramp on judgment, no metric contract, delete once fully shipped or reverted.
3. **If the blast radius justifies it, wire the rollout to guardrail metrics and an auto-rollback path** (a guarded rollout) — decide the guardrail thresholds *before* ramping, same discipline as an experiment's pre-declared metric, but the goal here is "don't let this hurt anyone," not "produce a causal estimate."
4. **If you need a causal number, run the actual experiment machinery from lessons 1-8** — fixed split, exposure logging, pre-declared metric, no peeking, analyzed properly.
5. **If segment-level differences matter, plan them in advance as part of the experiment design**, with enough sample per segment to have real power — don't discover "wins in segment X" by post-hoc slicing.
6. **If two experiments could plausibly interact, either mutually exclude them or deliberately design a factorial test** — don't let them silently overlap and hope nothing correlates.
7. **If the org needs to know the cumulative effect of a stream of changes, stand up a holdout** — decide its size, its scope (project-wide or scoped to one feature area), and its measurement period up front, and protect it from being quietly eroded by "just this once" exceptions.
8. **Name an owner and a lifetime for whichever mechanism you picked.** A plain flag's owner is usually the shipping engineer and its lifetime is days-to-weeks. A guarded rollout's owner is often on-call/release management and its lifetime is the ramp window. An experiment's owner is typically product/data-science and its lifetime is the pre-declared analysis window. A holdout's owner is usually a program-level lead and its lifetime is a quarter or longer — the longest-lived of the four, which is exactly why it needs the most deliberate protection from erosion.

## Produce the artifact

Write a short **mechanism-selection note** before building the flag. It forces the "what do I actually need" question into writing instead of defaulting to whatever tool is already open.

```markdown
# Mechanism selection: <change name>

**What am I trying to learn or do?**
<one sentence — "ship safely" / "prove it's better" / "know our quarter's cumulative impact">

**Mechanism chosen:** <plain flag | guarded rollout | experiment | holdout>
**Why not the others:** <one line each for the mechanisms you rejected and why>

**If guarded rollout:**
  - Guardrail metrics + thresholds: <...>
  - Rollback trigger: <automatic | human-gated, and who>

**If experiment:**
  - See the experiment registration artifact in L04/L08.
  - Mutual exclusion needed with: <other running experiments, or "none">

**If holdout:**
  - Scope: <whole project | specific flag rules / feature area>
  - Size: <e.g. 2% of eligible population>
  - Measurement period: <e.g. one quarter>
  - Owner responsible for protecting it from exceptions: <name>

**Owner:** <name>
**Lifetime / deletion trigger:** <what event ends this, and what happens to the flag/holdout then>
```

## Pitfalls

- **Reading a guarded rollout's ramping dashboard as a causal result.** The population isn't fixed, there's no pre-declared metric or stopping rule, and self-selection by ramp timing contaminates any "before vs. after" story. A guarded rollout answers "is this safe," not "is this better, by how much."
- **Skipping the guarded-rollout stage entirely for a large-blast-radius change** because "we're going to run a full experiment anyway." An experiment's fixed 50/50 split can still ship a live bug to half your users for the length of the analysis window — guardrail monitoring belongs alongside the experiment, not instead of a safety net.
- **Post-hoc segment slicing dressed up as personalization insight.** Checking ten segments after the results are in and reporting the one that looks like a win reopens the multiple-comparisons problem from L08 under a different name.
- **Letting concurrent experiments overlap without mutual exclusion or a deliberate factorial design**, then being unable to tell whether an observed effect came from one change, the other, or their interaction.
- **Letting a holdout quietly erode.** "Just this once" exceptions that leak a shipped change into the holdout population destroy the entire point of it — a holdout is only useful if it's actually held out for its whole measurement period.
- **Using stale vendor names.** Writing "Google Optimize," "Optimizely Full Stack," or plain "Split.io" as if they're current products signals the writer hasn't checked recently — see the landscape section below for current names.
- **Assuming every flag should "graduate" through all three stages.** Most flags are plain delivery flags for their whole life and that's correct — forcing every change through a guarded rollout or a full experiment because "more rigor is always better" burns program capacity on changes that don't need it.

## Terms used

- **Feature flag** — a lookup that returns a value given context; the shared plumbing under all three mechanisms in this lesson. Full treatment in [../../feature-flags-and-entitlements/_index.md](../../feature-flags-and-entitlements/_index.md).
- **Guarded rollout / guarded release** — a flag rollout whose ramp is coupled to live guardrail-metric monitoring, with automatic or human-gated rollback on regression or SRM; current term as used by LaunchDarkly.
- **Targeting** — serving different flag values or variants to different segments based on rules, rather than a single population-wide value.
- **Personalization** — automated, often per-user targeting, typically informed by prior experiment results showing an effect differs by segment.
- **Holdout** — a slice of the population deliberately withheld from a stream of shipped changes for an extended period, used to measure cumulative impact rather than any single change's effect.
- **Local holdout** — a holdout scoped to specific flag rules or a feature area rather than an entire project; shipped by Optimizely in 2026.
- **Mutual exclusion** — a guarantee that a user assigned to one experiment in a defined group is excluded from the others in that group, preventing interaction contamination.
- **Factorial design** — an experiment design that deliberately crosses two or more treatments to measure their interaction effect, rather than excluding them from overlapping.
- **OpenFeature** — a vendor-neutral feature-flagging API specification; a CNCF project accepted 17 June 2022 and promoted to Incubating maturity 21 November 2023, licensed Apache-2.0.

## Going deeper

- The flag-mechanics side of this lesson — flag taxonomy, targeting/segment rules, rollout-and-kill-switch patterns, and flag debt/cleanup — is covered in full in [../../feature-flags-and-entitlements/_index.md](../../feature-flags-and-entitlements/_index.md), whose own Lesson 8 is the mirror of this lesson from the flags side. This lesson deliberately doesn't re-derive that material; it exists to sharpen the boundary between "delivering code" and "measuring an effect."
- Current vendor landscape, useful for recognizing what a tool is actually built to do rather than assuming from an old blog post: **Google Optimize and Optimize 360** were sunset 30 September 2023 and no longer exist. **Optimizely Feature Experimentation** is the current name for what used to be Optimizely Full Stack (legacy Full Stack sunset 29 July 2024); Optimizely's browser-side product is **Optimizely Web Experimentation**, and Optimizely shipped **local holdouts** in 2026. **Harness Feature Management & Experimentation (FME)** is the product formerly sold as Split.io, following Harness's acquisition of Split.io in June 2024 — the split.io brand still surfaces in places, but the product is sold as Harness FME. **Eppo by Datadog** is the current name following Datadog's acquisition of Eppo on 5 May 2025, folded into Datadog's product-analytics/RUM/session-replay suite. **Statsig** was acquired by OpenAI for roughly $1.1B (all-stock), announced 2 September 2025; then in May 2026, **Amplitude took over the Statsig brand, platform and customer base** while the Statsig engineering team remained at OpenAI — meaning the commercial product and the team that built it are no longer the same organization. What happens to the Statsig brand or platform beyond that handover is not settled publicly and shouldn't be asserted either way.
- **OpenFeature**, a CNCF project (accepted 17 June 2022, Incubating maturity since 21 November 2023, Apache-2.0), is worth knowing about as a category marker: it's an attempt at a vendor-neutral flag-evaluation API so application code doesn't have to hard-wire itself to one vendor's SDK shape. No specific spec version is asserted here — check current CNCF materials directly if you need one.
- Whether native, first-party experimentation exists inside a given analytics platform (for example, whether GA4 has it) changes often enough, and sources on it conflict often enough, that this guide deliberately doesn't assert a current answer — verify directly against the vendor's current documentation before relying on it.

## Check yourself

1. A team has a flag ramping a new search-ranking algorithm from 5% to 100% over three weeks, with dashboards watching latency and null-result rate, and an automatic revert if either regresses. Is this an experiment? What is it, and what question does it actually answer?
2. Why does "every experiment needs a flag, but almost no flag needs to be an experiment" matter as a default posture for a team deciding how to ship a change?
3. A PM wants to know "which segment did our redesign actually help," and proposes slicing the completed experiment's results by browser, device, signup cohort, and geography after the results come in, then reporting the best-looking slice. What's wrong with this, and what should have happened instead?
4. What's the difference between what a holdout measures and what a single experiment measures, and why would local holdouts (scoped to one feature area's flag rules) be more useful to a team than one project-wide holdout?
5. Two teams are each running an experiment on the same checkout funnel in the same month — one testing a new payment-method order, one testing new trust badges. What's the risk of running them without any coordination, and what are the two legitimate ways to handle it?

<details><summary>Answers</summary>

1. Not an experiment — it's a guarded rollout. It answers "is this safe to keep shipping," not "how much better is it, with statistical confidence." The ramping population and lack of a fixed split or pre-declared metric mean any apparent before/after change in a business metric during that ramp isn't a valid causal estimate; the guardrail monitoring is there purely to catch a regression and revert.
2. It keeps teams from either under-instrumenting real causal questions (skipping exposure logging or a fixed split when they actually needed a defensible number) or over-instrumenting routine delivery (forcing every low-stakes flag through full experiment machinery it doesn't need). The flag is necessary plumbing either way, but treating "we have a flag" as equivalent to "we're running a valid experiment" is the exact mistake this lesson and its flags-guide mirror are aimed at.
3. This is post-hoc segment slicing — reopening the multiple-comparisons problem after the fact by checking many segments and reporting whichever one looks best, which is very likely to surface a false positive by chance alone. Segment-level analysis should be planned before the test, with enough sample size per segment to have real statistical power to detect an effect there, not discovered by trawling the results afterward.
4. A single experiment measures the isolated effect of one change against a fixed control, over a bounded analysis window. A holdout measures the cumulative, compounding effect of an entire stream of changes shipped over an extended period, by comparing a slice frozen at the old experience against everyone else who received the accumulated stream. A local holdout scoped to one feature area lets a team measure that feature area's cumulative impact without having to withhold traffic from every other feature shipping across the whole product at the same time — a project-wide holdout would force a much bigger, blunter tradeoff.
5. The risk is contamination/interaction: a user landing in both experiments makes it impossible to tell whether an observed effect on checkout completion came from the payment-method change, the trust-badge change, or their interaction — and worse, if the changes genuinely interact, each experiment's individual result could be quietly biased by the other running underneath it. The two legitimate fixes are (a) mutual exclusion — guarantee a user assigned to one experiment is excluded from the other, at the cost of some statistical power for each — or (b) a deliberate factorial design that crosses both treatments on purpose and estimates the interaction term explicitly, if the interaction itself is the interesting question.

</details>

## TL;DR

- A feature flag decides who gets the code; an experiment estimates what the change caused. Every experiment needs a flag; almost no flag needs to be an experiment.
- A guarded rollout (LaunchDarkly's term: guarded rollouts) sits between the two — a ramping flag monitored against guardrail metrics with automatic or human-gated rollback on regression or SRM. Its goal is safety, not a causal estimate, and its population isn't fixed, so its dashboards should never be read as an experiment result.
- Targeting/personalization asks "what's best for this segment," usually informed by prior experiment results showing an effect differs by segment — plan segment-level splits in advance, don't discover them by slicing results after the fact.
- Holdouts measure cumulative impact of a whole stream of changes, not one change's effect; Optimizely shipped local holdouts in 2026, scoped to a feature area's flag rules rather than an entire project, and Amplitude Experiment lists holdouts and mutual-exclusion groups among its built-ins.
- Mutual exclusion prevents concurrent experiments from contaminating each other by excluding overlap; a factorial design is the alternative when the interaction between two treatments is itself the interesting question.
- Use current vendor names: Google Optimize/Optimize 360 (sunset Sept 2023), Optimizely Feature Experimentation and Optimizely Web Experimentation (Full Stack sunset July 2024), Harness Feature Management & Experimentation (post-Split.io acquisition, June 2024), Eppo by Datadog (acquired May 2025), and Statsig — acquired by OpenAI (announced Sept 2025), with Amplitude taking over the Statsig brand, platform and customer base in May 2026 while the engineering team stayed at OpenAI. OpenFeature is a CNCF project (Incubating since Nov 2023, Apache-2.0) worth knowing as a vendor-neutral category marker.
- For the flag-mechanics detail behind all of this — taxonomy, targeting rules, rollout/kill-switch patterns, flag debt — see [../../feature-flags-and-entitlements/_index.md](../../feature-flags-and-entitlements/_index.md), whose own Lesson 8 mirrors this one from the flags side.
</content>
