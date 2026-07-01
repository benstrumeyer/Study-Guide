# Software Quality & Metrics — Measuring What "Good" Looks Like Without Gaming It — Dictionary

Every term used across the ten-rung ladder, defined in plain English so you can read any lesson without stopping to guess.

---

- **Assertion-free test**: A test that runs code without checking any output — it passes as long as nothing throws an exception. It inflates coverage numbers while providing almost no signal about correctness.

- **Benchmark trajectory**: The direction and rate of change of a metric over time rather than its absolute value. "Coverage has risen from 42 % to 61 % over six months" is a trajectory; "coverage is 61 %" is a snapshot.

- **Bit-rot**: The gradual degradation of code quality that happens even when nobody touches a file — surrounding frameworks evolve, assumptions become stale, and the code silently falls out of alignment with the rest of the system.

- **Blameless analysis**: A post-incident review practice that focuses on what happened in the system — what conditions made the failure possible — rather than who made a mistake. It produces actionable improvements instead of defensive silence.

- **Block versus inform**: The choice of whether a quality signal halts a process (blocks a merge, fails a build) or simply reports a finding for a human to weigh. High-confidence signals on critical paths block; lower-confidence or exploratory signals inform.

- **Bottleneck**: The single stage in a delivery pipeline that limits overall throughput — the place where work queues up because it is processed more slowly than it arrives. Improving any other stage first has no net effect on end-to-end speed.

- **Boy-scout rule (leave it better)**: The practice of making a small, targeted improvement to any code you touch as part of normal feature work — fixing a confusing name, removing a dead branch — without attempting a full refactor. It distributes paydown across every commit rather than batching it.

- **Benchmark trajectory**: See above.

- **Change failure rate**: The fraction of deployments that result in a degraded service or require a hotfix, rollback, or patch. One of the four DORA metrics; it measures the reliability side of delivery.

- **Change frequency**: How often a particular file, module, or service is modified. High change frequency makes a location more valuable to pay down because the interest on debt there is charged more often.

- **Change-coupled defects**: Bugs that appear specifically because two or more files that should have been changed together were not — the failure lives in the gap between components that evolved in sync implicitly but had no enforced contract.

- **Code churn**: The volume of lines added, deleted, or modified in a file or module over a window of time. High churn combined with high defect rate is a strong signal of structural instability.

- **Code duplication**: Identical or near-identical logic that exists in more than one place in the codebase. It is a debt because every change to the shared concept must be applied multiple times, and mismatches between copies become bugs.

- **Code smell**: A surface characteristic of code — excessive length, deep nesting, a method that takes a dozen parameters — that suggests a likely structural problem without proving one. Smells are prompts for investigation, not verdicts.

- **Cognitive complexity**: A measure of how hard a function is to read and reason about, weighted for control-flow nesting and jumps that break linear reading. It correlates better with review difficulty than raw cyclomatic complexity does.

- **Counter-metric**: A second metric paired with the primary one specifically to catch the easiest gaming paths. If you measure deployment frequency, a counter-metric might be the rate of rolled-back deployments, making it costly to ship empty releases.

- **Coverage gate**: A quality gate that fails the build when test coverage falls below a configured threshold. It prevents coverage from eroding over time but is only valuable if the tests themselves contain real assertions.

- **Cyclomatic complexity**: The number of independent paths through a function, computed by counting branches. A rough proxy for testing difficulty and defect likelihood; most style guides flag functions above a threshold (commonly ten or fifteen) for review.

- **Definition drift**: The gradual, unnoticed change in what a metric actually measures because the events being counted are redefined, scoped differently, or recorded in a new system. It makes trend lines misleading even when the underlying system is unchanged.

- **Deliberate-and-prudent debt**: Technical debt taken knowingly and for a good reason — shipping a known shortcut now to meet a deadline, with a written record of what was deferred and why. It is the only kind of debt that can be managed well.

- **Deliberate-and-reckless debt**: Technical debt taken knowingly but carelessly — "we'll never have time to fix it anyway" — without a plan and without caring about the consequences. It accumulates fast and is rarely paid down.

- **Demoting a metric**: Removing a metric from a dashboard, gate, or review where it carried stakes, reducing it to a background signal or dropping it entirely. Done when a metric has been gamed to the point of being meaningless, or when the proxy-goal correlation has broken down.

