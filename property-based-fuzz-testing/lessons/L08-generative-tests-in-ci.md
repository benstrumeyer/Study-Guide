# L08 — Running Generative Tests in CI Without Losing Your Mind

## Intuition

Example-based tests are cheap in CI: fixed input, fixed output, milliseconds, deterministic. Generative tests — property tests and fuzzers — are not built the same way, and if you plug them into your pipeline like they're just "more unit tests," you'll get one of two failure modes within a month.

Either your PR check takes 40 seconds locally and 11 minutes in CI because the default iteration count multiplied across every property in every file, and someone quietly reverts your PR gate. Or your fuzz job runs from a cold, empty corpus every night, rediscovers the same three edge cases it already knows about, and never gets deep enough to find anything new — while burning compute and looking productive on a dashboard nobody reads.

The mental model that fixes both: **generative testing has a time budget and a knowledge budget, and CI must manage both explicitly.** The time budget is "how long am I willing to search this run." The knowledge budget is "what has this fuzzer/property runner already learned, and does that carry forward to the next run." Example tests have neither concept — they run once and are done. Generative tests are open-ended search processes wearing a test-suite costume, and you have to operate them like search processes: bounded, resumable, and monitored for signal versus noise.

This lesson is about the plumbing that makes that true in practice — not "should we fuzz," but "how does the fuzzing survive contact with a shared CI system, a flaky runner fleet, and a team that will mute a flaky check within a week of it interrupting a deploy."

## What's actually happening

Three different clocks are running in a generative-testing CI setup, and conflating them is the root cause of most pain:

**1. The PR-gate clock (seconds to low minutes).** This has to be fast and deterministic enough that people don't route around it. Property tests here run a *fixed, small* number of cases (100-1,000, not "however many the library defaults to"), with a *fixed seed* so a red PR check reproduces identically on rerun. This is not where you're trying to find deep bugs — it's where you're trying to catch regressions in properties you already know matter, fast, every time.

**2. The nightly/scheduled clock (minutes to hours).** This is where real search budget goes — more property iterations, actual coverage-guided fuzzing, exploration of the input space the PR gate can't afford. It runs on a schedule, not on every push, because it's expensive and its findings need triage before they block anyone.

**3. The corpus's clock — it doesn't reset.** A coverage-guided fuzzer's value compounds only if the interesting inputs it discovers on Monday are still the starting point on Tuesday. A fresh corpus every run is a fuzzer restarting from zero forever; it will rediscover the shallow bugs and never reach the deep ones. Persisting the corpus (and the crash/regression seed corpus separately) across runs is not an optimization — it's the difference between a fuzzer that gets smarter over time and one that treads water.

Once you accept there are three clocks, the design questions answer themselves:
- PR gate: fixed seed, fixed low iteration count, fail fast, must be green to merge.
- Nightly: time-boxed (not iteration-boxed — "run for 30 minutes" survives hardware variance better than "run 10M cases"), persisted corpus, results triaged into a ticket queue, not a merge blocker.
- Corpus: an artifact with its own lifecycle — cached, versioned, periodically minimized, and treated as a first-class asset, not a build byproduct you throw away.

There's a fourth thing that's easy to miss: **a flakiness budget.** Generative tests, unlike example tests, sometimes fail for reasons that are not "the code is wrong" — timing-sensitive properties, environment-dependent floating point behavior, a generator that occasionally produces a pathological-but-technically-valid input that legitimately takes too long. If every red run is treated as a hard blocker with zero tolerance, teams learn to distrust and then disable the check. The fix isn't "make properties never flake" (often impossible) — it's an explicit, monitored budget: track the false-positive rate, and if a specific property crosses a threshold (say, fails without a real bug more than 1 in 50 runs), it gets fixed or demoted out of the blocking gate, on a visible schedule — not silently commented out by whoever hit it at 5pm on a Friday.

## The workflow

**Step 1 — Split the property suite into "gate" and "explore" tiers.**
Not all properties deserve the same budget. A property that checks `decode(encode(x)) == x` on a parser you touch in every PR belongs in the gate at low iteration count. A property that checks a complex distributed-consistency invariant under randomized fault injection belongs in the nightly explore tier — it's too slow and too broad to run on every push, but too valuable to skip entirely.

