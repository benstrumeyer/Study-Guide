# L05 — Your Dependencies Are Part of Your Codebase

## Intuition

You review every line of code your team writes. You do not review every line of code your team *imports* — and that import graph is almost certainly 10-100x bigger than your own codebase. A typical mid-size Node service has maybe 30,000 lines of first-party code and 300,000+ lines of `node_modules`. Nobody on your team wrote that code, nobody on your team read that code, and yet it runs with the same privileges as the code you did write: same filesystem access, same network egress, same environment variables, same production database credentials in scope.

The mental model shift this lesson asks for is one sentence: **a `package.json` diff is a code diff.** Someone bumping `lodash` from `4.17.15` to `4.17.21`, or adding `left-pad` as a new transitive dependency, has changed what code runs in production exactly as much as someone editing `checkout.ts`. If your PR process gates the checkout.ts change on tests and review, and lets the lockfile change sail through with an approving emoji, you have built a security process with a hole in it shaped exactly like `npm install`.

The famous failure mode here isn't exotic — it's `event-stream` (2018): a popular npm package's maintainer handed off ownership to a stranger who added a dependency that stole Bitcoin wallet keys from downstream apps, and it sat in production for months before anyone noticed, because nobody treats a `package-lock.json` diff as something worth reading. Or `xz-utils` (2024): a multi-year social-engineering campaign to become a trusted co-maintainer, culminating in a backdoor hidden in build scripts that almost shipped in major Linux distros. Or the plain, boring, constant drumbeat: a CVE gets published against a transitive dependency three levels deep that half your services pull in without anyone choosing to.

The fix isn't "run `npm audit` once a quarter." It's: make dependency changes visible at the same moment and in the same tool as code changes, and make the scanner block the merge the same way a failing test blocks the merge.

## What's actually happening

Three separate risks get lumped under "dependency security," and conflating them is why teams either over-block (and get bypassed) or under-block (and get owned):

**1. Known vulnerabilities (CVEs) in code you already depend on.** A library you pinned two years ago gets a CVE disclosed today. Nothing in your code changed; the risk landscape did. This is what tools like `npm audit`, `pip-audit`, Dependabot, Snyk, and Trivy primarily catch — they diff your dependency tree against a vulnerability database (the OSV database, GitHub Advisory Database, NVD).

**2. Newly introduced risk at PR time.** Someone adds a new dependency, or bumps an existing one, in this PR. This is a *change event*, and change events are exactly what code review exists to gate. This is the part most teams skip — they have a nightly Dependabot scan of `main`, but nothing stops a vulnerable package from merging *today* and getting caught *next Tuesday*.

**3. Supply-chain compromise — not a bug in the package, but malice injected into the package itself.** Typosquatting (`reqeusts` instead of `requests`), a maintainer account takeover, a malicious install script (`postinstall` hooks are a favorite vector), or a poisoned build pipeline upstream (this is what `xz-utils` was). CVE scanners are mostly useless here because there's no CVE yet — the badness is brand new and nobody's filed a report. This category needs different controls: lockfile integrity, provenance/attestation checks, and — bluntly — not auto-updating to whatever the latest tag says the moment it's published.

Version pinning discipline sits underneath all three. "Pinning" isn't one thing:

| Pin style | Example | What it protects against | What it costs |
|---|---|---|---|
| Unpinned / caret range | `"lodash": "^4.17.0"` | Nothing at install time — you get whatever's newest that satisfies the range, silently, on every fresh `npm install` | You can pull in a compromised patch release the day it's published, with zero PR |
| Pinned in manifest | `"lodash": "4.17.21"` | Silent manifest-driven drift | Lockfile can still resolve transitive deps differently between installs unless committed |
| Lockfile committed (`package-lock.json`, `poetry.lock`, `Cargo.lock`) | exact resolved tree, hashes included | Drift on `npm install` — same tree every time, every machine | Someone has to actually update it deliberately, and PR reviewers have to look at the diff |
| Hash-pinned / integrity-checked | lockfile includes `integrity` (sri) hashes per package | Tampering with an already-published version, CDN mirror substitution | Standard in npm/yarn/pnpm lockfiles by default now — mostly "make sure you didn't disable it" |

