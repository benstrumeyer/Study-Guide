# L07 — Performance Budgets and Detecting Regressions in CI

> **A measurement without a threshold is a curiosity; a threshold without a gate is a suggestion**: turn your trusted numbers into enforceable limits and wire them into the pipeline before the slow commit ships.

**Tier:** Advanced  ·  **Lesson handle:** A performance budget written as an enforceable threshold plus a CI check that compares against a same-hardware baseline over multiple runs, with a rationale for the statistical threshold and for whether it blocks the PR or alerts.

---

## Intuition

Imagine your team has agreed on a household budget: groceries get $400 a month, dining out gets $200, and entertainment gets $100. That agreement does two things at once. First, it makes the limit explicit — there is no longer any ambiguity about whether a $180 dinner for two is fine or excessive. Second, and more subtly, it shifts the decision out of the moment. You do not relitigate the question each time you open your wallet. The limit was set calmly, when nobody was hungry and nobody was in a rush, from a clear view of the numbers. It is a pre-commitment device.

A performance budget works the same way. You decide — calmly, in advance, with the data in front of you — that the p99 response time for your checkout endpoint cannot exceed a certain value, that the JavaScript bundle shipped to a mobile device cannot exceed a certain size, that the import time for a CLI tool cannot cross a certain threshold. Once that number is written down and agreed upon, every subsequent change has a clear test: did it stay under budget?

A CI gate is the alarm at the door that rings automatically the moment someone tries to overspend. Without it, the budget is aspirational. With it, the budget has teeth. The gate runs on every pull request, compares the candidate branch against the budget, and blocks merge (or fires an alert) before the regression reaches production. Performance becomes prevention rather than firefighting — you catch the slow commit before your users do.

Here is the wrinkle that makes this harder than a household budget: the scale at the door is bolted to a wobbly cloud floor. CI runners are shared, virtualized, subject to noisy neighbors, and they drift in behavior from run to run. If you set a naive gate — "fail if the candidate is slower than the last recorded number" — you will get constant false alarms from runner variance alone. People will start ignoring the gate, then disabling it, and then you have the worst of both worlds: a flaky test that burned trust without ever catching a real regression. The central skill of this rung is designing gates that are honest about the noise they live in.

---

## What's actually happening

### A performance budget

A performance budget is an explicit, written-down threshold for a metric that is tied, by a traceable argument, to something users or the business actually feels.

The traceability is the important part. "Bundle size under 200 KB" is a budget. "Bundle size under 200 KB because at that size, median mobile users on a 4G connection see the page become interactive in under three seconds, which is our product's SLO for time-to-interactive" is a budget with a rationale. The rationale matters because it tells you how to adjust the budget when circumstances change, and it prevents the budget from becoming an arbitrary number that people argue about emotionally.

Common metrics that make good budgets:

- **Latency at a percentile**: the p99 response time for a specific endpoint or operation. P99 captures the tail experience — the 1-in-100 request that goes badly. P50 captures the median. Which one you budget depends on your SLO.
- **Binary size or bundle size**: the compressed size of an artifact shipped to users. Pure bytes, no statistics needed — it either fits or it doesn't.
- **Benchmark time for a critical operation**: the wall-clock or CPU time for a specific, isolated operation as measured by a reproducible benchmark. Useful for library code, CLI tools, build systems.
- **Allocation rate or peak memory**: relevant when GC pressure or memory limits are the constraint.
- **Build time or test time**: a developer-experience budget — keeping the feedback loop short.

The budget itself is a number with a direction: "this metric must stay at or below X" (for latency or size) or "at or above X" (for throughput). It is written into a config file, a YAML spec, or a CI check definition — somewhere that is version-controlled, reviewed, and not stored only in someone's head.

### Enforcing in CI

The premise of CI-based performance enforcement is simple: check every candidate before it merges, while it is still cheap to reject. A regression caught in a pull request costs one conversation. The same regression caught in production costs an incident, a rollback, an on-call page, and the reputational damage of users noticing before you did.

This flips the default posture of most engineering teams, which treat performance as a reactive concern: something you measure after a complaint arrives. "Performance as prevention" means the measurement runs continuously, the threshold is known in advance, and the gate catches the overspend automatically.

