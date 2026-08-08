# L01 — The Dependency Iceberg: You Run Strangers' Code Every Day

> **The iceberg principle**: Your manifest lists the packages you chose; the resolved tree contains the packages you actually run — and most of them were chosen for you by someone else's someone else.

**Tier:** Beginner  ·  **Lesson handle:** An iceberg write-up for a real project: declared vs resolved package counts, three unknown transitive packages investigated, and a one-sentence trust statement.

---

## Intuition

Picture a shipping container arriving at your port. On the manifest — the document you filed — it says "one crate of machine parts from Supplier A." That is your declared dependency. But inside Supplier A's crate are sub-components sourced from Supplier B, fasteners from Supplier C, lubricant from Supplier D, and wiring from Supplier E. None of those names appear on your manifest. You never negotiated with them, never audited their factories, and never had a conversation about quality. Yet their parts are now in your machine, doing work, under your product's name, shipped to your customers.

That is every `npm install`, every `pip install`, every `cargo build`. The manifest you wrote is the crate label above the waterline. The resolved dependency tree — everything that actually lands on disk and executes — is the mass below the surface. In a typical JavaScript project the manifest might declare a dozen packages. The resolved tree routinely exceeds hundreds, sometimes over a thousand. The ratio is routinely ten-to-one or worse. Most of that submerged mass was written by people you have never heard of, maintained by teams whose security practices you have never evaluated, and published through a registry you mostly trust by default.

The iceberg is not a bug in the ecosystem. Reuse at scale is genuinely productive. The problem is the gap between how developers intuitively think about their codebase — "I wrote this, I know what's in it" — and what is mechanically true. That gap is where supply-chain attacks live.

---

## What's actually happening

### Direct vs transitive dependencies

When you add a package to a project, you create a **direct dependency**: a relationship you chose, a contract you entered. The package you installed almost certainly has its own dependencies. Those are your **transitive dependencies** — packages you depend on indirectly, because something you depend on depends on them. And those packages have their own dependencies. The recursion bottoms out only when you reach packages with no further dependencies of their own, which are called leaf nodes.

