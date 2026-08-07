# Experiments & Measurement
> An A/B test is more than a flag: it needs random assignment, exposure logging, and a measured metric.

**Tier:** 8/10 - Experiments & Measurement | **Lesson handle:** `experiments-and-measurement`

## Intuition

Picture two teams looking at the exact same boolean in the exact same config UI: `show_new_checkout = true for 50% of users`. Team A is doing a progressive rollout — they picked 50% because that's how far they've gotten today, and tomorrow it'll be 75%, then 100%, then the flag dies. Team B is running an experiment — they picked 50% because it's the control/treatment split their statistician specified, and they intend to hold it there for two weeks no matter what, because changing the split mid-flight would invalidate the analysis.

Same toggle. Same evaluation engine. Completely different job.

The rollout team's question is "is this safe?" The experiment team's question is "is this *better*?" Safety is a yes/no gate you can answer by watching error rates and vibes. Better is a comparative, quantitative claim, and quantitative claims require a scientific apparatus: a stable random assignment, a record of who actually saw what, and a metric you decided on *before* you looked at the results. Strip any one of those three away and "we ran an experiment" becomes "we have an opinion with a percentage sign next to it."

This lesson is about that apparatus — what an A/B test needs that a flag alone doesn't give you, and why bolting an experiment onto your flag tool without the other pieces produces numbers that feel scientific but aren't.

## What's actually happening

A flag service answers one question extremely well: **given this context, what value should this flag return right now?** That's it. It's a lookup function. Feed it a user, get back `true`/`false` or a variant string. It's deterministic-ish (same user usually gets the same answer via consistent hashing) and it's fast.

An experiment needs three additional things layered on top of that lookup:

**1. Random assignment that's stable and unbiased.** The assignment has to be random with respect to the outcome you're measuring — you can't let treatment group correlate with, say, signup date or account age unless you're deliberately stratifying. It also has to be *sticky*: the same user needs to land in the same bucket every time they're evaluated, or your "before/after" comparison for that user is meaningless. Flag services usually do this well already (consistent hashing on user ID + a salt), which is why experiments piggyback on flag infrastructure. But sticky-per-user isn't automatically the right unit — some experiments need to randomize by session, by account, or by geographic cluster, and picking the wrong unit is a classic way to leak the treatment effect between groups (more on that below).

**2. Exposure logging.** The flag evaluation itself is not the experiment record — it's just a lookup. Exposure logging is a separate, durable event: "user X was evaluated into variant B at time T for experiment E." This is the fact that lets you later say "here are the 10,000 people who were *actually shown* variant B" as opposed to "here are the 10,000 people who were *technically eligible* for variant B." Those two populations are not the same, and the gap between them is one of the most common ways experiments get quietly corrupted (see Intent-to-Treat below).

**3. A metric, decided in advance.** A metric is a number tied to a business or product outcome — conversion rate, revenue per user, task completion time, retention at day 7 — plus a decision rule for what counts as a win (statistical significance threshold, minimum detectable effect, how long the test runs). Deciding this *before* the data comes in matters enormously: if you wait until the results are in and then go metric-shopping ("well conversion didn't move, but look, time-on-page went up 3%!"), you're not testing a hypothesis anymore, you're fishing for a story that confirms what you already wanted to ship. This failure mode is common enough it has a name — p-hacking / HARKing (Hypothesizing After the Results are Known) — and it's the single fastest way to make an experimentation program produce garbage while looking rigorous.

Put together, the shape of a real experiment is: **hypothesis → randomized, sticky assignment → exposure log → held-fixed metric and analysis window → decision.** A flag gives you exactly one of those five pieces — the assignment mechanism — and even that needs to be configured differently (fixed split, not ramping) than a rollout flag.