**Step 2 — Pin the PR-gate iteration count and seed.**
Most property libraries accept both a case count and a seed override via environment variable or config. Set both explicitly rather than trusting library defaults — defaults are tuned for "developer running locally with patience," not "CI running on every push across a whole team."

**Step 3 — Wire the PR gate as a required check with a hard timeout.**
The timeout exists so that if a generator regresses (e.g., someone accidentally makes it generate unbounded-depth trees), CI fails loud and fast instead of hanging a runner for two hours.

**Step 4 — Build the nightly fuzz job on a schedule trigger, not a push trigger.**
This job pulls the *persisted corpus* before running, time-boxes the actual fuzzing run, and pushes the (possibly grown) corpus back out as a cached artifact when it finishes — win or lose.

**Step 5 — Cache the corpus keyed on something stable, not on commit SHA.**
Key it on the fuzz target name (and maybe a coarse version like the harness's major version), so cache hits persist across many commits. If you key on SHA, every run gets a fresh, empty corpus and you've silently reverted to Step-0 fuzzing every night.

**Step 6 — Route nightly failures to triage, not to a merge block.**
A crash found at 2am shouldn't block the PR someone opens at 9am on an unrelated file. File it (see L07's regression-suite pipeline), assign it, and let the nightly job go red in its own dashboard without touching the PR gate's status.

**Step 7 — Track flakiness explicitly.**
Log pass/fail history per property/target over time. When a property crosses your flakiness threshold, that's a ticket: fix the property (usually a generator or timing issue), or move it out of the blocking gate into explore-tier until it's fixed.

## Produce the artifact

Two files: a required PR-check workflow with a tight, deterministic budget, and a separate scheduled fuzz job with a persisted corpus. This example uses GitHub Actions and a Rust/`cargo-fuzz` + `proptest`-style stack, but the shape (gate job with fixed budget + separate scheduled job with cached corpus) is the same in Python/Hypothesis, JS/fast-check, Go/go-test+native fuzzing, or Java/jqwik.

```yaml
# .github/workflows/pr-checks.yml
name: PR Checks

on:
  pull_request:
    branches: [main]

jobs:
  property-tests:
    name: Property tests (gate tier)
    runs-on: ubuntu-latest
    timeout-minutes: 8            # hard ceiling: a runaway generator fails loud, not silently
    env:
      # Fixed budget + fixed seed = deterministic, reproducible red/green.
      PROPTEST_CASES: "256"
      PROPTEST_MAX_SHRINK_ITERS: "1000"
      PROPTEST_RNG_SEED: "20260701"   # pinned; bump deliberately, never "whatever's default"
    steps:
      - uses: actions/checkout@v4

      - uses: actions-rs/toolchain@v1
        with:
          toolchain: stable

      - name: Run gate-tier property tests
        run: cargo test --workspace --features gate-tier -- --test-threads=4

      - name: Upload shrunk failure (if any)
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: proptest-regressions
          path: "**/proptest-regressions/*.txt"
          retention-days: 14
```

