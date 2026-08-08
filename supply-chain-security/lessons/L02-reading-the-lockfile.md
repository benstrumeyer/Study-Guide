# Rung 2 — Reading the Lockfile: What You Asked For vs What You Got

> **The manifest is a wish; the lockfile is the receipt**: understanding the gap between what your project declared and what actually runs is the first real skill in supply-chain security.

**Tier:** Beginner  ·  **Lesson handle:** On a real repo, bump a manifest version, regenerate the lockfile, capture the diff, and write an explanation of what the integrity hash protects against, why a strict install fails on manifest/lockfile disagreement, and what a reviewer should look for in the diff.

---

## Intuition

Picture the way most people order coffee. You walk up and say "a medium dark roast, please." That is a range. You have expressed intent — dark roast, medium size — but you have left enormous wiggle room: which roast batch, from which origin, ground to which coarseness, pulled at which temperature. On a good day you get exactly what you wanted. On a bad day the shop has substituted a different bean because theirs ran out, and you have no way of knowing unless you ask.

Now imagine a different experience. You place the order through a system that returns a printed receipt with every detail: the exact SKU of the bean, the roast date, the grind setting, the weight of grounds used, and — critically — a tamper-evident seal across the whole ticket. If any employee swaps out the bean after the seal is applied, the seal breaks. Anyone glancing at the receipt before making your drink can see immediately that something changed. If the seal is intact and the SKU matches what you expected, you know with certainty what you are getting.

That is the relationship between a manifest file and a lockfile. The manifest is your order: "I want `express` at version `^4.18.0`." The caret means "give me anything compatible with 4.18 up to but not including 5.0." The lockfile is the itemized, sealed receipt: "we resolved that to `express@4.18.2`, fetched it from this specific URL on the registry, and here is the cryptographic hash of what we fetched." When you install from the lockfile, the package manager re-downloads the file and re-hashes it. If the bytes do not match the stored hash, the install stops. The seal is broken; something changed.

This lesson is about reading that receipt, understanding what the seal actually guarantees, and using the record of changes to the receipt — the lockfile diff — as a security review tool.

---

## What's Actually Happening

### Manifest ranges vs resolved versions

Every major package ecosystem has a manifest file — `package.json` in Node.js, `requirements.txt` or `pyproject.toml` in Python, `Gemfile` in Ruby, `go.mod` in Go, `Cargo.toml` in Rust. The manifest records your direct dependencies and, for most ecosystems, a version range rather than an exact pinned version.

Version ranges exist for good reasons. They let you receive bug fixes and security patches without manually editing the manifest every time. A range like `^4.18.0` in Node.js semver means "any version `>=4.18.0` and `<5.0.0`." Patch and minor releases flow in automatically within the declared constraint. This is the intended design.

The problem is that "any version satisfying this range" is not the same thing as "this specific, auditable, reproducible version." If you and a teammate run a fresh install from the same manifest two weeks apart, you may resolve to different exact versions. If a registry is compromised between those two installs, you may resolve to a tampered package. The manifest by itself is not a reproducibility mechanism. It is an intent specification.

The lockfile exists specifically to bridge that gap. When you run an install for the first time (or explicitly update dependencies), the package manager resolves every range down to a single exact version — not just your direct dependencies, but every transitive dependency of every direct dependency, and their dependencies, recursively. It writes every resolved version, the exact URL it fetched from, and the cryptographic hash of the downloaded archive to the lockfile. From that point on, installing from the lockfile does not re-resolve ranges. It fetches exactly what was recorded, at exactly those versions, and verifies every hash. The resolved tree, not the declared ranges, is what actually runs.

This distinction matters enormously. Your `package.json` might list fifteen direct dependencies. Your lockfile might record four hundred resolved packages. Those three hundred and eighty-five transitive packages are strangers you never explicitly invited, but they run in your process with your secrets in the environment. The lockfile is the only document that makes all of them visible and pinned.

### Integrity hashes

