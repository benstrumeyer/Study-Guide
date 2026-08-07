# Offline vs Online Evaluation
> The offline suite catches the regressions you already know to look for; sampling production with human review finds the ones you never imagined.

**Tier:** 7/10 - Advanced — Offline vs Online | **Lesson handle:** `offline-vs-online-eval`

## Intuition

By this point in the ladder you have a golden set (Lesson 3), adversarial and edge cases (Lesson 4), deterministic scorers (Lesson 5), and an LLM-as-judge with a rubric (Lesson 6). You run all of it before you ship. That's your **offline eval** — a fixed, curated, repeatable suite that runs against a static dataset, with no real users involved.

Offline eval answers one question: *does this change break anything I already know to check for?* It's fast, it's cheap-ish, it's reproducible, and it runs in CI or on your laptop before code ever reaches a user.

But offline eval has a hard ceiling: it can only catch what's *in the dataset*. Real users will phrase things your golden set never anticipated, chain requests in ways you didn't script, paste in malformed data, ask in languages you didn't test, and combine edge cases you tested individually but never together. No amount of adversarial authoring closes that gap completely — production is bigger than your imagination, every time.

**Online eval** is the answer to a different question: *what is actually happening to real traffic right now?* You sample live requests and responses, route a slice to human review (or a judge model calibrated against humans), and look for failure modes you didn't know to write a test for. Online eval doesn't gate deploys — it's usually too slow and too expensive to run before every merge — but it's how you discover the next generation of test cases for your offline suite.

The mature setup runs both, on different clocks, with an explicit feedback loop between them: production discoveries become tomorrow's golden-set and adversarial-set entries, which then get gated in CI so they can never silently regress again.

> **Common misconception:** "We have a great offline eval suite, so we're covered." Offline eval only measures what someone thought to put in the dataset. A suite that passes 100% offline can still be failing a meaningful fraction of real traffic in ways nobody wrote a test for — the pass rate tells you about your dataset's coverage, not about production reality.

## What's actually happening

Think of the two eval modes as sitting at opposite ends of a set of tradeoffs, not as competitors. You need both because each one is strong exactly where the other is weak.

| Dimension | Offline eval | Online eval |
|---|---|---|
| Data source | Curated, static golden/adversarial sets | Live, real production traffic |
| Runs | On every PR / before every deploy | Sampled continuously or periodically |
| Speed | Minutes | Ongoing, results reviewed in batches |
| Cost per run | Bounded, predictable | Grows with sample size and human review time |
| Ground truth | Known expected answers (Lessons 3-4) or a rubric (Lesson 6) | Often no ground truth — humans judge quality/harm in context |
| Catches | Known regressions, previously-fixed bugs recurring | Novel failure modes, distribution shift, real user phrasing |
| Blind to | Anything not represented in the dataset | Rare failure modes (if sample size is too small) |
| Feeds into | CI gate (Lesson 8) | New golden-set / adversarial-set entries |

The critical insight is the last row: online eval's real output isn't a dashboard number, it's *new test cases*. When a human reviewer finds a bad production response, the correct action is not just "note it" — it's "add this exact input, or a de-identified variant of it, to the adversarial set as a permanent regression case." That's the same discipline from Lesson 4 (every fixed bug becomes a permanent test), just fed by production instead of by your own bug reports.

This turns the relationship between offline and online eval into a loop, not two disconnected activities. Offline eval is a snapshot of everything you've ever learned. Online eval is how you keep learning.

```mermaid
flowchart TD
    A[Prompt / model change] --> B[Offline suite runs in CI]
    B -->|pass| C[Deploy to production]
    B -->|fail| D[Blocked, fix and re-run]
    C --> E[Live traffic sampled]
    E --> F[Human review / calibrated judge]
    F -->|found a new failure mode| G[Add case to golden or adversarial set]
    F -->|nothing new| H[No dataset change]
    G --> B
```
**Takeaway: online eval doesn't gate deploys directly — it feeds the offline suite that does.**

### Why online eval can't just replace offline eval

You might ask: if production sampling finds real failures, why not just watch production and skip the static suite? Two reasons.

First, speed and cost. You cannot wait for a statistically meaningful sample of human-reviewed production traffic before merging a one-line prompt tweak. Offline eval has to be fast enough to run on every change; online eval, with human review in the loop, fundamentally cannot be.

Second, online eval has no memory unless you give it one. If you fixed a bug last month and it silently regresses today, watching production alone means you find out only after real users hit it again — and possibly not until enough of them complained for a sampled review to catch it. The offline suite, seeded from every past production finding, catches it before merge. Production sampling is a discovery mechanism; the offline suite is the guardrail. You need discovery to keep the guardrail current, and you need the guardrail because discovery is too slow to run on every change.

### What "sampling" actually means

Online eval is not "read every production request" — that doesn't scale for any real volume, and it's rarely necessary. You sample. Common strategies, usually combined:

- **Random sampling**: a fixed percentage of all traffic, reviewed on a rotation. Gives you an unbiased read on overall quality.
- **Stratified sampling**: deliberately over-sample rare or high-risk segments — a new feature just launched, a user segment prone to edge cases, non-English inputs — so low-volume slices still get enough review to mean something.
- **Signal-triggered sampling**: route requests flagged by proxy signals for closer review — low-confidence model outputs, user-initiated regeneration or thumbs-down, unusually long or short responses, safety-filter near-misses, support tickets referencing the feature.
- **Cohort sampling after a change**: after a prompt or model swap, temporarily increase the sample rate to catch regressions faster than the normal review cadence would.

Each strategy answers a different question. Random sampling tells you the general health of the system. Signal-triggered sampling tells you where to look first. Neither replaces the other.

## The workflow (copy this)

1. **Keep offline eval as the fast gate.** It should already exist from Lessons 2-6. Nothing in this lesson changes what runs in CI — that's Lesson 8's job.
2. **Define a sampling strategy for production traffic.** Pick a baseline random rate (even 1-2% is a real signal at scale) and layer in stratified or signal-triggered sampling for the segments and events you care most about.
3. **Log enough to review later.** Capture the input, the output, the model/prompt version, and any relevant context (retrieved documents, tool calls, user feedback signals) at generation time — you cannot reconstruct this after the fact if you didn't log it.
4. **Route sampled traffic to review.** Human reviewers (subject-matter experts or trained raters) read the sampled input/output pairs against the same kind of rubric from Lesson 6, or an LLM-judge pre-screen that routes only the uncertain or low-scoring cases to humans, to keep review volume manageable.
5. **Triage what review turns up.** Not every weird output is a bug — some are genuinely fine responses to genuinely weird inputs. Separate real failures from acceptable variance.
6. **Convert each confirmed failure into a permanent test case.** Add the (de-identified, if needed) input and the correct expected behavior to the golden set or adversarial set, exactly as you would for a manually-discovered bug in Lesson 4.
7. **Re-run the offline suite** to confirm the new case actually fails against current behavior (proving the test is real) and then fix the underlying issue.
8. **Track review findings over time**, not just individual cases — if the same category of failure keeps surfacing (e.g., a particular language, a particular tool-call pattern), that's a signal your offline dataset has a systemic blind spot, not just a missing case.

## Produce the artifact

Build a lightweight sampling-and-review log. It doesn't need a UI — a structured file or table is enough to start.

```yaml
# production_review_log.yaml
- review_id: pr-2026-1148
  sampled_at: "2026-07-10T14:32:00Z"
  sample_reason: random          # random | stratified:<segment> | signal:<trigger>
  prompt_version: v14
  model: <model-id-in-use>
  input: "..."
  output: "..."
  reviewer: human:jordan
  verdict: fail
  failure_category: instruction-following   # matches your Lesson 4 taxonomy
  notes: "Ignored the second constraint in a multi-part request; produced a
          plausible-sounding but incomplete answer."
  action: added_to_adversarial_set
  linked_case_id: adv-0231

- review_id: pr-2026-1149
  sampled_at: "2026-07-10T14:33:10Z"
  sample_reason: signal:low_judge_confidence
  prompt_version: v14
  model: <model-id-in-use>
  input: "..."
  output: "..."
  reviewer: human:jordan
  verdict: pass
  failure_category: null
  notes: "Judge under-scored; output was correct."
  action: none
```

Every `verdict: fail` row should end in an `action` — either a new dataset entry or an explicit decision that it's not worth codifying (rare enough, low enough stakes). A review log full of "fail" verdicts with no linked case IDs means the loop in the diagram above is broken: you're discovering problems and not learning from them.

## Pitfalls

- **Treating online eval as a dashboard instead of a feedback source.** A quality score that goes up and down in a chart is nice, but the actual value is the individual failure cases that get promoted into the offline suite. If nobody's job is to close that loop, the loop doesn't close.
- **Sampling only randomly.** Random sampling under-represents rare, high-severity failure modes almost by construction — if a failure happens in 0.1% of traffic, a 1% random sample needs a lot of volume before you see even one example. Pair it with signal-triggered sampling for anything safety- or trust-critical.
- **Not logging enough context to review later.** If you didn't log the prompt version, retrieved context, or tool calls at generation time, a reviewer looking at a bad output six hours later often can't tell *why* it happened, only *that* it happened.
- **Reviewer fatigue and drift.** Human review quality degrades with volume and repetition, same as any other tedious task — humans get lenient, or inconsistent, over long review sessions. Calibrate reviewers against each other periodically the same way you calibrate an LLM-judge against humans (Lesson 6).
- **Letting online eval gate deploys.** If human review becomes a required step before every release, you've recreated slow manual QA under a new name and lost the reason offline eval exists. Online eval should inform what goes into the fast gate, not become the gate itself.
- **De-identification skipped when promoting production cases to the golden set.** Real user inputs can contain PII or sensitive content. Strip or synthesize before a production example becomes a permanent, widely-visible test fixture.
- **Confusing "no failures found in review" with "no failures happening."** A small sample with no confirmed failures could mean the system is healthy, or it could mean the failure rate is real but below what your sample size can detect. Say what the sample can and can't tell you.

