
# Tracking Versions and Detecting Drift
> A score with no version attached to it is a rumor — record every run against the exact prompt and model that produced it, then diff new models per-slice before you swap, because averages hide the regressions that break real users.

**Tier:** 9/10 - Expert — Versions & Drift | **Lesson handle:** `version-tracking-and-drift`

## Intuition

You've built the harness (Lesson 2), curated the golden set (Lesson 3), stress-tested it with adversarial cases (Lesson 4), picked deterministic and judge-based metrics (Lessons 5-6), split offline from online evaluation (Lesson 7), and wired a regression gate into CI (Lesson 8). At this point a reasonable person assumes the hard part is done: you have a number, the number is checked on every PR, ship it.

That belief survives exactly until the day someone says "let's try the new model" or "let's tighten the system prompt" — and you realize your eval history is a pile of screenshots, Slack messages, and half-remembered "I think that one scored around 90%." You cannot answer the question that actually matters in that moment: *compared to what, exactly, and where did it get worse?*

Two failures compound here. The first is **no version record** — scores exist for a moment, then evaporate, so you can never reconstruct "what did prompt v12 score on the golden set, and was that before or after we added the refund-policy examples?" The second, subtler failure is **averages hide regressions**. A new model can raise your overall score from 91% to 93% while quietly cratering performance on one customer segment, one language, one input length bucket — and the aggregate number will applaud you for it. You will not find out until support tickets do.

Tracking versions and diffing per slice is the discipline that turns "the eval score went up" into an actual, defensible, falsifiable claim about behavior.

## What's actually happening

Two distinct disciplines get bundled under "track your evals," and conflating them is the single most common mistake at this rung.

**1. Version tracking** is bookkeeping. Every eval run is the output of a *system* — not just a model, but a specific prompt template, a specific model + version string, specific decoding parameters (temperature, top_p, max_tokens), and a specific version of the golden set itself. Change any one of those four things and you have produced a different system, even if you kept calling it "the same feature." If you don't record all four alongside every score, you cannot later answer "did that jump come from the new prompt or the new model?" — the two changes get smeared together and neither one is attributable.

This is the same discipline as build reproducibility in traditional software: a compiled binary is meaningless without knowing the compiler version, the flags, and the source commit. An eval score is meaningless without knowing the prompt hash, the model ID, the decoding params, and the dataset version.

**2. Drift and regression detection** is the analysis you run *on top of* that recorded history, specifically when you're about to change one of those four variables — most commonly, swapping the underlying model. The instinct is to run the new model on the golden set, look at the overall pass rate, and if it's flat-or-better, ship it. This is where averages betray you.

Consider a support-ticket classifier eval with 500 examples: 300 in English, 150 in Spanish, 50 that are sarcastic or ambiguous. Model A scores 90% overall. You swap to Model B — cheaper, faster per the vendor's claims. Model B scores 91% overall. Ship, right?

Except Model B got there by going from 92% to 97% on the easy English majority, while dropping from 85% to 68% on the Spanish slice and from 70% to 60% on the sarcastic slice. The overall number improved because the big, easy bucket dominates the average — the minority segments that were already your weak spots got worse, and nothing in the aggregate score told you. Those are exactly the users who churn quietly instead of filing a bug report you'd see.

**Slicing** means you deliberately partition your golden and adversarial sets into meaningful subgroups — by input language, input length, category of task, customer tier, known-hard-case tags, whatever axes matter to your product — and you compute the score *per slice*, not just overall. Then a model swap decision requires every slice to clear its own bar, not just the blended average.

**Drift** is the same idea applied over time instead of across models: your prompt and dataset stay fixed, but the *model provider* silently updates weights behind a version string, or your production input distribution shifts (new customer segment, new feature surface generating novel inputs), and your scores move without any change on your side. This is why version tracking has to be continuous, not just a one-time snapshot at swap decisions — you need a timeline to notice "score on the `refund_edge_cases` slice started sliding three weeks ago" before it becomes a fire.

The mental model: version tracking is the *ledger*, slicing is the *lens*, and drift detection is *reading the ledger through that lens over time*. Skip the ledger and you have no history to read. Skip the lens and you read history in a blur that averages away exactly the signal you need.

