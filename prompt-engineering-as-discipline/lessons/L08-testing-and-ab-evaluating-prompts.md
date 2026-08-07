# Testing, Regression, and A/B Evaluating Prompts
> A prompt is untested code until you've run it against a golden set — gate every change on property checks and LLM-as-judge scores, then A/B the risky ones in production.

**Tier:** 8/10 - Advanced | **Lesson handle:** `testing-and-ab-evaluating-prompts`

## Intuition

You would never ship a code change to a payment function because it "looked right when I tried it once." You'd run the test suite. Prompts get shipped that way constantly — someone edits a system prompt, pastes in three example inputs, eyeballs the outputs, and merges. The previous lesson in this guide argued that prompts should live as versioned artifacts with names, changelogs, and rollback paths, exactly like code. This lesson is the other half of that claim: versioned code without tests is just code you're afraid to touch, and versioned prompts without tests are the same thing.

The reason this discipline gets skipped is that prompt outputs feel unlike code outputs. A function either returns 4 or it doesn't; a prompt returns "a pretty good summary" or "an okay summary," and the boundary between those is fuzzy. That fuzziness is real, but it is not an excuse — it's a design constraint. It tells you that some checks on prompt output will be hard boolean assertions (does the JSON parse, does the refund amount exceed the order total, is the required disclaimer present) and some will need a judge that can weigh fuzzy quality (is this response actually helpful, is the tone appropriate). A serious prompt test suite uses both, deliberately, rather than reaching for one and pretending the other doesn't exist.

This is also the lesson where prompt engineering stops being its own island and merges with the broader discipline of LLM application evaluation. Everything here — golden sets, property checks, LLM-as-judge, regression gates, production A/B tests — is the same machinery an eval-focused engineer builds to validate an entire LLM application, just aimed specifically at the question "did this prompt edit make things better or worse."

## What's actually happening

**Why "it looks fine" fails at scale.** A prompt might handle the five examples you tried perfectly and silently regress on a class of input you didn't think to try — a non-English name, a negative dollar amount, a request that mixes two intents, an empty field. LLMs are famously non-monotonic under prompt edits: strengthening an instruction for case A can degrade behavior on case B in ways that have no clean causal story, because you changed the entire probability distribution over next tokens, not one code path. The only way to catch that is to re-run a fixed battery of cases every time the prompt changes and compare the two output sets — which is just regression testing, imported wholesale from software engineering.

**The golden set.** This is your test suite: a curated collection of representative inputs, ideally pulled from real production traffic plus deliberately constructed edge cases (empty inputs, adversarial inputs, ambiguous inputs, known-hard past failures). Each item can carry an expected output, a set of acceptable outputs, or just a set of properties the output must satisfy. The golden set is a living artifact — every production bug that slipped through becomes a new golden-set case, the same way a regression bug becomes a regression test. A golden set that never grows means you're not learning from failures.

**Two families of checks, and why you need both.**

*Property checks (deterministic, code-based).* These are assertions you write in ordinary code against the output: does it parse as valid JSON against the schema, is the returned category one of the allowed enum values, is a required field present, does a claimed refund amount stay under the order total, does the output avoid a banned phrase, is it under a length limit. Property checks are cheap, instant, deterministic, and trustworthy — a passed property check is not a matter of opinion. Their limitation is that they can only check what you thought to encode as a rule. They cannot tell you the summary was mediocre, or that the tone was subtly condescending, or that the answer technically satisfied the schema while missing the point of the question.

*LLM-as-judge (probabilistic, model-based).* Here a separate prompt — usually running a strong model — scores or compares outputs against a rubric: is this response accurate given the source document, is it helpful, does it follow the persona, on a scale or a pairwise "which is better" comparison. This catches the fuzzy quality dimension property checks can't reach. It is also itself a prompt, with everything that entails: it needs its own careful design, it drifts with model updates, it has known biases (verbosity bias — favoring longer answers, position bias in pairwise comparisons, self-preference when the judge and generator are the same model family), and it needs its own spot-checking against human judgment to stay trustworthy. Treat "the judge said 8/10" as a signal to weigh, not a ground truth to trust blindly — periodically sample judge verdicts and have a human confirm they still track what you actually care about.

