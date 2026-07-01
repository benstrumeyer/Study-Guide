# Rung 4 — Pinning and Controlled Updates: Owning When Your Dependencies Change

> **The question isn't whether your dependencies change — it's whether YOU decide when.**

**Tier:** Novice  ·  **Lesson handle:** An automated update tool config (Dependabot or Renovate) plus a one-paragraph written update policy covering eager-vs-lazy stance, test gating, and the procedure for a security update that requires a major-version jump.

---

## Intuition

Picture the water supply to your kitchen. You need fresh water constantly — you can't survive on a static cistern forever — but you also don't want a fire hose going full blast into the sink while you're trying to work.

Dependency updates are exactly that tap.

When the tap is cranked open all the way — **eager mode** — updates flow in continuously. Tiny drips arrive every few days. Each drip is small, easy to inspect, easy to turn off if it tastes wrong. You're always close to the current version, which means you're always close to the latest security patches. The downside is that the drip never stops. Someone has to watch it.

When the tap is shut off — **lazy mode** — it's quiet. No interruptions, no PRs to review, no tests breaking on a Tuesday afternoon. Then one day the pressure builds up and you're forced to open it: a critical vulnerability forces you off your frozen version. Except now, instead of one small drip, it's a year of accumulated water pressure releasing at once. You're not updating one version; you're jumping three majors, absorbing hundreds of breaking changes, and doing it urgently because you're already exposed.

Neither extreme is the right setting. This lesson is about finding your tap position deliberately, rather than discovering it by accident.

---

## What's actually happening

### Pinning: exact vs range, manifest vs lockfile

A **manifest** — `package.json`, `requirements.txt`, `Gemfile`, `go.mod`, `Cargo.toml` — is where you declare *intent*. You say "I need `lodash` at version 4 or higher" using a **version range** like `^4.0.0` or `>=4.0.0 <5`. That range is a promise to your future self: "any version in here should work." You are not saying you want to run `4.0.0` specifically; you're saying the *minimum acceptable bar*.

An **exact pin** in the manifest locks even that declaration: `lodash==4.17.21` (Python-style) or `"lodash": "4.17.21"` (npm without a caret). No range, no wiggle room — only this exact version is acceptable.

The **lockfile** — `package-lock.json`, `yarn.lock`, `Pipfile.lock`, `Gemfile.lock`, `go.sum`, `Cargo.lock` — does something different. It records the *resolved* version and an **integrity hash** for every package in the entire **dependency tree**, including all **transitive dependencies** (the dependencies of your dependencies, and theirs, all the way down). It doesn't matter whether your manifest uses a range or an exact pin: the lockfile pins the whole tree exactly, because it records what was actually resolved the last time someone ran the install.

This distinction matters for understanding what "pinning" actually protects you from:

- **Manifest ranges** let `npm install` (without a lockfile) resolve to any compatible version. If you run on a fresh machine with no lockfile and a new patch was released overnight, you get the new patch. Sometimes that's fine. Sometimes it's a supply-chain attack.
- **The lockfile** is your real defense against drift. It means `npm ci` (or `pip install --require-hashes`, or `bundle install --frozen`) gives you exactly what was locked — hashes and all — regardless of what landed on the registry since you last committed the lockfile.

So when people say "pin your dependencies," they mostly mean: **commit and honor your lockfile**. Exact pins in the manifest are an additional layer of defense for some ecosystems, but the lockfile is doing the structural work.

The real lever, then, is not whether to pin — you're always pinned via the lockfile — but **how and when you choose to advance that pin**. That's the update problem.

### Automated updates: Dependabot and Renovate

The pre-lockfile era's answer to updates was manual: a developer would occasionally run `npm outdated`, see a list, update things, and hope. This is the lazy tap in practice, and it tends toward freezing because the work is invisible and the cost of doing it is paid entirely by whoever notices first.

The modern answer is a bot that opens **pull requests** (PRs) for you. The two dominant tools are **Dependabot** (built into GitHub) and **Renovate** (open-source, runs on GitHub/GitLab/Bitbucket/self-hosted). Both work roughly the same way:

1. On a schedule you configure, they scan your manifests and lockfile.
2. For any dependency where a newer version exists (or where a vulnerability advisory flags the current version), they open a PR updating that specific dependency in the lockfile (and optionally the manifest version range).
3. Your CI runs tests on that PR branch.
4. If tests pass and someone approves, the PR merges, your lockfile advances, and you're done.

The value isn't that the bot is smart — it isn't. The value is that **the work is now visible and actionable**. Instead of "we should update things sometime," you have a PR queue with a merge button.

**Grouping** is the knob that controls how many PRs you get. Without grouping, each dependency gets its own PR: if you have 80 dependencies and 15 have updates this week, you get 15 PRs. That's noise. Grouping lets you say "all my ESLint plugins update together" or "all patch-level updates to non-framework packages merge as one PR." The tradeoff: larger grouped PRs are harder to attribute if a test breaks, but they dramatically reduce review fatigue.

**Scheduling** controls when the PRs appear. If your tool runs continuously and you have a large dependency tree, you can come in on a Monday morning to thirty open PRs. Most teams set a schedule like "open PRs on Tuesdays" or "batch everything into one weekly digest." This is not about security — a critical vulnerability doesn't care what day it is — but about keeping the update workflow sustainable.

**Tests as the gate** is the only real quality bar the automated flow has. The bot cannot know whether `axios@1.7.4` breaks your auth token handling; your integration tests either catch it or they don't. This is why supply-chain security and test quality are inextricably linked. A codebase with no meaningful test coverage cannot safely automate updates, and the answer to that is not to disable automation — it's to write tests.

### The eager-vs-lazy spectrum

Between "update everything instantly" and "never update anything," there's a spectrum. Most teams land somewhere in the middle, but the forces pushing you toward each end are worth naming explicitly.

**Forces toward eager (frequent, small updates):**

- Each individual PR is a small diff. Small diffs are easy to review. Easy to revert.
- You're never far from the current version, so the distance to any security fix is short.
- You discover breaking changes early, on one dependency at a time, with clear attribution.
- The upgrade cost is paid incrementally rather than in a crisis.

**Forces toward lazy (infrequent, batched updates):**

- Fewer PRs means less interruption, less CI compute, less cognitive load.
- Some libraries release frequently with minor churn; not every patch is worth the context switch.
- Some teams genuinely cannot review PRs continuously and find the PR backlog more stressful than the frozen state.

**The failure mode of lazy** is not philosophical — it's operational. When you freeze your dependencies, you accumulate distance. Every month you don't update, you're one month further from the current version of every package you use. When a vulnerability forces you off your frozen versions — and it will — you're not making one change. You're making N changes, where N is everything that changed in the ecosystem since you last updated. That might mean three major versions of React, two breaking changes to your ORM, and a new version of Node that deprecated something you relied on. You're doing all of that while under pressure because your current version is actively vulnerable.

The practical recommendation for most teams: **lean eager for patch and minor updates, with grouping to reduce noise; lean careful (explicit review, no auto-merge) for major updates and for any dependency that directly handles security-sensitive concerns like auth, crypto, or HTTP.**

### Semver and its violations

**Semantic versioning** — semver — is a convention: `MAJOR.MINOR.PATCH`. A patch increment (`1.2.3 → 1.2.4`) signals a backward-compatible bug fix. A minor increment (`1.2.3 → 1.3.0`) signals new functionality that is backward-compatible. A major increment (`1.x.y → 2.0.0`) signals a breaking change.

The *promise* of semver is that you can safely accept patch and minor upgrades without reading the changelog, because by definition they can't break you.

The *reality* is that semver is aspirational. Maintainers are human. Breaking changes ship in minor releases regularly — sometimes by accident, sometimes because "breaking" is in the eye of the beholder (is changing an internal implementation detail that some users were depending on a breaking change?). Libraries in fast-moving ecosystems often have informal cultures around what constitutes a "real" break. Type definitions change. Undocumented behaviors flip. Environment requirements tighten. A package that now requires Node 20 when it previously ran on Node 16 is a breaking change even if the API signatures are identical.

This is not a reason to distrust semver entirely — it's still a useful signal and most patch updates genuinely are safe. It's a reason to treat **passing tests as the real gate**, not the version number. The version number tells you what the author intended. Your tests tell you what actually happened.

