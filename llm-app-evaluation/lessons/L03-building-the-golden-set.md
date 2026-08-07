# Building the Golden Set
> Your eval harness is only as good as the inputs you feed it — and the best inputs already happened in production.

**Tier:** 3/10 - Novice - The Golden Set | **Lesson handle:** `building-the-golden-set`

## Intuition

Picture two people building a driving test. The first sits at their desk and imagines scenarios: merging onto a highway, parallel parking, a four-way stop. Reasonable guesses, but they're guesses. The second pulls the last 500 incident reports from the DMV — near-misses, actual crashes, the intersection three blocks from the testing center where everyone messes up the same way — and builds the test from those. The second test predicts real-world failure. The first test predicts whether you can drive the way someone imagined driving.

Your golden set is the eval version of that DMV file. In the previous lesson you built a harness: a loop that runs inputs through your LLM feature and checks outputs against expectations. That loop is inert without good inputs. If you invent the ten inputs yourself, you're testing your own mental model of the problem, not the problem. You'll write inputs that are cleaner, shorter, and more grammatically tidy than what real users send, and your eval will report "100% passing" while production quietly fails in ways you never thought to test.

"Golden set" just means: a curated collection of real inputs paired with an answer you trust enough to grade against. The work in this lesson is entirely about where those inputs come from and how you earn the right to trust the answer attached to each one. It is unglamorous, unautomatable, and it's the single highest-leverage hour you can spend on an eval system before you touch a scoring function.

## What's actually happening

Three things have to be true simultaneously for a dataset to deserve the word "golden," and each one fails independently, so it's worth naming them separately.

**Representative.** The distribution of inputs in your set should resemble the distribution of inputs your feature actually receives — not the distribution you'd prefer it receives. If 40% of real queries are one-word fragments and your golden set is all full grammatical sentences, you've built a set that's easy to pass and irrelevant to ship. Representativeness is a claim about frequency: common cases should appear often in the set, rare-but-real cases should appear at least once, and cases that never happen shouldn't crowd out the ones that do.

**Grounded.** Every input should trace back to something that actually occurred — a real user query, a real support ticket, a real document that got fed to the model — rather than something you typed while imagining what a user might say. Grounding is what prevents the golden set from becoming a mirror of your own assumptions. You cannot invent your way to representativeness, because the things you fail to imagine are, by definition, invisible to you at the desk. Production doesn't have that blind spot; it just does whatever users actually do.

**Trusted.** The "expected output" attached to each input has to be something you'd bet real credibility on — spot-checked, reviewed, ideally produced or verified by a person with domain judgment, not just whatever the model happened to output the first time you looked. An untrusted label is worse than no label: it teaches your harness to reward the model for matching a mistake.

These three properties trade off against each other in practice, and knowing where the tension lives is most of the judgment involved in this lesson. Mining harder for volume can dilute representativeness (you scrape everything, including edge cases that overwhelm the common case). Chasing perfect trust on every label can make the set too small to be representative (three experts hand-labeling for a month yields 40 examples, not 400). The craft is deciding, for your specific feature and your specific team's bandwidth, how much of each property you can afford — and being honest with yourself and your team about the gaps, rather than pretending the set is more solid than it is.

```mermaid
flowchart TD
    A[Production traffic] --> B{Sample selection}
    B -->|Stratify by category,\nfrequency, recency| C[Candidate inputs]
    C --> D{Filter for signal}
    D -->|Drop duplicates,\nPII, malformed| E[Curated candidates]
    E --> F[Human review]
    F -->|Assign or verify\nground truth| G[Golden set entry]
    F -->|Reject: ambiguous,\nno clear correct answer| H[Discard or flag as open-ended]
    G --> I[(Golden set)]
    I --> J[Eval harness from Lesson 2]
```
**A golden set entry only exists after production traffic survives sampling, filtering, and human-verified ground truth — most candidate inputs never make it in.**

> **Common misconception:** "I'll just log model outputs from production and use those as the expected answers." That's not a golden set — that's a snapshot of what the model already does, and grading future model versions against it just measures how much they still agree with today's model, bugs included. Ground truth has to come from somewhere with more authority than the system under test: a human expert, a downstream outcome (the user didn't complain, the ticket got resolved, the order actually shipped), or a slower/more expensive method you trust more than the one you're evaluating.

## The workflow (copy this)

This is the repeatable process, not a one-time project. You'll run a version of this every time the feature ships to a new surface, or every few months as production drifts.

1. **Pull raw candidates from production.** Query your logs, support tickets, or user session data for the actual inputs your feature received. Go back far enough to get volume, but not so far that the feature or the world has changed underneath the data (a golden set built from an old prompt version, an old product surface, or a since-deprecated feature is subtly wrong).

