---
title: "Security Testing — Rubric"
type: rubric
tags: [security, security-testing, rubric]
---

# Rubric

Rate yourself 1-10 on each dimension. Anchors describe what that score range looks like in practice.

| Dimension | 1-3 | 4-6 | 7-8 | 9-10 |
|---|---|---|---|---|
| Read a SAST finding and judge true/false positive without running the code | Can't explain what a finding means beyond the tool's label | Traces the flagged line but guesses on data flow | Traces the taint path from source to sink confidently for common CWE classes | Does this fast across unfamiliar codebases and languages, including inter-procedural taint |
| Build and interpret an SBOM, prioritize upgrades by exploitability not just CVSS | Doesn't know what an SBOM is | Can generate one with a tool but reads CVSS score alone | Cross-references reachability/exploitability (is the vulnerable path actually called?) before prioritizing | Runs this as a repeatable process across many repos with a documented upgrade policy |
| Design a secret-leak incident runbook (detect, rotate, audit blast radius) | No mental model of what happens after a leaked secret is found | Knows to rotate the credential but stops there | Has a runbook covering detection, revocation, rotation, and blast-radius audit | Runbook is tested, tool-integrated, and covers git-history purge and downstream service impact |
| Configure and interpret an authenticated DAST scan against a live app | Never run a DAST scan | Runs an unauthenticated crawl and skims results | Configures authenticated sessions/API scans and validates findings with a reproducible request | Tunes scan scope and auth flows for complex apps (SPA, multi-tenant, OAuth) with low noise |
| Write a fuzz harness for a real function/endpoint and interpret a crash | Doesn't know what fuzzing is | Runs an off-the-shelf fuzzer against toy input | Writes a coverage-guided harness for a real parser/endpoint and triages a crash to root cause | Builds reusable harness infrastructure and seeds corpora that find deep, non-obvious bugs |
| Scope and commission a pentest, translate report into engineering tickets | Doesn't know the difference between a pentest and a scan | Can read a pentest report but not scope one | Writes a scope/RoE document and converts findings into prioritized, actionable tickets | Manages a pentest vendor relationship and negotiates scope/RoE tradeoffs against budget and risk |
| Place each scanner type correctly in CI/CD with blocking vs advisory gates | No opinion on where scans should run | Runs one scan type somewhere in CI, unclear why there | Places each scan type (pre-commit, PR, build, scheduled) with a reasoned gate policy | Designs gate policy that balances velocity and risk, revisited as false-positive data comes in |
| Design a triage workflow that survives thousands of findings without fatigue | Triages findings one at a time by hand, no dedup | Has ad hoc suppression rules that drift out of date | Runbook covers dedup, baselining, and SLA-driven routing across tools | Triage system scales across teams with metrics feedback loops and low analyst burnout |
| Articulate what each tool class catches vs misses (SAST/DAST/IAST/pentest gaps) | Treats all scanners as interchangeable | Knows SAST vs DAST differ but not why | Can explain coverage gaps precisely (e.g. SAST misses runtime config, DAST misses unreachable code) | Uses this understanding to design complementary tool coverage, not redundant coverage |
| Set severity-based remediation SLAs and defend a risk-acceptance decision | No SLA concept; findings sit indefinitely | Has SLA numbers but no enforcement or exception process | SLAs are tied to severity and enforced, with a documented exception/risk-acceptance process | Defends exceptions to auditors/leadership with clear risk framing and compensating controls |
| Design a multi-repo, multi-team security program with a maturity roadmap | No program-level thinking, only single-repo fixes | Has a checklist of tools but no sequencing or maturity model | Coverage matrix + maturity roadmap exists and is tied to concrete milestones | Roadmap is funded, staffed, and adjusted based on measured outcomes across the org |
| Communicate security testing tradeoffs (cost, noise, coverage) to non-security leadership | Communicates only in tool/CVE jargon | Can explain a single finding's risk in plain language | Frames tradeoffs (cost vs coverage vs velocity) in terms leadership acts on | Routinely shifts budget/roadmap decisions by making the tradeoff case persuasively |
