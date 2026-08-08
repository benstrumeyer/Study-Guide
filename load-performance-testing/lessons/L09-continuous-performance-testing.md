# L09 — Continuous Performance Testing: Budgets as a CI Gate

## Intuition

Every lesson before this one has been about running a load test well: asking the right question (L01), reading the right numbers (L02), scripting it faithfully (L03), shaping the traffic honestly (L04), finding the knee (L05), watching it over time and under shock (L06), proving it degrades gracefully (L07), and running it without setting anything on fire (L08). All of that produces one excellent thing: a photo. A single, well-lit, technically accurate photo of the system's performance on one specific day, against one specific build.

Photos are useful. They're also instantly out of date. The photo taken before launch shows a system that, three months and forty deploys later, no longer exists. A new ORM query got added to the checkout path. A retry policy got "improved" and now retries three times instead of one. A feature flag that was off during the load test is now on for 100% of traffic. Nobody re-ran the load test for any of these changes, because load testing is expensive, manual, and treated as a pre-launch ritual rather than an ongoing practice. So performance regresses one unremarkable commit at a time, invisibly, until the aggregate of forty small regressions produces a p99 that's 3x what it was at launch — and the team finds out from an incident, not from a dashboard.

The fix is the same one software engineering already applied to correctness thirty years ago: stop treating verification as a one-time event and wire it into the pipeline that ships code. Nobody merges a PR without running unit tests, because someone decided, once, that untested code shouldn't reach main — and then automated the enforcement so no human has to remember to ask. Continuous performance testing is that same move applied to latency, throughput, and error rate. You take the falsifiable hypothesis from L01, turn its threshold into a **performance budget**, and make a CI stage check every release candidate against it — automatically, without anyone needing to remember to "get around to" a load test.

This lesson is about the mechanics of that: what a CI performance gate actually checks, how to size a budget so it's neither useless nor a constant false alarm, why you can't just paste your full stress-test suite into a pipeline stage and expect anyone to tolerate it, and how to track trend, not just pass/fail, so you catch the slow creep before it becomes the failure mode L05 and L07 were built to find.

## What's actually happening

**A CI performance gate is a pass/fail check wired into the release pipeline, not a dashboard someone might look at.** The distinction matters more than it sounds. A Grafana panel showing p99 latency over time is observability — it requires a human to notice, interpret, and act. A CI gate is enforcement — it fails the build, blocks the merge or the promotion, and requires no human in the loop to catch the regression. Both are valuable, and they serve different failure modes: observability catches things nobody predicted; a gate catches the thing you already decided matters, every single time, with zero reliance on someone happening to be looking at the right graph on the right day. The gate is what turns "we should be careful about performance" from an aspiration into a mechanical guarantee.

**A performance budget is an SLO's threshold, with margin, expressed as a build-blocking assertion.** It is not a new number you invent for CI — it should be derived from the same SLIs and SLOs covered in L02 and `../slos-and-alerting/_index.md`. If your production SLO is "p99 checkout latency under 800ms, error rate under 0.5%," your CI budget should be tighter than that, not equal to it — say, p99 under 600ms in the scoped CI scenario. The gap is deliberate headroom: the CI test runs against a smaller, more controlled environment than production, production traffic will always be messier than a scripted scenario, and you want the gate to fire *before* a regression is large enough to actually threaten the production SLO, not exactly when it crosses that line. A budget with zero margin turns every borderline-normal build into a coin flip; a budget with too much margin never fires until it's already an incident. Setting the number is a judgment call, not a formula — start conservative, watch a few months of real trend data, and tighten or loosen based on how often it fires and whether those firings were real.

**Regression trend tracking catches what a single pass/fail threshold structurally cannot: the slow creep.** This is the single most important idea in this lesson, and it's the one most teams skip. Imagine p99 latency drifts from 200ms to 210ms to 224ms to 241ms release over release — each one a small, unremarkable, individually-justifiable increase (a new field on the response payload, one more downstream call, a slightly heavier serializer). If your budget is "p99 under 600ms," every single one of those releases *passes the gate cleanly*. Nothing ever fails. And yet six months later you're at 480ms, still technically under budget, with zero headroom left and no early warning that you were burning it. A budget alone answers "are we currently over the cliff." Trend tracking answers "are we walking toward the cliff, release after release, even while staying on the path" — and that second question is the one that actually prevents the incident, because it fires *before* the absolute threshold does.

