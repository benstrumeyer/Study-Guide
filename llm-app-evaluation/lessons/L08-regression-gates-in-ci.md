# Regression Gates in CI
> Wire your offline eval suite into CI so a score drop fails the build, using thresholds and repeats that tolerate non-determinism and a bounded cost budget.

**Tier:** 8/10 - Advanced | **Lesson handle:** `regression-gates-in-ci`

## Intuition

You already have an eval harness (Lesson 2), a golden set (Lesson 3), adversarial cases (Lesson 4), and a mix of deterministic and LLM-as-judge scorers (Lessons 5-6). Right now, someone has to remember to run it. They run it before a big prompt change, maybe. They forget before a small one — "it's just a tweak to the system prompt, what could go wrong." Three weeks later a user reports the bot stopped citing sources, and nobody knows which of the eleven commits since the last manual eval run broke it.

A regression gate turns "someone should run the evals" into "the evals ran, and here is the number." It is the same move as a unit test suite in CI: you stop trusting memory and discipline, and let the pipeline enforce the check on every change, automatically, before the change reaches anyone who matters.

The twist that makes this harder than a normal CI test suite is that LLM outputs are not deterministic and evals are not free. A flaky unit test is a bug to fix. A flaky eval score is often just... sampling noise from the model, or a judge model that scores the same output 85 one run and 79 the next. If you gate on "score must exactly match last commit," you will page someone at 2am for nothing, they will add `--no-verify`, and your gate is now decorative. The engineering problem in this lesson is: how do you build a gate that reliably fails on real regressions and reliably passes on noise, without spending a fortune re-running the whole suite five times on every commit.

## What's actually happening

A regression gate has four moving parts, and conflating them is where most home-grown setups go wrong.

**1. The suite that runs.** This is your offline eval harness (Lesson 2) pointed at your golden set plus adversarial/edge cases (Lessons 3-4), scored by whatever mix of deterministic and LLM-judge metrics you've built (Lessons 5-6). In CI you almost never run your *entire* production-scale eval corpus — you run a curated subset chosen for speed and signal. More on sizing below.

**2. The baseline.** A stored score (or set of per-metric, per-slice scores) that the new run is compared against. The baseline isn't "yesterday" — it's "the last commit that merged to main," or a manually pinned reference point. Without a persisted baseline, you have nothing to diff against, and "regression" becomes an opinion.

**3. The threshold and repeat policy.** This is the part that absorbs non-determinism. A single run's score is a noisy sample of an underlying distribution, not a fact. You need to decide: how many times do we sample the same eval case, and how far below baseline counts as a real drop versus expected wobble.

**4. The gate action.** What CI actually does with the comparison — fail the build, block the merge, post a warning, or (for genuinely flaky slices) just log it. Not every metric deserves the same enforcement strength.

The reason naive implementations fail is that they collapse steps 3 and 4: they run the suite once, compare the single score to a single baseline number, and fail on any decrease. That's a coin flip away from blocking every PR for reasons that have nothing to do with code quality.

### Where the non-determinism actually comes from

Before you can build a threshold policy, you need to know what you're absorbing noise from, because the sources compound:

- **Model sampling.** Even at low temperature, most hosted LLMs are not bit-for-bit deterministic across calls — different data-center hardware, batching effects, and provider-side changes all introduce variance you don't control. Temperature 0 reduces this but does not guarantee two identical calls return identical text.
- **LLM-as-judge scoring.** The judge is itself a model call, so it inherits the same variance, and — as covered in Lesson 6 — is also sensitive to formatting and framing quirks that can shift a borderline score by a point or two run to run.
- **Golden set drift.** If your golden set is a live sample of production traffic (Lesson 3) and you refresh it, the set itself changed, not just the model. Comparing new-set-score to old-set-score is comparing two different tests, not one test run twice — this is a false regression source people frequently misdiagnose as a real one.

The gate's job is to stay sensitive to real regressions while shrugging off the first two, and to be structurally isolated from the third (freeze the CI eval set's content between comparisons; version it deliberately, not accidentally).

### Sizing the suite for CI economics

Your full golden + adversarial corpus might be hundreds or thousands of cases. Running all of them, several times each, on every commit, with an LLM judge in the loop, is a real dollar cost and a real wall-clock cost. Nobody will tolerate a 40-minute PR check, and finance will ask questions about the API bill.

The practical answer is a tiered suite:

