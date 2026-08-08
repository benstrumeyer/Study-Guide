# L08 — Evals: Testing AI Systems Offline and Online

> **The measurement problem**: you cannot improve what you cannot measure, and with LLMs, the definition of "correct" is often fuzzy, subjective, or task-specific — which makes measurement harder and more important than in traditional software.

**Tier:** Advanced · **Lesson handle:** Build an eval suite of 20 inputs for one task in your system; run it; make one prompt change; run it again; document what changed and why.

---

## Intuition

In ordinary software, testing is relatively tractable: given this input, assert this output. The output space is deterministic and well-defined. With LLMs, the output is natural language (or structured output with many valid variations), the system is probabilistic, and "correct" often means "good quality" rather than "exactly this string." Asserting `response == expected` works for a tiny fraction of cases.

This makes eval harder, but not impossible. The key is choosing the right evaluation method for each type of output, building a diverse dataset that covers the failure modes you care about, and running the eval consistently so you can detect regressions before users do.

Without evals, every prompt change, model upgrade, or retrieval modification is a blind change. You might improve one thing and break another without knowing. Evals are how you make AI system development not feel like pushing on a rope.

---

## What's Actually Happening

### What Are You Evaluating?

Before building evals, define what success looks like for your task:

**Correctness**: Does the output have the right information? Requires ground truth to compare against. Measurable exactly (for structured output) or approximately (for natural language).

**Format compliance**: Is the output in the required format? JSON with the right schema? Under the right length? This is easy to check programmatically.

**Tone and style**: Does the output have the right voice? Appropriate for the context? Requires human or LLM judgment.

**Safety**: Does the output avoid harmful, offensive, or policy-violating content? Requires a classifier or human review.

**Groundedness**: Are claims in the output supported by provided source material? Requires checking citations or running a second model to verify.

Different tasks need different eval methods. A JSON extraction task is almost entirely correctness + format compliance, measurable programmatically. A conversational assistant response is mostly tone and style, requiring judgment.

### Offline Evals

Offline evals use a fixed dataset of input/expected-output pairs (or input/rubric pairs). You run the system, score outputs, and get a number.

**Components of a good offline eval dataset:**

A single dataset entry is just an input paired with an expected output (or a rubric) and a case type — enough for the scorer to grade it and for you to track pass rate by category:

```json
{
  "id": "extract_007",
  "type": "hard",
  "input": "Jane Doe, VP Sales, jane@acme.com, Acme Corp",
  "expected": {"name": "Jane Doe", "email": "jane@acme.com", "company": "Acme Corp"}
}
```

- **Representative normal cases**: 40–60% of the set. Inputs that represent the typical workload.
- **Known hard cases**: 20–30%. Cases where the system has historically struggled or where the task is genuinely difficult.
- **Adversarial inputs**: 10–20%. Prompt injection attempts, malformed inputs, edge cases, out-of-distribution queries.
- **Regression cases**: Cases that correspond to bugs you have previously fixed. These must never break again.

**Scoring methods:**

- **Exact match**: For structured outputs with a single correct answer. "Is the extracted JSON identical to the expected JSON?"
- **Semantic match**: For natural language where multiple phrasings are valid. Usually requires an LLM judge or embedding similarity.
- **Rubric scoring**: A checklist of criteria each response should meet. Score 1 point per criterion satisfied.
- **LLM judge (comparative)**: "Which of these two responses is better?" or "Rate this response on a 1-5 scale for [criterion]."

### LLM-as-Judge

An LLM judge is a second model prompted to evaluate the first model's output. This is the most scalable approach to evaluating natural language quality.

Benefits:
- Can be run at scale without human reviewers
- Consistent (same judgment on repeated runs with temperature 0)
- Can apply complex rubrics that would be tedious for humans

Biases to account for:
- **Self-preference**: A model tends to rate its own style higher. Use a different provider for the judge than for the system under test when possible.
- **Length bias**: Models often rate longer responses higher regardless of quality. Design rubrics that explicitly penalize unnecessary length.
- **Confidence bias**: Confident-sounding responses are rated higher even when wrong. Explicitly ask the judge to check factual accuracy, not just tone.
- **Order effects**: In A/B comparisons, models often favor the first option. Randomize order and average.

Calibrate your LLM judge against human judgments on 50–100 examples before trusting it at scale. A judge that disagrees with human judgment 40% of the time is not measuring what you think it is measuring.

### Online Evals

Offline evals tell you whether a change works on your test set. Online evals tell you whether it works on real production traffic — which is always more diverse and surprising than your test set.

Components of an online eval system:

**Sampling**: Log a percentage of production requests (5–20% depending on volume) with their full context and response.

**Automated checks**: Run rule-based and LLM-judge checks on sampled traffic in near-real-time. Alert on:
- Format failures (invalid JSON, missing required fields)
- Safety classifier triggers
- Unusual latency or cost spikes
- LLM judge scores below threshold

**Human review queue**: Route a small fraction (1–5%) to human reviewers. Prioritize:
- Flagged by automated checks
- Low-confidence outputs
- User-reported issues
- Novel input types not in the offline eval set

**Feedback loop**: Cases that fail human review become new entries in the offline eval set. This is how your eval dataset grows to cover production reality.

### Eval for Retrieval (RAG)

RAG systems need evals at two levels:

**Retrieval eval**: For each query, did the retrieval system return the relevant chunk(s) in the top-k? Metric: recall@k. This is independent of the generator and should be measured separately.