Security patches are a specific case where the version number almost never tells the whole story. A vulnerability fix might land in a patch release, but the fix itself might have been paired with a subtle API change, a stricter input validation that rejects things you were passing, or a changed default behavior. Always read the changelog for security-tagged releases.

### The frozen-codebase failure: why never-updating is itself a security risk

It's worth being explicit about this because the instinct to "just leave it alone if it's working" is natural and not entirely wrong.

Exact pinning plus a committed lockfile gives you reproducibility. That's real value. But reproducibility is not the same as safety. You can reproduce a known-vulnerable build perfectly, and that's not a feature.

When you freeze your dependencies and never update them:

- Every vulnerability disclosed in the ecosystem is a permanent exposure until you do eventually move.
- You lose the ability to accept security patches quickly. The organization that can go from "critical CVE disclosed" to "patch deployed" in hours is one that has an update workflow. The one that hasn't updated in eighteen months cannot move fast when it matters.
- Over time, you accumulate so much distance that any future update becomes a large, risky project. The perceived cost of updating goes up, which makes you less likely to update, which increases the distance further. This is a trap.

The right mental model: **dependencies are not a static resource you install once**. They're a live surface you maintain. The lockfile pins what's running today; your update workflow determines how that pin moves over time.

---

## The workflow (copy this)

This workflow assumes a JavaScript/npm project with GitHub, but the concepts map directly to any ecosystem.

**Step 1: Ensure your lockfile is committed and honored in CI.**

Before touching anything else, confirm that your CI install command uses lockfile-strict mode. For npm that's `npm ci`, not `npm install`. For pip, `pip install -r requirements.txt --require-hashes` (or a similar hash-pinned install). If CI is running a non-lockfile install today, fix that first. Everything downstream depends on it.

**Step 2: Enable an automated update tool.**

For Dependabot, create `.github/dependabot.yml` in your repo. For Renovate, create `renovate.json` at the root. Start with the minimal config that gets you weekly PRs — you'll tune it in the next steps.

A minimal Dependabot config for npm:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
      day: "tuesday"
```

A minimal Renovate config:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:recommended"],
  "schedule": ["on tuesday"],
  "labels": ["dependencies"]
}
```

**Step 3: Run it once (dry run or open PRs on a branch) to see the initial debt.**

Your first run will often produce a large batch of PRs — everything that has drifted since you last manually updated. Do not panic. Triage them by severity: security-labeled ones first, then majors, then minor/patch as a batch. This is a one-time debt payment; steady state will be much quieter.

**Step 4: Configure grouping to reduce noise.**

In Renovate, the `groupName` setting batches related packages into one PR. Common useful groups: test tooling (Jest, Vitest, testing-library), linting (ESLint and its plugins), framework (React and react-dom together), type definitions (`@types/*`). In Dependabot, use `groups` under each ecosystem entry.

Example Renovate grouping:

```json
{
  "packageRules": [
    {
      "groupName": "ESLint and plugins",
      "matchPackagePrefixes": ["eslint"],
      "matchUpdateTypes": ["minor", "patch"]
    },
    {
      "groupName": "Testing tooling",
      "matchPackageNames": ["vitest", "@vitest/coverage-v8", "testing-library"],
      "matchUpdateTypes": ["minor", "patch"]
    }
  ]
}
```

**Step 5: Gate merges on passing tests — never auto-merge without them.**

In GitHub, configure branch protection on your main branch to require status checks. The update bot's PR will block until CI passes. This is the only automated quality gate the update flow has. If your tests are weak, the gate is weak; address that in parallel.

**Step 6: Decide your auto-merge policy.**

Auto-merge — where the bot merges the PR automatically when CI passes, without human review — is appropriate for some categories and dangerous for others. A reasonable policy:

- **Patch updates for non-sensitive packages + passing CI**: auto-merge is reasonable. The diff is small, the risk is low, the test gate is the safety check.
- **Minor updates**: require human approval before merge. Minor changes can include behavior changes.
- **Major updates**: always require explicit human review and a brief changelog read.
- **Any package touching auth, crypto, HTTP clients, or secrets management**: require human review regardless of update type.
- **Security-labeled PRs**: prioritize for review — do not let these age in the backlog. Set a team SLA (e.g., reviewed within 48 hours of opening).