- **Deployment definition**: The precise, agreed-upon description of what counts as a deployment for the purpose of DORA measurement — which environments, which artifact types, which automated steps must complete. Without this definition, different teams measure different things and the number is not comparable.

- **Deployment frequency**: How often code is successfully deployed to production (or the equivalent release environment). One of the four DORA metrics; high frequency indicates a healthy, low-batch delivery pipeline.

- **Distribution (of a metric)**: The full shape of values across all observations — the histogram, the percentiles, the tail. A distribution reveals whether the average is distorted by outliers and whether performance is consistent or bimodal.

- **DORA metrics**: The four delivery performance indicators identified by the DevOps Research and Assessment program: deployment frequency, lead time for changes, change failure rate, and failed-deployment recovery time. They measure both throughput and stability and are the most widely validated framework for delivery performance.

- **Escaped defect**: A bug that reached a user — production, customer, or end-to-end acceptance — rather than being caught in an earlier stage such as unit tests, code review, or staging. Each escaped defect represents a gap in the verification layer.

- **Escaped-defect rate**: The fraction of total defects (or the count per deployment) that escape to production rather than being caught earlier. A rising escaped-defect rate signals that verification layers are weakening even if deployment frequency is climbing.

- **Failed-deployment recovery time (MTTR)**: The time elapsed from when a deployment-caused failure is detected to when service is restored. One of the four DORA metrics; it measures resilience and the effectiveness of rollback and recovery procedures.

- **Feature flag flip**: A deployment-like event in which a code path already present in production is enabled for users by changing a configuration flag rather than shipping new code. Whether this counts as a "deployment" for DORA purposes must be decided explicitly in the deployment definition.

- **Flow (measurement)**: Tracking work as it moves through the delivery pipeline — time spent in each stage, queue depths, handoff latency — rather than only measuring outputs at the endpoints. Flow measurement finds bottlenecks that endpoint counts miss.

- **Funding case**: The business argument for investing time in technical debt paydown or quality improvement, framed in terms of velocity recovered, defect reduction, or on-call cost avoided. Without a funding case, paydown competes invisibly against feature work and loses.

- **Goal versus proxy gap**: The distance between what you actually want (fewer user-visible failures, faster reliable delivery) and what your metric measures (coverage percentage, deployment count). The gap is where gaming, Goodhart's Law, and misleading trends live.

- **God-file**: A source file that has grown to do far too much — thousands of lines, dozens of responsibilities — because it was the easiest place to add new code. It concentrates change churn, merge conflicts, and cognitive load.

- **Goodhart's Law**: The principle that when a measure becomes a target, it ceases to be a good measure. Once a metric carries stakes, the system optimizes for the metric rather than for the underlying goal it was meant to represent.

- **Guardrail metric**: A secondary metric whose job is to prevent optimization of the primary metric from causing harm elsewhere. It does not need to go up; it just must not go below a floor. Often paired with every throughput or efficiency metric.

- **Hot file**: A file that is both changed frequently and associated with a disproportionate share of defects or incidents. Hot files are the highest-ROI targets for debt paydown because the interest rate on debt there is charged on nearly every sprint.

- **Inadvertent debt**: Technical debt that was taken on without knowing it — a design that seemed correct but turned out to be wrong, a dependency that became a liability. It is discovered rather than chosen and is the hardest kind to plan for.

- **Incentive**: Any force — a reward, a metric, a performance review criterion, a public leaderboard — that shapes the behavior of the people being measured. Understanding incentives is the prerequisite to predicting how a measurement program will be gamed.

- **Incremental paydown**: Paying down technical debt in small, safe slices woven into normal feature work rather than in a dedicated rewrite project. It is lower-risk, easier to fund, and more likely to actually ship.

- **Individual leaderboard (anti-pattern)**: A display that ranks individual engineers by a metric such as lines written, tickets closed, or coverage added. It reliably produces gaming, discourages collaboration, and degrades code quality.

- **Interest (debt)**: The ongoing cost that a piece of technical debt charges on every future change made in or near it — extra time to understand, extra bugs from misunderstanding, extra testing to verify. Unlike financial interest, it compounds with change frequency.

- **Kill switch (for a metric)**: A pre-agreed condition under which a metric is automatically retired or demoted — for example, "if the metric's variance drops below X because the team has converged, we stop tracking it." It prevents metrics from outliving their usefulness.