**Generation eval**: Given the retrieved chunks, did the generator produce a correct, grounded answer? Metric: correctness against ground truth, groundedness (does every claim trace to a retrieved chunk?).

If retrieval eval fails, fixing the generator prompt will not help. Always diagnose which layer is failing.

### Regression Suites

Every time you fix a bug in an LLM system — a prompt change that fixed a wrong output, a retrieval fix that addressed a missed chunk — add that case to the regression suite. The regression suite is the set of cases that must never break.

Run the regression suite:
- Before and after every prompt change
- Before and after every model upgrade
- Before and after every retrieval configuration change
- In CI on every pull request that touches the LLM pipeline

A passing regression suite does not mean the system is correct. It means the known bugs have not recurred.

---

## The Workflow

**Step 1: Define success criteria for one task.**
What does a correct output look like? Is correctness binary or graded? What rubric would a human reviewer use?

**Step 2: Collect or create the eval dataset.**
20–50 inputs: normal cases, hard cases, adversarial cases, and any known regressions.

**Step 3: Implement the scorer.**
For structured output: exact match or schema validation. For natural language: LLM judge with a calibrated rubric. For safety: a safety classifier.

**Step 4: Run the baseline eval.**
Score your current system. Record the number.

**Step 5: Make a change (prompt, model, retrieval config).**
Change one variable at a time. This is the most violated rule in prompt engineering: people change three things at once and cannot attribute the outcome.

**Step 6: Re-run the eval.**
Compare scores. Investigate every case that changed (improved or regressed). Add new failures to the dataset.

**Step 7: Add passing evals to CI.**
Automate the regression subset. Make it run on every change.

---

## Produce the Artifact

```markdown
## Eval Suite

**Task:** [description]
**Success definition:** [what a correct output looks like]
**Scorer:** [exact match / LLM judge rubric / rule-based / human]

### Dataset (20 inputs)
| # | Input | Expected output (or rubric) | Type |
|---|-------|----------------------------|------|
| 1 | ... | ... | normal |
| 2 | ... | ... | hard |
| ... | | | |

### Baseline run (version A)
**Pass rate:** X/20
**Failures:** [which inputs, what went wrong]

### After change (version B)
**Change made:** [exact prompt change / model change]
**Pass rate:** Y/20
**Delta:** [+N / -N cases]
**Regressions:** [cases that passed in A but fail in B]
**Improvements:** [cases that failed in A but pass in B]

### Cases added to regression suite
[List of inputs added based on this run]
```

---

## Pitfalls

**Pitfall 1: Eval on the same examples you tuned on.**
The tell: you tune the prompt until all your test examples pass, then report that as success. The eval set has been contaminated by the optimization. Fix: hold out a validation set that you never look at during tuning. Evaluate on the holdout.

---

**Pitfall 2: LLM judge with no calibration.**
The tell: your LLM judge rates 95% of responses as "excellent." Your human reviewers agree with the judge 55% of the time. You ship a regression thinking it was an improvement. Fix: calibrate the judge against human judgments before using it at scale. Target >80% agreement on the cases that matter.

---

**Pitfall 3: Only evaluating the happy path.**
The tell: your eval set is 20 normal inputs that all work well. You have never tested edge cases, adversarial inputs, or regressions. The first time production sees an unusual input, it fails. Fix: explicitly add hard, adversarial, and regression cases. Aim for at least 30% non-normal cases.

---

**Pitfall 4: Changing multiple variables between runs.**
The tell: you upgrade the model and change the prompt at the same time. The eval score improves. You attribute it to the model upgrade, but it was actually the prompt change — and the model upgrade regressed one case that the prompt change obscured. Fix: change one variable per eval run.

---

**Pitfall 5: Evaluating generation quality but not retrieval quality.**
The tell: your RAG system's eval measures whether the final answer is correct. You optimize the generator. But the real problem is retrieval missing the relevant chunk; the generator cannot compensate. Fix: measure retrieval recall separately. Fix retrieval before optimizing generation.

---

## Terms Used

- **Eval (evaluation)**: A systematic measurement of system quality on a defined test set.
- **Offline eval**: Running the system on a fixed dataset and scoring outputs — no live traffic involved.
- **Online eval**: Sampling and scoring live production traffic.
- **LLM judge**: A second LLM used to score the outputs of the system under test.
- **Regression suite**: The set of test cases that must always pass — cases corresponding to known bugs that have been fixed.
- **Recall@k**: The fraction of queries for which the relevant item appears in the top-k retrieved results. A retrieval quality metric.
- **Rubric scoring**: Evaluating output against a checklist of quality criteria rather than against an exact expected string.
- **Groundedness**: Whether claims in the model's output are supported by provided source material.
- **Calibration (eval)**: The process of validating that an LLM judge's scores align with human judgments before using it at scale.

---

## Going Deeper

**Read:** Hamel Husain's writing on LLM evals (hamel.dev) — the most practical public resource on building real eval systems.

**Tools:** LangSmith, Langfuse, Braintrust, and Weave all provide eval frameworks with LLM judge support. Pick one and wire it into your pipeline before you need it, not after.

**Practice:** Set up a nightly eval run for one production LLM feature. Send the results to a Slack channel. Treat any score drop over 5% as a P1 to investigate.

**Bridge to L09 — Failure Modes:**
Your eval suite will catch many failures. L09 goes deeper on the patterned failure modes that deserve special attention: hallucination, prompt injection, and jailbreaks. Understanding these failure modes lets you add targeted test cases and targeted defenses to your system.
