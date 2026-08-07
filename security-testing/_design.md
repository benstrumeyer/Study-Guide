---
title: "Security Testing — Design"
type: design
tags: [security, security-testing, design]
---

# Design: Security Testing

Slug: `security-testing` · Cluster: `security`

Scope: SAST, DAST, IAST, dependency/SCA scanning, secret scanning, fuzzing, and pentest as pipeline stages and disciplines; triage, false positives, shifting findings left.

## Concepts Ladder

1. vulnerability-classes-and-severity (CWE/CVSS)
2. static-analysis-sast
3. dependency-scanning-sca
4. secret-scanning
5. dynamic-analysis-dast
6. interactive-analysis-iast
7. fuzzing
8. manual-pentest-and-red-teaming
9. triage-and-false-positive-management
10. shift-left-pipeline-placement
11. remediation-workflows-and-severity-slas
12. org-wide-program-design-and-maturity

## Lesson Table

| # | Title | One-line | Teaches |
|---|---|---|---|
| 1 | Your First Vulnerability | Run a SAST tool on real code and watch it catch something you wrote wrong. | vulnerability-classes-and-severity, static-analysis-sast |
| 2 | Reading a SAST Report Like an Engineer | Understand taint tracking well enough to know which findings are real without running the code. | static-analysis-sast, triage-and-false-positive-management, vulnerability-classes-and-severity |
| 3 | Your Dependencies Are Your Attack Surface | Third-party and transitive packages are the biggest, least-visible part of your attack surface. | dependency-scanning-sca, sbom, transitive-dependency-risk |
| 4 | Secrets Don't Belong in Git History | Catching a leaked credential before commit is cheap; catching it after is an incident. | secret-scanning, remediation-workflows-and-severity-slas, shift-left-pipeline-placement |
| 5 | Attacking Your Own Running App: DAST | Automated black-box testing against a live app finds what static analysis structurally can't see. | dynamic-analysis-dast, attack-surface, vulnerability-classes-and-severity |
| 6 | Instrumented Testing: IAST and Fuzzing | Combine runtime instrumentation with adversarial input generation to find what neither black-box nor white-box scanning catches alone. | interactive-analysis-iast, fuzzing |
| 7 | The Human Layer: Pentesting and Red Teaming | Automated tooling can't find business-logic flaws — that's what you pay a human adversary for. | manual-pentest-and-red-teaming, business-logic-vulnerabilities, rules-of-engagement |
| 8 | Wiring It Into the Pipeline | Every scan type belongs at a specific SDLC stage with a specific gate policy. | shift-left-pipeline-placement, security-gates-blocking-vs-advisory, cicd-pipeline-integration |
| 9 | Triage at Scale: Signal, Noise, and SLAs | At 1,000+ findings across five tools, triage stops being a task and becomes a system. | triage-and-false-positive-management, remediation-workflows-and-severity-slas, software-quality-metrics-for-security |
| 10 | The Architect: Designing an Org-Wide Security Testing Program | At org scale, security testing is a portfolio decision — tool consolidation, risk tiering, and culture matter more than any single scan. | org-wide-program-design-and-maturity, risk-tiering, security-champions-culture, compliance-drivers |

## Rubric Dimensions

1. Can read a SAST finding and correctly judge true/false positive without running the code
2. Can build and interpret an SBOM and prioritize dependency upgrades by exploitability, not just CVSS score
3. Can design a secret-leak incident runbook (detect, rotate, audit blast radius)
4. Can configure and interpret an authenticated DAST scan against a live app
5. Can write a fuzz harness for a real function or endpoint and interpret a crash
6. Can scope and commission a pentest, and translate a pentest report into engineering tickets
7. Can place each scanner type correctly in a CI/CD pipeline with appropriate blocking vs advisory gates
8. Can design a triage workflow that survives thousands of findings without fatigue (dedup, suppression, SLA)
9. Can articulate what each tool class catches vs misses (SAST vs DAST vs IAST vs pentest coverage gaps)
10. Can set severity-based remediation SLAs and defend a risk-acceptance/exception decision
11. Can design a multi-repo, multi-team security testing program with a maturity roadmap
12. Can communicate security testing tradeoffs (cost, noise, coverage) to non-security engineering leadership

## Crosslinks to Existing Corpus Guides

- owasp-top-10
- threat-modeling
- secrets-management
- web-auth
- security-headers
- cicd-pipelines
- github-actions
- jenkins
- testing-in-ci
- testing-strategy
- code-review
- incident-response
- privacy-compliance-law
- risk-management
- software-quality-metrics
- release-management