Every entry in a modern lockfile includes an integrity field. In npm-ecosystem lockfiles this looks like a string beginning with `sha512-` followed by a long base64-encoded value. Other ecosystems use similar mechanisms — a SHA-256 hash stored alongside each resolved entry. A single entry in `package-lock.json` looks like this:

```json
"node_modules/express": {
  "version": "4.18.2",
  "resolved": "https://registry.npmjs.org/express/-/express-4.18.2.tgz",
  "integrity": "sha512-5/PsL6iGPdfQ/lKM1UuielYgv3BUoJfz1aUwU9vHZ+J7gyvwdQXFEBIEIaxeGf0GIcreATNyBExtalisDbuMqQ=="
}
```

The mechanism is straightforward. When the lockfile is first generated, the package manager downloads the archive, computes a hash over its bytes, and stores that hash in the lockfile. On every subsequent install, it re-downloads the archive and recomputes the hash. If the two values match, the file is accepted. If they differ by even a single bit, the install fails loudly with an integrity error.

```mermaid
sequenceDiagram
    participant Dev as Developer/CI
    participant PM as Package Manager
    participant Lock as Lockfile
    participant Reg as Registry

    Dev->>PM: npm ci
    PM->>Lock: read recorded version and hash
    PM->>Reg: fetch package archive
    Reg-->>PM: archive bytes
    PM->>PM: compute hash of downloaded bytes
    alt hash matches lockfile
        PM-->>Dev: install succeeds
    else hash mismatch
        PM-->>Dev: install fails with integrity error
    end
```
*Strict install re-fetches and re-hashes every locked package, refusing to proceed if the bytes don't match what was recorded.*

What does this defend against? It defends against a narrow but important class of attacks:

**Registry tampering after publish.** If an attacker gains write access to a registry and replaces the bytes of a package at a version that was already published and locked, your next install will fail with an integrity mismatch. Without hashes, the package manager would happily fetch and use the tampered bytes.

**Man-in-the-middle substitution.** If your traffic to the registry is somehow intercepted and the archive bytes are swapped in transit, the hash will not match and the install will fail.

**Accidental corruption.** If the registry's storage has a bit-flip or silent corruption event, the hash catches it.

What does the integrity hash NOT defend against? This is the more important boundary to understand, because it is where beginners often develop false confidence.

**A legitimately published malicious version is correctly hashed.** If an attacker compromises a package maintainer's account and publishes a new malicious version — say `useful-tool@2.4.1` — the registry stores that version honestly. The hash the lockfile records is the hash of the malicious bytes. When you install, the bytes match the hash, the install succeeds, and the malicious code runs. The hash only guarantees "you got what was recorded," not "what was recorded is safe." A hash is an integrity guarantee, not a safety guarantee.

**A new transitive dependency appearing is not caught by existing hashes.** If a package you depend on publishes an update that introduces a new transitive dependency you had not previously seen, the lockfile needs to be regenerated to record it. An old lockfile entry simply will not have an entry for the new package.

These limitations are why integrity hashes are the beginning of supply-chain defense, not the end. The hash tells you the file you got is the file that was locked. It says nothing about whether the file you locked is the file you should trust. That is what auditing (rung 3), provenance (rung 8), and the rest of this ladder address.

### Reproducibility

The reason you commit the lockfile to version control is reproducibility: every machine that checks out the repository and runs a lockfile-respecting install gets an identical resolved tree. Your laptop, your teammate's laptop, and your CI runner all install the exact same versions of the exact same packages, hashed to the exact same values.

Without a committed lockfile, each install re-resolves ranges at whatever point in time the install happens. The ranges constrain the result but do not fix it. A package that was at `4.18.2` last month might be at `4.18.7` today, or at `4.19.0` if the maintainer followed semver loosely. "It works on my machine" becomes a real problem when the machine that generated the production build resolved to a different minor version than the machine that ran the tests.

Reproducibility is also what makes the lockfile a meaningful security artifact. If the lockfile is committed and respected, "what ran in production" is answerable: it is the set of resolved versions recorded in the lockfile at the commit that was deployed. If the lockfile is not committed, or is routinely regenerated without review, that question cannot be answered reliably.