```yaml
# .github/workflows/nightly-fuzz.yml
name: Nightly Fuzz

on:
  schedule:
    - cron: "0 9 * * *"     # 09:00 UTC nightly; independent of push activity
  workflow_dispatch: {}       # allow manual trigger for on-demand deep runs

jobs:
  fuzz:
    name: Coverage-guided fuzz (explore tier)
    runs-on: ubuntu-latest
    timeout-minutes: 75         # generous but bounded — this is the search budget
    strategy:
      fail-fast: false
      matrix:
        target: [parse_request, decode_frame, apply_patch]
    steps:
      - uses: actions/checkout@v4

      - uses: actions-rs/toolchain@v1
        with:
          toolchain: nightly

      - name: Install cargo-fuzz
        run: cargo install cargo-fuzz --locked

      # Corpus persists ACROSS runs, keyed by target name — not by commit SHA.
      # A SHA-keyed cache would give every run a fresh, empty corpus.
      - name: Restore fuzz corpus
        uses: actions/cache@v4
        with:
          path: fuzz/corpus/${{ matrix.target }}
          key: fuzz-corpus-${{ matrix.target }}-v1
          restore-keys: |
            fuzz-corpus-${{ matrix.target }}-

      - name: Run fuzzer (time-boxed, not iteration-boxed)
        run: |
          cargo fuzz run ${{ matrix.target }} -- \
            -max_total_time=3600 \
            -timeout=10 \
            -rss_limit_mb=2048
        continue-on-error: true   # a found crash shouldn't kill the matrix or the cache save

      - name: Check for new crashes
        id: crash-check
        run: |
          if [ -n "$(ls fuzz/artifacts/${{ matrix.target }}/ 2>/dev/null)" ]; then
            echo "found=true" >> "$GITHUB_OUTPUT"
          else
            echo "found=false" >> "$GITHUB_OUTPUT"
          fi

      - name: Minimize and upload crashing inputs
        if: steps.crash-check.outputs.found == 'true'
        run: |
          for f in fuzz/artifacts/${{ matrix.target }}/*; do
            cargo fuzz tmin ${{ matrix.target }} "$f" -o "$f.min" || true
          done

      - name: Upload crash artifacts for triage
        if: steps.crash-check.outputs.found == 'true'
        uses: actions/upload-artifact@v4
        with:
          name: fuzz-crashes-${{ matrix.target }}
          path: fuzz/artifacts/${{ matrix.target }}/
          retention-days: 30

      # Always save the corpus back, even on a run with no new crashes —
      # coverage-driven growth of the corpus is the whole point.
      - name: Save fuzz corpus
        if: always()
        uses: actions/cache/save@v4
        with:
          path: fuzz/corpus/${{ matrix.target }}
          key: fuzz-corpus-${{ matrix.target }}-v1

      - name: Open triage issue on new crash
        if: steps.crash-check.outputs.found == 'true'
        uses: actions/github-script@v7
        with:
          script: |
            await github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: `Fuzz crash: ${{ matrix.target }} (${new Date().toISOString().slice(0,10)})`,
              labels: ['fuzzing', 'needs-triage'],
              body: 'Nightly fuzz run found a new crashing input for `${{ matrix.target }}`. ' +
                    'Minimized reproducer attached to the workflow run artifacts. ' +
                    'See L07 for the triage → regression-suite pipeline.'
            })
```

Note the load-bearing details, since each one is a real incident that's happened somewhere: `PROPTEST_RNG_SEED` pinned so a gate failure reproduces identically on rerun instead of flapping; `timeout-minutes` on both jobs so a runaway generator or fuzz target fails the *job*, not the *runner fleet*; cache key on target name (`v1` suffix so you can force a cold corpus deliberately when you bump it, e.g. after a major harness rewrite) rather than SHA; `continue-on-error: true` on the fuzz step so a found crash doesn't skip the corpus-save step that follows it; `tmin` minimization before upload so triage starts from a small reproducer, not a 40KB blob (see L07).

## Pitfalls

**Unbounded iteration counts in CI.** Running a property test with "whatever the library defaults to" locally is fine — defaults are usually tuned generously for a developer who can Ctrl-C. In CI, that same default across 50 properties in 30 files, multiplied by however many PRs land that day, turns your gate into the thing everyone complains about at standup. Pin explicit, small counts for the gate tier.

**No fixed seed on the gate tier.** If the gate uses a fresh random seed every run, a genuinely rare bug becomes a "flaky test" from the team's point of view — it fails on one run, passes on rerun, and gets dismissed as noise instead of investigated. Pin the seed for the gate; let the *nightly* tier use fresh randomness each run (that's where you want breadth), but always log the seed it used so a nightly failure is reproducible.

**Corpus never persisted, or persisted but never verified to actually restore.** `actions/cache` silently misses on a bad key and your fuzzer just runs from empty — this fails open, not loud. Log corpus size at start and end of the fuzz job; alert if it's zero at start after the first successful run (that means the cache isn't hitting).

**Iteration-boxing instead of time-boxing the fuzz job.** "Run 1,000,000 cases" takes wildly different wall-clock time depending on runner load, target complexity, and sanitizer overhead. Time-boxing (`-max_total_time`) gives you a predictable CI bill and a predictable job duration; iteration-boxing gives you neither.