The workflow fits naturally into a CI pipeline. After the unit tests pass and the build succeeds, a benchmark job runs: it measures the metric on the candidate branch, compares it against the budget (or a baseline), and either passes or fails the check. The result is visible in the pull request, right next to the test results.

### The core problem: CI runner noise

Here is where naive approaches fail. A CI runner is not a controlled environment. It is typically a virtual machine on shared hardware, running alongside jobs from other teams or other customers. The CPU frequency may be throttled. Another job may be saturating the network card or the disk. The kernel scheduler may give your process less favorable slices on one run versus another. Background processes may fire during your benchmark window.

The result is that the same benchmark, run twice in succession on the same commit on the same CI provider, will often produce numbers that differ by several percent. Five percent noise is common. Ten percent is not unusual on busy runners. On some providers, variance is even higher.

Now imagine you set a gate: "fail if this benchmark is more than 2% slower than the last recorded number." With 5% natural noise, that gate will fire constantly on unchanged code. The team will see it fire three times in a row on a refactoring PR that has nothing to do with performance. They will add `[skip perf]` to their commits. Within a month, the gate is dead.

The noise floor is not a minor inconvenience. It is the central design constraint of any CI performance system. Every technique described in the next section is a response to it.

### Mitigations

**Same-hardware, same-run baseline comparison.** The most powerful mitigation is to never compare against a number stored from a previous run on potentially different hardware. Instead, in the same CI job, on the same runner, measure both the baseline branch (usually `main`) and the candidate branch. Check out `main`, run the benchmark, record the number. Check out the candidate, run the benchmark, record the number. Compare the two. This is not perfect — the runner's state changes between the two measurements — but it eliminates the entire class of between-run, between-machine hardware variance. The two measurements share the same hardware generation, the same VM configuration, the same overall load on that runner. What remains is within-run variation, which is substantially smaller.

```yaml
# .github/workflows/perf-gate.yml (excerpt)
- name: Benchmark baseline (main)
  run: ./bench.sh --branch main --runs 10 --out baseline.json
- name: Benchmark candidate
  run: ./bench.sh --branch "$GITHUB_HEAD_REF" --runs 10 --out candidate.json
- name: Compare against threshold
  run: ./compare.sh baseline.json candidate.json --max-regression-pct 15
```

*Same-run, same-runner comparison — baseline and candidate measured back to back before the threshold check.*

**Multiple runs and a statistical threshold.** Run the benchmark not once but several times for each branch (five, ten, twenty — the right number depends on how noisy the runner is and how sensitive the budget is). Take the median or a low percentile of those runs. Now compare distributions, not single numbers. A real regression — a code change that made the operation 20% slower — will show up consistently across all runs. Runner noise will be random across runs and will wash out in the aggregate.

The statistical threshold is the rule you apply to decide whether the difference between the two distributions is a signal or noise. A simple but effective approach is a percentage threshold: "flag if the candidate's median is more than X% higher than the baseline's median." The X must be calibrated to the noise floor of your specific runners. If you measure that your runners have 5% natural variance, your threshold should be larger than 5% — perhaps 10% or 15% — so that genuine regressions clear the threshold and random noise does not. This feels uncomfortable because it means a 6% regression could slip through. But a gate that fires on noise will be disabled, and a disabled gate catches nothing. It is better to catch the 15% regressions reliably than to catch nothing reliably.

More sophisticated approaches use statistical tests — a Mann-Whitney U test or a Welch's t-test across multiple runs — to ask whether the two distributions are likely to come from the same underlying process. These give you a p-value and let you set a significance level. They are more principled but also harder to explain to a team, which matters for adoption.

**Trend tracking across many commits.** A single-delta comparison catches large, sudden regressions. It misses slow drift: the case where every PR adds 1% of latency and, six months later, the endpoint is twice as slow. No single PR crossed the threshold. The cumulative damage is enormous.

The mitigation is to plot the benchmark result over many commits and look for a trend. Tools built for continuous benchmarking store every measurement in a time-series database keyed to the commit SHA. You can then render a chart of the metric's history, fit a trend line, and alert if the slope of the trend exceeds a threshold even if no single point does.

Trend detection requires storing history. That means choosing a storage layer (a database, a file in the repo, a hosted service), defining the retention policy, and ensuring the data is query-able. This is operational work, not just benchmark work. But it is the only defense against slow drift, which is in practice responsible for a large share of production performance regressions.