The practical rule: **lockfiles are not optional, and lockfile diffs get reviewed like code diffs.** A PR that bumps `package.json` but the lockfile shows six *unrelated* packages also changed transitive versions is a PR where the reviewer's job is to ask "why did that move," not rubber-stamp it.

**Worked example — triaging one real CVE.** Say the scanner flags `CVE-2023-45857`, a HIGH-severity issue in `axios` that leaks the `XSRF-TOKEN` cookie to third-party hosts when following redirects. Here's the actual decision sequence a reviewer runs, not just a severity-lookup:

1. **Is it reachable?** Do we use `axios` to make cross-origin requests with cookies attached, or is it strictly server-to-server with no cookie jar involved? If the vulnerable code path — redirect-following with credentials — is never exercised by how we call the library, the *severity score* is HIGH but our *exposure* is near zero. Some SCA tools (Snyk, Semgrep's Supply Chain, GitHub's Dependabot with call-graph analysis) do this reachability check automatically; most don't, and a human has to reason about it.
2. **Is a fix available?** Yes — `axios@1.6.0` patches it. That collapses the decision: fix exists, plausible exposure, directly-declared dependency → **block, bump the version.**
3. **What if no fix existed yet?** Then it drops to the "no fix available, directly used" row of the policy table — still blocks, but the remediation isn't "upgrade," it's "patch around it" (strip the cookie manually, pin `maxRedirects: 0`, or swap libraries) with a documented mitigation attached to the PR, not a silent exception.
4. **Is this transitive?** If `axios` isn't in our `package.json` at all but is three levels deep under some other SDK, the fix might not be a one-line bump — it might require waiting on the parent package to update, which is exactly the "block on something you can't fix yourself" trap the policy table calls out. That's when it degrades to warn-with-ticket-and-SLA instead of a hard block, so the team isn't stuck unable to ship anything until an upstream maintainer responds.

```mermaid
flowchart TD
    A["CVE-2023-45857 flagged<br/>HIGH severity in axios"] --> B{"Is the vulnerable<br/>path reachable?"}
    B -->|"No — server-to-server,<br/>no cookie jar"| C["Exposure near zero,<br/>demote from urgent"]
    B -->|"Yes — cross-origin<br/>with cookies"| D{"Is a fix available?"}
    D -->|"Yes, axios@1.6.0"| E["Block merge,<br/>bump the version"]
    D -->|No| F{"Directly declared<br/>or transitive?"}
    F -->|Direct| G["Block, document a<br/>manual mitigation"]
    F -->|"Transitive, 3+ levels"| H["Warn with ticket and SLA,<br/>not a hard block"]
```
*Severity alone is a starting point — reachability and fix-availability decide whether it's a block, a mitigation, or a tracked warning.*

This is the muscle the policy table is trying to build into a reflex: severity alone is a starting point, not a verdict. Reachability and fix-availability are what actually separate "fix this today" from "track this and move on."

## The workflow

Here's the loop that makes dependency review a PR-time habit instead of a quarterly fire drill.

**Step 1 — SCA runs on every PR, not on a schedule.**
Software Composition Analysis (SCA) is the umbrella term for "scan my dependency tree for known-vulnerable packages." The tool matters less than the trigger: it has to run as a required CI check on every pull request that touches a manifest or lockfile, exactly like your unit test suite. A nightly cron job on `main` tells you about a problem after it's already in production for a day; a PR check tells you before it merges.