**Step 7: Document the policy in one paragraph and put it somewhere your team can find it.**

A policy that lives only in one engineer's head is not a policy. Write it down. The artifact for this lesson is that paragraph.

**Step 8: Handle the "security fix requires a major jump" case explicitly.**

Sometimes a vulnerability patch is only available in a major version you haven't adopted. You have a few options:

1. Take the major version bump, do the migration work immediately, accept the risk that it brings breaking changes.
2. Check if a backport exists in the minor version you're on (many maintainers backport security fixes).
3. If neither is possible and the vulnerability is in a code path you don't exercise, apply a temporary exception with a documented expiry date — not "we'll get to it eventually" but "this exception expires in 30 days."

The wrong answer is to silently note the issue and move on. That's how you end up with undocumented exposure.

---

## Produce the artifact

The lesson handle is a **tool config + written update policy**. Here is a template for both, covering the key decisions your policy must address.

### Tool config sketch (Renovate)

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:recommended"],
  "schedule": ["on tuesday"],
  "labels": ["dependencies"],
  "prConcurrentLimit": 10,
  "packageRules": [
    {
      "description": "Auto-merge patch updates for non-security-sensitive packages after CI passes",
      "matchUpdateTypes": ["patch"],
      "excludePackagePatterns": ["passport", "jsonwebtoken", "bcrypt", "node-forge"],
      "automerge": true,
      "automergeType": "pr"
    },
    {
      "description": "Require approval for minor updates",
      "matchUpdateTypes": ["minor"],
      "automerge": false
    },
    {
      "description": "Require approval and changelog review for major updates",
      "matchUpdateTypes": ["major"],
      "automerge": false,
      "labels": ["dependencies", "major-update"]
    },
    {
      "description": "Group ESLint ecosystem into one PR",
      "groupName": "ESLint and plugins",
      "matchPackagePrefixes": ["eslint"],
      "matchUpdateTypes": ["minor", "patch"]
    },
    {
      "description": "Group test tooling into one PR",
      "groupName": "Testing tooling",
      "matchPackageNames": ["vitest", "jest", "@testing-library/react"],
      "matchUpdateTypes": ["minor", "patch"]
    },
    {
      "description": "Never auto-merge security-sensitive packages",
      "matchPackagePatterns": ["passport", "jsonwebtoken", "bcrypt", "axios", "node-forge"],
      "automerge": false,
      "labels": ["dependencies", "security-sensitive"]
    }
  ]
}
```

### Update policy paragraph (fill in the blanks)

```
Update policy — [Project Name] — [Date]