Trend tracking means storing every CI performance run's key metrics — p50/p95/p99, throughput, error rate, resource saturation — tagged by commit SHA or release version, in a place you can query historically: a time-series database, a results table, even a structured JSON blob appended to a log if that's all the budget allows. Then the gate checks two things, not one:

1. **Absolute budget:** is this release's p99 under 600ms? (Catches acute regressions.)
2. **Relative regression:** is this release's p99 more than N% worse than the trailing baseline (e.g., the median of the last 5 releases)? (Catches the creep, long before the absolute budget would ever fire.)

A regression check needs a tolerance band, not a bare comparison, because performance numbers are noisy — the same build run twice on the same hardware will differ by a few percent from scheduling jitter, GC pauses, and network variance alone. A naive "any increase fails" rule fires constantly on noise and gets disabled within a month. A workable rule looks more like: fail if p99 is more than 15% worse than the trailing 5-release median, *and* that gap exceeds the historical noise band (e.g., 2 standard deviations of recent run-to-run variance). That's a statistically defensible regression, not a Tuesday.

**Right-sizing means the CI test must be a different, smaller instrument than the tests from L01–L08 — not a scaled-down copy run more often.** This is where most first attempts at "let's add performance testing to CI" go wrong. A team takes their pre-launch load test — 30 minutes, 1,000 virtual users, full realistic traffic mix, dedicated environment — and tries to run it on every merge to main. It immediately becomes the thing everyone hates: a 30-minute pipeline stage that turns every PR into a half-hour wait, that occasionally fails for reasons nobody has time to investigate, and that gets disabled within a sprint. The lesson from L05 through L08 doesn't disappear here — you still need full stress tests, soak tests, and spike tests — but they don't belong in the per-merge pipeline. They belong in a slower cadence: nightly, weekly, or pre-release, running against a dedicated environment with the time budget those tests actually need.

The right instrument for a CI gate is a **scoped load test**: short (2–5 minutes, not 30), narrow (the one or two highest-risk critical-path endpoints, not the full traffic mix), and running against a small, fixed, purpose-built environment sized consistently release over release — not shared noisy CI runners where "the build was slow because Jenkins was busy" contaminates every number. The scoped test's job isn't to comprehensively characterize the system the way L01–L08 do; its job is to answer one narrow, fast, repeatable question — "did *this specific change* move the needle on the metric we already know matters" — cheaply enough to run on every release candidate without anyone resenting it.

| | Pre-release / periodic full test (L01–L08) | Scoped CI gate test (this lesson) |
|---|---|---|
| Cadence | Before major launches, nightly, weekly | Every release candidate / merge to main |
| Duration | 30 min – several hours (soak: hours+) | 2–5 minutes |
| Scope | Full traffic mix, all test types (load/stress/soak/spike) | 1–2 critical-path endpoints, load-test shape only |
| Environment | Dedicated staging, production-parity, sometimes production itself (game days, L08) | Small, fixed, purpose-built perf lane — consistent size release over release |
| Purpose | Characterize the system: find the knee, prove graceful degradation, catch time-dependent drift | Catch acute regression and creeping trend on a known-critical path, fast |
| Failure handling | Human investigates, writes a report | Automated gate: block merge/promotion, notify, link dashboard |

Neither replaces the other. The scoped CI gate catches "this PR made checkout 40% slower" within minutes, every time, with no human remembering to run anything. The periodic full suite catches "the system leaks memory over 6 hours" or "we don't actually know where the knee is anymore" — things a 3-minute scoped test structurally cannot see. A team that only does one of these has a real gap: CI-gate-only teams get blindsided by soak and spike failures (the disease from L06); periodic-only teams get blindsided by the creep this lesson exists to catch.

## The workflow