There is a practical exception worth noting: library packages (as opposed to deployed applications) often do not commit their lockfiles, because their consumers will resolve the library's dependencies into the consumer's own lockfile. The library's lockfile would only be used when developing and testing the library in isolation. Application packages — anything that actually deploys and runs — should always commit the lockfile.

### Strict install: the lockfile-only mode

Most package managers have two distinct install modes that are worth distinguishing clearly.

The loose install mode (commonly the default interactive command, such as plain `npm install`) takes the manifest and lockfile together, resolves as needed, and may update the lockfile if it finds that the manifest has changed or that the lockfile is out of sync with the current state of the registry. It is designed for convenience during development.

The strict install mode (npm calls this `npm ci`, Yarn calls it `yarn install --frozen-lockfile`, many others have equivalent flags) refuses to touch the lockfile. It reads the lockfile as authoritative, installs exactly what is recorded, and fails immediately if it detects any disagreement between the manifest and the lockfile — for example, if someone edited `package.json` to add a dependency but forgot to regenerate the lockfile. The strict mode does not silently fix the disagreement; it errors out and tells you the state is inconsistent.

The strict mode is the right default for CI environments and production builds. Here is why: a loose install in CI means that every build potentially resolves to a slightly different tree depending on what was published to the registry between builds. It undermines the reproducibility that the lockfile was designed to provide. It also creates a situation where a supply-chain attacker who publishes a new version within your range window can cause it to be automatically installed on your next CI run, with no human having reviewed the change.

Strict install closes that window. The only way the installed tree changes is if a human explicitly updates the lockfile and commits the result. That update becomes reviewable.

The tradeoff is that strict install requires you to actively maintain the lockfile. If you add a new dependency to the manifest and push without regenerating the lockfile, CI will fail. This is intentional friction — it forces the explicit, reviewable step. It feels like overhead until you realize it is a gate.

### The lockfile diff: your sharpest review tool

Here is a shift in perspective that makes a large difference in practice: the lockfile diff — the changes to the lockfile recorded in a pull request or commit — is a security-relevant document, not boilerplate noise to be skimmed or ignored.

When a developer opens a PR that says "bump `axios` from `1.6.2` to `1.6.8`," the manifest diff is one line. But the lockfile diff might be dozens or hundreds of lines. What does that additional surface area contain? It contains every transitive dependency that changed as a result of that manifest bump: new packages that were added, packages that were removed, packages whose versions shifted. If `axios@1.6.8` depends on a new version of a cryptography helper that `1.6.2` did not, that change appears in the lockfile diff, nowhere else.

Reading a lockfile diff well is a learnable skill. The things you are looking for:

**Version bumps on existing packages.** Is the version movement in the direction you expected? If you bumped a minor version of a direct dependency, did transitive dependencies also move minor-or-patch? An unexpected major version bump on a transitive dependency is worth investigating.

**New packages appearing for the first time.** This is the highest-signal event. A new package name appearing in the lockfile diff means something in your tree now depends on code that was not there before. It deserves at least a quick look: what is this package? Who maintains it? How many dependents does it have? Is the name suspicious (a typo of a known package, an unusual hyphenation, an unexpected namespace)?

**Packages disappearing entirely.** This is generally lower risk but worth noticing. If a dependency was consolidated or replaced, understanding why is reasonable.

**Hash changes without version changes.** This is rare in practice but the most alarming signal: a package whose version did not change but whose integrity hash did. Under normal circumstances this should not happen — a given version at a given registry URL should always hash to the same value. A hash change with no version change means the bytes at that URL changed, which should not be possible on a content-addressed registry and indicates something unexpected happened. Treat this as a security incident until proven otherwise.

Most code review tooling collapses lockfile diffs by default precisely because they can be large. Reviewers learn to skip them. This is a practiced habit that supply-chain attackers rely on. The lockfile diff is where new attack surface materializes, and it is systematically under-reviewed.

---