We use [Renovate / Dependabot] to open dependency update PRs on a weekly
schedule (Tuesdays). Patch-level updates for non-security-sensitive packages
are auto-merged when CI passes. Minor updates require one human approval before
merge. Major updates require human review plus a changelog read; if the major
bump introduces breaking changes we cannot absorb immediately, we open a
migration tracking ticket with a 30-day deadline before we merge. Security
advisory PRs (Dependabot security alerts or Renovate vulnerability-flagged PRs)
are reviewed within 48 hours of opening — they are not subject to the weekly
schedule and should not sit in the backlog. If a security fix is only available
in a major version we have not yet adopted, we evaluate whether a backport
exists; if none exists and the vulnerable code path is not exercised in
production, a time-boxed exception (maximum 30 days) may be granted with written
sign-off from [role]. Packages that handle authentication, secrets, cryptography,
or outbound HTTP always require human review regardless of update type.
```

---

## Pitfalls

**Pitfall 1: Auto-merging without tests**

The tell: CI passes because the test suite is empty or trivially thin — tests only check that functions exist, not what they do. The bot auto-merges a minor update that changed a default timeout from 30 seconds to 0, or flipped an encoding default, and the bug surfaces in production a week later.

Fix: Before enabling auto-merge for any category, honestly assess what your tests would catch. An auto-merge policy is only as good as the tests behind it. If the answer is "not much," either disable auto-merge for that category or invest in test coverage first.

---

**Pitfall 2: The frozen codebase — never updating anything**

The tell: Your lockfile has a commit timestamp from eight months ago. Your dependency update tool is disabled or constantly closed without merging. When someone runs an audit, dozens of moderate and high vulnerabilities appear. Engineers say "we'll deal with it in the next sprint" indefinitely.

Fix: Recognize that freezing is not a neutral decision — it's a decision to accept growing exposure over time. Assign a weekly or biweekly timebox for update PR review. If the backlog is overwhelming, run a one-time triage session: merge everything security-flagged, auto-approve passing patches, close or defer anything that requires migration work (but file a ticket).

---

**Pitfall 3: Updating so eagerly that nobody actually reviews anything**

The tell: The bot opens PRs every day. Reviewers rubber-stamp them to clear the queue. Auto-merge is enabled broadly because "we trust CI." A minor update with a subtle behavioral change merges unnoticed and introduces a latent bug that takes weeks to surface.

Fix: Grouping and scheduling exist precisely to keep the volume human-manageable. If your team is rubber-stamping, the volume is too high. Tune the schedule to weekly and increase the scope of groups. Reserve genuine human attention for the cases that warrant it (major updates, security-sensitive packages, auth/crypto dependencies).

---

**Pitfall 4: Treating semver as a guarantee**

The tell: "It's just a patch, I don't need to look at it." A `1.2.3 → 1.2.4` update ships with a stricter URL parser that rejects a format your code was relying on. Tests don't cover that path. The PR auto-merges. The bug surfaces when a user inputs a URL with an unusual scheme.

Fix: Use semver as a *prior* — a patch update is probably safe — not as a guarantee. For packages that are high-leverage in your application (HTTP clients, auth libraries, parsers, ORMs), even patch updates deserve a glance at the changelog. At minimum, let the test suite speak: if tests pass, that's your real signal.

---

**Pitfall 5: Letting security PRs rot in the backlog**

The tell: Dependabot opened a PR three weeks ago flagging a high-severity vulnerability in a widely-used package. Nobody reviewed it because "it's just a dependency PR." It's now in a queue with twelve other dependency PRs. The CVE is now public and being actively exploited.

Fix: Security-flagged PRs are not routine maintenance — they are incident-adjacent work. Treat them with a separate SLA. Many teams configure their update tool to open security PRs on a different label or even a separate channel notification to distinguish them from routine update noise. A 48-hour review SLA for high/critical, five-day SLA for medium, is a reasonable starting point.

---

**Pitfall 6: No documented procedure for the major-version security fix**

The tell: A critical vulnerability appears that is only fixed in version 3.x of a library you're running at 1.x. Engineers debate internally for a week about whether to take the migration risk, nobody owns the decision, and the unpatched version keeps running while the discussion continues.

Fix: Write the procedure before you need it. Your update policy should explicitly state: who decides whether to take a major-version security bump, what the maximum acceptable delay is, what a time-boxed exception requires (written sign-off, a ticket, an expiry date), and what the fallback is if migration is impossible in the timeframe. Having this written down converts a crisis discussion into a checklist.

---

## Terms used

- **Manifest**: The file where you declare your direct dependencies and their acceptable version ranges (`package.json`, `requirements.txt`, `Gemfile`, etc.). It expresses intent, not a resolved state.

- **Lockfile**: The file that records the exact resolved version and integrity hash of every package in the full dependency tree at the time of the last install (`package-lock.json`, `yarn.lock`, `Pipfile.lock`, etc.). The lockfile is what makes builds reproducible and tamper-detectable.

- **Version range**: A constraint in your manifest that accepts a set of versions rather than exactly one, using operators like `^`, `~`, `>=`, `<`. For example, `^4.0.0` in npm semver means "any version that is compatible with 4.0.0."

- **Exact pin**: A manifest declaration that accepts only one specific version — no range, no flexibility. More restrictive than a range, but the lockfile pins the whole tree regardless.

- **Resolved version**: The specific version the package manager chose when it satisfied a range. This is what ends up in the lockfile.

- **Transitive dependency**: A package that your direct dependency depends on (and its dependencies, recursively). You didn't choose it; your dependency did. Your lockfile pins all of them.

- **Dependency tree**: The full graph of direct and transitive dependencies that your project requires at runtime. The lockfile is a snapshot of this tree at a resolved moment.

- **Integrity hash**: A cryptographic hash (typically SHA-512) of a package tarball, recorded in the lockfile. Used to verify that what's installed today matches what was locked — detecting registry tampering or corruption.

- **Reproducible build**: A build that produces the same output from the same inputs on any machine, at any time. The lockfile is the main mechanism for dependency reproducibility.

- **Strict install (lockfile-only install)**: An install mode that only uses what's in the lockfile and fails if anything differs (`npm ci`, `pip install --require-hashes`, `bundle install --frozen`). The opposite of a fresh resolution that might pull newer versions.

- **Semantic versioning (semver)**: The convention that version numbers follow `MAJOR.MINOR.PATCH` with defined compatibility semantics. Patch = backward-compatible fix; minor = backward-compatible new feature; major = breaking change. A widely followed convention, but not an enforced guarantee.

- **Dependabot**: A GitHub-native tool that opens pull requests to update dependencies and flags known vulnerabilities. Configured via `.github/dependabot.yml`.

- **Renovate**: An open-source alternative to Dependabot with more extensive grouping, scheduling, and automerge configuration options. Configured via `renovate.json`.

- **Pinning**: The act of specifying a dependency at a fixed, immovable version rather than a range. In practice, the lockfile provides transitive pinning for the whole tree; "pinning" in a manifest means using exact versions there too.

- **Eager vs lazy updates**: The spectrum between taking every update as soon as it's available (eager) and deferring updates as long as possible (lazy). Eager favors small diffs and staying current; lazy favors quiet but accumulates distance and debt.

- **Lockfile diff**: The change to a lockfile that a dependency update produces. Reviewing the lockfile diff is how you see which transitive dependencies moved, not just the top-level package.

- **CVE**: Common Vulnerabilities and Exposures. A standardized identifier for publicly disclosed security vulnerabilities.

- **Security advisory**: A published notice that a specific version (or range of versions) of a package has a known vulnerability. Dependabot and Renovate use advisory databases to flag affected versions in your lockfile.

- **Triage**: The act of assessing security findings or update PRs by severity, reachability, and urgency to decide what to address immediately vs. defer vs. close.

---

## Going deeper

**Read:**

- The Dependabot documentation on configuration options covers grouping, scheduling, and the security alert vs. version update distinction — these are different PR types with different triggers.
- The Renovate documentation's "Configuration Options" reference covers `packageRules`, `automerge`, `schedule`, and `groupName` in full detail. The preset system (`config:recommended` and its variants) is worth understanding so you know what defaults you're inheriting.
- The Keep a Changelog convention (`keepachangelog.com`) describes how to structure changelogs so that security fixes and breaking changes are identifiable — relevant when you're reviewing a PR for a library you depend on.
- The npm documentation on `npm ci` vs `npm install` explains the behavioral difference at the install step, which is the enforcement point for lockfile integrity.

**Practice:**

- On a real project (or a sandbox repo), enable Dependabot with a weekly schedule. Let it run for one week. Triage the resulting PRs: which are safe to auto-merge, which need review, which have security labels? Write the policy paragraph for that project.
- Deliberately introduce a broken dependency in a test branch by manually editing the lockfile to an older version of a package, then run your test suite. Did any tests catch the regression? This is a direct measure of how effective your test gate is.
- Find a dependency in your project that is several minor versions behind current. Read the changelog for the gap. How many of the changes would your test suite have caught? How many are behavioral changes that only an integration test would surface?

**Bridge to Rung 5:**

This lesson treated all new versions as legitimate updates — slower or faster, but moving within a known package's version history. Rung 5 asks a sharper question: what if the package that arrives in your install is not a legitimate version of a real library at all, but a hostile package masquerading as one? The mechanisms are different — typosquatted names, public packages that shadow private ones, install-time scripts that run the moment `npm install` completes — but they exploit the same trust assumption you've been working with here: that the thing on the registry is what it claims to be. Rung 5 breaks that assumption wide open.
