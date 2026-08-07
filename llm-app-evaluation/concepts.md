# LLM App Evaluation — Concepts Ladder

Every rung here is a real capability shift, not just new vocabulary. The order is load-bearing: you cannot design a regression gate (Rung 8) without metrics that produce a stable score (Rungs 5–6), and you cannot pick metrics without a dataset worth scoring (Rungs 3–4), and you will not bother building any of it until you have felt why eyeballing outputs fails (Rung 1). Work them in order. If a rung feels easy, the test is whether you can build it for a real feature under a real time and cost budget — not just describe it.

This guide is the deep-dive expansion of Rung 8 of [LLM & Agent Engineering](../llm-agent-engineering/_index.md). It is the measurement layer that makes prompt engineering a discipline instead of a vibe, and it plugs into general test practice — see [Testing in CI](../testing-in-ci/_index.md), [Testing Strategy](../testing-strategy/_index.md), and [Quality Assurance](../quality-assurance/_index.md). Techniques are attributed to their sources where named; this guide contains **no fabricated benchmark numbers** — every score in the examples is illustrative and labelled as such.

---

## Rung 1 — [Beginner] Why Vibes-Testing Fails

**Cluster: non-determinism, plausible failure, the illusion of "it works"**

You changed a prompt, tried it on two inputs, it looked better, you shipped. Then a third input that you never checked started returning subtly wrong answers, and you found out from a user a week later. This is the universal first lesson, and it has three roots. First, LLM output is **non-deterministic**: the same prompt can produce different outputs run to run (sampling temperature, and even at temperature 0, provider-side variation). So "it worked when I tried it" is not a reproducible claim. Second, LLM failure is **plausible**: a wrong answer is fluent, confident, and well-formatted, so it does not announce itself the way a stack trace does — you have to actually check whether it is *correct*, not whether it *looks* correct. Third, a human eyeballing outputs can hold maybe a handful of cases in mind; the space of inputs your feature actually receives is thousands. Vibes-testing is not lazy — it is genuinely useful at N=3 — it just does not scale, and it gives you no way to compare "before" and "after" a change except memory. An eval is the fix: a written-down, repeatable measurement that turns "seems fine" into a number you can defend.

**Handle:** Take one LLM feature you own. Change the prompt in a way you believe is an improvement. Now try to prove it helped without any tooling — you will find you cannot, and that gap is the whole reason this guide exists.

See [./lessons/L01-why-vibes-testing-fails.md](./lessons/L01-why-vibes-testing-fails.md).

---

## Rung 2 — [Beginner] Your First Eval Harness

**Cluster: cases, expected output, pass/fail rate**

An eval harness is nothing more exotic than a test file for model behavior: a list of inputs, each paired with an expected output or an acceptance check, run through your feature in a loop, producing a pass count and a fail count. Fifteen cases in a script will catch regressions that no amount of staring ever will, because the machine checks all fifteen every time and never gets bored or optimistic. The key mental move is separating the **case** (the input plus what "good" means for it) from the **scorer** (the code that decides pass or fail). For a classification or extraction feature, the expected output is exact and the scorer is string equality. For anything open-ended, this is where beginners get stuck: an exact-string expected answer breaks the moment the model paraphrases, and a too-loose check passes garbage. Rung 2's job is just to get *a* number on the board and to internalize that the number's job is to *move* when behavior changes — the sophistication of the scorer comes later. Run the harness before and after a change; if the pass rate does not move, your change did nothing measurable.

**Handle:** Write 15 input/expected pairs for one feature in a plain script. Run it, get "12/15 pass." Change your prompt. Run it again. Whatever the second number is, you now have something vibes-testing never gave you: a comparison.

See [./lessons/L02-your-first-eval-harness.md](./lessons/L02-your-first-eval-harness.md).

---

## Rung 3 — [Novice] Building the Golden Set

**Cluster: representative distribution, ground truth, production mining**