1. **Derive the budget from an existing SLO, not from whatever the last test happened to produce.** Pull the threshold from `../slos-and-alerting/_index.md` territory — the number the business already agreed matters — and tighten it for CI headroom as described above. If no SLO exists yet for the path you're gating, that's a prerequisite conversation, not something to improvise inside a YAML file.

2. **Pick the one or two highest-risk critical-path scenarios, not the full traffic mix.** Ask: which endpoint, if it regressed silently for two months, would hurt the business most? Checkout, login, search-results-first-byte — the paths where latency has a direct revenue or trust cost. Script it the way L01 and L03 describe (a real hypothesis sentence, a real scripted scenario), just scoped to a duration and VU count that fits inside a few minutes.

3. **Provision a fixed, dedicated performance lane — not a shared, bursty CI runner pool.** Consistency of environment matters more than raw power here. A test that runs on whatever spare capacity Jenkins has this hour produces numbers you can't trust release over release, because half your "regression" is actually noisy neighbor contention. This can be a small fixed-size cluster reserved for this purpose, spun up fresh per run from IaC, or a permanently-running lane — the requirement is that its shape doesn't silently change under you.

4. **Wire the pipeline stage** to: build the release candidate → deploy it to the perf lane → run the scoped scenario → collect p50/p95/p99, throughput, error rate → compare against both the absolute budget and the trend baseline → pass or fail the build accordingly. This slots in after integration tests and before promotion to staging/production, the same place a security scan or a contract test would live.

5. **Persist every run's results to a queryable history**, tagged with commit SHA, release version, and timestamp — this is what makes trend tracking possible at all. Without this store, you only ever have "did this one run pass," never "how has this been moving."

6. **Decide gate severity deliberately: hard fail vs. soft warn.** A brand-new gate that hard-fails builds on day one, before you've calibrated the tolerance band, will produce false positives and get bypassed or disabled by an annoyed team within weeks. Common maturity path: run in **shadow mode** first (collect data, report but never block) for a few weeks to calibrate noise, then promote to **soft warn** (visible in the PR, doesn't block), then promote to **hard gate** (blocks merge/promotion) once the tolerance band is trustworthy.

```mermaid
stateDiagram-v2
    [*] --> ShadowMode
    ShadowMode --> SoftWarn: tolerance band calibrated
    SoftWarn --> HardFail: false-positive rate trusted
    HardFail --> SoftWarn: quarantined after<br/>repeated false positives
```

*A new gate earns the right to block a build only after its tolerance band has been proven trustworthy — and can be demoted back if it starts crying wolf.*

7. **Keep the periodic full-scale suite running on its own cadence in parallel** — the scoped CI gate is additive to L05–L08, not a replacement. Schedule nightly or weekly stress/soak/spike runs against the dedicated staging environment, and treat their failures with the same seriousness (and the same blast-radius discipline from L08).

8. **Review and recalibrate the budget and tolerance band periodically**, especially after intentional architectural changes (a new auth check that legitimately adds 15ms should reset the baseline, not get treated as a regression forever) and after the gate has been live long enough to know its real false-positive rate.

## Produce the artifact

A CI pipeline stage spec, expressed as pseudo-YAML, for a hypothetical `checkout-service` release pipeline. It runs a scoped load test against every release candidate, gates promotion on a performance budget, and writes results to a trend store for release-over-release comparison.

