# Rung 3 — Auditing Known Vulnerabilities: Advisories, Severity, and Triage

> **The audit tool tells you what's known-bad**: it cannot tell you what matters — that judgment is yours, and it is the entire skill.

**Tier:** Novice  ·  **Lesson handle:** A triage table for a real project's audit findings: identifier, affected/fixed versions, reachability judgment, and a decision per finding — plus one finding deliberately deprioritized with a defensible written rationale.

---

## Intuition

Imagine you own a ten-year-old car. One morning you find a recall notice in the mail. It says: "Vehicles with VINs in the range X–Y, manufactured between these dates, containing brake-assist module part number Z-7741, may experience hydraulic failure under sustained high-speed braking on wet roads."

Your first instinct is alarm. Then you read it more carefully.

Does your car have that part number? You check the service history — your trim level shipped with a different module entirely. The recall does not apply. You file the letter and move on.

But your neighbor has the same make and model, same year — and his VIN falls inside the range. He has the part. He also happens to drive the highway every morning in Pacific Northwest rain. For him the recall is urgent. He books the dealer immediately.

A third neighbor has the part and the VIN, but she lives in Phoenix and uses the car only on dry suburban streets at low speeds. The failure mode requires sustained highway braking on wet pavement. Her risk is real but small. She might reasonably schedule the fix at her next oil change rather than clearing her week.

A vulnerability advisory works exactly this way. It is a structured claim that a particular software component, across a particular version range, contains a flaw that can be exploited under a particular set of conditions. The advisory database is the recall registry. Your lockfile is your VIN. The audit tool is the automated lookup that says "you have a match." But the advisory's severity rating is not a verdict about your situation — it is a population-level claim about how bad the flaw is in the worst-case deployment. Your deployment may not be the worst case. Or it may be worse than the average case. Only you can know, because only you know whether your car has that part and whether you drive those roads.

This is the entire lesson: learn to run the lookup, read the advisory carefully, and judge how much of it actually applies to you — without either dismissing everything or treating every finding as a five-alarm fire.

---

## What's actually happening

### The advisory database and the audit tool

When you run an audit — `npm audit`, `pip-audit`, `osv-scanner`, or when Dependabot opens a PR — the tool is performing a lookup. It takes every package at its resolved version from your lockfile, sends those package-name-plus-version pairs to a database of known security advisories, and returns every advisory that covers any of your versions.

The databases that back these tools are aggregations. The two most important identifiers you will see are **CVE** (Common Vulnerabilities and Exposures) and **GHSA** (GitHub Security Advisory). A CVE is a globally unique identifier assigned by the CVE Program, typically after public disclosure. A GHSA is GitHub's own namespace; GitHub often publishes advisories before a CVE is assigned, or for ecosystems where CVE coverage is sparse. Both point to the same underlying facts: a description of the flaw, the version range it affects, and, when available, the version in which it was fixed.

The tools differ in where they look and how they expose results:

- `npm audit` queries the npm security registry directly, which mirrors the GitHub Advisory Database for the npm ecosystem. It is built into the npm CLI, so it runs automatically on `npm install` by default.
- `pip-audit` queries the OSV database and the Python Package Index's advisory feed for PyPI packages.
- `osv-scanner` is a cross-ecosystem scanner that queries the OSV (Open Source Vulnerabilities) database, which aggregates advisories from GitHub, PyPI, RubyGems, Go, Maven, crates.io, and others. It can scan lockfiles, container images, and directory trees.
- Dependabot is GitHub's automated service; it reads your manifest and lockfile, detects advisories, and opens pull requests proposing version bumps. Renovate is a similar tool with more configuration surface.

All of them are doing the same underlying thing: resolving your dependency tree, then checking versions against a database. The quality of the result is bounded by the quality of the database and the completeness of your lockfile. If your lockfile is absent or stale, the audit degrades gracefully toward uselessness.

### Anatomy of an advisory