**Treating large jumps differently from wobble.** Not all regressions are equal. A 3% regression on a noisy runner is ambiguous. A 40% regression is unambiguous. A CI system can apply different logic to each: low-confidence small deltas trigger an alert and a request for the author to investigate; high-confidence large deltas block the PR unconditionally. This two-tier approach preserves the gate's usefulness for obvious regressions while avoiding false alarms on ambiguous ones.

### Continuous benchmarking as a standing system

A one-off benchmark check is fragile. It runs once, you pay attention when it is new, and then it slowly becomes stale — the baseline drifts, the metric becomes irrelevant, and the gate is not maintained. Continuous benchmarking is the discipline of treating benchmark infrastructure the same way you treat test infrastructure: it runs on every commit, the results are stored, the dashboards are maintained, and ownership is clear.

The minimal continuous benchmarking system has four parts:

1. **A benchmark suite** — reproducible, isolated benchmarks for each critical operation, living in the repository alongside the code they measure.
2. **A CI job** — runs on every PR and on every merge to `main`; stores results with the commit SHA.
3. **A history store** — a time-series of past results, keyed to commit and branch.
4. **A comparison layer** — takes two results (baseline and candidate, or adjacent points in history) and applies the statistical threshold to decide pass/fail/alert.

Off-the-shelf tools exist for each language ecosystem that provide most of this. They handle the same-run comparison, multi-run averaging, result storage, and often the charting. You do not typically need to build this from scratch, but you do need to configure it thoughtfully — specifically, you need to set the threshold to match your actual noise floor, which requires measuring your runners first.

### Where to put the gate: block vs. alert

The most consequential decision in a CI performance system is whether a failing gate blocks the PR from merging or merely fires an alert (a notification, a Slack message, a comment, a failing-but-not-blocking check).

The argument for hard blocking: if you can merge code that crosses the threshold, the threshold means nothing. The whole point of a budget is that you live under it. A soft alert that is routinely merged past is not a budget — it is a suggestion. If you believe the false-alarm rate is low enough that a genuine alarm is more likely than a noise alarm, block.

The argument for alerting without blocking: if the false-alarm rate is high — because the runners are noisy, the threshold is tight, or the benchmark is inherently variable — hard blocking will generate constant friction on every PR. Teams will fight the gate, override it, or disable it. The collateral damage to developer experience poisons the well for future performance work. If you cannot get the false-alarm rate low enough to block without generating constant friction, alert instead, and invest in improving the measurement infrastructure until you can block.

The false-alarm cost decides. A false alarm on a hard block costs a developer's time investigating a spurious failure, an argument about whether the regression is real, and eroded trust in the system. A false alarm on an alert costs slightly less — the developer sees a comment, decides to ignore it, and moves on. The difference is not enormous, but it accumulates. If your CI performance gate fires on 30% of PRs with no real regression, and each false alarm costs half an hour of investigation across the team, that is a significant ongoing tax on developer productivity.

In practice, most teams start with alerting, tune the threshold until they understand the noise floor, and then move critical metrics to hard blocking once they have confidence in the signal. This is the right order of operations.

A second dimension: which metrics are worth blocking on? A metric directly tied to an SLO — the p99 latency of a revenue-critical endpoint — is a good block candidate. A metric that is loosely correlated with user experience is a good alert candidate. A metric that is purely operational (build time) should probably never block a PR, since it only affects internal velocity. Segment your metrics by impact and apply the block/alert decision accordingly.

---

## The workflow (copy this)

**Before you start:** you need an existing baseline measurement — a trusted run of the benchmark on the current `main` branch, from a stable commit, on the hardware you will use for CI. Everything else is built on top of that number.

**Step 1: Pick the metric tied to a user-facing concern.**

Identify what operation or output users actually feel. Not "performance in general" — a specific, measurable quantity. Name the endpoint, the operation, the artifact. Decide which statistical form of the metric you care about: p50, p95, p99, max, or a plain elapsed time. Write down why this metric connects to user experience or business outcomes. If you cannot write that rationale, pick a different metric.

**Step 2: Set the threshold from a trusted baseline plus headroom.**

