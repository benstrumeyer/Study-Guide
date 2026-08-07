# Eval Strategy as Architecture
> Your eval suite is a product with users, a budget, and a decay curve — design it, don't just accrete it.

**Tier:** 10/10 - Master | **Lesson handle:** `eval-strategy-as-architecture`

## Intuition

By the time a team has golden sets, adversarial cases, deterministic scorers, an LLM judge, an offline/online split, and CI gates, they usually have somewhere between 40 and 400 checks scattered across a handful of files. Each one was added for a reason that made sense on the day it was added: a bug got fixed, a customer complained, a new model came out and someone wanted reassurance. Nobody ever asked whether the *set* of checks, taken together, actually protects the product.

This is the shift from tactics to architecture. Every earlier lesson in this ladder taught you how to build one more piece of eval machinery — a harness, a dataset, a scorer, a gate. This lesson is about stepping back and asking three questions about the whole assembly: What is this suite actually for? Is it still measuring that thing, or has it drifted into measuring itself? And who is responsible for keeping it alive?

The uncomfortable truth is that a large eval suite can *look* rigorous while providing almost no protection — high scores, green CI, and a production incident that none of the 400 checks would have caught, because the checks accumulated around old bugs instead of around the shape of user harm. Architecture means designing backward from harm, not forward from convenience.

## What's actually happening

Three failure modes show up specifically at scale, once a suite has enough history to have a shape of its own.

**1. Goodhart's law inside your own team.** "When a measure becomes a target, it ceases to be a good measure." Once engineers know a prompt change ships only if the eval score stays flat or improves, they will — consciously or not — start optimizing the prompt *against the eval set* rather than against the underlying task. This is not malicious; it's what happens when a proxy metric is the thing standing between you and shipping. A rubric that rewards long, hedge-everything answers will get long, hedge-everything answers. A judge that's lenient about citations will get outputs that look cited but aren't. The eval set stops functioning as a sample of the real distribution and starts functioning as a target to hit.

**2. Eval overfitting.** This is Goodhart's law's quieter cousin, and it happens even without anyone gaming anything. If your golden set has 200 examples and you iterate against it for six months, your prompts will slowly specialize to the quirks of those 200 examples — their phrasing, their length, their topic mix — the same way a model overfits to a small training set. The score climbs. Real-world quality plateaus or drifts. You cannot tell the difference by looking at the offline number alone, because the offline number is exactly the thing that's lying to you. This is why [offline vs online evaluation](./L07-offline-vs-online-eval.md) isn't a nice-to-have at this tier — a static offline set with no fresh injection from production is a leading indicator of overfitting, not a finished asset.

**3. Metrics untethered from harm.** Every metric in your suite should trace to a specific way the product hurts a user or the business if it's wrong: a wrong number that costs money, a broken JSON that crashes a downstream parser, a tone that alienates a customer, a hallucinated citation that gets someone in trouble, a leaked prompt-injection that exfiltrates data. If you cannot name the harm a metric is a proxy for, that metric is decoration — it inflates the "we have 90% coverage" story without inflating actual protection. Decoration metrics are worse than no metric, because they take up review attention and CI budget while contributing false confidence.

The fix for all three is the same discipline: maintain an explicit, living map from **harm -> metric -> test cases**, and periodically walk it backward — for every metric, ask "what harm does this protect against, and is that still a harm we care about?" — and forward — for every known harm, ask "do we actually have a metric and cases for this, or are we just hoping?"

```mermaid
flowchart TD
    A[Real product harm] -->|traced to| B[Metric that detects it]
    B -->|instantiated as| C[Test cases in golden/adversarial sets]
    C -->|scored by| D[Scorer: exact-match / embedding / LLM-judge]
    D -->|gates| E[CI / release decision]
    E -->|drives| F[Prompt & model changes]
    F -.->|optimizes toward, risk of Goodhart| C
    F -->|should instead reduce| A
```