Every advisory has the same structure, even if different databases present it with different formatting. Understanding the anatomy is essential because it tells you exactly what the advisory is and is not claiming.

**Affected version range.** The advisory specifies the versions of the package that contain the flaw. This is almost always expressed as a range: "all versions before 2.3.1" or "versions from 1.4.0 through 1.6.2, not including 1.6.3." The range is written from the perspective of the package's semver history. Your job is to check whether your resolved version falls inside that range.

**Fixed version.** If the maintainers have released a patched version, the advisory will list it. Sometimes there is no fixed version yet — the vulnerability is disclosed but the patch has not shipped, or the package is unmaintained. That situation requires a different response than a simple bump.

**CVE / GHSA identifier.** The unique key that lets you look up more information. If the audit output only shows you a brief description, you can take this identifier, paste it into the National Vulnerability Database (NVD) or the GitHub Advisory Database, and read the full disclosure: proof-of-concept code, researcher writeup, vendor response, CWE classification (Common Weakness Enumeration — the category of flaw, like "improper input validation" or "path traversal").

Stripped down, that's what an audit tool's finding actually is — a structured record matching these fields against your lockfile:

```json
{
  "id": "GHSA-27h2-hvpr-p74q",
  "package": "example-parser",
  "affected_range": ">=2.0.0, <2.1.4",
  "fixed_version": "2.1.4",
  "severity": "high",
  "cvss_score": 7.5,
  "cwe": "CWE-1321"
}
```

**Severity rating.** This is where most of the misunderstanding lives. Severity is expressed as a label — Critical, High, Moderate, Low — and is almost always backed by a CVSS score (Common Vulnerability Scoring System). CVSS is a formula that takes several axes into account: how difficult is the vulnerability to exploit, does it require authentication, does it require user interaction, what is the impact on confidentiality / integrity / availability, can it be exploited remotely. The score is calculated assuming a generic worst-case deployment.

The severity label is a claim about the flaw in isolation. It is not a claim about your application. A "Critical" CVSS rating means: in the worst-case scenario for this class of vulnerability, the impact is devastating. It does not mean your application is devastated. That judgment requires the second axis.

### Severity vs. reachability: the two-axis triage

Every finding you encounter can be placed on a two-axis grid.

The first axis is **severity** — the population-level claim from the advisory. High means the flaw is serious in bad deployments. Low means even in bad deployments the impact is limited.

The second axis is **reachability** — whether your application actually exercises the vulnerable code path in a way that an attacker can influence. This requires you to answer a chain of questions:

1. Is the vulnerable package a direct dependency, or transitive? If it is three layers deep in the dependency tree, your application almost certainly does not call the vulnerable function directly. Something else does. Does that something else expose the vulnerability to external input?

2. Do you call the specific function, class, or code path that the advisory describes? Many advisories are very precise. "The `parseUrl()` function in versions before X fails to sanitize the protocol field" — do you call `parseUrl()`? If the library has twenty functions and you use one of them, the other nineteen's flaws may not touch you.

3. Is the input to that code path attacker-influenced? A remote code execution vulnerability in a function that only ever receives hardcoded configuration strings from your own codebase is not a practical RCE in your deployment. A path traversal vulnerability in a function that receives filenames from HTTP query parameters is extremely relevant.

4. Is the vulnerable package actually reachable in your production build? Some packages are dev-only or test-only. A vulnerability in a code formatter used only during development does not expose your production server.

The combination of these two axes produces four zones:

- **High severity + high reachability:** Act immediately. This is the real fire.
- **High severity + low reachability:** Prioritize soon, but not at the cost of breaking everything today. Track it. Plan the fix.
- **Low severity + high reachability:** Often underrated by teams. If the flaw is consistently reachable with attacker input, "Low" severity can still mean real exposure. Treat it seriously.
- **Low severity + low reachability:** Deprioritize. Schedule it into normal maintenance. Document why you are waiting.