A **golden set** (or golden dataset) is a curated collection of inputs with trusted expected outputs — the "ground truth" — that represents what your feature actually faces in the wild. The word that matters is *representative*. A golden set assembled from cases you invented at your desk skews toward the happy path and toward inputs a developer would think of, which are not the inputs users actually send. The highest-quality source is **production logs**: real inputs your feature has already received, sampled to reflect their true distribution (common cases common, rare cases present). For each sampled input you establish ground truth — the correct answer, or acceptance criteria if there is no single correct answer — which for hard cases may require a human expert or consensus. A good golden set is also *sized* deliberately: large enough that the pass rate is a stable signal rather than noise, small enough that you can afford to run it often and inspect failures by hand. This is the same instinct as sampling a representative test population in any measurement discipline; the LLM twist is that establishing ground truth is itself labor, so you grow the set intentionally rather than dumping everything in.

**Handle:** Pull 30 real inputs from your feature's logs (or reconstruct them). For each, write the correct output or the acceptance criteria. Notice how many real inputs look nothing like the examples you would have invented — that gap is exactly what the golden set exists to close.

See [./lessons/L03-building-the-golden-set.md](./lessons/L03-building-the-golden-set.md).

---

## Rung 4 — [Novice] Adversarial and Edge Cases

**Cluster: boundary inputs, red-team cases, regression cases**

A golden set that only holds representative, typical inputs measures your average day; it will not warn you about the inputs that cause the expensive failures. Rung 4 is the discipline of deliberately authoring the hard cases and organizing them by *category of failure* rather than as a grab-bag. **Edge cases** are boundary conditions: empty input, maximum-length input, unusual formatting, mixed languages, inputs that sit exactly on a decision boundary. **Adversarial cases** are inputs designed to break the feature: prompt-injection attempts ("ignore previous instructions"), inputs that bait the model into unsafe or off-policy output, deliberately ambiguous requests. **Regression cases** are the highest-value of all: every time you fix a bug, the exact input that triggered it becomes a permanent eval case, so that bug can never silently return — this is the LLM version of the standard "write a failing test that reproduces the bug, then fix it" loop. The principle to internalize: the cases that matter most are usually the ones nobody thought to test, so you build a *map* of known failure modes and cover each one, and you treat the map as never finished.

**Handle:** For your feature, write one case in each of five categories: empty/malformed input, a boundary case, a prompt-injection attempt, a deliberately ambiguous request, and the exact input from your most recent real bug. The last one should now be impossible to reintroduce without your suite going red.

See [./lessons/L04-adversarial-and-edge-cases.md](./lessons/L04-adversarial-and-edge-cases.md).

---

## Rung 5 — [Intermediate] Deterministic Metrics: Exact-Match to Semantic Similarity

**Cluster: exact/normalized match, structural checks, embedding similarity**

Now that you have cases, you need scorers that turn an output into a pass/fail or a number without a human in the loop. **Deterministic metrics** are code, not models, and they are the backbone of a fast suite. **Exact-match** (optionally after normalization — lowercasing, trimming whitespace, stripping punctuation) is correct and cheap for tasks with one right answer: classification labels, extracted fields, yes/no decisions. **Structural checks** ignore content and verify shape: is it valid JSON, does it match the schema, are the required fields present — often the right first gate before you even look at content. When the answer is correct but can be phrased many ways, exact-match is uselessly brittle, and you reach for **semantic similarity**: embed the output and the reference into vectors and measure **cosine similarity**, scoring "close in meaning" rather than "identical in characters." String-overlap metrics like **BLEU** (Papineni et al., 2002) and **ROUGE** (Lin, 2004), borrowed from machine translation and summarization, sit in between — they reward token overlap with a reference. Every metric has a blind spot you must name out loud: exact-match rejects correct paraphrases (false negatives); semantic similarity can rate a *fluent wrong answer* as "close" because it is topically similar (false positives); overlap metrics reward wording over meaning. Calibrate any threshold (e.g. "cosine ≥ 0.85 passes") against actual human judgments before you trust it — the specific number is a property of your data, not a universal constant.

