---
title: "Security Testing — SAST, DAST, Dependency Scanning & Pentest"
type: index
tags: [security, security-testing, sast, dast, sca, pentest, appsec]
---

# Security Testing — SAST, DAST, Dependency Scanning & Pentest

Security testing is the set of disciplines — static analysis, dependency and secret scanning, dynamic and interactive analysis, fuzzing, and human-led pentesting — that finds vulnerabilities before an attacker does. This guide builds from reading a single SAST finding correctly up to designing an org-wide, multi-team security testing program: which scanner runs at which pipeline stage, how findings get triaged at scale, and how tradeoffs get communicated to non-security leadership.

## Map

- [Rubric](./rubric.md) — how to rate yourself 1-10 across the discipline's core skills
- [Concepts Ladder](./concepts.md) — the route from a single finding to a program
- [Dictionary](./dictionary.md) — every term in this guide, defined

## Lessons

1. [Your First Vulnerability](./lessons/L01-your-first-vulnerability.md)
2. [Reading a SAST Report Like an Engineer](./lessons/L02-reading-a-sast-report.md)
3. [Your Dependencies Are Your Attack Surface](./lessons/L03-dependencies-are-attack-surface.md)
4. [Secrets Don't Belong in Git History](./lessons/L04-secrets-dont-belong-in-git-history.md)
5. [Attacking Your Own Running App: DAST](./lessons/L05-attacking-your-own-app-dast.md)
6. [Instrumented Testing: IAST and Fuzzing](./lessons/L06-instrumented-testing-iast-fuzzing.md)
7. [The Human Layer: Pentesting and Red Teaming](./lessons/L07-human-layer-pentesting-red-teaming.md)
8. [Wiring It Into the Pipeline](./lessons/L08-wiring-into-the-pipeline.md)
9. [Triage at Scale: Signal, Noise, and SLAs](./lessons/L09-triage-at-scale-signal-noise-slas.md)
10. [The Architect: Designing an Org-Wide Security Testing Program](./lessons/L10-architect-org-wide-security-program.md)