```mermaid
flowchart TD
    A["Feature ships behind a flag"] --> B{"Purpose?"}
    B -->|"De-risk a launch"| C["Rollout flag<br/>ramp % over days, then delete"]
    B -->|"Prove it's better"| D["Experiment"]
    D --> E["Fixed random split<br/>(sticky per chosen unit)"]
    E --> F["Exposure log:<br/>who saw what, when"]
    F --> G["Pre-registered metric<br/>+ analysis window"]
    G --> H{"Result significant<br/>at pre-set threshold?"}
    H -->|Yes| I["Ship winner,<br/>delete flag"]
    H -->|No / inconclusive| J["Keep control,<br/>delete flag"]
```
**A rollout flag ramps toward a foregone conclusion; an experiment holds still until the data delivers a verdict.**

> **Common misconception:** "We already have a flag with a percentage rollout, so we're basically running an A/B test." No — a rollout percentage is a *safety* dial, not an experiment. It usually ramps over time (10% → 50% → 100%), which breaks the fixed-population comparison an experiment needs. It usually has no exposure log distinct from the flag evaluation. And it almost never has a pre-declared metric or stopping rule — the "decision" is just "did anything catch fire," which is a much lower bar than "is this measurably better."

### Intent-to-treat vs. per-protocol — the gap that eats experiments

This is the single most common way experiment numbers get quietly wrong, so it's worth its own section.

Say you're testing a new onboarding flow. You randomize 10,000 signups 50/50. In the treatment group, some users hit an error and silently fall back to the old flow (a bug, or a defensive catch, or a targeting edge case). If you measure "conversion rate among people who *completed* the new flow" versus "conversion rate in control," you've just compared your most-motivated, least-error-prone treatment users against a random sample of control. That comparison is biased — probably in favor of treatment, because the users who dropped out of the new flow due to friction or errors are exactly the users most likely to have converted poorly anyway.

The correct comparison is **intent-to-treat (ITT)**: everyone who was *assigned* to treatment counts as treatment, whether or not they actually experienced it end-to-end. This is why exposure logging has to capture assignment, not just successful completion — if your only record of "who's in treatment" is "who has a row in the completions table," you've silently switched from ITT to per-protocol analysis and biased your result without anyone deciding to.

There are legitimate reasons to also look at per-protocol numbers (e.g., to estimate the effect *if perfectly delivered*), but ITT should be the headline number, precisely because it reflects what will actually happen when you ship to 100%.

## The workflow (copy this)

