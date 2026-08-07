---
title: "Security Testing — Dictionary"
type: dictionary
tags: [security, security-testing, dictionary]
---

# Dictionary

**SAST (static application security testing)** — Analysis of source code, bytecode, or binaries without executing them, tracing data flow from untrusted inputs to dangerous operations to flag potential vulnerabilities. Runs early (IDE, pre-commit, PR) but is prone to false positives since it can't observe runtime behavior.

**DAST (dynamic application security testing)** — Black-box testing that sends real requests to a running application and inspects the responses for vulnerabilities, with no access to source code. Catches runtime and configuration issues SAST can't see, but needs a live target and can't point to the exact line of code responsible.

**IAST (interactive application security testing)** — Instrumentation embedded in a running application that observes actual code execution while the app is exercised (by tests, DAST scans, or users), combining DAST's runtime accuracy with SAST's code-level precision.

**SCA (software composition analysis)** — Scanning that inventories third-party and transitive dependencies and matches them against known-vulnerability databases (CVE feeds), the core technique behind dependency scanning.

**SBOM (software bill of materials)** — A machine-readable inventory of every component, library, and version that makes up a piece of software, used to answer "are we affected by this new CVE?" quickly and to support supply-chain risk assessment.

**CVE (Common Vulnerabilities and Exposures)** — A standardized identifier for a specific, publicly disclosed vulnerability in a specific product or library, used as the common key that connects scanners, advisories, and patches.

**CWE (Common Weakness Enumeration)** — A taxonomy of vulnerability *classes* (e.g. CWE-89 SQL Injection, CWE-79 Cross-Site Scripting), as distinct from CVE which identifies specific instances. SAST/DAST findings are typically tagged with a CWE.

**CVSS (Common Vulnerability Scoring System)** — A standardized numeric score (0-10) and vector string describing how severe and how exploitable a vulnerability is, used to prioritize remediation — though it deliberately excludes context like whether the vulnerable code path is actually reachable in your app.

**Taint analysis / taint tracking** — The core technique behind SAST and IAST: marking data from untrusted sources (e.g. user input) as "tainted" and tracing whether it reaches a sensitive "sink" (e.g. a SQL query, a shell command) without passing through proper sanitization.

**Coverage-guided fuzzing** — An automated testing technique that generates malformed or random input and uses code-coverage feedback to steer future inputs toward unexplored paths, maximizing the chance of triggering a crash or hang.

**Secret scanning** — Automated detection of credentials, API keys, and tokens accidentally committed to source control, typically run pre-commit and in CI, and often against full git history to catch what's already been pushed.

**Entropy detection** — A heuristic used by secret scanners that flags strings with unusually high randomness (entropy) as likely credentials or keys, complementing pattern-based detection for secrets that don't match a known format.

**Pentest / penetration test** — A time-boxed, scoped engagement where a human tester (internal or third-party) actively attempts to exploit an application or system the way a real attacker would, going beyond what automated scanners can find.

**Red team / purple team** — A red team simulates a real adversary against an organization's detection and response capability, typically without defenders' foreknowledge; a purple team runs the same exercise collaboratively with defenders (blue team) to maximize learning over stealth.

**Bug bounty program** — An ongoing, crowdsourced program that pays independent researchers to find and responsibly disclose vulnerabilities, complementing scheduled pentests with continuous, adversarially-motivated testing.

**False positive / false negative** — A false positive is a reported finding that isn't actually exploitable or real; a false negative is a real vulnerability the tool failed to catch. Every scanner trades off between these two failure modes.

**Triage** — The process of reviewing raw scanner output and classifying each finding as confirmed, false positive, or accepted risk, and routing confirmed findings to an owner — the step that turns noisy tool output into actionable work.

**Suppression rule / baseline** — A recorded decision to ignore a specific finding (or class of findings) going forward, either because it's a confirmed false positive or an accepted risk, so triage doesn't have to be repeated on every scan.

**Severity SLA** — A policy that ties a maximum remediation time to a finding's severity (e.g. critical: 7 days, low: 90 days), giving triage and remediation a measurable, enforceable deadline.

**Risk acceptance / security exception** — A documented, time-bound decision to knowingly leave a finding unremediated because the cost or disruption of fixing it outweighs the risk, typically requiring sign-off from someone with the authority to accept that risk.

**Shift-left** — The practice of moving security testing earlier in the SDLC (into the IDE, pre-commit, and PR stages) rather than only at the end, so vulnerabilities are cheaper to fix and less likely to reach production.

**Security gate (blocking vs advisory)** — A pipeline checkpoint tied to a scan's results: a blocking gate fails the build/PR on qualifying findings, while an advisory gate surfaces findings without stopping the pipeline — the choice balances risk against developer velocity.

**Attack surface** — The complete set of points where an unauthorized user could attempt to enter or extract data from a system — every exposed endpoint, dependency, credential, and input field contributes to it.

**Business logic vulnerability** — A flaw in the application's intended workflow or rules (e.g. bypassing a payment step, manipulating a discount code) rather than in code-level implementation — inherently hard for automated tools to find since the code is "working as written," just not as intended.

**Rules of engagement (RoE)** — The formal document that defines a pentest's scope, allowed techniques, timing, exclusions, and emergency-stop procedures, agreed by both the tester and the organization before testing begins.

**Dependency confusion** — A supply-chain attack where a malicious package is published to a public registry using the same name as an internal/private package, tricking a misconfigured build into pulling the attacker's version instead.

**Transitive dependency** — A dependency of a dependency: a package your code doesn't import directly but that gets pulled in by something you do depend on, often the largest and least-visible slice of an application's attack surface.

**Pre-commit hook** — A script that runs automatically before a git commit is finalized, commonly used to run fast secret-scanning or lint checks so problems are caught before they ever enter history.

**Security champion** — An engineer embedded in a product team (not on the security team) who acts as the local point of contact for security practices, helping scale security culture without every team needing a dedicated security engineer.

**MTTR (mean time to remediate)** — A metric tracking the average time between a vulnerability being discovered and being fixed, used alongside backlog age and false-positive rate to measure whether a security testing program is actually keeping up.