```yaml
# pipeline/stages/perf-gate.yaml
stage: perf-gate
description: >
  Scoped load test against the checkout critical path, run on every
  release candidate before promotion to staging. Complements, does not
  replace, the nightly full stress/soak suite in pipeline/stages/nightly-perf-suite.yaml.

trigger:
  on: release_candidate_built
  # NOT on every commit to a feature branch — only on RCs headed toward
  # promotion. Keeps PR feedback loops fast; this stage runs once per RC.

environment:
  provisioning: fixed_iac_template
  template: perf-lane-small.tf
  size: "2x app replicas, 1x db (prod-parity instance class, seeded fixture data)"
  isolation: dedicated          # never shares capacity with CI build runners
  teardown: after_run

scenario:
  tool: k6                      # see L03 for tool selection
  script: scenarios/checkout_critical_path.js
  hypothesis: >
    "checkout-service, under the checkout-mix scoped scenario (browse ->
    add-to-cart -> checkout, 70/20/10 weighted, realistic think time),
    holds p99 < 600ms and error rate < 0.5% at 150 req/s for 3 minutes."
  traffic_shape:
    duration: 3m
    ramp: 30s warmup, excluded from measurement window
    arrival_model: open_model    # avoid coordinated omission — see L04
    target_rate: 150 req/s
    endpoint_mix:
      - { path: /product/:id,      weight: 0.70 }
      - { path: /cart/add,         weight: 0.20 }
      - { path: /checkout,         weight: 0.10 }

budget:
  # Derived from production SLO (p99 < 800ms, error < 0.5%) with headroom
  # for CI-lane variance. See ../slos-and-alerting/_index.md.
  p95_latency_ms: { max: 350 }
  p99_latency_ms: { max: 600 }
  error_rate_pct: { max: 0.5 }
  throughput_floor_req_s: { min: 145 }   # catches silent load-shedding

regression_check:
  enabled: true
  baseline: trailing_median_last_n_releases
  n: 5
  metric: p99_latency_ms
  fail_if_worse_than_pct: 15
  # only fires if the delta also exceeds the historical noise band,
  # to avoid gating on run-to-run jitter
  noise_band: 2_stddev_trailing_20_runs

trend_store:
  backend: timeseries_db          # e.g. a Prometheus remote-write target or results table
  tags: [commit_sha, release_version, timestamp, environment_size]
  retain: 180d
  dashboard: grafana://perf/checkout-service-trend

gate_action:
  mode: hard_fail        # shadow_mode | soft_warn | hard_fail — see workflow step 6
  on_fail:
    - block_promotion
    - notify: { channel: "#checkout-team", include_dashboard_link: true }
    - attach_artifact: raw_results.json
  on_pass:
    - promote_to: staging
    - write_trend_store_entry: true

flake_handling:
  retries_on_infra_error: 1     # retry only on environment provisioning failure,
                                  # never silently retry a budget failure
  quarantine_after_consecutive_false_positives: 3
  # 3 consecutive fails later confirmed as noise auto-mutes the hard gate
  # to soft_warn and pages the perf-gate owner for recalibration
```

Notes on the artifact's design choices, since each one encodes a lesson from this file: the scenario is scoped to 3 minutes with a narrow endpoint mix (right-sizing), the budget is explicitly derived from a stated production SLO with margin (performance-budgets), there's a separate `regression_check` block with a trailing baseline and noise band so creep gets caught even when the absolute budget passes (regression-trend-tracking), and `gate_action.mode` names the shadow → soft-warn → hard-fail maturity path (ci-performance-gates) rather than assuming day-one hard enforcement is safe.

## Pitfalls

- **Pasting the full pre-launch load test into CI and running it on every merge.** It's slow, it makes every PR painful, and it gets disabled by an annoyed team within a sprint — taking the entire discipline down with it. Scope down for CI; keep the full suite on its own periodic cadence.
- **Running the gate against shared, noisy CI runners instead of a fixed dedicated lane.** Half of every "regression" is actually infrastructure contention, the gate becomes untrustworthy, and the team starts overriding it reflexively — which trains everyone to ignore it even when it's right.
- **Setting the budget from a single "it passed once" run instead of deriving it from an SLO with deliberate margin.** A budget with no principled basis drifts toward whatever number makes the gate stop complaining, not whatever number the business actually needs.
- **Absolute budget only, no trend tracking.** The slow creep — the actual most common real-world regression pattern — sails through a pass/fail-only gate indefinitely, because each release is individually within budget. This is the single biggest miss in this lesson; a budget without a trend check only catches acute, cliff-edge regressions, not erosion.
- **Zero tolerance band on the regression check.** "Fail on any increase" fires on ordinary run-to-run noise, trains the team to distrust and override the gate, and it gets muted within weeks — same failure mode as a flaky test suite, just for performance.
- **Treating the CI gate as a replacement for periodic full stress/soak/spike testing.** A 3-minute scoped scenario cannot see a memory leak that only appears after 4 hours (L06) or find the actual knee (L05) — it was never designed to. Skipping the periodic suite because "we have a CI gate now" reopens exactly the gaps L05–L07 exist to close.
- **Going straight to hard-fail on day one, before the tolerance band is calibrated.** Guarantees a burst of false positives, a round of override requests, and a team decision to disable the stage — usually permanently, because re-enabling a distrusted gate is a much harder sell than launching it carefully.
- **No baseline reset after intentional performance-affecting changes.** Adding a legitimate new auth check, encryption step, or compliance log adds real, permanent latency; without a deliberate baseline reset, every subsequent release gets flagged as regressed against a now-obsolete number, and the team starts ignoring regression alerts as "probably that auth thing again."
- **Storing only the latest run's results, no history.** Without a trend store, "is this getting worse over time" is unanswerable no matter how good any single run's dashboard looks — you've built a gate but not the film this lesson is named for.
- **A quarantine/override mechanism nobody ever revisits.** A flake-tolerance rule that silently downgrades a gate to soft-warn after repeated false positives is correct and necessary — but if nothing pages the gate's owner to actually recalibrate, that downgrade quietly becomes permanent, and the "hard gate" has stealthily become decorative.

