# LLM App Evaluation

> Evals and regression harnesses for LLM features.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Why Vibes-Testing Fails](./lessons/L01-why-vibes-testing-fails.md) | Eyeballing a few outputs cannot scale past non-determinism and plausible-looking failure, so every prompt change is an unprovable gamble until you measure. |
| 2 | [Your First Eval Harness](./lessons/L02-your-first-eval-harness.md) | A list of inputs with expected outputs, run in a loop for a pass/fail count, is a test file for model behavior and catches regressions eyeballing never will. |
| 3 | [Building the Golden Set](./lessons/L03-building-the-golden-set.md) | Curate a representative dataset of real inputs with trusted ground-truth answers, mined from production rather than invented at your desk. |
| 4 | [Adversarial and Edge Cases](./lessons/L04-adversarial-and-edge-cases.md) | Deliberately author boundary inputs, prompt-injection attempts, and permanent regression cases from every fixed bug, mapped by category of failure. |
| 5 | [Deterministic Metrics: Exact-Match to Semantic Similarity](./lessons/L05-deterministic-metrics.md) | Choose code-based scorers deliberately — exact/normalized match, schema checks, embedding cosine similarity — and name each one's blind spot before trusting it. |
| 6 | [LLM-as-Judge and Rubric Scoring](./lessons/L06-llm-as-judge-and-rubrics.md) | Use a model to grade open-ended output against an explicit rubric, guarding against position, verbosity, and self-preference bias and calibrating against human labels. |
| 7 | [Offline vs Online Evaluation](./lessons/L07-offline-vs-online-eval.md) | Run a fast offline suite in dev to catch known regressions and sample live production traffic with human review to discover the failure modes you never imagined. |
| 8 | [Regression Gates in CI](./lessons/L08-regression-gates-in-ci.md) | Wire the offline suite into CI so a score drop fails the build, using thresholds and repeats that tolerate non-determinism and a bounded cost budget. |
| 9 | [Tracking Versions and Detecting Drift](./lessons/L09-version-tracking-and-drift.md) | Record scores against every prompt and model version and diff a new model per slice before swapping, to catch silent regressions that averages hide. |
| 10 | [Eval Strategy as Architecture](./lessons/L10-eval-strategy-as-architecture.md) | Decide what is worth measuring, tie every metric to real product harm, defend against Goodhart's law and eval overfitting, and run the suite as a living product. |