```yaml
# .github/workflows/sca.yml
name: Dependency Security Scan
on:
  pull_request:
    paths:
      - "package.json"
      - "package-lock.json"
      - "requirements.txt"
      - "poetry.lock"

jobs:
  sca:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run SCA scan
        uses: aquasecurity/trivy-action@0.24.0
        with:
          scan-type: "fs"
          scan-ref: "."
          severity: "CRITICAL,HIGH"
          exit-code: "1"          # non-zero exit fails the check
          ignore-unfixed: true    # don't block on CVEs with no available fix
```

The `paths:` filter matters — you don't want this eating CI minutes on every doc typo, but you *do* want it running on literally every manifest/lockfile touch, not "the ones someone remembered to flag."

Which tool to run is a real decision, not a coin flip — they trade off differently on cost, reachability analysis, and how many ecosystems they cover in one config:

| Tool | Cost | Reachability-aware? | Notes |
|---|---|---|---|
| `npm audit` / `pip-audit` | Free, built into the package manager | No | Zero setup, but no CI-native gating, no cross-ecosystem view, and noisy on transitive deps you can't act on quickly |
| Trivy (Aqua Security) | Free, open source | No | Fast, covers filesystem + containers + IaC in one tool; good default choice for a first gate on any repo |
| GitHub Dependabot alerts | Free on GitHub | Partial (call-graph for some ecosystems) | Already running if you're on GitHub — the win is turning the existing alert into a *required check*, not standing up something new |
| Snyk | Paid (free tier limited) | Yes, strong reachability + license scanning | Worth it once false-positive volume from severity-only scanning starts eroding trust in the gate |
| OWASP Dependency-Check | Free, open source | No | Mature, Java-ecosystem-strong, slower and chattier than Trivy for JS/Python |

For a first rollout on one repo, Trivy or the already-running Dependabot alert (promoted to a required check) gets you 90% of the value with the least new infrastructure. Reachability-aware tooling is a step-two investment once the block-vs-warn policy exists and the team is fighting false positives, not a prerequisite for starting.

**Step 2 — decide, in writing, what blocks and what warns.**
This is the policy artifact, and it has to exist *before* the first false-positive fight happens in a PR thread, because that's a terrible time to be improvising security policy under social pressure from someone who wants to ship. A workable starting point:

| Condition | Action | Rationale |
|---|---|---|
| New CRITICAL or HIGH severity CVE, fix available | **Block merge** | A fix exists; there's no reason to ship the vulnerable version |
| New CRITICAL/HIGH, no fix available, package is directly used (not transitive) | **Block merge**, require documented mitigation or alternate package | You control this dependency choice directly |
| New CRITICAL/HIGH, no fix available, deeply transitive (3+ levels deep), no reachable code path | **Warn**, ticket filed with SLA | Blocking here often means blocking on something you can't fix yourself; track it, don't let it hide |
| MEDIUM/LOW severity | **Warn only**, surfaced in PR comment | Volume would drown signal if these blocked; still worth a human glance |
| New dependency added (any severity) | **Require reviewer sign-off comment**, not auto-block | A human should look at *why* this package was chosen, license, maintenance status — SCA tools don't judge judgment |
| Lockfile changed but manifest didn't (transitive drift) | **Flag for review**, don't auto-block | Usually benign, but silent transitive upgrades are exactly how supply-chain attacks slip in |

The exception process has to be as concrete as the block rule: who can approve an override, where the approval is recorded (a labeled PR comment, not a Slack DM that evaporates), and a re-review date so "temporary exception" doesn't quietly become permanent. A common pattern:

```
# .snyk or .trivyignore style suppression file — checked into the repo, not a UI toggle
CVE-2024-XXXXX:
  reason: "No fix available; package is dev-only, not shipped to prod bundle"
  approved-by: "jsmith (security-champion)"
  expires: "2026-09-01"
```

If your suppression mechanism is a checkbox in a SaaS dashboard that nobody else on the team can see, you don't have an exception process — you have an unaccountable bypass. Put it in the repo.