```mermaid
flowchart TD
    A[New candidate: model swap,\nprompt edit, or param change] --> B[Run full eval suite\nagainst golden + adversarial sets]
    B --> C[Record run: prompt hash,\nmodel id + version,\nparams, dataset version, scores]
    C --> D{Compute score per slice,\nnot just overall}
    D --> E[Diff each slice vs.\ncurrent production baseline]
    E --> F{Any slice regresses\nbeyond threshold?}
    F -- yes --> G[Block swap.\nInvestigate failing slice\nwith human review]
    F -- no --> H[Overall + all slices\nflat or improved]
    H --> I[Promote as new baseline.\nAppend to version history]
    G --> C
```
**Caption: a model or prompt swap only ships once every slice — not just the average — clears its own bar against the recorded baseline.**

## The workflow (copy this)

1. **Define your version tuple.** For every eval run, decide the fields that make up "what system produced this score." At minimum: prompt template ID or hash, model name + version string (not just "gpt" or "claude" — the exact dated/numbered version), decoding parameters (temperature, top_p, max_tokens, any tool/function schemas in play), and golden-set version (hash or tag of the dataset itself, since adding adversarial cases changes what "100%" means).

2. **Store every run as an immutable record**, not just the latest score. A row per run: timestamp, the version tuple from step 1, overall score, and per-slice scores. Append-only — never overwrite a past run's row when you re-run, because you want the timeline. A flat file (CSV/JSONL) or a lightweight table works; the format matters far less than the discipline of never letting a run vanish.

3. **Define your slices before you need them**, not after a regression surprises you. Pull the axes from what you already know matters: input language, input length buckets, task subtype, customer segment, and — critically — a slice made entirely of your permanent regression cases from Lesson 4 (past fixed bugs). Tag every golden-set example with its slice membership(s); an example can belong to more than one slice.

4. **Pick a baseline** — normally "whatever is running in production right now." Every new candidate (new model, new prompt, new params) gets diffed against this baseline, not against some historical best-ever score, because the question you're answering is "is this safe to ship in place of what users have today."

5. **Run the candidate through the full suite and compute per-slice deltas.** For each slice: candidate score minus baseline score. Flag any slice whose delta crosses a regression threshold (Lesson 8's non-determinism-tolerant thresholds apply per slice too — a single flaky-metric run on a 20-example slice can look like a swing that isn't real; repeat runs or use confidence intervals on small slices).

6. **Require every slice to clear the bar, not the average.** A swap decision rule of "overall must not drop, and no individual slice may drop more than X points" is the whole point of this lesson. Decide X per slice if some slices are more product-critical than others (e.g., the permanent-regression slice might tolerate zero drop at all).

7. **When a slice fails, route to human review before either blocking or overriding.** A slice regression is a hypothesis, not a verdict — read the actual transcripts of the failing examples. Sometimes it's a real capability loss; sometimes it's a judge-model quirk (Lesson 6) or a golden-set label that was wrong all along. Human review resolves which.

8. **On a shipped swap, snapshot the new baseline** — write the new version tuple's per-slice scores as the reference point for the *next* comparison. The baseline is a moving target that only moves on a deliberate, reviewed decision, never automatically.

9. **Watch the timeline for drift even with no swap.** Periodically (weekly, or triggered by online-eval sampling from Lesson 7) re-run the frozen suite against the currently-deployed version and compare to its own history. A silent score slide on a fixed prompt+model combination means either the provider changed something upstream or your production input distribution has shifted — both are worth knowing before a support queue tells you.

## Produce the artifact

Two lightweight artifacts, deliberately simple — this is bookkeeping infrastructure, not a dashboard product.

**A: the run ledger** (append-only, one row per eval run):

```jsonl
{"run_id":"r-2026-07-01-a","timestamp":"2026-07-01T14:02:00Z","prompt_id":"support-classify-v12","prompt_hash":"a1f9c3","model":"claude-sonnet-4-5-20250929","params":{"temperature":0,"max_tokens":200},"dataset_version":"golden-v7","overall_score":0.91,"slices":{"lang_en":0.94,"lang_es":0.85,"length_long":0.88,"sarcastic":0.70,"permanent_regressions":1.00}}
{"run_id":"r-2026-07-08-b","timestamp":"2026-07-08T09:15:00Z","prompt_id":"support-classify-v12","prompt_hash":"a1f9c3","model":"candidate-model-x-2026-06","params":{"temperature":0,"max_tokens":200},"dataset_version":"golden-v7","overall_score":0.93,"slices":{"lang_en":0.97,"lang_es":0.68,"length_long":0.90,"sarcastic":0.60,"permanent_regressions":0.98}}
```