- **Smoke tier (every commit / every push).** A small, fast, cheap slice — the highest-value 20-50 cases, weighted toward known-fragile categories and cases from Lesson 4's "permanent regression cases from fixed bugs." Mostly deterministic scorers where possible; minimize judge calls. Runs in a couple minutes.
- **Full offline tier (every PR into main, or nightly).** The complete golden + adversarial set with the full metric mix, including LLM-as-judge. Runs less often because it costs more, but still fast enough that a human waits for it before merging.
- **Extended tier (scheduled, not commit-gated).** Larger sampling, more repeats per case for tighter confidence intervals, maybe a broader adversarial sweep. This one doesn't block anyone; it's a trend line, feeding Lesson 9's version tracking.

This mirrors the classic unit/integration/e2e test pyramid — cheap-and-frequent at the base, expensive-and-rare at the top — applied to eval cost instead of test runtime.

| Tier | Trigger | Case count | Repeats | Blocks merge? | Primary purpose |
|---|---|---|---|---|---|
| Smoke | Every push | Small (highest-value subset) | 1 | Yes, fast fail | Catch obvious breaks before anyone waits on them |
| Full offline | PR into main (or nightly) | Full golden + adversarial set | 1 default, 3-5 on borderline cases | Yes | Real regression gate of record |
| Extended | Scheduled, off commit path | Larger sample, more repeats | Higher, for tight confidence intervals | No | Trend line feeding version/drift tracking (Lesson 9) |

> **Common misconception:** "We ran the eval suite once and the score is 2 points lower, so this PR caused a regression." A single run is one draw from a noisy distribution. Without a repeat count and a defined threshold, a 2-point difference is indistinguishable from normal judge or sampling variance. The fix isn't "eyeball whether 2 points feels like a lot" — it's repeating the run enough times to know what normal variance looks like for that specific metric on that specific slice, *before* you use it to gate anything.

### Repeats and thresholds, concretely

The standard fix for single-sample noise is: run each case (or a sample of cases) N times, and gate on an aggregate rather than one draw.

- **Per-case repeats.** For your smoke tier, N=1 is often fine because you're checking "does this still basically work," not measuring precision. For the full offline tier — especially cases scored by an LLM judge — repeating flagged or borderline cases 3-5 times and taking a median or majority vote meaningfully reduces false alarms, at the cost of 3-5x the calls for those cases only. You don't need to repeat every case in the suite uniformly; repeat the ones near the pass/fail boundary, since cases that score consistently high or low aren't where noise changes the verdict.
- **Threshold, not equality.** Never gate on "score must not decrease." Gate on "aggregate score must not drop by more than X points/percent from baseline," where X is set above the observed noise band for that metric. You establish the noise band empirically: run the *same* code against the *same* eval set multiple times with nothing changed, and see how much the score naturally moves. That range becomes your floor for "this is a real drop."
- **Per-metric, per-slice thresholds, not one global number.** A single blended score hides regressions the same way an average hides outliers (this becomes central in Lesson 9). A gate that only checks "overall score >= threshold" will happily pass a build that tanked accuracy on the adversarial-injection slice as long as easy cases picked up the slack. Gate each metric on each meaningful slice (golden set / adversarial / edge cases) separately, or at minimum gate the categories you know are safety- or trust-critical separately from the aggregate.
- **Absolute floors in addition to deltas.** A delta-only gate ("no more than 3 points below baseline") lets a metric erode gradually, one small tolerated drop at a time, until it's mediocre — this is the ratchet problem. Pair every delta threshold with an absolute floor ("and also never below 85%, period") so slow erosion still eventually trips the gate.

### The gate decision, end to end

```mermaid
flowchart TD
    A[Commit pushed] --> B[Run smoke tier]
    B -->|fails floor| C[Block push / fast fail]
    B -->|passes| D[PR opened to main]
    D --> E[Run full tier: golden + adversarial]
    E --> F{Any case near\npass/fail boundary?}
    F -->|yes| G[Repeat N times, take median]
    F -->|no| H[Use single score]
    G --> I{Per-metric, per-slice check}
    H --> I
    I -->|below absolute floor| C
    I -->|drop exceeds delta threshold| C
    I -->|within noise band| J[Pass: merge allowed]
    J --> K[Update baseline\nper metric/slice]
```
**A regression is only real once it clears the noise band on a repeated, per-slice check — not on a single run's dip.**

### Cost budget as a first-class constraint

Every repeat, every judge call, every additional case is a line item. Treat the eval budget the way you'd treat a latency budget: pick a number ("CI eval spend must stay under $X/day" or "under Y minutes per PR") and design the tiered suite to fit inside it, rather than adding cases and repeats until someone notices the invoice. Concretely this means: prefer deterministic scorers over judge calls wherever they give equivalent signal (Lesson 5), cache and reuse judge scores for unchanged inputs rather than re-scoring identical golden-set outputs from a cached model response, and reserve repeats for the borderline/high-stakes slices instead of applying them uniformly.

