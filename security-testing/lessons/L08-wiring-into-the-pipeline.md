# L08 — Wiring It Into the Pipeline

## Intuition

You now own seven scanners: SAST, SCA, secret scanning, DAST, IAST, fuzzing, and (on a slower cadence) pentest engagements. Each one is individually correct — the SAST rules are tuned, the SCA feed is current, the fuzzer found a real crash. And yet the program can still fail, in one of two symmetric ways.

Fail mode one: someone runs the full DAST suite as a blocking check on every pull request. DAST needs a deployed, running app — spinning one up per-PR takes twelve minutes, and a flaky staging dependency now blocks unrelated PRs three times a week. Engineers start merging with `--no-verify`, or a well-meaning platform team makes the check "advisory," and six months later nobody looks at DAST findings at all.

Fail mode two: someone runs full-depth SAST with every rule pack enabled as a pre-commit hook. It takes four minutes and throws nine false positives per run. Developers disable the hook in their global git config within a week.

Both failures have the same root cause: a scan was placed at the wrong stage. This lesson is entirely about placement — matching each scan's cost, speed, and false-positive profile to a pipeline stage that can actually tolerate it, and then deciding, explicitly, whether a failure at that stage blocks the pipeline or just files a ticket. Get the placement and the gate policy right and the program runs itself. Get it wrong and you either bleed vulnerabilities into production or you train your engineers to route around security entirely.

