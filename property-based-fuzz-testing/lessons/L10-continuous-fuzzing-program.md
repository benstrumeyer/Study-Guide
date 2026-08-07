# L10 — The Architect: Building a Continuous Fuzzing Program

## Intuition

Every lesson before this one taught a skill you can exercise alone at a keyboard: write a property (L01), build a generator (L02), read a shrink (L03), reach for the right pattern (L04), model a stateful system (L05), graduate to coverage-guided fuzzing (L06), triage a crash (L07), keep CI sane (L08), aim at the boundaries that matter (L09). This lesson is different in kind. It's not "how do I write a good property test" — it's "how do I make property testing and fuzzing something my org *does*, reliably, on the modules that matter, without either forcing it on everyone at once or leaving it as one engineer's personal hobby that evaporates when they change teams."

The analogy: L01–L09 taught you to be a good pilot. L10 is building the air traffic control system, the maintenance schedule, and the airline's safety case to the regulator — the difference between "I personally fly safely" and "this airline has a safety program that survives any one person leaving." A single sharp engineer running `fast-check` against their own module is a nice-to-have. A program is: a policy for which code requires properties, a CI gate that enforces it, a fuzzing farm that never stops looking, a triage pipeline that doesn't drown, and — the part engineers chronically underinvest in — a funding narrative that survives a budget review from someone who has never heard the word "shrinking" and doesn't need to.

The failure mode this lesson exists to prevent is bimodal. Mode one: a team tries to mandate property tests and fuzzing everywhere on day one, burns political capital and CI minutes, and the initiative dies within a quarter when velocity complaints outweigh the (real but invisible) bugs it prevented. Mode two: one enthusiastic engineer wires up `cargo-fuzz` on their pet service, finds three great bugs, gets promoted or leaves, and the corpus rots untouched for two years because nobody else knows it exists. Both failures are organizational, not technical — you already know how to write the tests. This lesson is about the rollout that makes the tests matter past the first PR.

## What's actually happening

A **continuous fuzzing program** has three layers, and conflating them is the single most common design mistake:

1. **PR-time property/fuzz tests** — fast, budget-bounded, deterministic-*ish* checks that run on every pull request (this is L08's territory: seed pinning, time-boxing, a flakiness budget). These catch regressions and obvious defects before merge. They are necessarily shallow — a few hundred to a few thousand generated cases in under a couple of minutes.
2. **Continuous fuzzing campaigns** — long-running, coverage-guided fuzzers (L06) that run *outside* the PR loop: nightly, or truly 24/7 on dedicated compute, against a **persistent seed corpus** that accumulates interesting inputs over months and years. These are the ones that find the one-in-a-billion integer overflow or the race condition that only manifests after four hours of mutation pressure. Google's OSS-Fuzz and its ClusterFuzz backend are the reference architecture for this layer: corpus stored durably, coverage tracked over time, crashes auto-deduplicated and auto-filed.
3. **The governance layer around both** — which modules are required to have properties/fuzz targets at all, how new code gets classified into that requirement, who owns triage when a campaign finds something at 2 a.m., and how the whole thing gets budget.

Most teams that "try fuzzing and it didn't stick" built layer 1 only, aimed it at a module nobody was scared of, found nothing (because the module wasn't risky), and concluded the technique doesn't pay off. The ROI of PBT and fuzzing is concentrated, not diffuse (that's the whole point of L09) — a program that skips risk-ranking and governance is a program that will, with high probability, generate a null result and then die.

### Adoption strategy — the pilot-to-program curve

You don't roll this out uniformly. You roll it out as a curve with three phases, each with its own exit criterion:

| Phase | Scope | Duration | Exit criterion |
|---|---|---|---|
| **Pilot** | One risk-tier-1 module (per L09: a parser, a money/auth boundary, a migration path) | 4–8 weeks | At least one real, previously-unknown defect found and fixed; a write-up any engineer can read in 5 minutes |
| **CI gate** | Property tests required for new/changed code in risk-tier-1 and -2 modules org-wide | 1–2 quarters | Gate is stable (flakiness budget from L08 held), no team has needed an override more than twice |
| **Continuous fuzzing** | Dedicated always-on campaigns for risk-tier-1 targets with corpus persistence and a triage rotation | Ongoing | Crash-to-triage SLA is being met (see Success Metrics below); corpus is versioned and owned |

The pilot's *only* job is to produce a champion story — a concrete bug, ideally one that would have shipped and cost real money or a real incident. Abstract arguments about "test coverage" do not fund programs. A five-sentence story does: *"Before this rolled out, the payment-amount parser silently truncated any input with more than 15 significant digits instead of rejecting it — property testing found this with a two-line generator in the first week, and it was one release away from letting a decimal-point typo in an admin tool debit an account for 100x the intended amount."* That sentence is the entire budget pitch. Everything else in this lesson is plumbing to make more sentences like it happen on a schedule.

### Build vs. buy for fuzzing infra

This decision is per-language, not org-wide — don't let a single vendor conversation decide the policy for every codebase you own.

| Language / stack | Property testing | Coverage-guided fuzzing | Recommendation |
|---|---|---|---|
| **Go** | `testing/quick`, `gopter`, `rapid` | Native `go test -fuzz` (stdlib, since 1.18) | **Build.** Fuzzing is built into the toolchain; corpus lives in-repo (`testdata/fuzz/`). No infra to buy for basic coverage-guided fuzzing. |
| **Rust** | `proptest`, `quickcheck` | `cargo-fuzz` (libFuzzer) | **Build**, with OSS-Fuzz integration if the project is open source — Google runs the always-on compute for free for qualifying OSS projects. |
| **C / C++** | Less common standalone; often folded into fuzz harnesses | `libFuzzer`, `AFL++`, sanitizers (ASan/UBSan/MSan) | **Lean buy** for the continuous layer. Sanitizer-instrumented, always-on fuzzing infra is a genuine ops burden (build matrix, crash triage, corpus storage); ClusterFuzz (self-hosted, free) or a managed vendor (Mayhem, Code Intelligence) is usually cheaper than the SRE time to run it well. |
| **JS / TypeScript** | `fast-check` | `jazzer.js` (coverage-guided, wraps fast-check-style generators with libFuzzer-style instrumentation) | **Build.** The ecosystem's coverage-guided tooling is newer and thinner; a small in-house wrapper around `fast-check` plus targeted `jazzer.js` on parser/security code covers most needs. |
| **Python** | `hypothesis` | `atheris` (libFuzzer bindings) | **Build.** Same shape as JS — Hypothesis is mature and does most of the work; Atheris is worth adding only for genuinely security-sensitive parsers (config/template/deserialization code). |
| **JVM (Java/Kotlin)** | `jqwik` | `Jazzer` (coverage-guided, same lineage as jazzer.js) | **Build**, buy managed campaign infra only past a certain scale (many services, dedicated security-fuzzing team). |

The general pattern: **property testing is almost always build** — the libraries are mature, free, and the value is in *your* domain knowledge encoded as generators and invariants, which no vendor can write for you. **Coverage-guided, always-on fuzzing infra** is where "buy" (or "use free OSS-Fuzz/ClusterFuzz infrastructure instead of building your own") starts making sense, because the hard part isn't the fuzzer — it's the durable corpus storage, crash deduplication, build-matrix management, and 24/7 compute that a small team shouldn't be maintaining from scratch. Don't buy a fuzzing SaaS before you have a triage rotation to consume its output; an unattended crash firehose is worse than no fuzzing at all, because it trains the org to ignore the alerts (see Pitfalls).

## The workflow

1. **Inventory and risk-rank.** Apply L09's criteria (parsers, public API boundaries, concurrency, security boundaries, migrations/data transforms) across your codebase(s). Produce a **risk-tier manifest** — a simple list of modules/paths tagged tier-1 (must have properties + eventually continuous fuzzing), tier-2 (should have properties, PR-gate only), tier-3 (untiered, opt-in). This manifest is the single source of truth the CI gate and the policy both read from.
2. **Select and run the pilot** on exactly one tier-1 module for 4–8 weeks. Track everything: hours invested, bugs found, severity, what a production incident would have cost if each bug had shipped. Triage findings per L07 so they become permanent regressions, not one-off war stories.
3. **Write the champion story** from step 2's best finding — the one sentence a VP will remember. If the pilot found nothing, that's a signal to re-pick the pilot target (wrong module) before concluding the technique doesn't work.
4. **Draft the policy**: which new/changed code paths require properties, and what "required" means operationally (a merge-blocking CI check, not a wiki page nobody reads). Tie it to the risk-tier manifest from step 1, not to "everything" or to individual engineer judgment call each time.
5. **Decide build vs. buy per language/target** using the table above, scoped to what the pilot and the risk-tier manifest actually require — don't procure fuzzing infra for languages you don't have tier-1 code in.
6. **Wire the two CI layers separately**: the fast, budget-bounded PR gate (L08 mechanics) for tier-1/tier-2 modules, and a decoupled continuous-fuzzing pipeline (scheduled or always-on) with a durable, versioned corpus and a crash-triage rotation (L07 mechanics, now with an on-call owner instead of "whoever notices").
7. **Define success metrics and a reporting cadence** (see below) and put them somewhere leadership actually looks — a recurring line in an existing eng-metrics review, not a new dashboard nobody opens.
8. **Write the ADR**, get it reviewed and signed off, execute the phased rollout from the table above, and revisit quarterly: retire stale corpora and targets that stopped finding anything relative to their compute cost, expand risk-tier-1 coverage, and adjust the flakiness budget based on what actually broke people's trust in the gate.

## Produce the artifact

Below is the ADR this lesson's workflow produces — trimmed to the parts that carry the actual decision, written the way you'd actually submit it for review.

```markdown
# ADR-0047: Property & Fuzz Testing Adoption

Status: Proposed
Date: 2026-07-01
Owner: Platform Reliability (sponsor: VP Eng)

## Context

Three production incidents in the last two quarters trace back to defects
an example-based test suite could not plausibly have caught: a currency
parser that silently truncated high-precision inputs, a migration script
that dropped rows on a rare-but-legal null-in-array shape, and a JSON
config loader that accepted a malformed but "valid enough" payload and
propagated corrupted state downstream. Each was found in production by a
customer, not in CI.

A four-week pilot applying property-based testing (fast-check) to the
payment-amount parser (`packages/ledger/parse-amount.ts`) found a
data-loss defect in its first week: inputs with >15 significant digits
were silently truncated instead of rejected, one release away from a
100x-magnitude debit bug in an internal admin tool. Cost to find: ~6
engineer-hours. Estimated cost if shipped: a customer-facing incident,
manual reconciliation, and a regulator-visible discrepancy report.

## Decision

Adopt property-based testing and fuzzing as a required practice for
risk-tier-1 code, gated at PR time, backed by continuous fuzzing
campaigns for the highest-risk targets. Roll out in three phases.

### Phase 1 — Pilot (complete)
Scope: `packages/ledger/parse-amount.ts` only. Result: champion bug found
(above). Exit criterion met.

### Phase 2 — CI gate (weeks 1–10)
Scope: all risk-tier-1 and risk-tier-2 paths per the risk-tier manifest
(`docs/risk-tier-manifest.yaml`). New or changed code in these paths must
ship with at least one property test encoding a stated invariant before
merge is unblocked. Budget: ≤90s added CI time per run (per L08's
time-boxing guidance); 100 generated cases per property in PR-gate mode,
seed logged and pinned on failure.

### Phase 3 — Continuous fuzzing (weeks 8+, overlapping Phase 2 rollout)
Scope: risk-tier-1 only, starting with parsers and the auth boundary.
Coverage-guided campaigns run nightly against a persistent corpus stored
in `s3://fuzz-corpora/<target>/`, retained indefinitely, versioned
alongside the code it targets. A rotating triage owner (weekly, folded
into the existing on-call rotation) reviews new crashes within 1 business
day per the SLA below.

## Tooling choices per language

| Language | Property testing | Continuous fuzzing | Build/Buy |
|---|---|---|---|
| TypeScript (ledger, api-gateway) | fast-check | jazzer.js, self-hosted runner | Build |
| Go (auth-service) | rapid | go test -fuzz, in-repo corpus | Build |
| Python (etl-pipelines) | Hypothesis | Atheris, self-hosted runner | Build |

No vendor procurement in Phase 1–3. Revisit managed fuzzing infra
(ClusterFuzz self-host or a vendor) if/when a C/C++ or JVM tier-1 target
is added — none exists in the current risk-tier manifest.

## Policy: which code paths require properties

A path requires at least one property test, enforced by CI, when it is
tagged risk-tier-1 or risk-tier-2 in `docs/risk-tier-manifest.yaml`:

- risk-tier-1 (property test AND eventual continuous fuzz target):
  parsers/deserializers of external or user input, money/ledger
  arithmetic, auth/authz decision code, data migrations.
- risk-tier-2 (property test only, PR-gated, no continuous campaign):
  public API request/response handlers, cache invalidation logic,
  anything with prior incident history.
- risk-tier-3 (opt-in, not gated): everything else.

The CI gate reads the manifest and diffs the PR against it — a PR
touching a tier-1/2 path without a corresponding new or existing
property test in the same commit fails the `properties-required` check.
Manifest changes (adding/removing a path's tier) require review from
Platform Reliability, preventing teams from quietly downgrading their
own module to dodge the gate.

## Success metrics (reviewed monthly)

| Metric | Target |
|---|---|
| Risk-tier-1 paths with at least one property test | 100% within 2 quarters |
| Crash-to-triage time (continuous fuzzing) | ≤1 business day |
| PR-gate flakiness rate | <1% of runs (per L08 budget) |
| Escaped defects — bugs in prod that a property/fuzz target *should* have caught | trending to zero, tracked per incident postmortem |
| Corpus growth (tier-1 targets) | non-zero month-over-month, reviewed for staleness |

## Consequences

Positive: earlier detection on the highest-risk code, a durable
regression corpus, a concrete story for audit/compliance review.
Negative: added CI time on gated PRs (bounded by budget above); ongoing
triage-rotation load; risk-tier manifest becomes a new artifact that must
be kept honest as the codebase evolves.

## Rollback

If Phase 2's flakiness rate exceeds budget for two consecutive weeks
without a fix, the gate reverts to warn-only (non-blocking) until the
underlying generator/property is repaired. Continuous fuzzing (Phase 3)
can be paused per-target independently without affecting the PR gate.
```

That document — status, context anchored to a real bug, phased decision, a tooling table, an explicit gating policy, metrics with numbers, and a rollback clause — is the artifact. It is deliberately boring in format (standard ADR shape) because the goal is approval, not novelty; reviewers who have sat through a hundred ADRs will trust one that looks like every other ADR they've approved.

## Pitfalls

- **Boiling the ocean.** Mandating properties org-wide on day one, before a pilot has produced a champion story, burns goodwill fast — every team hit by the gate before it's proven itself becomes a skeptic. Phase it, per the table above, and let the pilot's bug do the persuading.
- **No ROI narrative, or the wrong one.** "We increased property coverage by 40%" convinces nobody outside the team that wrote it. "We found a bug that would have caused a 100x overdraft" convinces a VP in one sentence. Translate every win into avoided cost (incident cost, audit finding, engineer-hours of manual reconciliation) before it reaches anyone outside the pilot team.
- **Buying infra before you can triage its output.** A continuous fuzzing campaign that finds crashes nobody reviews is worse than not running it — it trains the org to treat fuzzing alerts as noise, and by the time someone looks, the backlog is stale duplicates (see L07). Stand up the triage rotation *before* or *simultaneously with* turning on always-on campaigns, never after.
- **No corpus ownership or persistence.** If the seed corpus lives on a laptop or an ephemeral CI runner instead of durable, versioned storage, every campaign restart re-discovers bugs already found and fixed months ago. Corpus persistence is not optional infrastructure — it's the compounding asset that makes "continuous" mean something.
- **Gating on vanity coverage instead of severity.** "% of functions with a property test" rewards teams for writing trivial, low-value properties on tier-3 code to hit a number, while the tier-1 auth boundary sits ungated. Gate and report on risk-tier coverage, not raw percentage.
- **No flakiness budget, so teams route around the gate.** If the PR-gate property tests flake even occasionally without a defined budget and remediation path (L08), engineers will add `.skip`, increase retries silently, or lobby to make the check non-blocking — and once a gate becomes advisory, it's effectively dead. Set the budget explicitly in the ADR and honor the rollback clause when it's breached.
- **Single-champion dependency.** A program that exists because one senior engineer personally understands fast-check and the fuzzing harness is one resignation away from bit-rot. Budget for a second and third person to be trained during the pilot, not after the champion leaves — rotate the triage duty, don't let it calcify around one name.
- **Buying fuzzing infra for a stack it doesn't cover well.** A managed C/C++-oriented fuzzing vendor bought because "fuzzing is good" and then pointed at a TypeScript monorepo is a wasted budget line and a credibility hit for the whole program. Match tooling to the language table, not to whichever vendor had the best sales pitch.
- **Treating the risk-tier manifest as static.** Codebases move — a module that was low-risk six months ago now touches money because a feature grew into it. If nobody owns keeping the manifest current, the gate quietly protects yesterday's risk surface while today's goes ungated.

## Terms used

- **Continuous fuzzing program** — the org-level practice of running coverage-guided fuzzers persistently (not just at PR time) against a durable, growing seed corpus, distinct from the fast PR-gate layer.
- **Risk tier / risk-tier manifest** — a maintained classification of code paths (tier-1/2/3) by how much a defect there would cost, used to scope both the PR gate and continuous campaigns; built from L09's high-value-boundary criteria.
- **PR-gate vs. continuous campaign** — the two-layer model: a fast, budget-bounded check on every pull request (L08) versus a long-running, unbounded fuzzing process against a persistent corpus (L06, L07).
- **Corpus persistence** — storing a fuzzer's accumulated interesting inputs durably and under version control across runs, so campaigns compound instead of restarting from zero each time.
- **Build vs. buy** — the decision, made per language/target rather than org-wide, between assembling fuzzing infra from open tooling versus adopting a managed platform (or free shared infra like OSS-Fuzz/ClusterFuzz) for the always-on layer.
- **OSS-Fuzz / ClusterFuzz** — Google's reference architecture for continuous fuzzing: free always-on compute for qualifying open-source projects (OSS-Fuzz) built on a self-hostable crash-management backend (ClusterFuzz) that handles deduplication, minimization, and bisection.
- **Champion story** — the single concrete, cost-translated bug find from a pilot that carries the funding argument for the rest of the program; the artifact a budget review actually remembers.
- **Flakiness budget** — the tolerance for non-deterministic gate failures before the gate is considered broken and reverts to warn-only; defined in L08, enforced here via the ADR's rollback clause.
- **Crash-to-triage SLA** — the maximum time a continuous-fuzzing finding may sit un-reviewed before someone on the triage rotation looks at it; the operational commitment that makes "buy" not backfire.

## Going deeper

- Back to the practice this program operationalizes: **L09 — Finding the High-Value Boundary** (`./L09-high-value-fuzzing-targets.md`) supplies the risk-tier criteria this lesson's manifest is built from.
- The two mechanics this ADR wires together: **L07 — Triaging Failures Into a Permanent Regression Suite** (`./L07-triage-to-regression-suite.md`) for the crash-triage rotation, and **L08 — Running Generative Tests in CI Without Losing Your Mind** (`./L08-generative-tests-in-ci.md`) for the PR-gate budget and flakiness policy this ADR's rollback clause depends on.
- For the technical depth behind the "continuous fuzzing" layer itself: **L06 — From Random Inputs to Coverage-Guided Fuzzing** (`./L06-coverage-guided-fuzzing.md`).
- If the pilot needs a worked example to point at before it has its own champion bug, start from **L01 — Why Your Example Tests Keep Missing Bugs** (`./L01-why-examples-miss-bugs.md`) through **L04 — The Property Patterns Playbook** (`./L04-property-patterns-playbook.md`).
- Related corpus guides for the governance and funding side of this lesson: `../risk-management/_index.md` (translating technical risk into the language a budget review understands), `../software-quality-metrics/_index.md` (choosing metrics that resist gaming, referenced above under vanity coverage), `../cicd-pipelines/_index.md` (where the PR gate and continuous-campaign pipelines actually live), `../quality-assurance/_index.md` and `../testing-strategy/_index.md` (where this program sits among an org's other test investments), `../threat-modeling/_index.md` and `../owasp-top-10/_index.md` (for scoping the security-boundary slice of the risk-tier manifest), and `../code-review/_index.md` (for how the `properties-required` gate interacts with normal review, e.g. CODEOWNERS on the risk-tier manifest itself).
