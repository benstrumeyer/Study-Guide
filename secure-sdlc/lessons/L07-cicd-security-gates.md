# L07 — The Pipeline Won't Ship What It Can't Verify — Security Gates in CI/CD

## Intuition

By the time you reach this lesson, a real team following L04–L06 has accumulated a pile of security tooling: Gitleaks catching secrets, Semgrep flagging dangerous patterns, Trivy diffing the dependency tree against CVE feeds, a handful of abuse-case tests asserting authz denials. Each one showed up because someone cared enough to wire it in during a sprint. And that's exactly the problem — each one showed up *separately*, added by a different person, at a different time, reporting to a different place: one posts a PR comment, one fails a check that isn't marked required, one runs nightly and emails a report nobody opens.

Ask a simple question of a team in this state: "if I open a PR right now with a hardcoded API key, a SQL-injection pattern, and a vulnerable Terraform security-group rule that opens port 22 to `0.0.0.0/0`, will it merge?" Most teams cannot answer confidently. Some checks are required, some aren't, some run and get ignored, and the actual answer depends on who's reviewing and how much attention they're paying that day. That uncertainty is the failure mode this lesson exists to remove.

A CI/CD pipeline is already, for most teams, the one place where "should this ship" gets decided mechanically — it's why a failing unit test blocks a merge without anyone having to remember to check. Security deserves exactly the same treatment, not a softer one: one clearly named stage, running a defined set of checks, each with an explicit pass/fail bar, converging into a single decision the pipeline enforces without anyone having to remember anything. That's what a **security gate** is — not a new scanner, not a new practice, but the *assembly* of everything L04–L06 built into one accountable stage with a name, an owner, and a documented way to get past it when it's wrong.

## What's actually happening

Three structural problems show up, in order, as tooling accumulates without gate design, and it's worth naming them because each has a different fix.

**Problem 1 — inconsistent severity bars across tools that were never designed to agree.** Semgrep's "ERROR" severity, Trivy's "CRITICAL," and Checkov's "HIGH" are not the same bar just because they sound similar — each tool's authors picked their own scale for their own domain. A gate that naively says "block on anything the tools call high-severity" is actually enforcing four different, uncoordinated policies at once, and nobody designed any of them to work together. The fix is a **normalization layer**: your own policy, written once, that says what *you* mean by block-worthy, independent of each vendor's internal severity vocabulary.

**Problem 2 — no single decision point, so "did it pass" has no one answer.** If SAST reports to a PR comment, SCA reports to a required check, and the abuse-case tests are just part of the normal test suite, then "is this PR secure enough to merge" doesn't have one place to look — it has four, with four different failure behaviors (silent, blocking, blocking-but-mislabeled, invisible). **Policy-as-code** fixes this by giving every check's output to one evaluator that applies one versioned policy and emits one status: pass, warn-with-findings, or block. The policy lives in a file in the repo — reviewable, diffable, and owned the same way the code it's guarding is owned — not in a scanner's dashboard settings that only one person remembers how to find.

**Problem 3 — no accountable path around a wrong block, so people build an unaccountable one.** A gate that can never be overridden gets bypassed the first time it blocks something wrong under deadline pressure — someone with admin rights force-merges, and now you have an ungated merge with no record of why. A gate that can *always* be overridden by anyone isn't a gate, it's a suggestion. The fix is a designed exception process: a named owner, a recorded reason, an expiry — the same discipline L04 and L05 already introduced for individual suppressions (`# nosemgrep` comments, `.trivyignore` entries), generalized here to the gate as a whole.

Putting a name to the object being built: a security gate is **one CI job that depends on every individual security check, evaluates their combined output against a versioned policy file, and reports a single required status** — the same pattern GitHub/GitLab already use for "all required checks passed," just deliberately designed instead of accreted.

**Break-the-build thresholds** are the policy's core content: for each check, does a given finding *block* the merge (hard stop, pipeline goes red, cannot proceed without a fix or a recorded exception), *warn* (visible, tracked, doesn't block), or simply *inform* (logged, no action expected)? Three tiers, not two, because "block everything" trains people to route around the gate (see L04's and L05's pitfalls on alert fatigue) and "warn everything" means nothing is actually enforced.