**Every arrow forward should trace back to reduced harm; the dotted arrow is the failure mode where teams optimize the test instead of the product.**

The other architectural job at this tier is **portfolio design** — deciding, across dozens or hundreds of checks, how much weight lives where. A common mistake is treating every eval case as equally important and every metric as equally trustworthy. In practice you have a small number of *load-bearing* checks (this must never regress or the product is unsafe/broken) and a much larger number of *informational* checks (nice to track, not a hard gate). Conflating the two means either your CI is a hair-trigger that blocks on noise, or your CI is so permissive that a load-bearing regression slides through buried in a sea of green.

> **Common misconception:** "More eval cases = more safety." Past a certain point, more cases without curation just means more surface area for overfitting and more CI minutes spent re-confirming things you already know are fine. A tightly curated 150-case suite that maps cleanly to known harms beats an untended 3,000-case suite that nobody can explain the origin of.

## The workflow (copy this)

This is not a one-time setup — it's a recurring operating rhythm for owning an eval suite as a living asset.

1. **Inventory** — list every metric currently in the suite (deterministic, semantic, LLM-judge, rubric) and every dataset slice it runs against.
2. **Trace to harm** — for each metric, write one sentence: "This protects against `<specific harm>`." If you can't write that sentence honestly, flag the metric for removal or redesign.
3. **Reverse-trace from harm** — separately list the top known ways this feature can hurt a user or the business (a threat model, informally). Check off which harms have a metric. The gaps are your next dataset-authoring work, feeding back into [adversarial and edge cases](./L04-adversarial-and-edge-cases.md).
4. **Classify load-bearing vs informational** — mark each check as a hard CI gate or a dashboard-only signal, per [regression gates in CI](./L08-regression-gates-in-ci.md). Load-bearing checks should be the minority.
5. **Audit for Goodhart drift** — sample recent prompt/model changes and ask: did this change improve the eval score by improving behavior, or by exploiting a scorer blind spot (e.g., stuffing keywords the embedding metric rewards, padding length the judge rewards)? Cross-check against a small holdout of fresh production traffic never used for iteration.
6. **Refresh from production** — rotate a slice of the golden and adversarial sets from live traffic on a schedule (monthly/quarterly), retiring stale cases and adding new ones, so the suite doesn't calcify into the same 200 examples forever.
7. **Budget review** — total the cost (compute, LLM-judge API spend, human review hours) of running the full suite and ask whether that spend is proportional to the harm it prevents; cut or shrink low-value slices.
8. **Assign ownership** — name a person or rotation responsible for the suite's health, the same way you'd name an owner for a production service. An untended eval suite decays exactly like untended production infrastructure.
9. **Re-run and repeat** — this is a cadence (e.g., quarterly), not a project with an end date.

```mermaid
stateDiagram-v2
    [*] --> Inventoried
    Inventoried --> HarmTraced: trace each metric to a harm
    HarmTraced --> GapsFound: reverse-trace harms to coverage
    GapsFound --> Authored: write new cases for gaps
    Authored --> Classified: mark load-bearing vs informational
    Classified --> Audited: check for Goodhart drift
    Audited --> Refreshed: rotate in fresh production cases
    Refreshed --> BudgetReviewed: cut low-value spend
    BudgetReviewed --> Inventoried: next cycle
```

**The suite is a loop, not a checklist — it must revisit itself or it decays.**

## Produce the artifact

Build an **eval strategy map**: a single document (markdown table is enough) that is the source of truth for why the suite looks the way it does. One row per metric or dataset slice:

| Metric / slice | Traces to harm | Load-bearing? | Owner | Last refreshed | Cost per run |
|---|---|---|---|---|---|
| Exact-match on structured-output schema | Downstream parser crash on malformed JSON | Yes (CI gate) | backend team | quarterly | negligible |
| Embedding similarity, summary slice | Summary drifts from source, misleads user | No (dashboard) | ML team | quarterly | low |
| LLM-judge rubric, tone slice | Customer-facing tone alienates users | Yes (CI gate, human-calibrated) | product+ML | monthly | moderate (judge calls) |
| Adversarial injection set | Prompt injection exfiltrates data | Yes (CI gate) | security | on every incident + quarterly | low |
| Golden set, top-20 production intents | Core task fails for the majority use case | Yes (CI gate) | ML team | monthly rotation | moderate |

Keep this artifact next to the eval code, not in a separate wiki nobody opens. When someone proposes a new metric, the bar for adding it is: fill out this row honestly, including the harm it traces to. When a metric can't get a good row, that's the trigger to retire it — treat retiring low-value checks as normal maintenance, not as giving something up.

## Pitfalls

- **Adding metrics but never removing them.** Suites only grow. Schedule deliberate pruning, or the CI budget and cognitive load both become unmanageable, and the load-bearing checks get lost in noise.
- **Treating the offline eval score as ground truth for product quality.** It's a proxy that was calibrated once, against a dataset that ages. Revalidate the correlation between offline score and real user outcomes periodically — don't assume day-one calibration holds forever, tying back to the [LLM-as-judge calibration](./L06-llm-as-judge-and-rubrics.md) discipline at the suite level, not just per-metric.
- **Optimizing the average and missing the slice.** A suite-wide pass rate can hide a subgroup that's badly broken — the same averaging trap covered in [tracking versions and detecting drift](./L09-version-tracking-and-drift.md), but at the architecture level it means your *dashboards*, not just your diffing tool, need to default to sliced views.
- **No owner, no cadence.** A suite with no named owner and no scheduled review rots exactly like unowned production code — it still runs, everyone assumes it's protecting them, and nobody notices when it stops.
- **Confusing "we have an eval for X" with "X is handled."** A metric existing is not the same as a metric being good. An LLM-judge rubric that was never calibrated against human labels, or a golden set that hasn't been refreshed since launch, gives false confidence that's worse than admitting the gap.
- **Building the eval suite as a side project instead of a product.** Products get roadmaps, backlogs, and stakeholders. If your eval suite doesn't get the same treatment — someone deciding what's next, someone triaging what's broken — it will lag behind the product it's supposed to be protecting.

## Terms used

- **Goodhart's law** — "When a measure becomes a target, it ceases to be a good measure"; optimizing directly against a metric degrades what the metric was meant to represent.
- **Eval overfitting** — prompts or models specializing to the quirks of a fixed evaluation dataset rather than the true underlying task, so offline scores rise while real-world quality stagnates or falls.
- **Load-bearing check** — a metric whose regression should hard-block a release, as opposed to an informational one tracked for visibility only.
- **Harm-to-metric traceability** — the discipline of being able to state, for any metric in the suite, the specific real-world harm it exists to catch.
- **Eval strategy map** — a living document (table) recording every metric/slice, the harm it traces to, its gate status, owner, refresh cadence, and cost.
- **Threat model (informal use here)** — the enumerated list of ways a feature can go wrong and hurt someone, used as the backward-trace target for metric coverage.
- **Portfolio design** — deliberately allocating eval weight (which checks gate CI, which are dashboard-only, which get budget) rather than treating every case as equally important.

## Going deeper

- Goodhart's law is a general concept from economics/cybernetics, widely discussed in the ML literature under "reward hacking" and "specification gaming" — search for those terms in the context of RL and, more recently, LLM fine-tuning and RLHF, where the same dynamic appears when a reward model is optimized against too aggressively.
- The idea of treating internal tooling (including eval suites) with product discipline — ownership, roadmap, deprecation — is a general engineering-management practice, not unique to evals; the same argument applies to internal dashboards, feature flags, and test suites generally.
- For the specific mechanics of catching drift *before* you get to this architectural view, revisit [Tracking Versions and Detecting Drift](./L09-version-tracking-and-drift.md) — this lesson assumes that per-version diffing discipline is already in place and asks what governs *which* diffs matter.
- Ties back to the very first lesson in this ladder: [Why Vibes-Testing Fails](./L01-why-vibes-testing-fails.md) — a mature eval suite prevents you from silently sliding back into vibes-testing at a larger scale, where "the CI is green" becomes the new unexamined vibe.
- This entire ladder pairs with a prompt-engineering-as-discipline track: evals are the feedback loop that makes disciplined prompt iteration possible instead of guesswork with extra steps.