## The workflow (copy this)

```
1. Split your eval corpus into tiers: smoke (small, cheap, every commit)
   and full (complete golden + adversarial set, every PR).
2. Wire the smoke tier into CI on every push — fast fail for obvious breaks.
3. Wire the full tier into CI on PR-to-main (or nightly if too slow/costly).
4. Persist a baseline: store the last-known-good score(s), broken out by
   metric and by slice, keyed to the commit/model/prompt version that
   produced them.
5. Establish the noise band per metric: rerun the unchanged suite several
   times, record the natural score spread, before trusting any threshold.
6. Define thresholds above that noise band: a delta from baseline AND an
   absolute floor, set per metric per slice — not one global number.
7. For borderline or judge-scored cases, repeat N times and aggregate
   (median/majority) before comparing to threshold — don't gate on a
   single draw.
8. Make the gate action explicit: which failures block merge outright,
   which post a warning for human review, which are informational only.
9. On every full-tier run that passes, write the new scores as the new
   baseline (or hold the baseline until a human approves the new number —
   your call, but decide it explicitly).
10. Monitor gate outcomes over time: false-positive (noise) rate and
    false-negative (missed regression) rate. Retune thresholds and
    repeat counts as you learn where the noise actually lives.
```

## Produce the artifact

Sketch your own regression-gate config for a feature you're actually building (or your current project). Fill in real numbers where you can estimate them, and mark anything you're guessing at as "TBD — measure":

```yaml
# regression-gate.yaml (sketch — not a literal tool config, adapt to your stack)
suite:
  smoke_tier:
    cases: 30           # your fastest, highest-signal subset
    trigger: every_push
    repeats: 1
    max_runtime_minutes: 3
  full_tier:
    cases: all_golden_and_adversarial
    trigger: pr_to_main
    repeats_default: 1
    repeats_borderline: 5   # only for cases within noise band of threshold

baseline:
  source: last_merged_commit_on_main
  storage: TBD — where will you persist this (repo file, DB, dashboard)?

thresholds:
  - metric: exact_match_rate
    slice: golden_set
    delta_max_drop: 2%      # set from measured noise band, not a guess
    absolute_floor: 90%
  - metric: judge_rubric_score
    slice: adversarial_injection
    delta_max_drop: 3 points
    absolute_floor: 4.0 / 5.0
    repeats: 5
    aggregate: median

gate_action:
  golden_set_below_floor: block_merge
  adversarial_below_floor: block_merge
  edge_case_regression: warn_and_require_human_review

cost_budget:
  max_spend_per_pr: TBD
  max_ci_minutes_per_pr: TBD
```

Then write two or three sentences on the hardest judgment call in your sketch — usually it's "which slice gets an absolute floor vs. just a delta" or "how many repeats can we actually afford." Naming the tradeoff explicitly is the point of this exercise, not the YAML syntax.

## Pitfalls

- **Gating on a single run.** No repeats, no noise band, no threshold — just "did the score go down." This produces a gate people learn to ignore or bypass within a month.
- **One global blended score.** Hides a real regression in a high-stakes slice (like prompt-injection resistance) behind gains in easy cases. Gate per metric per slice, not just the aggregate.
- **Delta-only thresholds with no absolute floor.** Lets quality erode gradually through a series of individually-tolerated small drops — the ratchet problem. Always pair a delta check with a floor.
- **Baseline that silently moves without review.** If every passing run auto-becomes the new baseline with no visibility, a gradual regression can "reset" the baseline downward each time, and the gate never catches it because it's always comparing to the (already degraded) last run. Either require explicit approval to update baseline, or keep a separate long-horizon reference point that doesn't move as easily (ties into Lesson 9).
- **Confusing golden-set refresh with model regression.** If you update your golden set's contents and the score changes, that's not the same signal as the model or prompt regressing. Version your CI eval set deliberately and diff scores only against runs on the *same* set version.
- **Ignoring cost until the bill arrives.** Repeats and judge calls multiply fast. Set the cost budget before you tune thresholds, not after finance flags the invoice.
- **Treating CI eval failures as untriaged noise by default.** If the team's habit becomes "the eval gate is flaky, just rerun it," you've silently downgraded a regression gate to a coin flip. Track the false-positive rate; if it's high, that's a signal to fix the noise band or thresholds, not to normalize ignoring failures.
- **No fast tier at all.** Running the full expensive suite on every single push either makes CI unbearably slow or gets disabled under deadline pressure. The smoke/full split exists specifically to keep the gate fast enough that people don't route around it.

## Terms used