2. **Stratify before you sample.** Don't take the first 50 rows you see — that oversamples whatever's most common and undersamples everything else. Bucket candidates by whatever categories matter for your feature (query type, language, length, user segment, known-hard topic) and pull a target count from each bucket. If you don't know your categories yet, a quick pass reading 100-200 raw examples will surface them.

3. **Filter for legal and practical fitness.** Strip or redact PII before anything goes into a shared eval file. Drop exact duplicates and near-duplicates that would just inflate one bucket. Drop inputs that are unintelligible garbage (bot traffic, truncated requests) unless "handle garbage gracefully" is itself a category you're testing.

4. **Attach ground truth, and record how you got it.** For each surviving input, produce the trusted expected output. Depending on the feature this might be: a domain expert writing the answer fresh, a human reviewer confirming the model's historical output was in fact correct, a downstream business outcome you can look up (did the transaction succeed, did the customer not escalate), or a reference document the correct answer can be directly checked against. Whatever the method, log it as metadata on the entry — future-you needs to know whether an entry is expert-verified or "we're 70% sure."

5. **Have a second person spot-check a sample of the labels.** Even careful labelers are wrong sometimes, and the failure mode of a wrong label is invisible in your pass rate — it just silently caps your ceiling or rewards the wrong behavior. A second reviewer checking 10-20% of new entries catches labeling drift early.

6. **Version and store the set alongside the harness.** The golden set is a file (or table) your harness reads, checked into the same repo or system your prompt and eval code live in, so a golden-set change is itself a reviewable, diffable event — not a silent edit someone made in a spreadsheet.