## The Workflow (copy this)

Follow this sequence on any real repository to produce the lesson artifact.

**Step 1: Start from a clean state.**
Make sure your working tree is clean and your existing lockfile is committed. Run the strict install to verify the current lockfile is consistent with the manifest.

```
npm ci          # Node/npm
# or: yarn install --frozen-lockfile
# or: pip install --require-hashes -r requirements.txt
# or: cargo build  (Cargo.lock is the lockfile; cargo respects it by default)
```

If strict install passes, you are in a reproducible, verified state.

**Step 2: Make a deliberate manifest change.**
Open your manifest file (`package.json`, `pyproject.toml`, `Cargo.toml`, etc.) and bump a direct dependency to a newer version within its declared range, or change the range constraint. Make this a real change to a real package — not a fictional one.

**Step 3: Regenerate the lockfile.**
Run the package manager's standard update command, not the strict one. This lets it re-resolve the new constraint and rewrite the lockfile.

```
npm install         # rewrites package-lock.json
# or: yarn install
# or: pip-compile   (pip-tools)
# or: cargo update
```

**Step 4: Capture the diff.**
Before staging anything, capture the raw lockfile diff.

```
git diff package-lock.json > lockfile-bump.diff
```

Open `lockfile-bump.diff` in your editor. Read it in full, not skimming.

**Step 5: Run the strict install from the new lockfile.**
Confirm that the new lockfile is internally consistent.

```
npm ci
```

This should now succeed. If it fails, the lockfile was not correctly regenerated.

**Step 6: Deliberately introduce a drift scenario.**
Now edit the manifest to add or change a dependency, but do NOT regenerate the lockfile. Run strict install again.

```
# Edit package.json: add a new dependency entry
npm ci
```

Observe the failure. Read the error message. This is what CI sees when someone pushes a manifest change without updating the lockfile.

**Step 7: Restore and write your explanation.**
Revert the drift scenario. In a text file, write your explanation covering the three required questions (see artifact section below).

---

## Produce the Artifact

Your deliverable is two parts: the captured lockfile diff from step 4, and a written explanation covering the three required questions. The checklist below guides what to look for in the diff and structures the explanation.

```
LOCKFILE DIFF REVIEW CHECKLIST
===============================

Repo:        ___________________________
Change:      bumped <package> from <old-version> to <new-version>
Date:        ___________________________

--- DIRECT CHANGE ---
[ ] The locked version for <package> moved from X to Y as expected.
[ ] The integrity hash changed (expected — new version = new bytes).
[ ] The resolved URL still points to the expected registry.

--- TRANSITIVE CHANGES ---
For each package that appeared or changed in the diff:

  Package name:   ___________________________
  Change type:    [ ] new package  [ ] version bump  [ ] version drop  [ ] removed
  Old version:    ___________  New version: ___________
  Expected?       [ ] Yes — follows naturally from the direct bump
                  [ ] Surprising — needs investigation
  Notes:          ___________________________

[ ] No new package names appear that look like typos of known packages.
[ ] No hash-without-version-change events observed.
[ ] All new packages are from expected namespaces / maintainers.

--- DRIFT TEST ---
[ ] Strict install passes on the new lockfile.
[ ] Strict install fails (with a clear error) on manifest/lockfile disagreement.

--- WRITTEN EXPLANATION (required) ---

Q1: What does the integrity hash protect against?
    Answer (your own words, 3-5 sentences):
    _______________________________________________
    _______________________________________________

    What does it NOT protect against?
    Answer (your own words, 2-3 sentences):
    _______________________________________________

Q2: Why does strict install fail on manifest/lockfile disagreement,
    and why is that the correct behavior for CI?
    Answer (your own words, 3-5 sentences):
    _______________________________________________
    _______________________________________________

Q3: What should a code reviewer look for in a lockfile diff?
    List at least four specific signals:
    1. _______________________________________________
    2. _______________________________________________
    3. _______________________________________________
    4. _______________________________________________
```

