---
title: "Security Testing — Concepts Ladder"
type: concepts
tags: [security, security-testing, concepts]
---

# Concepts Ladder

The route up, one rung at a time.

1. **Vulnerability classes and severity (CWE/CVSS)** — Before you can scan for anything, you need a vocabulary for what a "finding" is: a CWE names the class of weakness (e.g. SQL injection), CVSS scores how bad it is. Everything downstream — triage, SLAs, prioritization — depends on this shared language.
2. **Static analysis (SAST)** — Source-level scanning that traces data from untrusted inputs ("sources") to dangerous operations ("sinks") without running the code. It catches real bugs early but produces false positives when it can't fully model runtime context.
3. **Dependency scanning (SCA)** — Your own code is a small fraction of what ships; third-party and transitive packages are the rest. SCA tools match your dependency tree against CVE feeds and can produce an SBOM documenting exactly what's in your software supply chain.
4. **Secret scanning** — Credentials committed to git — even briefly — live in history forever unless purged. Secret scanning catches them via pattern and entropy detection, ideally before the commit ever lands.
5. **Dynamic analysis (DAST)** — Black-box testing against a running application, sending real requests and observing real responses. It finds runtime and configuration issues that static analysis structurally cannot see, at the cost of needing a live, often authenticated, target.
6. **Interactive analysis (IAST)** — A hybrid: instrumentation inside the running app correlates dynamic test traffic with the actual code path executed, combining DAST's runtime accuracy with SAST's code-level precision.
7. **Fuzzing** — Automated, often coverage-guided, generation of malformed or unexpected input to crash or hang a target function, exposing bugs no one thought to write a test case for.
8. **Manual pentest and red teaming** — Human adversaries find what tooling can't: business-logic flaws, chained low-severity issues, and creative abuse of intended functionality. This is where automation hits its ceiling.
9. **Triage and false-positive management** — Once multiple tools are running, the bottleneck stops being "find vulnerabilities" and becomes "tell signal from noise" — dedup across tools, suppression rules, and accepted-risk tracking at volume.
10. **Shift-left pipeline placement** — Every scan type belongs at a specific SDLC stage (pre-commit, PR, build, scheduled) with an explicit blocking-vs-advisory policy. Placement decisions trade developer velocity against how early a class of bug gets caught.
11. **Remediation workflows and severity SLAs** — Findings need an owner, a deadline tied to severity, and a documented path for exceptions — otherwise triage work evaporates and backlogs rot.
12. **Org-wide program design and maturity** — At scale, security testing is a portfolio decision: which tools to consolidate, how to tier risk across repos and teams, how to build a security-champions culture, and how compliance drivers (SOC2, PCI) shape the roadmap.