Run the benchmark many times on stable, representative hardware — not a busy developer laptop, not a noisy shared CI runner during peak hours. Compute the median (or p95 if you are being conservative). That is your baseline. Add a headroom percentage — enough to absorb natural run-to-run variance without tripping the alarm. The headroom should be larger than the noise floor you measured. Write the threshold into a config file in the repository. That config file is reviewed, version-controlled, and has a clear owner.

**Step 3: Measure baseline and candidate on the same hardware, in the same CI run.**

In your CI job, do not compare the candidate against a stored historical number. Instead, check out the baseline branch (usually `main`), run the benchmark N times, record the results. Then check out the candidate, run the benchmark N times, record the results. Both measurements happen on the same runner, in the same job, back to back. This collapses between-machine variance into within-run variance.

**Step 4: Run multiple times and apply the statistical threshold.**

Aggregate the N runs for each branch: compute the median, or the mean, or the minimum — choose the aggregation that is most meaningful for your use case and document it. Compare the two aggregates. Apply the threshold rule: does the candidate's aggregate exceed the baseline's aggregate by more than the allowed percentage? If yes, the gate fires. If no, the gate passes. The decision is deterministic from the numbers; there is no human judgment in the critical path.

**Step 5: Store the result and track the trend.**

After every run — both on PRs and on merges to `main` — persist the benchmark result to a history store tagged with the commit SHA, branch name, and timestamp. On PRs, store both the baseline and candidate results. On merges to `main`, the merged commit's numbers become the new baseline for subsequent comparisons. At a cadence that makes sense for your team (weekly, per release), review the trend chart and look for slow drift that is not triggering individual-PR alarms.

**Step 6: Decide block vs. alert based on false-alarm cost.**

For each metric in your budget, explicitly choose: does a failing gate block the PR from merging, or does it comment with a warning? Document the reason for each choice in the config file. Revisit the decision whenever you change runners, tighten the threshold, or observe the false-alarm rate changing. If a hard-blocking gate is firing on more than a small percentage of PRs with no confirmed regression, it is miscalibrated — loosen the threshold or move to alerting.

---

## Produce the artifact

The artifact for this rung is a **budget-and-gate spec**: a structured document (or config block) that captures everything needed to run and interpret the CI check for one metric. Write one of these for each metric in your performance budget.

```markdown
## Performance Budget Spec — <Metric Name>

### Metric
- **What is measured:** <the specific operation or artifact>
  Example: "Wall-clock time for `POST /api/checkout` at p99 over 1,000 requests"
- **Why this metric:** <one sentence tying it to user experience or an SLO>
  Example: "Checkout latency above 800ms correlates with measurable drop in conversion rate per our SLO."

### Threshold
- **Limit:** <the threshold value with direction>
  Example: "p99 latency must not exceed 750ms"
- **How the threshold was set:** <baseline value + headroom reasoning>
  Example: "Median of 50 runs on the CI runner was 520ms; threshold is 750ms to absorb runner variance (~15%) plus a safety margin."

### Baseline Source
- **What counts as baseline:** <branch or commit>
  Example: "The HEAD of `main` at the time the PR CI job runs, measured in the same job."
- **Measurement approach:** <same-run or historical, with rationale>
  Example: "Same-run: baseline and candidate both measured on the same CI runner in the same job to eliminate between-machine variance."

### Measurement Protocol
- **Number of runs per branch:** <N>
  Example: "10 runs per branch."
- **Aggregation:** <median / mean / min / p95>
  Example: "Median of 10 runs."
- **Warm-up:** <are warm-up runs discarded? How many?>
  Example: "First 2 runs discarded as warm-up; median taken over remaining 8."

### Statistical Rule
- **Comparison:** <candidate aggregate vs. baseline aggregate>
- **Threshold type:** <percentage above baseline / absolute delta / statistical test>
  Example: "Gate fires if candidate median exceeds baseline median by more than 15%."
- **Rationale for the percentage:** <why this number>
  Example: "Measured runner noise floor is approximately 8%; 15% threshold provides margin while reliably catching regressions above ~20%."

### Gate Decision
- **Block or alert:** <block / alert / block-above-X-alert-above-Y>
  Example: "Alert (not block) — runner noise makes false-alarm rate too high for comfortable blocking; revisit after migrating to dedicated runners."
- **Rationale:** <why this decision>
  Example: "False-alarm cost: ~30 min investigation per occurrence. Estimated false-alarm rate at current threshold: ~10% of PRs. Blocking would generate ~2 false alarms per week across the team."

### Trend Tracking
- **History stored:** <yes/no, where>
  Example: "Yes, in the `perf-history` branch of the repo as a JSON time series."
- **Drift alert rule:** <how slow drift is caught>
  Example: "Alert if the 30-commit rolling median increases by more than 5% relative to the 90-commit rolling median."
```