The full recursive structure is the **dependency tree**. It is a directed graph, not a flat list. A single package can appear multiple times at different depths if different parts of the tree require it, possibly at different versions (depending on the ecosystem's resolution strategy). When you run an install command, the package manager's resolver walks this graph, finds a consistent set of concrete versions that satisfies all the constraints, and downloads everything. The set of packages that lands on disk — the resolved set — is what actually runs.

The ratio of transitive to direct dependencies varies by ecosystem and project type, but directional intuition holds everywhere: a frontend JavaScript application commonly resolves five to fifteen times as many packages as it explicitly declares. A Python data-science project pulling in a machine-learning framework resolves a smaller multiplier, but the absolute numbers are still surprising the first time you count them. A Rust project using cargo benefits from a culture of minimal dependencies and tends to have a smaller tree, but the principle still applies.

### Why the tree is so much larger than the manifest

A few forces compound to inflate the tree:

**Granular packaging norms.** In ecosystems like npm, packages are frequently very small — sometimes a single function. This decomposition is not irrational; it enables reuse and focused maintenance. But it means that every medium-complexity package pulls in a constellation of micro-packages to do its work.

**Tooling bundled with libraries.** Many packages carry their development and testing tooling in their own dependency graphs. A package you install for its runtime behavior may pull in assertion libraries, test runners, or build tools that you will never call directly but that still land in your install and potentially run during install.

**Historical accumulation.** Long-lived packages accumulate dependencies over time. A utility library that started with two dependencies may now have twelve, reflecting years of new features, compatibility shims, and third-party integrations. Its release notes rarely call attention to the dependency additions the way they do to API changes.

**Diamond dependencies.** When two of your direct dependencies both depend on the same transitive package, the resolver must reconcile them. In some ecosystems this means two copies of the package at different versions are installed. In others the resolver picks one version to satisfy both. Either way, packages enter your tree because of relationships between your dependencies, not because of any relationship you have with them.

```mermaid
flowchart TD
    App["Your App"] --> A["Package A"]
    App --> B["Package B"]
    A --> U1["shared-util@1.2.0"]
    B --> U2["shared-util@2.0.0"]
    U1 -.->|"resolver reconciles"| R["Installed: one shared copy<br/>or two side-by-side, depending<br/>on the ecosystem's resolution strategy"]
    U2 -.->|"resolver reconciles"| R
```
*A diamond dependency: two packages you chose each pull in the same utility at a different version, and neither relationship is one you negotiated directly.*

### The three-way trust you extend on every install

Every time you install a package you are implicitly placing trust in three distinct things. Understanding them separately matters because they fail in different ways.

**The author (or current maintainer).** You trust that the person or organization publishing this package wrote code that does what it says and does not intentionally do anything else. This trust covers the code you see in the repository. It does not automatically extend to the person who will maintain the package in two years, which may be a different person — open-source maintainers transfer projects, get burnt out, retire, or get targeted. A compromised maintainer account is the most direct path to poisoning a trusted package.

**The registry.** You trust that the package registry (npm, PyPI, crates.io, RubyGems, etc.) correctly maps the name you requested to the artifact the author published, that the artifact has not been modified in transit or at rest, and that the registry's access controls prevent unauthorized parties from publishing under that name. Registries have improved significantly in this area, but name-squatting, account takeovers at the registry level, and namespace confusion are all real attack surfaces.

**The integrity of the path between.** You trust that what you downloaded matches what the author published — that no one modified the artifact between the moment it left the author's control and the moment it arrived on your disk. This is what integrity hashes address: a hash recorded at publish time lets you verify that the bits you received match the bits that were intended. Without it, a man-in-the-middle or a compromised mirror could silently substitute a different artifact.

These three trust assumptions compound. If any one of them fails, the others do not compensate. An authentic author's account can be taken over. An honest registry can be confused by namespace collisions. A verified hash still protects nothing if the hash itself was set when the malicious version was first published.

### The two execution windows: install-time and run-time

Code in your dependency tree runs at two distinct moments, and conflating them is one of the most common mistakes beginners make.

**Install-time execution.** Most package ecosystems support **lifecycle scripts**: hooks that run automatically during the install process. In npm these are called `postinstall`, `preinstall`, and related hooks. A package can declare a script that executes shell commands the moment you run `npm install` — before you have reviewed any code, before you have deployed anything, before any user has interacted with your application. This means that installing a malicious package compromises the machine performing the install immediately, not later. Your CI server is installing packages as part of every build. Your developer's laptop is installing packages on every `npm install`. Both are targets.

A package's manifest can declare this directly:

```json
{
  "name": "some-transitive-dep",
  "version": "2.3.1",
  "scripts": {
    "postinstall": "node ./scripts/setup.js"
  }
}
```

That `postinstall` line runs the instant this package resolves into your tree — you never called it, and it runs before a single line of your own application code does.

**Run-time execution.** The rest of the transitive tree ships to wherever your application runs — a production server, a browser, a mobile device. Code in the transitive tree that does not run during install still executes whenever the application executes. A hostile package that passes safely through install can still exfiltrate data, manipulate outputs, or open a backdoor at the moment a user triggers the functionality that calls it.

The practical implication: the install-time surface threatens the build environment and developer machines. The run-time surface threatens the production environment and your users. A sophisticated attack can threaten both simultaneously — using install-time execution to steal CI credentials and run-time execution to affect user data.

### Supply chain as a mental model

The phrase "supply chain attack" comes from manufacturing, where it means compromising a product by tampering with a supplier rather than the manufacturer directly. In software, the parallel is precise: an attacker who cannot find a vulnerability in your code targets something you trust and compromises that instead.

The strategic appeal of this approach is **leverage**. A vulnerability in your application affects your users. A compromise of a dependency used by thousands of applications affects all of those applications' users simultaneously. A compromise of a build tool used by hundreds of thousands of developers compromises every project those developers build. The higher in the dependency graph the compromised component sits, the larger the blast radius. Attackers understand this geometry. The most valuable targets are components that are depended upon by many others — ubiquitous utilities, widely used build tools, popular authentication libraries.

The term "supply chain" also carries a useful frame for thinking about trust: you inherit the security posture of every supplier in your chain, not just the ones you interact with directly. In manufacturing, a single weak link — a subcontractor with poor quality controls — can produce a faulty product even if every other link in the chain is excellent. The same is true in software. One poorly maintained transitive dependency with a compromised maintainer account can deliver malicious code into the runtime of an application whose authors took every other security precaution.

The important reframe for beginners: supply-chain attacks are not exotic or rare. They do not require the attacker to find a bug in your code, defeat your authentication, or penetrate your infrastructure. They require finding a weak link somewhere in the web of trust you have implicitly extended — and that web is large.

### Qualitative patterns of known compromise shapes

Without inventing specific incident details, a few general patterns have appeared in the public record:

A popular utility package — one depended on by a huge portion of the ecosystem — has its maintainer account compromised after the maintainer's credentials are phished or reused from another breach. The attacker publishes a new version containing a small addition: code that reads environment variables (which in CI environments often contain access tokens, cloud credentials, and API keys) and sends them to an attacker-controlled server. Because the package is trusted and widely pinned to "get the latest patch version," many projects automatically pull the new version on their next build. The exfiltration happens silently during ordinary CI runs.

A different pattern: a build tool in near-universal use — something developers run on every machine as part of their normal workflow — is compromised not through the maintainer's account but through one of that tool's own transitive dependencies. A small, obscure package maintained by a single person who no longer actively uses it is taken over. Because the build tool's lockfile does not pin transitive dependencies with integrity verification, the malicious version propagates. Developers worldwide run compromised code on their machines while believing they are running a trusted, well-audited tool.

Both patterns illustrate the same geometry: the attacker does not attack you. The attacker attacks something inside your trust boundary.

---

## The workflow (copy this)

Follow these steps on a real project. Any project with a package manifest works. You will produce the artifact at the end.

**Step 1: Find your manifest.**
Open the manifest file for your project. In JavaScript/Node.js this is `package.json`. In Python it may be `requirements.txt`, `pyproject.toml`, or `Pipfile`. In Ruby it is `Gemfile`. In Rust it is `Cargo.toml`. Count the packages listed under your direct dependencies (in `package.json`: the union of `dependencies` and `devDependencies`). Write this number down. Call it **D** (declared).

**Step 2: Count the resolved tree.**
Run your package manager's install command so the full tree is on disk. Then count.

- Node.js: `ls node_modules | wc -l` gives a rough count of top-level installed directories. For a more accurate picture: `npm ls --all 2>/dev/null | grep -c "^"` or install the `npm-tree-size` family of tools. Alternatively, examine the lockfile: `cat package-lock.json | python3 -c "import sys,json; d=json.load(sys.stdin); print(len(d.get('packages',d.get('dependencies',{}))))"`.
- Python: `pip list | wc -l` counts installed packages in the current environment.
- Rust: `cargo metadata --format-version 1 | python3 -c "import sys,json; m=json.load(sys.stdin); print(len(m['packages']))"`.

Write this number down. Call it **R** (resolved). Calculate the ratio R/D. This ratio is the submerged fraction of your iceberg.

**Step 3: Visualize the tree.**
Run the package manager's tree command to see the structure:

- Node.js: `npm ls` (add `--all` for the full tree)
- Python: `pipdeptree` (install it first with `pip install pipdeptree`)
- Rust: `cargo tree`

Scroll through the output. Notice how deep the nesting goes. Notice packages you have never heard of.

**Step 4: Pick three unknowns from the transitive layer.**
Scroll through the tree output and identify three packages that appear in the transitive layer — packages you did not declare and did not consciously choose. Pick ones whose names mean nothing to you. For each one, answer:

- What does this package actually do? (Find its registry page — npmjs.com, pypi.org, crates.io — and read the description.)
- Who maintains it? Is it a named organization, a well-known individual, or an anonymous account with no profile?
- When was it last published? Is it actively maintained or has it been quiet for years?
- How many other packages depend on it? (Some registries show this as a "dependents" count.)

You do not need to audit the source code. You are building situational awareness, not performing a full security review. The goal is to make the abstract tree concrete by touching a few of its nodes.

**Step 5: State the trust assumption.**
In one sentence, write down the trust assumption you make every time you run an install. Something like: "Every time I run `npm install` I am executing code written by [estimated number] individuals and organizations I have never evaluated, trusting that their accounts have not been compromised and that the registry delivered exactly what they published." Make it specific to your project and your numbers.

**Step 6: Assemble the write-up.**
Use the artifact template below.

---

## Produce the artifact

```markdown
# Dependency Iceberg Write-Up — [Project Name]

**Date:** [YYYY-MM-DD]
**Ecosystem:** [npm / pip / cargo / gem / other]
**Manifest file:** [package.json / requirements.txt / Cargo.toml / etc.]

---

## Declared vs Resolved

| | Count |
|---|---|
| Declared dependencies (D) | [number] |
| Resolved packages (R) | [number] |
| Ratio (R/D) | [R divided by D, one decimal place] |

The submerged fraction: **[R minus D] packages** I did not choose directly.

---

## Three Unknown Transitive Packages

### 1. [package-name]

**What it does:** [One to two sentences from the registry description.]
**Who maintains it:** [Named org / individual with public profile / unclear]
**Last published:** [approximate — active / last updated N months/years ago]
**Dependent count:** [number, or "not shown by registry"]
**Why it's in my tree:** [Which of my direct or transitive deps pulled it in, as best you can tell from `npm ls` / `cargo tree` output.]

---

### 2. [package-name]

**What it does:**
**Who maintains it:**
**Last published:**
**Dependent count:**
**Why it's in my tree:**

---

### 3. [package-name]

**What it does:**
**Who maintains it:**
**Last published:**
**Dependent count:**
**Why it's in my tree:**

---

## Trust Statement

Every time I run `[install command]` in this project, I am trusting:

1. **The authors/maintainers** of all [R] resolved packages to have written code that does only what it claims — and that their accounts have not been taken over since the version I'm using was published.
2. **The registry** ([registry name]) to correctly resolve names to the intended artifacts and to prevent unauthorized publishing under those names.
3. **The integrity of delivery** — that what arrived on my machine matches what the maintainer published (enforced by: [lockfile + integrity hashes / nothing currently / other]).

**One-sentence trust assumption:** [Write your sentence here.]
```

---

## Pitfalls

**Pitfall 1: Equating dependency count with manifest length.**
The tell: a developer says "I only have twelve dependencies, that's pretty lean" while their `node_modules` folder contains eight hundred packages. They are measuring the visible tip and concluding the iceberg is small.
Fix: always count the resolved tree, not the manifest. The manifest length is a choice you made; the resolved tree is the actual attack surface. Run the counting step in Step 2 of the workflow and write down both numbers before forming any opinion about the size of your exposure.

**Pitfall 2: Assuming popular equals safe.**
The tell: "This package has forty million weekly downloads, it's definitely safe." Popularity is a signal of utility, not of security. High-download packages are, if anything, higher-value targets for attackers precisely because a compromise propagates widely. Maintainer account takeovers have affected extremely popular packages. Popularity indicates that many eyes have looked at the package for correctness; it does not indicate that anyone has audited every published version for malicious additions, or that the maintainer's credentials are secure.
Fix: treat popularity as weak positive signal about correctness, not as security evidence. Separate the questions "does this package do what it says?" and "is this package's supply chain secure?"

**Pitfall 3: Assuming you would notice a new transitive dependency.**
The tell: "I review every PR — I'd see if a new package appeared." Transitive dependencies can change without any change to your manifest. When a direct dependency publishes a new version and you update to it, that new version may have added, removed, or changed its own dependencies. Your manifest diff shows one version bump. The actual resolved tree may have changed by dozens of packages. Without tooling that explicitly diffs the resolved tree — not just the manifest — those changes are invisible in normal code review.
Fix: make lockfile diffs part of your code review practice. The lockfile (covered in depth in Rung 2) records the full resolved set, and a diff of the lockfile reveals every package that entered or left your tree. Many CI tools can surface this diff automatically.

**Pitfall 4: Thinking "I only use well-known packages" protects the transitive layer.**
The tell: "I only added React, lodash, and axios — all very well-known, I'm fine." Each of those packages has its own dependencies, which have their own dependencies. Some of the leaf nodes in those trees are small packages maintained by individuals with low visibility and potentially weaker account security. The trustworthiness of your direct dependencies says nothing about the trustworthiness of their dependencies. You cannot reason about the transitive layer by reasoning only about the direct layer.
Fix: use the tree visualization step to see what actually lives in the submerged portion. Even one inspection of a few leaf-node packages builds the intuition that the transitive layer is qualitatively different from the top layer.

**Pitfall 5: Conflating install-time risk and run-time risk as if they were the same problem.**
The tell: "This package only runs in production, not during my build, so install-time scripts don't matter for it." Or the reverse: "This is a devDependency so it doesn't ship to users, I don't need to worry about it." Both are wrong in different directions. Install-time execution affects the machine running the install — typically a developer's machine or a CI server — regardless of whether the package ships to production. Run-time execution affects production users even if the package was reviewed by a careful team. They are distinct threat models requiring different mitigations.
Fix: reason about both windows explicitly. Ask "where does this code execute?" and "at what moment?" A package that only runs during testing still runs on your CI server during every build; a compromise of that package can steal CI credentials. A production package that never runs during install still executes in your users' context.

**Pitfall 6: Treating "I haven't had an incident" as evidence that the risk is low.**
The tell: "We've been shipping with hundreds of transitive deps for years and nothing has happened." The absence of a detected incident is not the same as the absence of a compromise. Many supply-chain compromises go undetected for months. Others affect projects similar to yours but not yours specifically — this time. The relevant question is not "has this happened to me" but "what would happen if one of my transitive dependencies were compromised tomorrow, and would I detect it?"
Fix: develop detection and response posture before an incident. Rung 3 introduces vulnerability auditing; Rungs 5–6 cover detecting and bounding the impact of a hostile package. But detection starts with visibility, and visibility starts with knowing what's in the tree.

---

## Terms used

- **Supply-chain attack**: An attack that compromises you not through a direct vulnerability in your code but through something inside your trust boundary — a dependency, a tool, a build service — that you already rely on.

- **Direct dependency**: A package you explicitly declared in your manifest. You chose it, you (presumably) evaluated it, you added it deliberately.

- **Transitive dependency**: A package that entered your resolved tree because one of your dependencies (or one of their dependencies, recursively) requires it. You did not choose it directly.

- **Dependency tree**: The full directed graph of all packages your project depends on, direct and transitive, with edges representing "requires" relationships. The resolved tree is what actually lands on disk after the package manager runs.

- **Manifest**: The file that records your project's declared dependencies — `package.json`, `pyproject.toml`, `Cargo.toml`, `Gemfile`, etc. It expresses intent and constraints, not a fully resolved set.

- **Package registry**: A centralized service that hosts and distributes packages by name and version — npm for JavaScript, PyPI for Python, crates.io for Rust, RubyGems for Ruby, and so on. The registry is one of the three trust points in every install.

- **Resolved version**: The specific, exact version of a package that the package manager selected after running its dependency resolution algorithm. Distinct from the version range expressed in the manifest.

- **Version range**: An expression in a manifest that specifies acceptable versions rather than a single exact version — for example, "any version equal to or above 2.1.0 but below 3.0.0." The resolver picks a concrete resolved version within that range.

- **Lifecycle script (postinstall)**: A shell command declared in a package's manifest that the package manager runs automatically during install. A primary source of install-time execution risk.

- **Install-time attack surface**: The set of code that executes on the installing machine during the install process, before the application is deployed or run. Includes lifecycle scripts from any package in the resolved tree.

- **Integrity hash**: A cryptographic hash (typically SHA-512) of a package's contents recorded at publish time. Allows the installer to verify that the bits received match the bits that were published, detecting tampering in transit or at rest.

- **Reproducible build**: A build process that, given the same inputs, always produces bit-for-bit identical outputs — enabling independent verification that a distributed artifact matches its claimed source.

- **Lockfile**: A file generated by the package manager that records the full resolved set of packages with their exact versions and integrity hashes. Covered in depth in Rung 2. Essential for reproducibility and the first line of supply-chain defense.

---

## Going deeper

**Read:**
- Your package manager's documentation on how dependency resolution works. Look for the section on lock files and how they interact with the manifest. Understanding resolution is the mechanical foundation for everything in this guide.
- The public post-mortems and security advisories published after high-profile supply-chain incidents. Most major registries (npm, PyPI) maintain blogs where they describe compromises they have detected and remediated. The qualitative patterns described in this lesson become concrete when you read actual timelines.

**Practice:**
- Run the full workflow in this lesson on at least two projects in different ecosystems. The ratio R/D and the character of the transitive layer vary significantly between ecosystems, and building intuition across ecosystems is more valuable than deep familiarity with one.
- Set up your tree visualization command as a shell alias or Makefile target so that counting the resolved tree takes one command rather than requiring you to remember the syntax.

**Bridge to Rung 2 — Reading the Lockfile:**
The iceberg you just counted exists because the package manager resolved constraints into concrete versions. The **lockfile** is the record of that resolution: exact versions, integrity hashes, the full dependency graph in machine-readable form. Rung 2 teaches you to read a lockfile, understand what its integrity hashes protect and what they do not, and use lockfile diffs as a change-detection mechanism. The lockfile is the first real security primitive in your supply-chain posture — not because it prevents compromise, but because it makes the resolved tree reviewable, reproducible, and tamper-detectable. Without it, the iceberg changes shape silently on every install.
