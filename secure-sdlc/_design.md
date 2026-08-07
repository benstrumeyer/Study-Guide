# Design: Secure SDLC — Shifting Security Left

**Cluster:** security
**Scope:** Security as a lifecycle phase woven through design → code → test → deploy → run; threat modeling early, security gates in CI, secure defaults, security as continuous rather than a final audit.

## Concepts Ladder

1. Shift-left economics: the cost-of-fix curve and security as a continuous discipline, not a pre-launch gate
2. Security requirements as design-doc/ADR content — knowing when a feature needs a threat-model trigger, not the STRIDE technique itself
3. Secure defaults & least-privilege-by-default coding habits (fail securely, defense in depth as code-level design tenets)
4. Static analysis & secret scanning as a pre-merge habit (SAST signal-vs-noise triage)
5. Dependency/supply-chain hygiene enforced at PR time, not just periodic audits
6. Security testing as a first-class test category alongside functional tests (DAST, fuzzing, abuse-case-derived tests)
7. CI/CD security gates & policy-as-code — block vs warn thresholds with an accountable exception process
8. Secure deployment defaults & infrastructure hardening (least-privilege infra, hardened images, secrets injected not baked)
9. Runtime security monitoring & detection signals (security-relevant logging, alerting, security SLOs)
10. The feedback loop — incidents and near-misses rewriting upstream threat models, gates, and defaults
11. Security champions & distributed ownership — the practice surviving without a single gatekeeper
12. Secure-SDLC maturity & program design at organizational scale (honest phase scoring, metrics that matter, spotting security theater)

## Lessons

| # | Title | Teaches | Artifact |
|---|---|---|---|
| 1 | The Cost Curve — Why "We'll Pen-Test Before We Ship" Fails | shift-left economics; cost-of-fix curve; security as continuous not a gate; security debt | Case study tracing one real vulnerability from where it was caught back through each earlier phase, with a cost delta at each point and a one-paragraph shift-left argument |
| 2 | Security Requirements Live in the Design Doc | security requirements as design-doc content; threat-model trigger conditions; secure-by-design vs secure-by-review | Design doc/ADR template addition: a "Security Considerations" section with four anchor questions plus a change-trigger checklist for when a full threat-model review is warranted |
| 3 | Secure by Default — Making the Safe Choice the Only Choice | secure defaults; least privilege by default; fail securely; defense in depth at code level | Default-posture audit of one owned service's entry points, with at least two rewritten into secure-by-default versions and a one-line rationale each |
| 4 | Catching It Before It's Committed — SAST, Secrets, and the Security PR Checklist | SAST as pre-merge habit; secret scanning at commit time; security-focused code review; triaging scanner signal vs noise | SAST + secret scanner wired into a pre-commit hook or PR check, a triage table of findings (true/false positive, fix-now/suppress-with-reason), and a 5-item security addendum to the PR template |
| 5 | Your Dependencies Are Part of Your Codebase | dependency hygiene at PR time; version-pinning discipline as a review concern; block vs warn policy for vulnerable dependencies | SCA check running on every PR for one real repo, demonstrated by deliberately bumping a vulnerable dependency on a test branch and capturing the block, plus a written block-vs-warn policy |
| 6 | Testing for What Breaks on Purpose | security testing as a first-class test category; abuse-case-derived tests; DAST/fuzzing placement in the test pyramid; pen-test cadence and scoping | 3-5 security-specific test cases derived from a feature's abuse cases, automated or added to a manual checklist, each placed in the test pyramid |
| 7 | The Pipeline Won't Ship What It Can't Verify — Security Gates in CI/CD | CI/CD security gates; policy-as-code; break-the-build thresholds; gate ownership and exception process; IaC scanning | A designed (and where possible implemented) security-gate stage naming every check, its pass/fail threshold, who owns overriding a blocked gate, and its position in the pipeline |
| 8 | Secure by Default, Part Two — Deploy and Runtime | secure deployment defaults; infrastructure hardening; secrets injected not baked into images; runtime security monitoring | Hardened deployment config for one service (least-privilege IAM/role, secrets from a manager, hardened base-image change) plus one defined production security signal with alert routing |
| 9 | Closing the Loop — Incidents Rewrite the Model | the feedback loop; security incident vs near-miss; postmortem-to-upstream-artifact tracing | Mini postmortem action-item set for one real or realistic incident/near-miss tracing which gate/default would have caught it earlier, which upstream artifact needs updating, and the concrete closing change |
| 10 | Designing a Secure SDLC for an Organization | security champions and distributed ownership; secure-SDLC maturity and program design; metrics that matter vs vanity metrics; detecting security theater at scale | Secure-SDLC program memo: honest maturity snapshot across all five phases, the one phase to invest in next with a cost-curve justification, a champions/ownership model, three real improvement metrics, and one theater-detection test |

## Rubric Dimensions

1. Shift-left economics fluency — can make the cost-of-fix argument concretely on a real bug, not just recite the slogan
2. Design-phase integration — design docs/ADRs routinely carry a security section and a threat-model trigger check
3. Secure-coding defaults — services default to least-privilege/fail-secure without needing a checklist reminder
4. Pre-merge detection discipline — SAST/secret-scanning findings get triaged (signal from noise), not rubber-stamped or ignored
5. Supply-chain hygiene at review time — dependency changes get the same scrutiny as code changes, every PR not just a quarterly scan
6. Security test coverage — abuse-case-derived tests exist alongside functional tests, not deferred entirely to pen-testing
7. CI/CD gate design — security checks have explicit block/warn thresholds and an accountable exception path
8. Deploy & runtime hardening — infra defaults, secrets handling, and security-relevant alerting are treated as part of the same practice as code
9. Feedback-loop discipline — postmortems reliably produce upstream artifact changes, not just point patches
10. Shared ownership — the practice survives without one person personally gatekeeping every PR or review
11. Program-level prioritization — can honestly maturity-score each lifecycle phase and justify where to invest next
12. Detecting security theater — can name the tell that a given control, gate, or review is performative rather than protective

## Crosslinks to Existing Corpus Guides

- [threat-modeling](../threat-modeling/_index.md)
- [owasp-top-10](../owasp-top-10/_index.md)
- [secrets-management](../secrets-management/_index.md)
- [security-headers](../security-headers/_index.md)
- [supply-chain-security](../supply-chain-security/_index.md)
- [cicd-pipelines](../cicd-pipelines/_index.md)
- [testing-in-ci](../testing-in-ci/_index.md)
- [incident-response](../incident-response/_index.md)
- [code-review](../code-review/_index.md)
- [authorization](../authorization/_index.md)
- [web-auth](../web-auth/_index.md)
- [privacy-compliance-law](../privacy-compliance-law/_index.md)
- [risk-management](../risk-management/_index.md)
- [release-management](../release-management/_index.md)
- [design-docs-adrs](../design-docs-adrs/_index.md)
- [quality-assurance](../quality-assurance/_index.md)
- [sre-reliability-engineering](../sre-reliability-engineering/_index.md)
- [engineering-safely](../engineering-safely/_index.md)

No missing concept guides were flagged in the design spec.