Exceptions also need a governance rhythm, not just a file format. A lightweight version that scales down to a single team: the security champion (see L11) pulls every `.trivyignore` / `.snyk` entry across the org's repos once a month, checks expiry dates, and either closes the ones with a fix now available or re-approves with a fresh expiry and a note on why it's still open. Skipping this turns "temporary, 90-day exception" into permanent unreviewed risk — the file sits there quietly outliving everyone who remembers why it was added.

**Step 3 — pin, and review the diff of the pin.**
Lockfiles get committed. PR reviewers are expected to actually open the lockfile diff on dependency-bump PRs — most review tools collapse large generated diffs by default, so this has to be a stated review expectation, not an assumption. Bot-authored bump PRs (Dependabot, Renovate) still go through the same SCA gate and the same human glance before merge; "the bot did it" is not an exemption.

**Step 4 — separate "update available" noise from "action required" signal.**
Dependabot alone, left unconfigured, will open forty PRs a week for patch bumps nobody asked for. Group them (Renovate and Dependabot both support scheduling/grouping config), and reserve the *urgent, individual, block-worthy* treatment for things that actually clear the severity bar above. Otherwise the team learns to ignore the bot, and ignoring the bot is how the one PR that mattered gets merged unread.

**Step 5 — cover every manifest in the repo, not just the one you thought of first.** Monorepos and polyglot services routinely have more than one dependency manifest: a root `package.json` for tooling, a `frontend/package.json`, a `backend/requirements.txt`, maybe a `Dockerfile` pulling OS packages via `apt-get`. A gate wired to watch `package.json` at the repo root silently ignores a `requirements.txt` two directories over. Walk the actual repo tree before writing the `paths:` filter — don't assume there's one manifest because there's one primary language.

**Step 6 — treat install-time scripts as their own risk, separate from CVEs.** This is the category-3 control the workflow above hasn't touched yet: SCA scanning tells you about known-bad *versions*, but it says nothing about a package that runs arbitrary code the moment `npm install` executes, via `preinstall`/`postinstall` hooks — the exact mechanism the `event-stream` compromise and multiple typosquat campaigns used. Where feasible, run CI installs with scripts disabled (`npm install --ignore-scripts`) and maintain an explicit allowlist of the handful of packages (native-module builders like `node-gyp`-based packages, mostly) that legitimately need a build step, re-enabling scripts only for those. This doesn't replace SCA — it closes a gap SCA structurally can't see, because there's no CVE for "this package's install script phoned home," at least not until someone's already been hit and reported it.

## Produce the artifact

The artifact for this lesson is two things: a working PR-time SCA gate on one real repo, and a written block-vs-warn policy. Do it in this order.

**1. Wire the scanner into CI as a required check.**

Using GitHub Actions + Trivy (works for npm, pip, and most ecosystems without extra config) as shown in the workflow above. Commit `.github/workflows/sca.yml`. Then, in the repo's branch protection settings, mark the `sca` job as a **required status check** — not just "runs," but "must pass to merge." This is the step people skip: a scan that runs but doesn't gate the merge button is a suggestion, not a control.

**2. Prove it blocks, on a throwaway branch.**

```bash
git checkout -b test/deliberate-vulnerable-dep
npm install lodash@4.17.15   # a version with a known prototype-pollution CVE
git add package.json package-lock.json
git commit -m "test: deliberately introduce vulnerable dependency for SCA gate verification"
git push -u origin test/deliberate-vulnerable-dep
gh pr create --title "TEST: verify SCA gate blocks vulnerable dependency" \
  --body "Deliberately introducing a CVE-flagged lodash version to confirm the SCA check fails the PR. Do not merge — close after screenshot."
```

Watch the check run and fail. Capture it — a screenshot of the red X on the required check, plus the scanner's own output naming the CVE, severity, and fixed version. That artifact (screenshot + log) is your proof the gate is real, not aspirational. Close the PR without merging; delete the branch.