**B: the swap-decision diff table**, generated from the two rows above by comparing candidate to baseline per slice:

| Slice | Baseline (r-2026-07-01-a) | Candidate (r-2026-07-08-b) | Delta | Verdict |
|---|---|---|---|---|
| Overall | 0.91 | 0.93 | +0.02 | looks fine in isolation |
| lang_en | 0.94 | 0.97 | +0.03 | pass |
| lang_es | 0.85 | 0.68 | **-0.17** | FAIL — blocks swap |
| length_long | 0.88 | 0.90 | +0.02 | pass |
| sarcastic | 0.70 | 0.60 | **-0.10** | FAIL — blocks swap |
| permanent_regressions | 1.00 | 0.98 | -0.02 | investigate (zero-tolerance slice) |

This table is the actual deliverable of this lesson: the moment where "overall went up" and "ship this model" get decoupled. Build it as a script that reads two ledger rows (or a ledger row vs. a stored baseline) and emits this table — that script is the artifact you keep and re-run on every candidate change, not a one-off spreadsheet.

## Pitfalls

> **Common misconception:** "The model version string changed, so obviously I need to re-eval — but if the vendor didn't announce a change, my scores should be identical on a fixed prompt." Providers update weights behind stable-looking version strings, silently deprecate old snapshots, or change default sampling behavior. A fixed prompt against a nominally "same" model is not a fixed system. Track the *observed* score over time regardless of whether you believe the model changed — the ledger is your source of truth, not the changelog you were promised.

- **Overwriting instead of appending.** The single most damaging habit is re-running an eval and replacing yesterday's number with today's. You lose the ability to answer "when did this start drifting" — the exact question drift detection exists to answer. Append-only, always.

- **Diffing against "best ever" instead of "currently in production."** Comparing a candidate to your all-time-high score sets an unrealistically strict bar and tells you nothing about whether swapping is *safe* — it tells you whether the candidate is the best you've ever seen, a different and less useful question.

- **Slicing after the regression, not before.** If you only discover you need a Spanish-language slice after Spanish-speaking users complain, you've already shipped the regression. Slice definitions belong in the golden-set design (Lesson 3) from the start, driven by known product-critical segments — not retrofitted as post-mortems.

- **Small-slice noise mistaken for real regression (or vice versa).** A slice with 15 examples can swing ±10 points from a couple of borderline judge calls with zero real capability change. Either use enough examples per slice to make the delta meaningful, or attach confidence intervals / repeat-run averaging (Lesson 8) to slice scores before treating a delta as signal.

- **Forgetting decoding parameters are part of the version tuple.** Teams meticulously track prompt and model but silently bump `max_tokens` or temperature during "cleanup" and then can't explain a score shift. If it can change model output, it belongs in the recorded version tuple.

- **Treating dataset version drift as model drift.** If you add ten new adversarial cases to the golden set between two runs, of course the score moves — that's not the model getting better or worse, it's the yardstick changing. Always record `dataset_version` and never compare scores across two different dataset versions without accounting for that.

- **No zero-tolerance slice for known-fixed bugs.** The permanent regression cases from Lesson 4 exist specifically so a slice with an even tiny drop is an automatic stop — if you blend those into the general average, a single reopened old bug gets diluted into invisibility by 400 unrelated passing examples.

- **Analysis paralysis with too many slices.** The opposite failure: slicing by every conceivable axis (language × length × category × time-of-day × customer tier) until you have 200 slices with 3 examples each and no slice has enough statistical weight to mean anything. Slice by the handful of axes that map to real product harm, not by everything you can imagine.

## Terms used