A complete artifact is: the raw diff file, the filled checklist, and honest answers to the three questions in your own words. If you cannot answer Q1 through Q3 without looking at the lesson, re-read the relevant sections and try again. The point is not to quote the lesson back; it is to demonstrate that the understanding is yours.

---

## Pitfalls

**Pitfall 1: Not committing the lockfile at all.**
The tell: the repository has a manifest but no lockfile, or the lockfile is listed in `.gitignore`. Every install re-resolves from scratch. Teammates and CI run different exact versions with no way to detect or audit the drift. The tamper-detection property of hashes is effectively nullified because each install re-establishes a new baseline.
Fix: commit the lockfile alongside the manifest. If it is currently gitignored, remove it from `.gitignore`, regenerate a clean lockfile, review the diff to understand what was previously untracked, and commit. For libraries, this is a judgment call; for deployed applications, it is non-negotiable.

**Pitfall 2: Using a loose install in CI.**
The tell: your CI pipeline runs `npm install` (or the equivalent) rather than `npm ci`. Each build potentially installs a slightly different tree depending on what was published since the last run. A new minor or patch version of a transitive dependency can silently appear in production without anyone reviewing it.
Fix: replace the install command in every CI job with the strict equivalent. Make the CI job fail loudly if the lockfile is out of sync with the manifest. This turns lockfile drift into a build failure, which forces the explicit update-and-review step before anything new reaches production.

**Pitfall 3: Ignoring lockfile diffs in pull request review.**
The tell: reviewers look at the manifest change (one line) and either collapse the lockfile diff or add an approving comment without reading it. The phrase "it's just the lockfile" is the tell.
Fix: establish a team norm that lockfile diffs are reviewed, not skimmed. The checklist in this lesson is a starting point. Focus on new packages appearing, unexpected version movements, and hash anomalies. It takes minutes and closes a gap that attackers specifically rely on.

**Pitfall 4: Assuming the hash vouches for safety rather than just integrity.**
The tell: a developer says "the lockfile passed CI, so the packages are safe" or treats an integrity-clean install as a security clearance. This conflates "I got what was recorded" with "what was recorded is trustworthy."
Fix: be precise in your language and mental model. The hash guarantees you got the bytes that were locked. It says nothing about whether those bytes contain malicious behavior. Safety requires auditing against known advisories (rung 3), reviewing new transitive additions (the lockfile diff), and eventually provenance verification (rung 8).

**Pitfall 5: Hand-editing the lockfile.**
The tell: a developer edits the lockfile directly — changing a version number, removing an entry — to "fix" a problem without regenerating through the package manager. The lockfile's internal consistency invariants (cross-references between entries, computed hashes matching the stored hash) are fragile; manual edits routinely produce a broken state that causes confusing failures later.
Fix: never hand-edit the lockfile. If a package needs to change, make the change in the manifest and let the package manager regenerate the lockfile. If the lockfile has become corrupted or wildly out of date, delete it and regenerate from scratch, then review the resulting diff before committing.

**Pitfall 6: Treating lockfile regeneration as a formality during dependency updates.**
The tell: an automated dependency-update PR comes in, the lockfile diff is large, and the reviewer merges it quickly because "Dependabot generated it, it must be fine." Automated tooling is generally trustworthy, but it is not omniscient — it can pull in new transitive packages it was not specifically tasked to evaluate.
Fix: even for automated update PRs, spend two minutes on the lockfile diff. Look specifically for new package names appearing for the first time. Automated tools like Dependabot and Renovate update what they were configured to update; they do not audit the new transitive graph those updates bring in.

---

## Terms Used

- **Manifest**: The project-level file that declares direct dependencies and their version constraints (e.g., `package.json`, `pyproject.toml`, `Cargo.toml`). Records intent, not resolution.

- **Version range**: A constraint expression in the manifest that permits any resolved version within a specified boundary. Examples: `^4.18.0` (compatible minor/patch), `~4.18.0` (compatible patch only), `>=1.0 <2.0`. Designed to allow automatic receipt of compatible updates.