```bash
gh pr close --delete-branch
```

**3. Write the block-vs-warn policy as a checked-in doc.**

```markdown
# Dependency Vulnerability Policy — <repo name>

## Scope
Applies to every PR that modifies package.json, package-lock.json,
requirements.txt, or poetry.lock. Enforced by the `sca` required
check in CI (.github/workflows/sca.yml).

## Block merge
- New CRITICAL or HIGH severity CVE with an available fix.
- New CRITICAL or HIGH severity CVE in a directly-declared
  (non-transitive) dependency, regardless of fix availability.

## Warn only (does not block, posts PR comment)
- MEDIUM or LOW severity CVEs.
- CRITICAL/HIGH in a transitive dependency 3+ levels deep with no
  fix available and no reachable code path from our usage.

## New dependency additions
Any new package requires a one-line reviewer comment on the PR
covering: why this package, license, and last-publish date /
maintenance signal. Not auto-blocked, but not silently approved.

## Exceptions
Recorded in .trivyignore in-repo, never in a dashboard-only
suppression. Each entry requires: reason, approved-by (a named
security champion, see L11), and an expiry date <= 90 days out.
Expired exceptions re-trigger the block on the next scan.

## Owner
<security champion / team>, reviewed quarterly.
```

That's the full artifact: a real, merge-blocking CI check on a real repo; a captured failure demonstrating it actually blocks; and a written, checked-in policy stating what's a hard stop versus a comment.

## Pitfalls

**Alert fatigue from unscoped severity thresholds.** Blocking on every LOW-severity finding trains the team to click through the gate without reading it — and once that habit forms, they click through the CRITICAL ones too. Tune the threshold to CRITICAL/HIGH-with-fix-available for blocking; everything else is signal, not a wall.

**Scanning `main` only, not PRs.** A nightly scan tells you what's already wrong. It's not worthless — it catches CVEs disclosed *after* a package was already merged clean — but it cannot be your only control, because it always finds out after the fact.

**"The bot merged its own PR."** Auto-merge configured for Dependabot/Renovate bump PRs, with the SCA check bypassed or not actually wired as required. Verify the required-check config applies to bot-authored PRs the same as human ones — GitHub Actions branch protection sometimes has separate settings for this that people forget to enable.