The mental model: **the SDLC has increasing scan cost and increasing scan confidence as you move right, and your job is to front-load cheap-and-fast checks (that can afford to block) and back-load slow-and-thorough checks (that can't).**

## What's actually happening

Think of the pipeline as five gates, left to right, each with a different budget of developer patience:

```
pre-commit  →  PR / CI check  →  merge-to-main build  →  deploy  →  scheduled / continuous
(seconds)      (minutes)          (minutes-tens of min)   (minutes)   (hours-days, out of band)
```

The scans you learned in L01–L07 are not interchangeable — each has a natural home:

| Scan | Speed | Needs a running app? | False-positive rate | Natural stage |
|---|---|---|---|---|
| Secret scanning (diff-only) | seconds | no | very low | pre-commit + PR |
| SAST (incremental / changed-files) | seconds–low minutes | no | moderate | PR check |
| SAST (full-repo, deep rules) | minutes–tens of min | no | moderate | scheduled / nightly |
| SCA (dependency + SBOM) | seconds–minutes | no | low (once suppressions applied) | PR check + scheduled |
| IAST | continuous, low overhead | yes (instrumented) | low | staging / QA runtime |
| DAST | minutes–hours | yes (deployed) | moderate | staging, post-deploy or nightly |
| Fuzzing | hours–days (continuous) | usually no (binary/harness) | low, but slow to surface | scheduled / continuous corpus |
| Pentest / red team | weeks, human-scheduled | yes | very low | quarterly/annual, out of band |

Two variables decide where a scan goes:

1. **Does it need a deployed, running system?** SAST, SCA, and secret scanning operate on source or artifacts — they can run anywhere, including a laptop before a single commit exists. DAST and IAST need something listening on a port. That single fact is why DAST can never be a pre-commit hook and SAST-lite can.
2. **What's its speed vs. its false-positive rate, and can whoever's waiting on it tolerate both?** A developer at their desk will wait 5 seconds, tolerate 10 seconds grudgingly, and abandon the hook past 30. A PR reviewer will wait for a 3-5 minute CI job. A release manager will wait for a 20-minute build gate. Nobody is "waiting" on a nightly job — it reports asynchronously — so it can take an hour and run every rule you own.

This gives you the shift-left principle in one sentence: **push a scan as far left as its speed and precision allow, and no further** — shifting a slow, noisy scan left doesn't make you more secure, it makes engineers bypass the gate.

### Blocking vs. advisory: the second, orthogonal decision

Placement answers "when does this run." Gate policy answers "what happens when it fails," and it is a genuinely separate axis — don't conflate "runs early" with "blocks the pipeline."

- **Blocking (hard gate):** the pipeline stops. No merge, no deploy. Reserve this for findings that are (a) high-confidence — low false-positive rate — and (b) high-severity by objective criteria (CVSS/CWE tier, or "this is a live credential"). If you block on anything less, you will get override requests, and once one override is granted the gate has no teeth.
- **Advisory (soft gate):** the finding is recorded — a ticket, a dashboard entry, a Slack notification — but the pipeline proceeds. Use this for lower-severity findings, for scans still being tuned (first 4-6 weeks of any new tool should almost always be advisory-only so you can measure its false-positive rate before it gets veto power), and for anything whose fix requires design discussion rather than a one-line patch.

The matrix that actually matters is placement × gate, not placement alone:

| Stage | Scan | Gate |
|---|---|---|
| Pre-commit | Secret scanning (diff) | Blocking (local hook) |
| PR check | Secret scanning (diff), SAST (changed files, high-confidence rules only), SCA (new/changed deps, Critical/High CVEs with known exploit) | Blocking |
| PR check | SAST (medium/low-confidence rules), SCA (Medium CVEs, no known exploit) | Advisory (comment on PR, doesn't block) |
| Merge / build | SAST (full repo), SCA (full SBOM regenerate), license compliance | Blocking on Critical/High only |
| Post-deploy to staging | DAST baseline scan, IAST (continuous while QA runs) | Advisory → promoted to blocking after burn-in |
| Scheduled (nightly) | SAST deep rules, fuzzing corpus run, full DAST authenticated scan | Advisory, files tickets with SLA (L09) |
| Scheduled (quarterly) | Manual pentest / red team | Advisory, tracked as a program-level finding, not a pipeline gate at all |

A useful shorthand you can say out loud in a design review: **"blocking gates must be fast and precise; slow or noisy scans must be advisory, regardless of severity."** If a scan is both slow and needs to block something high-severity, that's a sign the fix isn't gate policy — it's that the scan needs to run *earlier and smaller* (e.g., DAST against a smoke-test subset in CI, full DAST nightly).

### Why pre-commit is special

Pre-commit hooks run on a developer's machine before code even reaches the remote. They are the only stage where the "audience" is a single engineer mid-thought, so the budget is brutal — sub-second to a couple seconds, or it gets disabled. This limits pre-commit to essentially one job: **diff-only secret scanning** (tools like gitleaks or detect-secrets scanning the staged diff, not the whole repo). It's cheap because it's regex/entropy matching over a few changed lines, and it's high-value because a secret that never gets committed never needs a git-history rewrite (L04). Don't try to run SAST or SCA here — even "fast" SAST engines take longer than a developer will wait, and you'll train people to `git commit --no-verify`.

### Why the PR check is the workhorse

The PR/CI stage is where most of your blocking policy should live, because it's the last point before code merges and the audience (a reviewer, a CI dashboard) tolerates minutes, not seconds. This is also where you make your first real precision/recall tradeoff: run SAST and SCA in **incremental mode** — scanning only the diff or only newly-introduced dependencies — both for speed and because it lets you write a gate rule that's actually enforceable: "no new Critical/High findings introduced by this PR," which is a fair bar, versus "zero Critical/High findings in the whole repo," which blocks the first PR after you turn the scanner on and every PR after that until someone does a multi-week cleanup sprint.

### Why DAST/IAST live at deploy, not before

DAST needs a running instance; IAST needs an instrumented running instance under real traffic. Neither can execute before a build artifact exists and gets deployed somewhere. The natural home is: deploy to a staging/ephemeral environment as part of the pipeline, then run DAST against that environment as a post-deploy step, with IAST running continuously in the background while your existing functional/QA test suite exercises the app (IAST's big advantage from L06 — it needs no separate test writing, it rides on tests you already have). Because this stage is inherently slower and environment-dependent (staging flakiness, network calls), it should start advisory and graduate to blocking only after you've measured its false-positive rate over a few weeks.

### Why fuzzing and pentests are scheduled, not per-PR

Fuzzing needs hours-to-days of continuous execution to build up coverage; running it per-PR would mean either a 30-second budget (useless) or a multi-hour CI queue (unacceptable). It belongs on a continuous background job (a long-lived fuzzing cluster, or a scheduled job that runs against the latest build for a fixed budget, e.g., OSS-Fuzz-style). Pentests are worse still — they're calendar-scheduled, human-led engagements measured in weeks, and they test business logic and chained exploits a pipeline gate structurally cannot express. Neither belongs in the word "pipeline" in the CI/CD sense at all; they belong in the security *program's* calendar, feeding findings back into the same ticket/SLA system as everything else (L09).

## The workflow

1. **Inventory your scans and classify each by the two variables:** needs-running-app (Y/N) and typical execution time. This gives you a first-pass stage assignment before you even think about gating.
2. **For each stage, set a time budget the audience will actually tolerate** (pre-commit: ~2s, PR: ~5 min, build: ~20 min, deploy: ~15 min, scheduled: unbounded). Any scan that can't fit its stage's budget either needs a faster/incremental mode or a different stage.
3. **Split each scan into fast/incremental vs. slow/full variants where the tool supports it** (most SAST and SCA engines do — "changed files only" vs. "full repo"). Fast variant goes in the tight-budget stage; full variant goes to the loose-budget scheduled stage.
4. **Decide blocking vs. advisory per finding-severity, per stage — not per scan.** The same SAST engine can be blocking-on-Critical at the PR stage and advisory-on-everything at the nightly full-repo stage.
5. **New scanner rollout rule: advisory-only for the first 2-6 weeks, no exceptions.** Measure the false-positive rate against real PRs before it gets veto power. Flipping a noisy new gate straight to blocking is the single most common way security teams lose developer trust.
6. **Write the gate logic as explicit, versioned config** — not a wiki page describing intent. If it isn't in the pipeline YAML, it isn't enforced.
7. **Give every blocking gate an escape hatch that is visible, not silent** — a documented override process (e.g., a security-team-approved label that bypasses the check with an audit trail), never a quiet `continue-on-error: true` a developer adds unilaterally.
8. **Re-visit stage assignment quarterly.** Tools get faster, teams get more mature, and a scan that was advisory-only six months ago may be ready to block.

## Produce the artifact

A single GitHub Actions setup covering all four stages: a local pre-commit config (installed via the repo, not GitHub-hosted, but shown here for completeness), a PR-check workflow, a build/merge workflow, and a scheduled workflow. Gate logic is explicit at each step.

**`.pre-commit-config.yaml`** (runs on developer machines via the `pre-commit` framework, enforced in CI as a backstop):

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.4
    hooks:
      - id: gitleaks
        # diff-only, blocking, sub-second on a typical commit
```

**`.github/workflows/pr-check.yml`** — runs on every PR, fast + high-confidence checks block, lower-confidence checks are advisory:

```yaml
name: PR Security Check
on:
  pull_request:
    branches: [main]

jobs:
  secret-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - name: Gitleaks (diff-only)
        uses: gitleaks/gitleaks-action@v2
        # exit non-zero on any hit -> job fails -> PR check fails (BLOCKING)

  sast-incremental:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Semgrep (changed files, high-confidence rules)
        run: |
          semgrep --config=p/security-audit \
                  --severity=ERROR \
                  --error \
                  --diff-aware
        # --error makes ERROR-severity findings fail the job (BLOCKING)
        # WARNING/INFO severity findings print to job summary only (ADVISORY)

  sca-new-deps:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Dependency scan (new/changed deps only)
        run: |
          osv-scanner --lockfile=package-lock.json \
                      --config=.osv-scanner.toml > sca-results.json
      - name: Gate on Critical/High with known exploit
        run: |
          python scripts/gate_sca.py sca-results.json \
                 --block-on "severity>=HIGH,exploit_known=true"
        # BLOCKING for Critical/High + known exploit
        # Medium/Low or no-known-exploit -> posted as PR comment, job passes (ADVISORY)
```

**`.github/workflows/build.yml`** — merge-to-main, full-repo depth, blocking only on Critical/High:

```yaml
name: Build Gate
on:
  push:
    branches: [main]

jobs:
  full-sast:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Semgrep full-repo, all rule packs
        run: semgrep --config=p/security-audit --config=p/owasp-top-ten --json -o sast-full.json
      - name: Gate on Critical/High only
        run: python scripts/gate_sast.py sast-full.json --block-on "severity>=HIGH"

  full-sca-sbom:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate SBOM + full dependency scan
        run: |
          syft . -o cyclonedx-json > sbom.json
          osv-scanner --sbom=sbom.json > sca-full.json
      - name: Gate on Critical CVEs with known exploit
        run: python scripts/gate_sca.py sca-full.json --block-on "severity=CRITICAL,exploit_known=true"
      - uses: actions/upload-artifact@v4
        with: { name: sbom, path: sbom.json }
```

**`.github/workflows/scheduled-scans.yml`** — nightly, no one is waiting, everything runs, everything is advisory into the ticket system:

```yaml
name: Scheduled Deep Scans
on:
  schedule:
    - cron: '0 3 * * *'   # 3am daily
  workflow_dispatch: {}

jobs:
  deploy-and-dast:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to ephemeral staging
        run: ./scripts/deploy_ephemeral.sh
      - name: ZAP full authenticated scan
        run: |
          docker run -v $(pwd):/zap/wrk owasp/zap2docker-stable \
            zap-full-scan.py -t https://staging-ephemeral.internal \
            -r dast-report.html -J dast-report.json
      - name: File tickets for new findings (ADVISORY, SLA-tracked)
        run: python scripts/file_tickets.py dast-report.json --source DAST --sla-policy default

  fuzz-corpus-run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run fuzz targets against latest corpus (4hr budget)
        run: ./scripts/run_fuzzers.sh --budget=4h --corpus=./fuzz-corpus
      - name: File tickets for new crashes (ADVISORY, SLA-tracked)
        run: python scripts/file_tickets.py fuzz-results.json --source Fuzzing --sla-policy default

  deep-sast:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Semgrep, every experimental + community rule pack
        run: semgrep --config=auto --json -o sast-deep.json
      - name: File tickets for new findings only (dedup against baseline)
        run: python scripts/file_tickets.py sast-deep.json --source SAST-deep --dedup-baseline .sast-baseline.json
```

Notice the pattern across all four files: **speed determines file placement, severity + confidence determines the `--block-on` / gate script argument.** The same underlying tool (Semgrep, OSV-Scanner) shows up three times with three different scopes and three different gate thresholds — that's not duplication, that's the whole lesson encoded in config.

## Pitfalls

- **The "security theater" pipeline.** Every stage has a scan, every scan is blocking, and the PR check takes 45 minutes. Developers route around it with force-merges or admin overrides within a month. Fix: audit total blocking-path time; if it exceeds your team's tolerance (usually 5-10 min for PR checks), move scans to advisory or to a later stage.
- **DAST or fuzzing wired as a blocking PR check.** This is the single most common placement error — someone reads "shift left" as "everything should run as early as possible" and forgets the "as its speed allows" clause. A 20-minute DAST scan as a blocking PR check means every PR queue backs up behind staging-environment flakiness. Diagnostic: if a check requires a deployed environment, it cannot run before deploy, full stop.
- **New scanner goes straight to blocking on day one.** Immediate flood of false positives, security team gets an override-request storm, trust in the *next* gate you introduce is now permanently lower. Fix: mandatory advisory burn-in period, with a published date/criteria for graduating to blocking.
- **Gate policy lives in a wiki page, not in the pipeline.** "We block on Critical findings" is documented but the actual YAML has no `--block-on` flag wired to anything, or worse, has `continue-on-error: true` added by someone during an incident and never removed. Fix: gate logic must be code-reviewed like any other code; treat pipeline security config changes as requiring the same review rigor as the scan rules themselves.
- **Confusing "runs early" with "found early."** A scheduled nightly scan still finds things "early" relative to a pentest or an incident — it doesn't need to be pre-commit to be shift-left in spirit. Don't force every scan leftward past its natural stage just to claim a shift-left badge.
- **No environment parity between the DAST staging target and production.** If staging has debug mode on, auth disabled, or different feature flags than prod, DAST results are either false positives (noise, erodes trust) or false negatives (a real prod vuln that staging's config masks). Fix: staging config should mirror prod security posture even if functionally simplified.
- **One blocking threshold for the whole org regardless of service criticality.** A payments service and an internal admin tool blocking on the same severity bar either over-constrains the low-risk service or under-protects the high-risk one. This is a preview of L10's risk-tiering — worth flagging here so you don't hardcode a single `--block-on` value across every repo.
- **Silent gate bypass becomes normalized.** One engineer adds `if: false` to a scan step during a deadline crunch "just this once," doesn't revert it, and now the gate has been off for eight months and nobody noticed because nothing alerted on it. Fix: alert when a required security check is skipped or disabled in a workflow file, treat that diff itself as security-sensitive and require a second reviewer.

## Terms used

- **Shift-left:** running security checks earlier in the SDLC (ideally pre-commit/PR) rather than only at the end, so defects are cheaper to fix. Bounded by the check's speed and precision — not everything can shift all the way left.
- **Blocking gate (hard gate):** a check whose failure stops the pipeline (no merge/deploy) until resolved or explicitly overridden through an audited process.
- **Advisory gate (soft gate):** a check whose failure is recorded (ticket, dashboard, notification) but does not stop the pipeline.
- **Incremental/diff-aware scan:** a scan mode that analyzes only changed files or newly-added dependencies rather than the entire codebase, trading completeness for speed so it fits a tight budget (PR checks).
- **Burn-in period:** a deliberate window (weeks) during which a newly-introduced scan runs advisory-only so its false-positive rate can be measured before it's granted blocking power.
- **Ephemeral/staging environment:** a short-lived deployed instance created specifically to give DAST/IAST something to run against, ideally spun up and torn down per pipeline run to avoid state leakage between scans.
- **SBOM (Software Bill of Materials):** a machine-readable manifest of every dependency (direct and transitive) in a build artifact, generated at build time and used as the input to SCA gates (see L03).
- **Gate escape hatch / override:** a documented, audited mechanism to bypass a blocking gate for a specific, justified case — distinct from an undocumented, silent bypass, which is a pitfall, not a feature.
- **Environment parity:** how closely a non-production environment (staging) matches production's security-relevant configuration; low parity makes DAST results unreliable in both directions.

## Going deeper

- `../cicd-pipelines/_index.md` — general CI/CD pipeline design patterns this lesson specializes for security gates.
- `../github-actions/_index.md` — workflow syntax, job dependencies, and secrets handling referenced in the artifact above.
- `../jenkins/_index.md` — the equivalent staged-pipeline patterns if your org runs Jenkins instead of GitHub Actions.
- `../testing-in-ci/_index.md` — how functional test suites are staged in CI; IAST rides on this same infrastructure (see L06).
- `../release-management/_index.md` — how blocking gates interact with release trains and hotfix paths, including override/exception processes.
- Sibling lesson `./L09-triage-at-scale-signal-noise-slas.md` — what happens to every advisory finding this pipeline produces: dedup, ticketing, and SLA enforcement.
- Sibling lesson `./L10-architect-org-wide-security-program.md` — how blocking thresholds get tiered by service risk rather than applied uniformly, and how pipeline placement decisions roll up into org-wide tool strategy.