The most dangerous failure mode in auditing is treating the severity axis as the only axis. Teams that do this become either paralyzed — everything Critical is an emergency, findings pile up faster than capacity — or cynical — "another audit failure, close it." Both outcomes make you less secure than a team that triages honestly and acts on genuine exposure.

### The fix: version bumps and the gaps

In the majority of cases, the fix for an advisory is a version bump. The advisory will tell you the fixed version; your job is to update your lockfile to resolve to that version or later.

For a **direct dependency**, this is straightforward: change the version constraint in your manifest, run your package manager's install/lock command, and the lockfile updates. Your tests should confirm the upgrade does not break anything.

For a **transitive dependency** — a dependency of a dependency — the process is more indirect. You cannot directly change what version a transitive package resolves to without either:

- Upgrading the direct dependency that pulls in the transitive one, hoping it has updated its own dependency requirements to exclude the vulnerable range, or
- Using an **override** or **resolution** mechanism (called `overrides` in npm, `resolutions` in Yarn, `dependency overrides` in Gradle) to force the entire tree to use a specific version of the transitive package regardless of what upstream packages request. This is a blunt instrument: it bypasses the upstream package's expressed version requirements, which can introduce incompatibilities. Use it with care and regression-test thoroughly.

Sometimes **no fix exists yet.** The advisory has been published but the maintainer has not released a patch — the package may be abandoned, or the fix may be in progress. In this case your options are:

- **Mitigate at the application layer.** If the vulnerability is in an input-handling function, you can sanitize inputs before passing them to the vulnerable code, reducing the attack surface without changing the package version.
- **Replace the package.** If no patch is forthcoming and the flaw is significant, a well-maintained alternative may exist.
- **Accept the risk with documentation.** If the vulnerability is low reachability in your context and there is genuinely no fix, document it in your triage table with the reasoning. This is not ignoring the problem — it is making a deliberate, traceable decision. Revisit it when a fix ships.

### A clean audit is a snapshot, not a promise

This point is easy to overlook and important enough to state plainly: passing an audit today does not mean you will pass one tomorrow.

Vulnerability research is continuous. New advisories are published daily. A package that had no known vulnerabilities yesterday may have one disclosed this morning. Attackers often race to exploit a window between public disclosure and patch adoption — particularly for high-severity findings in widely used packages.

This means two things for how you organize your process:

**Audit in CI.** Every pull request, every merge to main should run the audit tool and fail the build (or at minimum alert) if new findings appear above your severity threshold. Auditing only on release, or only when someone remembers, is equivalent to checking the recall list once a year and assuming nothing new came out.

**Subscribe to alerts.** Dependabot, GitHub's security alerts feature, and OSV's notification feeds can push alerts to your repository or communication channels when new advisories are published that affect your current lockfile. These fill the gap between CI runs on active code and your dormant or release-frozen codebases.

The mental model you want: the audit is a continuous background process, not a checkbox on a release checklist. Today's clean scan is a useful data point. It expires.

---

## The workflow (copy this)

Follow these steps each time you work through an audit, whether it was triggered by a CI failure, a Dependabot alert, or a scheduled review.

**Step 1: Run the audit and capture the output.**
Run the appropriate tool for your ecosystem: `npm audit --json > audit.json`, `pip-audit --output=json`, `osv-scanner --lockfile=...`, or open the Dependabot alert list in your repository. Capture the full machine-readable output if possible — you will refer back to it.

**Step 2: List every finding with its identifier.**
Pull out each distinct advisory identifier (CVE or GHSA), the package name, your current resolved version, and the fixed version. Do not start triaging yet — get everything on the table first. If an advisory affects multiple packages or multiple versions of the same package, list each as a separate row.

**Step 3: For each finding, read the full advisory.**
Do not rely solely on the audit tool's one-line summary. Look up the identifier in the GitHub Advisory Database or NVD. Read the description: what is the actual flaw? What does an attacker need to do to exploit it? What is the impact? Note the CVSS score and its subscores.