- **Resolved version**: The single exact version a package manager selects to satisfy a version range during dependency resolution. Written to the lockfile; not variable across installs that use the lockfile.

- **Lockfile**: A machine-generated file that records the complete resolved dependency tree — every package, its exact version, its fetch URL, and its integrity hash. Created and maintained by the package manager; not written by hand. Examples: `package-lock.json`, `yarn.lock`, `Cargo.lock`, `poetry.lock`.

- **Integrity hash**: A cryptographic hash (typically SHA-512 or SHA-256) of a package archive's bytes, stored in the lockfile. Recomputed on every install and compared to the stored value; mismatch causes install failure. Guarantees you received the bytes that were locked, not that those bytes are safe.

- **Transitive dependency**: A package your code does not directly import, but which is required by one of your direct dependencies (or by their dependencies, recursively). The full resolved tree is almost always dominated by transitive dependencies.

- **Dependency tree**: The complete graph of all packages — direct and transitive — resolved to run a project. Visible in full only in the lockfile; the manifest shows only the top level.

- **Reproducible build**: A build process that, given the same source inputs, always produces the same output. Committing and respecting the lockfile is a prerequisite for reproducible dependency resolution.

- **Strict install (lockfile-only install)**: A package manager mode that installs exactly what the lockfile records, refuses to mutate the lockfile, and fails on any manifest/lockfile disagreement. The correct default for CI environments. Known variants: `npm ci`, `yarn install --frozen-lockfile`, `pip install --require-hashes`.

- **Lockfile diff**: The set of changes to the lockfile between two commits or in a pull request. Shows version movements, new packages entering the tree, and hash changes. A security-relevant artifact that deserves explicit review.

- **Package registry**: A hosted repository of published packages that the package manager fetches from during installation. Examples: npm (npmjs.com), PyPI, crates.io, RubyGems.

- **Semantic versioning (semver)**: A versioning convention using three numbers (MAJOR.MINOR.PATCH) with defined semantics: MAJOR for breaking changes, MINOR for backward-compatible features, PATCH for backward-compatible bug fixes. Package managers use semver to interpret range constraints.

- **Supply-chain attack**: An attack that targets the tooling, dependencies, or infrastructure used to build or distribute software rather than the software itself. Supply-chain attacks reach victims through packages they already trust.

- **CI/CD pipeline**: Continuous integration and continuous delivery infrastructure — automated systems that build, test, and deploy code on every push. A prime target for supply-chain attacks because CI has broad access to secrets, signing keys, and deployment infrastructure.

---

## Going Deeper

**Read:**
- The npm documentation on `package-lock.json` and `npm ci` explains the format and the strict/loose distinction in detail. The lockfile format documentation for your ecosystem of choice (Cargo, pip-tools, Poetry, Bundler) is worth reading at least once to understand what each field means.
- The Node.js security working group's advisories and post-mortems on lockfile-related incidents (published periodically on the Node.js blog) provide concrete examples of what lockfile drift and missing lockfile commits have cost real projects.

**Practice:**
- Find an open-source repository you contribute to or maintain. Check whether its lockfile is committed. Run a strict install. Deliberately introduce a manifest change without regenerating the lockfile, observe the failure, then fix it properly.
- On a personal or side project, run a dependency update on one package, capture the lockfile diff, and work through the checklist in this lesson. Time yourself. Notice which parts take the longest and why.
- Read the lockfile diff of the last three merged PRs on a project you have access to. Were there any new packages appearing for the first time? Were those packages reviewed?

**Bridge to Rung 3:**
The strict install and the lockfile diff review tell you what changed and that the bytes you got match what was locked. They do not tell you whether what was locked is known to have security vulnerabilities. That is the job of a vulnerability audit: matching your locked versions against a database of published security advisories to find packages where a known exploit exists. Rung 3 teaches you how to run those audits, how to read their output, and — critically — how to triage findings by severity and reachability so that a long list of flagged packages does not become an excuse to do nothing. The lockfile you practiced reading in this lesson is the exact input an audit tool consumes.