1. **Write the hypothesis before you write any code.** "We believe [change] will move [metric] by roughly [direction/magnitude] because [reasoning]." If you can't fill this in, you're not ready to build the variant, let alone run the test.
2. **Pick the metric and the decision rule, in writing, before launch.** Primary metric, minimum detectable effect, significance threshold, planned sample size or run duration. Store it somewhere durable — a doc, a ticket, the experiment platform's own registration field — not just in someone's head.
3. **Pick the randomization unit deliberately.** User? Account? Session? Geographic region? The unit has to match the level at which the treatment effect could plausibly leak. (If teammates on the same account see different checkout flows, that's confusing and can contaminate results — randomize by account instead.)
4. **Implement assignment via the flag/experiment tool, with a *fixed* split.** Do not ramp it like a rollout. 50/50 (or whatever the design calls for) stays put for the life of the test.
5. **Wire up exposure logging at the point of assignment**, not at the point of a downstream action. Log "assigned to variant B" the moment the evaluation happens, independent of whether the user goes on to convert, error out, or bounce.
6. **Let it run for the pre-declared duration or sample size.** Do not peek-and-stop the moment it looks significant — early stopping on a moving p-value inflates false positive rates. If you need to peek for operational safety (error rates, crashes), that's a kill-switch concern, not a "check if we won yet" concern — keep those two review cadences separate.
7. **Analyze using intent-to-treat as the primary lens.** Report per-protocol as a secondary, clearly labeled, sanity-check number if useful.
8. **Ship the decision, then delete the flag.** Winner becomes the only path; loser code gets removed. An experiment flag that "we might revisit" six months from now is flag debt with extra steps (see Lesson 9).

## Produce the artifact

Write a one-page **experiment registration** before touching code. This is the artifact that keeps you honest — it exists specifically so you can't rewrite the story after seeing the results.

```markdown
# Experiment: <name>

**Hypothesis:** We believe <change> will move <metric> because <reasoning>.

**Randomization unit:** <user | account | session | region>
**Split:** <e.g. 50/50 control/treatment>
**Primary metric:** <single metric, defined precisely — e.g. "checkout completion
  rate: completed_checkout events / assignment events, per assigned user">
**Guardrail metrics:** <things that must not get worse — e.g. error rate, latency>
**Minimum detectable effect / significance threshold:** <e.g. 3pp at p<0.05>
**Planned duration / sample size:** <e.g. 2 weeks or 20,000 assigned users, whichever later>
**Exposure logging:** <where it's recorded, what event, what fields>
**Analysis method:** Intent-to-treat, primary. Per-protocol secondary (labeled).
**Owner:** <name>
**Decision date:** <when we commit to reading results and shipping/killing>
```

Keep it to a page. The point isn't ceremony — it's that every field on this page is a decision you'd otherwise be tempted to make retroactively once you've seen which story the data supports.

## Pitfalls

- **Treating the rollout percentage as the experiment.** A ramping flag with no fixed split, no exposure log, and no pre-set metric is not an A/B test, no matter how confidently the results get presented in a slide.
- **Measuring per-protocol and calling it the headline number.** Silently dropping people who didn't complete the treatment path biases the result. Default to intent-to-treat.
- **Peeking and stopping early.** Checking the dashboard daily and stopping "because it's significant now" without a pre-declared sequential-testing correction inflates your false-positive rate — you're much more likely to ship a fluke.
- **Metric-shopping after the fact.** If the primary metric didn't move, reaching for a secondary metric that did and reporting *that* as the win is HARKing. Report the primary metric's actual result; secondary metrics are context, not a way to overturn a loss.
- **Wrong randomization unit causing contamination.** Randomizing by session when the effect operates at the account level (e.g., shared team data, shared cache) lets treatment and control bleed into each other, biasing the estimate toward "no effect" (this is sometimes called dilution or interference bias).
- **Reusing an experiment's flag as a permanent entitlement.** The variant that wins should become the *only* code path — not a flag that's "on for everyone" forever. A permanently-on experiment flag is exactly the flag debt pattern described in Lesson 9: harmless-seeming, permanently in your codebase, no owner, no expiry.
- **No exposure log at all, relying on the flag evaluation as the record.** Flag evaluation events are often sampled, rotated, or not retained long enough for a multi-week analysis. If the experiment result depends on log retention nobody configured on purpose, that's a landmine.

## Terms used

- **Random assignment** — putting users into control/treatment groups via a process uncorrelated with the outcome, so any measured difference is attributable to the treatment, not to who ended up in which group.
- **Sticky assignment** — the same unit (user, account, session) gets the same variant on every subsequent evaluation for the life of the experiment.
- **Exposure logging** — a durable record of "this unit was assigned to this variant at this time," captured at assignment, independent of downstream behavior.
- **Intent-to-treat (ITT)** — analyzing every assigned unit according to its assignment, regardless of whether it actually experienced the full treatment; the standard, bias-resistant default.
- **Per-protocol analysis** — analyzing only units that experienced the treatment as designed; useful as a secondary lens, biased if used as the primary result.
- **Guardrail metric** — a metric you're not trying to improve but must not regress (e.g., error rate, page load time) while the primary metric is being tested.
- **Minimum detectable effect (MDE)** — the smallest change in the metric the test is designed (via sample size/duration) to reliably detect.
- **HARKing (Hypothesizing After Results are Known)** — presenting a post-hoc finding as if it were the pre-declared hypothesis; a major source of false "wins."
- **Peeking / early stopping** — checking results before the planned end and stopping once they look favorable, without statistical correction; inflates false positives.
- **Contamination / interference** — when treatment and control units influence each other (shared account, shared session, shared cache), biasing the estimated effect.

## Going deeper

- The randomization-unit decision (user vs. account vs. session vs. cluster) is the same kind of judgment call as picking a targeting attribute in Lesson 5 — it depends on where the effect you're testing actually "lives."
- Once a winner ships, the entitlement/rollout distinction from Lessons 6-7 takes over: the winning variant becomes either a permanent product decision (no flag needed) or, if it should differ by plan, an entitlement — not a lingering experiment flag.
- Statistical topics this lesson deliberately stayed qualitative on — sample size calculation, sequential testing corrections, variance reduction (CUPED and similar) — are a deep field on their own; if you're running experiments at real volume, loop in someone with a stats/data-science background rather than eyeballing p-values.

## Check yourself

1. Your team has a flag ramping a new feature from 10% to 100% over two weeks, and the PM wants to report "the new feature improved conversion by 2%" using data from that ramp. What's wrong with that claim?
2. Why does exposure logging need to happen at assignment time rather than at the moment a user completes some downstream action?
3. In a checkout redesign test, 15% of users assigned to the new flow hit a bug and fell back to the old flow. Which analysis approach — intent-to-treat or per-protocol — should be the headline number, and why?
4. What's the difference between checking guardrail metrics daily during an experiment and "peeking" at the primary metric to decide whether to stop early?
5. A test randomizes by session, but the feature affects data shared across a whole account (multiple sessions/teammates see the same account state). What failure mode does this risk, and what should have been the randomization unit instead?

<details><summary>Answers</summary>

1. The population isn't fixed and comparable — the ramp is a growing subset (self-selected by rollout timing, not a stable random split), there's likely no exposure log distinct from the rollout, and there was almost certainly no pre-declared metric/threshold before the ramp started. Any "2%" is a coincidence dressed as a finding, not a validated result.
2. Because the goal is to measure the effect of *being assigned* to a variant (intent-to-treat), including anyone who dropped off, errored out, or didn't complete the flow. If you only log completions, you've silently switched to a biased per-protocol population and lost the record of who was actually assigned.
3. Intent-to-treat — count all users assigned to the new flow, including the 15% who fell back, as "treatment." Per-protocol (only the 85% who completed it) drops exactly the users most likely to have had a bad experience, biasing the result in favor of the new flow.
4. Guardrail checks are a safety review — if error rates spike, you can act (even pause) without touching the experiment's statistical validity, similar to a kill switch. Peeking at the primary metric and stopping once it looks significant is different: it invalidates the significance threshold you pre-declared, because you're now optimizing "stop the moment luck favors us" rather than running the fixed test you designed.
5. This risks contamination/interference — teammates on the same account may see different variants, and since account state is shared, the treatment can leak into what control-group teammates experience, biasing the effect toward zero (dilution). The randomization unit should have been the account, not the session.

</details>

## TL;DR

- A flag gives you random-ish, sticky assignment. An experiment needs assignment *plus* exposure logging *plus* a metric and decision rule fixed in advance — three pieces, not one.
- Rollout percentage ≠ experiment split: rollouts ramp toward 100% and are a safety lever; experiments hold a fixed split until the analysis window closes.
- Exposure logging happens at assignment time, independent of downstream behavior — it's the record of who was *actually shown* each variant.
- Default to intent-to-treat (analyze by assignment, not by completion) — per-protocol analysis silently biases results by dropping the people who had trouble with the new path.
- Decide the metric, threshold, and duration before you look at data. Metric-shopping after the fact (HARKing) and peeking-then-stopping both inflate false "wins."
- Pick the randomization unit to match where the effect lives (user/session/account/region) — mismatches cause contamination that biases results toward "no effect."
- When the test concludes, ship the winner as the only path and delete the flag — a permanently-on experiment flag is just flag debt with a p-value attached.