- **Regression gate** — an automated check in CI that blocks a change (merge, deploy) if an eval score drops below an acceptable level, analogous to a failing test suite.
- **Baseline** — the stored reference score(s) that a new eval run is compared against, tied to a specific commit/prompt/model version.
- **Noise band** — the range of score variation observed when rerunning the same suite against unchanged code, used to set thresholds above the level of expected non-determinism.
- **Smoke tier** — a small, fast, cheap eval subset run on every commit to catch obvious breaks quickly.
- **Full tier** — the complete offline eval suite (golden set + adversarial + edge cases, full metric mix) run less frequently due to cost/time.
- **Absolute floor** — a hard minimum score threshold independent of the baseline delta, preventing gradual erosion through repeatedly-tolerated small drops.
- **Ratchet problem** — the failure mode where a series of individually-acceptable small regressions accumulate into a large one because only deltas, not floors, were checked.
- **Slice** — a meaningful subset of the eval set (e.g., adversarial cases, a specific category, a specific input type) scored and gated separately from the aggregate.

## Going deeper

- Compare this lesson's gate design to a conventional CI test-flakiness playbook (retry policies, quarantining flaky tests) — the non-determinism-handling instincts transfer, but the "flaky" signal here is sampling variance, not race conditions.
- Read up on how your CI provider (GitHub Actions, GitLab CI, etc.) supports required status checks and branch protection rules — the gate's *action* (block merge) is usually implemented at the platform level, not inside your eval script.
- Once you have a working gate, the natural next question is what happens when you deliberately want to swap models or prompt versions and compare against the frozen baseline across every slice — that's Lesson 9, Tracking Versions and Detecting Drift.
- If you're using an LLM-as-judge in the full tier, revisit Lesson 6's calibration-against-human-labels technique periodically — a judge that drifts out of calibration with human judgment will corrupt your gate's signal even if the gate mechanics are sound.

## Check yourself

1. Why is gating on "score decreased from a single run" worse than doing no automated gating at all, in terms of team behavior over time?
2. You have one blended eval score across your whole golden + adversarial set. What specific failure mode does this design miss, and how do you fix it?
3. What's the difference between a delta threshold and an absolute floor, and why do you need both?
4. Your golden set was refreshed with new production-mined examples last week, and this week's CI score is 4 points lower than last month's baseline. What's the first thing you should check before concluding this is a real regression?
5. Name two concrete ways to keep a full-tier eval run's cost down without simply running fewer cases.

<details>
<summary>Answers</summary>

1. A noisy single-run gate produces false failures unrelated to real code changes. Engineers learn the gate is unreliable and either ignore its failures, rerun until it passes, or add flags to bypass it — so you end up with the appearance of protection and none of the substance, which is arguably worse than no gate because it creates false confidence.
2. It hides regressions in a specific high-stakes slice (e.g., adversarial/injection cases) if overall performance stays flat or improves due to gains elsewhere in the set. Fix: gate per metric per slice, not just on the blended aggregate.
3. A delta threshold catches sudden drops relative to the last baseline; an absolute floor catches slow, repeated small drops that each individually pass the delta check but eventually erode quality below an acceptable level (the ratchet problem). You need both because they catch different regression shapes.
4. Check whether the eval set version changed, not just the model/prompt. A refreshed golden set is a different test than the one the baseline was scored against — compare scores only within the same eval-set version, or explicitly re-baseline after a deliberate set refresh.
5. Any two of: use deterministic scorers instead of LLM-judge calls where they give equivalent signal; cache/reuse judge scores for identical cached model outputs instead of rescoring; limit repeats to borderline/high-stakes cases instead of applying them uniformly; run the expensive full tier less often (PR-gated or nightly) instead of on every push, backed by a cheap smoke tier for fast feedback.

</details>

## TL;DR

- A regression gate automates what a manual "someone should run the evals" workflow always eventually skips.
- Use a tiered suite: cheap smoke tier on every commit, full golden+adversarial tier on PRs, extended tier scheduled separately.
- Never gate on a single run — LLM sampling and judge scoring are both noisy; measure the noise band before setting thresholds.
- Repeat borderline/judge-scored cases and aggregate (median/majority), rather than repeating everything uniformly.
- Gate per metric per slice, not just one blended score — averages hide regressions in specific categories.
- Pair delta thresholds (vs. baseline) with absolute floors to prevent gradual erosion (the ratchet problem).
- Persist and version the baseline deliberately; don't let it silently drift with every passing run.
- Distinguish "eval set changed" from "model/prompt regressed" — only compare scores within the same eval-set version.
- Treat eval cost as a real budget line: repeats and judge calls multiply fast; prefer deterministic scorers and caching where possible.
- Track the gate's own false-positive/false-negative rate over time and retune — the gate itself needs maintenance, not just the suite it runs.