**Step 4: Judge reachability.**
For each finding, answer the reachability questions: Is the vulnerable package direct or transitive? Do you call the specific vulnerable code? Is the input path attacker-controlled in your deployment? Is this package present in production or dev/test only? Write a one-sentence reachability assessment in plain language. "We use this package only in our test suite." "We call the HTTP parser function on every request from anonymous users." "This is a transitive dependency of our linter; it never runs in production."

**Step 5: Assign a decision.**
Based on severity and reachability together, assign one of four decisions:

- **Fix now** — High/Critical severity AND meaningful reachability. Block the release or create an urgent task.
- **Fix soon** — High/Critical severity but low reachability, OR moderate severity with meaningful reachability. Schedule within the current sprint or release cycle.
- **Fix at next update** — Low severity, low reachability. Roll into your normal dependency maintenance cadence.
- **Accept / monitor** — No fix exists, reachability is low, risk is understood and documented. Set a reminder to re-check when a fix ships.

**Step 6: Execute the fixes you've prioritized.**
For "fix now" and "fix soon" items: bump the version in your manifest, run the lock command, run your full test suite. If a transitive package has no direct upgrade path, apply an override and test. If no fix exists, implement the application-layer mitigation if one is practical.

**Step 7: Record everything in the triage table.**
Document your reasoning. The triage table is not bureaucracy — it is the institutional memory that lets the next person (or future you) understand why a finding is open, why one was closed without fixing the package, and when decisions were made. It also demonstrates due diligence if a vulnerability is later exploited and the question is "did you know about this?"

**Step 8: Add the audit to CI and configure alerts.**
If it is not already there, add the audit tool to your CI pipeline. Configure it to fail on findings above your chosen severity threshold (typically "High" or "Critical"). Enable repository security alerts so new advisories surface automatically between CI runs.

---

## Produce the artifact

Copy this triage table template into your repository (a `security/audit-triage.md` file is a good home) and fill it in from a real audit run.

```markdown
# Dependency Audit Triage
**Date:** YYYY-MM-DD
**Tool:** <!-- e.g. npm audit, pip-audit, osv-scanner -->
**Project:** <!-- repository / application name -->
**Auditor:** <!-- your name or team -->

---

## Findings

| # | Identifier | Package | Current Version | Fixed Version | Severity | Direct / Transitive | Reachability Assessment | Decision | Notes |
|---|------------|---------|-----------------|---------------|----------|---------------------|------------------------|----------|-------|
| 1 | GHSA-xxxx-xxxx-xxxx | example-parser | 2.1.0 | 2.1.4 | High | Direct | Called on every incoming HTTP request body; input is attacker-controlled | Fix now | Bumping to 2.1.4; no breaking changes in changelog |
| 2 | CVE-YYYY-NNNNN | some-deep-util | 1.0.2 | 1.0.5 | Critical | Transitive (via build-tool → some-deep-util) | Only runs during local build steps; never executes in production or in CI artifact | Fix soon | Will update build-tool to version that pulls in 1.0.5; no production exposure |
| 3 | GHSA-yyyy-yyyy-yyyy | dev-linter-plugin | 3.4.1 | none yet | Moderate | Transitive (via linter) | Dev/test tooling only; not present in any production build or container image | Accept / monitor | No fix available as of this date. Package is dev-only with zero production reachability. Will revisit when maintainer ships patch. Tracking in issue #42. |
| 4 | CVE-ZZZZ-NNNNN | http-client | 4.2.0 | 4.2.3 | Low | Direct | Used for internal health-check pings to our own services on a private network; not exposed to external input | Fix at next update | Low severity, controlled input, internal network only. Will bundle with next scheduled dependency sweep. |

---

## Deliberately Deprioritized Finding

**Finding #3 — GHSA-yyyy-yyyy-yyyy in dev-linter-plugin**

**Rationale:** This advisory describes a path traversal vulnerability in the plugin's file-reading utility. The severity rating of Moderate reflects a real flaw in the package. However, this package is exclusively a development-time dependency: it is loaded by our linter during local developer runs and CI lint checks, and it is not bundled into, installed on, or reachable from any production environment. The vulnerable code path processes file paths supplied by the linter configuration, which is committed to the repository and not attacker-controlled in any realistic scenario. There is no current fixed version. We have opened an issue with the maintainer and will upgrade immediately when a patched version ships. Risk accepted for dev tooling only, under these specific conditions, until a fix is available.

**Re-check trigger:** New advisory version published, or package reaches end-of-active-maintenance with no patch forthcoming (in which case we evaluate replacement).
```

