# L03 — Your Dependencies Are Your Attack Surface

## Intuition

You wrote maybe 5% of the code that runs in production. The other 95% came from strangers on the internet — `express`, `lodash`, `requests`, `log4j`, whatever your package manager pulled down last Tuesday. Nobody on your team reviewed that code line by line. Nobody on your team even knows most of it exists, because your direct dependencies pull in *their* dependencies, which pull in more dependencies, four or five layers deep, until a single `npm install` drags in 900 packages to run a to-do list app.

That 95% is not "someone else's problem." It runs with the same permissions as your code, reads the same environment variables, touches the same database, and ships in the same container. When Log4Shell hit in December 2021, it didn't matter that your team never wrote a single vulnerable line — if `log4j-core` was sitting four levels deep in some other library's dependency tree, you were exposed, and you probably didn't know it was there.

L01 taught you what a vulnerability looks like in code you can see. L02 taught you how a scanner reads code you wrote. This lesson is about the code you *didn't* write and mostly can't see: the dependency tree. The skill here is twofold — first, know exactly what's in your tree (that's the SBOM), and second, know which of those things are dangerous enough to act on right now versus next sprint versus never (that's SCA triage). Most teams are blind on the first and undisciplined on the second. Fix both and you've closed the biggest, least-glamorous hole in most security programs.

## What's actually happening

**Static analysis (SAST, from L02) looks at code you own.** Dependency scanning — usually called **Software Composition Analysis (SCA)** — looks at code you *use*. Instead of asking "is this code written safely," it asks a much cheaper question: "what packages, at what exact versions, are in this build, and does any known-vulnerability database have a record for that exact package-version pair?"

That's it. SCA tools almost never analyze the dependency's source code themselves. They build an inventory (a list of package names and versions, walked recursively through the whole dependency graph) and match it against vulnerability feeds — the National Vulnerability Database (NVD), GitHub Security Advisories (GHSA), the Open Source Vulnerability database (OSV), and vendor-specific feeds. If `lodash@4.17.15` is in your tree and there's a published CVE against `lodash < 4.17.19`, you get a finding. No taint tracking, no control-flow analysis — just inventory plus lookup.

Three things make this harder than it sounds:

**1. Transitive dependency risk.** You installed `express`. You did not install `qs`, `body-parser`, `send`, `finalhandler`, `path-to-regexp`, or the other ~60 packages `express` pulls in on your behalf. Those are transitive (or "indirect") dependencies — dependencies of your dependencies. Studies of npm and PyPI ecosystems consistently find that transitive dependencies make up 70-90% of a typical project's total dependency count, and the overwhelming majority of vulnerability findings come from packages the engineering team never directly chose, never read the README for, and doesn't know they depend on. A CVE in `path-to-regexp` (which really happened — CVE-2024-45296, a ReDoS) affects every app using a version of `express` that pulled in the vulnerable range, whether or not anyone on the team has ever typed the string "path-to-regexp."

Depth matters for two opposite reasons. A vulnerable *direct* dependency is usually easy to fix — bump the version in `package.json`. A vulnerable *transitive* dependency might not have a fix available at your level at all — you may need to wait for the intermediate package to bump its own pin, or force an override/resolution, which can break things the intermediate package assumed about the version it shipped with.

**2. SBOM — Software Bill of Materials.** An SBOM is the artifact that makes the above tractable: a structured, machine-readable inventory of every component in a piece of software — name, version, supplier, license, and a unique identifier (a package URL / `purl`, and ideally cryptographic hashes) — usually expressed in one of two standard formats, **CycloneDX** or **SPDX**. Think of it as an ingredients label for software. You generate it once per build (ideally as part of CI, not as a one-off manual exercise), and it becomes the input to everything downstream: vulnerability matching today, license-compliance checks, and — critically — the ability to answer "are we affected?" in under an hour the next time a Log4Shell-scale event happens, instead of days of manually grepping lockfiles across forty repos. This became a formal expectation, not just a good idea, after US Executive Order 14028 (2021) pushed federal software vendors toward SBOM requirements, and it has since become standard practice well beyond government contracts.

**3. The CVE is necessary but not sufficient.** A CVE record plus a CVSS score (L02 introduced this) tells you a vulnerability *exists* somewhere in that package's code. It does not tell you whether *your* application actually calls the vulnerable function, with attacker-controlled input, in a reachable code path. This is the single biggest source of SCA noise: a "Critical" CVE in a package you use only for a build-time script that never runs in production is not a critical risk to you, no matter what the scanner's severity column says. Reachability analysis (some modern SCA tools attempt this — Socket, Snyk's "reachable vulnerabilities," Semgrep Supply Chain) tries to bridge SAST-style code analysis with SCA-style inventory matching, but most SCA tooling still can't tell you this automatically, so a human has to reason about it. That reasoning is the core of this lesson's artifact.

## The workflow

A dependency-scanning workflow, end to end, looks like this:

1. **Resolve the exact dependency tree.** Not `package.json` (your intent) — the lockfile (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `requirements.txt` with pinned hashes, `Gemfile.lock`, `go.sum`). The lockfile is ground truth for what actually gets installed. If your project doesn't commit a lockfile, stop and fix that first — you can't scan what you can't pin.
2. **Generate the SBOM** from the resolved tree. This should be an automated CI step, triggered on every build or at minimum every release, not a quarterly manual chore. Store it alongside the build artifact it describes.
3. **Feed the SBOM (or the lockfile directly) into a vulnerability scanner.** The scanner matches each `purl@version` against CVE/GHSA/OSV feeds and returns findings with CVSS scores, affected version ranges, and (where available) fixed versions.
4. **Triage each finding.** For every flagged package: is it a direct or transitive dependency? Is the vulnerable code path actually reachable from your application (is it a runtime dependency, a dev/build-only dependency, or dead code you never call)? Is there a non-breaking upgrade path? What's the CVSS/exploitability, and is there a known exploit in the wild (check CISA's Known Exploited Vulnerabilities catalog, not just the CVSS score)?
5. **Decide and record**: patch now, schedule for a specific sprint, or formally accept the risk with an expiry date and an owner. Never leave a finding "open" with no decision attached — that's how backlogs of 4,000 "Critical" findings happen and everyone starts ignoring the dashboard (more on this in L09).
6. **Re-scan continuously.** New CVEs get published against packages you already shipped with all the time — this is not a one-time gate, it's an ongoing feed. A package that was clean at merge time can become vulnerable a month later with zero code changes on your end.

## Produce the artifact

You're going to generate a real SBOM for a real project, run a vulnerability scan against it, and produce a triage decision matrix. Use any small-to-medium repo you have handy — a Node service works well for this walkthrough because the ecosystem's tooling is mature and the tree is usually deep enough to have interesting transitive findings.

**Step 1 — Generate the SBOM.**

For a Node project:

```bash
npx @cyclonedx/cyclonedx-npm --output-file sbom.json
```

Or, ecosystem-agnostic (works on nearly any project type by reading the filesystem directly), using Anchore's Syft:

```bash
syft dir:. -o cyclonedx-json > sbom.json
```

Open the result and skim it. You'll see something like this per component:

```json
{
  "type": "library",
  "bom-ref": "pkg:npm/qs@6.5.2",
  "name": "qs",
  "version": "6.5.2",
  "purl": "pkg:npm/qs@6.5.2",
  "licenses": [{ "license": { "id": "BSD-3-Clause" } }]
}
```

Note the `purl` — that's the canonical identifier scanners key off. Also note: this SBOM has zero mention of vulnerabilities. That's correct — an SBOM is an *inventory*, not a *report*. It's the ingredients label. The vulnerability data comes next, from a separate lookup against a live feed, because CVEs get published continuously and you don't want stale vulnerability data baked into a document you might not regenerate for months.

**Step 2 — Scan the SBOM against vulnerability feeds.**

```bash
grype sbom:./sbom.json
```

or, for a lockfile-based scan without a separate SBOM step:

```bash
osv-scanner --lockfile=package-lock.json
```

Real (representative) output looks like:

```
NAME     INSTALLED  FIXED-IN   TYPE  VULNERABILITY        SEVERITY
qs       6.5.2      6.5.3      npm   GHSA-hxrf-63v2-8p8j   High
lodash   4.17.15    4.17.21    npm   CVE-2020-8203         High
minimist 1.2.0      1.2.6      npm   CVE-2021-44906        Critical
axios    0.21.1     0.21.4     npm   CVE-2021-3749         Medium
```

**Step 3 — Build the upgrade decision matrix.**

This is the actual deliverable — not the raw scanner output (which is noise until a human reasons about it), but a triage table. For each flagged package, work through: depth (direct/transitive), reachability (is the vulnerable function on a path your app actually executes with untrusted input), fix availability, and blast radius if exploited. Then assign one of three decisions.

| Package | Depth | CVSS / Severity | Reachable? | Fix available? | Decision | Rationale |
|---|---|---|---|---|---|---|
| `minimist@1.2.0` | Transitive (via `mkdirp`) | 9.8 Critical (CVE-2021-44906, prototype pollution) | Yes — used in our CLI's argument parsing, attacker-influenced input on self-hosted admin tool | Yes, 1.2.6, non-breaking | **Patch now** | Direct exploit path, trivial fix, no reason to wait |
| `lodash@4.17.15` | Direct | 7.4 High (CVE-2020-8203, prototype pollution in `zipObjectDeep`) | No — we only use `lodash.debounce` and `lodash.get`, never `zipObjectDeep`, confirmed via `grep` across the repo | Yes, 4.17.21 | **Schedule** | Not reachable today, but a future contributor could call the vulnerable function without knowing; low cost to fix, bundle into next dependency-bump sprint |
| `qs@6.5.2` | Transitive (via `body-parser`) | 7.5 High (GHSA-hxrf-63v2-8p8j, DoS via crafted query string) | Yes — this is a public-facing HTTP API that parses query strings from unauthenticated requests | Yes, but requires bumping `body-parser` past a version that changes error-handling behavior we depend on | **Schedule** | Reachable and real risk, but the fix needs a regression pass on our error middleware — ticket it for next sprint, not a hotfix |
| `axios@0.21.1` | Direct | 5.9 Medium (CVE-2021-3749, ReDoS in `trim` utility) | Only triggerable with attacker-controlled `Content-Type` header on an internal service with no external ingress | No breaking-free fix path yet without a major version bump that changes our retry-interceptor API | **Accept risk (90 days)** | Low exploitability given network exposure, real fix requires a larger refactor; owner: platform team, revisit by next quarter's dependency sweep |

Decision definitions, so the matrix isn't arbitrary:

- **Patch now** — reachable vulnerable code, meaningful severity, and a non-breaking fix exists. No reason not to ship it this week. This is a same-sprint, often same-day, change.
- **Schedule** — real risk, but either the fix requires a compatibility pass, or reachability is plausible-but-not-confirmed and needs a code-owner to verify. Goes on the backlog with a target sprint and a named owner, not an open-ended "someday."
- **Accept risk** — genuinely low exploitability *for this specific deployment context* (not "the CVSS score didn't scare me"), and/or no viable fix exists yet. Requires: a written rationale, a named owner, and an expiry date that forces re-review. An "accepted risk" with no expiry date is just a finding nobody looked at twice — see L09 on why that's exactly how triage backlogs rot.

Save all three artifacts together — `sbom.json`, the raw scanner output, and the decision matrix — as your deliverable for this lesson. In a real pipeline, the SBOM and scan run automatically in CI (L08 covers exactly where); the decision matrix is the human judgment layer that no tool produces for you.

## Pitfalls

**Treating CVSS score as the whole triage decision.** A 9.8-Critical CVE in a dev-only dependency that never ships to production is not a 9.8 risk to you. A 5.5-Medium in a directly-reachable auth code path might be your worst finding of the quarter. CVSS measures the vulnerability in isolation, not your exposure to it — that's what the reachability and blast-radius columns in the matrix are for.

**Scanning `package.json` instead of the lockfile.** `package.json` expresses your *intent* ("I want lodash ^4.17.0"); the lockfile expresses what's actually *installed*. Scan the lockfile, or you'll miss the real, resolved transitive tree entirely — and semver ranges mean two developers on the same `package.json` can have genuinely different installed trees.

**No SBOM until the incident already happened.** The value of an SBOM is that it lets you answer "are we affected?" in minutes on the day a new zero-day drops (Log4Shell being the textbook case), not that it looks good in an audit folder. If you only generate one after someone asks for it, you've missed the entire point — by the time you're generating it under pressure, you're also under pressure to answer the CVE question, and you'll do both badly.

**Ignoring license data in the SBOM.** SCA tooling usually surfaces license info for free alongside vulnerability data. A `GPL-3.0` or `AGPL-3.0` dependency that snuck into a proprietary codebase is a legal-risk finding, not a security one, but it comes out of the exact same scan — don't throw it away because it's not a CVE.

**Pinning to "latest" as the fix for everything.** Blindly running `npm audit fix --force` or bumping every flagged package to its newest major version can silently break your app (a major version bump routinely changes APIs) or, worse, introduce a *newer*, less-vetted version with its own undiscovered issues. Read the fixed-version's changelog, or at minimum run your test suite (see `testing-in-ci` and `testing-strategy` in the corpus) before merging an auto-generated dependency PR.

**Dependency confusion and typosquatting — a different attack, same surface.** Not every dependency risk is "known-CVE in a legitimate package." Attackers publish malicious packages with names close to popular ones (`lodash` vs `lodahs`), or exploit misconfigured private-registry fallback so a request for an internal package name resolves to a public, attacker-controlled package of the same name. SCA vulnerability scanning won't catch this — it only checks packages that are already known-vulnerable in a feed, not packages that are malicious from day one. That's a supply-chain-integrity problem (lockfile integrity hashes, scoped/private registries, and provenance attestation) sitting one layer below what this lesson covers.

**Treating a "0 findings" scan as "0 risk."** Vulnerability feeds only contain vulnerabilities that have been *found and disclosed*. A dependency can have an unknown, unpatched flaw sitting in it for years before a CVE ever gets assigned (Log4Shell's core flaw existed in log4j for years before disclosure). A clean SCA scan means "no *known* issues today," not "this dependency is safe." This is exactly why manual-pentest-and-red-teaming and fuzzing (L06, L07) exist as separate disciplines — they find the unknowns that inventory-and-lookup tools structurally cannot.

## Terms used

- **SCA (Software Composition Analysis)** — the practice/tooling category of inventorying third-party dependencies and matching them against known-vulnerability databases.
- **SBOM (Software Bill of Materials)** — a structured, machine-readable inventory of every component in a build (name, version, supplier, license, identifiers), typically in CycloneDX or SPDX format.
- **Transitive dependency** — a dependency of a dependency; something pulled into your tree indirectly, without your team choosing it or usually even knowing about it.
- **purl (Package URL)** — a standardized identifier format (`pkg:npm/qs@6.5.2`) used to unambiguously refer to a specific package and version across ecosystems and tools.
- **Lockfile** — the file (`package-lock.json`, `yarn.lock`, `go.sum`, etc.) that pins the exact, resolved dependency tree actually installed, as opposed to the version ranges declared in a manifest file.
- **CVE / GHSA / OSV** — vulnerability-record identifiers and feeds: CVE (MITRE/NVD, the industry-standard identifier), GHSA (GitHub Security Advisories), OSV (Google's Open Source Vulnerabilities database, aggregating multiple ecosystem feeds).
- **Reachability analysis** — determining whether the specific vulnerable function/code path in a dependency is actually invoked by your application, as opposed to merely being present in the installed tree.
- **Dependency confusion** — a supply-chain attack where an attacker publishes a malicious package under a name that resolves ahead of (or in place of) an intended internal/private package.
- **Accepted risk (risk acceptance)** — a formal, time-boxed, owned decision to knowingly leave a known finding unfixed, as opposed to silently ignoring it.

## Going deeper

- Sibling lessons: [L02 — Reading a SAST Report Like an Engineer](./L02-reading-a-sast-report.md) for how CVSS/CWE findings are structured before this lesson applies them to third-party code; [L04 — Secrets Don't Belong in Git History](./L04-secrets-dont-belong-in-git-history.md) for the sibling supply-chain risk of leaked credentials rather than vulnerable code; [L08 — Wiring It Into the Pipeline](./L08-wiring-into-the-pipeline.md) for where SBOM generation and SCA scanning actually sit in CI (blocking vs advisory); [L09 — Triage at Scale](./L09-triage-at-scale-signal-noise-slas.md) for what happens when the decision matrix from this lesson needs to run across hundreds of repos instead of one; [L10 — The Architect](./L10-architect-org-wide-security-program.md) for how SCA tool choice and SBOM policy fit into an org-wide program.
- Existing corpus: `owasp-top-10` (vulnerable/outdated components is its own numbered category, A06:2021); `threat-modeling` (for reasoning about blast radius and reachability systematically rather than ad hoc); `secrets-management` (adjacent supply-chain concern); `cicd-pipelines` and `github-actions` (where SBOM/SCA steps get automated); `testing-in-ci` and `testing-strategy` (for why you run your test suite before merging an auto-generated dependency-bump PR); `risk-management` (the framework behind formal risk acceptance with an owner and expiry).
- External: the CycloneDX and SPDX specifications (the two competing-but-converging SBOM standards); the OSV.dev schema and API; CISA's Known Exploited Vulnerabilities (KEV) catalog for prioritizing beyond raw CVSS; the original Log4Shell (CVE-2021-44228) writeups as the canonical case study for why transitive-dependency visibility matters at organizational scale.