7. **Re-mine periodically.** Production changes: users phrase things differently, new features spawn new query types, old bugs get fixed and their regression cases become permanently boring rather than interesting. Schedule a recurring pass (monthly, quarterly — whatever matches your feature's velocity) to pull fresh candidates and retire stale ones.

```mermaid
sequenceDiagram
    participant Prod as Production logs
    participant Eng as Engineer
    participant Rev as Domain reviewer
    participant Set as Golden set file
    Eng->>Prod: Pull stratified sample
    Prod-->>Eng: Candidate inputs
    Eng->>Eng: Filter (PII, dupes, garbage)
    Eng->>Rev: Send candidates for ground truth
    Rev-->>Eng: Verified expected outputs + confidence
    Eng->>Set: Commit new entries with provenance metadata
    Note over Set: Harness (Lesson 2) reads this file every run
```
**Ground truth authority flows from production and a human reviewer into the set — never from the model being evaluated.**

## Produce the artifact

Take your feature (or a feature you're currently building) and produce a first-pass golden set of 15-30 entries, stored as a structured file (JSON or CSV) your harness from Lesson 2 could actually read. For each entry, include at minimum:

- `input`: the real input, as close to verbatim as production gave it to you (redact PII).
- `expected_output`: the trusted answer.
- `source`: where this came from — "prod log 2026-06 support queue", "expert-authored", "verified from order history", etc. Never leave this blank.
- `category`: the bucket you stratified it into (this is what lets you report scores per-slice later, in Lesson 9).
- `confidence`: how sure you are the ground truth is correct — "expert-verified," "spot-checked," or "best guess, needs review."

Then write two or three sentences per category explaining *why* that category matters for your feature — what real-world harm happens if the model gets that category wrong. If you can't articulate the harm, ask whether the category belongs in the golden set at all, or belongs in the adversarial/edge-case set from the next lesson instead. (Golden-set entries should be things you expect the model to get right; deliberately hard boundary cases belong to Lesson 4.)

## Pitfalls

- **Inventing inputs and calling it a golden set.** The single most common failure. It feels productive — you get a dataset fast — but it tests your imagination of the problem, not the problem. If you must bootstrap before real traffic exists, label those entries clearly as synthetic and replace them with mined data as soon as traffic arrives.
- **Sampling the easy majority and calling it representative.** If 90% of your traffic is simple and you pull 30 random examples, you'll get 27 easy ones and maybe 3 hard ones — not enough to catch regressions on the hard cases that actually cause support tickets. Stratify deliberately.
- **Using yesterday's model output as today's ground truth.** This silently freezes today's bugs into your test suite and makes future improvements look like regressions when the model stops replicating an old mistake.
- **Skipping provenance metadata.** Six months from now, nobody remembers which entries were expert-verified and which were a tired engineer's best guess at 6pm on a Friday. Write it down at creation time; you cannot reconstruct trust after the fact.
- **Treating the golden set as static.** A set frozen at launch stops reflecting what users actually do within a quarter. Stale golden sets give you false confidence — 100% passing against a world that no longer exists.
- **Letting the golden set balloon without curation.** More isn't always better; a 5,000-row set nobody has reviewed is less trustworthy than a 200-row set every entry of which has been checked. Size should track your ability to maintain quality, especially since you'll re-run this set often (Lesson 8) and cost scales with it.
- **No path for ambiguous inputs.** Some real production inputs genuinely have no single correct answer (open-ended questions, matters of preference, incomplete requests). Forcing a ground truth onto these creates a bad label. Either exclude them from the pass/fail golden set or route them to the rubric-scoring / LLM-as-judge approach from Lesson 6, which is built for exactly this.

## Terms used

- **Golden set** — a curated collection of real inputs paired with trusted expected outputs, used to run the eval harness against.
- **Ground truth** — the answer you treat as correct for grading purposes; its trustworthiness is only as strong as the process that produced it.
- **Stratified sampling** — deliberately pulling a target number of examples from each category/bucket rather than sampling uniformly at random, so rare-but-important cases aren't drowned out by common ones.
- **Provenance** — the recorded origin and verification method of a piece of data; here, metadata on each golden-set entry describing where it came from and how confident you are in its label.
- **Slice** — a named subset of the golden set (by category) that you can score separately, so an aggregate pass rate can't hide a category that's badly broken (formalized further in Lesson 9).
- **Synthetic data** — inputs generated rather than mined from real usage; useful for bootstrapping before traffic exists, but should never be silently mixed with mined data as if equally trustworthy.

## Going deeper

- Once you have a golden set, the next lesson (Adversarial and Edge Cases) shows how to deliberately author the inputs production *hasn't* shown you yet — boundary conditions, injection attempts, and permanent regression cases from bugs you've already fixed.
- The scoring mechanics you'll run against this set — exact-match, semantic similarity, and eventually LLM-as-judge — are covered in Lessons 5 and 6; this lesson is deliberately silent on *how* you compare `expected_output` to actual output, because that choice shouldn't distort how you build the set itself.
- If your feature has no production history yet (pre-launch), look at how your team handled cold-start problems elsewhere — beta cohorts, internal dogfooding, or a small expert-authored seed set explicitly marked synthetic and scheduled for replacement — rather than treating an invented set as permanent.

## Check yourself

1. Why is a set of expected outputs generated by copying the model's own past outputs not a valid golden set?
2. Name the three properties a dataset needs to earn the label "golden," and give an example of how optimizing hard for one can hurt another.
3. You've mined 200 production queries but only have expert time to verify ground truth on 40 of them. What do you do with the other 160, and why shouldn't you just guess their answers yourself to hit 200?
4. A user submits a genuinely open-ended question with no single correct answer. Does it belong in the golden set? Why or why not?
5. Why does stratifying by category matter more than just increasing the total sample size?

<details><summary>Answers</summary>

1. Because the model under test would then just be graded on whether it still agrees with its own past behavior — including any bugs baked into that past behavior. Ground truth needs to come from an authority independent of the system being evaluated (a human expert, a verified outcome, a trusted reference).
2. Representative (matches real input frequency), grounded (traced to real usage, not invented), trusted (the label is verified, not assumed). Example: chasing perfect trust by having one expert hand-verify every label can shrink the set so much it stops being representative of the full input distribution.
3. Include all 200 as candidates, but only mark the 40 as "expert-verified" — either leave the other 160 unlabeled/pending, use a faster/cheaper verification pass (spot-check, downstream outcome lookup) on them, or explicitly label them "best guess, needs review" so nobody mistakes them for trusted. Guessing the answers yourself defeats the purpose: you'd be replacing production truth with your own assumptions, exactly what mining was supposed to avoid.
4. Generally no — not as a pass/fail golden-set entry, because forcing a single "correct" ground truth onto a genuinely open-ended input produces a bad label. Route it to rubric scoring or LLM-as-judge instead (Lesson 6), which is designed to grade quality rather than exact correctness.
5. Random sampling reproduces whatever's already most common in production, so a bigger random sample still mostly gives you more of the easy majority case. Stratifying guarantees rare-but-important categories get real representation instead of being statistically drowned out, no matter how large the overall set grows.

</details>

## TL;DR

- A golden set is real inputs (grounded) representing your actual traffic (representative) paired with verified expected outputs (trusted) — all three properties matter and they trade off against each other.
- Never invent inputs at your desk if production data exists; imagined inputs test your assumptions, not the real problem.
- Never use the model's own past outputs as ground truth — that just freezes today's bugs into tomorrow's test suite.
- Stratify by category before sampling so rare-but-important cases survive into the set.
- Record provenance (source, category, confidence) on every entry — you cannot reconstruct trust after the fact.
- Ambiguous/open-ended inputs with no single correct answer don't belong in a pass/fail golden set — save them for rubric/LLM-as-judge scoring (Lesson 6).
- The golden set is a living, versioned artifact — re-mine it periodically as production drifts, and check it into the same system as your harness and prompts.
- Deliberately hard boundary cases and injection attempts are a separate, complementary set — covered next in Lesson 4.