## Terms used

- **Offline eval** — evaluation run against a static, curated dataset with no live user traffic involved; fast and repeatable, used as a pre-deploy gate.
- **Online eval** — evaluation performed on sampled real production traffic, typically with human review, used to discover failure modes not represented in the offline dataset.
- **Sampling strategy** — the rule for which fraction and which subset of production traffic gets reviewed (random, stratified, signal-triggered, or a combination).
- **Stratified sampling** — deliberately sampling more heavily from specific segments (new features, risky user groups, rare inputs) so low-volume slices still get statistically meaningful review.
- **Signal-triggered sampling** — routing traffic to review based on a proxy indicator of risk (low judge confidence, user regeneration, thumbs-down, safety near-miss) rather than at random.
- **Human-in-the-loop review** — a person, not a model, makes the final judgment on whether an output is acceptable; used both to catch failures directly and to calibrate automated judges.
- **Feedback loop (eval)** — the process by which findings from online eval become new permanent test cases in the offline suite, closing the gap between what you test and what actually happens.
- **Distribution shift** — when real production input patterns diverge from what the offline dataset represents, making offline pass rates less predictive of real-world quality over time.

## Going deeper

- Lesson 4 (Adversarial and Edge Cases) is the direct downstream consumer of every online-eval finding — review its "every fixed bug becomes a permanent case" discipline, because that's exactly the discipline this lesson applies to production discoveries.
- Lesson 6 (LLM-as-Judge and Rubric Scoring) is usually the pre-screen that makes online eval affordable — a judge model triages the bulk of sampled traffic and routes only the uncertain cases to human reviewers, rather than every human reviewing every sample.
- Lesson 8 (Regression Gates in CI) is where the offline suite this lesson depends on actually gets enforced mechanically — this lesson explains where the suite's coverage comes from; Lesson 8 explains how it blocks bad merges.
- Lesson 9 (Tracking Versions and Detecting Drift) extends the "sample and compare" instinct from online eval to comparing model versions against each other per-slice, rather than just against a fixed dataset.
- If you want the general statistical grounding for how sample size relates to confidence in a measured failure rate, standard introductions to sampling and confidence intervals apply directly here — this lesson deliberately avoids inventing a specific formula or benchmark number, since the right sample size depends on your traffic volume, risk tolerance, and review capacity.

## Check yourself

1. Why can't online eval simply replace offline eval as the pre-deploy gate?
2. A production review finds a bad output. What's the difference between "logging" the finding and actually closing the feedback loop?
3. Give an example of a failure mode that random sampling is likely to miss, and explain what sampling strategy would catch it instead.
4. What's the risk of promoting a raw production input directly into your golden set without modification?
5. If your offline suite passes at 100% but online review keeps surfacing new failure categories, what does that tell you about your offline dataset?

<details><summary>Answers</summary>

1. Online eval, especially with human review, is too slow and too costly to run on every change — it can't gate every PR the way a fast automated offline suite can. It's a discovery mechanism, not a pre-merge check.
2. Logging just records that a failure happened. Closing the loop means turning that specific failure into a new permanent test case (golden set or adversarial set entry) that gets checked on every future run, so the same bug can't silently ship again.
3. A rare, high-severity failure mode (e.g., occurring in a small fraction of traffic) can go undetected by pure random sampling unless volume is very high. Stratified sampling (over-sampling the relevant segment) or signal-triggered sampling (routing flagged/low-confidence outputs to review) would surface it faster.
4. Real user inputs can contain PII or other sensitive content; promoting them unmodified risks embedding sensitive data into a widely-used, possibly widely-visible test fixture. De-identify or synthesize an equivalent case instead.
5. It means the offline dataset has systemic blind spots — a 100% pass rate reflects the dataset's coverage, not real-world quality, and the dataset needs to grow to include the categories production keeps revealing.

</details>

## TL;DR

- Offline eval = fast, cheap, repeatable, runs on a static curated dataset, gates deploys.
- Online eval = sampled real production traffic with human (or judge-then-human) review, discovers failure modes you never anticipated.
- Online eval's job is not to produce a dashboard — it's to produce new permanent test cases for the offline suite.
- Sample deliberately: random for general health, stratified for rare/high-risk segments, signal-triggered for flagged traffic.
- Log enough context at generation time (input, output, prompt/model version, relevant context) or reviewers can't diagnose failures later.
- Every confirmed production failure should end in an explicit action: added to golden/adversarial set, or explicitly judged not worth codifying.
- Never let human-reviewed online eval become a required pre-deploy gate — that recreates slow manual QA and defeats the purpose of a fast offline suite.
- De-identify production inputs before they become permanent, shared test fixtures.
- A 100% offline pass rate measures dataset coverage, not real-world quality — treat recurring online-eval findings as a signal the dataset itself needs to grow.