The deliberately deprioritized entry is the most important part of the artifact. It forces you to articulate your reasoning in writing. If you cannot write a defensible rationale, that is a signal the deprioritization is not actually defensible.

---

## Pitfalls

**Pitfall 1: Treating every finding as a fire**
The tell: your team's first response to `npm audit` output with twenty findings is a scramble to fix all of them this afternoon, blocking the release, causing a breaking change from a hasty transitive override, and burning out the on-call engineer.
Fix: Do the two-axis triage before touching anything. Most findings in mature projects are low-reachability transitive dependencies with moderate severity. Fix the real fires. Schedule the rest. A triaged backlog is not negligence — it is operational sanity.

**Pitfall 2: Treating a passed audit as a durable guarantee**
The tell: the team runs the audit once before a major release, sees a clean result, and then does not run it again for three months. A critical advisory for a package you use is published six days after the release. Nobody knows.
Fix: Audit in CI on every build. Enable advisory alerts (Dependabot, OSV notifications) so new disclosures surface immediately, even for a codebase that is not actively being developed.

**Pitfall 3: Bumping blindly without tests**
The tell: a developer sees a High finding, bumps the dependency immediately, pushes without running tests, and the version bump introduced a breaking API change that takes down a production endpoint two hours later.
Fix: Every dependency upgrade, even a patch bump triggered by a security advisory, must run through your full test suite before merging. Security fixes sometimes contain incidental behavior changes. Treat the version bump like any other dependency update: test it.

**Pitfall 4: Ignoring transitive findings entirely**
The tell: the team has a policy of "we only care about direct dependencies" and systematically closes all transitive findings without evaluation. Eventually a critical transitive package is exploitable through the direct dependency that wraps it.
Fix: Transitive findings warrant a reachability assessment, not automatic dismissal. Many transitive findings are genuinely low-risk. But the assessment must be made explicitly, not assumed. The reachability question applies just as much to transitive packages as direct ones — it just takes a bit more digging to answer.

**Pitfall 5: Over-trusting the severity label without reachability context**
The tell: the team auto-closes all "Low" findings without reading them, or auto-blocks on all "Critical" findings without considering reachability. Both policies misfire. A consistently reachable Low can matter; an unreachable Critical may not need emergency treatment.
Fix: Severity is one axis. It informs priority but does not substitute for the reachability question. Read every advisory. Two minutes of reading prevents both the unnecessary emergency and the missed real exposure.

**Pitfall 6: No documented rationale for accepted findings**
The tell: the triage table exists but the "Notes" column for accepted/deprioritized items says only "low risk" or is blank. Six months later, a new engineer sees the open finding and has no idea whether it was evaluated carefully or accidentally overlooked. The finding gets re-evaluated from scratch, or worse, assumed safe without re-evaluation.
Fix: Write the rationale in full sentences. Describe the specific condition under which you judged the finding to be low priority. Note what would change your decision. Sign it with a date. The triage table is a living document, not a status board.

---

## Terms used

- **Vulnerability audit** — A process that compares the packages in your lockfile against a database of known security advisories and reports every match. The audit tells you what is known-bad at the version you have resolved; it does not tell you whether you are exploitable.

- **Security advisory** — A structured disclosure describing a vulnerability in a specific package across a specific version range. Includes the affected range, fixed version (if available), severity rating, and a description of the flaw.