Filling this template for each of your critical metrics forces the decisions that most teams make informally, if at all. The threshold, the baseline source, the statistical rule, and the block/alert decision are all explicit, reviewable, and auditable. When the gate misfires, you know exactly which parameter to adjust and why. When a new team member asks "why does this check exist?", the rationale is in the file.

---

## Pitfalls

**Pitfall 1: Comparing against stored historical numbers on different hardware.**

The tell: your CI gate fires after a runner upgrade, a provider migration, or a change to the CI machine type — even though the code didn't change.

Fix: always measure baseline and candidate in the same CI run, on the same runner instance, back to back. Never store a single historical number and compare future runs against it naively. If you must compare against historical data, you need explicit hardware versioning in your history store and logic to compare only against measurements from machines of the same type.

**Pitfall 2: Gating on a single noisy run.**

The tell: the gate passes on one retry and fails on another for the same commit. People add `[skip perf]` or retry the CI job to get a pass.

Fix: run the benchmark multiple times per branch (at minimum five, ideally ten or more) and compare aggregates — medians or means — not individual measurements. A single run is not a measurement; it is a sample. The noise floor of a single run on a shared CI runner is too high to draw conclusions from.

**Pitfall 3: Hard-blocking with a threshold tighter than the noise floor.**

The tell: the gate fires on a large fraction of PRs that have no performance-relevant changes. People start bypassing it, or it gets disabled entirely. "The perf gate is broken" becomes common team lore.

Fix: measure the actual noise floor of your CI runners before setting the threshold. Run the same benchmark twenty times on the same commit on your actual CI infrastructure. Compute the spread. Set the threshold to be comfortably above that spread — at least 1.5x the observed variance, ideally 2x. If the noise floor is too high for any useful threshold, invest in quieter runners (dedicated hardware, core isolation) before trying to enforce tight budgets.

**Pitfall 4: Ignoring slow drift because each individual step is below threshold.**

The tell: no PR ever trips the gate, but over six months the metric has climbed 40%. Each individual PR added less than the threshold, so each passed. The cumulative regression is invisible until someone notices the trend chart — or until users complain.

Fix: track the trend over many commits, not just the per-PR delta. Store benchmark results in a time series, plot the history, and add a separate drift alarm: if the rolling median over the last N commits has increased by more than X% relative to the rolling median over the previous M commits, fire an alert. This catches regressions that are assembled one small step at a time.

**Pitfall 5: Budgeting a metric users don't feel.**

The tell: the team is proud that the gate is green and the budget is met, but user-facing latency is still bad. The budget metric and the user experience are disconnected.

Fix: before choosing a metric, trace the path from that measurement to something a user perceives. "This benchmark measures the isolated hot path in isolation" is not the same as "this benchmark measures what the user experiences on the real endpoint under real traffic." Benchmark times for isolated operations can diverge from end-to-end latency because of I/O, network, serialization, GC pressure, and concurrency effects that the benchmark does not exercise. Budget the metric closest to the user experience you actually care about; use isolated benchmarks as a supplement, not a substitute.

**Pitfall 6: No headroom, so normal variance trips the gate constantly.**

The tell: the gate was set to the exact baseline value — no margin — and it fires on every run because the benchmark varies naturally by a few percent.

Fix: headroom is not optional. It is the gap between the baseline and the threshold that absorbs natural variance. The right amount of headroom is calibrated from the noise floor: measure the run-to-run spread, then set the threshold above it. Headroom also absorbs minor environmental changes — a library version bump, a kernel update on the CI runner — that change benchmark behavior without changing user experience meaningfully. A gate with no headroom is a gate that will be disabled.

---

## Terms used

- **Performance budget**: an explicit, written-down threshold for a specific metric, chosen because crossing that threshold harms users or violates an SLO. The budget is pre-committed, version-controlled, and owned.