The practical rule: use property checks for anything you can state as a hard rule, because they're free and unambiguous. Use LLM-as-judge for the residual quality dimension that rules can't capture. Most real gates use both — property checks as a hard pass/fail floor, judge scores as a quality signal layered on top.

> **Common misconception:** "We ran the new prompt against ten examples and it looked good, so it's fine." Ten hand-picked examples you already expected to work is not a golden set — it has no adversarial cases, no regression history, and confirmation bias baked into how you picked them. A real golden set is deliberately built to include the inputs most likely to break, and it's re-run in full, unattended, every time the prompt changes.

**Regression gating.** Once you have a golden set and a scoring method, a prompt change becomes reviewable the same way a code diff is: run the old prompt version and the new prompt version against the identical golden set, compare property-check pass rates and judge scores side by side, and require the new version to not regress (or to regress only on cases you've explicitly accepted as an intentional tradeoff). This is what makes the versioning discipline from the previous lesson actually load-bearing — a version number is only useful if you can attach a test result to it and gate promotion between environments on that result.

**A/B testing in production — for the risky changes.** A golden set tells you how a prompt performs on inputs you already collected and anticipated. It cannot tell you how it performs on the full, messier distribution of real traffic, and it can't measure downstream business outcomes (did users actually complete their task, did support escalations go up) that only show up once real users hit the change. For changes that are ambiguous, high-stakes, or where the golden set gave a close call, route a fraction of production traffic to the new prompt version, hold the rest on the incumbent, and compare real outcome metrics — not just judge scores — before rolling out fully. This is expensive in engineering and product terms (you need traffic splitting, metric instrumentation, a rollback lever) so reserve it for changes worth the cost. A low-risk wording tweak that passes the golden set with zero regressions doesn't need a production A/B; a change to the core instructions of a customer-facing agent probably does.

```mermaid
flowchart TD
    A[Prompt change proposed] --> B[Run old + new versions\nagainst golden set]
    B --> C{Property checks pass?}
    C -- No --> F[Reject / fix prompt]
    C -- Yes --> D{LLM-as-judge score\nregressed vs baseline?}
    D -- Yes, unacceptably --> F
    D -- No / improved --> E{Change is high-risk\nor stakes are high?}
    E -- No --> G[Ship to 100%]
    E -- Yes --> H[A/B in production:\nsplit traffic, watch\nreal outcome metrics]
    H --> I{New version wins\nor ties on outcomes?}
    I -- Yes --> G
    I -- No --> F
```
**Takeaway: the golden set is a mandatory gate before shipping anything; production A/B is an extra, optional gate reserved for changes where the stakes justify the cost.**

**Where this connects to the rest of the guide.** The prior lesson made prompts versioned, named artifacts — this lesson is what makes a version promotion decision defensible rather than vibes-based. And this entire lesson is, structurally, a specialization of LLM application evaluation generally: golden sets, property checks, and LLM-as-judge are the same tools an eval engineer uses to validate a whole application, scoped down to answer one narrower question — did this specific prompt edit help or hurt.

## The workflow (copy this)

1. **Build (or extend) the golden set.** Pull 20-100+ real production inputs (more for high-traffic, high-stakes prompts), and deliberately add edge cases: empty/malformed input, adversarial input, past known failures, ambiguous cases. Store it as versioned data, not a scratch file — it needs its own history.
2. **Attach expected properties to each case.** For each golden-set item, write down what a correct or acceptable output must satisfy — schema validity, required fields, banned content, numeric bounds, factual grounding against a source doc. Not every case needs every property; use what's checkable.
3. **Write the property checks as code.** Deterministic assertions, run automatically, no LLM involved. This is your fast, cheap, always-on floor.
4. **Design the LLM-as-judge rubric.** Define the dimensions that matter (accuracy, helpfulness, tone, adherence to persona), pick scoring vs. pairwise comparison, and write the judge prompt as carefully as you'd write any production prompt — it needs its own review, and ideally its own small held-out set of human-labeled examples to check it against periodically.
5. **Run baseline vs. candidate side by side.** Execute both prompt versions over the full golden set, collect property-check pass rates and judge scores for each, and diff them per-case, not just in aggregate — an average that looks flat can hide a case that flipped from pass to fail.
6. **Set a gate and enforce it.** Decide up front what counts as a blocking regression (any property-check failure that passed before; a judge-score drop beyond a threshold) versus an acceptable tradeoff, and don't promote a prompt version past the gate without a human sign-off on any accepted regression.
7. **Decide if this change needs a production A/B.** High-risk, high-stakes, or borderline-golden-set-result changes go through a traffic-split test measuring real outcomes before full rollout. Routine, clearly-improving, low-stakes changes can ship straight from the golden-set gate.
8. **Log everything against the prompt version.** Golden-set results, judge scores, and A/B outcomes should all be attached to the specific version identifier from your prompt versioning system, so "why did we ship v14" has a permanent, inspectable answer.

## Produce the artifact

Draft a **prompt regression-test plan** for one real or hypothetical prompt in your own work (a summarizer, a classifier, a support-reply generator — anything). Write it as a short document with these sections:

- **Golden set composition:** how many cases, where they come from, what edge-case categories are represented (list at least 5 specific edge cases you'd include).
- **Property checks:** a list of 3-6 concrete, code-checkable assertions for this prompt's output.
- **Judge rubric:** the 2-4 quality dimensions an LLM judge would score, and whether you'd use absolute scoring or pairwise comparison, with a one-sentence reason for the choice.
- **Gate rule:** the exact condition under which a prompt-version promotion is blocked.
- **A/B trigger:** one sentence stating what would make you require a production A/B test for a change to this prompt, versus ship straight from the golden set.

This is the artifact a real team would put in a pull request description before merging a prompt change — write it at that level of specificity, not as abstract principles.

## Pitfalls

- **Treating ten hand-picked examples as a golden set.** No adversarial cases, no regression history, and you unconsciously picked examples you already expected to pass — see the misconception callout above.
- **Only using property checks, or only using LLM-as-judge.** Property checks alone miss fuzzy quality regressions; judge-only setups miss hard rule violations a judge might rate as "fine" because it's not grounded in the exact business constraint (e.g., a refund exceeding the order total). Use both.
- **Never validating the judge against humans.** An LLM-as-judge that hasn't been spot-checked against human ratings can silently drift or carry biases (favoring longer, more confident-sounding answers) that make its scores meaningless without you noticing.
- **Aggregating scores and losing per-case detail.** A flat average judge score can hide one golden-set case that flipped from reliably passing to reliably failing. Diff per-case, then aggregate.
- **Golden sets that never grow.** If a production bug slips through and doesn't become a new golden-set case, the same bug class will slip through again on the next prompt edit.
- **Skipping production A/B for changes that actually need it.** A golden set can't measure downstream business outcomes or catch distribution shift in real traffic; for high-stakes prompts, a clean golden-set pass is necessary but not sufficient.
- **Running production A/B for everything.** The opposite failure — treating every minor wording tweak as needing a full traffic-split experiment burns engineering time and delays low-risk improvements that the golden set already validated.
- **Forgetting to gate on regressions, not just absolute scores.** A candidate prompt that scores "pretty good" but is worse than the version it's replacing on several golden-set cases is a regression, even if its raw score looks acceptable in isolation.

## Terms used

- **Golden set** — a curated, versioned collection of representative and edge-case inputs used to test prompt (or application) behavior before and after changes.
- **Property check** — a deterministic, code-based assertion against an output (schema validity, field presence, numeric bound, banned content) with no model involved in the check itself.
- **LLM-as-judge** — using a separate LLM call, guided by a rubric prompt, to score or compare outputs on dimensions too fuzzy for deterministic rules (helpfulness, tone, accuracy against a source).
- **Pairwise comparison** — a judging method where the judge picks the better of two outputs (old vs. new prompt version) rather than scoring each in isolation; often more reliable than absolute scoring.
- **Regression gate** — a rule that blocks promoting a prompt version until it passes golden-set checks at or above the incumbent's performance.
- **Production A/B test** — splitting live traffic between prompt versions and comparing real downstream outcomes, reserved for high-risk or high-stakes changes where a golden set alone isn't sufficient evidence.
- **Verbosity bias / position bias / self-preference** — known failure modes of LLM-as-judge setups: favoring longer answers, favoring whichever option appears first/second in a pairwise prompt, or favoring outputs from the judge's own model family.

## Going deeper

Every major LLM vendor's prompting and application-development guidance now treats evaluation as inseparable from prompt engineering — the pattern of "build a test set, define pass/fail criteria, iterate against measured results rather than impression" shows up consistently across vendor prompt-engineering documentation and cookbook material, though the specific tooling and terminology differ. The broader field of LLM application evaluation (golden sets, property-based testing, LLM-as-judge design, human-in-the-loop calibration of judges) is its own deep discipline — this lesson deliberately covers only the slice of it that applies to gating prompt-specific changes; a dedicated llm-app-evaluation guide is the place to go for judge-design tradeoffs, statistical significance in A/B tests, and evaluation-harness architecture in full depth.

## Check yourself

1. Why do you need both property checks and LLM-as-judge scoring, rather than picking whichever is easier to set up?
2. What's wrong with building a golden set from ten examples you tried and liked?
3. A prompt change passes the golden-set gate with an improved average judge score. Under what circumstance should you still require a production A/B test before full rollout?
4. Name two ways an LLM-as-judge can be biased, and what you'd do to catch that bias before trusting its verdicts.
5. Why does per-case diffing matter more than comparing aggregate scores between prompt versions?

<details><summary>Answers</summary>

1. Property checks catch hard, unambiguous rule violations (bad JSON, wrong numeric bound) cheaply and deterministically but can't judge fuzzy quality; LLM-as-judge catches fuzzy quality (helpfulness, tone) but is probabilistic and can't be trusted as the sole gate for hard business rules. Together they cover both failure classes; either alone leaves a blind spot.
2. Ten hand-picked examples you already expected to work have no adversarial or edge-case coverage and are subject to your own confirmation bias in selecting them — they can't catch the regression classes a real golden set is built to catch.
3. When the change is high-risk or high-stakes (customer-facing, financially consequential, or a domain where the golden set's coverage of real production distribution is uncertain) — a good golden-set result is necessary but not sufficient evidence that real-world outcomes will hold.
4. Verbosity bias (favoring longer answers) and position bias (favoring whichever option is listed first/second in a pairwise comparison), or self-preference (favoring the judge's own model family's outputs). Catch it by periodically spot-checking judge verdicts against human ratings on a held-out sample.
5. Aggregating hides case-level flips — a flat or improved average can conceal one or more golden-set cases that went from reliably passing to reliably failing, which is exactly the kind of regression a gate exists to catch.

</details>

## TL;DR

- A prompt change is a code change: it needs a test suite (golden set), not a vibe check.
- Golden set = representative real inputs + deliberately included edge cases, versioned and grown from every production failure.
- Use property checks (deterministic, code-based) for hard rules; use LLM-as-judge (rubric-guided model scoring) for fuzzy quality — you need both, not either.
- LLM-as-judge has known biases (verbosity, position, self-preference) and needs periodic human spot-checking to stay trustworthy.
- Regression gate: run old and new prompt versions against the identical golden set, diff per-case, and block promotion on unaccepted regressions.
- Production A/B testing (traffic split, real outcome metrics) is a second, optional gate reserved for high-risk or high-stakes prompt changes — not every change needs it.
- Log golden-set results and A/B outcomes against the specific prompt version identifier so promotion decisions stay auditable.
- This lesson is where prompt engineering and LLM application evaluation merge — the same golden-set/property-check/judge machinery scales up to validate whole applications.