- **Version tuple** — the combination of prompt template, model + version string, decoding parameters, and dataset version that together determine an eval run's output; the unit that must be recorded, not just the score.
- **Run ledger** — an append-only record of every eval run and its full version tuple plus scores, forming the history needed to detect drift over time.
- **Baseline** — the version currently running in production (or the last approved candidate), against which new candidates are diffed before a swap decision.
- **Slice** — a named subset of the eval dataset (by language, length, category, customer segment, or known-bug regression) scored independently so aggregate averages can't mask localized regressions.
- **Drift** — an unexplained change in eval scores over time on a nominally fixed prompt/model/dataset combination, typically caused by silent provider-side model updates or shifts in production input distribution.
- **Swap decision** — the deliberate, reviewed act of promoting a candidate version tuple to be the new baseline, gated on every slice (not just the overall average) meeting its threshold.
- **Permanent regression slice** — the slice built from every previously-fixed bug (Lesson 4), typically held to zero-tolerance since any drop means a known bug has silently returned.

## Going deeper

- Compare this lesson's per-slice diffing to how traditional ML teams handle "model cards" and subgroup evaluation for fairness audits — the underlying discipline (don't trust an aggregate metric across a population with meaningfully different subgroups) predates LLM evals by years and is worth reading in that older context.
- Read up on the statistics of small-sample proportion comparisons (e.g., how confidence intervals on a binomial pass rate widen sharply below a few dozen examples) before trusting a slice delta computed on a thin subgroup.
- If your provider publishes model changelogs or deprecation notices, subscribe to them — they won't catch every silent shift, but they're a free early signal to correlate against your own ledger's drift.
- Explore how release-engineering practices like canary deployments and shadow traffic (routing a fraction of live requests to a candidate model without acting on its output) complement offline slice-diffing — this ties directly to the offline/online split from Lesson 7, applied specifically to the swap-decision moment.

## Check yourself

1. Why is comparing a candidate model's overall eval score to the production baseline's overall score insufficient for a safe swap decision?
2. What four things make up a "version tuple," and why does leaving out decoding parameters specifically cause confusion later?
3. Your ledger shows a fixed prompt and model combination sliding downward over three weekly runs with no code changes on your side. Name two distinct root causes this could indicate.
4. Why should the permanent-regression slice (from fixed bugs) typically get a zero-tolerance threshold instead of the same threshold as other slices?
5. A slice has only 12 examples and its score just dropped 15 points between two runs. What should you do before concluding the candidate model regressed on that slice?

<details><summary>Answers</summary>

1. Because a blended average can rise even while specific subgroups (a language, a task category, a customer segment) regress sharply — the majority, easy-case slice can mathematically dominate and mask a real, product-harming regression in a minority slice.
2. Prompt template, model + version string, decoding parameters, and dataset version. Leaving out decoding params means a silent `temperature` or `max_tokens` change during "cleanup" can shift scores in ways that look like a mysterious model or prompt effect, because that variable was never recorded as part of what changed.
3. (a) The model provider silently updated weights behind a stable-looking version string; (b) the production input distribution has shifted (new user segment, new feature generating novel inputs) even though the eval's frozen dataset hasn't changed, or the online-sampled portion of your evaluation reflects that shift while the offline dataset stays fixed.
4. Because those cases represent bugs that were already found, fixed, and shipped once — any regression there means a known failure mode has silently returned, which is a categorically different (and more embarrassing) event than never having caught a new edge case, so it merits zero tolerance rather than blending into a general threshold.
5. Treat the delta as noise until validated — either re-run for repeat-trial averaging, compute a confidence interval given the small sample size, or manually read the failing transcripts to see whether it's a real capability loss versus a couple of borderline judge calls; 12 examples is too thin to trust a raw point delta on its own.

</details>

## TL;DR

- An eval score without its version tuple (prompt, model+version, decoding params, dataset version) attached is unreconstructable — record all four on every run.
- Store runs append-only in a ledger; never overwrite a past score, or you lose the history drift detection depends on.
- Define slices (language, length, category, customer segment, and a zero-tolerance permanent-regression slice) before you need them, not after a regression surprises you.
- Diff every model/prompt swap candidate against the current production baseline, per slice — an improved overall average can hide a serious regression in one subgroup.
- A swap ships only when every slice clears its threshold, not just the blended average.
- Route failing slices to human review before blocking or overriding — a slice regression is a hypothesis (real capability loss, judge quirk, or bad label) until a human reads the transcripts.
- Watch the ledger's timeline even with no swap in progress — silent provider-side model updates or shifting production input distributions cause drift on a nominally unchanged system.
- Small slices produce noisy deltas; don't trust a point-swing on a dozen examples without repeat runs or confidence intervals.
- Snapshot a new baseline only on a deliberate, reviewed swap decision — it never moves automatically.