- **Lead time for changes**: The elapsed time from when a code change is committed (or a ticket created, depending on your definition) to when it is successfully running in production. One of the four DORA metrics; it measures the responsiveness of the delivery pipeline.

- **Lead-time clock (start/stop)**: The precise events that define when the lead-time measurement begins and ends. Common choices for start include first commit, ticket creation, and branch cut; common choices for end include deploy completion and smoke-test pass. The choice must be documented and applied consistently.

- **Linter**: A static analysis tool that enforces a defined set of style, formatting, or simple correctness rules on source code without executing it. Linters catch surface-level problems cheaply and consistently across the entire codebase.

- **Lossy measurement**: A measurement that discards information in the process of reducing reality to a number. All metrics are lossy; the question is whether the discarded information matters for the decision at hand.

- **Measurement charter**: A written document that records, for each metric in a program: what it measures, how it is computed, what events it counts, what it is intended to drive, what its guardrails are, and under what conditions it will be retired.

- **Measurement scope**: The boundary of what is included in a metric — which services, which environments, which time window, which teams. Changing scope without noting it creates false trends.

- **Median versus mean**: The median (middle value when sorted) and the mean (arithmetic average) diverge when a distribution has outliers or a heavy tail. For delivery metrics, medians are almost always more informative because a few very long incidents or slow deployments pull the mean far above the typical experience.

- **Metric altitude**: The level of abstraction at which a metric is defined — individual function, file, service, team, organization. The same underlying phenomenon looks different at different altitudes, and no single altitude is always correct.

- **Metric gaming**: Deliberately or unconsciously optimizing behavior to improve a metric score without improving the underlying thing the metric was meant to measure. Every metric with stakes attached will eventually be gamed.

- **On-call load**: The volume of pages, alerts, and incidents that on-call engineers handle per unit time. High on-call load is a signal of quality problems and is also a direct tax on the team's capacity for feature work and improvement.

- **Outcome over metric**: The principle that the real goal is the observable outcome — fewer user failures, faster delivery, lower on-call load — and that metrics are useful only insofar as they track those outcomes. When a metric diverges from its outcome, follow the outcome.

- **Performance bands**: The ranges (elite, high, medium, low, or similar labels) used by the DORA research to classify teams by their delivery metric scores. They give meaning to absolute numbers and allow teams to locate themselves relative to the industry without requiring a specific competitor to compare against.

- **Pipeline gate**: A check in a CI/CD pipeline that blocks progress to the next stage when it fails. Gates enforce non-negotiable standards automatically; the decision of which signals become gates versus informational findings is a key quality-program design choice.

- **Principal (debt)**: The accumulated structural problem itself — the tangled abstraction, the missing domain model, the copy-pasted logic — as distinct from the interest it charges. You pay down the principal by refactoring; you cannot eliminate the interest without eliminating the principal.

- **Proxy metric**: A measurable quantity used to stand in for a goal that cannot be measured directly. Test coverage is a proxy for thoroughness of verification; deployment frequency is a proxy for the speed of the delivery pipeline.

- **Proxy-goal correlation check**: A periodic review that asks whether the proxy metric is still tracking the goal it was chosen to represent — whether teams with better metric scores are actually experiencing better outcomes. If the correlation has weakened, the metric should be reconsidered.

- **Quality gate**: A defined threshold or rule that code or a build must satisfy before it is allowed to proceed — merge, deploy, or release. Quality gates automate enforcement of a minimum bar and prevent gradual erosion.

- **Rewrite versus refactor**: A rewrite replaces a component from scratch in a separate effort; a refactor restructures existing code incrementally without changing its external behavior. Rewrites are high-risk and frequently fail to ship; incremental refactors are lower-risk but require discipline.

- **Refactoring quarter (anti-pattern)**: A planning pattern in which all technical debt paydown is deferred to a dedicated quarter with no feature work. It rarely ships because business pressure reinstates feature work, and the batch size of change is so large that it introduces new bugs.

- **Remediation**: The act of fixing or mitigating a finding from static analysis, a security scan, or a code review. Remediation rate (findings fixed versus findings opened) is a useful signal of whether a tool's output is being acted on.