| Check | Source lesson | What it scans | Typical block condition | Typical warn condition |
|---|---|---|---|---|
| Secret scanning | L04 | Source diff | Any high-confidence match | — (secrets rarely warrant a warn tier; see L04) |
| SAST | L04 | Source diff | Critical/high severity, high-confidence rule | Medium/low severity, or rules still being tuned |
| SCA (dependency scan) | L05 | Manifest/lockfile diff | Critical/high CVE with a fix available | Medium/low, or high with no fix and no reachable path |
| Abuse-case & authz tests | L06 | Application behavior | Any failure (they're tests — same as functional tests) | N/A — flaky security tests get quarantined, not softened to warn |
| IaC scanning | This lesson | Terraform/CloudFormation/K8s manifests | Public exposure, missing encryption, over-broad IAM, disabled logging | Missing tags, non-critical drift from an internal style rule |
| Container image scan | L08 | Built image layers | Critical/high CVE in a layer that's actually shipped (not a stale unused layer) | Medium/low, or base-image CVEs with no upstream fix yet |
| DAST | L06 | Running staging app | High-confidence findings on authenticated auth/session/injection classes | Everything else — DAST's false-positive rate is too high for blanket blocking |

That last row matters: not every check earns "block" on day one. A brand-new DAST integration or a freshly-tuned IaC ruleset should usually launch in **warn mode**, prove its signal-to-noise ratio over a few weeks (same rollout discipline as L04's SAST section), and *graduate* to blocking once false positives are rare enough that a block doesn't become "the thing everyone routes around." A gate's policy file should have a visible trail of which checks are still on probation.

**IaC scanning**, specifically, is the one genuinely new check type this lesson introduces (the others are L04–L06's checks, assembled rather than invented). It applies SAST's exact logic — read the *declaration* of infrastructure without running it, pattern-match against known-dangerous configurations — to Terraform, CloudFormation, Kubernetes manifests, and Dockerfiles instead of application source. A security group rule that opens `0.0.0.0/0:22` to the internet, an S3 bucket with no encryption-at-rest, an IAM policy with a wildcard resource, a Kubernetes pod spec running as root — all of these are catchable *before* `terraform apply` ever runs, the same shift-left economics as L01's cost curve, just applied to infrastructure instead of code. Tools: Checkov, tfsec, and Terrascan for Terraform/CloudFormation; kube-score and Polaris for Kubernetes manifests. Under the hood, several of these compile down to Open Policy Agent (OPA) / Rego policies — the same policy-as-code engine you can use to build the gate's own aggregation logic, which is a useful coincidence: the tool that scans your infrastructure declarations and the tool that enforces your gate's own pass/fail policy can be the same technology.

## The workflow

**1. Inventory every security check that exists today, wherever it lives.** Walk the actual CI config, not memory — pre-commit hooks, required PR checks, optional PR checks, nightly cron jobs, dashboards nobody's opened in a month. For each one, record: what it scans, where its output currently goes, and whether it's actually enforced (required status check) or just informational. This inventory alone routinely surfaces the Problem 2 gap above — a check everyone *believed* was blocking that turns out never to have been marked required.

**2. For each check, assign a pipeline stage.** Source-level checks (secrets, SAST, SCA, abuse-case tests, static IaC linting) belong at PR time, before merge — cheapest place to catch them, per L01's cost curve. Artifact-level checks (image scanning) belong after build, before deploy. Runtime checks (DAST) belong against a running staging environment, after deploy-to-staging but before promote-to-prod. Don't run a check later than it needs to be — pushing a catchable-at-PR-time issue to a post-deploy DAST scan just means it ships to staging (or worse) before anyone sees it.

**3. For each check, set the block/warn/inform threshold, using the same reachability-and-fix-availability reasoning L05 modeled for SCA.** The question isn't "how severe does the tool say this is" — it's "how confident are we this finding is real, and how bad is it if we ship it anyway." A rule with a track record of false positives stays in warn regardless of the severity label the tool assigns it.

**4. Write the thresholds down as policy-as-code — one file, versioned, in the repo.** Not scattered across five tools' individual dashboard configs. This is the artifact that turns "the gate" from an idea into something a PR reviewer or an auditor can actually read.

**5. Build the aggregation job.** One CI job, depending on every individual check job, that reads each one's output (SARIF, JSON, or exit code) and evaluates it against the policy file, then emits exactly one status: `security-gate: pass`, `security-gate: pass (N active exceptions)`, or `security-gate: block`. This is the *only* check that needs to be marked "required" in branch protection — the individual tool jobs feed it, but the gate is the single decision surface a developer looks at.

**6. Name the gate owner and design the exception path before the first real disagreement happens, not during it.** Deciding who can override a block, under what conditions, and where that decision is recorded is a policy decision, and policy decisions made in the heat of a blocked release under deadline pressure are bad ones. Do this in step 6, in writing, so the first real override is following a process instead of inventing one.

**7. Position the gate(s) in the full pipeline, and mark them on the pipeline diagram.** A team with only one gate ("everything before merge") misses infrastructure and artifact-level risk that only exists after build. A team with a gate at every single stage drowns in redundant checks re-running the same source-level scan five times. Two gates is usually the right number for a typical service pipeline — a **merge gate** (source-level, PR time) and a **release gate** (artifact- and infra-level, pre-deploy) — covered concretely below.

**8. Instrument the gate itself.** Track override frequency, time-to-fix for blocked findings, and how often each individual check fires (a check that fires on literally every PR is either too noisy or genuinely catching something structural — find out which). A gate with no metrics on its own health is exactly the kind of control that quietly degrades into theater, which L10 covers at the org-scale level.

## Produce the artifact

**Service:** `billing-service` (continuing the example from L08) — a Node/TypeScript API deployed as a container to Kubernetes, provisioned via Terraform, built and deployed through GitHub Actions.

**A. The pipeline, with both gates positioned:**

| Stage | What runs | Gate |
|---|---|---|
| 1. Pre-commit (local) | Gitleaks | — (advisory; can be skipped with `--no-verify`) |
| 2. PR opened → parallel jobs | Unit + integration tests (incl. authz/abuse-case tests, L06), lint, Semgrep SAST (L04), Gitleaks server-side (L04), Trivy SCA (L05), Checkov static IaC scan (this lesson) on `infra/**/*.tf` | Feed into → |
| 3. **Merge gate** | Aggregates job 2's outputs against policy | **Required status check: `merge-gate`** |
| 4. Merge to `main` | — | blocked until `merge-gate` + tests pass |
| 5. Build & tag image | `docker build`, push to registry | — |
| 6. Post-build checks | Trivy image scan (L08) on the built image; Checkov re-run against the actual `terraform plan` output (catches drift the static PR-time scan couldn't see, e.g. a manually-changed variable) | Feed into → |
| 7. **Release gate** | Aggregates job 6's outputs against policy | **Required status check: `release-gate`**, blocks `terraform apply` / deploy step |
| 8. Deploy to staging | — | — |
| 9. DAST (nightly + pre-promote) | OWASP ZAP baseline against staging (L06) | Feeds `release-gate` re-evaluation before prod promotion, not before staging |
| 10. Manual approval + deploy to prod | — | — |
| 11. Runtime monitoring | Security signal from L08's artifact picks up from here | — |

Two gates, not five, because every check attaches to the *earliest* gate that can see it — DAST is the exception, since it structurally cannot run before something is deployed.

```mermaid
flowchart TD
    A["PR opened"] --> B["Parallel checks: tests,<br/>SAST, secrets, SCA, IaC static"]
    B --> C{"merge-gate:<br/>any blocking finding?"}
    C -->|Block| X1["PR stays open —<br/>fix or file exception"]
    C -->|Pass| D["Merge to main,<br/>build and tag image"]
    D --> E["Post-build checks: image<br/>scan, IaC plan re-scan"]
    E --> F{"release-gate:<br/>any blocking finding?"}
    F -->|Block| X2["terraform apply /<br/>deploy blocked"]
    F -->|Pass| G["Deploy to staging"]
    G --> H["Nightly DAST"]
    H --> I["Manual approval,<br/>deploy to prod"]
```
*Two gates, positioned where each check can first run — a merge gate at PR time, a release gate right before deploy.*

**B. Policy-as-code file** (`security/gate-policy.yml`, checked into the repo, reviewed like any other config change):

```yaml
gates:
  merge-gate:
    checks:
      - id: gitleaks
        block_on: [any]
      - id: semgrep
        block_on: [critical, high]
        warn_on: [medium, low]
      - id: trivy-sca
        block_on: [critical_with_fix, high_with_fix, critical_direct_no_fix]
        warn_on: [medium, low, high_transitive_no_fix]
      - id: abuse-case-tests
        block_on: [any_failure]
      - id: checkov-iac-static
        block_on: [public_exposure, missing_encryption, wildcard_iam, disabled_logging]
        warn_on: [missing_tags, style]
        status: probation   # graduates to full-block after 2026-08-15 review

  release-gate:
    checks:
      - id: trivy-image
        block_on: [critical, high]
        scope: reachable_layers_only
      - id: checkov-iac-plan
        block_on: [public_exposure, missing_encryption, wildcard_iam, disabled_logging]
      - id: dast-zap-baseline
        block_on: [none]        # still probation — warn only until FP rate is proven
        warn_on: [any]
```

**C. The exception mechanism**, mirroring L04/L05's in-repo suppression pattern, generalized to the whole gate:

```yaml
# security/gate-exceptions.yml — every entry is a PR, reviewed, not a dashboard click
- check: trivy-sca
  finding: CVE-2024-11111 (transitive dep: proto-parse@2.1.0, 4 levels deep)
  reason: "No fix available upstream; not reachable from our usage — we never call the affected decode path"
  approved_by: "@amir-security-champion"
  ticket: BILL-1042
  expires: "2026-09-01"
```

`.github/CODEOWNERS` makes this mechanically enforced rather than a matter of discipline:

```
/security/gate-exceptions.yml   @billing-team/security-champion
/security/gate-policy.yml       @billing-team/security-champion @platform-security
```

Any PR touching either file requires the named owner's review — GitHub simply will not let it merge without that approval, the same required-review mechanism that already governs code ownership elsewhere in the repo. That answers "who owns overriding a blocked gate and how" concretely: the gate owner is whoever CODEOWNERS names for `gate-exceptions.yml` (here, the billing team's rotating security champion), and the *how* is "open a PR adding a scoped, expiring entry, get that named person's approval" — not a Slack message, not an admin force-merge.

If the finding genuinely can't wait for a full PR review cycle — a release is mid-incident and blocked on a finding the gate owner agrees is a false positive — the escape hatch is still the same file, just fast-tracked: the gate owner self-approves the exception PR (GitHub permits an owner to approve their own PR against a file they're CODEOWNERS for) and posts the link in the team channel. The record still exists; only the review latency changed. There is no path that skips the file entirely — an admin force-merge remains technically possible, but branch protection logs it distinctly from a normal merge, and that log is itself reviewed monthly by the gate owner as a check on the check.

**D. The aggregator's evaluation logic**, illustrative (a small script, run as the `merge-gate` / `release-gate` job, reading each upstream job's SARIF/JSON output plus the two YAML files above):

```python
def evaluate_gate(gate_name, findings, policy, exceptions):
    blocking = []
    for f in findings:
        rule = policy[gate_name]["checks"][f.check_id]
        if f.severity not in rule.get("block_on", []):
            continue
        exception = exceptions.find(check=f.check_id, finding=f.id)
        if exception and not exception.is_expired():
            continue  # documented, approved, still valid
        blocking.append(f)

    if blocking:
        return GateResult(status="block", findings=blocking)
    return GateResult(status="pass", active_exceptions=exceptions.active_for(gate_name))
```

Running this once, on a real `billing-service` PR that deliberately reintroduces the `lodash@4.17.15` CVE from L05's exercise plus an intentionally public S3 bucket in a Terraform test change, and capturing the `merge-gate`/`release-gate` red status with the aggregator's findings list attached, is the verification step — the same "prove it blocks" discipline from L05's artifact, now proving the *assembled* gate blocks, not just one tool in isolation.

**E. Gate health metrics**, tracked so the gate's own quality doesn't silently erode (workflow step 8) — pulled monthly from the aggregator's run history rather than any individual tool's dashboard:

| Metric | What it tells you | `billing-service`, first full month | Action threshold |
|---|---|---|---|
| Override rate (`merge-gate`) | Is the policy too strict for its actual signal quality? | 3 exceptions / 41 PRs (7%) | Investigate if any single check accounts for >50% of exceptions |
| Mean time-to-fix, blocked finding | Are blocked findings getting fixed promptly or living as exceptions indefinitely? | 1.4 days | Flag if trending toward the 90-day exception expiry — that's a fix becoming a permanent bypass |
| Fire rate per check | Which checks are noisy enough to be training people to ignore the gate? | `checkov-iac-static`: fires on 22% of infra PRs, still on probation | Probation checks stay probation until fire rate on true positives clears ~80% |
| `release-gate` block-to-deploy latency | Is the gate adding meaningful delay to shipping? | Median 6 minutes | Investigate if trending past the team's CI budget (here, 15 min) |
| Expired-but-unresolved exceptions | Are exceptions quietly becoming permanent? | 0 | Any non-zero count is a monthly review item, not a wait-and-see |

A gate with zero overrides for months either means the policy is exactly right or means people have found a way around it entirely (a spike in individually-labeled admin-merges in the same period is the tell); a gate with a rising override rate on one specific check is that check's cue to either get tuned or get demoted back to warn.

## Pitfalls

**The gate gets bolted onto the end of the pipeline instead of designed into it.** A team that adds security checks as an afterthought tends to stack them all right before deploy, "so nothing slips through" — which means a source-level typo-secret gets caught after a full build and image push instead of at PR time, burning CI minutes and cycle time for a class of finding L04 could've caught in seconds. Position by *where the check can first run*, not by "the end, to be safe."

**One gate to rule them all, instead of gates matched to pipeline stages.** Trying to run every check — including image scanning, which needs a built image — as a single monolithic PR-time job either fakes the image-scan step against something that isn't the real artifact, or blocks merges on infra that hasn't even been built yet. Two gates, positioned correctly (as above), beats one gate positioned wrong.

**Severity thresholds copy-pasted from a vendor's docs instead of decided.** "Block on HIGH and above" sounds like a policy, but if nobody asked whether *this team's* HIGH-severity Semgrep rule has a 2% or a 40% false-positive rate, it's a guess wearing a policy's clothes. Every threshold in the policy file should trace to an actual observed signal-to-noise ratio (L04's triage table is exactly how you get that data before writing the threshold).

**No gate owner, so "security" owns it by default and becomes the bottleneck — or nobody owns it and it becomes advisory.** Both failure modes are common and they're mirror images of each other. The CODEOWNERS pattern above avoids both: ownership is scoped to the team whose service the gate protects, with a designated named approver, not a central security team fielding every override request for every repo in the company.

**Exceptions granted verbally, in a PR comment thread, or via a temporary admin merge — with no record.** Six months later nobody can reconstruct why a finding was let through, and the next auditor (or incident responder, per L09) has nothing to read. If it isn't in `gate-exceptions.yml`, it isn't an exception — it's an unaudited bypass.

**Exception expiry dates that exist on paper but nothing enforces.** An expiry field in a YAML file is decoration unless the aggregator actually checks it and re-blocks on the expiry date. Verify this mechanically (the `is_expired()` call in the aggregator above is the whole point) rather than trusting someone to notice and re-review.

**Turning every check to "block" on day one.** Exactly the same failure L04 and L05 describe individually — a flood of true-and-false positives at once teaches developers to route around the gate rather than fix findings — except now it's compounded across five tools simultaneously. Roll checks in on probation/warn, prove signal, graduate to block per check, per the policy file's `status: probation` field above.

**Flaky checks (especially DAST) block unrelated merges.** A DAST scan that times out or false-positives on an unrelated part of the app shouldn't be able to block a documentation PR. Quarantine flaky checks to warn-only until they're reliable, and track flake rate the same way you'd track a flaky unit test — as a defect in the test, not a reason to distrust the whole gate.

**The gate exists but nobody watches its own health metrics.** Override rate creeping up, or one check firing on 90% of PRs, are both signals that the gate itself needs tuning — a gate that nobody is monitoring degrades silently into exactly the security theater this whole lesson set exists to prevent (see L10 for detecting theater at the program level).

**IaC scanning treated as optional because "Terraform isn't really code."** It's the single most common gap in an otherwise well-built gate — teams wire up SAST and SCA meticulously and then leave `infra/` completely unscanned, right up until a misconfigured security group or a public S3 bucket ships an actual breach. If application source gets a gate, its infrastructure declarations get one too.

## Terms used

- **Security gate** — a single CI job that aggregates the results of multiple individual security checks and evaluates them against a versioned policy, emitting one pass/warn/block decision as a required status check.
- **Policy-as-code** — encoding the gate's block/warn thresholds and exception rules as versioned, reviewable files in the repo (as opposed to settings buried in individual tools' dashboards), so the policy itself goes through the same review discipline as the code it governs.
- **Break-the-build threshold** — the specific condition (severity, confidence, fix availability) under which a given check's finding causes the pipeline to fail rather than merely warn.
- **Block / warn / inform** — the three-tier action a gate can take on a finding: hard-stop the pipeline, surface it without stopping the pipeline, or simply log it. Distinguishing all three (not just block/ignore) is what keeps a gate survivable at scale.
- **Gate owner** — the named person or rotating role (often a team's security champion) with authority to approve an exception, enforced mechanically via a code-ownership mechanism like GitHub CODEOWNERS rather than left to informal trust.
- **Exception / override** — a scoped, reasoned, expiring, approved entry that lets a specific known finding pass the gate without being fixed, recorded in-repo rather than granted verbally or through an ungated admin merge.
- **IaC (Infrastructure as Code) scanning** — static analysis of infrastructure declarations (Terraform, CloudFormation, Kubernetes manifests) for misconfigurations — public exposure, missing encryption, over-broad IAM — before that infrastructure is ever provisioned. Structurally identical to SAST, applied to a different kind of source file.
- **Merge gate / release gate** — the two-gate pattern this lesson uses: a source-level gate at PR time, and an artifact/infrastructure-level gate immediately before deploy, matched to where each check type can actually first run.
- **Required status check** — the branch-protection mechanism (introduced in L04) that makes a CI check literally block the merge button, as distinct from a check that merely runs and reports.
- **Aggregation / composite check** — a CI job whose only purpose is to depend on other jobs and reduce their combined output to a single decision, so developers and branch protection have one thing to look at instead of many.
- **Gate probation** — a deliberate, time-boxed period where a newly added check runs in warn mode only, while its false-positive rate is measured, before it's promoted to blocking.

## Going deeper

- [supply-chain-security](../../supply-chain-security/_index.md) — the broader program (SBOMs, provenance, build-pipeline hardening) that the SCA and IaC checks in this lesson's gate are one PR-time slice of.
- [cicd-pipelines](../../cicd-pipelines/_index.md) — the general mechanics of required status checks, branch protection, and job dependency graphs this lesson's gate design is built on top of; read this for the non-security-specific pipeline architecture.
- [testing-in-ci](../../testing-in-ci/_index.md) — how the abuse-case tests from L06 sit in the same CI test-pyramid infrastructure the gate depends on.
- [code-review](../../code-review/_index.md) — the human-review discipline that governs changes to the policy and exceptions files themselves, since those are code too.
- [risk-management](../../risk-management/_index.md) — the general framework for reasoning about severity, likelihood, and exposure that underlies every block/warn threshold decision in this lesson.
- Sibling [L04 — SAST, Secrets, and the Security PR Checklist](./L04-sast-secrets-pr-checklist.md) and [L05 — Your Dependencies Are Part of Your Codebase](./L05-dependency-supply-chain-hygiene.md) — both sketch a block/warn policy for their own single check type; this lesson generalizes that pattern into one gate covering every check type at once.
- Sibling [L06 — Testing for What Breaks on Purpose](./L06-testing-for-abuse-cases.md) — the abuse-case and DAST checks that feed directly into this lesson's merge and release gates.
- Sibling [L08 — Secure by Default, Part Two — Deploy and Runtime](./L08-secure-deploy-and-runtime.md) — the image-scanning and infra-hardening checks that feed the release gate, and what happens to a workload after it clears this lesson's gates.
- Sibling [L10 — Designing a Secure SDLC for an Organization](./L10-secure-sdlc-program-design.md) — scales gate ownership from one team's CODEOWNERS entry to a multi-team security-champions model, and covers spotting a gate that's degraded into theater.
- Open Policy Agent's own documentation on Rego is worth reading directly once — it's the policy engine underneath Checkov, Conftest, and a large share of real-world gate aggregators, and understanding its evaluation model makes debugging a gate's decisions far less mysterious than treating it as a black box.