- **CVE (Common Vulnerabilities and Exposures)** — A globally unique identifier for a publicly disclosed vulnerability, assigned by the CVE Program. Serves as a stable reference key across databases, tools, and discussions.

- **GHSA (GitHub Security Advisory)** — GitHub's own advisory identifier namespace. GitHub often publishes advisories before a CVE is assigned. GHSA identifiers are queryable in the GitHub Advisory Database.

- **Severity** — A label (Critical, High, Moderate, Low) backed by a CVSS score, expressing how serious the vulnerability is in a worst-case deployment. Severity is a population-level claim about the flaw, not a verdict about your application.

- **Reachability** — Whether your application actually exercises the vulnerable code path in a way that attacker-controlled input can reach. The second and essential axis of triage; cannot be determined by the advisory database, only by you.

- **Triage** — The process of evaluating audit findings by severity and reachability together, assigning a priority and decision to each, and documenting the reasoning. The core skill of this lesson.

- **Direct dependency** — A package explicitly declared in your manifest that your own code imports. You control this dependency's version constraint directly.

- **Transitive dependency** — A package that your dependencies (or their dependencies) require, not one you declared yourself. It appears in your lockfile but not your manifest. You do not control its version constraint directly.

- **Dependency tree** — The full graph of all packages — direct and transitive — that are resolved and installed for your project. The audit must cover the full tree, not just declared dependencies.

- **Lockfile** — A file generated by your package manager that records the exact resolved version and integrity hash of every package in the dependency tree. The audit tool reads this to know what versions you actually have.

- **Resolved version** — The specific version of a package that the package manager selected and installed, as recorded in the lockfile. This is what the audit checks against advisory ranges.

- **osv-scanner** — An open-source, cross-ecosystem vulnerability scanner from Google that queries the OSV database. Can scan lockfiles from multiple package managers in one run.

- **Dependabot** — GitHub's automated dependency update service. Reads your manifest and lockfile, detects advisories, and opens pull requests proposing version bumps.

- **Renovate** — An open-source automated dependency update tool with more configuration surface than Dependabot. Can be self-hosted or used as a cloud service.

- **CI/CD pipeline** — Automated infrastructure that runs builds, tests, and checks on code changes. Audit tools should run here so every change is checked against current advisories.

---

## Going deeper

**Read:**
- The GitHub Advisory Database (ghsa.github.com) — browse advisories by ecosystem to develop intuition for what real disclosures look like.
- The OSV schema documentation (osv.dev/docs) — understanding the data model helps you read advisory output from any tool, since they all converge on the same fields.
- CVSS v3.1 specification — the "Base Metrics" section alone is enough to understand why the same score can mean very different things in different deployment contexts.
- The "exploitability" subscores in CVSS: Attack Vector, Attack Complexity, Privileges Required, User Interaction. These four fields are the reachability signal baked into the score — read them to calibrate whether the worst case applies to your deployment.

**Practice:**
- Run `npm audit`, `pip-audit`, or `osv-scanner` against a real project you own (or any popular open-source project you can clone). Generate the full finding list. Fill in the triage table for the top five findings. For each one, look up the full advisory and write a one-sentence reachability assessment.
- Find a finding that is marked High or Critical severity but is a dev-only or transitive-only dependency. Write the full deprioritization rationale as if you were defending it to a security team. This is harder than it sounds — the rigor of having to explain it is the exercise.

**Bridge to Rung 4 — Pinning and Controlled Updates:**
This lesson focused on responding to known vulnerabilities at a point in time. Rung 4 addresses the systemic question: how do you own the process of when and how dependencies change? An audit finds what is currently bad; pinning and controlled updates determine how quickly you can act on it and how confident you can be that a bump is safe. The same triage judgment you practiced here feeds directly into the update policy decisions you will make in the next rung — particularly the tension between staying current (which reduces advisory exposure) and controlling change (which reduces regression risk). The eager-vs-lazy update spectrum, with tests gating merges, is the structural answer to the snapshot problem you encountered at the end of this lesson.