## Check yourself

1. Why can a suite of 300 passing checks provide *less* real protection than a suite of 50, and what property of the 50 would make that true?
2. Explain the difference between Goodhart's law and eval overfitting as failure modes — are they the same thing, and if not, what distinguishes an engineer's *intent* in each case?
3. What does it mean for a metric to be "load-bearing," and why is it a problem if every metric in your suite is treated as load-bearing?
4. You're asked to justify keeping an LLM-judge rubric metric that's been in the suite for a year. What's the one-sentence test it has to pass?
5. What's the operational sign that an eval suite has stopped being treated as a product?

<details><summary>Answers</summary>

1. Because raw count says nothing about whether each check traces to a real, current harm; 300 checks accumulated ad hoc (many decorative, stale, or duplicative) can leave major harm categories completely uncovered, while 50 checks deliberately mapped to a threat model can cover the harms that actually matter. Coverage of *harms*, not count of *checks*, is the real protection.
2. Goodhart's law describes deliberate or semi-deliberate optimization against the metric once it becomes a target (an engineer, under pressure to keep the score green, tweaks output to please the scorer rather than the user). Eval overfitting can happen with no bad intent at all — pure iterative refinement against a small fixed dataset gradually specializes the system to that dataset's quirks. Goodhart's law is about incentive/target dynamics; overfitting is a statistical consequence of repeated optimization against a small fixed sample.
3. A load-bearing check is one whose failure should hard-block a release because it protects against a serious harm; it's a problem if every metric is load-bearing because then CI becomes a hair-trigger on noisy or low-stakes metrics, teams start ignoring or bypassing failures out of necessity, and the truly critical failures lose their signal in a sea of blocked builds.
4. Can you state, in one sentence, the specific real-world harm this rubric protects against, and is that harm still one the product cares about today — if not, or if you can't state it, the metric should be retired or redesigned.
5. No named owner, no scheduled review/refresh cadence, and dashboards/thresholds nobody has revisited since they were first set — the suite runs, everyone assumes it's working, and nobody is accountable for noticing when it stops.

</details>

## TL;DR

- An eval suite is itself a product: it needs an owner, a roadmap, a refresh cadence, and a budget — not just accretion.
- Every metric should trace to a specific, named real-world harm; if you can't state the harm in one sentence, the metric is decoration.
- Goodhart's law: once a metric becomes the target for shipping decisions, people (consciously or not) optimize toward the metric instead of the underlying quality.
- Eval overfitting is the quieter version — repeated iteration against a small fixed dataset specializes the system to that dataset even without anyone gaming it.
- Guard against both by rotating fresh production cases into your sets and periodically re-validating that offline scores still correlate with real outcomes ([offline vs online](./L07-offline-vs-online-eval.md)).
- Classify checks as load-bearing (hard CI gate) vs informational (dashboard only) — treating everything as load-bearing destroys signal.
- Slice your view; suite-wide averages hide broken subgroups the same way version-level averages hide regressions ([drift tracking](./L09-version-tracking-and-drift.md)).
- Maintain a living eval strategy map (metric -> harm -> gate status -> owner -> refresh cadence -> cost) as the source of truth for the suite's shape.
- Prune deliberately — removing a low-value check is normal maintenance, not a loss.
- The suite's job is protecting the product from real harm, not producing a high score; if those two things diverge, fix the suite.