- **Return on investment (paydown)**: The ratio of velocity recovered (or defect rate reduced, or on-call load reduced) to the time spent paying down a piece of technical debt. Prioritizing paydown by ROI means targeting debt in high-change-frequency areas before touching frozen code.

- **Rigor fitted to risk**: The practice of applying more thorough quality controls — more tests, stricter gates, more review — to code whose failure would be more costly, and less overhead to low-risk paths. Not every line of code deserves the same verification investment.

- **Ruleset tuning**: The practice of adjusting which rules a static analysis tool enforces — enabling, disabling, or changing thresholds — so that the signal-to-noise ratio is high enough that findings are actually acted on rather than ignored.

- **Single-number temptation**: The organizational pressure to reduce a team's or system's quality to one composite score for easy comparison. A single number always loses information and creates strong incentives to game whichever sub-metric is easiest to inflate.

- **Stakes (attached to a metric)**: Any consequence — bonus, performance rating, public dashboard, job security — that is tied to a metric's value. Stakes reliably change behavior; the higher the stakes, the faster and more creative the gaming.

- **Standing allocation**: A recurring, pre-budgeted portion of sprint capacity reserved for quality work — debt paydown, test improvement, tooling — without requiring a separate approval process each cycle. It normalizes quality investment as a steady operating cost rather than an exceptional event.

- **Static analysis**: The examination of source code for problems without executing it, performed by automated tools. Static analysis can find certain classes of bug, style violations, and structural issues cheaply and at scale.

- **Static analyzer warning**: A specific finding emitted by a static analysis tool — a potential null dereference, an unused import, a complexity threshold exceeded. Warnings are hypotheses about problems; they require human judgment to confirm or dismiss.

- **Story-point inflation**: The gradual increase in story-point estimates for work of equivalent complexity, typically driven by pressure to appear productive or to avoid being assigned more work per sprint. It makes velocity a misleading measure of output over time.

- **Strangler-style replacement**: An incremental replacement strategy in which a new implementation is built alongside the old one, traffic is gradually shifted, and the old code is removed only after the new code has fully proven itself. It reduces the risk of large rewrites by keeping the system live throughout.

- **Suppression (with reason)**: The practice of silencing a specific static analysis warning in a specific location, with a mandatory code comment explaining why the warning does not apply. Suppression without reason is how noise reduction becomes silent quality erosion.

- **Team score (anti-pattern)**: A practice of assigning a single quality or productivity number to a team, especially when it is used to rank teams against each other. It encourages gaming, discourages cross-team collaboration, and obscures whether the number reflects team behavior or system conditions.

- **Technical debt**: Code, architecture, or test infrastructure that works today but imposes a growing cost on every future change because it was built quickly, incorrectly, or without enough understanding of the domain. The metaphor frames it as borrowed time that charges interest.

- **Test coverage**: The percentage of source lines (or branches, or paths) that are executed by at least one automated test. Coverage is a lower bound on testing effort, not an upper bound on quality; untested code is a risk, but tested code is not necessarily correct.

- **Throughput (delivery)**: The rate at which valuable changes flow from development to production. In the DORA framework, deployment frequency and lead time together measure throughput.

- **Trust in the numbers**: The shared belief among a team and its leadership that the metrics being reported reflect reality rather than gaming or distortion. Trust is the prerequisite for metrics to drive good decisions; once lost, it is very hard to rebuild.

- **Type checker**: A tool that verifies that values in a program are used consistently with their declared types, either at compile time or as a separate analysis pass. Type errors are a cheap-to-catch class of bug; a passing type checker does not mean the program is correct.

- **Vanity metric**: A metric that looks impressive but does not connect to any decision or behavior you want to change — total lines of code, total test count regardless of quality, cumulative deploys since project inception. Vanity metrics consume dashboard space and attention without producing insight.

- **Velocity**: In agile practice, the number of story points a team completes per sprint. It is a planning tool for that team, not a productivity benchmark; comparing velocity across teams is a category error because point scales are not standardized.

- **Work-in-progress queue**: The set of work items that have been started but not yet completed at any stage of the pipeline. Long queues at a stage indicate a bottleneck and increase lead time; measuring queue depth across the pipeline is a core flow metric.

- **Written defaults**: Documented, version-controlled decisions about how metrics are defined, what the gates are, and what the review cadence is — things that persist through personnel turnover and resist ad-hoc overrides under pressure. Written defaults are the operational form of a measurement culture.
