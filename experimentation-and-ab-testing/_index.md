# Experimentation & A/B Testing

> Running trustworthy experiments on a product.

## The ladder

1. [What an Experiment Claims](./lessons/L01-what-an-experiment-claims.md) — An A/B test buys a causal claim about a change; control vs treatment, the counterfactual, and why before/after or cohort comparisons are not experiments.
2. [Randomisation & Assignment](./lessons/L02-randomisation-and-assignment.md) — Random assignment is the entire source of the causal claim; deterministic hashing, unit of randomisation, hash quality, and sticky bucketing.
3. [Exposure & Instrumentation](./lessons/L03-exposure-and-instrumentation.md) — Assignment is not exposure; client vs server-side decisioning, the flicker problem, and the event-quality defects that manufacture fake results.
4. [Metrics, OEC & Guardrails](./lessons/L04-metrics-oec-and-guardrails.md) — Choosing what better means before launch: the OEC, primary/secondary/guardrail tiers, ratio metrics, and proxy-metric traps.
5. [Power, MDE & Sample Size](./lessons/L05-power-mde-and-sample-size.md) — Sizing a test before launch: variance, power, minimum detectable effect, duration, and CUPED as a way to buy power without buying traffic.
6. [P-values, Intervals & the Two Engines](./lessons/L06-p-values-intervals-and-the-two-engines.md) — What the readout actually licenses: p-values and the four things they are not, confidence intervals, practical significance, and frequentist vs Bayesian engines side by side.
7. [Sample Ratio Mismatch & Trust Checks](./lessons/L07-sample-ratio-mismatch-and-trust-checks.md) — SRM is the canary: a chi-squared test against the intended split, the four-stage root-cause taxonomy, vendor alerting with auto-rollback, and A/A tests.
8. [Peeking, Sequential Testing & Multiple Comparisons](./lessons/L08-peeking-sequential-and-multiple-comparisons.md) — How looking too often and slicing too finely turn a valid method into a fake-win generator, and the two legitimate fixes.
9. [Flags, Guarded Rollouts, Targeting & the Landscape](./lessons/L09-flags-guarded-rollouts-and-targeting.md) — Picking the right mechanism: flags deliver, experiments measure, guarded rollouts sit between; plus targeting, holdouts and the current vendor landscape.
10. [Judgment: Deciding, and Being Wrong Well](./lessons/L10-judgment-and-organisational-reality.md) — When not to experiment, the time-based threats to validity, turning results into decisions, and the organisational failure modes that misread good data.

## Reference

- [Rubric](./rubric.md) — rate yourself 1-10
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
- [Tools](./tools.md) — the instrument panel
- [Debug](./debug.md) — the debugging playbook
- [High-level lesson](./high-level-lesson.md) — the whole guide as one standalone file
</content>