**Treating every nightly red as a merge blocker.** This is the single fastest way to get generative testing turned off. A crash found at 2am on `main` should file a ticket and let people plan a fix — it should not gate the PR someone is trying to ship at 9am for an unrelated feature. Keep the gate and the explore tier's failure modes physically separate (different workflows, different required-check status).

**No flakiness budget, so the first flake gets the check disabled.** Without a tracked, visible threshold, the human response to "this generative test failed for a reason that wasn't a real bug" is to comment it out — and it never comes back. Track pass/fail history; make "demote a too-flaky property out of the gate" a deliberate, logged decision with an owner and a follow-up ticket, not a silent `#[ignore]`.

**Shrinking budget not bounded separately from case-count budget.** A property library will happily spend far longer shrinking a failure to its minimal form than it spent finding it in the first place. If you don't cap shrink iterations too, a single failing case in the gate tier can blow through your job timeout on the *shrink* step, not the search step — and the failure report you get is a timeout with no minimal counterexample at all, the worst possible outcome (see L03 on why the shrink is the whole point).

**Corpus growing unbounded and never minimized.** A corpus that only grows becomes slow to restore, slow to iterate over, and eventually a cache-size problem. Schedule a periodic (weekly/monthly) corpus minimization pass — `cargo fuzz cmin` or equivalent — that dedupes inputs producing the same coverage, and commit the minimized corpus back as the new cached baseline.

**Different environments producing different fuzz/property results.** A property that passes on an engineer's M-series laptop but fails in CI's x86 runner (floating point, integer overflow behavior, locale, timezone) looks like a CI bug but is actually the fuzzer doing its job — finding an environment-dependent assumption. Don't suppress it; it's usually a real latent bug in an assumption about numeric or platform behavior.

## Terms used

- **Gate tier**: the small, fixed-budget, fixed-seed subset of generative tests that run on every PR and block merge.
- **Explore tier**: the larger-budget, schedule-triggered generative tests (deep property runs, coverage-guided fuzzing) that don't block merges but feed a triage queue.
- **Time-boxing**: bounding a generative test run by wall-clock duration (e.g., "run for 30 minutes") rather than by iteration/case count, so run length is predictable regardless of hardware or target complexity.
- **Corpus persistence**: caching and restoring a fuzzer's accumulated interesting-input corpus across CI runs, so coverage discovered on one run seeds the next instead of restarting from empty.
- **Flakiness budget**: a tracked, explicit tolerance for how often a generative test may fail without indicating a real bug (e.g., due to timing or environment sensitivity) before it must be fixed or demoted out of the blocking gate.
- **Pinned seed**: a fixed random seed set via config/environment variable so a property test's case sequence — and therefore its pass/fail outcome — is identical across reruns.
- **`continue-on-error`**: a CI step setting that lets a job proceed past a failing step (e.g., a fuzz run that found a crash) so downstream steps like corpus-save still execute.
- **Crash triage**: the process of taking a fuzzer-found failing input, minimizing it, deduplicating it against known issues, and routing it into a tracked ticket (see L07).

## Going deeper

- L07 (Triaging Failures Into a Permanent Regression Suite) is the direct downstream partner to this lesson — this lesson gets a crash *into* a ticket with a minimized reproducer; L07 covers what happens after that, turning it into a permanent regression test so it can never silently regress again.
- L06 (From Random Inputs to Coverage-Guided Fuzzing) explains *why* the corpus matters so much — coverage feedback is what makes a persisted corpus valuable instead of just "some old inputs lying around."
- L03 (Reading the Shrink) explains why bounding shrink iterations separately from case-count iterations matters — shrinking is a separate, sometimes-unbounded search process layered on top of the case search.
- ../cicd-pipelines/_index.md — general CI/CD pipeline design (caching strategies, required checks, job matrices) that this lesson specializes for generative tests specifically.
- ../testing-in-ci/_index.md — the broader "how does testing work in CI" picture; this lesson is the generative-testing-specific deep dive within that broader topic.
- ../software-quality-metrics/_index.md — for building the dashboards and trend tracking that a flakiness budget needs to be more than an aspiration (pass/fail history per property, corpus growth over time, crash-to-fix latency).
- ../risk-management/_index.md — useful framing for deciding *which* properties deserve gate-tier placement — a risk-weighted view of what a regression there would cost you versus the CI time it costs to guard it on every PR.