**Confusing "no CVE found" with "safe."** A brand-new malicious package, or a compromised release published an hour ago, will not have a CVE yet — CVE assignment lags disclosure by days to weeks. SCA tooling is necessary but not sufficient for the supply-chain-attack category (see L05's category 3 above); pair it with lockfile-diff review and, for high-risk repos, provenance verification (see Going Deeper).

**Pinning everything and never updating.** The overcorrection: freeze all versions forever to avoid "unreviewed change," and now you're running a two-year-old vulnerable version deliberately because updating feels risky. Pinning is about *controlling when* the change happens and *reviewing it when it does* — not preventing it from ever happening. Stale pins are their own vulnerability class.

**Treating "warn" as "ignored."** If MEDIUM-severity findings post a PR comment that nobody reads and nothing tracks, "warn" is theater. Warn-tier findings still need a destination — a dashboard, a weekly triage, a ticket — or the tier is doing nothing but generating noise nobody's accountable for.

**Dev dependencies waved through.** "It's just a build tool, it doesn't ship to prod" is true right up until the build tool's `postinstall` script runs in CI with access to your deploy secrets. `eslint-scope` (2018) and multiple npm postinstall-script attacks specifically targeted dev/build tooling because teams reflexively treat it as lower-risk. Scope your SCA policy to include devDependencies, at least for the supply-chain-compromise category.

**License risk gets bundled in and then ignored.** Some SCA tools also flag license violations (GPL-in-a-closed-source-product, etc.). That's a real but *different* risk from CVEs — don't let a license flag block a security-critical CVE fix, and don't let CVE fatigue bury a legal problem. Keep the two categories visibly separate in whatever policy doc and dashboard you use.

**One manifest covered, three others silently uncovered.** The classic monorepo gap from Step 5 of the workflow: the gate was set up against the manifest someone happened to be looking at, and a second language or a second package.json in a subdirectory never got wired in. Nobody notices until a vulnerable dependency in the *uncovered* half of the repo ships clean through a gate that looked comprehensive. Audit the actual file tree for manifests before declaring the gate "done," and re-audit whenever a new service or package is added to the repo.

## Terms used

- **SCA (Software Composition Analysis):** scanning a dependency tree against a vulnerability database to find known-CVE packages, distinct from SAST (which analyzes your own code).
- **CVE (Common Vulnerabilities and Exposures):** a unique ID for a publicly disclosed security flaw in a specific piece of software.
- **Transitive dependency:** a package your dependency depends on, which you didn't choose directly and may not even see in your top-level manifest.
- **Lockfile:** a generated file (`package-lock.json`, `poetry.lock`, `Cargo.lock`, `Gemfile.lock`) that pins the *exact* resolved version and hash of every package in the tree, so installs are reproducible.
- **Typosquatting:** publishing a malicious package under a name that's a common misspelling of a popular legitimate package.
- **Supply-chain attack:** malicious code injected into a dependency itself (via maintainer compromise, build-pipeline compromise, or a malicious contribution), as opposed to an accidental vulnerability.
- **SBOM (Software Bill of Materials):** a machine-readable manifest listing every component (and often every transitive component) in a piece of software — increasingly a compliance requirement, and a prerequisite for fast "are we affected by this CVE" answers org-wide.
- **Provenance / attestation:** cryptographic proof of where a build artifact came from and what process produced it (e.g., SLSA framework, npm's provenance attestations), aimed squarely at the "was this actually built from the source it claims to be" problem that CVE databases can't answer.
- **Policy-as-code:** encoding the block/warn policy as a config file checked into the repo (like the `.trivyignore` example above) rather than a setting buried in a dashboard, so the policy is versioned, reviewable, and diffable like everything else.

## Going deeper

- The existing **[supply-chain-security](../../supply-chain-security/_index.md)** guide covers the broader landscape this lesson only samples — SBOMs in depth, SLSA provenance levels, build-pipeline hardening, and reproducible builds. Start there for the org-wide supply-chain program; this lesson is the PR-time habit that program depends on.
- **[secrets-management](../../secrets-management/_index.md)** — a `postinstall` script from a compromised dependency is one of the most common vectors for exfiltrating secrets from CI; that guide covers the injection side of keeping secrets out of reach even when a dependency goes rogue.
- **[cicd-pipelines](../../cicd-pipelines/_index.md)** — for the mechanics of wiring required status checks, branch protection, and how SCA sits alongside SAST and test gates in a single pipeline.
- Sibling **[L04 — SAST, Secrets, and the Security PR Checklist](./L04-sast-secrets-pr-checklist.md)** — the code-you-wrote counterpart to this lesson's code-you-imported focus; together they're the two halves of "what gets scanned before merge."
- Sibling **[L07 — Security Gates in CI/CD](./L07-cicd-security-gates.md)** — generalizes the block-vs-warn policy pattern built here to every gate type (SAST, DAST, SCA, secrets), including the accountable-exception process in full.
- For the specific incidents referenced above: research "event-stream npm backdoor 2018" and "xz-utils backdoor CVE-2024-3094" — both are widely written up post-mortems and worth reading end to end once, since they're the canonical case studies for why category 3 (supply-chain compromise) needs different controls than plain CVE scanning.
- OSV.dev (the Open Source Vulnerability database) and the GitHub Advisory Database are the two vulnerability sources most SCA tools draw from — worth knowing directly so you can sanity-check a scanner's findings instead of treating the tool as an oracle.