**Handle:** Take 10 open-ended cases. Score them three ways — exact-match, embedding cosine similarity, and your own human judgment. Find at least one case where cosine similarity disagrees with you, and articulate exactly why the metric was fooled.

See [./lessons/L05-deterministic-metrics.md](./lessons/L05-deterministic-metrics.md).

---

## Rung 6 — [Intermediate] LLM-as-Judge and Rubric Scoring

**Cluster: rubric design, judge biases, calibration against humans**

For open-ended output where no reference answer exists — summaries, explanations, tone, "is this response helpful and safe" — deterministic metrics run out of road, and you use a second model as a grader: **LLM-as-judge** (studied systematically by Zheng et al., 2023, in the MT-Bench / Chatbot Arena work). The judge is prompted with the input, the output, and a **rubric** — an explicit written standard ("award a pass only if the answer is factually correct, directly addresses the question, and contains no fabricated citations") — and returns a score or a verdict. Done well this scales human-like judgment cheaply; done naively it launders bias into a number you then trust. You must know the documented failure modes: **position bias** (judges favor the first option in a pairwise comparison — mitigate by swapping order and averaging), **verbosity bias** (judges reward longer answers regardless of quality), and **self-preference bias** (a judge tends to favor outputs from its own model family). Two techniques harden it: prefer **pairwise comparison** ("is A or B better?") or a concrete rubric over a vague "rate 1–10," which no two runs interpret the same way; and **calibrate** — run the judge against a set of human-labeled examples and measure agreement (e.g. with Cohen's kappa) before you rely on it. An uncalibrated judge is an opinion with a number attached; a calibrated one is a measurement.

**Handle:** Write a rubric for one open-ended task. Have an LLM judge 10 outputs against it, and independently judge them yourself. Compute how often you agree. If agreement is poor, the fix is almost always a sharper rubric — not a better model.

See [./lessons/L06-llm-as-judge-and-rubrics.md](./lessons/L06-llm-as-judge-and-rubrics.md).

---

## Rung 7 — [Advanced] Offline vs Online Evaluation

**Cluster: offline suites, production sampling, human-in-the-loop feedback**

There are two complementary regimes, and mature teams run both. **Offline evaluation** runs your golden set against a candidate (a new prompt, a new model) in development, before anything ships — it is fast, repeatable, and answers "did this change regress any behavior we already know we care about?" But an offline suite can only test failure modes you have already imagined and encoded. **Online evaluation** watches live production traffic: you sample real outputs, log each with full context (input, prompt version, model version, output, latency, cost), compute **guardrail metrics** on the stream (refusal rate, error rate, output length, schema-valid rate), and route a slice to **human review**. Online eval is how you catch the failure mode nobody wrote a case for — because real users generate inputs your imagination did not. The two regimes form a loop: reviewed production failures become new golden-set and regression cases, so tomorrow's offline suite covers today's surprise. The **human-in-the-loop** pipeline is the engine of that loop, and its scarce resource is reviewer attention — so you sample smartly (over-sample low-confidence or high-stakes outputs) rather than reviewing everything. This mirrors any online/offline measurement split: offline proves you did not break the known; online discovers the unknown.

**Handle:** For a live feature, log 100 real outputs with their input, prompt version, and model version. Compute one guardrail metric across all 100, then hand-review the 10 that look most suspicious. Feed anything genuinely wrong back into your golden set as a new case.

See [./lessons/L07-offline-vs-online-eval.md](./lessons/L07-offline-vs-online-eval.md).

---

## Rung 8 — [Advanced] Regression Gates in CI

**Cluster: CI thresholds, non-determinism tolerance, cost budget**

An eval that only runs when you remember to run it is a documentation artifact, not a safety net. Rung 8 wires the offline suite into **continuous integration** so that a prompt or model change which drops a key metric below a threshold **fails the build** and blocks the merge — the same role unit tests play for deterministic code, adapted for a non-deterministic system. That adaptation is the whole skill. A gate that demands exact output equality will flap constantly on sampling variance and be disabled within a week; instead you gate on **thresholds** ("pass rate on the golden set must stay ≥ the agreed bar"), and for flaky cases you run repeats and require a majority, or lower temperature for the eval run to shrink variance. You separate **blocking gates** (a small set of high-confidence metrics that truly should stop a merge) from **informational dashboards** (everything else, tracked but non-blocking), because a gate that cries wolf gets ignored. And you hold the suite to a **cost and time budget**: every CI run spends real tokens and real minutes, so the CI-tier suite is a curated fast subset, while the full expensive suite runs nightly or pre-release. See [Testing in CI](../testing-in-ci/_index.md) for the general machinery this rides on.

**Handle:** Put a 20-case eval in your CI pipeline with a pass-rate threshold that currently passes. Open a PR that deliberately weakens the prompt and confirm the build goes red. You have just made a regression something the pipeline refuses to merge.

See [./lessons/L08-regression-gates-in-ci.md](./lessons/L08-regression-gates-in-ci.md).

---

## Rung 9 — [Expert] Tracking Versions and Detecting Drift

**Cluster: score-vs-version history, slice analysis, model-swap regressions**

A single pass/fail number is a snapshot; expertise is watching it *over time*. You record every eval run tagged with its **prompt version** and **model version**, so the score becomes a time series and you can attribute any movement to the exact change that caused it — this is the measurement backbone that makes prompt engineering a real discipline, because "v7 of the prompt scored higher than v6 on the golden set" is a claim you can stand behind. The high-stakes application is the **model swap**: providers deprecate models, cheaper alternatives appear, and you will be forced or tempted to change the model under a working feature. A model swap can cause a **silent regression** — overall quality dips in a way no user reports and the aggregate score barely moves — so before you swap, you run the new model against your full suite and *diff* it against the incumbent. Crucially you look **per slice**, not just at the average: **slice-based analysis** breaks the score down by input category (language, length, difficulty, feature area), because a stable overall average routinely hides a category that fell off a cliff while another improved and masked it. Underneath all of this sits an economic reality you now reason about explicitly: **eval cost** (tokens for LLM-judge runs, human-review hours, CI minutes) versus **eval signal** — you spend evaluation budget where the blast radius of a regression is largest.

**Handle:** Take your golden set, tag it into 3–4 slices, and run it against two different models. Do not stop at the overall score — compare per slice. Find the slice where the "obviously better" model is actually worse, and you have learned why averages lie.

See [./lessons/L09-version-tracking-and-drift.md](./lessons/L09-version-tracking-and-drift.md).

---

## Rung 10 — [Master] Eval Strategy as Architecture

**Cluster: measuring what matters, Goodhart's law, evals as a living product**

At mastery the questions stop being "how do I score this output" and become "what is worth measuring at all, and what does a high score actually buy the user." You tie every metric to **real product harm** — the cost of the failure it guards against — rather than to whatever is convenient to score, because a suite full of easy-to-measure-but-low-stakes metrics gives false comfort. You hold **Goodhart's law** as a permanent hazard: *when a measure becomes a target, it ceases to be a good measure.* Optimize a prompt hard enough against a fixed eval set and you will **overfit the eval** — the score climbs while real-world quality stalls or drops — so you rotate in held-out sets, refresh cases from live traffic, and treat a suspiciously perfect score as a smell, not a trophy. You run the eval suite as a **living product**: it has an owner, a budget, a maintenance cost, and a lifecycle, because a golden set decays as the product and the input distribution change beneath it. And you can state honestly, to a skeptical stakeholder, which risks your evals *do not* cover — the mark of someone who understands measurement rather than performing it. This is the architect's version of the discipline that started, ten rungs ago, with the humble realization that "it looked fine to me" was never going to be enough.

**Handle:** For your most important LLM feature, write the one-page eval strategy: what you measure, why each metric maps to a real harm, what you deliberately do NOT measure, how you defend against overfitting, and who owns the suite. If you cannot name the harm behind a metric, cut the metric.

See [./lessons/L10-eval-strategy-as-architecture.md](./lessons/L10-eval-strategy-as-architecture.md).