- **Regression**: a measurable worsening of a metric relative to a prior state. A performance regression is a change that made something slower, larger, or more resource-intensive. Not every regression is user-visible; the budget determines which ones matter.

- **CI (continuous integration)**: the practice of automatically running tests (and, for this rung, benchmarks) on every proposed code change before it merges. CI turns a human-review step into an automated gate.

- **Baseline**: a trusted measurement of the metric on the current stable branch, against which the candidate's measurement is compared. The baseline must be measured with the same protocol as the candidate to be a valid comparison point.

- **Continuous benchmarking**: the discipline of running benchmarks automatically on every commit, storing the results in a time series, and using that history for both per-PR comparison and trend analysis. It is to performance what continuous integration is to correctness.

- **Flaky test**: a test that produces different results across runs on unchanged code, due to environmental non-determinism rather than real code behavior. A performance gate that fires due to runner noise rather than real regressions is a flaky test, with the same consequences: erosion of trust and eventual disabling.

- **Statistical threshold**: the rule applied to aggregated multi-run measurements to decide whether the difference between baseline and candidate constitutes a signal or noise. Can be a simple percentage above baseline, an absolute delta, or a formal statistical test with a significance level.

- **Trend / drift**: the slow accumulation of small performance changes over many commits, each individually below the per-PR threshold. Trend detection requires a time-series history and comparison of rolling aggregates, not just adjacent commits.

- **SLO (service level objective)**: a target for how reliable or fast a system must be, expressed as a measurable commitment. Example: "the checkout endpoint must respond within 500ms at p99 for 99.9% of requests per calendar month." Performance budgets are ideally derived from SLOs so that the connection to user impact is explicit.

- **Gate (block vs. alert)**: the decision about what happens when a CI performance check fails. A block gate prevents the PR from merging; an alert gate fires a warning (comment, notification) but allows merge. The choice is driven by the false-alarm cost: how often does the gate fire on non-regressions, and how expensive is each false alarm?

- **Noise floor**: the minimum observable variance in a benchmark due to environmental factors — scheduler jitter, noisy neighbors, frequency scaling, memory bus contention — rather than code behavior. The noise floor sets the lower bound on any meaningful threshold: you cannot reliably detect regressions smaller than the noise floor.

- **Regression gate**: the CI check that applies the budget threshold to the comparison result and returns pass, fail, or alert. The gate is the operational realization of the budget.

---

## Going deeper

**Read:** If you want to understand the theory behind statistical comparison of benchmark distributions — the Mann-Whitney U test and its properties for benchmark data — standard statistical texts cover the mechanics, and the rationale for preferring non-parametric tests (which make no assumption about the distribution being normal) for benchmark data is well-established in the systems performance literature.

**Practice:** Set up a minimal continuous benchmarking loop in your own project. Pick one operation, write one benchmark, and add a CI job that runs the benchmark on both `main` and the candidate branch in the same job, computes the medians, and comments the delta on the PR. You don't need sophisticated infrastructure for the first version. Run it for a few weeks and observe the natural variance of your runners — that observation will tell you everything you need to set the right threshold.

**Experiment with threshold calibration:** Before setting any gate, run your benchmark 30 times on the same commit on your CI runners. Plot the distribution of results. The spread of that distribution is your noise floor. Any threshold tighter than 2x the standard deviation of that distribution will produce false alarms regularly.

**Bridge to Rung 8 — Load and stress testing:**

The budgets and gates you've built in this rung cover the behavior of a single operation in isolation: one request, one benchmark call, one file processed. That is necessary but not sufficient. Production systems are not hit one request at a time. They face concurrent traffic, shared resource contention, queue buildup, and feedback loops between components that only appear under load.

Rung 8 asks the next question: what does the system do when many users are hitting it simultaneously? How does latency change as throughput increases? At what request rate does the system saturate — the "throughput knee"? Answering those questions requires a different instrument than a benchmark: a load test. Load tests model realistic traffic shape, ramp it up to find the saturation point, and can reveal bottlenecks — connection pool exhaustion, lock contention, database query pile-up — that are invisible in single-operation benchmarks.

The budgets you set in this rung become inputs to load testing: you know the latency target, and the load test tells you the throughput at which you can actually meet it.