## Terms used

- **CI performance gate** — an automated pipeline stage that runs a scoped performance test against a release candidate and blocks or flags promotion based on the result, requiring no human to notice or remember to check.
- **Performance budget** — a build-blocking latency/throughput/error-rate threshold, derived from an existing SLO with deliberate margin for CI-environment variance.
- **Regression trend tracking** — comparing a release's performance metrics against a rolling historical baseline (not just an absolute threshold) to catch gradual, release-over-release degradation before it crosses the absolute budget.
- **Baseline** — the reference point (e.g., trailing median of the last N releases) that a new release's metrics are compared against for regression detection.
- **Tolerance band / noise band** — the statistically-derived margin of expected run-to-run variance a regression check must exceed before it counts as a real regression rather than noise.
- **Release candidate (RC)** — a specific build proposed for promotion toward production, the unit the CI performance gate evaluates.
- **Scoped load test** — a deliberately narrow, short load test (few minutes, one or two critical-path endpoints) sized for per-release CI cadence, distinct from the full pre-launch/periodic test suite.
- **Perf lane** — a fixed, dedicated, consistently-sized environment reserved for performance testing, isolated from shared CI runner contention.
- **Shadow mode / soft warn / hard fail** — the maturity progression for a new gate: observe only, then visible-but-non-blocking, then build-blocking.
- **Flake quarantine** — an automated downgrade of a gate after repeated false positives, paired with an owner notification so the underlying calibration issue actually gets fixed rather than silently tolerated.

## Going deeper

- L01 is the hypothesis-sentence discipline this lesson's `scenario.hypothesis` field is built on — a CI budget is just that sentence made machine-checkable.
- L02 is where the p95/p99/error-rate SLIs referenced in `budget:` come from, and how they become a real SLO rather than an arbitrary number.
- L03 covers picking and scripting the tool (k6 in this lesson's artifact) that the pipeline stage actually invokes.
- L04 explains why `arrival_model: open_model` matters in the artifact's traffic shape — an accidental closed-loop scenario would hide exactly the stalls a CI gate exists to catch.
- L05 and L06 are the periodic full-scale stress/soak/spike suite this lesson's scoped gate deliberately does not replace — see `pipeline/stages/nightly-perf-suite.yaml` in the artifact's own comments.
- L08 governs the blast-radius and environment-isolation discipline behind this lesson's dedicated perf lane, and applies doubly to the periodic suite when it runs anywhere near production.
- L10 zooms out from a single service's CI gate to the org-wide question: standardized budgets, shared trend tooling, and ownership across every team's pipeline.
- Cross-cutting: `../cicd-pipelines/_index.md` for where a perf-gate stage fits among build/test/deploy stages generally; `../testing-in-ci/_index.md` for flake-handling and gate-maturity patterns shared with correctness testing; `../sre-reliability-engineering/_index.md` and `../slos-and-alerting/_index.md` for where the budget's underlying numbers come from; `../testing-strategy/_index.md` for how a performance gate sits alongside unit/integration/E2E gates in an overall pipeline strategy.
